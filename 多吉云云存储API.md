# [API 介绍](https://docs.dogecloud.com/oss/api-introduction?id=api-介绍)

> 多吉云服务端 API 介绍和响应机制

为了方便合作方对在多吉云平台的资源进行方便的管理，我们提供服务端 Web API。服务端 API 很多属于敏感的操作，原则上 **所有 API
均应在业务服务端进行** 。

## [访问域名](https://docs.dogecloud.com/oss/api-introduction?id=访问域名)

多吉云 Web API 访问域名为：

```
https://api.dogecloud.com
```

不支持普通的 `http`，此域名要求全部使用 `https`。

## [响应格式](https://docs.dogecloud.com/oss/api-introduction?id=响应格式)

响应格式体现在 API 地址中的后缀部分，本文档默认使用 `JSON` 格式，如果需要其它格式，可以在 API 地址里将 `json` 修改为其他格式。

不过，我们现在只支持 `JSON` 格式。

## [错误响应](https://docs.dogecloud.com/oss/api-introduction?id=错误响应)

由于我们的 API 不是 RESTful API，所以当你的 API 请求出现错误时，除非是你的服务端与我们 API
服务端之间的网络问题，否则我们不会返回其它状态码，均响应 `200 OK`，你需要判断返回数据中的 `code` 字段来确定是否出现错误。

例如：

```json
{
  "code": 403,
  "err_code": "ERROR_PERMISSION_DENIED",
  "msg": "该视频不属于你",
  "cost": 0.014,
  "st": 1534104286
}
```

当 `code` 字段不为 `200` 时，表示请求出现错误，`err_code` 为具体错误代码，它是一个 `String` 字符串值。

### [错误代码列表](https://docs.dogecloud.com/oss/api-introduction?id=错误代码列表)

以下表格列出了部分错误代码：

| err_code                    | 说明                    |
|-----------------------------|-----------------------|
| ERROR_UNAUTHORIZED          | 未授权，需要传递 Access-Token |
| ERROR_AUTHORIZATION_FAILED  | Access-Token 验证失败     |
| ERROR_PARAMETER_MISSING     | 必要的请求参数缺失             |
| ERROR_PARAMETER_INVALID     | 请求参数格式不符合规则           |
| ERROR_FORMAT_NOT_SUPPORTED  | 输出格式不支持               |
| ERROR_INTERNAL_SERVER_ERROR | API 服务端内部错误           |
| ERROR_TOO_FREQUENTLY        | 请求过于频繁，请减小访问频率        |
| ERROR_API_NOT_FOUND         | 未找到该 API              |
| ERROR_PERMISSION_DENIED     | 没有权限进行此操作             |
| ERROR_EXT_NOT_SUPPORTED     | 不支持该文件类型              |
| ERROR_NOT_FOUND             | 找不到你要的资源              |
| ERROR_TOO_MANY_DATA         | 传递了太多的数据              |

# [API 验证机制](https://docs.dogecloud.com/oss/api-access-token?id=api-验证机制)

> 多吉云服务端 API 访问的 `AccessToken` 机制

服务端 API 很多属于敏感的操作，原则上 **所有 API 均应在业务服务端进行** 。为了验证调用方的身份和保证调用方的信息安全，多吉云服务端
API 采用 `AccessToken` 访问机制。

因此，对于不带 `AccessToken` 的请求，API 将返回 `ERROR_UNAUTHORIZED` 错误。

## [传递方法](https://docs.dogecloud.com/oss/api-access-token?id=传递方法)

调用 API 时需要同时传递 `AccessToken`，具体来说就是需要在 HTTP 请求头部增加一个 `Authorization`
字段，其值的格式为 `TOKEN <AccessToken>`，一个简单的示例如下：

```http
GET /oss/bucket/list.json?a=1&b=2&c=3 HTTP/1.1
Host: api.dogecloud.com
Authorization: TOKEN <AccessToken>
```

## [算法](https://docs.dogecloud.com/oss/api-access-token?id=算法)

`AccessToken` 的加密部分是用你的 `SecretKey` 对请求进行 `HMAC-SHA1` 加密的计算值，其具体步骤如下。

- 将 API 请求地址的 `REQUEST_URI` 与请求内容（HTTP Body）用 `\n` （换行符，是一个字符，而不是`\`+`n`）连接起来。如果该请求没有
  HTTP Body，也必须将其视为空字符串。

  ```javascript
  signStr = "/oss/bucket/list.json?a=1&b=2&c=3" + "\n" + ""
  ```

- 将得到的字符串用你的 `SecretKey` 作为密钥进行 `HMAC-SHA1` 加密签名。

  ```javascript
  sign = hmac_sha1(signStr, "YOUR_SECRET_KEY")
  ```

  **注意** 如果你使用的 `HMAC-SHA1` 算法得到的是二进制数据，需要将其转为十六进制 Hex 数据。如果是 Base64 则需要解码并转为
  Hex 。

- 将你的 `AccessKey` 与得到的加密值用 `:` 连接起来，就构成了 `AccessToken`。

  ```javascript
  accessToken = "YOUR_ACCESS_KEY" + ":" + sign
  ```

### [算法示例](https://docs.dogecloud.com/oss/api-access-token?id=算法示例)

以 Python 为例，该算法过程为：

```python
from hashlib import sha1
import hmac

AccessKey = "MY_ACCESS_KEY"
SecretKey = "MY_SECRET_KEY"

#现在我们要请求这个 API 地址
# https://api.dogecloud.com/auth/upload.json?filename=a.mp4

#那么此例需要签名的原始字符串是
signStr = "/auth/upload.json?filename=a.mp4" + "\n" + "" #(最后这个 "" 是 Body，此例不需要请求 Body，所以为空)

#对字符串进行签名
signedData = hmac.new(SecretKey.encode(), signStr.encode('utf-8'), sha1)

#获取签名字符串
sign = signedData.digest().hex()
#此例应得到 bf5ec167c882d6ffa8afa4a1d2c2ed8d622beadf

#将 AccessKey 与签名字符串连接
accessToken = AccessKey + ":" + sign
#此例应得到 MY_ACCESS_KEY:bf5ec167c882d6ffa8afa4a1d2c2ed8d622beadf

#生成最终的 Authorization 请求头值
Authorization = "TOKEN " + accessToken
```

PHP：

```php
$accessKey = "MY_ACCESS_KEY";
$secretKey = "MY_SECRET_KEY";

// 现在我们要请求这个 API 地址
// https://api.dogecloud.com/auth/upload.json?filename=a.mp4

// 那么此例需要签名的原始字符串是
$signStr = "/auth/upload.json?filename=a.mp4" . "\n" . "";
// (最后这个 "" 是 Body，此例不需要请求 Body，所以为空，如果你的请求有 Body，需设置为 Body 的内容)

// 对字符串进行签名
$sign = hash_hmac('sha1', $signStr, $secretKey);

// 生成最终的 Authorization 请求头值
$authorization = "TOKEN " . $accessKey . ":" . $sign;

```

## [简易调用函数](https://docs.dogecloud.com/oss/api-access-token?id=简易调用函数)

为了方便你使用，我们为你封装了各**服务端**语言调用多吉云 API 的简易函数，请参考。

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.util.Map;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

import org.json.JSONObject;
import org.apache.commons.codec.binary.Hex;

// 普通 API 请使用这个方法
public static JSONObject dogeAPIGet(String apiPath, Map<String, String> params) {
    StringBuilder sb = new StringBuilder();
    for (Map.Entry<String, String> hm : params.entrySet()) {
        try {
            sb.append(URLEncoder.encode(hm.getKey(), String.valueOf(StandardCharsets.UTF_8))).append('=').append(URLEncoder.encode(hm.getValue(), String.valueOf(StandardCharsets.UTF_8))).append("&");
        } catch (UnsupportedEncodingException e) {
            throw new RuntimeException(e);
        }
    }
    String bodyText = sb.toString().replace("&$", "");
    try {
        return dogeAPIGet(apiPath, bodyText, false);
    } catch (IOException e) {
        e.printStackTrace();
        throw new RuntimeException(e.getMessage());
    }
}

// 要求请求内容 Body 是一个 JSON 的 API，请使用这个方法
public static JSONObject dogeAPIGet(String apiPath, JSONObject params) {
    String bodyText = params.toString();
    try {
        return dogeAPIGet(apiPath, bodyText, true);
    } catch (IOException e) {
        e.printStackTrace();
        throw new RuntimeException(e.getMessage());
    }
}

// 无参数 API
public static JSONObject dogeAPIGet(String apiPath) {
    try {
        return dogeAPIGet(apiPath, "", true);
    } catch (IOException e) {
        e.printStackTrace();
        throw new RuntimeException(e.getMessage());
    }
}

public static JSONObject dogeAPIGet(String apiPath, String paramsText, Boolean jsonMode) throws IOException {
    // 这里返回值类型是 JSONObject，你也可以根据你的具体情况使用不同的 JSON 库并修改最下方 JSON 处理代码

    // 这里替换为你的多吉云永久 AccessKey 和 SecretKey，可在用户中心 - 密钥管理中查看
    // 请勿在客户端暴露 AccessKey 和 SecretKey，那样恶意用户将获得账号完全控制权
    String accessKey = "你的AccessKey";
    String secretKey = "你的SecretKey";

    String signStr = apiPath + "\n" + paramsText;
    String sign = "";
    try {
        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(new SecretKeySpec(secretKey.getBytes(), "HmacSHA1"));
        sign = new String(new Hex().encode(mac.doFinal(signStr.getBytes())), StandardCharsets.UTF_8); // 这里 Hex 来自 org.apache.commons.codec.binary.Hex
    } catch (NoSuchAlgorithmException e) {
        e.printStackTrace();
        throw new RuntimeException(e.getMessage());
    } catch (InvalidKeyException e) {
        e.printStackTrace();
        throw new RuntimeException(e.getMessage());
    }
    String authorization = "TOKEN " + accessKey + ':' + sign;

    URL u = new URL("https://api.dogecloud.com" + apiPath);
    HttpURLConnection conn = (HttpURLConnection) u.openConnection();
    conn.setDoOutput(true);
    conn.setRequestMethod("POST");
    conn.setRequestProperty("Content-Type", jsonMode ? "application/json" : "application/x-www-form-urlencoded");
    conn.setRequestProperty("Authorization", authorization);
    conn.setRequestProperty("Content-Length", String.valueOf(paramsText.length()));
    OutputStream os = conn.getOutputStream();
    os.write(paramsText.getBytes());
    os.flush();
    os.close();
    StringBuilder retJSON = new StringBuilder();
    if (conn.getResponseCode() == HttpURLConnection.HTTP_OK) {
        String readLine = "";
        try (BufferedReader responseReader = new BufferedReader(new InputStreamReader(conn.getInputStream(), StandardCharsets.UTF_8))) {
            while ((readLine = responseReader.readLine()) != null) {
                retJSON.append(readLine).append("\n");
            }
            responseReader.close();
        }
        JSONObject ret = new JSONObject(retJSON.toString());
        if (ret.getInt("code") != 200) {
            System.err.println("{\"error\":\"API 返回错误：" + ret.getString("msg") + "\"}");
        } else {
            JSONObject output = new JSONObject();
            JSONObject data = ret.getJSONObject("data");
            return data;
        }
    } else {
        System.err.println("{\"error\":\"网络错误：" + conn.getResponseCode() + "\"}");
    }
    return null;
}
```

