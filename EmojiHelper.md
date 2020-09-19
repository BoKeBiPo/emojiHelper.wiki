using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Tools
{
   public  class EmojiHelper
    {

        /// <summary>
        /// emoji解码
        /// </summary>
        /// <param name="argstr"></param>
        /// <returns></returns>
        public string DecodingEmoji(string argstr)
        {
            var charStr = "";
            var listArray = argstr.Split(';');
            for (int i = 0; i < listArray.Length - 1; i++)
            {
                string tempString = listArray[i].Replace("&#", "");
                // char cc = (char)int.Parse(tempString);// convertCP2Char(HexToDec(tempString));
                //String temp = int.Parse(tempString).ToString("x8");

                String temp = Convert.ToString(int.Parse(tempString), 16);
                charStr += convertCP2Char(temp);
                // charStr += cc.ToString();
            }

            return charStr;
        }

        /// <summary>
        /// emoji转码
        /// </summary>
        /// <param name="str"></param>
        /// <returns></returns>
        public string CodingEmoji(string str)
        {
            var haut = 0;
            var n = 0;
            string CPstring = "";
            var astr = str.ToCharArray();
            for (var i = 0; i < astr.Length; i++)
            {
                var b = astr[i];
                //  var b = System.Text.Encoding.Unicode.GetBytes("i");ToCharArray

                if (b < 0 || b > 0xFFFF)
                {
                    CPstring += "Error " + dhex(b) + "!";
                }
                if (haut != 0)
                {
                    if (0xDC00 <= b && b <= 0xDFFF)
                    {
                        CPstring += dhex(0x10000 + ((haut - 0xD800) << 10) + (b - 0xDC00)) + ' ';
                        haut = 0;
                        continue;
                    }
                    else
                    {
                        CPstring += "!erreur " + dhex(haut) + "!";
                        haut = 0;
                    }
                }
                if (0xD800 <= b && b <= 0xDBFF)
                {
                    haut = b;
                }
                else
                {
                    CPstring += dhex(b) + ' ';
                }

            }
            return convertCP2DecNCR(CPstring);
        }

        /// <summary>
        /// 字符串形式的 Emoji 16进制Unicode编码  转换成 UTF16字符串 能够直接输出到客户端
        /// </summary>
        /// <param name="EmojiCode"></param>
        /// <returns></returns>
        public string EmojiCodeToUTF16String(string EmojiCode)
        {
            if (EmojiCode.Length != 4 && EmojiCode.Length != 5)
            {
                throw new ArgumentException("错误的 EmojiCode 16进制数据长度.一般为4位或5位");
            }
            //1f604
            int EmojiUnicodeHex = int.Parse(EmojiCode, System.Globalization.NumberStyles.HexNumber);

            //1f604对应 utf16 编码的int
            Int32 EmojiUTF16Hex = EmojiToUTF16(EmojiUnicodeHex, true);             //这里字符的低位在前.高位在后.
            //Response.Write(Convert.ToString(lon, 16)); Response.Write("<br/>"); //这里字符的低位在前.高位在后.
            var emojiBytes = BitConverter.GetBytes(EmojiUTF16Hex);                     //把整型值变成Byte[]形式. Int64的话 丢掉高位的空白0000000  

            return Encoding.Unicode.GetString(emojiBytes);
        }

        /// <summary>
        /// EmoJi U+字符串对应的 int 值 转换成UTF16字符编码的值
        /// </summary>
        /// <param name="V">EmojiU+1F604 转成计算机整形以后的值V=0x1F604 </param>
        /// <param name="LowHeight">低字节在前的顺序.(默认)</param>
        /// <remarks>
        ///参考  
        ///http://blog.csdn.net/fengsh998/article/details/8668002
        ///http://punchdrunker.github.io/iOSEmoji/table_html/index.html
        /// V  = 0x64321
        /// Vx = V - 0x10000
        ///    = 0x54321
        ///    = 0101 0100 0011 0010 0001
        ///
        /// Vh = 01 0101 0000 // Vx 的高位部份的 10 bits
        /// Vl = 11 0010 0001 // Vx 的低位部份的 10 bits
        /// wh = 0xD800 //結果的前16位元初始值
        /// wl = 0xDC00 //結果的後16位元初始值
        ///
        /// wh = wh | Vh
        ///    = 1101 1000 0000 0000
        ///    |        01 0101 0000
        ///    = 1101 1001 0101 0000
        ///    = 0xD950
        ///
        /// wl = wl | Vl
        ///    = 1101 1100 0000 0000
        ///    |        11 0010 0001
        ///    = 1101 1111 0010 0001
        ///    = 0xDF21
        /// </remarks>
        /// <returns>EMOJI字符对应的UTF16编码16进制整形表示</returns>
        public int EmojiToUTF16(Int32 V, bool LowHeight = true)
        {

            Int32 Vx = V - 0x10000;

            Int32 Vh = Vx >> 10;//取高10位部分
            Int32 Vl = Vx & 0x3ff; //取低10位部分
            //Response.Write("Vh:"); Response.Write(Convert.ToString(Vh, 2)); Response.Write("<br/>"); //2进制显示
            //Response.Write("Vl:"); Response.Write(Convert.ToString(Vl, 2)); Response.Write("<br/>"); //2进制显示

            Int32 wh = 0xD800; //結果的前16位元初始值,这个地方应该是根据Unicode的编码规则总结出来的数值.
            Int32 wl = 0xDC00; //結果的後16位元初始值,这个地方应该是根据Unicode的编码规则总结出来的数值.
            wh = wh | Vh;
            wl = wl | Vl;
            //Response.Write("wh:"); Response.Write(Convert.ToString(wh, 2)); Response.Write("<br/>");//2进制显示
            //Response.Write("wl:"); Response.Write(Convert.ToString(wl, 2)); Response.Write("<br/>");//2进制显示
            if (LowHeight)
            {
                return wl << 16 | wh;   //低位左移16位以后再把高位合并起来 得到的结果是UTF16的编码值   //适合低位在前的操作系统
            }
            else
            {
                return wh << 16 | wl; //高位左移16位以后再把低位合并起来 得到的结果是UTF16的编码值   //适合高位在前的操作系统
            }


        }
        public string convertCP2Char(string argstr)
        {
            var outputString = "";
            argstr = argstr.Replace(@"/^\s +/", "");
            if (argstr.Length == 0) { return ""; }
            argstr = argstr.Replace(@"/\s +/ g", " ");
            var listArray = argstr.Split(' ');
            for (var i = 0; i < listArray.Length; i++)
            {
                var n = Convert.ToInt32(listArray[i], 16);
                if (n <= 0xFFFF)
                {

                    outputString += (char)int.Parse(n.ToString());
                }
                else if (n <= 0x10FFFF)
                {
                    outputString += EmojiCodeToUTF16String(argstr);
                    //n -= 0x10000;
                    //var cn = 0xD800 | (n >> 10);
                    //var cn1 = 0xDC00 | (n & 0x3FF);
                    //outputString += (char)int.Parse(cn.ToString()) + (char)int.Parse(cn1.ToString());
                    //outputString += (char)int.Parse((cn + cn1).ToString());
                }
                else
                {
                    //   outputString += "convertCP2Char error: Code point out of range: " + dhex(n);
                    outputString += dhex(n);
                }
            }
            return outputString;
        }





        private string dhex(int str)
        {
            return Convert.ToString((str + 0), 16).ToUpper();
        }

        private string dhex(string hs)
        {
            Encoding encode = Encoding.BigEndianUnicode;
            string strTemp = "";
            byte[] b = new byte[hs.Length / 2];
            for (int i = 0; i < hs.Length / 2; i++)
            {
                strTemp = hs.Substring(i * 2, 2);
                b[i] = Convert.ToByte(strTemp, 16);
            }
            //按照指定编码将字节数组变为字符串
            return encode.GetString(b);
        }

        public string convertCP2DecNCR(string argstr)
        {
            var outputString = "";
            argstr = argstr.Replace(@"/^\s +/", "");
            if (argstr.Length == 0) { return ""; }
            argstr = argstr.Replace(@"/\s +/ g", " ");
            var listArray = argstr.Trim().Split(' ');
            for (var i = 0; i < listArray.Length; i++)
            {
                if (!string.IsNullOrEmpty(listArray[i]))
                {
                    var strArr = listArray[i].ToString();
                    var n = HexToDec(strArr);
                    outputString += ("&#" + n + ";");
                    //try
                    //{
                    //    var n = Convert.ToInt16(listArray[i].ToString(), 16); 
                    //    outputString += ("&#" + n + ";");

                    //}
                    //catch (Exception ex)
                    //{
                    //    var strArr = listArray[i].ToString();
                    //    var n1 = HexToDec(strArr);
                    //    var n = Convert.ToInt32(strArr, 16);
                    //    outputString += ("&#" + n + ";");
                    //}

                }
            }
            return outputString;
        }

        public static string HexToDec(string x)
        {
            if (string.IsNullOrEmpty(x))
            {
                return "0";
            }
            string z = null;
            Stack a = new Stack();
            int i = 0, j = 0, l = x.Length;
            long Tong = 0;
            while (i < l)
            {
                a.Push(ToDec(Convert.ToString(x[i])));
                i++;
            }
            while (a.Count != 0)
            {
                Tong = Tong + Convert.ToInt64(a.Pop()) * Pow(16, j);
                j++;
            }
            z = Convert.ToString(Tong);
            return z;
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="x"></param>
        /// <returns></returns>
        private static string ToDec(string x)
        {
            switch (x)
            {
                case "A":
                    return "10";
                case "B":
                    return "11";
                case "C":
                    return "12";
                case "D":
                    return "13";
                case "E":
                    return "14";
                case "F":
                    return "15";
                default:
                    return x;
            }
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="x"></param>
        /// <param name="y"></param>
        /// <returns></returns>
        private static long Pow(long x, long y)
        {
            int i = 1;
            long X = x;
            if (y == 0)
                return 1;
            while (i < y)
            {
                x = x * X;
                i++;
            }
            return x;
        }
    }
}
