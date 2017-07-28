## 基本类型
1. Boolean
2. Integer
3. String
## 逻辑运算
1.  <a href="https://github.com/tanZiWen/DNA/wiki/%E5%8A%A0%E6%B3%95">加法 </a>
2.  <a href="https://github.com/tanZiWen/DNA/wiki/%E5%87%8F%E6%B3%95">减法 </a>
3. <a href="https://github.com/tanZiWen/DNA/wiki/%E4%B9%98%E6%B3%95">乘法 </a>
4. <a href="https://github.com/tanZiWen/DNA/wiki/%E9%99%A4%E6%B3%95">除法 </a>
5. <a href="https://github.com/tanZiWen/DNA/wiki/%E5%8F%96%E4%BD%99">取余 </a>
6. <a href="https://github.com/tanZiWen/DNA/wiki/%E5%A4%A7%E4%BA%8E">大于 </a>
7. <a href="https://github.com/tanZiWen/DNA/wiki/%E5%B0%8F%E4%BA%8E">小于 </a>
8. <a href="https://github.com/tanZiWen/DNA/wiki/%E5%A4%A7%E4%BA%8E%E7%AD%89%E4%BA%8E">大于等于 </a>
9. <a href="https://github.com/tanZiWen/DNA/wiki/%E5%B0%8F%E4%BA%8E%E7%AD%89%E4%BA%8E">大于等于 </a>
10. <a href="https://github.com/tanZiWen/DNA/wiki/%E7%AD%89%E4%BA%8E">等于 </a> 
11. <a href="https://github.com/tanZiWen/DNA/wiki/%E4%B8%8D%E7%AD%89%E4%BA%8E">不等于 </a> 
12. 取反
13. 自增
14. 自减
15. 或
16. 与
17. 非
## 存储
1. Storage.Delete(Storage.CurrentContext, key);
2. Storage.Put(Storage.CurrentContext, key, value);
3. Storage.Get(Storage.CurrentContext, key);
## 调用链上数据
* 从区块链查询数据的 API
1. AntShares.Blockchain.GetHeight
2. AntShares.Blockchain.GetHeader
3. AntShares.Blockchain.GetBlock
4. AntShares.Blockchain.GetTransaction
5. AntShares.Blockchain.GetAccount
6. AntShares.Blockchain.GetValidators
7. AntShares.Blockchain.GetAsset
8. AntShares.Blockchain.GetContract
* 区块类 API：
1. AntShares.Header.GetHash
2. AntShares.Header.GetVersion
3. AntShares.Header.GetPrevHash
4. AntShares.Header.GetMerkleRoot
5. AntShares.Header.GetTimestamp
6. AntShares.Header.GetConsensusData
7. AntShares.Header.GetNextConsensus
8. AntShares.Block.GetTransactionCount
9. AntShares.Block.GetTransactions
10. AntShares.Block.GetTransaction
* 交易类 API：
1. AntShares.Transaction.GetHash
2. AntShares.Transaction.GetType
3. AntShares.Transaction.GetAttributes
4. AntShares.Transaction.GetInputs
5. AntShares.Transaction.GetOutputs
6. AntShares.Transaction.GetReferences
7. AntShares.Attribute.GetUsage
8. AntShares.Attribute.GetData
9. AntShares.Input.GetHash
10. AntShares.Input.GetIndex
11. AntShares.Output.GetAssetId
12. AntShares.Output.GetValue
13. AntShares.Output.GetScriptHash
* 账户类 API：
1. AntShares.Account.GetScriptHash
2. AntShares.Account.GetBalance
* 资产类 API：
1. AntShares.Asset.GetAssetId
2. AntShares.Asset.GetAssetType
3. AntShares.Asset.GetAssetType
4. AntShares.Asset.GetAmount
5. AntShares.Asset.GetAvailable	
6. AntShares.Asset.GetPrecision
8. AntShares.Asset.GetOwner
9. AntShares.Asset.GetAdmin
10. AntShares.Asset.GetIssuer
* 合约类 API
1. AntShares.Contract.GetScript
* 此类 API 会对智能合约的状态进行修改
1. AntShares.Validator.Register
2. AntShares.Asset.Create
3. AntShares.Asset.Renew
4. AntShares.Contract.Create
5. AntShares.Contract.Migrate
6. AntShares.Contract.Destroy
7. AntShares.Contract.GetStorageContext