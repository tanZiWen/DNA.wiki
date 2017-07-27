## 基本类型
1. Boolean
2. Integer
3. String
## 逻辑运算
1. 加法
2. 减法
3. 乘法
4. 除法
5. 取余
6. 大于
7. 小于
8. 大于等于
9. 小于等于
10. 等于
11. 不等于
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
13. 