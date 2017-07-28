<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
    public static object Main() 
    {
        uint height = Blockchain.GetHeight();        
        Header head = Blockchain.GetHeader(height);   
        return head;
    }
}
</code></pre>

<p>执行码：52C56B6168184E656F2E426C6F636B636861696E2E4765744865696768746C766B00527AC46C766B00C36168184E656F2E426C6F636B636861696E2E4765744865616465726C766B51527AC46C766B51C3616C7566</p>

<p>参数：空</p>
<p>结果：
{
    "Version": 0,
    "PrevBlockHash": "0000000000000000000000000000000000000000000000000000000000000000",
    "TransactionsRoot": "905c0ed9955a5c67b7edc8881fe862fddce009a2294ef8f4ba03834b4aeb7f40",
    "Timestamp": 1487808000,
    "Height": 0,
    "ConsensusData": 2083236893,
    "NextBookKeeper": "8fb17d5445b632dbf2b8d49147a8b7362735f249",
    "Program": {
        "Code": "30",
        "Parameter": "51"
    },
    "Hash": "4213b1c477e3de65deb3b487f401b77e3e2ced47432c4aec8893a5c0e0d23d88"
}
</p>

<p>作者：周喜</p>