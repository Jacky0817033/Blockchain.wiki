## 各資料夾處理
課程錄影 : https://youtu.be/0rlY6WUtrAY
<br>在contract中建立一個Token.sol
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
到hardhat.config.js中 自己新增一個測試鏈 RINKEBY
<pre>
rinkeby: {
      url: process.env.RINKEBY_URL || "",
      accounts:
        process.env.PRIVATE_KEY !== undefined ? [process.env.PRIVATE_KEY] : [],
    },
</pre>
接著到.env中更改 新增一個RINKEBY_URL https://www.alchemy.com/
<br>順便用alchemy取得 ETHERSCAN_API 以及 RINKEBY_URL 順便將自己的私鑰填入 **不需要雙引號**
<br>接著到readme.md中可以看到
<pre>
npx hardhat accounts
npx hardhat compile
npx hardhat clean
npx hardhat test
npx hardhat node
</pre>
我們選用 npx hardhat test 來測試 (test的資料夾)
<br>會出現error 要我們安裝chai
<pre>npm i chai</pre>
<br>所以要把deploy.js改好的內容放入test.js
<br>但是我們寫的Token寫的function很少 所以要更改成 :
<pre>
describe("Token", function () {
  it("Should return the new greeting once it's changed", async function () {
    const Token = await ethers.getContractFactory("Token");
    const token = await Token.deploy();
    await token.deployed();

    // expect(await token.greet()).to.equal("Hello, world!");

    // const setGreetingTx = await token.setGreeting("Hola, mundo!");

    // // wait until the transaction is mined
    // await setGreetingTx.wait();

    // expect(await token.greet()).to.equal("Hola, mundo!");
  });
});
</pre>
<br>在npx hardhat test 就會成功了
<br>因為我們要在本機端中測試
<br>所以要在config中新增
<pre>
localhost: {
      url: "http://127.0.0.1:8545"
    },
    hardhat: {
      // See its defaults
    },
</pre>
<br>再把近端的node開起來 模擬一個分散式系統的環境
<pre>npx hardhat node</pre>
![image](https://user-images.githubusercontent.com/79887489/166887803-fd8db73d-3049-42f9-8778-4ee190dd39bd.png)
<br>開啟metamask來連結localhost 
<br>匯入錢包(使用虛擬的私鑰)
<br>但是錢在主帳戶
<br>本機端的測試
<pre>npx hardhat run --network localhost scripts/deploy.js</pre>
<br>測試鏈上的測試
<pre>npx hardhat run --network rinkeby scripts/deploy.js</pre>
<br>再來import token就可以了 注意錢在哪個account
