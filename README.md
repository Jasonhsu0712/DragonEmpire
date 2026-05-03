# DragonEmpire
DragonEmpire.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";
import "@openzeppelin/contracts/utils/Strings.sol";

contract DragonToken is ERC20 {
    constructor() ERC20("Dragon Essence", "DRGN") {
        _mint(msg.sender, 1_000_000_000 * 1e18);
    }
}

contract BaseDragonEmpire is ERC721, Ownable, ReentrancyGuard {
    DragonToken public rewardToken;

    uint256 public nextTokenId = 1;
    uint256 public constant MAX_DRAGONS_PER_WALLET = 5;
    uint256 public constant MAX_LEVEL = 100;

    struct Dragon {
        uint8 level;
        uint16 strength;
        uint16 agility;
        uint16 intelligence;
        uint16 luck;
        uint256 totalFed;
        uint256 lastTrainTime;
        uint256 wins;
        uint256 losses;
        uint256 lastRewardClaim;
    }

    mapping(uint256 => Dragon) public dragons;
    mapping(address => uint256) public playerTotalWins;
    mapping(uint256 => mapping(uint8 => bool)) public equippedItems; // tokenId => slot => equipped

    uint256 public rewardPool;
    uint256 public constant FEED_BASE = 0.001 ether;
    uint256 public constant TRAIN_COOLDOWN = 1 hours;
    uint256 public constant DAILY_REWARD_INTERVAL = 24 hours;

    event DragonMinted(address indexed owner, uint256 indexed tokenId);
    event DragonFed(uint256 indexed tokenId, uint256 ethAmount);
    event DragonTrained(uint256 indexed tokenId, uint8 statType);
    event BattleResult(uint256 indexed attacker, uint256 indexed defender, bool attackerWon, uint256 reward);
    event ItemEquipped(uint256 indexed tokenId, uint8 slot);
    event RewardClaimed(address indexed player, uint256 amount);

    constructor() ERC721("Base Dragon Empire", "BDE") Ownable(msg.sender) {
        rewardToken = new DragonToken();
    }

    function mintDragon() external {
        require(balanceOf(msg.sender) < MAX_DRAGONS_PER_WALLET, "Max dragons per wallet reached");
        
        uint256 tokenId = nextTokenId++;
        _safeMint(msg.sender, tokenId);

        dragons[tokenId] = Dragon({
            level: 1,
            strength: 10,
            agility: 10,
            intelligence: 10,
            luck: 8,
            totalFed: 0,
            lastTrainTime: block.timestamp,
            wins: 0,
            losses: 0,
            lastRewardClaim: block.timestamp
        });

        emit DragonMinted(msg.sender, tokenId);
    }

    function feedDragon(uint256 tokenId) external payable nonReentrant {
        require(ownerOf(tokenId) == msg.sender, "Not your dragon");
        require(msg.value >= FEED_BASE, "Minimum feed amount required");

        Dragon storage dragon = dragons[tokenId];
        dragon.totalFed += msg.value;

        uint256 growth = msg.value / FEED_BASE;
        
        dragon.strength += uint16(growth * 2);
        dragon.agility += uint16(growth);
        dragon.intelligence += uint16(growth);
        dragon.luck += uint16(growth / 2);

        if (dragon.level < MAX_LEVEL && dragon.totalFed > dragon.level * 0.1 ether) {
            dragon.level++;
        }

        rewardPool += msg.value * 65 / 100;

        emit DragonFed(tokenId, msg.value);
    }

    function trainDragon(uint256 tokenId, uint8 statType) external {
        require(ownerOf(tokenId) == msg.sender, "Not your dragon");
        require(statType < 4, "Invalid stat type");
        require(block.timestamp >= dragons[tokenId].lastTrainTime + TRAIN_COOLDOWN, "Training cooldown");

        Dragon storage dragon = dragons[tokenId];
        dragon.lastTrainTime = block.timestamp;

        if (statType == 0) dragon.strength += 3;
        else if (statType == 1) dragon.agility += 3;
        else if (statType == 2) dragon.intelligence += 3;
        else dragon.luck += 3;

        if (block.timestamp % 7 == 0) { // Lucky training day
            dragon.luck += 2;
        }

        emit DragonTrained(tokenId, statType);
    }

    function battle(uint256 myDragonId, uint256 targetDragonId) external nonReentrant {
        require(ownerOf(myDragonId) == msg.sender, "Not your dragon");
        require(myDragonId != targetDragonId, "Cannot battle self");

        Dragon storage attacker = dragons[myDragonId];
        Dragon storage defender = dragons[targetDragonId];

        uint256 attackerPower = uint256(attacker.strength) * 3 + 
                               uint256(attacker.agility) * 2 + 
                               uint256(attacker.intelligence) + 
                               uint256(attacker.luck) * 4;

        uint256 defenderPower = uint256(defender.strength) * 3 + 
                               uint256(defender.agility) * 2 + 
                               uint256(defender.intelligence) + 
                               uint256(defender.luck) * 4;

        uint256 randomness = uint256(keccak256(abi.encodePacked(
            block.timestamp, 
            msg.sender, 
            myDragonId,
            targetDragonId
        ))) % 100;

        bool attackerWins = (attackerPower + randomness) > (defenderPower + 30);

        uint256 rewardAmount = 0;

        if (attackerWins) {
            attacker.wins++;
            playerTotalWins[msg.sender]++;
            rewardAmount = rewardPool / 200;
            if (rewardAmount > 0) {
                rewardPool -= rewardAmount;
                payable(msg.sender).transfer(rewardAmount);
            }
        } else {
            attacker.losses++;
        }

        emit BattleResult(myDragonId, targetDragonId, attackerWins, rewardAmount);
    }

    function claimDailyReward(uint256 tokenId) external {
        require(ownerOf(tokenId) == msg.sender, "Not your dragon");
        
        Dragon storage dragon = dragons[tokenId];
        require(block.timestamp >= dragon.lastRewardClaim + DAILY_REWARD_INTERVAL, "Daily reward cooldown");

        dragon.lastRewardClaim = block.timestamp;

        uint256 reward = (dragon.level * 0.0005 ether) + (dragon.luck * 0.0001 ether);
        if (reward > 0.01 ether) reward = 0.01 ether;

        if (reward <= rewardPool) {
            rewardPool -= reward;
            payable(msg.sender).transfer(reward);
        }

        // Bonus DRGN token
        uint256 tokenReward = dragon.level * 100 * 1e18;
        rewardToken.transfer(msg.sender, tokenReward);

        emit RewardClaimed(msg.sender, reward);
    }

    // Simple Equipment System (4 slots)
    function equipItem(uint256 tokenId, uint8 slot) external payable {
        require(ownerOf(tokenId) == msg.sender, "Not your dragon");
        require(slot < 4, "Invalid slot");
        require(msg.value == 0.002 ether + (slot * 0.001 ether), "Incorrect equip fee");

        equippedItems[tokenId][slot] = true;
        rewardPool += msg.value * 80 / 100;

        Dragon storage dragon = dragons[tokenId];
        if (slot == 0) dragon.strength += 15;
        else if (slot == 1) dragon.agility += 15;
        else if (slot == 2) dragon.intelligence += 12;
        else dragon.luck += 18;

        emit ItemEquipped(tokenId, slot);
    }

    function getDragon(uint256 tokenId) external view returns (Dragon memory) {
        return dragons[tokenId];
    }

    function getPower(uint256 tokenId) external view returns (uint256) {
        Dragon memory d = dragons[tokenId];
        return uint256(d.strength) * 3 + uint256(d.agility) * 2 + uint256(d.intelligence) + uint256(d.luck) * 4;
    }

    function withdrawETH() external onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }

    function withdrawDRGN(uint256 amount) external onlyOwner {
        rewardToken.transfer(owner(), amount);
    }
}
