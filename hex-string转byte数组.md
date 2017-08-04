<pre><code>using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : FunctionCode
{
    public static byte[] Main() 
    {
         string input = "5C632B9dfe788a7f881a33c3cca314388610b66F";
         byte[] bys=StrToBytes(input);
         return  bys;
    }
     public static byte[] StrToBytes(string input)
    {
            string b = "";
             int len = input.Length;
            for(int j=0;j < len;j = j+2)
            {
                byte lowByte = (byte)((byte)(input[j + 1]));
                byte highByte = (byte)((byte)(input[j]));
			    if(highByte > 0x60)
				    highByte = (byte)(highByte - 0x57);
                else if (highByte > 0x39)
                    highByte = (byte)(highByte - 0x37);
                else
                    highByte = (byte)(highByte - 0x30);

			    if(lowByte > 0x60)
				    lowByte = (byte)(lowByte - 0x57);
                else if (lowByte > 0x39)
                    lowByte = (byte)(lowByte - 0x37);
                else
                    lowByte = (byte)(lowByte - 0x30);
                b += (char)(highByte * 16 + lowByte);
            }
            return b.AsByteArray();
    } 
}</pre></code>
<p>执行码：52C56B28354336333242396466653738386137663838316133336333636361333134333838363130623636466C766B00527AC46C766B00C3616513006C766B51527AC46C766B51C3616C756656C56B6C766B00527AC4006C766B51527AC46C766B00C3826C766B52527AC4006C766B53527AC462E5006C766B00C36C766B53C35193517F6C766B54527AC46C766B00C36C766B53C3517F6C766B55527AC46C766B55C30160A16315006C766B55C30157946C766B55527AC4622F006C766B55C30139A16315006C766B55C30137946C766B55527AC46212006C766B55C30130946C766B55527AC46C766B54C30160A16315006C766B54C30157946C766B54527AC4622F006C766B54C30139A16315006C766B54C30137946C766B54527AC46212006C766B54C30130946C766B54527AC46C766B51C36C766B55C360956C766B54C3937E6C766B51527AC46C766B53C352936C766B53527AC46C766B53C36C766B52C39F6313FF6C766B51C3616C7566</p>
<p>输入参数：空</p>
<p>执行结果:["0x5c","0x63","0x2b","0x9d","0xfe","0x78","0x8a","0x7f","0x88","0x1a","0x33","0xc3","0xcc","0xa3","0x14","0x38","0x86","0x10","0xb6","0x6f"]</p>