<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;
using System.Numerics;

public class HelloWorld : SmartContract
{
    public static BigInteger Main()
    {
        return Storage.Get(Storage.CurrentContext, "Hello").AsBigInteger();
    }
}
</code></pre>
