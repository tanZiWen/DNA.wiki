<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

public class HelloWorld : SmartContract
{
    public static string Main()
    {
        return ("Hello".AsByteArray().Concat(" World".AsByteArray())).AsString();
    }
}
</code></pre>