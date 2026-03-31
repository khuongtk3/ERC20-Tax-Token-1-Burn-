# ERC20-Tax-Token-1-Burn-
ERC20 Tax Token (1% Burn)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract TaxToken is ERC20 {
    constructor() ERC20("TaxToken", "TAX") {
        _mint(msg.sender, 1000 ether);
    }

    function _transfer(address from, address to, uint256 amount) internal override {
        uint256 tax = amount / 100;
        uint256 sendAmount = amount - tax;

        super._transfer(from, address(0), tax);
        super._transfer(from, to, sendAmount);
    }
}
