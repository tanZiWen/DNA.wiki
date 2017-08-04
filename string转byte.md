<pre><code>using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
    public static byte[] Main() 
    {
         string a = "abcd";
         return a.AsByteArray();
    }
}</code></pre>
<p>执行码：51C56B04616263646C766B00527AC46C766B00C3616C7566</p>
<p>输入参数：空</p>
<p>输出结果：[61,62,63,64]</p>