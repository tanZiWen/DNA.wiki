<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

public class HelloWorld : SmartContract
{
    public static string Main()
    {
        return Storage.Get(Storage.CurrentContext, "Hello").AsString();
    }
}
</code></pre>