举例使用：

**修改视频名称**

```java
Map<String, String> params = new HashMap<String, String>();
params.

put("vid","227068");
params.

put("name","Test");

JSONObject data = dogeAPIGet("/console/video/edit.json", params);
System.out.

println(data.toString());
```

**获取客户端上传临时密钥**

```java
String _bucket = "xinan"; // 替换为你要上传到的存储空间名称
String _key = "abc/123.jpg"; // 本次允许客户端上传的文件名，请根据当前网站用户登录状态、权限进行合理的最小化授权
// String _key = "abc/*"; // 也可以这样设置为 abc/* ，表示允许客户端上传到 abc 文件夹下的任意文件名
// String _key = "*"; // 或者设为 * 表示允许客户端上传到该存储空间内的任意文件（有安全风险，不推荐这样做）

JSONObject body = new JSONObject(); // 这里 JSONObject 来自 org.json.JSONObject
body.

put("channel","OSS_UPLOAD");
body.

append("scopes",_bucket +":"+_key);

JSONObject data = dogeAPIGet("/auth/tmp_token.json", body);
System.out.

println(data.toString());
```

# [数据格式](https://docs.dogecloud.com/oss/api-format?id=数据格式)

> 本节描述云存储 API 中使用到的数据格式

## [URLSafeBase64](https://docs.dogecloud.com/oss/api-format?id=urlsafebase64)

在任何 Web API 的使用过程中，`Base64` 作为常见编码经常出现。

但其实原版的 `Base64` 并不适合在 URL 中出现，因为它会包含 `+` 、 `/` 和 `=` 这些在 URL 中有其它含义的符号，这容易导致数据出错。

因此，根据 [RFC 4648](https://tools.ietf.org/html/rfc4648#section-5) 标准，我们需要把原版的 `Base64` 结果中的：

`+` 替换为 `-`（中划线）；

`/` 替换为 `_`（下划线）；

`=` 删掉。

## [资源标识](https://docs.dogecloud.com/oss/api-format?id=资源标识)

用于标记某个存储空间中的某个文件的标识符，格式为经过的 `URLSafeBase64` 的 `Bucket:Key`。

例如空间名 `test` 这个空间中的 `a.jpg` 这个文件

它的资源标识则为 `URLSafeBase64` 编码后的 `test:a.jpg`，即 `dGVzdDphLmpwZw`。

# [获取临时密钥](https://docs.dogecloud.com/oss/api-tmp-token?id=获取临时密钥)

> 用于获取视频云上传、云存储上传和管理使用的临时密钥（STS）

获取一个兼容 S3 各平台 SDK 的临时密钥，可用于：

- 多吉视频云的上传
- 多吉云存储的上传、管理

本接口同时也会返回使用 S3 SDK 时需要提供的 `endpoint` 和 `Bucket`
信息，如果是获取视频云上传密钥，还可以获取到视频云上传信息 `VodUploadInfo` 。

本接口获取的是带有效期的三段式（`accessKeyId`/`secretAccessKey`/`sessionToken`）临时密钥，如果需要两段式的永久 S3 兼容密钥，且
**存储量或日流量大于 10TB**，可联系客服申请。

## [接口地址](https://docs.dogecloud.com/oss/api-tmp-token?id=接口地址)

```http
POST /auth/tmp_token.json
```

## [频率限制](https://docs.dogecloud.com/oss/api-tmp-token?id=频率限制)

该接口的调用频率限制为：`80000` 次 / 天。

## [请求参数](https://docs.dogecloud.com/oss/api-tmp-token?id=请求参数)

该请求不接受 URL 参数，必须将参数以 JSON 字符串形式，作为请求主体 Body 形式传递进来，并指定请求的 `Content-Type`
为 `application/json`。

## [请求 Header](https://docs.dogecloud.com/oss/api-tmp-token?id=请求-header)

该请求需要鉴权，HTTP 请求头部需要有一个 `Authorization`
字段，鉴权方法请参考 [API 验证机制](https://docs.dogecloud.com/api-access-token)

## [请求主体](https://docs.dogecloud.com/oss/api-tmp-token?id=请求主体)

请求主体 Body 是 JSON 字符串，包含下列字段，其中 `*` 为必需字段。

| 参数名          | 类型     | 说明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|--------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| channel`*`   | String | 获取的临时密钥的类型，可以为以下值： `VOD_UPLOAD`：视频云上传用，获得的密钥只有单次上传、单个视频文件的上传权限，无法在多次上传中重复使用； `OSS_UPLOAD`：云存储上传用，获得的密钥只有上传权限，无文件管理权限，设置路径前缀后可以在有效期内多次使用； `OSS_FULL`：云存储全功能密钥，可以上传也可以管理、删除文件，仅限服务端使用，请严格确保客户端不会获得此类密钥； `OSS_CUSTOM`：云存储自定义权限的密钥，可以自定义该密钥有哪些 API 的权限                                                                                                                                                                                                                                                                                                                                                                                |
| ttl          | Int    | 获取的临时密钥有效期，单位：秒，范围 0 ~ 7200，默认 7200                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| vodConfig    | Object | 视频云参数，密钥类型为 `VOD_UPLOAD` 时必须传递。为一个对象，例如：`{"vn":"Video","filename":"a.mp4"}`，具体支持的字段见下方补充表格                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| scopes       | Array  | 云存储范围参数，密钥类型为 `OSS_UPLOAD` / `OSS_FULL` / `OSS_CUSTOM` 时必须传递。表示生成的密钥生效的范围，为一个字符串数组，其中每个字符串表示一个允许的范围，例如 `['mybucket:abc/123.jpg','mybucket2:efg/*']`，其中单个字符串支持以下几种格式： **`\*`**：表示允许对所有存储空间的所有文件进行操作，不支持 `OSS_UPLOAD` 类型的密钥。这样生成的密钥，请不要暴露给客户端。如果使用这种格式，则不能有其它格式，即 `scopes` 内容必须为 `['*']`；**`mybucket`**：表示允许对 `mybucket` 这个存储空间进行上传或操作；**`mybucket:abc/def/\*`**：表示允许对 `mybucket` 存储空间里，以 `abc/def/` 为前缀的文件进行上传或操作，一般用于客户端上传，限定用户只能上传到某个文件夹内的情况；**`mybucket:abc/def/123.jpg`**：表示允许对 `mybucket` 存储空间里的 `abc/def/123.jpg` 进行上传或操作，一般用于客户端上传，确定单次只上传一个文件的情况。如果密钥需要交给客户端使用（上传），请严格执行最小授权原则，将 `scopes` 限制到最小的范围，如具体的单个文件名（上面列出的第 4 种格式） |
| allowActions | Array  | 云存储自定义权限参数，密钥类型为 `OSS_CUSTOM` 时必传，为一个字符串数组，表示获得的密钥有进行哪些操作的权限，例如： `['GetBucket','PutObject']` ，获取到的密钥将只有进行这些操作的权限。 密钥类型为 `OSS_UPLOAD` 时也可以传递该参数，表示除了上传权限以外，还额外允许这些权限。                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

如果是获取视频云的上传临时密钥（类型为 `VOD_UPLOAD`），则 `vodConfig` 必传，其支持的字段有，其中 `*` 为必需字段：

| 字段名            | 类型       | 说明                                                 |
|----------------|----------|----------------------------------------------------|
| filename`*`    | `String` | 上传原始文件名。主要用于获取扩展名，所以你也可以随机生成，但是扩展名请保持正确，如 `a.mp4`  |
| vn`*`          | `String` | 上传后的视频名                                            |
| callbackString | `String` | 上传、转码成功时，多吉云请求你的回调地址时，传递的自定义字符串值                   |
| sizelimit      | `Int`    | 使用得到的 uploadToken 上传文件的大小限制，单位是字节，默认无限制            |
| cid            | `Int`    | 视频上传后的分组 ID，该参数涉及到转码、水印等使用哪个模板。默认为`未分组`，会使用全局设置的模板 |
| transpolicy    | `Int`    | 指定转码模板 ID，将覆盖分组设置                                  |
| waterpolicy    | `Int`    | 指定水印模板 ID，将覆盖分组设置                                  |
| intercutpolicy | `Int`    | 指定插播模板 ID，将覆盖分组设置                                  |
| playpolicy     | `Int`    | 指定播控模板 ID，将覆盖分组设置                                  |
| playerpolicy   | `Int`    | 指定播放器 ID，将覆盖分组设置                                   |
| c1             | `String` | 视频自定义值 c1                                          |
| c2             | `String` | 视频自定义值 c2                                          |
| c3             | `String` | 视频自定义值 c3                                          |
| c4             | `String` | 视频自定义值 c4                                          |
| c5             | `String` | 视频自定义值 c5                                          |

## [响应字段](https://docs.dogecloud.com/oss/api-tmp-token?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名           | 类型       | 说明                                                                                                                                                                                                                                                  |
|---------------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Credentials   | `Object` | 用于上传或管理的临时密钥对象，包含 `accessKeyId`、`secretAccessKey`、`sessionToken` 三个字段，可供任意兼容 S3 对象存储协议的 SDK 使用                                                                                                                                                      |
| ExpiredAt     | `Int`    | 密钥失效的 Unix 时间戳                                                                                                                                                                                                                                      |
| Buckets       | `Array`  | 一个对象构成的数组，包含授权范围内的每个存储空间的信息。其中单个对象的： `s3Bucket` 字段是使用 S3 SDK 时需要用到的 `Bucket` 参数，是云存储底层提供商的存储 Bucket 名称； `s3Endpoint` 字段是使用 S3 SDK 时需要用到的 `Endpoint` 参数，是云存储底层提供商的访问地址。 对于云存储产品而言，每个存储空间创建后，除非主动申请迁移，否则 `s3Bucket` 和 `s3Endpoint` 信息是固定的，你可以直接保存下来使用 |
| VodUploadInfo | `Object` | 如果是获取视频云的上传临时密钥（类型为 `VOD_UPLOAD`），则会有此字段。视频上传信息，具体属性见下方补充表格                                                                                                                                                                                         |

如果是获取视频云的上传临时密钥（类型为 `VOD_UPLOAD`），则有 `VodUploadInfo` 对象属性，其属性包含：

| 属性名        | 类型       | 说明                                  |
|------------|----------|-------------------------------------|
| did        | `String` | 表示此次视频上传的上传 ID，可用于客户端在上传完成后查询视频的 ID |
| key        | `String` | 此次上传的目标 Key                         |
| s3Bucket   | `String` | 调用上传 SDK 时需要提供的 s3Bucket 值          |
| s3Endpoint | `String` | 调用上传 SDK 时需要提供的 s3Endpoint 值        |

## [示例](https://docs.dogecloud.com/oss/api-tmp-token?id=示例)

### [视频云客户端上传](https://docs.dogecloud.com/oss/api-tmp-token?id=视频云客户端上传)

获取一个多吉云 **视频云** 上传临时密钥，上传后的视频名称为 `测试视频`，上传原始文件名为 `a.mp4`：

```http
POST /auth/tmp_token.json
Host: api.dogecloud.com
Content-Type: application/json
Authorization: 需要鉴权

{"channel":"VOD_UPLOAD","vodConfig":{"filename":"a.mp4","vn":"测试视频"}}
```

响应结果示例：

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "Credentials": {
      "accessKeyId": "AKIDy9r9a6F6x512Jz6FHSxGilD8vrfEv3vV1aOELpbAGICSyRCjQaS12lO9hSvCoy6e",
      "secretAccessKey": "q94LYCegllV0B3iQk7yASIkYcMhpPrWVw34dAPlasQo=",
      "sessionToken": "SQNCxPyYd2pvAbNzgYLE4JkTIZhpSaks40101cc36249612d0b66efef46b4a2d8tFg48FJHec3NDQG5DAFIwAX_mUFOUqlbJGO6j6aSM36Tl_Ad1kv6hO1puxUmaY3_XdG-uRpdp7EUWTSA6CzzpRc4RejGAT1DLCMTdO8ASDn4tXk6z5tZ3wSety3Ak0u4WJYfuinam_nRPsML5LwM0R41bnfCAve2xhXH1_YGSqycXNPBlVGDvrAzHw9uLbSvLXC_6cpcxGA7qwmszCGr33xz0T9G3YYQjNzV61NAZzsxvsvnwQt04U84ptP8BlWiIzwD92Cy4x7wZKJC7Cv6mi9nOrYcEv9Ag6o0lcmUFueT1Y4oPuv5CZp9CffbruN2W4oDsQeh_E5D83IKzmxA5ZoujWDHzhAsjPft4v2uKxHsiyextamsdwh-1tKN9XDfsfeJhYi677H-gZ05-xyRNXuIc-NeptU9cOzCWHFTPyeEXJC-DPRR9AAqIJbdENyRPvakyzFhW78reCNG_byIMIdxtd2kJj7wblweNRl0mSzolsYmKwNUlZyFQh5ydT6kVPIA59YLBQ_PLSnMhhp_ndVapZfvjydQDHbr7x7db6QM_jXDu5TfXDo93uOeqkgk6YprB-yYDLBPE1FTxFlFcOEhMZqn_s4muPb-bhW7ea0"
    },
    "ExpiredAt": 1594901103,
    "VodUploadInfo": {
      "did": "2068af7b94101bbc7a9b487f1b30a855",
      "key": "vtemp/1/origin/20200716/180502_2068af7b94101bbc7a9b487f1b30a855.mp4",
      "s3Bucket": "videoupload-123456789",
      "s3Endpoint": "https://cos.ap-guangzhou.myqcloud.com"
    }
  },
  "cost": 0.066,
  "st": 1594893903
}
```

### [云存储客户端上传](https://docs.dogecloud.com/oss/api-tmp-token?id=云存储客户端上传)

获取一个上传到多吉云 **云存储** 的存储空间 `mybucket`，文件名 `filename.jpg` 的临时密钥：

```http
POST /auth/tmp_token.json
Host: api.dogecloud.com
Content-Type: application/json
Authorization: 需要鉴权

