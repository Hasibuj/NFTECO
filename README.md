# NFTECO// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract MyNFT is ERC721, Ownable {
    uint256 private _nextTokenId;
    uint256 public mintPrice = 0.01 ether;
    uint256 public maxSupply = 1000;

    constructor() ERC721("DollingNFT", "DNFT") Ownable(msg.sender) {}

    // Public Minting Function
    function mint() public payable {
        require(msg.value >= mintPrice, "Not enough ETH sent");
        require(_nextTokenId < maxSupply, "Sold out!");

        uint256 tokenId = _nextTokenId++;
        _safeMint(msg.sender, tokenId);
    }

    // Allow owner to withdraw collected ETH
    function withdraw() public onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }
}
