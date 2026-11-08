# HTTP 首部

> **HTTP header**（HTTP 首部，HTTP 头）表示在 HTTP 请求或响应中的用来传递附加信息的字段，修改所传递的消息（或者消息主体）的语义，或者使其更加精确。消息首部不区分大小写，开始于一行的开头，后面紧跟着一个 `':'` 和与之相关的值。字段值在一个换行符（CRLF）前或者整个消息的末尾结束。
## Client

| 参数名 | 内容 | 必要性 | 备注 |
| - | - | - | - |
| User-Agent | UA | 非必要 | 若不设置可能会有错误 |
| X-Requested-With | HTTP 请求 | 必要 | `XMLHttpRequest`: 返回 Json<br>`com.coolapk.market`: 返回HTML |

### User-Agent

配置方法：

| UA头 | 系统信息 | 设备信息 | 酷安版本 |
| - | - | - | - |
| Dalvik/2.1.0 | (`系统UA`) | (#Build; `设备厂商`; `设备名称`; `未知`; `系统版本号`) | +CoolMarket/`API版本` |

示例：

```
Dalvik/2.1.0 (Windows NT 10.0; Win64; x64; WebView/3.0) (#Build; HUAWEI; WRT-WX9; CoolapkUWP; 10.0) +CoolMarket/11
```

## Cookie

| 参数名 | 内容 | 必要性 | 备注 |
| - | - | - | - |
| token | Token | 必要 |  |
| username | 用户名 | 必要 | 需进行 URL 编码 |
| uid | 用户UID | 必要 |  |
| SESSID | SESSID | 非必要 |  |

获取方法(C#)：

```csharp
public static HttpCookieCollection GetCoolapkCookies(Uri uri)
{
    using (HttpBaseProtocolFilter filter = new HttpBaseProtocolFilter())
    {
        HttpCookieManager cookieManager = filter.CookieManager;
        return cookieManager.GetCookies(new Uri($"https://{uri.Host}"));
    }
}
```

## Miscellaneous

| 参数名 | 内容 | 必要性 | 备注 |
| - | - | - | - |
| X-Sdk-Int | SDK 版本 | 必要 | Android SDK 版本号，如 `30` |
| X-Sdk-Locale | 区域 | 未知 | 如 `zh-cn` |
| X-App-Id | App ID | 必要 | `com.coolapk.market` |
| X-App-Token | Token | 必要 | App Token [生成方法](#x-app-token) |
| X-App-Version | App 版本 | 必要 | 酷安版本号，如 `11.2` |
| X-App-Code | App 版本代号 | 必要 | 酷安 APP 版本代号，如 `2105201` |
| X-Api-Version | API 版本 | 必要 | `[6-13]` V5 之前无此项<br>V14 之后需特殊处理 |
| X-App-Device | 设备号 | 非必要 | Device Code [生成方法](#x-app-device) |
| X-Dark-Mode | 是否为夜间模式 | 非必要 | `0`: 否</br>`1`: 是 |
| X-App-Channel | 未知 | 非必要 | `coolapk` |
| X-App-Mode | 未知 | 非必要 | `universal` |
| X-App-Supported | 支持 App 版本代号 | 非必要 | 同酷安 APP 版本代号，如 `2105201` |

### 将要用到的函数

GetMD5 (C#):

```csharp
/// <summary>
/// Get the MD5 hash of the input string.
/// </summary>
/// <param name="input">The input string.</param>
/// <returns>The MD5 hash of the input string.</returns>
public static string GetMD5(this string input)
{
    // Create a new instance of the MD5CryptoServiceProvider object.
    using (MD5 md5Hasher = MD5.Create())
    {
        // Convert the input string to a byte array and compute the hash.
        byte[] data = md5Hasher.ComputeHash(Encoding.UTF8.GetBytes(input));
        string results = BitConverter.ToString(data).ToLowerInvariant();
        return results.Replace("-", string.Empty);
    }
}

/// <summary>
/// Get the Base64 string of the input string.
/// </summary>
/// <param name="input">The input string.</param>
/// <param name="isRaw"><see cref="true"/> to remove the padding characters; otherwise, <see cref="false"/>.</param>
/// <returns>The Base64 string of the input string.</returns>
public static string GetBase64(this string input, bool isRaw = false)
{
    byte[] bytes = Encoding.UTF8.GetBytes(input);
    string result = Convert.ToBase64String(bytes);
    if (!isRaw) { result = result.Replace("=", string.Empty); }
    return result;
}

/// <summary>
/// Inverts the order of the elements in a sequence.
/// </summary>
/// <param name="text">A sequence of values to reverse.</param>
/// <returns>A sequence whose elements correspond to those of the input sequence in reverse order.</returns>
public static string Reverse(this string text)
{
    char[] charArray = text.ToCharArray();
    Array.Reverse(charArray);
    return new string(charArray);
}
```

### X-App-Token

#### 版本 1

> [!WARNING]  
> 版本 1 已部分失效，请使用[版本 2](#版本-2)

生成方法 (C#):

```csharp
/// <summary>
/// Generate a token v1 with your device code.
/// </summary>
/// <param name="deviceCode">The device code.</param>
/// <returns>The generated token.</returns>
string GetCoolapkAppToken(string deviceCode)
{
    long timeStamp = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
    string hex_timeStamp = $"0x{timeStamp:x}";

    // 时间戳加密
    string md5_timeStamp = timeStamp.ToString().GetMD5();
    string md5_deviceCode = deviceCode.GetMD5();

    string token = $"token://com.coolapk.market/c67ef5943784d09750dcfbb31020f0ab?{md5_timeStamp}${md5_deviceCode}&com.coolapk.market";
    string md5_token = token.GetBase64(true).GetMD5();

    string appToken = $"{md5_token}{md5_deviceCode}{hex_timeStamp}";
    return appToken;
}
```

#### 版本 2

生成方法 (C#):

```csharp
#r "nuget:BCrypt.Net-Next"

/// <summary>
/// Generate a token v2 with your device code.
/// </summary>
/// <param name="deviceCode">The device code.</param>
/// <returns>The generated token.</returns>
string GetTokenWithDeviceCode(string deviceCode)
{
    string timeStamp = DateTimeOffset.UtcNow.ToUnixTimeSeconds().ToString();

    string base64TimeStamp = timeStamp.GetBase64();
    string md5TimeStamp = timeStamp.GetMD5();
    string md5DeviceCode = deviceCode.GetMD5();

    string token = $"token://com.coolapk.market/dcf01e569c1e3db93a3d0fcf191a622c?{md5TimeStamp}${md5DeviceCode}&com.coolapk.market";
    string base64Token = token.GetBase64();
    string md5Base64Token = base64Token.GetMD5();
    string md5Token = token.GetMD5();

    string bcryptSalt = $"{$"$2y$10${base64TimeStamp}/{md5Token}".Substring(0, 31)}u";
    string bcryptResult = BCrypt.Net.BCrypt.HashPassword(md5Base64Token, bcryptSalt);

    string appToken = $"v2{bcryptResult.GetBase64()}";
    return appToken;
}
```

#### 版本 3

> [!WARNING]  
> 该版本必须提供数字联盟 ID，否则无法访问如动态详情等接口

生成方法 (C#):

```csharp
/// <summary>
/// The alphabet used for token generation.
/// </summary>
const string alphabet = "./ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
/// <summary>
/// The blob string used for token generation.
/// </summary>
const string blob = "TTBUOFQsQ0ElLUMkWDEjQSEsUyEmLDNAUy1DPFYuIy0iMUM5IzBUJFctMykhMUQ1JS1DOSUxMzhQLVMwV00sIyhSMTQsWTFDRFEwQ0RVMSQkUS0jKSMtJDhYLVQkUjEzKSQsM0BVLTQwUi00NSMsM2BXLVMlJC1DNFlNLCQ0WTEzLSQxQ0EhLEMlIjEzKFcwMz0lLiNEVzEjPSYuNDkkLFMwVixTKFktQzhXLFMsWC4jLSYtU2BTTTA0LFEuMzhTLjMhIjFDMFMsI0BVLCQkUCwzJSIsIzBSMEM8UCxELSItI2BQLUQoUy0jLFMsIyUkMFQwVk0tRCxYMTMlJC40NSEwU0RQLFMhIi0kNSMwU2BQLjNgUywjOFEsNCxTLEMwWCxULSEtIyRTLDNBIy00JFZNMUMsUDBEJFgtNC0kLDQkWC1DMFMxRCkjLVM0VixTMFgxIy0mLVMxJS0zJFQxM2BQLSQ4WTBDMFMuI0UhTSwzPFgtRDBRMDNEUS0jOFYuJDklMSQ0UzAzNSMwRDkkMTMkVSxUMFQtRCxYMTNFIyxELFYsIzUhLiQ0V00xNCxVLCM0Vy4zJFUxNCxTLFQ4Vy4jYFYxJDUjLUMwUzFDPFIsM0ElLDMsVDA0OSMuNCkmLEQkVixEMSJNLTMoUiwzLFctU0RQLiQwVTFDJSUwUykjMUMhIy0zISUsI0EjMTMwUS1UNFcxRDElLUQtJS4kNFIsIzhZTTBTYFEwQyRYLSMlIS40LFgsVDRZLUQoWTBDQFYtRCxWLjNEVDBDMFktNDUlLFQ4VS1UJFgwMzRWLDQ4UU0wQy0mLUQ4WS1TMSMsUyUiMUNAUSxULFYuI0RULiMsWDFELFMxI2BQLVM0WS4kOFcwM0RXLVMoWC0jKFExLCM0VixTNFAtRDRWLUQlJC1TJFAwNCxgYA";

/// <summary>
/// Generate a token v3 with your device code and version code.
/// </summary>
/// <param name="deviceCode">The device code.</param>
/// <param name="version">The version code.</param>
/// <returns>The generated token.</returns>
string GetTokenWithDeviceCodeAndVersionCode(string deviceCode, int versionCode)
{
    long timeStamp = DateTimeOffset.UtcNow.ToUnixTimeSeconds();

    int offset = checked((int)((timeStamp + versionCode) % 100) * 4 + 128);
    string template = blob.Substring(offset, 128);
    string internalData = Encoding.UTF8.GetString(Convert.FromBase64String(template));

    string md5DeviceCode = deviceCode.GetMD5();

    string input = $"com.coolapk.market&{internalData}&{md5DeviceCode}&{timeStamp}&{versionCode}";
    string password = input.GetBase64(true).GetMD5();
    string saltBody = $"{timeStamp:x}/{input.GetMD5()}";
    string saltBase64 = saltBody.GetBase64();
    string salt22 = saltBase64.Substring(0, 22);
    int lastIndex = alphabet.IndexOf(salt22[salt22.Length - 1]);
    if (lastIndex < 0) { throw new InvalidOperationException($"Invalid bcrypt salt character: {salt22[salt22.Length - 1]}"); }

    string bcryptSalt = $"$2y$04${salt22.Substring(0, salt22.Length - 1)}{alphabet[lastIndex & 0x30]}";
    string bcryptResult = BCrypt.Net.BCrypt.HashPassword(password, bcryptSalt);
    return $"v3{bcryptResult.GetBase64()}";
}
```

### X-App-Device

`X-App-Device` 是多个参数组合后取 `Base64` 再反转 (Token V2 及之后) 的结果，参数如下：

```
{aid}; ; ; {mac}; {manufactory}; {brand}; {model}; {buildNumber}; {oaid}
```

| 参数 | 内容 | 备注 |
| - | - | - |
| aid | Android ID | 16 位字符串 |
| aid | 数字联盟 ID | DU 开头的一串字符串 (用户相关操作或 Token V3 必选) |
| mac | MAC 地址 | 可选 |
| manufactory | 设备厂商 | 如 `OnePlus` |
| brand | 设备品牌 | 一般同 `manufactory` |
| model | 设备型号 | 如 `PLZ110` |
| buildNumber | 系统版本号 | 如 `PLZ110_16.0.10.500(CN01)` |
| oaid | 匿名设备标识符 | 各设备有所不同，可为 32 位字符串或 64 位字符串，或使用字符串 `null` 留空 |

示例：

```
8d88f1d9ca19f62d; ; ; 8d:88:f1:d9:ca:19; Microsoft Corporation; Microsoft Corporation; Surface Pro for Business 11th Edition with Intel; 10.0.26200.9168; 8d88f1d98d88f1d98d88f1d9ca19f628
```

生成方法 (C#):

```csharp
string CreateDeviceCode(string aid, string mac, string manufactory, string brand, string model, string buildNumber = "", string oaid = "null")
{
    const string random = "Random";
    string device = string.Join("; ", AndroidID == random ? RandHexString(16) : AndroidID, string.Empty, string.Empty, MAC == random ? RandMacAddress() : MAC, Manufactory, Brand, Model, BuildNumber, OAID == random ? RandOAID() : OAID);
    return device.GetBase64().Reverse();
}

string RandMacAddress()
{
    Random rand = new Random((int)DateTime.Now.Ticks);
    byte[] bytes = new byte[6];
    rand.NextBytes(bytes);
    return string.Join(":", bytes.Select(x => x.ToString("x2")));
}

string RandHexString(int length)
{
    Random rand = new Random((int)DateTime.Now.Ticks);
    byte[] bytes = new byte[length / 2];
    rand.NextBytes(bytes);
    return string.Concat(bytes.Select(x => x.ToString("x2")));
}

string RandOAID()
{
    string prefix = RandHexString(8);
    string pattern = RandHexString(8);
    string suffix = RandHexString(16);
    string normalized = $"{prefix}{pattern}{suffix}".Substring(0, 31);
    return normalized += (normalized.Sum(x => Convert.ToInt32(x.ToString(), 16)) % 16).ToString("x");
}
```

---

HTTP 首部示例：

```http
GET /apk/com.coolapk.market HTTP/1.1
Cookie: token=Token请勿公开，若泄露请立即修改密码！; username=wherewhere; uid=536381; SESSID=0576dbe9f539e72657286724daa1db2c126c2657
X-Sdk-Locale: zh-CN
X-Api-Version: 11
X-Requested-With: com.coolapk.market
X-App-Token: ac0fb7999bc7253d06d5fabc50802d4b9bf8b3ae-4c5f-4573-93d5-1b86728220290x60b0c5cb
X-App-Version: 11.2
User-Agent: Dalvik/2.1.0 (Windows NT 10.0; Win64; x64; WebView/3.0) (#Build; HUAWEI; WRT-WX9; CoolapkUWP; 10.0) +CoolMarket/11.2-2105201-universal
X-App-Id: com.coolapk.market
X-App-Code: 2105201
X-Sdk-Int: 30
X-App-Device: aaf8dfcce34f988819a9f982c4d87edf
Host: www.coolapk.com
Connection: Keep-Alive
Cache-Control: no-cache
```