{"channel":"OSS_UPLOAD","scope":["mybucket:filename.jpg"]}
```

响应结果示例：

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "Credentials": {
      "accessKeyId": "AKIDan8eEZThsaiv_gQORWkMV1ZrAXUSOyc4uxiSDA_B-1DEKo48X8KlkN0CJNRDtDxi",
      "secretAccessKey": "vMeEwGkPzUcc9oUnhsJYKRDLXaUxoX5ZIzUVHdFzwhs=",
      "sessionToken": "RRLyGBPlwG0ukVaVS7N0YLmHSXDk4v3wc64dda406cc048429d9cc5739af7d0b74Y7FSxvFNBes6lh_In0OoaGyYoTg8NuRJm_-xzFgezEAhxQpDF-Fk6PM6mlLaKdcniyGXyaOz7dVjCnAqfYZP7BWZwPA4kY_7TJOzYRkl_-rr4cFqtNFDwKPD7k10ZlHUpVZR32VJpEhrmV1Wvpn1lzMOTIlQJ4JeZ7sApNhnG4o3BpzJDLU1KW0BcrjhFnJNH-FNjxO6EDsZWDhENMSNbjjIi8JneM2COzbQ4CoFfZzgEsJnBp4f3Tcau432QWZI4pYVQHwz-dACDKh6rz_AA8IZtCED5oYEtn1bctod3ho8r4e4dkG3962IUEngaM2XnohHtJlBbImcR6KcbdZTyJYh909UO4k2pQU_Inc4hKkpsLWCY_NQe9xOVDFODFVzjIZgBDTQaH_5Nz_cStBrjAk24a3btDY76ohM81aTp6UA8VctIXDc1V0boOBqV3s3BM2VmB4srmFCeeOf0Bvja8ce6ctDdmhe6MBDDNrTWU"
    },
    "ExpiredAt": 1590433848,
    "Buckets": [
      {
        "name": "mybucket",
        "s3Bucket": "s-cd-1-mybucket-1258813047",
        "s3Endpoint": "https://cos.ap-chengdu.myqcloud.com"
      }
    ]
  },
  "cost": 0.067,
  "st": 1590426648
}
```

### [云存储服务端管理](https://docs.dogecloud.com/oss/api-tmp-token?id=云存储服务端管理)

获取一个多吉云 **云存储** 完全管理权限的临时密钥，一般用于服务端管理资源使用，严禁客户端使用：

```http
POST /auth/tmp_token.json
Host: api.dogecloud.com
Content-Type: application/json
Authorization: 需要鉴权

{"channel":"OSS_FULL","scope":["*"]}
```

响应结果示例：

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "Credentials": {
      "accessKeyId": "AKIDBxOd0HT59ZsIprGNwzQ3NMgQlgcrdJoy4jqKTVzwQtH_qqBVWR_aQh9OWg9zgooF",
      "secretAccessKey": "JTkpb36G2FismX9pSK0rIWzMlR1Ysej9itFc2jU2Zi0=",
      "sessionToken": "RRLyGBPlwG0ukVaVS7N0YLmHSXDk4v3w1ca7836b5357839ee6528d832784acf14Y7FSxvFNBes6lh_In0OoccJcHvSG2GNgrxvueaZwBiv-QVmDIQjr8ZmLmduv8-h5Vedrr9DpsI44tU8UpPcDBAKI02CKK27fGaiGRoTJJ79JrkEb1lM7zPM6IX0ninVCCPikHcBXFq-DFS1qCzx0DZpiUXCl62Z742NCnZK5kjVE25Zb3QgVhsgi4xqU3wRb6uQXYwyyzxJRX8WcQlC9ejAM1gfBBmfxmLqw927IiirIE0p6FRfxx7GWLBh61wC0yLSqqCa_SX8_MkRRAdQ8g"
    },
    "ExpiredAt": 1590434615,
    "Buckets": [
      {
        "name": "xinan",
        "s3Bucket": "s-cd-1-xinan-1258813047",
        "s3Endpoint": "https://cos.ap-chengdu.myqcloud.com"
      },
      {
        "name": "wpblog2",
        "s3Bucket": "s-sh-1-wpblog2-1258813047",
        "s3Endpoint": "https://cos.ap-shanghai.myqcloud.com"
      }
    ]
  },
  "cost": 0.061,
  "st": 1590427415
}
```

# 存储空间

## [获取存储空间列表](https://docs.dogecloud.com/oss/api-bucket-list?id=获取存储空间列表)

> 用于获取你的所有存储空间列表

### [接口地址](https://docs.dogecloud.com/oss/api-bucket-list?id=接口地址)

```http
GET /oss/bucket/list.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-bucket-list?id=频率限制)

该接口针对每个用户的调用频率限制为：`300` 次 / 分钟。

### [请求参数](https://docs.dogecloud.com/oss/api-bucket-list?id=请求参数)

无。

### [请求示例](https://docs.dogecloud.com/oss/api-bucket-list?id=请求示例)

```http
GET /oss/bucket/list.json
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:59bf755ee1d0593d1ed5253691652ddcf3607eae
```

### [响应字段](https://docs.dogecloud.com/oss/api-bucket-list?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名     | 类型      | 说明                         |
|---------|---------|----------------------------|
| buckets | `Array` | 存储空间列表数据，单个存储空间数据每个属性说明见下表 |

| 属性名    | 类型       | 说明                                                        |
|--------|----------|-----------------------------------------------------------|
| name   | `String` | 存储空间名称                                                    |
| ctime  | `Int`    | 存储空间创建时间戳                                                 |
| region | `Int`    | 存储空间所在的区域 `0`: 上海（华东） `1`: 北京（华北） `2`: 广州（华南） `3`: 成都（西南） |
| config | `Object` | 空间基本配置                                                    |
| space  | `Int`    | 容量（单位：字节，非实时，延迟约 1 小时）                                    |

### [响应内容示例](https://docs.dogecloud.com/oss/api-bucket-list?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "buckets": [
      {
        "name": "video",
        "ctime": 1546510930,
        "ctimetext": "2019-01-03 18:22:10",
        "region": 0,
        "config": {},
        "space": 42024542950176
      },
      {
        "name": "image",
        "ctime": 1546515963,
        "ctimetext": "2019-01-03 19:46:03",
        "region": 0,
        "config": {},
        "space": 74772322605
      }
    ]
  },
  "cost": 0.014,
  "st": 1546517917
}
```

## [创建存储空间](https://docs.dogecloud.com/oss/api-bucket-create?id=创建存储空间)

> 用于创建一个建存储空间

### [接口地址](https://docs.dogecloud.com/oss/api-bucket-create?id=接口地址)

```http
GET /oss/bucket/create.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-bucket-create?id=频率限制)

