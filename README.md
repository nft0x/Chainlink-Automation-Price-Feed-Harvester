# Chainlink-Automation-Price-Feed-Harvester
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@chainlink/contracts/src/v0.8/interfaces/AutomationCompatibleInterface.sol";
import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract PriceHarvester is AutomationCompatibleInterface, Ownable {
    AggregatorV3Interface public priceFeed;
    uint256 public lastHarvest;
    uint256 public interval = 1 hours;

    event Harvested(uint256 price, uint256 timestamp);

    constructor(address _priceFeed, address initialOwner) Ownable(initialOwner) {
        priceFeed = AggregatorV3Interface(_priceFeed);
    }

    function checkUpkeep(bytes calldata /* checkData */) external view override returns (bool upkeepNeeded, bytes memory /* performData */) {
        upkeepNeeded = (block.timestamp - lastHarvest) >= interval;
    }

    function performUpkeep(bytes calldata /* performData */) external override {
        require((block.timestamp - lastHarvest) >= interval, "Too soon");
        (, int256 price,,,) = priceFeed.latestRoundData();
        lastHarvest = block.timestamp;
        emit Harvested(uint256(price), block.timestamp);
        // Add rebalance or harvest logic here
    }
}
