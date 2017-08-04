<pre><code>using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
    public static string Main() 
    {
         byte[] a = {97,98,99,100};
         return a.AsString();
    }
}</pre></code>

<p>执行码：51C56B04616263646C766B00527AC46C766B00C3616C7566</p>
<p>输入参数：空</p>
<p>输出结果：abcd</p>