该接口本身没有调用频率限制，但每个用户最多创建 `10` 个存储空间。

### [请求参数](https://docs.dogecloud.com/oss/api-bucket-create?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名          | 类型       | 说明                                                             |
|--------------|----------|----------------------------------------------------------------|
| name`*`      | `String` | 存储空间名称，由 4 ~ 30 个字符组成 ，可包含字母、数字、中划线                            |
| region       | `Int`    | 存储空间所在的区域 `0`: 上海（华东） `1`: 北京（华北） `2`: 广州（华南） `3`: 成都（西南）      |
| service_type | `String` | 测试加速域名的加速类型，`web` 网页/小文件（默认），`downlaod` 大文件下载分发，`media` 视频在线播放 |

### [请求示例](https://docs.dogecloud.com/oss/api-bucket-create?id=请求示例)

在广州（华南）区域创建一个名为 `test` 的存储空间：

```http
GET /oss/bucket/create.json?name=test&region=2
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:ff0ccf63fb3eda9782b89bc78b82d331af9bbac0
```

### [响应字段](https://docs.dogecloud.com/oss/api-bucket-create?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段判断错误原因。

### [响应内容示例](https://docs.dogecloud.com/oss/api-bucket-create?id=响应内容示例)

```json
{
  "code": 400,
  "msg": "该名称已经存在",
  "cost": 0.008,
  "st": 1546533916
}
```

## [删除存储空间](https://docs.dogecloud.com/oss/api-bucket-delete?id=删除存储空间)

> 用于删除一个建存储空间

该接口将直接删除一个存储空间和 **空间内的所有文件，无法恢复，请谨慎**。

### [接口地址](https://docs.dogecloud.com/oss/api-bucket-delete?id=接口地址)

```http
GET /oss/bucket/delete.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-bucket-delete?id=频率限制)

该接口针对每个用户的调用频率限制为：`300` 次 / 分钟。

### [请求参数](https://docs.dogecloud.com/oss/api-bucket-delete?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名     | 类型       | 说明         |
|---------|----------|------------|
| name`*` | `String` | 要删除的存储空间名称 |

### [请求示例](https://docs.dogecloud.com/oss/api-bucket-delete?id=请求示例)

删除名为 `test` 的存储空间：

```http
GET /oss/bucket/delete.json?name=test
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:76bf2c460578c2bb9a9f761d2bee33a010bfcb90
```

### [响应字段](https://docs.dogecloud.com/oss/api-bucket-delete?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段判断错误原因。

### [响应内容示例](https://docs.dogecloud.com/oss/api-bucket-delete?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.488,
  "st": 1546584082
}
```

# 上传相关

## [简单上传](https://docs.dogecloud.com/oss/api-upload-put?id=简单上传)

> 用于在服务端上传小文件

你可以调用我们的 API 直接在你服务端上传一些 10MB 以内的小文件。

### [接口地址](https://docs.dogecloud.com/oss/api-upload-put?id=接口地址)

```http
POST /oss/upload/put.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-upload-put?id=频率限制)

该接口针对每个用户的调用频率限制为：`10000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-upload-put?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名       | 类型       | 说明        |
|-----------|----------|-----------|
| bucket`*` | `String` | 目标存储空间名称  |
| key`*`    | `String` | 文件存储的 Key |

### [请求头](https://docs.dogecloud.com/oss/api-upload-put?id=请求头)

本请求可以携带一些简单的请求头来控制上传后文件的元数据：

| 请求头                 | 说明                                 |
|---------------------|------------------------------------|
| Cache-Control       | 缓存指令，将作为文件元数据保存                    |
| Content-Disposition | 文件名称，将作为文件元数据保存                    |
| Content-Encoding    | 文件编码，将作为文件元数据保存                    |
| Expires             | 缓存过期时间指令，将作为文件元数据保存                |
| Content-Length      | 文件大小，默认自动获取，如果你指定了，则只会上传你指定长度部分的内容 |
| Content-Type        | 文件 MIME 类型，如果不传递此请求头，默认自动判断        |

### [请求主体](https://docs.dogecloud.com/oss/api-upload-put?id=请求主体)

请求主体 Body 即是文件内容本身。

本接口只支持 10MB 以内的小文件上传，大文件请采用其他方式。

### [请求示例](https://docs.dogecloud.com/oss/api-upload-put?id=请求示例)

上传一个简单的 JSON 文件：

```http
POST /oss/upload/put.json?bucket=xinan&key=a.json
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:d94d4e9bae16a9ca903622d5ab2d19c3cbb72e53

{"www":1}
```

本接口也支持 PUT 请求上传，PUT 与 POST 请求的唯一区别是，POST 需要将请求主体 Body
加入 [鉴权](https://docs.dogecloud.com/oss/api-access-token)，而 PUT 不需要，使用空字符串 "" 即可。

### [响应字段](https://docs.dogecloud.com/oss/api-upload-put?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名    | 类型       | 说明       |
|--------|----------|----------|
| bucket | `String` | 存储空间名    |
| key    | `String` | 文件路径 Key |
| md5    | `String` | 文件的 MD5  |

### [响应内容示例](https://docs.dogecloud.com/oss/api-upload-put?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "bucket": "xinan",
    "key": "a.json",
    "md5": "b2ee3178e58332793b4fc3f723788320"
  },
  "cost": 0.248,
  "st": 1583786788
}
```

## [上传 Token（旧版）](https://docs.dogecloud.com/oss/api-upload-token?id=上传-token（旧版）)

> 用于云存储上传 uploadToken 的获取

在上传文件的全过程中，第一步就是服务端获取上传用的 `uploadToken`。

类似于七牛云等云存储厂商，区别在于我们的 `uploadToken` 可以直接通过本接口获取，而不是自己生成。

### [接口地址](https://docs.dogecloud.com/oss/api-upload-token?id=接口地址)

```http
POST /oss/upload/auth.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-upload-token?id=频率限制)

无。

### [请求参数](https://docs.dogecloud.com/oss/api-upload-token?id=请求参数)

该请求不接受 URL 参数，必须将参数以 JSON 字符串形式，作为请求主体 Body 形式传递进来，并指定请求的 `Content-Type`
为 `application/json`。

### [请求主体](https://docs.dogecloud.com/oss/api-upload-token?id=请求主体)

请求主体 Body 是 JSON 字符串，包含下列参数，其中 `*` 为必需参数。

| 参数名         | 类型       | 说明                                                                                                                                                                                                                                                         |
|-------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| scope`*`    | `String` | 指定上传的目标资源空间 Bucket 和资源键 Key（最大为 750 字节）。有三种格式： `<bucket>`，表示允许用户上传文件到指定的存储空间 `bucket`。在这种格式下文件只能新增，若已存在同名资源（且文件内容（Hash）不一致），上传会失败；若已存在资源的内容（Hash）一致，则上传会返回成功`<bucket>:<key>`，表示只允许用户上传指定 `key` 的文件。在这种格式下文件默认允许修改，若已存在同名资源则会被覆盖。支持通配符 `*`，用于表示只允许上传指定前缀的文件 |
| deadline`*` | `Int`    | 上传凭证有效截止时间。Unix时间戳，单位为秒。该截止时间为上传完成后，在多吉云存储空间生成文件的校验时间，而非上传的开始时间，一般建议设置为上传开始时间 + 3600s，用户可根据具体的业务场景对凭证截止时间进行调整                                                                                                                                              |

Key必须采用 utf-8 编码，使用非 utf-8 编码的资源名访问时会报错。

### [请求示例](https://docs.dogecloud.com/oss/api-upload-token?id=请求示例)

获取一个上传到存储空间 `mybucket`，文件名 `filename.jpg` 的 uploadToken，其有效期至 `1534130944`：

```http
POST /oss/upload/auth.json
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:61efac631b574c632c71596368ab31d42d0b0dc4

{"scope":"mybucket:filename.jpg","deadline":1534130944}
```

### [响应字段](https://docs.dogecloud.com/oss/api-upload-token?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名         | 类型       | 说明                   |
|-------------|----------|----------------------|
| uploadToken | `String` | 产生的用于上传的 uploadToken |

### [响应内容示例](https://docs.dogecloud.com/oss/api-upload-token?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "uploadToken": "JogktPcIkO_4jWQiu02DLv1_1dW-Evx5atniRJyx:2hIX81MiPnHhU6eer97XRiZxWu4=:eyJzY29wZSI6InZpZGVvZmlsZTp2dGVtcC8xL29yaWdpbi8yMDE4MDgxMy8wOTM2MDlfY2U0YWIzZmFjY2ZiNTcwOGZlMGEzMjQwM2ZkNDIxNjgubXA0IiwiZGVhZGxpbmUiOjE1MzQxMzQ5NjksImNhbGxiYWNrVXJsIjoiaHR0cHM6Ly9hcGkuZG9nZWNsb3VkLmNvbS9jYWxsYmFjay91cGxvYWQuanNvbiIsImNhbGxiYWNrQm9keSI6InNpZ249ZmYwYTViMDk4N2U3MTM2YTljOWQzYzJmMTQ2OCZrZXk9dnRlbXAvMS9vcmlnaW4vMjAxODA4MTMvMDkzNjA5X2NlNGFiM2ZhY2NmYjU3MDhmZTBhMzI0MDNmZDQyMTY4Lm1wNCZjb25maWc9e1widm5cIjpcIlxcdTZkNGJcXHU4YmQ1XFx1ODljNlxcdTk4OTFcIixcInR5cGVcIjpcInZcIn0mZnNpemU9JChmc2l6ZSkmZW5kPWNvbnNvbGUifQ=="
  },
  "cost": 0.005,
  "st": 1534123744
}
```

## [抓取远程资源](https://docs.dogecloud.com/oss/api-fetch?id=抓取远程资源)

> 用于异步第三方资源抓取

从指定 URL 抓取资源，并将该资源存储到指定空间中。每次只抓取一个文件，抓取时可以指定保存空间名和最终资源名。

目前该 API 仅支持广州（华南）地域的存储空间，暂不支持其它地域，正在持续完善中...

### [接口地址](https://docs.dogecloud.com/oss/api-fetch?id=接口地址)

```http
POST /oss/fetch.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-fetch?id=频率限制)

该接口针对每个用户的调用频率限制为：`86400` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-fetch?id=请求参数)

该请求不接受 URL 参数，必须将参数以 JSON 字符串形式，作为请求主体 Body 形式传递进来，并指定请求的 `Content-Type`
为 `application/json`。

### [请求主体](https://docs.dogecloud.com/oss/api-fetch?id=请求主体)

