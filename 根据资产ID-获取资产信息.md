<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
        public static string Main()
        {
            uint height0 = Blockchain.GetHeight();
            Header head = Blockchain.GetHeader(59);   


            byte[] assetid = { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 };
            string[] list = new string[120];
            int i = 0;

            Block block0 = Blockchain.GetBlock(head.Hash);

            Transaction[] txs = block0.GetTransactions();
            foreach (Transaction t in txs)
            {
                if (t.Type == 0x80 || t.Type == 0x01) //TransferAsset || IssueAsset
                {
                    TransactionOutput[] outputs2 = t.GetOutputs();

                    foreach (TransactionOutput output in outputs2)
                    {
                        assetid = output.AssetId;

                        Asset ast = Blockchain.GetAsset(assetid);
                        list[i++] = GetAssetInfo(ast);

                        return Strcat(list);
                    }
                }
            }

            return "nothing";
        }
        public static string GetAssetInfo(Asset ast)
        {
            string[] list = new string[120];
            int i = 0;

            byte[] assetId = ast.AssetId;

            byte assetType = ast.AssetType;
            long amount = ast.Amount;
            long available = ast.Available;
            byte precision = ast.Precision;
            byte[] owner = ast.Owner;
            byte[] admin = ast.Admin;
            byte[] issuer = ast.Issuer;

            list[i++] = "assetId:";
            list[i++] = BytesToHexStr(assetId) + ",\n";
            list[i++] = "assetType:";
            list[i++] = IntTostring((int)assetType) + ",\n";
            list[i++] = "amount:";
            list[i++] = IntTostring((int)amount) + ",\n";
            list[i++] = "available:";
            list[i++] = IntTostring((int)available) + ",\n";
            list[i++] = "precision:";
            list[i++] = IntTostring((int)precision) + ",\n";

            list[i++] = "owner:";
            list[i++] = BytesToHexStr(owner) + ",\n";
            list[i++] = "admin:";
            list[i++] = BytesToHexStr(admin) + ",\n";
            list[i++] = "issuer:";
            list[i++] = BytesToHexStr(issuer) + ",\n";

            //Asset newAsset = Asset.Create(assetType, "name-vm", amount, precision, owner, admin, issuer);

            return Strcat(list);
        }
        public static string Strcat(string[] list)
        {
            string str = "";
            foreach (string item in list)
            {
                str = str + item;
            }
            return str;
        }
        public static string BytesToHexStr(byte[] bys)
        {
            int highByte, lowByte;
            string str = "";
            for (int i = 0; i < bys.Length; i++)
            {
                highByte = bys[i] >> 4;
                lowByte = bys[i] & 0x0f;

                highByte += 0x30;

                if (highByte > 0x39)
                {
                    int var = highByte + 0x27;
                    str = str + var;
                }
                else
                    str = str + highByte;

                lowByte += 0x30;
                if (lowByte > 0x39)
                {
                    int val = lowByte + 0x27;
                    str = str + val;
                }
                else
                    str = str + lowByte;
            }
            return str;
        }
        public static string IntTostring(int input)
        {
            int tmp = input;
            int n = 0;
            while (tmp > 0)
            {
                n++;
                tmp = tmp / 10;
            }
            tmp = input;
            string str = "";
            for (int i = n - 1; i > 0; i--)
            {
                int mul = 1;
                int j = i;
                while (j-- > 0)
                {
                    mul = mul * 10;
                }
                int val = tmp / mul + '0';
                tmp = input % mul;
                str = str + val;
            }
            int last = tmp % 10 + '0';
            str = str + last;
            return str;
        }
}
</code></pre>

<p>执行码：</p>

<p>参数：空</p>
<p>结果：
  

</p>

<p>作者：周喜</p>