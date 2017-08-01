<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
        public static object Main()
        {
            uint height0 = Blockchain.GetHeight();
            Header head = Blockchain.GetHeader(height0);   //ok 3162


            Block block0 = Blockchain.GetBlock(head.Hash);
            int txCount = block0.GetTransactionCount();


            Transaction tx0 = block0.GetTransaction(0);
            byte[] txhash = tx0.Hash;
            Transaction getTx = Blockchain.GetTransaction(txhash);
            

            return getTx;
        }
}
</code></pre>

<p>执行码：</p>

<p>参数：空</p>
<p>结果：
  {
            "TxType": 0,
      "PayloadVersion": 2,
      "Payload": null,
      "Attributes": [],
      "UTXOInputs": [],
      "BalanceInputs": [],
      "Outputs": [],
      "Programs": [],
      "AssetOutputs": [],
      "AssetInputAmount": [],
      "AssetOutputAmount": [],
      "Hash": "4f979be7cc38c0b11b721ac9b454bca55e798718904db2c6fb7aeefdb26ad52d"
 }

</p>

<p>作者：周喜</p>