请求主体 Body 是 JSON 字符串，包含下列参数，其中 `*` 为必需参数。

| 参数名         | 类型       | 说明                            |
|-------------|----------|-------------------------------|
| url`*`      | `String` | 需要抓取的 URL，支持设置多个，以 `;` 分隔     |
| bucket`*`   | `String` | 目标存储空间名称                      |
| key         | `String` | 文件存储的 Key，不传则使用文件 Hash 作为 Key |
| callbackurl | `String` | 回调 URL                        |

### [失败回调](https://docs.dogecloud.com/oss/api-fetch?id=失败回调)

任务失败时，也会请求 `callbackurl` 进行回调，此时会回调一个 JSON，包含 `code` 错误码和 `err` 错误内容。

同时还有 `callbackbody` 字段原样回调。

```json
{
  "callbackurl": "<callbackurl>",
  "callbackbody": "<callbackbody>",
  "callbackbodytype": "<callbackbodytype>",
  "err": "<err>",
  "code": "<code>"
}
```

### [请求示例](https://docs.dogecloud.com/oss/api-fetch?id=请求示例)

抓取 `https://vsmall.s2.dogecdn.com/peppa.mp4` 并保存到存储空间 `dogetest` 的名为 `peppa.mp4` 的文件：

```http
POST /oss/fetch.json
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:e42eecafcba3a8980532bae0be1b09ce75a51da6

{"url":"https://vsmall.s2.dogecdn.com/peppa.mp4","key":"peppa.mp4","bucket":"dogetest"}
```

### [响应字段](https://docs.dogecloud.com/oss/api-fetch?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名  | 类型       | 说明                                               |
|------|----------|--------------------------------------------------|
| id   | `String` | 任务 ID，可用于查询进度                                    |
| wait | `Int`    | 当前任务前面的排队任务数量，`0` 表示当前任务正在进行，`-1` 表示任务已经至少被处理过一次 |

### [响应内容示例](https://docs.dogecloud.com/oss/api-fetch?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "id": "eyJ6b25lIjoiejEiLCJxdWV1ZSI6IlNJU1lQSFVTLUpPQlMtVjMiLCJwYXJ0X2lkIjoxOCwib2Zmc2V0Ijo0MjYxMTR9",
    "wait": 1
  },
  "cost": 0.109,
  "st": 1546793253
}
```

## [查询远程抓取进度](https://docs.dogecloud.com/oss/api-fetch-query?id=查询远程抓取进度)

> 用于查询异步第三方资源抓取的进度

### [接口地址](https://docs.dogecloud.com/oss/api-fetch-query?id=接口地址)

```http
GET /oss/fetch/query.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-fetch-query?id=频率限制)

该接口针对每个用户的调用频率限制为：`86400` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-fetch-query?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名   | 类型       | 说明           |
|-------|----------|--------------|
| id`*` | `String` | 添加任务时获取到的 ID |

### [请求示例](https://docs.dogecloud.com/oss/api-fetch-query?id=请求示例)

查询任务 ID `eyJ6b25lIjoiejEiLCJxdWV1ZSI6IlNJU1lQSFVTLUpPQlMtVjMiLCJwYXJ0X2lkIjo1OSwib2Zmc2V0Ijo0MjU0MDh9` 的进度情况：

```http
GET /oss/fetch/query.json?id=eyJ6b25lIjoiejEiLCJxdWV1ZSI6IlNJU1lQSFVTLUpPQlMtVjMiLCJwYXJ0X2lkIjo1OSwib2Zmc2V0Ijo0MjU0MDh9
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:a81546bcc5efc88fcb3d86b7a559bc7b5bc822a6
```

### [响应字段](https://docs.dogecloud.com/oss/api-fetch-query?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名  | 类型       | 说明                                                    |
|------|----------|-------------------------------------------------------|
| id   | `String` | 任务 ID                                                 |
| wait | `Int`    | 当前任务前面的排队任务数量，`0` 表示当前任务正在进行，`-1` 表示任务已经至少被处理过一次（已完成） |

### [响应内容示例](https://docs.dogecloud.com/oss/api-fetch-query?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "id": "eyJ6b25lIjoiejEiLCJxdWV1ZSI6IlNJU1lQSFVTLUpPQlMtVjMiLCJwYXJ0X2lkIjo1OSwib2Zmc2V0Ijo0MjU0MDh9",
    "wait": -1
  },
  "cost": 0.098,
  "st": 1546793247
}
```

# 文件资源

## [获取文件列表](https://docs.dogecloud.com/oss/api-file-list?id=获取文件列表)

> 用于获取指定存储空间的文件列表

分页获取指定存储空间的文件列表，一次最多可以获取 1000
个。如果一次没有获取完所有文件，下次获取时，提供本次获取的最后一个文件名作为 `continue` 参数，即可继续获取。

### [接口地址](https://docs.dogecloud.com/oss/api-file-list?id=接口地址)

```http
GET /oss/file/list.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-list?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-list?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名       | 类型       | 说明                                 |
|-----------|----------|------------------------------------|
| bucket`*` | `String` | 存储空间的名称。                           |
| limit     | `Int`    | 一次获取的文件数，范围 `1` - `1000`，默认 `1000` |
| continue  | `String` | 上次获取的最后一个文件名，作为本次获取的起点信息           |
| prefix    | `String` | 指定前缀，只有文件名匹配该前缀的文件会被列出             |

### [请求示例](https://docs.dogecloud.com/oss/api-file-list?id=请求示例)

获取存储空间 `test` 中以 `aimg/` 开头的文件列表：

```http
GET /oss/file/list.json?bucket=test&prefix=aimg/
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:0971069ef4b88a35b61c2b842e88cfa3f616d47d
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-list?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名      | 类型       | 说明                                   |
|----------|----------|--------------------------------------|
| continue | `String` | 还有剩余文件则返回本次获取的最后一个文件名，可以作为下一次获取的参数传入 |
| files    | `Array`  | 本次获取到的文件列表，单个文件数据每个属性说明见下表           |

| 属性名      | 类型       | 说明                                   |
|----------|----------|--------------------------------------|
| key      | `String` | 文件名                                  |
| hash     | `String` | 文件的 Hash 值，用于避免重复                    |
| fsize    | `Int`    | 文件大小（单位：字节）                          |
| mimeType | `String` | 文件的 MIME 类型                          |
| putTime  | `Int`    | 最后修改时间（单位：100 纳秒）                    |
| status   | `Int`    | 文件的存储状态，即禁用状态和启用状态，`0` 表示启用，`1` 表示禁用 |
| time     | `String` | 最后修改时间的可读字符串                         |

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-list?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "files": [
      {
        "key": "aimg/abc.1.jpg",
        "hash": "FtxinwLNnzp0X6SOI0g9zr6dAFBj",
        "fsize": 238583,
        "mimeType": "image/jpeg",
        "putTime": 15420014644462368,
        "status": 0,
        "time": "2018-11-12 13:44:24"
      },
      {
        "key": "aimg/abc.2.jpg",
        "hash": "FiRjpFYC4KgezcTLYFV3PPatIfOW",
        "fsize": 100677,
        "mimeType": "image/jpeg",
        "putTime": 15420014644190164,
        "status": 0,
        "time": "2018-11-12 13:44:24"
      }
    ]
  },
  "cost": 0.179,
  "st": 1546609295
}
```

# [移动文件 / 重命名](https://docs.dogecloud.com/oss/api-file-move?id=移动文件-重命名)

> 用于在同区域内的同一存储空间内或不同存储空间间移动或重命名文件

将源空间的指定资源移动到目标空间，或在同一空间内对资源重命名。

### [接口地址](https://docs.dogecloud.com/oss/api-file-move?id=接口地址)

```http
POST /oss/file/move.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-move?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-move?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名     | 类型       | 说明                                                               |
|---------|----------|------------------------------------------------------------------|
| src`*`  | `String` | 待移动资源的 [资源标识](https://docs.dogecloud.com/oss/api-format?id=资源标识) |
| dest`*` | `String` | 要移动到的 [资源标识](https://docs.dogecloud.com/oss/api-format?id=资源标识)  |
| force   | `Int`    | 如果目标文件存在是否覆盖 `0`（默认）不覆盖，`1` 覆盖                                   |

### [请求示例](https://docs.dogecloud.com/oss/api-file-move?id=请求示例)

将存储空间 `test` 中的文件 `a.jpg` 移动到存储空间 `image` 中的 `b.jpg` 文件：

```http
POST /oss/file/move.json
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:28c6ad842598f19aa30c90eba6d92b353bcefb68

src=dGVzdDphLmpwZw&dest=aW1hZ2U6Yi5qcGc
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-move?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

### [响应错误码](https://docs.dogecloud.com/oss/api-file-move?id=响应错误码)

本接口有一些非公共的错误码，会出现在 `code` 不为 `200` 时的 `err_code` 字段：

| err_code                    | 说明       |
|-----------------------------|----------|
| ERROR_MOVE_CROSS_REGION     | 无法跨区域移动  |
| ERROR_MOVE_SRC_NOT_EXISTS   | 待移动资源不存在 |
| ERROR_MOVE_DEST_EXISTS      | 目标资源已存在  |
| ERROR_INTERNAL_SERVER_ERROR | 内部错误     |

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-move?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.3,
  "st": 1546711896
}
```

## [删除文件](https://docs.dogecloud.com/oss/api-file-delete?id=删除文件)

> 用于删除指定存储空间的一个或多个文件

### [接口地址](https://docs.dogecloud.com/oss/api-file-delete?id=接口地址)

```http
POST /oss/file/delete.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-delete?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-delete?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名       | 类型       | 说明      |
|-----------|----------|---------|
| bucket`*` | `String` | 存储空间的名称 |

### [请求主体](https://docs.dogecloud.com/oss/api-file-delete?id=请求主体)

请求主体 Body 为一个字符串数组的 `JSON` 字符串，表示要删除的资源名称列表。

### [请求示例](https://docs.dogecloud.com/oss/api-file-delete?id=请求示例)

删除空间 `test` 中的 `a.mp4` 和 `b.mp4` 这两个文件：

```http
POST /oss/file/delete.json?bucket=test
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:6c4ab0ba53b2c3eb6b7f387e947ce4183d91b2ec

["a.mp4","b.mp4"]
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-delete?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-delete?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.108,
  "st": 1546612295
}
```

## [更新文件生命周期](https://docs.dogecloud.com/oss/api-file-lifecycle?id=更新文件生命周期)

> 用于设置指定存储空间的一个或多个文件在多少天后删除

### [接口地址](https://docs.dogecloud.com/oss/api-file-lifecycle?id=接口地址)

