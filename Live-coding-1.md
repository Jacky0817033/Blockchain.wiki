
## 開發環境 : Hardhat
官方文件 : https://hardhat.org/getting-started/#installation
<br>點選install 即可開始
**必須先安裝好node.js(建議安裝16.7.0)**
<br>建置hardhat開發環境
<pre>npm install --save-dev hardhat</pre>

開啟一個新專案 (選第二個 其他default)
<pre>npx hardhat</pre> 
就會產生很多資料夾
<br>contract >> 透過hardhat所部屬的智能合約
<br>scripts >> 透過hardhat轉發上去
<br>test >> 測試階段
<br>![image](https://user-images.githubusercontent.com/79887489/166181722-7325ec9e-0973-4344-a736-0d96dbd9219d.png)
<pre>npx hardhat compile</pre>
<br>會有error 是因為欠缺一些套件
<p>https://www.npmjs.com/package/hardhat</p>
<pre>
npm i @symblox/hardhat-dotenv
npm i @nomiclabs/hardhat-etherscan
npm i @nomiclabs/hardhat-waffle
npm i hardhat-gas-reporter
npm i solidity-coverage
</pre>
**環境建置完成!!**

## 使用框架
打開openzeppelin https://docs.openzeppelin.com/contracts/4.x/
<p>安裝人家寫好的框架 </p>
<pre>npm install @openzeppelin/contracts</pre>
下載react (前端) https://create-react-app.dev/docs/getting-started
<pre>
npx create-react-app front
cd front 
npm start
</pre>
**前端建置完成!!**



