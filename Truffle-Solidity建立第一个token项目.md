https://github.com/trufflesuite/truffle
https://solidity.readthedocs.io/en/develop/

Example project: https://github.com/ConsenSys/Tokens


###Truffle 是个 Etherum 开发框架，
###Solidity是开发语言

### 用Truffle unbox MetaCoin  可以快速创建一个MetaCoin并在 Ganache 模拟的测试网上测试.

测试步骤: 
  1: Ganache-cli 启动测试以太网
  2： MetaCoin config files填写测试网ip & port
  3: $truffle compile  $truffle migrate 部署smart contract到测试网络
  4: $truffle test TestMetacoin.sol 发布智能合约MetaCoin instance 并记下最后一个instance address
  5: 将地址写入如下代码中 运行。


`var MetaCoin = artifacts.require("./MetaCoin.sol");`

`contract('MetaCoin', function(accounts) {`
	`var account_one=accounts[0];`
	`var account_two=accounts[1];`
    `var meta;`
	`MetaCoin.at('0x06fa12c8cce034ecbbc962804229bbd36443c4b1').then(function(instance) {`
    	`meta=instance;`
    	`//return meta.sendCoin(account_two, 10, {from: account_one});`
    	`console.log(account_one);`
    	`console.log(account_two);`
    	`meta.sendCoin(account_two, 10, {from: account_one});`
    	`return meta.getBalance.call(account_one)`
	`}).then(function(balance) {`
  		`// If this callback is called, the transaction was successfully processed.`
  		`// alert("Transaction successful!")`
  		`console.log(balance.toNumber());`
	`}).catch(function(e) {`
		`console.log("Something wrong: " +e)`
  `// There was an error! Handle it.`
	`})})`