```http
POST /oss/file/lifecycle.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-lifecycle?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-lifecycle?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名       | 类型       | 说明                                          |
|-----------|----------|---------------------------------------------|
| bucket`*` | `String` | 存储空间的名称                                     |
| days`*`   | `Int`    | 文件将在设置的 `days` 天之后被删除， 删除后不可恢复。`0` 表示取消删除计划 |

### [请求主体](https://docs.dogecloud.com/oss/api-file-lifecycle?id=请求主体)

请求主体 Body 为一个字符串数组的 `JSON` 字符串，表示要设置生命周期的资源名称列表。

### [请求示例](https://docs.dogecloud.com/oss/api-file-lifecycle?id=请求示例)

设置存储空间 `test` 中的 `a.mp4` 和 `b.mp4` 这两个文件在 `5` 天后被删除：

```http
POST /oss/file/lifecycle.json?bucket=test&days=5
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:da7795ffb7da4205158548fd3dec37ff3c32f8bc

["a.mp4","b.mp4"]
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-lifecycle?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-lifecycle?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.108,
  "st": 1546612295
}
```

## [查询文件基本信息](https://docs.dogecloud.com/oss/api-file-info?id=查询文件基本信息)

> 用于查询指定存储空间的一个或多个文件的基本信息

### [接口地址](https://docs.dogecloud.com/oss/api-file-info?id=接口地址)

```http
POST /oss/file/info.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-info?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-info?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名       | 类型       | 说明                                                |
|-----------|----------|---------------------------------------------------|
| bucket`*` | `String` | 存储空间的名称                                           |
| simple    | `Int`    | 简单模式，`0` 关闭，`1` 开启。该模式下只获取资源的占用空间即文件大小，这样可以加快获取速度 |

### [请求主体](https://docs.dogecloud.com/oss/api-file-info?id=请求主体)

请求主体 Body 为一个字符串数组的 `JSON` 字符串，表示要查询的资源名称列表，**目前一次最多支持 20 个文件**。

### [请求示例](https://docs.dogecloud.com/oss/api-file-info?id=请求示例)

查询存储空间 `test` 中的 `a.mp4` 和 `b.mp4` 这两个文件的基本信息：

```http
POST /oss/file/info.json?bucket=test
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:b43550f434c22246a84d634395bd56d9b46f6223

["a.mp4","b.mp4"]
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-info?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

成功时 `data` 为一个数组，其每个成员对应请求的一个文件，单个文件数据每个属性说明见下表：

| 属性名      | 类型       | 说明                |
|----------|----------|-------------------|
| key      | `String` | 文件名               |
| hash     | `String` | 文件的 Hash 值，用于避免重复 |
| fsize    | `Int`    | 文件大小（单位：字节）       |
| mimeType | `String` | 文件的 MIME 类型       |
| putTime  | `Int`    | 最后修改时间（单位：100 纳秒） |
| time     | `String` | 最后修改时间的可读字符串      |

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-info?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": [
    {
      "fsize": 335016,
      "hash": "Fp5MtSyolTzd-P-tSRks6hNDwV35",
      "md5": "mm99ZlAGM8fVHxVITQwJqw==",
      "mimeType": "video/MP2T",
      "putTime": 15467995977057940,
      "key": "a.mp4",
      "time": "2019-01-07 02:33:17"
    },
    {
      "fsize": 76328,
      "hash": "FvRCJ3rLsKunhDccR3iLmkRZHSSZ",
      "md5": "5PtSaxwOKzwIGEOr1uOl3A==",
      "mimeType": "video/MP2T",
      "putTime": 15467995977328762,
      "key": "b.mp4",
      "time": "2019-01-07 02:33:17"
    }
  ],
  "cost": 0.149,
  "st": 1546801919
}
```

## [设置文件 MIME 类型](https://docs.dogecloud.com/oss/api-file-mime?id=设置文件-mime-类型)

> 用于设置指定存储空间的一个或多个文件的 MIME 类型

### [接口地址](https://docs.dogecloud.com/oss/api-file-mime?id=接口地址)

```http
POST /oss/file/mime.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-mime?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-mime?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名       | 类型       | 说明                                                                                                                                                       |
|-----------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| bucket`*` | `String` | 存储空间的名称                                                                                                                                                  |
| mime`*`   | `String` | 要设置的 MIME 类型，例如 `video/mp4` 或者 `text/plain; charset=iso-8859-1`。该参数需要进行 [URLSafeBase64 编码](https://docs.dogecloud.com/oss/api-format?id=urlsafebase64) 。 |

### [请求主体](https://docs.dogecloud.com/oss/api-file-mime?id=请求主体)

请求主体 Body 为一个字符串数组的 `JSON` 字符串，表示要设置 MIME 类型资源名称列表。

### [请求示例](https://docs.dogecloud.com/oss/api-file-mime?id=请求示例)

设置存储空间 `test` 中的 `a.mp4` 和 `b.mp4` 这两个文件的 MIME 类型为 `video/mp4`：

```http
POST /oss/file/mime.json?bucket=test&mime=dmlkZW8vbXA0
Host: api.dogecloud.com
Content-Type: application/json
Authorization: TOKEN MY_ACCESS_KEY:084fdb1a629e861d5ebfcb15991266ef8e1b1438

