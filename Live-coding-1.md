## 各資料夾處理
在contract中建立一個Token.sol
<pre>
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.4;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract Token is ERC20 {
    constructor() ERC20("MyHardhatToken", "MHT") {
        _mint(msg.sender, 1000000 * 10 ** decimals());
    }
}
</pre>

每次動作完成要養成 complie的好習慣
<pre>npx hardhat compile</pre>
再安裝一個套件 才會安裝成功
<pre>npm install --save-dev hardhat</pre>
到deploy.js改成
<pre>
const Token = await hre.ethers.getContractFactory("Token");
const token = await Token.deploy();
await token.deployed();
console.log("Token deployed to:", token.address);
</pre>
到hardhat.config.js中
<pre>
rinkeby: {
      url: process.env.RINKEBY_URL || "",
      accounts:
        process.env.PRIVATE_KEY !== undefined ? [process.env.PRIVATE_KEY] : [],
    },
localhost: {
      url: "http://127.0.0.1:8545"
    },
    hardhat: {
      // See its defaults
    },
</pre>
