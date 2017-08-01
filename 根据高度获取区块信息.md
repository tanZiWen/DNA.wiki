<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
    public static object Main() 
    {
            uint height = Blockchain.GetHeight();        //ok
            Header head = Blockchain.GetHeader(height);   //ok
            byte[] headHash = head.Hash;                  //
            Block block = Blockchain.GetBlock(headHash);  // ok
            return block;
    }
}
</code></pre>

<p>执行码：54C56B6168184E656F2E426C6F636B636861696E2E4765744865696768746C766B00527AC46C766B00C36168184E656F2E426C6F636B636861696E2E4765744865616465726C766B51527AC46C766B51C36168124E656F2E4865616465722E476574486173686C766B52527AC46C766B52C36168174E656F2E426C6F636B636861696E2E476574426C6F636B6C766B53527AC46C766B53C3616C7566</p>

<p>参数：空</p>
<p>结果：
 {
        "Hash": "539040ff1e6caaccac64057bd27aa449ea724be894f51c67eb41de9991ce8768",
        "BlockData": {
            "Version": 0,
            "PrevBlockHash": "b2ad8cd107e9672fecf022fdac0e4794548aea69d0712f10c76810617f4ee973",
            "TransactionsRoot": "db7dacf4953d3c2bcd24502de99c378fb6a4315b07b92ae51df355da0a5303f5",
            "Timestamp": 1501214728,
            "Height": 6,
            "ConsensusData": 18271596294918308610,
            "NextBookKeeper": "8fb17d5445b632dbf2b8d49147a8b7362735f249",
            "Program": {
                "Code": "532103127ff039fa558c02b90d84c270fccf9a55ee233c4c27a57bd1dc214598c8232621037f84a30064b70607dc5272af250c2f3f4b24886173d3a308f679de489ad9bf412103c4d93ba0a249d50fa46540b62623b9146f12d9bb6eaf4d0eac15a7f1cb3b6b5a2102f76a5c916cec3b4473d4349de8ce66e74b892fac99d9e4259802cd7b66709b2c54ae",
                "Parameter": "40edfd65887709d20368e04406761f018dc0c81f10df576c1c5d294cecd578c0c8472ccf8bf032663f9dedaee18ab5c59bcda261a79c23d61c67e9dbf1958b6e67409953e38c5164e7d1cb09aac5d131c959a34c7b0c11df76b4d0b3c95c0556fd859d6d8bfdccccd60a5a076e574919fbdd05978758bc86d6ebf6a57f99f1955bbd40e6209827754a5c214996a31cf38cb1efc026731f8a46e00f6ed859d0ff37f03cf6e258c34644842ac8e136076cb0ebebab209137ec8c347cbba8f20a7366dfb3"
            },
            "Hash": "539040ff1e6caaccac64057bd27aa449ea724be894f51c67eb41de9991ce8768"
        },
        "Transactions": [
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
            },
            {
                "TxType": 208,
                "PayloadVersion": 0,
                "Payload": {
                    "Code": {
                        "Code": "53c56b6168184e656f2e426c6f636b636861696e2e4765744865696768746c766b00527ac46c766b00c36168184e656f2e426c6f636b636861696e2e4765744865616465726c766b51527ac46c766b51c36168124e656f2e4865616465722e476574486173686c766b52527ac46c766b52c3616c7566",
                        "ParameterTypes": "ff",
                        "ReturnType": "\u0004",
                        "CodeHash": "042888b88117ece611d02065a6cebebb702f5f03"
                    },
                    "Name": "Test",
                    "CodeVersion": "1.0",
                    "Author": "test",
                    "Email": "test@163.com",
                    "Description": "Onchain智能合约测试编译器，这里是测试编码！",
                    "Language": "\u0000",
                    "ProgramHash": "0000000000000000000000000000000000000000"
                },
                "Attributes": [],
                "UTXOInputs": [],
                "BalanceInputs": [],
                "Outputs": [],
                "Programs": [],
                "AssetOutputs": [],
                "AssetInputAmount": [],
                "AssetOutputAmount": [],
                "Hash": "05add8161450ea80786e015c44ee8513bd6bf06c60320d04dc70a35ff5c452b0"
            }
        ]
 }
</p>

<p>作者：周喜</p>