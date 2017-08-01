<pre><code>
using Neo.SmartContract.Framework;
using Neo.SmartContract.Framework.Services.Neo;
using System;
using System.Numerics;

namespace NeoContract2
{
    public class Contract1 : FunctionCode
    {
        //string数组转string
        public static string Strcat(string[] list)
        {
            string str = "";
            foreach (string item in list)
            {
                str = str + item;
            }
            return str;
        }
        //int转string
        public static string IntTostring(int input)
        {
            int tmp = input;
            int n = 0;
            while (tmp>0)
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
        //byte数组转hex string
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
        //拼接value为string的json元素
        public static string ToStringItem(string key, string val)
        {
            string dQuot = "\"";
            string[] strList = { dQuot, key, dQuot, ":", dQuot, val, dQuot };
            return Strcat(strList);
        }
        //拼接value为json的json元素
        public static string ToJsonItem(string key, string val)
        {
            string dQuot = "\"";
            string[] strList = { dQuot, key, dQuot, ":", val };
            return Strcat(strList);
        }
        //拼接value为json array的json元素
        public static string ToJsonArrayItem(string key, string[] list)
        {
            string str = "";
            string dQuot = "\"";
            for (int i = 0; i < list.Length; i++)
            {
                str = str + list[i];
                if (i < list.Length - 1)
                    str = str + ",";
            }
            string[] strList = { dQuot, key, dQuot, ":", "[", str, "]" };
            return Strcat(strList);
        }
        //拼接value为int的json元素
        public static string ToIntItem(string key, int val)
        {
            string dQuot = "\"";
            string[] strList = { dQuot, key, dQuot, ":", IntTostring(val) };
            return Strcat(strList);
        }
        //拼接value为byte的json元素
        public static string ToByteItem(string key, byte b)
        {
            string dQuot = "\"";
            int val = (int)b;
            string[] strList = { dQuot, key, dQuot, ":", IntTostring(val) };
            return Strcat(strList);
        }
        //拼接value为byte数组的json元素
        public static string ToByteArrayItem(string key, byte[] bys)
        {
            string dQuot = "\"";
            string[] strList = { dQuot, key, dQuot, ":", dQuot , BytesToHexStr(bys), dQuot };
            return Strcat(strList);
        }
        //拼接value为布尔的json元素
        public static string ToBoolItem(string key, bool b)
        {
            string dQuot = "\"";
            string boolVal = "";
            if (b)
                boolVal = "true";
            else
                boolVal = "false";
            string[] strList = { dQuot, key, dQuot, ":", boolVal };
            return Strcat(strList);
        }
        public static string GetJsonString(string[] list)
        {
            string str = "";
            for (int i = 0; i < list.Length; i++)
            {
                str = str + list[i];
                if (i < list.Length - 1)
                    str = str + ",";
            }
            string[] strList = { "{", str, "}" };
            return Strcat(strList);
        }
        public static object Main()
        {
            Person p = new Person
            {
                Age = 3999999,
                Name = "Jason",
                Type = 255,
                Enable = false,
            };

            byte[] bys = { 11,0xcc,13,14,15,6,7,8,9 };
            string[] strList = { ToIntItem("Age", p.Age),  ToStringItem("Name", p.Name),ToByteItem("Type", p.Type),
                 ToBoolItem("Enable",p.Enable),ToByteArrayItem("Info",bys) };
            string person = GetJsonString(strList);

            string[] strList2 = { ToIntItem("Age", 12345678),  ToStringItem("Name", "中文名字"),ToByteItem("Type", p.Type),
                 ToBoolItem("Enable",p.Enable), ToByteArrayItem("Info",bys) };
            string person2 = GetJsonString(strList2);


            string[] personList = { person, person2 };
            string jsonArray = ToJsonArrayItem("ResultArray", personList);

            string[] data ={ ToStringItem("Action", "getpersoninfo"),ToJsonItem("Result", person) , jsonArray };
            string response = GetJsonString(data);

            return response;
        }
    }
    public class Person
    {
        public int Age;
        public string Name;
        public bool Enable;
        public byte Type;
        public string Info;

    }
    
}

</code></pre>

<p>执行码：5FC56B6155C56C766B5A527AC46C766B5AC303FF083D007CC46C766B5AC3054A61736F6E517CC46C766B5AC302FF00537CC46C766B5AC300527CC46C766B5AC36C766B00527AC4090BCC0D0E0F060708096C766B51527AC455C56C766B5B527AC46C766B5BC300034167656C766B00C300C3617C656E06C46C766B5BC351044E616D656C766B00C351C3617C656504C46C766B5BC35204547970656C766B00C353C3617C65B706C46C766B5BC35306456E61626C656C766B00C352C3617C65B307C46C766B5BC35404496E666F6C766B51C3617C650C07C46C766B5BC36C766B52527AC46C766B52C3616528086C766B53527AC455C56C766B5C527AC46C766B5CC30003416765044E61BC00617C65D405C46C766B5CC351044E616D650CE4B8ADE69687E5908DE5AD97617C65C503C46C766B5CC35204547970656C766B00C353C3617C651706C46C766B5CC35306456E61626C656C766B00C352C3617C651307C46C766B5CC35404496E666F6C766B51C3617C656C06C46C766B5CC36C766B54527AC46C766B54C3616588076C766B55527AC452C56C766B5D527AC46C766B5DC3006C766B53C3C46C766B5DC3516C766B55C3C46C766B5DC36C766B56527AC40B526573756C7441727261796C766B56C3617C651F046C766B57527AC453C56C766B5E527AC46C766B5EC30006416374696F6E0D676574706572736F6E696E666F617C65ED02C46C766B5EC35106526573756C746C766B53C3617C656203C46C766B5EC3526C766B57C3C46C766B5EC36C766B58527AC46C766B58C36165D4066C766B59527AC46C766B59C3616C756655C56B6C766B00527AC4006C766B51527AC46C766B00C36C766B53527AC4006C766B54527AC46235006C766B53C36C766B54C3C36C766B52527AC46C766B51C36C766B52C37E6C766B51527AC46C766B54C351936C766B54527AC46C766B54C36C766B53C3C09F63C2FF6C766B51C3616C756659C56B6C766B00527AC46C766B00C36C766B51527AC4006C766B52527AC4621F006C766B52C351936C766B52527AC46C766B51C35A966C766B51527AC46C766B51C300A063DDFF6C766B00C36C766B51527AC4006C766B53527AC46C766B52C351946C766B54527AC4628300516C766B55527AC46C766B54C36C766B56527AC46211006C766B55C35A956C766B55527AC46C766B56C37651946C766B56527AC400A063E1FF6C766B51C36C766B55C3960130936C766B57527AC46C766B00C36C766B55C3976C766B51527AC46C766B53C36C766B57C37E6C766B53527AC46C766B54C351946C766B54527AC46C766B54C300A06379FF6C766B51C35A970130936C766B58527AC46C766B53C36C766B58C37E6C766B53527AC46C766B53C3616C756657C56B6C766B00527AC4006C766B53527AC4006C766B54527AC462D9006C766B00C36C766B54C3517F54996C766B51527AC46C766B00C36C766B54C3517F5F846C766B52527AC46C766B51C30130936C766B51527AC46C766B51C30139A16326006C766B51C357936C766B55527AC46C766B53C36C766B55C37E6C766B53527AC46215006C766B53C36C766B51C37E6C766B53527AC46C766B52C30130936C766B52527AC46C766B52C30139A16326006C766B52C357936C766B56527AC46C766B53C36C766B56C37E6C766B53527AC46215006C766B53C36C766B52C37E6C766B53527AC46C766B54C351936C766B54527AC46C766B54C36C766B00C3C09F631EFF6C766B53C3616C756655C56B6C766B00527AC46C766B51527AC401226C766B52527AC457C56C766B54527AC46C766B54C3006C766B52C3C46C766B54C3516C766B00C3C46C766B54C3526C766B52C3C46C766B54C353013AC46C766B54C3546C766B52C3C46C766B54C3556C766B51C3C46C766B54C3566C766B52C3C46C766B54C36C766B53527AC46C766B53C36165DAFC616C756655C56B6C766B00527AC46C766B51527AC401226C766B52527AC455C56C766B54527AC46C766B54C3006C766B52C3C46C766B54C3516C766B00C3C46C766B54C3526C766B52C3C46C766B54C353013AC46C766B54C3546C766B51C3C46C766B54C36C766B53527AC46C766B53C3616565FC616C756657C56B6C766B00527AC46C766B51527AC4006C766B52527AC401226C766B53527AC4006C766B54527AC46249006C766B52C36C766B51C36C766B54C3C37E6C766B52527AC46C766B54C36C766B51C3C05194A26312006C766B52C3012C7E6C766B52527AC46C766B54C351936C766B54527AC46C766B54C36C766B51C3C09F63AEFF57C56C766B56527AC46C766B56C3006C766B53C3C46C766B56C3516C766B00C3C46C766B56C3526C766B53C3C46C766B56C353013AC46C766B56C354015BC46C766B56C3556C766B52C3C46C766B56C356015DC46C766B56C36C766B55527AC46C766B55C3616576FB616C756655C56B6C766B00527AC46C766B51527AC401226C766B52527AC455C56C766B54527AC46C766B54C3006C766B52C3C46C766B54C3516C766B00C3C46C766B54C3526C766B52C3C46C766B54C353013AC46C766B54C3546C766B51C3616586FBC46C766B54C36C766B53527AC46C766B53C36165FDFA616C756656C56B6C766B00527AC46C766B51527AC401226C766B52527AC46C766B51C36C766B53527AC455C56C766B55527AC46C766B55C3006C766B52C3C46C766B55C3516C766B00C3C46C766B55C3526C766B52C3C46C766B55C353013AC46C766B55C3546C766B53C3616501FBC46C766B55C36C766B54527AC46C766B54C3616578FA616C756655C56B6C766B00527AC46C766B51527AC401226C766B52527AC457C56C766B54527AC46C766B54C3006C766B52C3C46C766B54C3516C766B00C3C46C766B54C3526C766B52C3C46C766B54C353013AC46C766B54C3546C766B52C3C46C766B54C3556C766B51C361659EFBC46C766B54C3566C766B52C3C46C766B54C36C766B53527AC46C766B53C36165E7F9616C756656C56B6C766B00527AC46C766B51527AC401226C766B52527AC4006C766B53527AC46C766B51C364120004747275656C766B53527AC46210000566616C73656C766B53527AC455C56C766B55527AC46C766B55C3006C766B52C3C46C766B55C3516C766B00C3C46C766B55C3526C766B52C3C46C766B55C353013AC46C766B55C3546C766B53C3C46C766B55C36C766B54527AC46C766B54C3616546F9616C756655C56B6C766B00527AC4006C766B51527AC4006C766B52527AC46249006C766B51C36C766B00C36C766B52C3C37E6C766B51527AC46C766B52C36C766B00C3C05194A26312006C766B51C3012C7E6C766B51527AC46C766B52C351936C766B52527AC46C766B52C36C766B00C3C09F63AEFF53C56C766B54527AC46C766B54C300017BC46C766B54C3516C766B51C3C46C766B54C352017DC46C766B54C36C766B53527AC46C766B53C3616594F8616C7566</p>

<p>参数：空</p>
<p>结果：
"{\"Action\":\"getpersoninfo\",\"Result\":{\"Age\":3999999,\"Name\":\"Jason\",\"Type\":255,\"Enable\":false,\"Info\":\"0BCC0D0E0F06070809\"},\"ResultArray\":[{\"Age\":3999999,\"Name\":\"Jason\",\"Type\":255,\"Enable\":false,\"Info\":\"0BCC0D0E0F06070809\"},{\"Age\":12345678,\"Name\":\"中文名字\",\"Type\":255,\"Enable\":false,\"Info\":\"0BCC0D0E0F06070809\"}]}"

</p>

<p>作者：周喜</p>