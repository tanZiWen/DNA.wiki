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
## 链上服务
### 查询区块信息
1. <p>
<a href="https://github.com/tanZiWen/DNA/wiki/%E8%8E%B7%E5%BE%97%E5%BD%93%E5%89%8D%E5%8C%BA%E5%9D%97%E9%AB%98%E5%BA%A6">获得当前区块高度 </a> </p>
2. <p>
<a href="https://github.com/tanZiWen/DNA/wiki/%E6%A0%B9%E6%8D%AE%E9%AB%98%E5%BA%A6%E8%8E%B7%E5%8F%96%E5%8C%BA%E5%9D%97%E5%A4%B4%E4%BF%A1%E6%81%AF">根据区块高度或区块Hash，获取区块头信息 </a> </p>
3.<p>
<a href="https://github.com/tanZiWen/DNA/wiki/%E6%A0%B9%E6%8D%AE%E9%AB%98%E5%BA%A6%E8%8E%B7%E5%8F%96%E5%8C%BA%E5%9D%97%E5%A4%B4%E4%BF%A1%E6%81%AF">通过区块高度或区块Hash，获取区块信息 </a></p>
4. 交易ID，获取交易
5. 合约脚本的散列来获得一个账户
6. 获得共识人的公钥
7. 根据资产ID 查找资产
8. 据合约散列获取合约内容
###  查询区块头信息：
1. 获得该区块的散列
2. 获得区块版本号
3. 获得前一个区块的散列
4. 获得该区块中所有交易的 MerkleTree的根
5. 获得区块的时间戳
6. 获得该区块的共识数据
7. 获得下一个记账合约的散列值
8. 获得当前区块中交易的数量
9. 获得当前区块中所有的交易
10. 获得当前区块中指定的交易
### 查询交易信息：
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