["a.mp4","b.mp4"]
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-mime?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-mime?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.108,
  "st": 1546612295
}
```

## [复制文件](https://docs.dogecloud.com/oss/api-file-copy?id=复制文件)

> 用于在同区域内的同一存储空间内或不同存储空间间复制文件

将源空间的指定资源复制到目标空间，或在同一空间内复制文件。

### [接口地址](https://docs.dogecloud.com/oss/api-file-copy?id=接口地址)

```http
POST /oss/file/copy.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-copy?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-copy?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名     | 类型       | 说明                                                               |
|---------|----------|------------------------------------------------------------------|
| src`*`  | `String` | 待复制资源的 [资源标识](https://docs.dogecloud.com/oss/api-format?id=资源标识) |
| dest`*` | `String` | 要复制到的 [资源标识](https://docs.dogecloud.com/oss/api-format?id=资源标识)  |
| force   | `Int`    | 如果目标文件存在是否覆盖 `0`（默认）不覆盖，`1` 覆盖                                   |

### [请求示例](https://docs.dogecloud.com/oss/api-file-copy?id=请求示例)

将存储空间 `test` 中的文件 `a.jpg` 复制到存储空间 `image` 中的 `b.jpg` 文件：

```http
POST /oss/file/copy.json
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:50b693c8f5fbb91589a3109144a90c3597e99d2f

src=dGVzdDphLmpwZw&dest=aW1hZ2U6Yi5qcGc
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-copy?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

### [响应错误码](https://docs.dogecloud.com/oss/api-file-copy?id=响应错误码)

本接口有一些非公共的错误码，会出现在 `code` 不为 `200` 时的 `err_code` 字段：

| err_code                    | 说明       |
|-----------------------------|----------|
| ERROR_MOVE_CROSS_REGION     | 无法跨区域复制  |
| ERROR_MOVE_SRC_NOT_EXISTS   | 待复制资源不存在 |
| ERROR_MOVE_DEST_EXISTS      | 目标资源已存在  |
| ERROR_INTERNAL_SERVER_ERROR | 内部错误     |

## [响应内容示例](https://docs.dogecloud.com/oss/api-file-copy?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.3,
  "st": 1546711896
}
```

## [镜像资源更新](https://docs.dogecloud.com/oss/api-file-prefetch?id=镜像资源更新)

> 从你为空间设置的镜像源更新一个文件

对于设置了镜像存储的空间，从镜像源站抓取指定名称的资源并存储到该空间中。

如果该空间中已存在该名称的资源，则会将镜像源站的资源覆盖空间中相同名称的资源。

### [接口地址](https://docs.dogecloud.com/oss/api-file-prefetch?id=接口地址)

```http
POST /oss/file/prefetch.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-file-prefetch?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-file-prefetch?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名     | 类型       | 说明                                                              |
|---------|----------|-----------------------------------------------------------------|
| file`*` | `String` | 需要更新的 [资源标识](https://docs.dogecloud.com/oss/api-format?id=资源标识) |

### [请求示例](https://docs.dogecloud.com/oss/api-file-prefetch?id=请求示例)

从存储空间 `dogetest` 的镜像源更新 `live.mp4` 文件：

```http
POST /oss/file/prefetch.json?file=ZG9nZXRlc3Q6bGl2ZS5tcDQ
Host: api.dogecloud.com
Authorization: TOKEN MY_ACCESS_KEY:803ee9130d92c06ceaa4ede100e9fd6b1f979848
```

### [响应字段](https://docs.dogecloud.com/oss/api-file-prefetch?id=响应字段)

响应成功时 `code` 为 `200`，否则请参考 `msg` 字段给出的原因。

### [响应内容示例](https://docs.dogecloud.com/oss/api-file-prefetch?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "cost": 0.3,
  "st": 1546711896
}
```

# 数据统计

## [查询空间文件数](https://docs.dogecloud.com/oss/api-stat-count?id=查询空间文件数)

> 用于查询指定存储空间一段时间内的文件数量情况

### [接口地址](https://docs.dogecloud.com/oss/api-stat-count?id=接口地址)

```http
POST /oss/stat/count.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-stat-count?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-stat-count?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名           | 类型       | 说明                         |
|---------------|----------|----------------------------|
| bucket`*`     | `String` | 存储空间的名称                    |
| start_date`*` | `String` | 起始日期，如 `2019-01-02`        |
| end_date`*`   | `String` | 结束日期，如 `2019-01-05`        |
| granularity   | `String` | 时间粒度，本接口只支持 `day`，即粒度为 1 天 |

### [请求示例](https://docs.dogecloud.com/oss/api-stat-count?id=请求示例)

查询存储空间 `video` 从 2018 年 12 月 30 日到 2019 年 1 月 5 日的文件数，数据时间粒度为 1 天：

```http
POST /oss/stat/count.json
Host: api.dogecloud.com
Content-Type: application/x-www-form-urlencoded
Authorization: TOKEN MY_ACCESS_KEY:7315c429cc1ce0eb3e272cf3bebc1281fd63768e

start_date=2018-12-30&end_date=2019-01-05&bucket=video&granularity=day
```

### [响应字段](https://docs.dogecloud.com/oss/api-stat-count?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名     | 类型      | 说明                       |
|---------|---------|--------------------------|
| overall | `Int`   | 该时间段内文件数的最大值             |
| result  | `Array` | 本次获取到的日期数据，单个数据每个属性说明见下表 |

| 属性名   | 类型       | 说明                 |
|-------|----------|--------------------|
| date  | `String` | 日期                 |
| start | `Int`    | 日期的时间戳             |
| data  | `Array`  | 数据数组，在本接口中只有一个整数数据 |

### [响应内容示例](https://docs.dogecloud.com/oss/api-stat-count?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "result": [
      {
        "date": "2018-12-30",
        "start": 1546099200,
        "data": [
          42445652
        ]
      },
      {
        "date": "2018-12-31",
        "start": 1546185600,
        "data": [
          42525579
        ]
      },
      {
        "date": "2019-01-01",
        "start": 1546272000,
        "data": [
          42560437
        ]
      },
      {
        "date": "2019-01-02",
        "start": 1546358400,
        "data": [
          42707820
        ]
      },
      {
        "date": "2019-01-03",
        "start": 1546444800,
        "data": [
          42763911
        ]
      },
      {
        "date": "2019-01-04",
        "start": 1546531200,
        "data": [
          42953565
        ]
      },
      {
        "date": "2019-01-05",
        "start": 1546617600,
        "data": [
          43065710
        ]
      }
    ],
    "overall": 43065710
  },
  "cost": 0.157,
  "st": 1546700753
}
```

## [查询空间存储容量](https://docs.dogecloud.com/oss/api-stat-storage?id=查询空间存储容量)

> 用于查询指定存储空间一段时间内的存储容量情况

### [接口地址](https://docs.dogecloud.com/oss/api-stat-storage?id=接口地址)

```http
POST /oss/stat/storage.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-stat-storage?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-stat-storage?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名           | 类型       | 说明                         |
|---------------|----------|----------------------------|
| bucket`*`     | `String` | 存储空间的名称                    |
| start_date`*` | `String` | 起始日期，如 `2019-01-02`        |
| end_date`*`   | `String` | 结束日期，如 `2019-01-05`        |
| granularity   | `String` | 时间粒度，本接口只支持 `day`，即粒度为 1 天 |

### [请求示例](https://docs.dogecloud.com/oss/api-stat-storage?id=请求示例)

查询存储空间 `video` 从 2018 年 12 月 30 日到 2019 年 1 月 5 日的存储容量，数据时间粒度为 1 天：

```http
POST /oss/stat/storage.json
Host: api.dogecloud.com
Content-Type: application/x-www-form-urlencoded
Authorization: TOKEN MY_ACCESS_KEY:434cf74ece6dced0c94effc2f8d86402866253b7

start_date=2018-12-30&end_date=2019-01-05&bucket=video&granularity=day
```

### [响应字段](https://docs.dogecloud.com/oss/api-stat-storage?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名     | 类型      | 说明                       |
|---------|---------|--------------------------|
| overall | `Int`   | 该时间段内存储容量的最大值            |
| result  | `Array` | 本次获取到的日期数据，单个数据每个属性说明见下表 |

| 属性名   | 类型       | 说明                       |
|-------|----------|--------------------------|
| date  | `String` | 日期                       |
| start | `Int`    | 日期的时间戳                   |
| data  | `Array`  | 数据数组，在本接口中只有一个整数数据，单位是字节 |

### [响应内容示例](https://docs.dogecloud.com/oss/api-stat-storage?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "result": [
      {
        "date": "2018-12-30",
        "start": 1546099200,
        "data": [
          41839872195447
        ]
      },
      {
        "date": "2018-12-31",
        "start": 1546185600,
        "data": [
          41901960882111
        ]
      },
      {
        "date": "2019-01-01",
        "start": 1546272000,
        "data": [
          41930814584909
        ]
      },
      {
        "date": "2019-01-02",
        "start": 1546358400,
        "data": [
          41995458786470
        ]
      },
      {
        "date": "2019-01-03",
        "start": 1546444800,
        "data": [
          42028104358223
        ]
      },
      {
        "date": "2019-01-04",
        "start": 1546531200,
        "data": [
          42130329431623
        ]
      },
      {
        "date": "2019-01-05",
        "start": 1546617600,
        "data": [
          42230036566893
        ]
      }
    ],
    "overall": 42230036566893
  },
  "cost": 0.178,
  "st": 1546701306
}
```

## [查询空间流量](https://docs.dogecloud.com/oss/api-stat-traffic?id=查询空间流量)

> 用于查询指定存储空间一段时间内对文件的外网 CDN 流量数据

### [接口地址](https://docs.dogecloud.com/oss/api-stat-traffic?id=接口地址)

```http
POST /oss/stat/traffic.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-stat-traffic?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-stat-traffic?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名           | 类型       | 说明                                                |
|---------------|----------|---------------------------------------------------|
| bucket`*`     | `String` | 存储空间的名称                                           |
| start_date`*` | `String` | 起始日期，如 `2019-01-02`                               |
| end_date`*`   | `String` | 结束日期，如 `2019-01-05`                               |
| granularity   | `String` | 时间粒度，支持： `5min`（默认）: 5 分钟 `hour`: 1 小时 `day`: 1 天 |

### [请求示例](https://docs.dogecloud.com/oss/api-stat-traffic?id=请求示例)

查询存储空间 `video` 从 2018 年 12 月 30 日到 2019 年 1 月 5 日的 CDN 流量，数据时间粒度为 1 小时：

```http
GET /oss/stat/traffic.json
Host: api.dogecloud.com
Content-Type: application/x-www-form-urlencoded
Authorization: TOKEN MY_ACCESS_KEY:0ddcf78c7206b63c9d1fcf8ff8e6aabb4051d956

start_date=2018-12-30&end_date=2019-01-05&bucket=video&granularity=hour
```

### [响应字段](https://docs.dogecloud.com/oss/api-stat-traffic?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名      | 类型      | 说明                       |
|----------|---------|--------------------------|
| overall  | `Int`   | 该时间段内的境内总流量              |
| poverall | `Int`   | 该时间段内的国外总流量              |
| result   | `Array` | 本次获取到的日期数据，单个数据每个属性说明见下表 |

| 属性名   | 类型       | 说明                               |
|-------|----------|----------------------------------|
| date  | `String` | 日期                               |
| start | `Int`    | 日期的时间戳                           |
| data  | `Array`  | 数据数组，表示当天的按你使用的粒度的所有境内流量数据，单位是字节 |
| pdata | `Array`  | 数据数组，表示当天的按你使用的粒度的所有国外流量数据，单位是字节 |

### [响应内容示例](https://docs.dogecloud.com/oss/api-stat-traffic?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "result": [
      {
        "date": "2018-12-30",
        "start": 1546099200,
        "data": [
          29220178087,
          21671796525,
          9956167537,
          4831570987,
          4445969325,
          5140322400,
          5278169850,
          9284770012,
          9029768737,
          10615086450,
          13817579212,
          15821784787,
          21095314650,
          25475926500,
          24470794875,
          29624929500,
          32898391950,
          30961999800,
          26823911287,
          30470532375,
          37567692300,
          40148591175,
          39791036362,
          38762567550
        ],
        "pdata": [
          1664368875,
          1329464887,
          1414620262,
          1183686712,
          2304947812,
          1573002300,
          1014703912,
          1124623462,
          910269675,
          574905712,
          836393175,
          979387387,
          808966462,
          871855650,
          1503641137,
          2364046912,
          2535243412,
          1199539012,
          2407052662,
          1231313287,
          1713376875,
          1116612787,
          1390029187,
          1692875362
        ]
      },
      {
        "date": "2018-12-31",
        "start": 1546185600,
        "data": [
          26855757337,
          14871601950,
          11863129200,
          6391908787,
          4392881812,
          2561597025,
          3250324125,
          4203113587,
          7630996462,
          14534192437,
          21994018312,
          17558038875,
          16063875975,
          24270573975,
          25389193650,
          27142597650,
          22698091425,
          19762661625,
          22029098925,
          27584342850,
          30354705262,
          31011829162,
          30950695612,
          29649345937
        ],
        "pdata": [
          755562037,
          826712587,
          1027881187,
          124867987,
          258210262,
          168968850,
          675289050,
          608995125,
          828050475,
          696912037,
          1065365137,
          1734107512,
          926311650,
          876782287,
          1638187237,
          2028190237,
          2055652350,
          1883266387,
          1883520750,
          1507113975,
          674865450,
          1468407937,
          1807961250,
          2231044687
        ]
      },
      {
        "date": "2019-01-01",
        "start": 1546272000,
        "data": [
          27672114750,
          16796574375,
          15453875625,
          9165030637,
          5325607200,
          4757190525,
          4861759950,
          3964230525,
          5324859300,
          11957494950,
          12277738500,
          14496654112,
          15517296300,
          19612891462,
          22034243212,
          28369901512,
          26668400025,
          24131921737,
          22204681537,
          23108436787,
          38978342287,
          35615431537,
          37678634850,
          30709823475
        ],
        "pdata": [
          1016908875,
          1334664337,
          1219895175,
          1295810587,
          1162693087,
          453855637,
          276983812,
          225322387,
          1301552212,
          1314938550,
          956952562,
          563385450,
          522877125,
          810913612,
          1432066687,
          1611615975,
          673865287,
          613104675,
          675885487,
          719814675,
          864445350,
          1093184362,
          1274585700,
          1502861400
        ]
      },
      {
        "date": "2019-01-02",
        "start": 1546358400,
        "data": [
          19870245750,
          17561678962,
          9533800312,
          5043945037,
          5390030100,
          7401859950,
          3956452087,
          4888510537,
          8829786262,
          10603562137,
          12352397812,
          13773306900,
          14475045037,
          16374906637,
          16535495850,
          13987638075,
          19439518987,
          15616209150,
          20575401862,
          20098029112,
          24153674550,
          29932361062,
          35310697762,
          30468954712
        ],
        "pdata": [
          1454222700,
          280220137,
          411536287,
          767623650,
          714762337,
          851032575,
          387860700,
          846480600,
          848675925,
          765665550,
          1862254575,
          1175045175,
          1362365025,
          1709838975,
          986437462,
          1938760050,
          1726599562,
          1415684587,
          1566778237,
          703466925,
          1565231400,
          1355633250,
          2176114837,
          1352350087
        ]
      },
      {
        "date": "2019-01-03",
        "start": 1546444800,
        "data": [
          14849047012,
          8875682850,
          5229661162,
          4979890537,
          2829110550,
          3833573062,
          1265302762,
          3316547250,
          5683649550,
          11374212637,
          12879913837,
          15805519725,
          16374635925,
          19271326762,
          13628559262,
          16396068225,
          18722027062,
          20370049050,
          19638416175,
          27112971337,
          24311450287,
          26992940287,
          30202524562,
          39603545250
        ],
        "pdata": [
          848481187,
          315745162,
          706510987,
          833715487,
          194625112,
          155096100,
          339878962,
          647216062,
          276873187,
          448628175,
          1850011425,
          2017860375,
          2605672837,
          1869627750,
          1739150137,
          1126992975,
          1095059362,
          631361025,
          1380312637,
          731629875,
          1245633300,
          596696512,
          1268126137,
          741112575
        ]
      },
      {
        "date": "2019-01-04",
        "start": 1546531200,
        "data": [
          26909531737,
          16810919775,
          8258611162,
          4769879437,
          2746325850,
          2994081187,
          3849968175,
          2167328137,
          6033788962,
          8335456312,
          12173372475,
          13778380800,
          16020701437,
          15398401012,
          17754745912,
          19243030237,
          25794050287,
          21636125287,
          19466864062,
          24537001012,
          24872850300,
          26600213175,
          35349143625,
          76290616350
        ],
        "pdata": [
          1603491300,
          363842362,
          661084537,
          960768300,
          586902000,
          888989550,
          1205671425,
          794307712,
          757366612,
          610490962,
          1017258750,
          1346020312,
          1294621837,
          1376870625,
          1965836212,
          1243845562,
          2082274912,
          1501712512,
          1695308625,
          1429680150,
          1190713950,
          667701112,
          878908350,
          12249868725
        ]
      },
      {
        "date": "2019-01-05",
        "start": 1546617600,
        "data": [
          47011798800,
          18712972575,
          8583113062,
          7214304525,
          5332470525,
          3104375475,
          5381461425,
          6500236875,
          9546798187,
          17358710737,
          17278408050,
          19432440112,
          19970865787,
          22430278125,
          25755862612,
          28739497200,
          31234884225,
          24909884250,
          27434297175,
          28244100112,
          31045973850,
          30552128287,
          33458512425,
          13047710287
        ],
        "pdata": [
          8900253712,
          598131412,
          342172612,
          904853062,
          723754950,
          490787962,
          340009162,
          240392175,
          689678925,
          683033362,
          1282706775,
          1977601237,
          1231746562,
          1288771237,
          1911741750,
          2359997737,
          2266342237,
          1285368637,
          722228100,
          1225696800,
          1069622025,
          1267970737,
          1243440187,
          320310675
        ]
      }
    ],
    "overall": 3070695164508,
    "poverall": 208046142740
  },
  "cost": 0.117,
  "st": 1546702139
}
```

## [查询空间带宽](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=查询空间带宽)

> 用于查询指定存储空间一段时间内对文件的外网 CDN 带宽数据

### [接口地址](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=接口地址)

```http
POST /oss/stat/bandwidth.json
```

### [频率限制](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=频率限制)

该接口针对每个用户的调用频率限制为：`30000` 次 / 天。

### [请求参数](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=请求参数)

该接口支持以下参数，其中 `*` 为必需参数。

| 参数名           | 类型       | 说明                                                |
|---------------|----------|---------------------------------------------------|
| bucket`*`     | `String` | 存储空间的名称                                           |
| start_date`*` | `String` | 起始日期，如 `2019-01-02`                               |
| end_date`*`   | `String` | 结束日期，如 `2019-01-05`                               |
| granularity   | `String` | 时间粒度，支持： `5min`（默认）: 5 分钟 `hour`: 1 小时 `day`: 1 天 |

### [请求示例](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=请求示例)

查询存储空间 `video` 从 2018 年 12 月 30 日到 2019 年 1 月 5 日的 CDN 带宽，数据时间粒度为 1 小时：

```http
POST /oss/stat/bandwidth.json
Host: api.dogecloud.com
Content-Type: application/x-www-form-urlencoded
Authorization: TOKEN MY_ACCESS_KEY:75254db0f50fedde9ccc4a52001da8d85f9cce88

start_date=2018-12-30&end_date=2019-01-05&bucket=video&granularity=hour
```

### [响应字段](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=响应字段)

响应成功时 `code` 为 `200`，此时 `data` 字段内的属性有：

| 属性名      | 类型      | 说明                       |
|----------|---------|--------------------------|
| overall  | `Int`   | 该时间段内的境内总带宽              |
| poverall | `Int`   | 该时间段内的国外总带宽              |
| result   | `Array` | 本次获取到的日期数据，单个数据每个属性说明见下表 |

| 属性名   | 类型       | 说明                                   |
|-------|----------|--------------------------------------|
| date  | `String` | 日期                                   |
| start | `Int`    | 日期的时间戳                               |
| data  | `Array`  | 数据数组，表示当天的按你使用的粒度的所有境内带宽数据，单位是 `bps` |
| pdata | `Array`  | 数据数组，表示当天的按你使用的粒度的所有国外带宽数据，单位是 `bps` |

### [响应内容示例](https://docs.dogecloud.com/oss/api-stat-bandwidth?id=响应内容示例)

```json
{
  "code": 200,
  "msg": "OK",
  "data": {
    "result": [
      {
        "date": "2018-12-30",
        "start": 1546099200,
        "data": [
          89393641,
          65035381,
          49717958,
          15452762,
          17244203,
          20351116,
          22150126,
          31406636,
          38877180,
          35155640,
          44505547,
          51316838,
          68793372,
          85455517,
          72338371,
          84594582,
          90397576,
          88997381,
          91879035,
          82659470,
          105954340,
          120377335,
          115524924,
          131287731
        ],
        "pdata": [
          6737064,
          8266548,
          8508438,
          4915777,
          10147012,
          8933636,
          3508880,
          5089950,
          3521287,
          4060742,
          4450721,
          6432696,
          6244823,
          7107501,
          7517788,
          8967511,
          7953988,
          4957548,
          15427920,
          4065887,
          6277943,
          7385518,
          4919014,
          6442561
        ]
      },
      {
        "date": "2018-12-31",
        "start": 1546185600,
        "data": [
          72773861,
          60922285,
          41291822,
          24268503,
          16659722,
          9600689,
          19076288,
          15985314,
          22257306,
          53892117,
          64981677,
          57844764,
          61121889,
          74766773,
          80023541,
          69299764,
          70945701,
          58954203,
          66276188,
          82095000,
          79636157,
          92154740,
          80798077,
          73886005
        ],
        "pdata": [
          4552399,
          6309366,
          6927116,
          2071560,
          3724047,
          1826089,
          4797583,
          5943285,
          4775346,
          5434008,
          6921143,
          9865925,
          5108841,
          4442983,
          7213834,
          10991835,
          11783215,
          7923655,
          10084734,
          8496389,
          3413997,
          7747675,
          8691802,
          12307755
        ]
      },
      {
        "date": "2019-01-01",
        "start": 1546272000,
        "data": [
          72786094,
          51403792,
          53203149,
          29398161,
          24755662,
          22268564,
          18752362,
          17628557,
          21705823,
          38694957,
          43259954,
          50229711,
          45033132,
          81535918,
          74358856,
          75036885,
          85765293,
          82958024,
          78550615,
          73561257,
          106008174,
          105222702,
          118961407,
          96144482
        ],
        "pdata": [
          5586417,
          13700185,
          5865788,
          9717912,
          7753581,
          2896224,
          4711578,
          1818417,
          16653578,
          7170506,
          3617995,
          3194042,
          3991057,
          3710803,
          6978450,
          6815700,
          4590343,
          4763308,
          5584314,
          5542106,
          5511782,
          4226398,
          5524541,
          6089226
        ]
      },
      {
        "date": "2019-01-02",
        "start": 1546358400,
        "data": [
          61498550,
          53823010,
          30890361,
          18656423,
          21465363,
          26053354,
          15148194,
          16202934,
          27120559,
          47097668,
          36111513,
          38389848,
          50302859,
          51998197,
          53052208,
          49435076,
          62214487,
          50108016,
          54086412,
          67989470,
          78275111,
          87453378,
          100911062,
          84136838
        ],
        "pdata": [
          10519848,
          2330812,
          3872941,
          5672212,
          4436600,
          4017288,
          2307877,
          7212670,
          4658250,
          4356974,
          14720509,
          7074466,
          5660852,
          9530111,
          6421900,
          8333585,
          7690650,
          6499560,
          8805641,
          5599717,
          11980157,
          6404071,
          8918607,
          10001827
        ]
      },
      {
        "date": "2019-01-03",
        "start": 1546444800,
        "data": [
          51813908,
          34329262,
          26313525,
          18691454,
          17362029,
          13828097,
          8322085,
          15273014,
          19176779,
          35184680,
          41611930,
          54160927,
          49556062,
          64115194,
          48948098,
          48317231,
          62401998,
          64345263,
          63492545,
          83524935,
          71045613,
          89151790,
          82060594,
          118933103
        ],
        "pdata": [
          6377041,
          3863640,
          10629630,
          12621278,
          3162129,
          2051496,
          3872367,
          4021346,
          3441216,
          3263157,
          6971572,
          7862901,
          9541722,
          9396059,
          7507195,
          5140269,
          4862155,
          7379554,
          7744371,
          5790243,
          7716652,
          4543029,
          9743223,
          9842061
        ]
      },
      {
        "date": "2019-01-04",
        "start": 1546531200,
        "data": [
          74937169,
          54033107,
          32863442,
          19507118,
          15331075,
          15770201,
          22763793,
          9284595,
          23611881,
          26175002,
          41776827,
          46824136,
          46438496,
          43647480,
          56897839,
          73616283,
          84096961,
          65097253,
          61946071,
          65576203,
          79006399,
          89211564,
          106124259,
          207223414
        ],
        "pdata": [
          8345761,
          2658494,
          4938878,
          4849935,
          6854105,
          9725370,
          5969783,
          11379376,
          6351430,
          4856930,
          4813638,
          8132848,
          14449442,
          6977006,
          10933991,
          4414234,
          7628474,
          9698916,
          8219421,
          7542133,
          8278740,
          5118198,
          7473191,
          38773885
        ]
      },
      {
        "date": "2019-01-05",
        "start": 1546617600,
        "data": [
          168978863,
          60360837,
          41356357,
          25365768,
          19968326,
          17919784,
          25805202,
          26608137,
          32656039,
          63603001,
          49632535,
          59261669,
          67781772,
          72037361,
          70311615,
          79950985,
          81696384,
          79333510,
          95546251,
          85739962,
          83648295,
          95777127,
          109644455,
          92485861
        ],
        "pdata": [
          35341603,
          2862873,
          3088275,
          7190116,
          3872369,
          2822024,
          1769808,
          2333023,
          4563082,
          4804776,
          7863876,
          11379132,
          5308943,
          5516733,
          13651868,
          9778978,
          11168922,
          5150933,
          4754696,
          8507477,
          6338754,
          5026187,
          6299996,
          9407013
        ]
      }
    ],
    "overall": 207223414,
    "poverall": 38773885
  },
  "cost": 0.106,
  "st": 1546702340
}
```