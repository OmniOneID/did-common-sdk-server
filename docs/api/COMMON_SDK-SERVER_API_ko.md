---
puppeteer:
    pdf:
        format: A4
        displayHeaderFooter: true
        landscape: false
        scale: 0.8
        margin:
            top: 1.2cm
            right: 1cm
            bottom: 1cm
            left: 1cm
    image:
        quality: 100
        fullPage: false
---

# Server Common SDK API

- 주제: Server Common SDK API
- 작성: OmniOne
- 일자: 2026-11-09
- 버전: v3.0.0

| 버전   | 일자       | 변경 내용                 |
| ------ | ---------- | -------------------------|
| v1.0.0 | 2024-09-02 | 초기 작성                 |
| v3.0.0 | 2026-11-03 | ObjectUtil, OtpGenerator, LssClient, Base Service 구현체 추가 |
| v3.0.0 | 2026-11-09 | 공개 API 전체 문서화, 시그니처 정정 |


<div style="page-break-after: always;"></div>

# 목차
- [1. APIs - Utils](#1-apis---utils)
    - [1.1 DateTimeUtil](#11-datetimeutil)
    - [1.2 DidUtil](#12-didutil)
    - [1.3 DidValidator](#13-didvalidator)
    - [1.4 GsonSerializationUtil](#14-gsonserializationutil)
    - [1.5 HexUtil](#15-hexutil)
    - [1.6 HttpClientUtil](#16-httpclientutil)
    - [1.7 IdGenerator](#17-idgenerator)
    - [1.8 JsonUtil](#18-jsonutil)
    - [1.9 NonceGenerator](#19-noncegenerator)
    - [1.10 QrMaker](#110-qrmaker)
    - [1.11 QrUtil](#111-qrutil)
    - [1.12 ValidationUtil](#112-validationutil)
    - [1.13 BaseMultibaseUtil](#113-basemultibaseutil)
    - [1.14 BaseDigestUtil](#114-basedigestutil)
    - [1.15 BaseCoreVcUtil](#115-basecorevcutil)
    - [1.16 BaseBlockChainUtil](#116-baseblockchainutil)
    - [1.17 BaseCryptoUtil](#117-basecryptoutil)
    - [1.18 BaseCoreDidUtil](#118-basecoredidutil)
    - [1.19 BaseAccessTokenUtil](#119-baseaccesstokenutil)
    - [1.20 BaseWalletUtil](#120-basewalletutil)
    - [1.21 ObjectUtil](#121-objectutil)
    - [1.22 OtpGenerator](#122-otpgenerator)
    - [1.23 LssClient](#123-lssclient)
    - [1.24 BlockChainManagerInterface](#124-blockchainmanagerinterface)
    - [1.25 BlockChainConfig](#125-blockchainconfig)
    - [1.26 LssConfig](#126-lssconfig)
- [2. APIs - Domains](#2-apis---domains)
    - [2.1 DidDocCryptoHelper](#21-diddoccryptohelper)
    - [2.2 EcdhCryptoHelper](#22-ecdhcryptohelper)
    - [2.3 SignatureCryptoHelper](#23-signaturecryptohelper)
- [3. APIs - Services](#3-apis---services)
    - [3.1 EcdhService](#31-ecdhservice)
    - [3.2 SignatureService](#32-signatureservice)
    - [3.3 TokenService](#33-tokenservice)
    - [3.4 VcService](#34-vcservice)
    - [3.5 WalletService](#35-walletservice)
    - [3.6 Base Service Implementations](#36-base-service-implementations)
- [4. APIs - Data Models](#4-apis---data-models)
    - [4.1 Enums](#41-enums)
    - [4.2 ECDH Data](#42-ecdh-data)
    - [4.3 Signature Data](#43-signature-data)
    - [4.4 Token Data](#44-token-data)
    - [4.5 VC Data](#45-vc-data)
    - [4.6 Did Data](#46-did-data)
- [5. APIs - Exceptions](#5-apis---exceptions)
    - [5.1 CommonSdkException](#51-commonsdkexception)
    - [5.2 HttpClientException](#52-httpclientexception)
    - [5.3 ErrorCode](#53-errorcode)
    - [5.4 ErrorResponse](#54-errorresponse)
- [6. Reference Classes](#6-reference-classes)

# 1. APIs - Utils

## 1.1 DateTimeUtil

## 1.1.1 getCurrentUTCTimeString

### Class Name
`DateTimeUtil`

### Function Name
`getCurrentUTCTimeString`

### Function Introduction
`현재 UTC 시간을 ISO 8601 형식("yyyy-MM-dd'T'HH:mm:ss.SSSSSS'Z'")의 문자열로 반환합니다.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | ISO 8601 형식의 현재 UTC 시간 문자열 | M | |

### Function Declaration
```java
static String getCurrentUTCTimeString()
```

### Function Usage
```java
String utcTime = DateTimeUtil.getCurrentUTCTimeString();
```
<br>

## 1.1.2 getCurrentUTCTime

### Class Name
`DateTimeUtil`

### Function Name
`getCurrentUTCTime`

### Function Introduction
`현재 UTC 시간을 ZonedDateTime 객체로 반환합니다.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| ZonedDateTime | 현재 UTC 시간 객체 | M | |

### Function Declaration
```java
static ZonedDateTime getCurrentUTCTime()
```

### Function Usage
```java
ZonedDateTime utcTime = DateTimeUtil.getCurrentUTCTime();
```
<br>

## 1.1.3 addHoursToCurrentTimeString

### Class Name
`DateTimeUtil`

### Function Name
`addHoursToCurrentTimeString`

### Function Introduction
`현재 시간에 지정된 시간을 더한 결과를 ISO 8601 형식의 문자열로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| hours | int | 더할 시간(hour) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 계산된 시간 문자열 | M | |

### Function Declaration
```java
static String addHoursToCurrentTimeString(int hours)
```

### Function Usage
```java
String futureTime = DateTimeUtil.addHoursToCurrentTimeString(5);
```
<br>

## 1.1.4 addYearsToCurrentTime

### Class Name
`DateTimeUtil`

### Function Name
`addYearsToCurrentTime`

### Function Introduction
`현재 시간에 지정된 년수를 더한 결과를 ZonedDateTime 객체로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| years | int | 더할 년수(year) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| ZonedDateTime | 계산된 시간 객체 | M | |

### Function Declaration
```java
static ZonedDateTime addYearsToCurrentTime(int years)
```

### Function Usage
```java
ZonedDateTime futureTime = DateTimeUtil.addYearsToCurrentTime(1);
```
<br>

## 1.1.5 addToCurrentTimeString

### Class Name
`DateTimeUtil`

### Function Name
`addToCurrentTimeString`

### Function Introduction
`현재 시간에 지정된 단위의 시간을 더한 결과를 ISO 8601 형식의 문자열로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| amountToAdd | long | 더할 시간 양 | M | |
| unit | ChronoUnit | 시간 단위 (예: ChronoUnit.HOURS) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 계산된 시간 문자열 | M | |

### Function Declaration
```java
static String addToCurrentTimeString(long amountToAdd, ChronoUnit unit)
```

### Function Usage
```java
String futureTime = DateTimeUtil.addToCurrentTimeString(30, ChronoUnit.MINUTES);
```
<br>

## 1.1.6 isExpired

### Class Name
`DateTimeUtil`

### Function Name
`isExpired`

### Function Introduction
`입력된 시간이 현재 시간보다 이전인지(만료되었는지) 확인합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| expiredAt | Instant | 만료 시간 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| boolean | 만료 여부 (true: 만료됨) | M | |

### Function Declaration
```java
static boolean isExpired(Instant expiredAt)
```

### Function Usage
```java
boolean expired = DateTimeUtil.isExpired(expirationTime);
```
<br>

## 1.1.7 parseUtcTimeStringToInstant

### Class Name
`DateTimeUtil`

### Function Name
`parseUtcTimeStringToInstant`

### Function Introduction
`UTC 날짜 시간 문자열을 파싱하여 Instant 객체로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| timeString | String | UTC 날짜 시간 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Instant | 파싱된 Instant 객체 | M | |

### Function Declaration
```java
static Instant parseUtcTimeStringToInstant(String timeString)
```

### Function Usage
```java
Instant instant = DateTimeUtil.parseUtcTimeStringToInstant("2024-01-01T12:00:00Z");
```
<br>

## 1.1.8 convertUtcToFormattedString

### Class Name
`DateTimeUtil`

### Function Name
`convertUtcToFormattedString`

### Function Introduction
`UTC 날짜 시간 문자열을 "yyyy-MM-dd HH:mm:ss" 형식의 문자열로 변환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| utcDateTime | String | UTC 날짜 시간 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 포맷팅된 문자열 | M | |

### Function Declaration
```java
static String convertUtcToFormattedString(String utcDateTime)
```

### Function Usage
```java
String formatted = DateTimeUtil.convertUtcToFormattedString("2024-01-01T12:00:00Z");
```
<br>

## 1.1.9 convertUtcToFormattedString (Custom Format)

### Class Name
`DateTimeUtil`

### Function Name
`convertUtcToFormattedString`

### Function Introduction
`UTC 날짜 시간 문자열을 지정된 형식의 문자열로 변환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| utcDateTime | String | UTC 날짜 시간 문자열 | M | |
| format | String | 변환할 포맷 형식 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 포맷팅된 문자열 | M | |

### Function Declaration
```java
static String convertUtcToFormattedString(String utcDateTime, String format)
```

### Function Usage
```java
String formatted = DateTimeUtil.convertUtcToFormattedString("2024-01-01T12:00:00Z", "yyyyMMdd");
```
<br>

## 1.1.10 isSecondDateTimeLater

### Class Name
`DateTimeUtil`

### Function Name
`isSecondDateTimeLater`

### Function Introduction
`두 번째 날짜 시간이 첫 번째 날짜 시간보다 이후인지 확인합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| firstUtcDateTime | String | 첫 번째 UTC 날짜 시간 문자열 | M | |
| secondUtcDateTime | String | 두 번째 UTC 날짜 시간 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| boolean | 두 번째 시간이 더 늦으면 true | M | |

### Function Declaration
```java
static boolean isSecondDateTimeLater(String firstUtcDateTime, String secondUtcDateTime)
```

### Function Usage
```java
boolean isLater = DateTimeUtil.isSecondDateTimeLater("2024-01-01T10:00:00Z", "2024-01-01T12:00:00Z");
```
<br>

## 1.1.11 getMaxUTCTime

### Class Name
`DateTimeUtil`

### Function Name
`getMaxUTCTime`

### Function Introduction
`최대 UTC 시간(9999-12-31 23:59:59)을 Instant 객체로 반환합니다.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Instant | 최대 UTC 시간 Instant 객체 | M | |

### Function Declaration
```java
static Instant getMaxUTCTime()
```

### Function Usage
```java
Instant maxTime = DateTimeUtil.getMaxUTCTime();
```
<br>

## 1.1.12 addMinutesToCurrentTimeString

### Class Name
`DateTimeUtil`

### Function Name
`addMinutesToCurrentTimeString`

### Function Introduction
`현재 시간에 지정된 분을 더한 결과를 ISO 8601 형식의 문자열로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| minutes | int | 더할 분(minute) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 계산된 시간 문자열 | M | |

### Function Declaration
```java
static String addMinutesToCurrentTimeString(int minutes)
```

### Function Usage
```java
String futureTime = DateTimeUtil.addMinutesToCurrentTimeString(30);
```
<br>

## 1.1.13 addSecondsToCurrentTimeString

### Class Name
`DateTimeUtil`

### Function Name
`addSecondsToCurrentTimeString`

### Function Introduction
`현재 시간에 지정된 초를 더한 결과를 ISO 8601 형식의 문자열로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| seconds | int | 더할 초(second) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 계산된 시간 문자열 | M | |

### Function Declaration
```java
static String addSecondsToCurrentTimeString(int seconds)
```

### Function Usage
```java
String futureTime = DateTimeUtil.addSecondsToCurrentTimeString(30);
```
<br>

## 1.2 DidUtil

## 1.2.1 extractDid

### Class Name
`DidUtil`

### Function Name
`extractDid`

### Function Introduction
`DID Key URL에서 쿼리 파라미터나 프래그먼트를 제거한 순수 DID를 추출합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didKeyUrl | String | 전체 DID Key URL | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 추출된 DID | M | |

### Function Declaration
```java
static String extractDid(String didKeyUrl)
```

### Function Usage
```java
String did = DidUtil.extractDid("did:example:1234?versionId=1");
```
<br>

## 1.2.2 extractKeyId

### Class Name
`DidUtil`

### Function Name
`extractKeyId`

### Function Introduction
`DID Key URL에서 Key ID(프래그먼트 이후 부분)를 추출합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didKeyUrl | String | 전체 DID Key URL | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 추출된 Key ID | M | |

### Function Declaration
```java
static String extractKeyId(String didKeyUrl)
```

### Function Usage
```java
String keyId = DidUtil.extractKeyId("did:example:1234#key-1");
```
<br>

## 1.2.3 extractVersion

### Class Name
`DidUtil`

### Function Name
`extractVersion`

### Function Introduction
`DID URL에서 versionId 쿼리 값을 추출합니다.`

`versionId=` 뒤의 값을 다음 `&`까지, 뒤에 `&`가 없으면 `#`까지 읽습니다. `url`이 null이면 `NullPointerException`, 값이 `short` 범위의 숫자가 아니면 `NumberFormatException`이 발생합니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| url | String | DID URL (예: `did:example:123?versionId=2#assert`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Short | 버전 번호. URL에 `versionId=`가 없으면 null | O | |

### Function Declaration
```java
static Short extractVersion(String url)
```

### Function Usage
```java
Short version = DidUtil.extractVersion("did:example:123?versionId=2");
```
<br>

## 1.3 DidValidator

## 1.3.1 isValidDid

### Class Name
`DidValidator`

### Function Name
`isValidDid`

### Function Introduction
`주어진 DID 문자열의 형식이 유효한지 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| did | String | 검증할 DID 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| boolean | 유효하면 true | M | |

### Function Declaration
```java
static boolean isValidDid(String did)
```

### Function Usage
```java
boolean isValid = DidValidator.isValidDid("did:example:1234");
```
<br>

## 1.3.2 isValidDidKeyUrl

### Class Name
`DidValidator`

### Function Name
`isValidDidKeyUrl`

### Function Introduction
`주어진 DID Key URL 문자열의 형식이 유효한지 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didKeyUrl | String | 검증할 DID Key URL 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| boolean | 유효하면 true | M | |

### Function Declaration
```java
static boolean isValidDidKeyUrl(String didKeyUrl)
```

### Function Usage
```java
boolean isValid = DidValidator.isValidDidKeyUrl("did:example:1234?versionId=1#key-1");
```
<br>

## 1.4 GsonSerializationUtil

## 1.4.1 createGsonWithAttributeTypeSerializer

### Class Name
`GsonSerializationUtil`

### Function Name
`createGsonWithAttributeTypeSerializer`

### Function Introduction
`AttributeDef.ATTR_TYPE에 대한 커스텀 직렬화/역직렬화가 등록된 Gson 객체를 생성합니다.`

등록된 어댑터는 `ATTR_TYPE`을 `getValue()` 값(`String`, `Number`)으로 쓰고, 읽을 때는 대소문자를 가리지 않습니다. JSON 문자열을 대문자로 바꿔 `ATTR_TYPE.valueOf`에 넘기므로 `"string"`과 `"String"`은 모두 `STRING`이 되고, 알 수 없는 값이면 `IllegalArgumentException`이 발생합니다.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Gson | 커스텀 설정된 Gson 객체 | M | |

### Function Declaration
```java
static Gson createGsonWithAttributeTypeSerializer()
```

### Function Usage
```java
Gson gson = GsonSerializationUtil.createGsonWithAttributeTypeSerializer();
```
<br>

## 1.4.2 parseCredentialSchema

### Class Name
`GsonSerializationUtil`

### Function Name
`parseCredentialSchema`

### Function Introduction
`JSON 문자열을 파싱하여 CredentialSchema 객체로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| json | String | CredentialSchema JSON 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| CredentialSchema | 파싱된 CredentialSchema 객체 | M | |

### Function Declaration
```java
static CredentialSchema parseCredentialSchema(String json)
```

### Function Usage
```java
CredentialSchema schema = GsonSerializationUtil.parseCredentialSchema(jsonString);
```
<br>

## 1.5 HexUtil

## 1.5.1 toHexString

### Class Name
`HexUtil`

### Function Name
`toHexString`

### Function Introduction
`바이트 배열을 16진수 문자열로 변환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| bytes | byte[] | 변환할 바이트 배열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 16진수 문자열 | M | |

### Function Declaration
```java
static String toHexString(byte[] bytes)
```

### Function Usage
```java
String hex = HexUtil.toHexString(byteArray);
```
<br>

## 1.6 HttpClientUtil

## 1.6.1 getData

### Class Name
`HttpClientUtil`

### Function Name
`getData`

### Function Introduction
`주어진 URL로 HTTP GET 요청을 보내고 응답을 문자열로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| url | String | 요청할 URL | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 응답 바디 문자열 | M | |

### Function Declaration
```java
static String getData(String url) throws HttpClientException
```

### Function Usage
```java
String response = HttpClientUtil.getData("http://example.com/api");
```
<br>

## 1.6.2 getData (Typed)

### Class Name
`HttpClientUtil`

### Function Name
`getData`

### Function Introduction
`주어진 URL로 HTTP GET 요청을 보내고 응답을 지정된 클래스 타입으로 파싱하여 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| url | String | 요청할 URL | M | |
| responseType | Class&lt;T&gt; | 응답을 매핑할 클래스 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| T | 파싱된 응답 객체 | M | |

### Function Declaration
```java
static <T> T getData(String url, Class<T> responseType) throws HttpClientException
```

### Function Usage
```java
MyResponse response = HttpClientUtil.getData("http://example.com/api", MyResponse.class);
```
<br>

## 1.6.3 postData

### Class Name
`HttpClientUtil`

### Function Name
`postData`

### Function Introduction
`주어진 URL로 HTTP POST 요청을 보내고 응답을 문자열로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| url | String | 요청할 URL | M | |
| requestBody | String | 요청 바디 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 응답 바디 문자열 | M | |

### Function Declaration
```java
static String postData(String url, String requestBody) throws IOException, InterruptedException, HttpClientException
```

### Function Usage
```java
String response = HttpClientUtil.postData("http://example.com/api", "{\"key\":\"value\"}");
```
<br>

## 1.6.4 postData (Typed)

### Class Name
`HttpClientUtil`

### Function Name
`postData`

### Function Introduction
`주어진 URL로 HTTP POST 요청을 보내고 응답을 지정된 클래스 타입으로 파싱하여 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| url | String | 요청할 URL | M | |
| requestBody | String | 요청 바디 문자열 | M | |
| responseType | Class&lt;T&gt; | 응답을 매핑할 클래스 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| T | 파싱된 응답 객체 | M | |

### Function Declaration
```java
static <T> T postData(String url, String requestBody, Class<T> responseType) throws HttpClientException
```

### Function Usage
```java
MyResponse response = HttpClientUtil.postData("http://example.com/api", "{\"key\":\"value\"}", MyResponse.class);
```
<br>

## 1.7 IdGenerator

## 1.7.1 generateTxId

### Class Name
`IdGenerator`

### Function Name
`generateTxId`

### Function Introduction
`랜덤한 Transaction ID(UUID)를 생성합니다.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 생성된 Transaction ID | M | |

### Function Declaration
```java
static String generateTxId()
```

### Function Usage
```java
String txId = IdGenerator.generateTxId();
```
<br>

## 1.7.2 generateOfferId

### Class Name
`IdGenerator`

### Function Name
`generateOfferId`

### Function Introduction
`랜덤한 Offer ID(UUID)를 생성합니다.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 생성된 Offer ID | M | |

### Function Declaration
```java
static String generateOfferId()
```

### Function Usage
```java
String offerId = IdGenerator.generateOfferId();
```
<br>

## 1.7.3 generateUUID

### Class Name
`IdGenerator`

### Function Name
`generateUUID`

### Function Introduction
`임의의 UUID 문자열을 생성합니다.`

`UUID.randomUUID().toString()`을 반환합니다. `generateTxId`, `generateOfferId`와 형식이 같습니다.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 임의 UUID (하이픈 포함 36자) | M | |

### Function Declaration
```java
static String generateUUID()
```

### Function Usage
```java
String id = IdGenerator.generateUUID();
```
<br>

## 1.7.4 generateRefId

### Class Name
`IdGenerator`

### Function Name
`generateRefId`

### Function Introduction
`17자리 임의 참조 ID를 생성합니다.`

각 문자는 `SecureRandom`으로 `A-Z`, `a-z`, `0-9` 중에서 고릅니다.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 영문 대소문자와 숫자로 된 17자 문자열 | M | |

### Function Declaration
```java
static String generateRefId()
```

### Function Usage
```java
String refId = IdGenerator.generateRefId();
```
<br>

## 1.7.5 generateMessageId

### Class Name
`IdGenerator`

### Function Name
`generateMessageId`

### Function Introduction
`현재 시각과 임의 16진수 접미사로 메시지 ID를 생성합니다.`

형식은 JVM 기본 시간대의 `yyyyMMddHHmmss`, 숫자 6자리, 임의 UUID의 앞 8자리 소문자 16진수입니다. 숫자 6자리는 현재 밀리초에 1000을 곱한 값이라 끝 세 자리는 항상 `000`입니다.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 28자 메시지 ID | M | |

### Function Declaration
```java
static String generateMessageId()
```

### Function Usage
```java
String messageId = IdGenerator.generateMessageId();
```
<br>

## 1.8 JsonUtil

## 1.8.1 serializeAndSort

### Class Name
`JsonUtil`

### Function Name
`serializeAndSort`

### Function Introduction
`객체를 JSON 문자열로 직렬화하고 키를 정렬한 후 공백을 제거하여 반환합니다.(서명 원문 생성용)`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| obj | Object | 직렬화할 객체 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 정렬되고 공백이 제거된 JSON 문자열 | M | |

### Function Declaration
```java
static String serializeAndSort(Object obj)
```

### Function Usage
```java
String sortedJson = JsonUtil.serializeAndSort(myObject);
```
<br>

## 1.8.2 serializeToJson

### Class Name
`JsonUtil`

### Function Name
`serializeToJson`

### Function Introduction
`객체를 JSON 문자열로 직렬화합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| obj | Object | 직렬화할 객체 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | JSON 문자열 | M | |

### Function Declaration
```java
static String serializeToJson(Object obj)
```

### Function Usage
```java
String json = JsonUtil.serializeToJson(myObject);
```
<br>

## 1.8.3 deserializeFromJson

### Class Name
`JsonUtil`

### Function Name
`deserializeFromJson`

### Function Introduction
`JSON 문자열을 지정된 클래스 타입의 객체로 역직렬화합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| jsonString | String | JSON 문자열 | M | |
| clazz | Class&lt;T&gt; | 역직렬화할 클래스 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| T | 역직렬화된 객체 | M | |

### Function Declaration
```java
static <T> T deserializeFromJson(String jsonString, Class<T> clazz)
```

### Function Usage
```java
MyObject obj = JsonUtil.deserializeFromJson(jsonString, MyObject.class);
```
<br>

## 1.8.4 deserializeFromJson (TypeReference)

### Class Name
`JsonUtil`

### Function Name
`deserializeFromJson`

### Function Introduction
`JSON 문자열을 TypeReference를 사용하여 복잡한 제네릭 타입의 객체로 역직렬화합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| jsonString | String | JSON 문자열 | M | |
| typeReference | TypeReference&lt;T&gt; | 역직렬화할 타입 레퍼런스 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| T | 역직렬화된 객체 | M | |

### Function Declaration
```java
static <T> T deserializeFromJson(String jsonString, TypeReference<T> typeReference)
```

### Function Usage
```java
List<String> list = JsonUtil.deserializeFromJson(jsonString, new TypeReference<List<String>>(){});
```
<br>

## 1.9 NonceGenerator

## 1.9.1 generate16ByteNonce

### Class Name
`NonceGenerator`

### Function Name
`generate16ByteNonce`

### Function Introduction
`16바이트 길이의 랜덤한 Nonce를 생성합니다.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 16바이트 Nonce | M | |

### Function Declaration
```java
static byte[] generate16ByteNonce()
```

### Function Usage
```java
byte[] nonce = NonceGenerator.generate16ByteNonce();
```
<br>

## 1.10 QrMaker

## 1.10.1 makeQrImage (Object)

### Class Name
`QrMaker`

### Function Name
`makeQrImage`

### Function Introduction
`객체를 JSON으로 직렬화한 후 QR 코드 이미지를 생성하여 QrImageData 객체로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | Object | QR 코드로 변환할 데이터 객체 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| QrImageData | 생성된 QR 이미지 데이터 | M | |

### Function Declaration
```java
static QrImageData makeQrImage(final Object data)
```

### Function Usage
```java
QrImageData qrData = QrMaker.makeQrImage(myObject);
```
<br>

## 1.10.2 makeQrImage (Raw)

### Class Name
`QrMaker`

### Function Name
`makeQrImage`

### Function Introduction
`문자열 내용을 QR 코드 이미지(byte array)로 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| contents | String | QR 코드로 변환할 문자열 내용 | M | |
| format | String | 이미지 포맷 (예: "PNG") | M | |
| width | int | 이미지 너비 | M | |
| height | int | 이미지 높이 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 QR 이미지 바이트 배열 | M | |

### Function Declaration
```java
static byte[] makeQrImage(final String contents, final String format, int width, int height)
```

### Function Usage
```java
byte[] qrBytes = QrMaker.makeQrImage("data", "png", 300, 300);
```
<br>

## 1.10.3 makeQrBitMatrix

### Class Name
`QrMaker`

### Function Name
`makeQrBitMatrix`

### Function Introduction
`문자열 내용을 QR 코드 BitMatrix로 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| contents | String | QR 코드로 변환할 문자열 내용 | M | |
| width | int | 이미지 너비 | M | |
| height | int | 이미지 높이 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| BitMatrix | 생성된 QR BitMatrix | M | |

### Function Declaration
```java
static BitMatrix makeQrBitMatrix(String contents, int width, int height) throws WriterException
```

### Function Usage
```java
BitMatrix matrix = QrMaker.makeQrBitMatrix("data", 300, 300);
```
<br>

## 1.11 QrUtil

## 1.11.1 convertQrImage

### Class Name
`QrUtil`

### Function Name
`convertQrImage`

### Function Introduction
`데이터를 QR 코드로 변환하여 Base64 인코딩된 문자열(Data URI Scheme)로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | String | QR 코드로 변환할 데이터 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | Base64 인코딩된 QR 이미지 문자열 | M | |

### Function Declaration
```java
static String convertQrImage(String data)
```

### Function Usage
```java
String base64Qr = QrUtil.convertQrImage("data");
```
<br>

## 1.12 ValidationUtil

## 1.12.1 validate

### Class Name
`ValidationUtil`

### Function Name
`validate`

### Function Introduction
`객체의 유효성을 검증합니다. (Jakarta Bean Validation)`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| obj | T | 검증할 객체 | M | |

### Output Parameters
n/a (유효하지 않으면 예외 발생)

### Function Declaration
```java
static <T> void validate(T obj)
```

### Function Usage
```java
ValidationUtil.validate(myObject);
```
<br>


## 1.16 BaseBlockChainUtil

## 1.16.1 connect

### Class Name
`BaseBlockChainUtil`

### Function Name
`connect`

### Function Introduction
`블록체인 네트워크에 연결합니다.`

`config.getBlockChainType()`에 맞는 blockchain SDK `ContractApi`(`FABRIC`이면 Fabric, 그 밖에는 EVM)를 `propertiesFilePath`로 만들고, 이를 감싼 SDK 기본 `BlockChainManagerInterface` 구현체(1.24 참조)를 반환합니다. DID Document는 `config.getRoleType()`으로 등록합니다. 실패하면 `CommonSdkException`(`BLOCKCHAIN_CONNECT_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| config | BlockChainConfig | 블록체인 설정 정보 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| BlockChainManagerInterface | 블록체인 매니저 인터페이스 | M | |

### Function Declaration
```java
static BlockChainManagerInterface connect(BlockChainConfig config) throws CommonSdkException
```

### Function Usage
```java
BlockChainManagerInterface manager = BaseBlockChainUtil.connect(config);
```
<br>

## 1.16.2 registerDidDocument

### Class Name
`BaseBlockChainUtil`

### Function Name
`registerDidDocument`

### Function Introduction
`블록체인에 DID Document를 등록합니다.`

`blockChain.registerDidDocument(did, didDocument)`를 호출합니다. 1.24.1에 적은 대로 현재 버전의 기본 구현체로는 일반 DID Document를 등록할 수 없습니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| did | String | 등록할 DID | M | |
| didDocument | DidDocument | 등록할 DID Document 객체 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void registerDidDocument(BlockChainManagerInterface blockChain, String did, DidDocument didDocument) throws CommonSdkException
```

### Function Usage
```java
BaseBlockChainUtil.registerDidDocument(manager, did, doc);
```
<br>

## 1.16.3 getDidDocument

### Class Name
`BaseBlockChainUtil`

### Function Name
`getDidDocument`

### Function Introduction
`블록체인에서 DID Document를 조회합니다.`

`blockChain.getDidDocument(did)`를 호출합니다(1.24.2 참조).

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| did | String | 조회할 DID | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocument | 조회된 DID Document | M | |

### Function Declaration
```java
static DidDocument getDidDocument(BlockChainManagerInterface blockChain, String did) throws CommonSdkException
```

### Function Usage
```java
DidDocument doc = BaseBlockChainUtil.getDidDocument(manager, did);
```
<br>

## 1.16.4 registerVcMetadata

### Class Name
`BaseBlockChainUtil`

### Function Name
`registerVcMetadata`

### Function Introduction
`블록체인에 VC 메타데이터를 등록합니다.`

`blockChain.registerVcMetadata(vcId, vcMetadata)`를 호출합니다(1.24.3 참조). 기본 구현체는 `vcId`를 쓰지 않고 `vcMetadata` 안의 ID를 씁니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| vcId | String | VC 식별자 | M | |
| vcMetadata | VcMetadata | VC 메타데이터 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void registerVcMetadata(BlockChainManagerInterface blockChain, String vcId, VcMetadata vcMetadata) throws CommonSdkException
```

### Function Usage
```java
BaseBlockChainUtil.registerVcMetadata(manager, vcId, meta);
```
<br>

## 1.16.5 getVcMetadata

### Class Name
`BaseBlockChainUtil`

### Function Name
`getVcMetadata`

### Function Introduction
`블록체인에서 VC 메타데이터를 조회합니다.`

`blockChain.getVcMetadata(vcId)`를 호출합니다(1.24.4 참조).

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| vcId | String | 조회할 VC 식별자 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VcMetadata | 조회된 VC 메타데이터 | M | |

### Function Declaration
```java
static VcMetadata getVcMetadata(BlockChainManagerInterface blockChain, String vcId) throws CommonSdkException
```

### Function Usage
```java
VcMetadata meta = BaseBlockChainUtil.getVcMetadata(manager, vcId);
```
<br>

## 1.16.6 updateDidDocStatus

### Class Name
`BaseBlockChainUtil`

### Function Name
`updateDidDocStatus`

### Function Introduction
`DID Document의 상태를 업데이트합니다.`

`blockChain.updateDidDocStatus(did, status)`를 호출합니다(1.24.5 참조). 기본 구현체를 쓰면 EVM에서는 결과가 null입니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| did | String | 대상 DID | M | |
| status | DidDocStatus | 변경할 상태 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocument | 업데이트된 DID Document. EVM에서는 null | O | |

### Function Declaration
```java
static DidDocument updateDidDocStatus(BlockChainManagerInterface blockChain, String did, DidDocStatus status) throws CommonSdkException
```

### Function Usage
```java
BaseBlockChainUtil.updateDidDocStatus(manager, did, DidDocStatus.DEACTIVATED);
```
<br>

## 1.16.7 updateVcStatus

### Class Name
`BaseBlockChainUtil`

### Function Name
`updateVcStatus`

### Function Introduction
`VC의 상태를 업데이트합니다.`

`blockChain.updateVcStatus(vcId, status)`를 호출합니다(1.24.6 참조).

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| vcId | String | 대상 VC 식별자 | M | |
| status | VcStatus | 변경할 상태 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void updateVcStatus(BlockChainManagerInterface blockChain, String vcId, VcStatus status) throws CommonSdkException
```

### Function Usage
```java
BaseBlockChainUtil.updateVcStatus(manager, vcId, VcStatus.REVOKED);
```
<br>

## 1.16.8 removeIndex

### Class Name
`BaseBlockChainUtil`

### Function Name
`removeIndex`

### Function Introduction
`블록체인 매니저를 통해 원장의 인덱스 항목 하나를 삭제합니다.`

`blockChain.removeIndex(index)`를 호출합니다. 기본 구현체는 Hyperledger Fabric에서만 동작합니다(1.24.7 참조).

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |
| index | String | 삭제할 인덱스 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void removeIndex(BlockChainManagerInterface blockChain, String index) throws CommonSdkException
```

### Function Usage
```java
BaseBlockChainUtil.removeIndex(manager, index);
```
<br>

## 1.16.9 removeIndexAll

### Class Name
`BaseBlockChainUtil`

### Function Name
`removeIndexAll`

### Function Introduction
`블록체인 매니저를 통해 원장의 인덱스 항목을 모두 삭제합니다.`

`blockChain.removeIndexAll()`을 호출합니다. 기본 구현체는 Hyperledger Fabric에서만 동작합니다(1.24.8 참조).

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | 블록체인 매니저 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void removeIndexAll(BlockChainManagerInterface blockChain) throws CommonSdkException
```

### Function Usage
```java
BaseBlockChainUtil.removeIndexAll(manager);
```
<br>

## 1.16.10 findDidDocument

### Class Name
`BaseBlockChainUtil`

### Function Name
`findDidDocument`

### Function Introduction
`이미 만든 ContractApi로 DID Document와 상태를 함께 조회합니다.`

`contractApi.getDidDoc(did)`를 호출합니다. `getDidDocument`(1.16.3)와 달리 문서 상태도 함께 반환합니다. 실패하면 `CommonSdkException`(`BLOCKCHAIN_GET_DID_DOCUMENT_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| contractApi | ContractApi | blockchain SDK의 `ContractApi`. 호출자가 만들어 재사용 | M | |
| did | String | 조회할 DID Key URL (예: `did:example:issuer?versionId=1`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocAndStatus | DID Document(`getDocument()`)와 상태(`getStatus()`) | M | |

### Function Declaration
```java
static DidDocAndStatus findDidDocument(ContractApi contractApi, String did) throws CommonSdkException
```

### Function Usage
```java
ContractApi contractApi = BaseBlockChainUtil.createContractApi(config);
DidDocAndStatus result = BaseBlockChainUtil.findDidDocument(contractApi, "did:example:issuer?versionId=1");
DidDocument doc = result.getDocument();
```
<br>

## 1.16.11 createContractApi

### Class Name
`BaseBlockChainUtil`

### Function Name
`createContractApi`

### Function Introduction
`설정으로 blockchain SDK의 ContractApi를 생성합니다.`

`blockChainType`이 `FABRIC`이면 Fabric, 그 밖의 값(null 포함)이면 EVM용 `ContractApi`를 `propertiesFilePath`의 설정 파일로 만듭니다. `roleType`은 쓰지 않습니다. `connect`와 달리 `ContractApi`를 그대로 돌려주므로 호출자가 인스턴스 하나를 두고 blockchain SDK 함수를 직접 호출할 수 있습니다. 실패하면 `CommonSdkException`(`BLOCKCHAIN_CONNECT_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| config | BlockChainConfig | 블록체인 설정 (1.25 참조) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| ContractApi | Fabric 또는 EVM `ContractApi` | M | |

### Function Declaration
```java
static ContractApi createContractApi(BlockChainConfig config) throws CommonSdkException
```

### Function Usage
```java
ContractApi contractApi = BaseBlockChainUtil.createContractApi(config);
```
<br>

## 1.17 BaseCryptoUtil

## 1.17.1 generateKeyPair

### Class Name
`BaseCryptoUtil`

### Function Name
`generateKeyPair`

### Function Introduction
`지정된 ECC 곡선 타입을 사용하여 키 페어를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| curveType | EccCurveType | ECC 곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| KeyPairInterface | 생성된 키 페어 인터페이스 | M | |

### Function Declaration
```java
static KeyPairInterface generateKeyPair(EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
KeyPairInterface pair = BaseCryptoUtil.generateKeyPair(EccCurveType.SECP256R1);
```
<br>

## 1.17.2 generateSharedSecret

### Class Name
`BaseCryptoUtil`

### Function Name
`generateSharedSecret`

### Function Introduction
`공개키와 개인키를 사용하여 공유 비밀키(Shared Secret)를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| publicKey | byte[] | 상대방의 공개키 | M | |
| privateKey | byte[] | 자신의 개인키 | M | |
| curveType | EccCurveType | ECC 곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 공유 비밀키 | M | |

### Function Declaration
```java
static byte[] generateSharedSecret(byte[] publicKey, byte[] privateKey, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
byte[] secret = BaseCryptoUtil.generateSharedSecret(pubKey, privKey, EccCurveType.SECP256R1);
```
<br>

## 1.17.3 generateNonce

### Class Name
`BaseCryptoUtil`

### Function Name
`generateNonce`

### Function Introduction
`지정된 길이의 난수(Nonce)를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| length | int | 생성할 Nonce 길이 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 Nonce | M | |

### Function Declaration
```java
static byte[] generateNonce(int length) throws CommonSdkException
```

### Function Usage
```java
byte[] nonce = BaseCryptoUtil.generateNonce(16);
```
<br>

## 1.17.4 verifySignature

### Class Name
`BaseCryptoUtil`

### Function Name
`verifySignature`

### Function Introduction
`공개키를 사용하여 디지털 서명을 검증합니다.`

crypto SDK는 `message`를 해시값으로 보고 검증하므로 데이터 자체가 아니라 서명 대상 데이터의 SHA-256 해시를 넘겨야 합니다. 검증에 실패하면 `CommonSdkException`(`SIGNATURE_VERIFICATION_FAILED`), `curveType`이 null이면 `INVALID_ECC_CURVE_TYPE`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encodedPublicKey | String | Multibase 인코딩된 압축 공개키 | M | |
| signature | String | Multibase 인코딩된 Compact 서명 | M | |
| message | byte[] | 서명 대상 데이터의 SHA-256 해시 | M | |
| curveType | EccCurveType | ECC 곡선 타입 | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifySignature(String encodedPublicKey, String signature, byte[] message, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
BaseCryptoUtil.verifySignature(pubKeyStr, sigStr, msgBytes, EccCurveType.SECP256R1);
```
<br>

## 1.17.5 compressPublicKey

### Class Name
`BaseCryptoUtil`

### Function Name
`compressPublicKey`

### Function Introduction
`공개키를 압축합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| publicKey | byte[] |압축되지 않은 공개키 | M | |
| curveType | EccCurveType | ECC 곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 압축된 공개키 | M | |

### Function Declaration
```java
static byte[] compressPublicKey(byte[] publicKey, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
byte[] compressed = BaseCryptoUtil.compressPublicKey(pubKey, EccCurveType.SECP256R1);
```
<br>

## 1.17.6 decompressPublicKey

### Class Name
`BaseCryptoUtil`

### Function Name
`decompressPublicKey`

### Function Introduction
`압축된 공개키를 압축 해제합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| compressedKey | byte[] | 압축된 공개키 | M | |
| curveType | EccCurveType | ECC 곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 압축 해제된 공개키 | M | |

### Function Declaration
```java
static byte[] decompressPublicKey(byte[] compressedKey, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
byte[] uncompressed = BaseCryptoUtil.decompressPublicKey(compKey, EccCurveType.SECP256R1);
```
<br>

## 1.17.7 mergeSharedSecretAndNonce

### Class Name
`BaseCryptoUtil`

### Function Name
`mergeSharedSecretAndNonce`

### Function Introduction
`공유 비밀키와 Nonce를 병합하여 세션 키를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| sharedSecret | byte[] | 공유 비밀키 | M | |
| nonce | byte[] | Nonce | M | |
| cipherType | SymmetricCipherType | 대칭키 암호화 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 세션 키 | M | |

### Function Declaration
```java
static byte[] mergeSharedSecretAndNonce(byte[] sharedSecret, byte[] nonce, SymmetricCipherType cipherType) throws CommonSdkException
```

### Function Usage
```java
byte[] sessionKey = BaseCryptoUtil.mergeSharedSecretAndNonce(secret, nonce, SymmetricCipherType.AES_256_CBC);
```
<br>

## 1.17.8 encrypt

### Class Name
`BaseCryptoUtil`

### Function Name
`encrypt`

### Function Introduction
`데이터를 대칭키로 암호화합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| plainText | byte[] | 암호화할 평문 데이터 | M | |
| key | byte[] | 암호화 키 | M | |
| iv | byte[] | 초기화 벡터(IV) | M | |
| cipherType | SymmetricCipherType | 대칭키 암호화 타입 | M | |
| paddingType | SymmetricPaddingType | 패딩 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 암호화된 데이터 | M | |

### Function Declaration
```java
static byte[] encrypt(byte[] plainText, byte[] key, byte[] iv, SymmetricCipherType cipherType, SymmetricPaddingType paddingType) throws CommonSdkException
```

### Function Usage
```java
byte[] encrypted = BaseCryptoUtil.encrypt(plain, key, iv, SymmetricCipherType.AES_256_CBC, SymmetricPaddingType.PKCS5);
```
<br>

## 1.17.9 decrypt

### Class Name
`BaseCryptoUtil`

### Function Name
`decrypt`

### Function Introduction
`암호화된 데이터를 대칭키로 복호화합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| cipherText | byte[] | 복호화할 암호문 데이터 | M | |
| key | byte[] | 복호화 키 | M | |
| iv | byte[] | 초기화 벡터(IV) | M | |
| cipherType | SymmetricCipherType | 대칭키 암호화 타입 | M | |
| paddingType | SymmetricPaddingType | 패딩 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 복호화된 데이터 | M | |

### Function Declaration
```java
static byte[] decrypt(byte[] cipherText, byte[] key, byte[] iv, SymmetricCipherType cipherType, SymmetricPaddingType paddingType) throws CommonSdkException
```

### Function Usage
```java
byte[] decrypted = BaseCryptoUtil.decrypt(encrypted, key, iv, SymmetricCipherType.AES_256_CBC, SymmetricPaddingType.PKCS5);
```
<br>

## 1.17.10 verifySignature (Bytes)

### Class Name
`BaseCryptoUtil`

### Function Name
`verifySignature`

### Function Introduction
`바이트 배열로 받은 디지털 서명을 검증합니다.`

서명을 Multibase로 디코딩하지 않는 점만 1.17.4와 다릅니다. JWT에서 Base64URL로 디코딩한 서명에 씁니다. 검증에 실패하면 `CommonSdkException`(`SIGNATURE_VERIFICATION_FAILED`), `curveType`이 null이면 `INVALID_ECC_CURVE_TYPE`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encodedPublicKey | String | Multibase 인코딩된 압축 공개키 (디코딩 시 33바이트) | M | |
| signatureBytes | byte[] | Compact 서명 바이트 | M | |
| message | byte[] | 서명 대상 데이터의 SHA-256 해시 | M | |
| curveType | EccCurveType | ECC 곡선 타입 | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifySignature(String encodedPublicKey, byte[] signatureBytes, byte[] message, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
BaseCryptoUtil.verifySignature(pubKeyStr, sigBytes, hashBytes, EccCurveType.SECP256R1);
```
<br>

## 1.17.11 decrypt (Multibase)

### Class Name
`BaseCryptoUtil`

### Function Name
`decrypt`

### Function Introduction
`Multibase 인코딩된 암호문을 대칭키로 복호화합니다.`

`encodedCipherText`를 Multibase로 디코딩한 뒤 1.17.9와 같이 동작합니다. 디코딩에 실패하면 `CommonSdkException`(`DECODING_FAILED`), 복호화에 실패하면 `DECRYPTION_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encodedCipherText | String | Multibase 인코딩된 암호문 | M | |
| key | byte[] | 복호화 키 | M | |
| iv | byte[] | 초기화 벡터(IV) | M | |
| cipherType | SymmetricCipherType | 대칭키 암호화 타입 | M | |
| paddingType | SymmetricPaddingType | 패딩 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 복호화된 데이터 | M | |

### Function Declaration
```java
static byte[] decrypt(String encodedCipherText, byte[] key, byte[] iv, SymmetricCipherType cipherType, SymmetricPaddingType paddingType) throws CommonSdkException
```

### Function Usage
```java
byte[] plain = BaseCryptoUtil.decrypt(encodedCipherText, sessionKey, iv, SymmetricCipherType.AES_256_CBC, SymmetricPaddingType.PKCS5);
```
<br>

## 1.17.12 mergeNonce (Bytes)

### Class Name
`BaseCryptoUtil`

### Function Name
`mergeNonce`

### Function Introduction
`클라이언트 nonce와 서버 nonce를 하나로 병합합니다.`

`clientNonce` 뒤에 `serverNonce`를 이어 붙인 값의 SHA-256 해시를 반환합니다(crypto SDK `DigestUtils.mergeNonce`). `mergeSharedSecretAndNonce`와 달리 키 길이로 자르지 않습니다. 인자가 null이면 `CommonSdkException`(`NONCE_MERGE_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| clientNonce | byte[] | 클라이언트 nonce | M | |
| serverNonce | byte[] | 서버 nonce | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 병합된 nonce (32바이트) | M | |

### Function Declaration
```java
static byte[] mergeNonce(byte[] clientNonce, byte[] serverNonce) throws CommonSdkException
```

### Function Usage
```java
byte[] mergedNonce = BaseCryptoUtil.mergeNonce(clientNonceBytes, serverNonceBytes);
```
<br>

## 1.17.13 mergeNonce (Multibase)

### Class Name
`BaseCryptoUtil`

### Function Name
`mergeNonce`

### Function Introduction
`Multibase 인코딩된 nonce 두 개를 병합합니다.`

두 값을 Multibase로 디코딩한 뒤 1.17.12를 호출합니다. 디코딩에 실패해도 `NONCE_MERGE_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encodedClientNonce | String | Multibase 인코딩된 클라이언트 nonce | M | |
| encodedServerNonce | String | Multibase 인코딩된 서버 nonce | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 병합된 nonce (32바이트) | M | |

### Function Declaration
```java
static byte[] mergeNonce(String encodedClientNonce, String encodedServerNonce) throws CommonSdkException
```

### Function Usage
```java
byte[] mergedNonce = BaseCryptoUtil.mergeNonce(encodedClientNonce, encodedServerNonce);
```
<br>

## 1.18 BaseCoreDidUtil

## 1.18.1 parseDidDoc (String)

### Class Name
`BaseCoreDidUtil`

### Function Name
`parseDidDoc`

### Function Introduction
`DID Document JSON 문자열을 파싱하여 DidManager를 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocJson | String | DID Document JSON 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidManager | DidManager 인스턴스 | M | |

### Function Declaration
```java
static DidManager parseDidDoc(String didDocJson) throws CommonSdkException
```

### Function Usage
```java
DidManager manager = BaseCoreDidUtil.parseDidDoc(jsonStr);
```
<br>

## 1.18.2 parseDidDoc (Object)

### Class Name
`BaseCoreDidUtil`

### Function Name
`parseDidDoc`

### Function Introduction
`DID Document 객체를 파싱합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocument | DidDocument | DID Document 객체 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidManager | DidManager 인스턴스 | M | |

### Function Declaration
```java
static DidManager parseDidDoc(DidDocument didDocument) throws CommonSdkException
```

### Function Usage
```java
DidManager manager = BaseCoreDidUtil.parseDidDoc(doc);
```
<br>

## 1.18.3 getVerificationMethod (Manager)

### Class Name
`BaseCoreDidUtil`

### Function Name
`getVerificationMethod`

### Function Introduction
`DidManager에서 Key ID로 Verification Method를 조회합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didManager | DidManager | DidManager 인스턴스 | M | |
| keyId | String | 조회할 Key ID | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VerificationMethod | 조회된 Verification Method | M | |

### Function Declaration
```java
static VerificationMethod getVerificationMethod(DidManager didManager, String keyId) throws CommonSdkException
```

### Function Usage
```java
VerificationMethod method = BaseCoreDidUtil.getVerificationMethod(manager, "key-1");
```
<br>

## 1.18.4 getVerificationMethod (Document)

### Class Name
`BaseCoreDidUtil`

### Function Name
`getVerificationMethod`

### Function Introduction
`DidDocument에서 Key ID로 Verification Method를 조회합니다.`

`id`가 `keyId`와 같거나 `#` + `keyId`로 끝나는 첫 검증 메서드를 반환합니다. 키 ID 부분(예: `assert`)을 넘겨야 합니다. `did:example:issuer?versionId=1#assert` 같은 전체 DID Key URL은 `assert` 같은 짧은 id와 맞지 않습니다. 맞는 것이 없으면 `CommonSdkException`(`DID_DOC_VERIFICATION_METHOD_NOT_FOUND`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocument | DidDocument | DidDocument 객체 | M | |
| keyId | String | 조회할 Key ID | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VerificationMethod | 조회된 Verification Method | M | |

### Function Declaration
```java
static VerificationMethod getVerificationMethod(DidDocument didDocument, String keyId) throws CommonSdkException
```

### Function Usage
```java
VerificationMethod method = BaseCoreDidUtil.getVerificationMethod(doc, "key-1");
```
<br>

## 1.18.5 getPublicKey

### Class Name
`BaseCoreDidUtil`

### Function Name
`getPublicKey`

### Function Introduction
`DID Document에서 특정 Key ID에 해당하는 공개키를 조회합니다.`

1.18.4의 규칙으로 검증 메서드를 찾아 `publicKeyMultibase`를 반환합니다. 맞는 메서드가 없으면 `CommonSdkException`(`DID_DOC_VERIFICATION_METHOD_NOT_FOUND`), 메서드에 `publicKeyMultibase`가 없으면 `DID_DOCUMENT_VERIFICATION_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocument | DidDocument | DidDocument 객체 | M | |
| keyId | String | 조회할 Key ID | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 공개키 (`publicKeyMultibase`) | M | |

### Function Declaration
```java
static String getPublicKey(DidDocument didDocument, String keyId) throws CommonSdkException
```

### Function Usage
```java
String pubKey = BaseCoreDidUtil.getPublicKey(doc, "key-1");
```
<br>

## 1.18.6 verifyDidDocKeyProofs

### Class Name
`BaseCoreDidUtil`

### Function Name
`verifyDidDocKeyProofs`

### Function Introduction
`DID Document 내부의 Key Proof들을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocument | DidDocument | 검증할 DID Document | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifyDidDocKeyProofs(DidDocument didDocument) throws CommonSdkException
```

### Function Usage
```java
BaseCoreDidUtil.verifyDidDocKeyProofs(doc);
```
<br>

## 1.18.7 createDidDocument

### Class Name
`BaseCoreDidUtil`

### Function Name
`createDidDocument`

### Function Introduction
`새로운 DID Document를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didManager | DidManager | DidManager 인스턴스 | M | |
| did | String | 생성할 DID | M | |
| controller | String | Controller DID | M | |
| didKeyInfos | List&lt;DidKeyInfo&gt; | 키 정보 목록 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocument | 생성된 DID Document | M | |

### Function Declaration
```java
static DidDocument createDidDocument(DidManager didManager, String did, String controller, List<DidKeyInfo> didKeyInfos) throws CommonSdkException
```

### Function Usage
```java
DidDocument doc = BaseCoreDidUtil.createDidDocument(manager, did, controller, keys);
```
<br>

## 1.18.8 signAndAddProof

### Class Name
`BaseCoreDidUtil`

### Function Name
`signAndAddProof`

### Function Introduction
`DID Document에 서명을 수행하고 Proof를 추가합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didManager | DidManager | 문서를 포함한 DidManager | M | |
| walletManager | WalletManagerInterface | 서명에 사용할 월렛 매니저 | M | |
| signingKeyIds | List&lt;String&gt; | 서명할 Key ID 목록 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocument | 서명된 DID Document | M | |

### Function Declaration
```java
static DidDocument signAndAddProof(DidManager didManager, WalletManagerInterface walletManager, List<String> signingKeyIds) throws CommonSdkException
```

### Function Usage
```java
DidDocument signedDoc = BaseCoreDidUtil.signAndAddProof(manager, wallet, keyIds);
```
<br>


## 1.18.9 setDidKeyType

### Class Name
`BaseCoreDidUtil`

### Function Name
`setDidKeyType`

### Function Introduction
`월렛 키 알고리즘 이름을 DID 키 타입 문자열로 변환합니다.`

`Rsa2048`은 `RsaVerificationKey2018`, `Secp256r1`은 `Secp256r1VerificationKey2018`, `Secp256k1`은 `Secp256k1VerificationKey2018`로 바꿉니다. 입력 이름은 월렛 `KeyElement.getAlgorithm()`의 값입니다. `algo`가 null이면 `NullPointerException`이 발생합니다. 이름과 달리 값을 바꿔 돌려줄 뿐 상태를 바꾸지 않습니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| algo | String | 키 알고리즘 이름 (`Rsa2048`, `Secp256r1`, `Secp256k1`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | DID 키 타입. 그 밖의 이름이면 null | O | |

### Function Declaration
```java
static String setDidKeyType(String algo)
```

### Function Usage
```java
String keyType = BaseCoreDidUtil.setDidKeyType("Secp256r1"); // "Secp256r1VerificationKey2018"
```
<br>

## 1.18.10 createDefaultProofPurposes

### Class Name
`BaseCoreDidUtil`

### Function Name
`createDefaultProofPurposes`

### Function Introduction
`키 ID별 기본 proof purpose 매핑을 생성합니다.`

`LinkedHashMap`을 반환합니다. `auth`는 `AUTHENTICATION`, `assert`는 `ASSERTION_METHOD`, `keyagree`는 `KEY_AGREEMENT`, `invoke`는 `CAPABILITY_INVOCATION`입니다. 각 목록은 수정할 수 없습니다. 여기서 `ProofPurpose`는 4.1.3의 열거형이 아니라 datamodel SDK의 `org.omnione.did.data.model.enums.did.ProofPurpose`입니다. 이 맵을 `getDidKeyInfosFromWallet`과 `getSigningKeyIds`에 넘깁니다.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Map&lt;String, List&lt;ProofPurpose&gt;&gt; | 키 ID별 proof purpose 목록 | M | |

### Function Declaration
```java
static Map<String, List<ProofPurpose>> createDefaultProofPurposes()
```

### Function Usage
```java
Map<String, List<ProofPurpose>> purposes = BaseCoreDidUtil.createDefaultProofPurposes();
```
<br>

## 1.18.11 getDidKeyInfosFromWallet

### Class Name
`BaseCoreDidUtil`

### Function Name
`getDidKeyInfosFromWallet`

### Function Introduction
`월렛의 모든 키에 대해 DID 키 정보를 만듭니다.`

`walletManager.getKeyIdList()`의 키 ID마다 키 ID, DID 키 타입(키 알고리즘에 `setDidKeyType` 적용), 공개키, `controller`, `AuthType.Free`, 해당 키 ID의 purpose(`purposes`에 없으면 빈 목록)를 채웁니다. 알고리즘을 변환할 수 없는 키는 키 타입이 null입니다. 월렛 오류가 나면 `CommonSdkException`(`FAILED_TO_LOAD_KEY_ELEMENT`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 연결된 월렛 매니저 | M | |
| controller | String | Controller DID | M | |
| purposes | Map&lt;String, List&lt;ProofPurpose&gt;&gt; | 키 ID별 proof purpose 목록 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| List&lt;DidKeyInfo&gt; | 월렛 키마다 하나씩 만든 DID 키 정보 목록 | M | |

### Function Declaration
```java
static List<DidKeyInfo> getDidKeyInfosFromWallet(WalletManagerInterface walletManager, String controller, Map<String, List<ProofPurpose>> purposes)
```

### Function Usage
```java
List<DidKeyInfo> keyInfos = BaseCoreDidUtil.getDidKeyInfosFromWallet(wallet, "did:example:issuer", purposes);
DidDocument doc = BaseCoreDidUtil.createDidDocument(new DidManager(), "did:example:issuer", "did:example:issuer", keyInfos);
```
<br>

## 1.18.12 getSigningKeyIds

### Class Name
`BaseCoreDidUtil`

### Function Name
`getSigningKeyIds`

### Function Introduction
`DID Document에 서명할 키 ID 목록을 반환합니다.`

`KEY_AGREEMENT`가 아닌 purpose를 하나 이상 가진 키 ID를 모두 반환합니다. `createDefaultProofPurposes()`를 넘기면 `auth`, `assert`, `invoke`가 나옵니다. 결과를 `signAndAddProof`에 넘깁니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| purposes | Map&lt;String, List&lt;ProofPurpose&gt;&gt; | 키 ID별 proof purpose 목록 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| List&lt;String&gt; | 맵 순서대로 정렬된 서명 키 ID 목록 | M | |

### Function Declaration
```java
static List<String> getSigningKeyIds(Map<String, List<ProofPurpose>> purposes)
```

### Function Usage
```java
List<String> signingKeyIds = BaseCoreDidUtil.getSigningKeyIds(purposes);
DidDocument signedDoc = BaseCoreDidUtil.signAndAddProof(manager, wallet, signingKeyIds);
```
<br>

## 1.18.13 parseDid

### Class Name
`BaseCoreDidUtil`

### Function Name
`parseDid`

### Function Introduction
`DID Document JSON 문자열에서 DID(id 필드)를 읽습니다.`

JSON을 datamodel SDK의 `DidDocument`로 파싱해 `getId()`를 반환합니다. 문서를 검증하지는 않습니다. 파싱에 실패하면 `CommonSdkException`(`INVALID_DID_DOCUMENT`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocJson | String | DID Document JSON 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | DID (문서의 `id`) | M | |

### Function Declaration
```java
static String parseDid(String didDocJson) throws CommonSdkException
```

### Function Usage
```java
String did = BaseCoreDidUtil.parseDid(didDocJson);
```
<br>

## 1.19 BaseAccessTokenUtil

## 1.19.1 splitJwtToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`splitJwtToken`

### Function Introduction
`JWT 토큰을 Header, Payload, Signature 부분으로 분리합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| jwtToken | String | 분리할 JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| JwtComponents | 분리된 JWT 구성 요소 | M | |

### Function Declaration
```java
static JwtComponents splitJwtToken(String jwtToken) throws CommonSdkException
```

### Function Usage
```java
JwtComponents components = BaseAccessTokenUtil.splitJwtToken(tokenStr);
```
<br>

## 1.19.2 verifyJwtSignature

### Class Name
`BaseAccessTokenUtil`

### Function Name
`verifyJwtSignature`

### Function Introduction
`JWT 토큰의 서명을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| jwtComponents | JwtComponents | JWT 구성 요소 | M | |
| publicKey | String | 검증할 공개키 (Multibase) | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifyJwtSignature(JwtComponents jwtComponents, String publicKey) throws CommonSdkException
```

### Function Usage
```java
BaseAccessTokenUtil.verifyJwtSignature(components, pubKey);
```
<br>

## 1.19.3 validateTokenAndExtractPii

### Class Name
`BaseAccessTokenUtil`

### Function Name
`validateTokenAndExtractPii`

### Function Introduction
`토큰을 검증하고 페이로드에서 PII(개인식별정보)를 추출합니다.`

`verifyJwt`(1.19.11)와 같은 단계를 실행한 뒤 페이로드에 `extractPiiFromPayload`(1.19.9)를 적용한 값을 반환합니다. 각 단계는 해당 절에 적은 대로 `CommonSdkException`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| jwtToken | String | 검증할 JWT 토큰 | M | |
| signerDidDocument | DidDocument | 토큰 서명자의 DID Document | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | `pii` 클레임 값. 없으면 `sub` 값 | M | |

### Function Declaration
```java
static String validateTokenAndExtractPii(String jwtToken, DidDocument signerDidDocument)
```

### Function Usage
```java
String pii = BaseAccessTokenUtil.validateTokenAndExtractPii(token, signerDidDocument);
```
<br>

## 1.19.4 generateAccessToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`generateAccessToken`

### Function Introduction
`액세스 토큰을 생성합니다.`

헤더는 `typ` = `JWT`, `alg` = `ES256`, `kid` = `keyId`입니다. 페이로드는 `tokenData`의 JSON 필드(실제 클래스 기준이라 하위 클래스로 클레임을 더할 수 있음)에 epoch 초 단위 `iat`, `exp`를 더한 것이며 `exp`는 현재 시각 + `expirationSeconds`입니다. `tokenData.expirationTime`도 `exp`로 바꾸므로 넘긴 객체가 변경됩니다. 서명은 `header.payload`의 SHA-256 해시에 대한 월렛 Compact 서명을 패딩 없는 Base64URL로 인코딩한 값입니다. 이 토큰은 `verifyAccessToken`으로 검증합니다. `verifyJwt`는 `kid`가 DID Key URL이어야 합니다. 실패하면 `CommonSdkException`(`TOKEN_GENERATION_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 월렛 매니저 | M | |
| keyId | String | 서명할 키 ID | M | |
| tokenData | TokenData | 토큰 데이터 | M | |
| expirationSeconds | long | 만료 시간(초) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 생성된 액세스 토큰 (JWT) | M | |

### Function Declaration
```java
static String generateAccessToken(WalletManagerInterface walletManager, String keyId, TokenData tokenData, long expirationSeconds) throws CommonSdkException
```

### Function Usage
```java
String token = BaseAccessTokenUtil.generateAccessToken(walletManager, "key-1", tokenData, 3600L);
```
<br>

## 1.19.5 verifyAccessToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`verifyAccessToken`

### Function Introduction
`액세스 토큰의 유효성을 검증합니다.`

`publicKey`(Multibase 인코딩된 secp256r1 압축 공개키)로 서명을 검증하고 1.19.10과 같이 `iat`, `exp`를 확인한 뒤 `parseToken(token)`을 반환합니다. `kid`는 확인하지 않습니다. 실패하면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`, `EXPIRED_TOKEN`, `TOKEN_PARSE_FAILED` 중 하나)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | 검증할 액세스 토큰 | M | |
| publicKey | String | 검증용 공개키 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| TokenData | 검증된 토큰 데이터 | M | |

### Function Declaration
```java
static TokenData verifyAccessToken(String token, String publicKey) throws CommonSdkException
```

### Function Usage
```java
TokenData tokenData = BaseAccessTokenUtil.verifyAccessToken(token, publicKey);
```
<br>

## 1.19.6 extractPublicKeyFromDidDocument

### Class Name
`BaseAccessTokenUtil`

### Function Name
`extractPublicKeyFromDidDocument`

### Function Introduction
`서명자 DID Document에서 토큰 검증용 공개키(assert 키)를 추출합니다.`

`BaseCoreDidUtil.getPublicKey(signerDidDocument, "assert")`를 호출하므로 id가 `assert`이거나 `#assert`로 끝나는 검증 메서드가 문서에 있어야 합니다. 없으면 `CommonSdkException`(`DID_DOC_VERIFICATION_METHOD_NOT_FOUND`), 검증 메서드에 `publicKeyMultibase`가 없거나 문서가 null이면 `DID_DOCUMENT_VERIFICATION_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| signerDidDocument | DidDocument | 토큰 서명자의 DID Document | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | Multibase 인코딩된 공개키 (`publicKeyMultibase`) | M | |

### Function Declaration
```java
static String extractPublicKeyFromDidDocument(DidDocument signerDidDocument)
```

### Function Usage
```java
String publicKey = BaseAccessTokenUtil.extractPublicKeyFromDidDocument(signerDidDocument);
```
<br>

## 1.19.7 extractKidFromHeader

### Class Name
`BaseAccessTokenUtil`

### Function Name
`extractKidFromHeader`

### Function Introduction
`JWT 헤더에서 kid 값을 추출합니다.`

헤더가 Base64URL JSON이 아니거나 문자열 `kid`가 없으면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| header | String | Base64URL 인코딩된 JWT 헤더 (`JwtComponents.getHeader()`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | `kid` 헤더 값 | M | |

### Function Declaration
```java
static String extractKidFromHeader(String header)
```

### Function Usage
```java
JwtComponents components = BaseAccessTokenUtil.splitJwtToken(token);
String kid = BaseAccessTokenUtil.extractKidFromHeader(components.getHeader());
```
<br>

## 1.19.8 validateSignerDid

### Class Name
`BaseAccessTokenUtil`

### Function Name
`validateSignerDid`

### Function Introduction
`kid의 DID가 서명자 DID Document와 같은지 확인합니다.`

`DidUtil.extractDid(kid)`와 `signerDidDocument.getId()`를 비교합니다. 다르거나 인자가 null이면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| kid | String | JWT 헤더의 kid (DID Key URL, 예: `did:example:issuer?versionId=1#assert`) | M | |
| signerDidDocument | DidDocument | 토큰 서명자의 DID Document | M | |

### Output Parameters
n/a (유효하지 않으면 예외 발생)

### Function Declaration
```java
static void validateSignerDid(String kid, DidDocument signerDidDocument)
```

### Function Usage
```java
BaseAccessTokenUtil.validateSignerDid(kid, signerDidDocument);
```
<br>

## 1.19.9 extractPiiFromPayload

### Class Name
`BaseAccessTokenUtil`

### Function Name
`extractPiiFromPayload`

### Function Introduction
`JWT 페이로드에서 PII 클레임을 추출합니다.`

페이로드가 Base64URL JSON이 아니거나 문자열 `pii`, `sub`가 모두 없으면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| payload | String | Base64URL 인코딩된 JWT 페이로드 (`JwtComponents.getPayload()`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | `pii` 클레임 값. 없으면 `sub` 값 | M | |

### Function Declaration
```java
static String extractPiiFromPayload(String payload)
```

### Function Usage
```java
String pii = BaseAccessTokenUtil.extractPiiFromPayload(components.getPayload());
```
<br>

## 1.19.10 validateTokenTimeClaimsFromPayload

### Class Name
`BaseAccessTokenUtil`

### Function Name
`validateTokenTimeClaimsFromPayload`

### Function Introduction
`JWT 페이로드의 iat, exp 클레임을 현재 시각과 비교해 검증합니다.`

`iat`, `exp`는 epoch 초 단위(JSON 숫자 또는 숫자 문자열)이며 둘 다 필요합니다. 현재 시각이 `exp` 이후(같은 시각 포함)이면 `CommonSdkException`(`EXPIRED_TOKEN`)을 던집니다. 클레임이 없거나 숫자가 아닐 때, `iat`가 현재보다 300초 넘게 미래일 때, `exp`가 `iat`보다 늦지 않을 때는 `INVALID_ACCESS_TOKEN`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| payload | String | Base64URL 인코딩된 JWT 페이로드 | M | |

### Output Parameters
n/a (유효하지 않으면 예외 발생)

### Function Declaration
```java
static void validateTokenTimeClaimsFromPayload(String payload)
```

### Function Usage
```java
BaseAccessTokenUtil.validateTokenTimeClaimsFromPayload(components.getPayload());
```
<br>

## 1.19.11 verifyJwt

### Class Name
`BaseAccessTokenUtil`

### Function Name
`verifyJwt`

### Function Introduction
`서명자 DID Document로 JWT를 검증합니다. PII는 추출하지 않습니다.`

`splitJwtToken`, `extractKidFromHeader`, `validateSignerDid`, `extractPublicKeyFromDidDocument`, `verifyJwtSignature`, `validateTokenTimeClaimsFromPayload`를 차례로 실행합니다. 따라서 `kid` 헤더는 DID가 문서 id와 같은 DID Key URL이어야 하고, 서명은 문서의 `assert` 키(secp256r1)로 검증되어야 합니다. 각 단계는 해당 절에 적은 대로 `CommonSdkException`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| jwtToken | String | 검증할 JWT 토큰 | M | |
| signerDidDocument | DidDocument | 토큰 서명자의 DID Document | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifyJwt(String jwtToken, DidDocument signerDidDocument)
```

### Function Usage
```java
BaseAccessTokenUtil.verifyJwt(token, signerDidDocument);
```
<br>

## 1.19.12 isTokenExpired

### Class Name
`BaseAccessTokenUtil`

### Function Name
`isTokenExpired`

### Function Introduction
`토큰의 exp 클레임이 지났는지 확인합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. 점으로 나눈 세 부분이 아니거나 페이로드가 Base64URL JSON이 아니면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다. `exp`가 없을 때도 true를 반환하지 않고 `INVALID_ACCESS_TOKEN`을 던집니다. `exp`는 JSON 숫자여야 하며 다른 타입이면 `ClassCastException`이 발생합니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Boolean | 현재 시각이 `exp` 이후(같은 시각 포함)이면 true | M | |

### Function Declaration
```java
static Boolean isTokenExpired(String token) throws CommonSdkException
```

### Function Usage
```java
boolean expired = BaseAccessTokenUtil.isTokenExpired(token);
```
<br>

## 1.19.13 getExpirationDateFromToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`getExpirationDateFromToken`

### Function Introduction
`토큰의 exp 클레임을 반환합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. 점으로 나눈 세 부분이 아니거나 페이로드가 Base64URL JSON이 아니면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다. `exp`가 없으면 `INVALID_ACCESS_TOKEN`, 숫자가 아니면 `ClassCastException`이 발생합니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| long | 만료 시각 (epoch 초) | M | |

### Function Declaration
```java
static long getExpirationDateFromToken(String token) throws CommonSdkException
```

### Function Usage
```java
long exp = BaseAccessTokenUtil.getExpirationDateFromToken(token);
```
<br>

## 1.19.14 getUserIdFromToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`getUserIdFromToken`

### Function Introduction
`토큰의 sub 클레임을 반환합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. 점으로 나눈 세 부분이 아니거나 페이로드가 Base64URL JSON이 아니면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다. `sub`가 없으면 `INVALID_ACCESS_TOKEN`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | `sub` 클레임 값 | M | |

### Function Declaration
```java
static String getUserIdFromToken(String token) throws CommonSdkException
```

### Function Usage
```java
String userId = BaseAccessTokenUtil.getUserIdFromToken(token);
```
<br>

## 1.19.15 getAudienceFromToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`getAudienceFromToken`

### Function Introduction
`토큰의 aud 클레임을 목록으로 반환합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. 점으로 나눈 세 부분이 아니거나 페이로드가 Base64URL JSON이 아니면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다. JSON 배열이면 그대로, 단일 값이면 원소 하나짜리 목록으로 반환합니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| List&lt;String&gt; | audience 값 목록. `aud`가 없으면 빈 목록 | M | |

### Function Declaration
```java
static List<String> getAudienceFromToken(String token) throws CommonSdkException
```

### Function Usage
```java
List<String> audiences = BaseAccessTokenUtil.getAudienceFromToken(token);
```
<br>

## 1.19.16 validateAudience

### Class Name
`BaseAccessTokenUtil`

### Function Name
`validateAudience`

### Function Introduction
`토큰의 aud 클레임에 기대한 audience가 있는지 확인합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. 점으로 나눈 세 부분이 아니거나 페이로드가 Base64URL JSON이 아니면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |
| expectedAudience | String | 기대한 audience (예: `https://verifier.example.org`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Boolean | `aud`에 `expectedAudience`가 있으면 true. `expectedAudience`가 null이면 false | M | |

### Function Declaration
```java
static Boolean validateAudience(String token, String expectedAudience) throws CommonSdkException
```

### Function Usage
```java
boolean ok = BaseAccessTokenUtil.validateAudience(token, "https://verifier.example.org");
```
<br>

## 1.19.17 getIssuerFromToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`getIssuerFromToken`

### Function Introduction
`토큰의 iss 클레임을 반환합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. 점으로 나눈 세 부분이 아니거나 페이로드가 Base64URL JSON이 아니면 `CommonSdkException`(`INVALID_ACCESS_TOKEN`)을 던집니다. `iss`가 없으면 `INVALID_ACCESS_TOKEN`을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | `iss` 클레임 값 | M | |

### Function Declaration
```java
static String getIssuerFromToken(String token) throws CommonSdkException
```

### Function Usage
```java
String issuer = BaseAccessTokenUtil.getIssuerFromToken(token);
```
<br>

## 1.19.18 parseToken

### Class Name
`BaseAccessTokenUtil`

### Function Name
`parseToken`

### Function Introduction
`토큰의 페이로드를 TokenData로 파싱합니다.`

서명과 시간 클레임을 검증하지 않고 페이로드만 읽으므로, `verifyJwt`나 `verifyAccessToken`으로 이미 검증한 토큰에만 쓰십시오. `TokenData`에 있는 필드만 채웁니다. 세 부분으로 나뉘지 않는 토큰은 `CommonSdkException`(`INVALID_ACCESS_TOKEN`), 그 밖의 파싱 실패는 `TOKEN_PARSE_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | JWT 토큰 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| TokenData | 페이로드에서 파싱한 토큰 데이터 | M | |

### Function Declaration
```java
static TokenData parseToken(String token) throws CommonSdkException
```

### Function Usage
```java
TokenData tokenData = BaseAccessTokenUtil.parseToken(token);
```
<br>

## 1.20 BaseWalletUtil

## 1.20.1 createWallet

### Class Name
`BaseWalletUtil`

### Function Name
`createWallet`

### Function Introduction
`새로운 월렛을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 저장 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 생성된 월렛 매니저 | M | |

### Function Declaration
```java
static WalletManagerInterface createWallet(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = BaseWalletUtil.createWallet(walletFilePath, password);
```
<br>

## 1.20.2 loadWallet

### Class Name
`BaseWalletUtil`

### Function Name
`loadWallet`

### Function Introduction
`기존 월렛을 로드합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 로드된 월렛 매니저 | M | |

### Function Declaration
```java
static WalletManagerInterface loadWallet(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = BaseWalletUtil.loadWallet(walletFilePath, password);
```
<br>

## 1.20.3 generateKey

### Class Name
`BaseWalletUtil`

### Function Name
`generateKey`

### Function Introduction
`월렛 내에 새로운 키를 생성합니다.`

`SECP256R1`이면 secp256r1 키를, null이나 그 밖의 값이면 secp256k1 키를 만듭니다. 넘긴 `keyId`를 그대로 반환합니다. 실패하면 `CommonSdkException`(`KEY_GENERATION_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 월렛 매니저 | M | |
| keyId | String | 생성할 키 ID | M | |
| curveType | EccCurveType | 타원곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 키 ID | M | |

### Function Declaration
```java
static String generateKey(WalletManagerInterface walletManager, String keyId, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
String keyId = BaseWalletUtil.generateKey(wallet, "key-1", EccCurveType.SECP256R1);
```
<br>

## 1.20.4 sign

### Class Name
`BaseWalletUtil`

### Function Name
`sign`

### Function Introduction
`데이터에 서명하여 Compact Signature를 생성합니다.`

`data`를 SHA-256으로 해시한 뒤 서명합니다. `generateCompactSignature`(1.20.5)와 같습니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 월렛 매니저 | M | |
| keyId | String | 서명할 키 ID | M | |
| data | byte[] | 서명할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 서명 데이터 | M | |

### Function Declaration
```java
static byte[] sign(WalletManagerInterface walletManager, String keyId, byte[] data) throws CommonSdkException
```

### Function Usage
```java
byte[] sig = BaseWalletUtil.sign(wallet, "key-1", dataBytes);
```
<br>

## 1.20.5 generateCompactSignature (Bytes)

### Class Name
`BaseWalletUtil`

### Function Name
`generateCompactSignature`

### Function Introduction
`데이터를 SHA-256으로 해시하고 월렛 키로 서명합니다.`

`walletManager.generateCompactSignatureFromHash(keyId, SHA-256(data))`를 호출합니다. `sign`(1.20.4)과 결과가 같습니다. 실패하면 `CommonSdkException`(`SIGNATURE_GENERATION_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 연결된 월렛 매니저 | M | |
| keyId | String | 서명할 키 ID | M | |
| data | byte[] | 서명할 데이터 (메서드 안에서 해시) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | Compact 서명 | M | |

### Function Declaration
```java
static byte[] generateCompactSignature(WalletManagerInterface walletManager, String keyId, byte[] data) throws CommonSdkException
```

### Function Usage
```java
byte[] signature = BaseWalletUtil.generateCompactSignature(wallet, "assert", dataBytes);
```
<br>

## 1.20.6 generateCompactSignature (String)

### Class Name
`BaseWalletUtil`

### Function Name
`generateCompactSignature`

### Function Introduction
`UTF-8 문자열을 월렛 키로 서명합니다.`

`plainText`를 UTF-8로 인코딩해 1.20.5를 호출합니다. `plainText`가 null이면 `NullPointerException`이 발생합니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 연결된 월렛 매니저 | M | |
| keyId | String | 서명할 키 ID | M | |
| plainText | String | 서명할 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | Compact 서명 | M | |

### Function Declaration
```java
static byte[] generateCompactSignature(WalletManagerInterface walletManager, String keyId, String plainText) throws CommonSdkException
```

### Function Usage
```java
byte[] signature = BaseWalletUtil.generateCompactSignature(wallet, "assert", "message to sign");
```
<br>

## 1.20.7 getFileWalletManager

### Class Name
`BaseWalletUtil`

### Function Name
`getFileWalletManager`

### Function Introduction
`아직 월렛 파일에 연결하지 않은 파일 월렛 매니저를 반환합니다.`

사용하기 전에 반환값의 `create`나 `connect`를 호출해야 합니다. 실패하면 `CommonSdkException`(`FAILED_TO_GET_FILE_WALLET_MANAGER`)을 던집니다.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 파일 월렛 매니저 (미연결) | M | |

### Function Declaration
```java
static WalletManagerInterface getFileWalletManager() throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = BaseWalletUtil.getFileWalletManager();
```
<br>

## 1.20.8 createFileWallet

### Class Name
`BaseWalletUtil`

### Function Name
`createFileWallet`

### Function Introduction
`새 파일 월렛을 생성합니다. 매니저는 반환하지 않습니다.`

AES-256-CBC(PKCS5 패딩)로 암호화한 월렛 파일을 만듭니다. 사용하려면 `connectFileWallet`을 호출합니다. 파일이 이미 있으면 `CommonSdkException`(`WALLET_ALREADY_EXISTS`), 그 밖의 월렛 오류는 `WALLET_CREATION_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void createFileWallet(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
BaseWalletUtil.createFileWallet(walletFilePath, password);
```
<br>

## 1.20.9 connectFileWallet

### Class Name
`BaseWalletUtil`

### Function Name
`connectFileWallet`

### Function Introduction
`기존 파일 월렛에 연결합니다.`

`loadWallet`(1.20.2)과 같습니다. 실패하면 `CommonSdkException`(`WALLET_LOAD_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 연결된 월렛 매니저 | M | |

### Function Declaration
```java
static WalletManagerInterface connectFileWallet(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = BaseWalletUtil.connectFileWallet(walletFilePath, password);
```
<br>

## 1.20.10 generateKeyPair

### Class Name
`BaseWalletUtil`

### Function Name
`generateKeyPair`

### Function Introduction
`월렛에 secp256r1 키 쌍을 생성합니다.`

곡선은 secp256r1로 고정입니다. 다른 곡선은 `generateKey`(1.20.3)를 씁니다. 키 ID가 이미 있으면 `CommonSdkException`(`KEY_ALREADY_EXISTS`), 그 밖의 월렛 오류는 `KEY_GENERATION_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 연결된 월렛 매니저 | M | |
| keyId | String | 새 키 쌍의 키 ID | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void generateKeyPair(WalletManagerInterface walletManager, String keyId) throws CommonSdkException
```

### Function Usage
```java
BaseWalletUtil.generateKeyPair(wallet, "assert");
```
<br>

## 1.20.11 createFileWalletSafe

### Class Name
`BaseWalletUtil`

### Function Name
`createFileWalletSafe`

### Function Introduction
`파일 월렛을 생성합니다. 파일이 이미 있으면 아무것도 하지 않습니다.`

`createFileWallet`을 호출하고 `WALLET_ALREADY_EXISTS`는 무시합니다. 그 밖의 오류는 그대로 던집니다. 이미 있는 파일의 비밀번호는 여기서 확인하지 않습니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void createFileWalletSafe(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
BaseWalletUtil.createFileWalletSafe(walletFilePath, password);
```
<br>

## 1.20.12 generateKeyPairSafe

### Class Name
`BaseWalletUtil`

### Function Name
`generateKeyPairSafe`

### Function Introduction
`secp256r1 키 쌍을 생성합니다. 키 ID가 이미 있으면 아무것도 하지 않습니다.`

`generateKeyPair`를 호출하고 `KEY_ALREADY_EXISTS`는 무시합니다. 이미 있는 키는 다른 곡선이어도 그대로 둡니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | 연결된 월렛 매니저 | M | |
| keyId | String | 생성할 키 ID | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
static void generateKeyPairSafe(WalletManagerInterface walletManager, String keyId) throws CommonSdkException
```

### Function Usage
```java
BaseWalletUtil.generateKeyPairSafe(wallet, "assert");
```
<br>

## 1.20.13 initializeWalletWithKeys

### Class Name
`BaseWalletUtil`

### Function Name
`initializeWalletWithKeys`

### Function Introduction
`지정한 키를 갖춘 파일 월렛을 준비해 연결된 상태로 반환합니다.`

`createFileWalletSafe`, `connectFileWallet`을 실행한 뒤 키 ID마다 `generateKeyPairSafe`를 실행합니다. 같은 월렛에 다시 실행해도 기존 월렛과 키는 그대로 둡니다. 새로 만드는 키는 secp256r1입니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |
| keyIds | String... | 생성할 키 ID (가변 인자) | O | 생략하면 키를 만들지 않음 |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 연결된 월렛 매니저 | M | |

### Function Declaration
```java
static WalletManagerInterface initializeWalletWithKeys(String walletFilePath, String password, String... keyIds) throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = BaseWalletUtil.initializeWalletWithKeys(walletFilePath, password, "auth", "assert", "keyagree", "invoke");
```
<br>

## 1.21 ObjectUtil

### Class Name
`ObjectUtil`

| 메서드 | 설명 |
| ------ | ---- |
| `static boolean equals(Object a, Object b)` | null을 고려한 동등 비교 |
| `static boolean equalsIgnoreCase(String a, String b)` | null을 고려한 대소문자 무시 비교 |
| `static int compareVersion(String v1, String v2)` | 점으로 구분한 버전 문자열 비교. 음수, 0, 양수를 돌려줌 |
| `static boolean containsInJsonArray(String jsonArrayString, String targetValue)` | JSON 배열 문자열에 값이 있는지 확인 |

## 1.22 OtpGenerator

### Class Name
`OtpGenerator`

| 메서드 | 설명 |
| ------ | ---- |
| `static String generateOtp()` | 기본 길이의 숫자 OTP 생성 |
| `static String generateOtp(int length)` | 지정한 길이의 숫자 OTP 생성 |
| `static boolean isValidOtpFormat(String otp)` | 숫자이고 기본 길이인지 확인 |
| `static boolean isValidOtpFormat(String otp, int length)` | 숫자이고 지정한 길이인지 확인 |

## 1.23 LssClient

### Class Name
`LssClient` (`org.omnione.did.common.util.lss`)

### Function Introduction
LSS(Ledger Service Server)용 HTTP 클라이언트입니다. `LssConfig`에 API Key가 있으면 모든 요청에 `X-API-Key` 헤더로 넣습니다. 호출에 실패하면 `LssException`을 던집니다.

| 메서드 | LSS API | 설명 |
| ------ | ------- | ---- |
| `LssClient(LssConfig config)` | - | `LssConfig(baseUrl, apiKey, timeout)`. 기본 timeout은 30000 ms. 1.26 참조 |
| `void registerDid(Object requestBody)` | `POST /did-doc` | DID Document 등록 |
| `void updateDid(Object requestBody)` | `PUT /did-doc` | DID Document 상태 변경 |
| `String getDid(String did)` | `GET /did-doc?did=` | DID Document(JSON) 조회 |
| `void registerVcMeta(Object vcMeta)` | `POST /vc-meta` | VC 메타데이터 등록 |
| `void updateVcMetaStatus(Object requestBody)` | `PATCH /vc-meta` | VC 상태 변경 |
| `String getVcMetaData(String vcId)` | `GET /vc-meta?vcId=` | VC 메타데이터(JSON) 조회 |
| `void registerVcSchema(Object requestBody)` | `POST /vc-schema` | VC 스키마 등록 |
| `String getVcSchema(String vcSchemaId)` | `GET /vc-schema?schemaId=` | VC 스키마(JSON) 조회 |

`LssException`은 `getStatusCode()`, `isClientError()`(4xx), `isServerError()`(5xx), `isAuthenticationError()`(401), `isCommunicationError()`를 제공합니다.

### Function Usage
```java
LssClient client = new LssClient(new LssConfig("https://lss.example.org/lss/api/v1", "your_lss_api_key"));
String didDoc = client.getDid("did:omn:issuer");
```
<br>

## 1.24 BlockChainManagerInterface

### Class Name
`BlockChainManagerInterface` (`org.omnione.did.common.util.blockchain`)

### Function Introduction
DID Document와 VC 메타데이터를 원장에 기록하고 조회하는 인터페이스입니다. `BaseBlockChainUtil.connect(BlockChainConfig)`는 SDK 기본 구현체를 반환하며, 이 구현체는 blockchain SDK의 `ContractApi`로 Hyperledger Fabric 또는 EVM 체인을 호출합니다. 다른 원장이나 게이트웨이를 쓰려면 이 인터페이스를 직접 구현하고 그 인스턴스를 `BaseBlockChainUtil`의 static 메서드(1.16)에 넘기면 됩니다. SDK 안에서는 그 static 메서드만 이 인터페이스를 호출하며 인자를 그대로 전달합니다. 언제 호출할지는 연동하는 쪽이 정합니다.

모든 메서드는 `throws CommonSdkException`(unchecked 예외)을 선언합니다. 기본 구현체는 모든 실패를 이 예외로 알리며 원인을 각 절에 적은 에러 코드로 감쌉니다. 직접 구현할 때도 같은 규칙을 따라야 호출하는 쪽이 오류를 한곳에서 처리할 수 있습니다. `DidDocStatus`와 `VcStatus`는 datamodel SDK의 `org.omnione.did.data.model.enums.did.DidDocStatus`, `org.omnione.did.data.model.enums.vc.VcStatus`입니다.

### Function Usage
```java
public class GatewayBlockChainManager implements BlockChainManagerInterface {
    @Override
    public DidDocument getDidDocument(String did) throws CommonSdkException {
        /* 문서를 조회하고, 실패하면 throw new CommonSdkException(ErrorCode.BLOCKCHAIN_GET_DID_DOCUMENT_FAILED) */
    }
    // 나머지 일곱 메서드도 같은 방식으로 구현
}

BlockChainManagerInterface manager = new GatewayBlockChainManager();
DidDocument doc = BaseBlockChainUtil.getDidDocument(manager, "did:example:issuer?versionId=1");
```
<br>

## 1.24.1 registerDidDocument

### Class Name
`BlockChainManagerInterface`

### Function Name
`registerDidDocument`

### Function Introduction
`DID Document를 원장에 등록합니다.`

기본 구현체: `didDocument`를 JSON 필드 이름 기준으로 blockchain SDK의 `InvokedDidDoc`으로 바꾼 뒤 `BlockChainConfig`의 `roleType`으로 `registDidDoc`을 호출합니다. 현재 버전에서는 이 변환이 올바른 `InvokedDidDoc`을 만들지 못하므로(`DidDocument`에는 `didDoc` 필드가 없고, `controller`가 문자열인데 `InvokedDidDoc.controller`는 객체임) 일반 DID Document 등록은 실패합니다. 등록하려면 `InvokedDidDoc`을 만들어 `createContractApi`(1.16.11)로 얻은 `ContractApi`의 `registDidDoc`을 호출하십시오. 실패 시 에러 코드: `BLOCKCHAIN_REGISTER_DID_DOCUMENT_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| did | String | 문서의 DID | M | 기본 구현체는 사용하지 않음 |
| didDocument | DidDocument | 등록할 DID Document | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
void registerDidDocument(String did, DidDocument didDocument) throws CommonSdkException
```

### Function Usage
```java
manager.registerDidDocument(did, didDocument);
```
<br>

## 1.24.2 getDidDocument

### Class Name
`BlockChainManagerInterface`

### Function Name
`getDidDocument`

### Function Introduction
`원장에서 DID Document를 조회합니다.`

기본 구현체: `ContractApi.getDidDoc(did)`를 호출해 문서만 반환합니다. 상태도 필요하면 `findDidDocument`(1.16.10)를 쓰십시오. 실패 시 에러 코드: `BLOCKCHAIN_GET_DID_DOCUMENT_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| did | String | 조회할 DID Key URL | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocument | 조회한 DID Document | M | |

### Function Declaration
```java
DidDocument getDidDocument(String did) throws CommonSdkException
```

### Function Usage
```java
DidDocument doc = manager.getDidDocument("did:example:issuer?versionId=1");
```
<br>

## 1.24.3 registerVcMetadata

### Class Name
`BlockChainManagerInterface`

### Function Name
`registerVcMetadata`

### Function Introduction
`VC 메타데이터를 원장에 등록합니다.`

기본 구현체: `ContractApi.registVcMetadata(vcMetadata)`를 호출하며 `vcMetadata` 안의 ID를 씁니다. 실패 시 에러 코드: `BLOCKCHAIN_REGISTER_VC_METADATA_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcId | String | VC 식별자 | M | 기본 구현체는 사용하지 않음 |
| vcMetadata | VcMetadata | 등록할 VC 메타데이터 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
void registerVcMetadata(String vcId, VcMetadata vcMetadata) throws CommonSdkException
```

### Function Usage
```java
manager.registerVcMetadata(vcId, vcMetadata);
```
<br>

## 1.24.4 getVcMetadata

### Class Name
`BlockChainManagerInterface`

### Function Name
`getVcMetadata`

### Function Introduction
`원장에서 VC 메타데이터를 조회합니다.`

기본 구현체: `ContractApi.getVcMetadata(vcId)` 결과를 JSON을 거쳐 `VcMetadata`로 바꿔 반환합니다. 실패 시 에러 코드: `BLOCKCHAIN_GET_VC_METADATA_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcId | String | 조회할 VC 식별자 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VcMetadata | 조회한 VC 메타데이터 | M | |

### Function Declaration
```java
VcMetadata getVcMetadata(String vcId) throws CommonSdkException
```

### Function Usage
```java
VcMetadata meta = manager.getVcMetadata(vcId);
```
<br>

## 1.24.5 updateDidDocStatus

### Class Name
`BlockChainManagerInterface`

### Function Name
`updateDidDocStatus`

### Function Introduction
`원장에 있는 DID Document의 상태를 변경합니다.`

기본 구현체: `ContractApi.updateDidDocStatus(did, status)`를 호출합니다. Fabric은 변경된 문서를 반환하고 EVM은 문서를 반환하지 않아 결과가 null입니다. EVM에서는 종료 시각이 함께 필요하므로 이 메서드로 `TERMINATED`를 설정할 수 없습니다. 실패 시 에러 코드: `BLOCKCHAIN_UPDATE_DID_DOCUMENT_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| did | String | 대상 문서의 DID Key URL | M | |
| status | DidDocStatus | 변경할 상태 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| DidDocument | 변경된 DID Document. EVM에서는 null | O | |

### Function Declaration
```java
DidDocument updateDidDocStatus(String did, DidDocStatus status) throws CommonSdkException
```

### Function Usage
```java
manager.updateDidDocStatus("did:example:issuer?versionId=1", DidDocStatus.DEACTIVATED);
```
<br>

## 1.24.6 updateVcStatus

### Class Name
`BlockChainManagerInterface`

### Function Name
`updateVcStatus`

### Function Introduction
`원장에 있는 VC의 상태를 변경합니다.`

기본 구현체: `ContractApi.updateVcStatus(vcId, status)`를 호출합니다. 실패 시 에러 코드: `BLOCKCHAIN_UPDATE_VC_STATUS_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcId | String | 대상 VC 식별자 | M | |
| status | VcStatus | 변경할 상태 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
void updateVcStatus(String vcId, VcStatus status) throws CommonSdkException
```

### Function Usage
```java
manager.updateVcStatus(vcId, VcStatus.REVOKED);
```
<br>

## 1.24.7 removeIndex

### Class Name
`BlockChainManagerInterface`

### Function Name
`removeIndex`

### Function Introduction
`원장의 인덱스 항목 하나를 삭제합니다.`

기본 구현체: Hyperledger Fabric에서만 동작하며 `FabricContractApi.removeIndex(index)`를 호출합니다. blockchain SDK는 이 함수를 임시 기능으로 표시합니다. EVM이거나 실패하면 `BLOCKCHAIN_REMOVE_INDEX_FAILED`를 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| index | String | 삭제할 인덱스 | M | |

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
void removeIndex(String index) throws CommonSdkException
```

### Function Usage
```java
manager.removeIndex(index);
```
<br>

## 1.24.8 removeIndexAll

### Class Name
`BlockChainManagerInterface`

### Function Name
`removeIndexAll`

### Function Introduction
`원장의 인덱스 항목을 모두 삭제합니다.`

기본 구현체: Hyperledger Fabric에서만 동작하며 `FabricContractApi.removeAll()`을 호출합니다. blockchain SDK는 이 함수를 임시 기능으로 표시합니다. EVM이거나 실패하면 `BLOCKCHAIN_REMOVE_INDEX_FAILED`를 던집니다.

### Input Parameters
n/a

### Output Parameters
n/a (실패 시 예외 발생)

### Function Declaration
```java
void removeIndexAll() throws CommonSdkException
```

### Function Usage
```java
manager.removeIndexAll();
```
<br>

## 1.25 BlockChainConfig

### Class Name
`BlockChainConfig` (`org.omnione.did.common.util.blockchain`)

### Class Description
`BaseBlockChainUtil.connect와 BaseBlockChainUtil.createContractApi에 쓰는 연결 설정입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| propertiesFilePath | String | blockchain SDK 설정 파일 경로 (Fabric 또는 EVM 연결 정보) | M | 기본값 없음 |
| roleType | RoleType | 기본 매니저가 DID Document를 등록할 때 `registDidDoc`에 넘기는 역할 | O | 기본값 `RoleType.TAS` |
| blockChainType | BlockChainConfig.BlockChainType | 원장 종류 | O | 기본값 `EVM`. null이면 `EVM`으로 처리 |

필드마다 getter와 setter가 있습니다: `getPropertiesFilePath()`/`setPropertiesFilePath(String)`, `getRoleType()`/`setRoleType(RoleType)`, `getBlockChainType()`/`setBlockChainType(BlockChainType)`. `RoleType`은 datamodel SDK의 `org.omnione.did.data.model.enums.vc.RoleType`입니다. `connect`와 `createContractApi`는 호출되는 시점의 값을 읽습니다.

### Enum Values
`BlockChainConfig.BlockChainType`

| Value | Description |
|---|---|
| FABRIC | Hyperledger Fabric |
| EVM | EVM 호환 체인 (예: Hyperledger Besu) |

### Function Declaration
```java
BlockChainConfig()
BlockChainConfig(String propertiesFilePath)
BlockChainConfig(String propertiesFilePath, RoleType roleType)
BlockChainConfig(String propertiesFilePath, RoleType roleType, BlockChainType blockChainType)
```

주지 않은 인자는 위 표의 기본값을 씁니다. 인자 없는 생성자는 `propertiesFilePath`가 null이므로 사용 전에 설정해야 합니다.

### Function Usage
```java
BlockChainConfig config = new BlockChainConfig("/opt/opendid/blockchain.properties", RoleType.ISSUER, BlockChainConfig.BlockChainType.FABRIC);
BlockChainManagerInterface manager = BaseBlockChainUtil.connect(config);
```
<br>

## 1.26 LssConfig

### Class Name
`LssConfig` (`org.omnione.did.common.util.lss`)

### Class Description
`LssClient(1.23)의 연결 설정입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| baseUrl | String | LSS API 기본 URL. 요청 URL은 `baseUrl` + 경로(예: `/did-doc`) | M | 기본값 없음 |
| apiKey | String | `X-API-Key` 헤더 값 | O | null이거나 비어 있으면 보내지 않음 |
| timeout | int | 연결 타임아웃 (밀리초) | O | 기본값 30000. HTTP 클라이언트의 연결 타임아웃에만 사용 |

필드마다 getter와 setter가 있습니다: `getBaseUrl()`/`setBaseUrl(String)`, `getApiKey()`/`setApiKey(String)`, `getTimeout()`/`setTimeout(int)`. `LssClient`는 생성자에서 값을 복사하므로 그 뒤에 설정을 바꿔도 이미 만든 클라이언트에는 반영되지 않습니다.

### Function Declaration
```java
LssConfig()
LssConfig(String baseUrl)
LssConfig(String baseUrl, String apiKey)
LssConfig(String baseUrl, String apiKey, int timeout)
```

주지 않은 인자는 위 표의 기본값을 씁니다. 인자 없는 생성자는 `baseUrl`이 null이므로 `LssClient`를 만들기 전에 설정해야 합니다.

### Function Usage
```java
LssConfig config = new LssConfig("https://lss.example.org/lss/api/v1", lssApiKey, 10000);
LssClient client = new LssClient(config);
```
<br>


# 2. APIs - Domains



## 2.1 DidDocCryptoHelper

## 2.1.1 verifyDidDocumentSignature

### Class Name
`DidDocCryptoHelper`

### Function Name
`verifyDidDocumentSignature`

### Function Introduction
`DID Document의 서명을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocument | DidDocument | 검증할 DID Document | M | |
| verificationMethodId | String | 검증에 사용할 Verification Method ID | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifyDidDocumentSignature(DidDocument didDocument, String verificationMethodId) throws CommonSdkException
```

### Function Usage
```java
DidDocCryptoHelper.verifyDidDocumentSignature(didDoc, "key-1");
```
<br>

## 2.1.2 generateInvokedDidDoc

### Class Name
`DidDocCryptoHelper`

### Function Name
`generateInvokedDidDoc`

### Function Introduction
`InvokedDidDoc 객체를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| invokerDidDoc | DidDocument | 호출자(Invoker) DID Document | M | |
| ownerDidDoc | DidDocument | 소유자(Target) DID Document | M | |
| proofType | ProofType | Proof 타입 | M | |
| certificateUrl | String | 인증서 URL (Optional) | O | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| InvokedDidDoc | 생성된 InvokedDidDoc 객체 | M | |

### Function Declaration
```java
static InvokedDidDoc generateInvokedDidDoc(DidDocument invokerDidDoc, DidDocument ownerDidDoc, ProofType proofType, String certificateUrl) throws CommonSdkException
```

### Function Usage
```java
InvokedDidDoc invoked = DidDocCryptoHelper.generateInvokedDidDoc(invoker, owner, ProofType.SECP_256K1_SIGNATURE_2018, "https://ca.example.org/cert");
```
<br>

## 2.1.3 signInvokedDidDoc

### Class Name
`DidDocCryptoHelper`

### Function Name
`signInvokedDidDoc`

### Function Introduction
`InvokedDidDoc에 서명합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| unsignedInvokedDidDoc | InvokedDidDoc | 서명되지 않은 InvokedDidDoc | M | |
| walletManager | WalletManagerInterface | 월렛 매니저 | M | |
| keyId | String | 서명할 Key ID | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| InvokedDidDoc | 서명된 InvokedDidDoc | M | |

### Function Declaration
```java
static InvokedDidDoc signInvokedDidDoc(InvokedDidDoc unsignedInvokedDidDoc, WalletManagerInterface walletManager, String keyId) throws CommonSdkException
```

### Function Usage
```java
InvokedDidDoc signed = DidDocCryptoHelper.signInvokedDidDoc(unsigned, walletMgr, "key-1");
```
<br>

## 2.2 EcdhCryptoHelper

## 2.2.1 generateSessionKey

### Class Name
`EcdhCryptoHelper`

### Function Name
`generateSessionKey`

### Function Introduction
`ECDH를 통해 세션 키를 생성합니다.`

`applyNonceHashing = false`로 2.2.4를 호출한 것과 같습니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| clientPublicKey | byte[] | 클라이언트 공개키 | M | |
| serverPrivateKey | byte[] | 서버 개인키 | M | |
| mergedNonce | byte[] | 병합된 Nonce | M | |
| cipherType | SymmetricCipherType | 대칭키 암호화 타입 | M | |
| curveType | EccCurveType | 타원 곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 세션 키 | M | |

### Function Declaration
```java
static byte[] generateSessionKey(byte[] clientPublicKey, byte[] serverPrivateKey, byte[] mergedNonce, SymmetricCipherType cipherType, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
byte[] sessionKey = EcdhCryptoHelper.generateSessionKey(pubKey, priKey, nonce, cipherType, curveType);
```
<br>

## 2.2.2 verifySessionKey

### Class Name
`EcdhCryptoHelper`

### Function Name
`verifySessionKey`

### Function Introduction
`생성된 세션 키가 예상된 키와 일치하는지 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| sessionKey | byte[] | 생성된 세션 키 | M | |
| expectedSessionKey | byte[] | 예상되는 세션 키 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| boolean | 일치하면 true | M | |

### Function Declaration
```java
static boolean verifySessionKey(byte[] sessionKey, byte[] expectedSessionKey) throws CommonSdkException
```

### Function Usage
```java
boolean isValid = EcdhCryptoHelper.verifySessionKey(key1, key2);
```
<br>

## 2.2.3 selectCipherType

### Class Name
`EcdhCryptoHelper`

### Function Name
`selectCipherType`

### Function Introduction
`후보 목록에서 서버가 지원하는 암호화 타입을 선택합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| candidate | Candidate | 암호화 후보 목록 | M | |
| serverCipherType | SymmetricCipherType | 서버의 선호 암호화 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| SymmetricCipherType | 선택된 암호화 타입 | M | |

### Function Declaration
```java
static SymmetricCipherType selectCipherType(Candidate candidate, SymmetricCipherType serverCipherType) throws CommonSdkException
```

### Function Usage
```java
SymmetricCipherType selected = EcdhCryptoHelper.selectCipherType(candidate, serverCipherType);
```
<br>

## 2.2.4 generateSessionKey (Nonce Hashing)

### Class Name
`EcdhCryptoHelper`

### Function Name
`generateSessionKey`

### Function Introduction
`ECDH로 세션 키를 생성합니다. 병합된 Nonce를 먼저 해싱할지 선택할 수 있습니다.`

`curveType`으로 ECDH 공유 비밀을 계산합니다. `applyNonceHashing`이 true이면 Nonce를 SHA-256 해시로 바꿉니다. 세션 키는 `BaseCryptoUtil.mergeSharedSecretAndNonce(sharedSecret, nonce, cipherType)`, 즉 공유 비밀 뒤에 Nonce를 붙인 값의 SHA-256 해시를 키 길이만큼 자른 값입니다. 인자가 null이면 `CommonSdkException`(`INVALID_PARAMETER`)을 던집니다. 2.2.1은 `applyNonceHashing = false`로 이 메서드를 호출한 것과 같습니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| clientPublicKey | byte[] | 클라이언트 공개키 | M | |
| serverPrivateKey | byte[] | 서버 개인키 | M | |
| mergedNonce | byte[] | 병합된 Nonce | M | |
| cipherType | SymmetricCipherType | 대칭키 암호화 타입 | M | |
| curveType | EccCurveType | 타원 곡선 타입 | M | |
| applyNonceHashing | boolean | `mergedNonce`를 먼저 SHA-256으로 해싱할지 여부 | M | 레거시 클라이언트 호환용 |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 세션 키 (AES-128은 16바이트, AES-256은 32바이트) | M | |

### Function Declaration
```java
static byte[] generateSessionKey(byte[] clientPublicKey, byte[] serverPrivateKey, byte[] mergedNonce, SymmetricCipherType cipherType, EccCurveType curveType, boolean applyNonceHashing) throws CommonSdkException
```

### Function Usage
```java
byte[] sessionKey = EcdhCryptoHelper.generateSessionKey(clientPublicKey, serverPrivateKey, mergedNonce, SymmetricCipherType.AES_256_CBC, EccCurveType.SECP256R1, true);
```
<br>

## 2.3 SignatureCryptoHelper

## 2.3.1 verifySignature

### Class Name
`SignatureCryptoHelper`

### Function Name
`verifySignature`

### Function Introduction
`디지털 서명을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encodedPublicKey | String | 인코딩된 공개키 | M | |
| signature | String | 검증할 서명 | M | |
| message | byte[] | 원본 메시지 | M | |
| proofType | ProofType | Proof 타입 | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifySignature(String encodedPublicKey, String signature, byte[] message, ProofType proofType) throws CommonSdkException
```

### Function Usage
```java
SignatureCryptoHelper.verifySignature(pubKey, sig, msg, type);
```
<br>

## 2.3.2 generateSignatureMessage

### Class Name
`SignatureCryptoHelper`

### Function Name
`generateSignatureMessage`

### Function Introduction
`서명 메시지(Canonical JSON의 해시)를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | Object | 서명할 데이터 객체 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 서명 메시지 해시 | M | |

### Function Declaration
```java
static byte[] generateSignatureMessage(Object data) throws CommonSdkException
```

### Function Usage
```java
byte[] msgHash = SignatureCryptoHelper.generateSignatureMessage(data);
```
<br>

## 2.3.3 removeProofValue

### Class Name
`SignatureCryptoHelper`

### Function Name
`removeProofValue`

### Function Introduction
`데이터에서 Proof 값을 제거하여 서명 전 상태로 복원합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | T | Proof를 제거할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| T | Proof가 제거된 데이터 (Deep Copy) | M | |

### Function Declaration
```java
static <T> T removeProofValue(T data) throws CommonSdkException
```

### Function Usage
```java
MyObject cleaned = SignatureCryptoHelper.removeProofValue(signedData);
```
<br>

## 2.3.4 extractSignatureMessage

### Class Name
`SignatureCryptoHelper`

### Function Name
`extractSignatureMessage`

### Function Introduction
`데이터에서 Proof를 제거하고 서명 메시지를 추출합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | T | 서명 메시지를 추출할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 서명 메시지 해시 | M | |

### Function Declaration
```java
static <T> byte[] extractSignatureMessage(T data) throws CommonSdkException
```

### Function Usage
```java
byte[] msgHash = SignatureCryptoHelper.extractSignatureMessage(signedData);
```
<br>


# 3. APIs - Services
    
## 3.1 EcdhService
    
## 3.1.1 processEcdhRequest

### Class Name
`EcdhService`

### Function Name
`processEcdhRequest`

### Function Introduction
`ECDH 요청 데이터를 처리하여 서버의 키와 Nonce를 포함한 응답(AccEcdh)을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| ecdhReqData | EcdhReqData | ECDH 요청 데이터 | M | |
| serverCipherType | SymmetricCipherType | 서버 암호화 타입 | M | |
| serverPaddingType | SymmetricPaddingType | 서버 패딩 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| AccEcdh | ECDH 수락 응답 데이터 | M | |

### Function Declaration
```java
AccEcdh processEcdhRequest(EcdhReqData ecdhReqData, SymmetricCipherType serverCipherType, SymmetricPaddingType serverPaddingType) throws CommonSdkException
```

### Function Usage
```java
AccEcdh accEcdh = ecdhService.processEcdhRequest(reqData, cipherType, paddingType);
```
<br>

## 3.1.2 verifyEcdhRequest

### Class Name
`EcdhService`

### Function Name
`verifyEcdhRequest`

### Function Introduction
`ECDH 요청 데이터의 유효성과 클라이언트 DID를 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| ecdhReqData | EcdhReqData | ECDH 요청 데이터 | M | |
| expectedClientDid | String | 검증할 클라이언트 DID | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
void verifyEcdhRequest(EcdhReqData ecdhReqData, String expectedClientDid) throws CommonSdkException
```

### Function Usage
```java
ecdhService.verifyEcdhRequest(reqData, "did:example:client");
```
<br>

## 3.1.3 generateSessionKey

### Class Name
`EcdhService`

### Function Name
`generateSessionKey`

### Function Introduction
`ECDH 키 교환을 통해 세션 키를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| ecdhReqData | EcdhReqData | ECDH 요청 데이터 | M | |
| serverPrivateKey | byte[] | 서버 개인키 | M | |
| mergedNonce | byte[] | 병합된 Nonce (Client Nonce + Server Nonce) | M | |
| serverCipherType | SymmetricCipherType | 서버 암호화 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 세션 키 | M | |

### Function Declaration
```java
byte[] generateSessionKey(EcdhReqData ecdhReqData, byte[] serverPrivateKey, byte[] mergedNonce, SymmetricCipherType serverCipherType) throws CommonSdkException
```

### Function Usage
```java
byte[] sessionKey = ecdhService.generateSessionKey(reqData, priKey, nonce, cipherType);
```
<br>

## 3.2 SignatureService

## 3.2.1 generateProof

### Class Name
`SignatureService`

### Function Name
`generateProof`

### Function Introduction
`데이터에 대한 Proof(서명)를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | Object | 서명할 데이터 | M | |
| proofPurpose | ProofPurpose | Proof 목적 | M | |
| proofType | ProofType | Proof 타입 | M | |
| verificationMethod | String | 검증 메소드(Key ID) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| Proof | 생성된 Proof 객체 | M | |

### Function Declaration
```java
Proof generateProof(Object data, ProofPurpose proofPurpose, ProofType proofType, String verificationMethod) throws CommonSdkException
```

### Function Usage
```java
Proof proof = signatureService.generateProof(data, purpose, type, "key-1");
```
<br>

## 3.2.2 verifyProof

### Class Name
`SignatureService`

### Function Name
`verifyProof`

### Function Introduction
`데이터에 포함된 Proof를 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | Object | 검증할 데이터 | M | |
| proof | Proof | 검증할 Proof 객체 | M | |
| didDocument | DidDocument | 서명자 DID Document | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
void verifyProof(Object data, Proof proof, DidDocument didDocument) throws CommonSdkException
```

### Function Usage
```java
signatureService.verifyProof(data, proof, didDoc);
```
<br>

## 3.2.3 verifyDidDocumentProof

### Class Name
`SignatureService`

### Function Name
`verifyDidDocumentProof`

### Function Introduction
`DID Document 자체의 Proof를 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDocument | DidDocument | 검증할 DID Document | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
void verifyDidDocumentProof(DidDocument didDocument) throws CommonSdkException
```

### Function Usage
```java
signatureService.verifyDidDocumentProof(didDoc);
```
<br>

## 3.3 TokenService

## 3.3.1 generateAccessToken

### Class Name
`TokenService`

### Function Name
`generateAccessToken`

### Function Introduction
`Access Token을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| tokenData | TokenData | 토큰 데이터 | M | |
| expirationSeconds | long | 만료 시간(초) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 생성된 Access Token 문자열 | M | |

### Function Declaration
```java
String generateAccessToken(TokenData tokenData, long expirationSeconds) throws CommonSdkException
```

### Function Usage
```java
String token = tokenService.generateAccessToken(data, 3600);
```
<br>

## 3.3.2 verifyAccessToken

### Class Name
`TokenService`

### Function Name
`verifyAccessToken`

### Function Introduction
`Access Token을 검증하고 토큰 데이터를 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| token | String | 검증할 Access Token | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| TokenData | 검증된 토큰 데이터 | M | |

### Function Declaration
```java
TokenData verifyAccessToken(String token) throws CommonSdkException
```

### Function Usage
```java
TokenData data = tokenService.verifyAccessToken(tokenStr);
```
<br>

## 3.3.3 refreshToken

### Class Name
`TokenService`

### Function Name
`refreshToken`

### Function Introduction
`Refresh Token을 사용하여 토큰을 갱신합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| refreshToken | String | Refresh Token | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 갱신된 Access Token | M | |

### Function Declaration
```java
String refreshToken(String refreshToken) throws CommonSdkException
```

### Function Usage
```java
String newToken = tokenService.refreshToken(refreshTokenStr);
```
<br>

## 3.4 VcService

## 3.4.1 issueCredential

### Class Name
`VcService`

### Function Name
`issueCredential`

### Function Introduction
`Verifiable Credential(VC)을 발급합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueProfile | IssueProfile | 발급 프로파일 | M | |
| credentialSubject | CredentialSubject | VC에 포함될 주제(Subject) 정보 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VerifiableCredential | 발급된 VC 객체 | M | |

### Function Declaration
```java
VerifiableCredential issueCredential(IssueProfile issueProfile, CredentialSubject credentialSubject) throws CommonSdkException
```

### Function Usage
```java
VerifiableCredential vc = vcService.issueCredential(profile, subject);
```
<br>

## 3.4.2 verifyCredential

### Class Name
`VcService`

### Function Name
`verifyCredential`

### Function Introduction
`VC의 서명과 유효성을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vc | VerifiableCredential | 검증할 VC | M | |
| issuerDidDoc | DidDocument | 발급자 DID Document | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
void verifyCredential(VerifiableCredential vc, DidDocument issuerDidDoc) throws CommonSdkException
```

### Function Usage
```java
vcService.verifyCredential(vc, issuerDoc);
```
<br>

## 3.4.3 revokeCredential

### Class Name
`VcService`

### Function Name
`revokeCredential`

### Function Introduction
`VC를 폐기합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcId | String | 폐기할 VC ID | M | |
| reason | String | 폐기 사유 | M | |

### Output Parameters
n/a

### Function Declaration
```java
void revokeCredential(String vcId, String reason) throws CommonSdkException
```

### Function Usage
```java
vcService.revokeCredential("vc:1234", "Reason");
```
<br>

## 3.5 WalletService

## 3.5.1 createWallet

### Class Name
`WalletService`

### Function Name
`createWallet`

### Function Introduction
`새로운 월렛을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 생성된 월렛 매니저 인터페이스 | M | |

### Function Declaration
```java
WalletManagerInterface createWallet(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = walletService.createWallet("/path/to/wallet", "password");
```
<br>

## 3.5.2 loadWallet

### Class Name
`WalletService`

### Function Name
`loadWallet`

### Function Introduction
`기존 월렛을 로드합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| walletFilePath | String | 월렛 파일 경로 | M | |
| password | String | 월렛 비밀번호 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| WalletManagerInterface | 로드된 월렛 매니저 인터페이스 | M | |

### Function Declaration
```java
WalletManagerInterface loadWallet(String walletFilePath, String password) throws CommonSdkException
```

### Function Usage
```java
WalletManagerInterface wallet = walletService.loadWallet("/path/to/wallet", "password");
```
<br>

## 3.5.3 generateKey

### Class Name
`WalletService`

### Function Name
`generateKey`

### Function Introduction
`월렛 내에 새로운 키를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| keyId | String | 생성할 키 ID | M | |
| curveType | EccCurveType | 타원 곡선 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | 생성된 키 ID | M | |

### Function Declaration
```java
String generateKey(String keyId, EccCurveType curveType) throws CommonSdkException
```

### Function Usage
```java
String newKeyId = walletService.generateKey("key-1", EccCurveType.SECP256R1);
```
<br>

## 3.5.4 sign

### Class Name
`WalletService`

### Function Name
`sign`

### Function Introduction
`월렛의 키를 사용하여 서명을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| keyId | String | 서명에 사용할 키 ID | M | |
| data | byte[] | 서명할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 서명 데이터 | M | |

### Function Declaration
```java
byte[] sign(String keyId, byte[] data) throws CommonSdkException
```

### Function Usage
```java
byte[] signature = walletService.sign("key-1", dataBytes);
```
<br>

## 3.6 Base Service Implementations

3.1~3.5 서비스의 추상 구현체입니다. 서버는 클래스를 상속하고 아래의 저장·키 조회 메서드만 구현하면 되며, 프로토콜 처리 단계는 이미 구현되어 있습니다.

| 클래스 | 구현 인터페이스 | 구현할 메서드 |
| ------ | --------------- | ------------- |
| `BaseEcdhServiceImpl` | `EcdhService` | `getClientPublicKey(String clientDid)`, `generateServerNonce()`, `saveEcdhSession(String clientDid, String sessionKey, String mergedNonce)` |
| `BaseSignatureServiceImpl` | `SignatureService` | `signData(byte[] data, ProofPurpose proofPurpose)`, `getCurrentUTCTime()` |
| `BaseTokenServiceImpl` | `TokenService` | `getWalletManager()`, `getSigningKeyId()`, `getPublicKey()`, `saveToken(String token, TokenData tokenData)`, `checkTokenRevocation(String token)` |
| `BaseVcServiceImpl` | `VcService` | `createVcManager(IssueProfile issueProfile, CredentialSubject credentialSubject)`, `signVerifiableCredential(VcManager vcManager)`, `saveVerifiableCredential(VerifiableCredential vc)`, `checkRevocationStatus(String vcId)`, 그리고 기본 클래스가 구현하지 않은 `VcService`의 `revokeCredential(String vcId, String reason)` |
| `BaseWalletServiceImpl` | `WalletService` | `initializeDefaultKeys()` |

`BaseVcServiceImpl.verifyCredential`은 VC 구조를 검사하고, protected 메서드 `verifyProof(Object data, Object proof, DidDocument issuerDidDoc)`로 proof를 검증하고, 만료일(`validUntil`, ISO-8601)을 확인한 뒤 `checkRevocationStatus`를 호출합니다. `verifyProof`는 `BaseCoreDidUtil.getPublicKey(issuerDidDoc, verificationMethod)`로 키를 찾고(일치 규칙은 1.18.4) `proof.type`을 `ProofType.valueOf(...)`로 변환하는데, 이 메서드는 `SECP_256R1_SIGNATURE_2018` 같은 상수 이름만 받습니다. 따라서 `verificationMethod`가 `did:example:issuer?versionId=1#assert`이고 키 id가 `assert`인 경우나 `type`이 `Secp256r1Signature2018`인 경우처럼 표준 값을 쓰는 VC는 `CommonSdkException`(`DID_DOC_VERIFICATION_METHOD_NOT_FOUND` 또는 `SIGNATURE_VERIFICATION_FAILED`)으로 실패합니다. VC가 이런 값을 쓴다면 `verifyProof`를 재정의하십시오.

### Function Usage
```java
@Service
public class EcdhServiceImpl extends BaseEcdhServiceImpl {
    @Override
    protected String getClientPublicKey(String clientDid) { /* 클라이언트의 keyAgreement 키 조회 */ }
    @Override
    protected byte[] generateServerNonce() { /* 새 nonce 반환 */ }
    @Override
    protected void saveEcdhSession(String clientDid, String sessionKey, String mergedNonce) { /* 세션 저장 */ }
}
```


# 4. APIs - Data Models

## 4.1 Enums

## 4.1.1 EccCurveType

### Enum Name
`EccCurveType`

### Enum Description
`타원 곡선 암호화(ECC)에 사용되는 곡선 타입 열거형입니다.`

### Enum Values
| Value | Description |
|---|---|
| Secp256k1 | Secp256k1 곡선. 상수 `SECP256K1` |
| Secp256r1 | Secp256r1(P-256) 곡선. 상수 `SECP256R1` |

Value 열은 직렬화(JSON) 값입니다. Java 코드에서는 `EccCurveType.SECP256R1`처럼 상수 이름을 씁니다.

<br>

## 4.2 ECDH Data

## 4.2.1 AccEcdh

### Class Name
`AccEcdh`

### Class Description
`ECDH 수락(Accept) 응답 데이터를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| server | String | 서버 DID | M | |
| serverNonce | String | 서버 Nonce | M | |
| publicKey | String | 서버 공개키 | M | |
| cipher | SymmetricCipherType | 대칭키 암호화 타입 | M | |
| padding | SymmetricPaddingType | 대칭키 패딩 타입 | M | |
| proof | Proof | Proof 객체 | M | |

<br>

## 4.2.2 EcdhReqData

### Class Name
`EcdhReqData`

### Class Description
`ECDH 요청 데이터를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| client | String | 클라이언트 DID | M | |
| clientNonce | String | 클라이언트 Nonce | M | |
| curve | EccCurveType | 타원 곡선 타입 | M | |
| publicKey | String | 클라이언트 공개키 | M | |
| candidate | Candidate | 암호화 알고리즘 후보군 | M | |
| proof | Proof | Proof 객체 | M | |

<br>

## 4.3 Signature Data

## 4.3.1 Proof

### Class Name
`Proof`

### Class Description
`디지털 서명(Proof) 정보를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| type | ProofType | Proof 타입 | M | |
| created | String | 생성 일시 (UTC ISO 8601) | M | |
| verificationMethod | String | 검증 메소드 ID | M | |
| proofPurpose | ProofPurpose | Proof 목적 | M | |
| proofValue | String | 서명 값 (Multibase 인코딩) | M | |

<br>

## 4.4 Token Data

## 4.4.1 TokenData

### Class Name
`TokenData`

### Class Description
`토큰 서비스에서 사용되는 토큰 데이터 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| expirationTime | long | 만료 시간(타임스탬프) | M | |

<br>

## 4.4.2 JwtComponents

### Class Name
`BaseAccessTokenUtil.JwtComponents`

### Class Description
`BaseAccessTokenUtil.splitJwtToken이 반환하고 verifyJwtSignature가 받는 JWT 구성 요소입니다. 값을 바꿀 수 없습니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| header | String | Base64URL 인코딩된 헤더 | M | `getHeader()` |
| payload | String | Base64URL 인코딩된 페이로드 | M | `getPayload()` |
| signature | String | Base64URL 인코딩된 서명 | M | `getSignature()` |
| signatureOrigin | String | 서명 대상 문자열, `header + "." + payload` | M | `getSignatureOrigin()` |

생성자: `JwtComponents(String header, String payload, String signature, String signatureOrigin)`.

<br>

## 4.4.3 JwtTimeClaims

### Class Name
`BaseAccessTokenUtil.JwtTimeClaims`

### Class Description
`JWT 시간 클레임 컨테이너입니다. public이지만 BaseAccessTokenUtil의 public 메서드 중 이 클래스를 받거나 반환하는 것은 없습니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| iat | long | 발급 시각 (epoch 초) | M | `getIat()` |
| exp | long | 만료 시각 (epoch 초) | M | `getExp()` |
| currentTime | long | 검사 시각 (epoch 초) | M | `getCurrentTime()` |

생성자: `JwtTimeClaims(long iat, long exp, long currentTime)`.

<br>

## 4.5 VC Data

## 4.5.1 IssueProfile

### Class Name
`IssueProfile`

### Class Description
`VC 발급 프로파일 정보를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| id | String | 프로파일 ID | M | |
| type | ProfileType | 프로파일 타입 | M | |
| title | String | 제목 | M | |
| description | String | 설명 | M | |
| encoding | Encoding | 인코딩 방식 | M | |
| language | Language | 언어 | M | |
| profile | VcProfile | 세부 프로파일 정보 | M | |

<br>

## 4.5.2 VcProfile

### Class Name
`VcProfile`

### Class Description
`VC 프로파일의 상세 정보를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| id | String | 식별자 | M | |
| credentialSchema | CredentialSchema | Credential 스키마 정보 | M | |
| issuer | Issuer | 발급자 정보 | M | |

<br>

## 4.5.3 VcMetadata

### Class Name
`VcMetadata`

### Class Description
`VC의 메타데이터를 담는 클래스입니다. (OmniOne VcMeta 확장)`

### Fields
n/a (VcMeta 상속)

<br>

## 4.5.4 CredentialSchema

### Class Name
`CredentialSchema`

### Class Description
`VC의 스키마 정보를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| id | String | 스키마 ID | M | |
| type | CredentialSchemaType | 스키마 타입 | M | |
| value | String | 스키마 값/내용 | M | |

<br>

## 4.5.5 Issuer

### Class Name
`Issuer`

### Class Description
`VC 발급자 정보를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| id | String | 발급자 ID (DID) | M | |
| name | String | 발급자 이름 | M | |
| url | String | 발급자 URL | M | |
| certVcRef | String | 인증서 VC 참조 URL | M | |

<br>

## 4.6 Did Data

## 4.6.1 DidDoc

### Class Name
`DidDoc`

### Class Description
`DID Document를 감싸는 래퍼 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| didDoc | DidDocument | DID Document 객체 | M | |

<br>

## 4.6.2 AttestedDidDoc

### Class Name
`AttestedDidDoc`

### Class Description
`증명된 DID Document 정보를 담는 클래스입니다.`

### Fields
| Name | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| ownerDidDoc | DidDocument | 소유자 DID Document | M | |
| invokedDidDoc | InvokedDidDoc | 호출된 DID Document | M | |
| proof | Proof | Proof 객체 | M | |

<br>

## 4.1.2 SymmetricCipherType

### Enum Name
`SymmetricCipherType`

### Enum Description
`대칭키 암호화 알고리즘 및 모드 열거형입니다.`

### Enum Values
| Value | Description |
|---|---|
| AES-128-CBC | AES 128 bit, CBC 모드 |
| AES-128-ECB | AES 128 bit, ECB 모드 |
| AES-256-CBC | AES 256 bit, CBC 모드 |
| AES-256-ECB | AES 256 bit, ECB 모드 |

<br>

## 4.1.3 ProofPurpose

### Enum Name
`ProofPurpose`

### Enum Description
`Proof(서명)의 목적을 나타내는 열거형입니다.`

### Enum Values
| Value | Description |
|---|---|
| assertionMethod | Assertion Method (VC 서명 등) |
| authentication | Authentication (로그인 등) |
| keyAgreement | Key Agreement (키 교환) |
| capabilityInvocation | Capability Invocation (권한 행사) |
| capabilityDelegation | Capability Delegation (권한 위임) |

<br>

## 4.1.4 ProofType

### Enum Name
`ProofType`

### Enum Description
`Proof(서명) 생성에 사용된 알고리즘 타입 열거형입니다.`

### Enum Values
| Value | Description |
|---|---|
| RsaSignature2018 | RSA 서명 (2018). 상수 `RSA_SIGNATURE_2018` |
| Secp256k1Signature2018 | Secp256k1 ECDSA 서명 (2018). 상수 `SECP_256K1_SIGNATURE_2018` |
| Secp256r1Signature2018 | Secp256r1 ECDSA 서명 (2018). 상수 `SECP_256R1_SIGNATURE_2018` |

Value 열은 직렬화(JSON) 값이자 `toString()` 결과입니다. `ProofType.valueOf`는 상수 이름만 받으므로 `Secp256r1Signature2018` 같은 값은 `ProofType.fromDisplayName(String)`으로 변환합니다.

<br>

## 1.13 BaseMultibaseUtil

## 1.13.1 encode (Default)

### Class Name
`BaseMultibaseUtil`

### Function Name
`encode`

### Function Introduction
`데이터를 Multibase(Base58BTC) 문자열로 인코딩합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | byte[] | 인코딩할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | Multibase 인코딩된 문자열 | M | |

### Function Declaration
```java
static String encode(byte[] data) throws CommonSdkException
```

### Function Usage
```java
String encoded = BaseMultibaseUtil.encode(dataBytes);
```
<br>

## 1.13.2 encode (Typed)

### Class Name
`BaseMultibaseUtil`

### Function Name
`encode`

### Function Introduction
`데이터를 지정된 Multibase 타입으로 인코딩합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | byte[] | 인코딩할 데이터 | M | |
| type | MultiBaseType | Multibase 타입 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | Multibase 인코딩된 문자열 | M | |

### Function Declaration
```java
static String encode(byte[] data, MultiBaseType type) throws CommonSdkException
```

### Function Usage
```java
String encoded = BaseMultibaseUtil.encode(dataBytes, MultiBaseType.base58btc);
```
<br>

## 1.13.3 decode

### Class Name
`BaseMultibaseUtil`

### Function Name
`decode`

### Function Introduction
`Multibase 문자열을 디코딩합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encoded | String | Multibase 인코딩된 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 디코딩된 데이터 | M | |

### Function Declaration
```java
static byte[] decode(String encoded) throws CommonSdkException
```

### Function Usage
```java
byte[] data = BaseMultibaseUtil.decode(encodedString);
```
<br>

## 1.13.4 encodeBase64

### Class Name
`BaseMultibaseUtil`

### Function Name
`encodeBase64`

### Function Introduction
`데이터를 Base64 문자열로 인코딩합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | byte[] | 인코딩할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| String | Base64 인코딩된 문자열 | M | |

### Function Declaration
```java
static String encodeBase64(byte[] data) throws CommonSdkException
```

### Function Usage
```java
String base64 = BaseMultibaseUtil.encodeBase64(dataBytes);
```
<br>

## 1.13.5 decodeBase64

### Class Name
`BaseMultibaseUtil`

### Function Name
`decodeBase64`

### Function Introduction
`Base64 문자열을 디코딩합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| encoded | String | Base64 인코딩된 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 디코딩된 데이터 | M | |

### Function Declaration
```java
static byte[] decodeBase64(String encoded) throws CommonSdkException
```

### Function Usage
```java
byte[] data = BaseMultibaseUtil.decodeBase64(base64String);
```
<br>

## 1.14 BaseDigestUtil

## 1.14.1 generateHash

### Class Name
`BaseDigestUtil`

### Function Name
`generateHash`

### Function Introduction
`데이터에 대(SHA-256) 해시를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| message | String | 해시할 메시지 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 SHA-256 해시 | M | |

### Function Declaration
```java
static byte[] generateHash(String message) throws CommonSdkException
```

### Function Usage
```java
byte[] hash = BaseDigestUtil.generateHash("message");
```
<br>

## 1.14.2 generateHash (Bytes)

### Class Name
`BaseDigestUtil`

### Function Name
`generateHash`

### Function Introduction
`데이터에 대(SHA-256) 해시를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | byte[] | 해시할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 SHA-256 해시 | M | |

### Function Declaration
```java
static byte[] generateHash(byte[] data) throws CommonSdkException
```

### Function Usage
```java
byte[] hash = BaseDigestUtil.generateHash(dataBytes);
```
<br>

## 1.14.3 generateHash512

### Class Name
`BaseDigestUtil`

### Function Name
`generateHash512`

### Function Introduction
`데이터에 대(SHA-512) 해시를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| message | String | 해시할 메시지 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 SHA-512 해시 | M | |

### Function Declaration
```java
static byte[] generateHash512(String message) throws CommonSdkException
```

### Function Usage
```java
byte[] hash = BaseDigestUtil.generateHash512("message");
```
<br>

## 1.14.4 generateHmac

### Class Name
`BaseDigestUtil`

### Function Name
`generateHmac`

### Function Introduction
`HMAC(HmacSHA256) 값을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| key | byte[] | HMAC 키 | M | |
| data | byte[] | 서명할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 HMAC 값 | M | |

### Function Declaration
```java
static byte[] generateHmac(byte[] key, byte[] data) throws CommonSdkException
```

### Function Usage
```java
byte[] hmac = BaseDigestUtil.generateHmac(keyBytes, dataBytes);
```
<br>

## 1.14.5 generateHash (DigestType)

### Class Name
`BaseDigestUtil`

### Function Name
`generateHash`

### Function Introduction
`지정한 해시 알고리즘으로 해시를 생성합니다.`

crypto SDK의 `DigestUtils.getDigest`를 사용합니다. `DigestType`은 `org.omnione.did.crypto.enums.DigestType`입니다. `data`나 `digestType`이 null이면 `CommonSdkException`(`HASH_GENERATION_FAILED`)을 던집니다.

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | byte[] | 해시할 데이터 | M | |
| digestType | DigestType | 해시 알고리즘 (`SHA256`, `SHA384`, `SHA512`) | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 해시 | M | |

### Function Declaration
```java
static byte[] generateHash(byte[] data, DigestType digestType) throws CommonSdkException
```

### Function Usage
```java
byte[] hash = BaseDigestUtil.generateHash(dataBytes, DigestType.SHA384);
```
<br>

## 1.14.6 generateHash512 (Bytes)

### Class Name
`BaseDigestUtil`

### Function Name
`generateHash512`

### Function Introduction
`데이터의 SHA-512 해시를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| data | byte[] | 해시할 데이터 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| byte[] | 생성된 SHA-512 해시 (64바이트) | M | |

### Function Declaration
```java
static byte[] generateHash512(byte[] data) throws CommonSdkException
```

### Function Usage
```java
byte[] hash = BaseDigestUtil.generateHash512(dataBytes);
```
<br>

## 1.15 BaseCoreVcUtil

## 1.15.1 parseVcSchema

### Class Name
`BaseCoreVcUtil`

### Function Name
`parseVcSchema`

### Function Introduction
`VC 스키마 JSON 문자열을 파싱하여 VcSchema 객체로 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcSchemaJson | String | VC 스키마 JSON 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VcSchema | 파싱된 VcSchema 객체 | M | |

### Function Declaration
```java
static VcSchema parseVcSchema(String vcSchemaJson) throws CommonSdkException
```

### Function Usage
```java
VcSchema schema = BaseCoreVcUtil.parseVcSchema(jsonString);
```
<br>

## 1.15.2 setIssuer

### Class Name
`BaseCoreVcUtil`

### Function Name
`setIssuer`

### Function Introduction
`VC 발급 파라미터에 발급자 정보를 설정합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC 발급 파라미터 | M | |
| issuerDid | String | 발급자 DID | M | |
| issuerName | String | 발급자 이름 | M | |
| certVcRef | String | 인증서 VC 참조 URL | M | |

### Output Parameters
n/a

### Function Declaration
```java
static void setIssuer(IssueVcParam issueVcParam, String issuerDid, String issuerName, String certVcRef)
```

### Function Usage
```java
BaseCoreVcUtil.setIssuer(param, "did:example:issuer", "Issuer Name", "http://example.com/vc");
```
<br>

## 1.15.3 setVcSchema

### Class Name
`BaseCoreVcUtil`

### Function Name
`setVcSchema`

### Function Introduction
`VC 발급 파라미터에 VC 스키마를 설정합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC 발급 파라미터 | M | |
| vcSchemaJson | String | VC 스키마 JSON 문자열 | M | |

### Output Parameters
n/a

### Function Declaration
```java
static void setVcSchema(IssueVcParam issueVcParam, String vcSchemaJson) throws CommonSdkException
```

### Function Usage
```java
BaseCoreVcUtil.setVcSchema(param, schemaJson);
```
<br>

## 1.15.4 setClaimInfo

### Class Name
`BaseCoreVcUtil`

### Function Name
`setClaimInfo`

### Function Introduction
`VC 발급 파라미터에 클레임 정보를 설정합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC 발급 파라미터 | M | |
| claimInfoMap | HashMap&lt;String, ClaimInfo&gt; | 클레임 정보 맵 | M | |

### Output Parameters
n/a

### Function Declaration
```java
static void setClaimInfo(IssueVcParam issueVcParam, HashMap<String, ClaimInfo> claimInfoMap)
```

### Function Usage
```java
BaseCoreVcUtil.setClaimInfo(param, claims);
```
<br>

## 1.15.5 setVcTypes

### Class Name
`BaseCoreVcUtil`

### Function Name
`setVcTypes`

### Function Introduction
`VC 발급 파라미터에 VC 타입을 설정합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC 발급 파라미터 | M | |
| vcTypeList | List&lt;VcType&gt; | VC 타입 리스트 | M | |

### Output Parameters
n/a

### Function Declaration
```java
static void setVcTypes(IssueVcParam issueVcParam, List<VcType> vcTypeList)
```

### Function Usage
```java
BaseCoreVcUtil.setVcTypes(param, types);
```
<br>

## 1.15.6 setEvidence

### Class Name
`BaseCoreVcUtil`

### Function Name
`setEvidence`

### Function Introduction
`VC 발급 파라미터에 증명(Evidence) 정보를 설정합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC 발급 파라미터 | M | |
| evidence | DocumentVerificationEvidence | 문서 검증 증명 객체 | M | |

### Output Parameters
n/a

### Function Declaration
```java
static void setEvidence(IssueVcParam issueVcParam, DocumentVerificationEvidence evidence)
```

### Function Usage
```java
BaseCoreVcUtil.setEvidence(param, evidence);
```
<br>

## 1.15.7 generateVc

### Class Name
`BaseCoreVcUtil`

### Function Name
`generateVc`

### Function Introduction
`입력된 파라미터로 Verifiable Credential(VC)을 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC 발급 파라미터 | M | |
| did | String | 수신자(Holder) DID | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VerifiableCredential | 생성된 VC 객체 | M | |

### Function Declaration
```java
static VerifiableCredential generateVc(IssueVcParam issueVcParam, String did) throws CommonSdkException
```

### Function Usage
```java
VerifiableCredential vc = BaseCoreVcUtil.generateVc(param, "did:example:holder");
```
<br>

## 1.15.8 generateVcMeta

### Class Name
`BaseCoreVcUtil`

### Function Name
`generateVcMeta`

### Function Introduction
`VC 메타데이터를 생성합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vc | VerifiableCredential | 메타데이터 생성 대상 VC | M | |
| certVcRef | String | 인증서 VC 참조 URL | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VcMeta | 생성된 VC 메타데이터 | M | |

### Function Declaration
```java
static VcMeta generateVcMeta(VerifiableCredential vc, String certVcRef)
```

### Function Usage
```java
VcMeta meta = BaseCoreVcUtil.generateVcMeta(vc, "http://example.com/vc");
```
<br>

## 1.15.9 extractVcSignatureMessage

### Class Name
`BaseCoreVcUtil`

### Function Name
`extractVcSignatureMessage`

### Function Introduction
`VC 서명을 위한 원본 메시지를 추출합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| tasDidDoc | DidDocument | TAS의 DID Document | M | |
| verifiableCredential | VerifiableCredential | 서명할 VC | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| List&lt;SignatureVcParams&gt; | 서명 파라미터 리스트 | M | |

### Function Declaration
```java
static List<SignatureVcParams> extractVcSignatureMessage(DidDocument tasDidDoc, VerifiableCredential verifiableCredential) throws CommonSdkException
```

### Function Usage
```java
List<SignatureVcParams> params = BaseCoreVcUtil.extractVcSignatureMessage(tasDoc, vc);
```
<br>

## 1.15.10 setVcProof

### Class Name
`BaseCoreVcUtil`

### Function Name
`setVcProof`

### Function Introduction
`VC에 생성된 서명(Proof)을 설정합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| verifiableCredential | VerifiableCredential | Proof를 설정할 VC | M | |
| signatureParamsList | List&lt;SignatureVcParams&gt; | 서명 파라미터 리스트 (서명 값 포함) | M | |

### Output Parameters
n/a

### Function Declaration
```java
static void setVcProof(VerifiableCredential verifiableCredential, List<SignatureVcParams> signatureParamsList) throws CommonSdkException
```

### Function Usage
```java
BaseCoreVcUtil.setVcProof(vc, signedParams);
```
<br>

## 1.15.11 parseVcMeta

### Class Name
`BaseCoreVcUtil`

### Function Name
`parseVcMeta`

### Function Introduction
`VC 메타데이터 JSON 문자열을 파싱합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcMetaJson | String | VC 메타데이터 JSON 문자열 | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VcMeta | 파싱된 VcMeta 객체 | M | |

### Function Declaration
```java
static VcMeta parseVcMeta(String vcMetaJson) throws CommonSdkException
```

### Function Usage
```java
VcMeta meta = BaseCoreVcUtil.parseVcMeta(jsonString);
```
<br>

## 1.15.12 validateVerifiableCredential

### Class Name
`BaseCoreVcUtil`

### Function Name
`validateVerifiableCredential`

### Function Introduction
`VC의 구조적 유효성을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| verifiableCredential | VerifiableCredential | 검증할 VC | M | |

### Output Parameters
n/a (유효하지 않으면 예외 발생)

### Function Declaration
```java
static void validateVerifiableCredential(VerifiableCredential verifiableCredential) throws CommonSdkException
```

### Function Usage
```java
BaseCoreVcUtil.validateVerifiableCredential(vc);
```
<br>

## 1.15.13 verifyVc

### Class Name
`BaseCoreVcUtil`

### Function Name
`verifyVc`

### Function Introduction
`VC의 서명 및 유효성을 검증합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| verifiableCredential | VerifiableCredential | 검증할 VC | M | |
| didDocument | DidDocument | 발급자의 DID Document | M | |
| isRevocationCheck | boolean | 폐기 여부 확인 플래그 | M | |

### Output Parameters
n/a (검증 실패 시 예외 발생)

### Function Declaration
```java
static void verifyVc(VerifiableCredential verifiableCredential, DidDocument didDocument, boolean isRevocationCheck) throws CommonSdkException
```

### Function Usage
```java
BaseCoreVcUtil.verifyVc(vc, issuerDoc, true);
```
<br>

## 1.15.14 signVerifiableCredential

### Class Name
`BaseCoreVcUtil`

### Function Name
`signVerifiableCredential`

### Function Introduction
`VC에 서명하여 반환합니다.`

### Input Parameters
| Parameter | Type | Description | M/O | 비고 |
|---|---|---|---|---|
| vcManager | VcManager | VC 매니저 | M | |
| walletManager | WalletManagerInterface | 월렛 매니저 (서명 기능 제공) | M | |
| issuerDidDoc | DidDocument | 발급자 DID Document | M | |
| keyId | String | 서명에 사용할 Key ID | M | |
| vc | VerifiableCredential | 서명할 VC | M | |

### Output Parameters
| Type | Description | M/O | 비고 |
|---|---|---|---|
| VerifiableCredential | 서명된 VC | M | |

### Function Declaration
```java
static VerifiableCredential signVerifiableCredential(VcManager vcManager, WalletManagerInterface walletManager, DidDocument issuerDidDoc, String keyId, VerifiableCredential vc) throws CommonSdkException
```

### Function Usage
```java
VerifiableCredential signedVc = BaseCoreVcUtil.signVerifiableCredential(vcMgr, walletMgr, issuerDoc, "key-1", vc);
```
<br>

# 5. APIs - Exceptions

## 5.1 CommonSdkException

### Class Name
`CommonSdkException`

### Class Description
`OpenDID 관련 오류를 처리하기 위한 커스텀 예외 클래스입니다. ErrorCode를 포함하여 상세한 오류 정보를 제공합니다.`

<br>

## 5.2 HttpClientException

### Class Name
`HttpClientException`

### Class Description
`HTTP 통신 중 발생하는 예외 클래스입니다.`

<br>

## 5.3 ErrorCode

### Enum Name
`ErrorCode`

### Enum Description
`DID Verifier 시스템에서 사용되는 에러 코드 열거형입니다.`

### Enum Values
`상세 에러 코드는 소스 코드 또는 별도 문서를 참조하십시오.`

<br>

## 5.4 ErrorResponse

### Class Name
`ErrorResponse`

### Class Description
`에러 응답 객체입니다.`

<br>

# 6. Reference Classes
