<pre><code>using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;

class A : SmartContract
{
    public static string Main() 
    {
         byte[] input = {92,99,43,157,254,120,138,127,136,26,51,195,204,163,20,56,134,16,182,111};
         string str= BytesToHexStr(input);
         return  str;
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
}</pre></code>
<p>执行码：52C56B145C632B9DFE788A7F881A33C3CCA314388610B66F6C766B00527AC46C766B00C3616513006C766B51527AC46C766B51C3616C756657C56B6C766B00527AC4006C766B53527AC4006C766B54527AC462DB006C766B00C36C766B54C3517F54996C766B51527AC46C766B00C36C766B54C3517F5F846C766B52527AC46C766B51C30130936C766B51527AC46C766B51C30139A16327006C766B51C30127936C766B55527AC46C766B53C36C766B55C37E6C766B53527AC46215006C766B53C36C766B51C37E6C766B53527AC46C766B52C30130936C766B52527AC46C766B52C30139A16327006C766B52C30127936C766B56527AC46C766B53C36C766B56C37E6C766B53527AC46215006C766B53C36C766B52C37E6C766B53527AC46C766B54C351936C766B54527AC46C766B54C36C766B00C3C09F631CFF6C766B53C3616C7566</p>
<p>输入参数：空</p>
<p>输出结果：5c632b9dfe788a7f881a33c3cca314388610b66f</p>