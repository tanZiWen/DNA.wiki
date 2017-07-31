## 基本类型
1. Boolean
2. Integer
3. String
4. <a href="https://github.com/tanZiWen/DNA/wiki/JSON%E6%95%B0%E6%8D%AE">Json </a>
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
<h3>查询区块信息</h3>
<p>1.<a href="https://github.com/tanZiWen/DNA/wiki/%E8%8E%B7%E5%BE%97%E5%BD%93%E5%89%8D%E5%8C%BA%E5%9D%97%E9%AB%98%E5%BA%A6">获得当前区块高度 </a></p>
<p>2.<a href="https://github.com/tanZiWen/DNA/wiki/%E6%A0%B9%E6%8D%AE%E9%AB%98%E5%BA%A6%E8%8E%B7%E5%8F%96%E5%8C%BA%E5%9D%97%E5%A4%B4%E4%BF%A1%E6%81%AF">根据区块高度或区块Hash，获取区块头信息 </a></p>
<p>3.<a href="https://github.com/tanZiWen/DNA/wiki/%E6%A0%B9%E6%8D%AE%E9%AB%98%E5%BA%A6%E8%8E%B7%E5%8F%96%E5%8C%BA%E5%9D%97%E5%A4%B4%E4%BF%A1%E6%81%AF">通过区块高度或区块Hash，获取区块信息 </a></p>
<p>4. 交易ID，获取交易</p>
<p>5. 合约脚本的散列来获得一个账户</p>
<p>6. 获得共识人的公钥</p>
<p>7. 根据资产ID 查找资产</p>
<p>8. 据合约散列获取合约内容</p>
<h3>查询区块头信息：</h3>
<p>1. 获得该区块的散列</p>
<p>2. 获得区块版本号</p>
<p>3. 获得前一个区块的散列</p>
<p>4. 获得该区块中所有交易的 MerkleTree的根</p>
<p>5. 获得区块的时间戳</p>
<p>6. 获得该区块的共识数据</p>
<p>7. 获得下一个记账合约的散列值</p>
<p>8. 获得当前区块中交易的数量</p>
<p>9. 获得当前区块中所有的交易</p>
<p>10. 获得当前区块中指定的交易</p>
<h3>查询交易信息：</h3>
<p>1. AntShares.Transaction.GetHash</p>
<p>2. AntShares.Transaction.GetType</p>
<p>3. AntShares.Transaction.GetAttributes</p>
<p>4. AntShares.Transaction.GetInputs</p>
<p>5. AntShares.Transaction.GetOutputs</p>
<p>6. AntShares.Transaction.GetReferences</p>
<p>7. AntShares.Attribute.GetUsage</p>
<p>8. AntShares.Attribute.GetData</p>
<p>9. AntShares.Input.GetHash</p>
<p>10. AntShares.Input.GetIndex</p>
<p>11. AntShares.Output.GetAssetId</p>
<p>12. AntShares.Output.GetValue</p>
<p>13. AntShares.Output.GetScriptHash</p>
<h3>账户类 API：</h3>
<p>1. AntShares.Account.GetScriptHash</p>
<p>2. AntShares.Account.GetBalance</p>
<h3>资产类 API：</h3>
<p>1. AntShares.Asset.GetAssetId</p>
<p>2. AntShares.Asset.GetAssetType</p>
<p>3. AntShares.Asset.GetAssetType</p>
<p>4. AntShares.Asset.GetAmount</p>
<p>5. AntShares.Asset.GetAvailable</p>	
<p>6. AntShares.Asset.GetPrecision</p>
<p>8. AntShares.Asset.GetOwner</p>
<p>9. AntShares.Asset.GetAdmin</p>
<p>10. AntShares.Asset.GetIssuer</p>
<h3>合约类 API</h3>
<p>1. AntShares.Contract.GetScript</p>
<h3>此类 API 会对智能合约的状态进行修改</h3>
<p>1. AntShares.Validator.Register</p>
<p>2. AntShares.Asset.Create</p>
<p>3. AntShares.Asset.Renew</p>
<p>4. AntShares.Contract.Create</p>
<p>5. AntShares.Contract.Migrate</p>
<p>6. AntShares.Contract.Destroy</p>
<p>7. AntShares.Contract.GetStorageContext</p>