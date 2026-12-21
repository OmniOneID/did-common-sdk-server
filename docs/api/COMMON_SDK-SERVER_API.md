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

- Topic: Server Common SDK API
- Author: OmniOne
- Date: 2026-11-09
- Version: v3.0.0

| Version | Date       | Changes                 |
| ------- | ---------- | ----------------------- |
| v1.0.0  | 2024-09-02 | Initial Draft           |
| v3.0.0  | 2026-11-03 | Added ObjectUtil, OtpGenerator, LssClient, and base service implementations |
| v3.0.0  | 2026-11-09 | Documented all public APIs and corrected signatures |


<div style="page-break-after: always;"></div>

# Table of Contents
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
`Returns the current UTC time as a string in ISO 8601 format ("yyyy-MM-dd'T'HH:mm:ss.SSSSSS'Z'").`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Current UTC time string in ISO 8601 format | M | |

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
`Returns the current UTC time as a ZonedDateTime object.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| ZonedDateTime | Current UTC time object | M | |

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
`Returns the result of adding the specified hours to the current time as a string in ISO 8601 format.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| hours | int | Hours to add | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Calculated time string | M | |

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
`Returns the result of adding the specified years to the current time as a ZonedDateTime object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| years | int | Years to add | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| ZonedDateTime | Calculated time object | M | |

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
`Returns the result of adding the specified amount of time unit to the current time as a string in ISO 8601 format.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| amountToAdd | long | Amount of time to add | M | |
| unit | ChronoUnit | Time unit (e.g., ChronoUnit.HOURS) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Calculated time string | M | |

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
`Checks if the input time is before the current time (i.e., expired).`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| expiredAt | Instant | Expiration time | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| boolean | Expiration status (true: expired) | M | |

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
`Parses a UTC date-time string and returns it as an Instant object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| timeString | String | UTC date-time string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Instant | Parsed Instant object | M | |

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
`Converts a UTC date-time string to a string in "yyyy-MM-dd HH:mm:ss" format.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| utcDateTime | String | UTC date-time string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Formatted string | M | |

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
`Converts a UTC date-time string to a string in the specified format.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| utcDateTime | String | UTC date-time string | M | |
| format | String | Format string for conversion | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Formatted string | M | |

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
`Checks if the second date-time is later than the first date-time.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| firstUtcDateTime | String | First UTC date-time string | M | |
| secondUtcDateTime | String | Second UTC date-time string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| boolean | true if the second time is later | M | |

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
`Returns the maximum UTC time (9999-12-31 23:59:59) as an Instant object.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Instant | Max UTC time Instant object | M | |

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
`Returns the result of adding the specified minutes to the current time as a string in ISO 8601 format.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| minutes | int | Minutes to add | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Calculated time string | M | |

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
`Returns the result of adding the specified seconds to the current time as a string in ISO 8601 format.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| seconds | int | Seconds to add | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Calculated time string | M | |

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
`Extracts the pure DID from a DID Key URL by removing query parameters or fragments.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didKeyUrl | String | Full DID Key URL | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Extracted DID | M | |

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
`Extracts the Key ID (part after the fragment) from a DID Key URL.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didKeyUrl | String | Full DID Key URL | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Extracted Key ID | M | |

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
`Extracts the versionId query value from a DID URL.`

Reads the value after `versionId=` up to the next `&`, or up to `#` when there is no `&` after it. Throws `NullPointerException` if `url` is null and `NumberFormatException` if the value is not a number in the `short` range.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| url | String | DID URL (e.g. `did:example:123?versionId=2#assert`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Short | Version number, or null if the URL has no `versionId=` | O | |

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
`Validates if the given DID string format is valid.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| did | String | DID string to validate | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| boolean | true if valid | M | |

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
`Validates if the given DID Key URL string format is valid.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didKeyUrl | String | DID Key URL string to validate | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| boolean | true if valid | M | |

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
`Creates a Gson object with custom serialization/deserialization registered for AttributeDef.ATTR_TYPE.`

The registered adapter writes `ATTR_TYPE` with `getValue()` (`String`, `Number`) and reads it case-insensitively: the JSON string is upper-cased and passed to `ATTR_TYPE.valueOf`, so `"string"` and `"String"` both become `STRING`, and an unknown value throws `IllegalArgumentException`.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Gson | Custom configured Gson object | M | |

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
`Parses a JSON string and returns it as a CredentialSchema object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| json | String | CredentialSchema JSON string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| CredentialSchema | Parsed CredentialSchema object | M | |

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
`Converts a byte array to a hexadecimal string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| bytes | byte[] | Byte array to convert | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Hexadecimal string | M | |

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
`Sends an HTTP GET request to the given URL and returns the response as a string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| url | String | Request URL | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Response body string | M | |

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
`Sends an HTTP GET request to the given URL and returns the response parsed as the specified class type.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| url | String | Request URL | M | |
| responseType | Class&lt;T&gt; | Class type to map the response to | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| T | Parsed response object | M | |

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
`Sends an HTTP POST request to the given URL and returns the response as a string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| url | String | Request URL | M | |
| requestBody | String | Request body string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Response body string | M | |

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
`Sends an HTTP POST request to the given URL and returns the response parsed as the specified class type.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| url | String | Request URL | M | |
| requestBody | String | Request body string | M | |
| responseType | Class&lt;T&gt; | Class type to map the response to | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| T | Parsed response object | M | |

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
`Generates a random Transaction ID (UUID).`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Generated Transaction ID | M | |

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
`Generates a random Offer ID (UUID).`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Generated Offer ID | M | |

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
`Generates a random UUID string.`

Returns `UUID.randomUUID().toString()`, the same format as `generateTxId` and `generateOfferId`.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Random UUID (36 characters with hyphens) | M | |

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
`Generates a 17-character random reference ID.`

Each character is picked with `SecureRandom` from `A-Z`, `a-z` and `0-9`.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | 17-character alphanumeric string | M | |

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
`Generates a message ID from the current time and a random hex suffix.`

Format: `yyyyMMddHHmmss` in the JVM default time zone, 6 digits, then the first 8 lowercase hex characters of a random UUID. The 6 digits are the current millisecond multiplied by 1000, so the last three digits are always `000`.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | 28-character message ID | M | |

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
`Serializes an object to a JSON string, sorts keys, and removes whitespace (for signature payload generation).`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| obj | Object | Object to serialize | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Sorted and whitespace-removed JSON string | M | |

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
`Serializes an object to a JSON string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| obj | Object | Object to serialize | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | JSON string | M | |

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
`Deserializes a JSON string into an object of the specified class type.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| jsonString | String | JSON string | M | |
| clazz | Class&lt;T&gt; | Class type to deserialize to | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| T | Deserialized object | M | |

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
`Deserializes a JSON string into an object of a complex generic type using TypeReference.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| jsonString | String | JSON string | M | |
| typeReference | TypeReference&lt;T&gt; | TypeReference to deserialize to | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| T | Deserialized object | M | |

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
`Generates a random 16-byte Nonce.`

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated 16-byte Nonce | M | |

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
`Serializes an object to JSON and generates a QR code image, returning it as a QrImageData object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | Object | Data object to convert to QR code | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| QrImageData | Generated QR image data | M | |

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
`Generates a QR code image (byte array) from string content.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| contents | String | String content to convert to QR code | M | |
| format | String | Image format (e.g., "PNG") | M | |
| width | int | Image width | M | |
| height | int | Image height | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated QR image byte array | M | |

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
`Generates a QR code BitMatrix from string content.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| contents | String | String content to convert to QR code | M | |
| width | int | Image width | M | |
| height | int | Image height | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| BitMatrix | Generated QR BitMatrix | M | |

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
`Converts data to a QR code and returns it as a Base64 encoded string (Data URI Scheme).`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | String | Data string to convert to QR code | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Base64 encoded QR image string | M | |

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
`Validates the object's validity (Jakarta Bean Validation).`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| obj | T | Object to validate | M | |

### Output Parameters
n/a (Throws exception if invalid)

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
`Connects to the blockchain network.`

Creates a blockchain SDK `ContractApi` for `config.getBlockChainType()` (`FABRIC`, otherwise EVM) from `propertiesFilePath` and returns the SDK's built-in `BlockChainManagerInterface` implementation (see 1.24) that wraps it. DID Documents are registered with `config.getRoleType()`. Any failure throws `CommonSdkException` (`BLOCKCHAIN_CONNECT_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| config | BlockChainConfig | Blockchain configuration info | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| BlockChainManagerInterface | Blockchain manager interface | M | |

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
`Registers a DID Document to the blockchain.`

Calls `blockChain.registerDidDocument(did, didDocument)`. See 1.24.1: in the current version the built-in implementation cannot register an ordinary DID Document.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| did | String | DID to register | M | |
| didDocument | DidDocument | DID Document object to register | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Retrieves a DID Document from the blockchain.`

Calls `blockChain.getDidDocument(did)` (see 1.24.2).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| did | String | DID to retrieve | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocument | Retrieved DID Document | M | |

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
`Registers VC metadata to the blockchain.`

Calls `blockChain.registerVcMetadata(vcId, vcMetadata)` (see 1.24.3). The built-in implementation ignores `vcId` and uses the ID inside `vcMetadata`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| vcId | String | VC identifier | M | |
| vcMetadata | VcMetadata | VC metadata | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Retrieves VC metadata from the blockchain.`

Calls `blockChain.getVcMetadata(vcId)` (see 1.24.4).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| vcId | String | VC identifier to retrieve | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VcMetadata | Retrieved VC metadata | M | |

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
`Updates the status of a DID Document.`

Calls `blockChain.updateDidDocStatus(did, status)` (see 1.24.5). With the built-in implementation the result is null on EVM.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| did | String | Target DID | M | |
| status | DidDocStatus | Status to update to | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocument | Updated DID Document. null on EVM | O | |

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
`Updates the status of a VC.`

Calls `blockChain.updateVcStatus(vcId, status)` (see 1.24.6).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| vcId | String | Target VC identifier | M | |
| status | VcStatus | Status to update to | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Removes one index entry from the ledger through the blockchain manager.`

Calls `blockChain.removeIndex(index)`. The built-in implementation supports Hyperledger Fabric only (see 1.24.7).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |
| index | String | Index to remove | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Removes all index entries from the ledger through the blockchain manager.`

Calls `blockChain.removeIndexAll()`. The built-in implementation supports Hyperledger Fabric only (see 1.24.8).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| blockChain | BlockChainManagerInterface | Blockchain manager | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Retrieves a DID Document and its status with an existing ContractApi.`

Calls `contractApi.getDidDoc(did)`. Unlike `getDidDocument` (1.16.3), it also returns the document status. Any failure throws `CommonSdkException` (`BLOCKCHAIN_GET_DID_DOCUMENT_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| contractApi | ContractApi | Blockchain SDK `ContractApi`. The caller creates and reuses it | M | |
| did | String | DID key URL to look up (e.g. `did:example:issuer?versionId=1`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocAndStatus | DID Document (`getDocument()`) and its status (`getStatus()`) | M | |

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
`Creates a blockchain SDK ContractApi from the configuration.`

Creates a Fabric `ContractApi` when `blockChainType` is `FABRIC`, otherwise (including null) an EVM one, from the properties file at `propertiesFilePath`. `roleType` is not used. Unlike `connect`, it returns the raw `ContractApi`, so the caller can keep one instance and call blockchain SDK functions directly. Any failure throws `CommonSdkException` (`BLOCKCHAIN_CONNECT_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| config | BlockChainConfig | Blockchain configuration (see 1.25) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| ContractApi | Fabric or EVM `ContractApi` | M | |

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
`Generates a key pair using the specified ECC curve type.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| curveType | EccCurveType | ECC curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| KeyPairInterface | Generated key pair interface | M | |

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
`Generates a shared secret using the public and private keys.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| publicKey | byte[] | Other party's public key | M | |
| privateKey | byte[] | Own private key | M | |
| curveType | EccCurveType | ECC curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated shared secret | M | |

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
`Generates a random nonce of the specified length.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| length | int | Length of nonce to generate | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated nonce | M | |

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
`Verifies a digital signature using the public key.`

The crypto SDK verifies `message` as a digest, so pass the SHA-256 hash of the signed data, not the data itself. Failure throws `CommonSdkException` (`SIGNATURE_VERIFICATION_FAILED`); a null `curveType` throws `INVALID_ECC_CURVE_TYPE`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encodedPublicKey | String | Multibase-encoded compressed public key | M | |
| signature | String | Multibase-encoded compact signature | M | |
| message | byte[] | SHA-256 hash of the signed data | M | |
| curveType | EccCurveType | ECC curve type | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Compresses a public key.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| publicKey | byte[] | Uncompressed public key | M | |
| curveType | EccCurveType | ECC curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Compressed public key | M | |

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
`Decompresses a compressed public key.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| compressedKey | byte[] | Compressed public key | M | |
| curveType | EccCurveType | ECC curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Decompressed public key | M | |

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
`Merges the shared secret and nonce to generate a session key.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| sharedSecret | byte[] | Shared secret | M | |
| nonce | byte[] | Nonce | M | |
| cipherType | SymmetricCipherType | Symmetric cipher type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated session key | M | |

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
`Encrypts data using a symmetric key.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| plainText | byte[] | Plaintext data to encrypt | M | |
| key | byte[] | Encryption key | M | |
| iv | byte[] | Initialization Vector (IV) | M | |
| cipherType | SymmetricCipherType | Symmetric cipher type | M | |
| paddingType | SymmetricPaddingType | Padding type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Encrypted data | M | |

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
`Decrypts encrypted data using a symmetric key.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| cipherText | byte[] | Ciphertext data to decrypt | M | |
| key | byte[] | Decryption key | M | |
| iv | byte[] | Initialization Vector (IV) | M | |
| cipherType | SymmetricCipherType | Symmetric cipher type | M | |
| paddingType | SymmetricPaddingType | Padding type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Decrypted data | M | |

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
`Verifies a digital signature given as raw bytes.`

Same as 1.17.4 except that the signature is not multibase-decoded. Use it for a signature that was Base64URL-decoded from a JWT. Failure throws `CommonSdkException` (`SIGNATURE_VERIFICATION_FAILED`); a null `curveType` throws `INVALID_ECC_CURVE_TYPE`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encodedPublicKey | String | Multibase-encoded compressed public key (33 bytes after decoding) | M | |
| signatureBytes | byte[] | Compact signature bytes | M | |
| message | byte[] | SHA-256 hash of the signed data | M | |
| curveType | EccCurveType | ECC curve type | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Decrypts multibase-encoded ciphertext with a symmetric key.`

Decodes `encodedCipherText` with multibase, then works like 1.17.9. A decoding error throws `CommonSdkException` (`DECODING_FAILED`); a decryption error throws `DECRYPTION_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encodedCipherText | String | Multibase-encoded ciphertext | M | |
| key | byte[] | Decryption key | M | |
| iv | byte[] | Initialization Vector (IV) | M | |
| cipherType | SymmetricCipherType | Symmetric cipher type | M | |
| paddingType | SymmetricPaddingType | Padding type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Decrypted data | M | |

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
`Merges a client nonce and a server nonce into one value.`

Returns the SHA-256 hash of `clientNonce` followed by `serverNonce` (crypto SDK `DigestUtils.mergeNonce`). Unlike `mergeSharedSecretAndNonce`, the result is not cut to a key length. A null argument throws `CommonSdkException` (`NONCE_MERGE_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| clientNonce | byte[] | Client nonce | M | |
| serverNonce | byte[] | Server nonce | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Merged nonce (32 bytes) | M | |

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
`Merges two multibase-encoded nonces.`

Decodes both values with multibase and calls 1.17.12. A decoding failure also throws `NONCE_MERGE_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encodedClientNonce | String | Multibase-encoded client nonce | M | |
| encodedServerNonce | String | Multibase-encoded server nonce | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Merged nonce (32 bytes) | M | |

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
`Parses a DID Document JSON string and returns a DidManager.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocJson | String | DID Document JSON string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidManager | DidManager instance | M | |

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
`Parses a DID Document object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocument | DidDocument | DID Document object | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidManager | DidManager instance | M | |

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
`Retrieves a Verification Method from DidManager by Key ID.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didManager | DidManager | DidManager instance | M | |
| keyId | String | Key ID to retrieve | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VerificationMethod | Retrieved Verification Method | M | |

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
`Retrieves a Verification Method from DidDocument by Key ID.`

Returns the first verification method whose `id` equals `keyId` or ends with `#` + `keyId`. Pass the key ID part (e.g. `assert`): a full DID key URL such as `did:example:issuer?versionId=1#assert` does not match a short id such as `assert`. If none matches, throws `CommonSdkException` (`DID_DOC_VERIFICATION_METHOD_NOT_FOUND`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocument | DidDocument | DidDocument object | M | |
| keyId | String | Key ID to retrieve | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VerificationMethod | Retrieved Verification Method | M | |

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
`Retrieves the public key corresponding to a specific Key ID from the DID Document.`

Finds the verification method with the rule in 1.18.4 and returns its `publicKeyMultibase`. Throws `CommonSdkException` (`DID_DOC_VERIFICATION_METHOD_NOT_FOUND`) if no method matches and `DID_DOCUMENT_VERIFICATION_FAILED` if the method has no `publicKeyMultibase`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocument | DidDocument | DidDocument object | M | |
| keyId | String | Key ID to retrieve | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Public key (`publicKeyMultibase`) | M | |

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
`Verifies the Key Proofs inside the DID Document.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocument | DidDocument | DID Document to verify | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Creates a new DID Document.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didManager | DidManager | DidManager instance | M | |
| did | String | DID to create | M | |
| controller | String | Controller DID | M | |
| didKeyInfos | List&lt;DidKeyInfo&gt; | List of key information | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocument | Created DID Document | M | |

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
`Signs the DID Document and adds a Proof.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didManager | DidManager | DidManager containing the document | M | |
| walletManager | WalletManagerInterface | Wallet manager to use for signing | M | |
| signingKeyIds | List&lt;String&gt; | List of Key IDs to sign with | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocument | Signed DID Document | M | |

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
`Converts a wallet key algorithm name to a DID key type string.`

Maps `Rsa2048` to `RsaVerificationKey2018`, `Secp256r1` to `Secp256r1VerificationKey2018` and `Secp256k1` to `Secp256k1VerificationKey2018`. The input names are the values of the wallet `KeyElement.getAlgorithm()`. Throws `NullPointerException` if `algo` is null. Despite its name, the method only converts and does not change any state.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| algo | String | Key algorithm name (`Rsa2048`, `Secp256r1`, `Secp256k1`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | DID key type, or null for any other name | O | |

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
`Creates the default mapping from key ID to proof purposes.`

Returns a `LinkedHashMap`: `auth` to `AUTHENTICATION`, `assert` to `ASSERTION_METHOD`, `keyagree` to `KEY_AGREEMENT`, `invoke` to `CAPABILITY_INVOCATION`. Each list is immutable. `ProofPurpose` here is the datamodel SDK `org.omnione.did.data.model.enums.did.ProofPurpose`, not the enum in 4.1.3. Pass the map to `getDidKeyInfosFromWallet` and `getSigningKeyIds`.

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Map&lt;String, List&lt;ProofPurpose&gt;&gt; | Key ID to proof purposes | M | |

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
`Builds DID key information for every key in the wallet.`

For each key ID in `walletManager.getKeyIdList()`, sets the key ID, the DID key type (`setDidKeyType` of the key algorithm), the public key, `controller`, `AuthType.Free` and the purposes for that key ID (an empty list if the key ID is not in `purposes`). A key whose algorithm is not mapped gets a null key type. A wallet error throws `CommonSdkException` (`FAILED_TO_LOAD_KEY_ELEMENT`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Connected wallet manager | M | |
| controller | String | Controller DID | M | |
| purposes | Map&lt;String, List&lt;ProofPurpose&gt;&gt; | Key ID to proof purposes | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| List&lt;DidKeyInfo&gt; | DID key information list, one entry per wallet key | M | |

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
`Returns the key IDs that sign the DID Document.`

Returns every key ID that has at least one purpose other than `KEY_AGREEMENT`. With `createDefaultProofPurposes()` the result is `auth`, `assert`, `invoke`. Pass it to `signAndAddProof`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| purposes | Map&lt;String, List&lt;ProofPurpose&gt;&gt; | Key ID to proof purposes | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| List&lt;String&gt; | Signing key IDs in map order | M | |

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
`Reads the DID (id field) from a DID Document JSON string.`

Parses the JSON into a datamodel SDK `DidDocument` and returns `getId()`. It does not verify the document. A parsing failure throws `CommonSdkException` (`INVALID_DID_DOCUMENT`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocJson | String | DID Document JSON string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | DID (`id` of the document) | M | |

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
`Splits a JWT token into Header, Payload, and Signature components.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| jwtToken | String | JWT token string to split | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| JwtComponents | Split JWT components | M | |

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
`Verifies the JWT token signature.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| jwtComponents | JwtComponents | JWT components | M | |
| publicKey | String | Public key to verify with (Multibase) | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Validates the token and extracts PII (Personally Identifiable Information) from the payload.`

Runs the same steps as `verifyJwt` (1.19.11), then returns `extractPiiFromPayload` (1.19.9) of the payload. Each step throws `CommonSdkException` as described in its section.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| jwtToken | String | JWT token to validate | M | |
| signerDidDocument | DidDocument | DID Document of the token signer | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Value of the `pii` claim, or of `sub` if `pii` is absent | M | |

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
`Generates an access token.`

Header: `typ` = `JWT`, `alg` = `ES256`, `kid` = `keyId`. Payload: the JSON fields of `tokenData` (its runtime class, so a subclass can add claims) plus `iat` and `exp` in epoch seconds, where `exp` = now + `expirationSeconds`. The method also sets `tokenData.expirationTime` to `exp`, so the argument object is modified. The signature is the wallet compact signature over the SHA-256 hash of `header.payload`, Base64URL-encoded without padding. Verify such a token with `verifyAccessToken`; `verifyJwt` also requires `kid` to be a DID key URL. Failure throws `CommonSdkException` (`TOKEN_GENERATION_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Wallet manager | M | |
| keyId | String | Key ID to sign with | M | |
| tokenData | TokenData | Token data | M | |
| expirationSeconds | long | Expiration time in seconds | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Generated access token (JWT) | M | |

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
`Verifies the validity of an access token.`

Verifies the signature with `publicKey` (multibase-encoded compressed secp256r1 key), checks `iat` and `exp` as in 1.19.10, then returns `parseToken(token)`. It does not check `kid`. Failure throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`, `EXPIRED_TOKEN` or `TOKEN_PARSE_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | Access token to verify | M | |
| publicKey | String | Public key for verification | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| TokenData | Verified token data | M | |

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
`Extracts the token verification public key (assert key) from the signer DID Document.`

Calls `BaseCoreDidUtil.getPublicKey(signerDidDocument, "assert")`, so the document needs a verification method whose id is `assert` or ends with `#assert`. If there is none it throws `CommonSdkException` (`DID_DOC_VERIFICATION_METHOD_NOT_FOUND`); if the method has no `publicKeyMultibase` or the document is null, `DID_DOCUMENT_VERIFICATION_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| signerDidDocument | DidDocument | DID Document of the token signer | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Multibase-encoded public key (`publicKeyMultibase`) | M | |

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
`Extracts the kid value from a JWT header.`

Throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`) if the header is not Base64URL JSON or has no string `kid`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| header | String | Base64URL-encoded JWT header (`JwtComponents.getHeader()`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Value of the `kid` header | M | |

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
`Checks that the DID in kid matches the signer DID Document.`

Compares `DidUtil.extractDid(kid)` with `signerDidDocument.getId()`. A mismatch or a null argument throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| kid | String | kid from the JWT header (DID key URL, e.g. `did:example:issuer?versionId=1#assert`) | M | |
| signerDidDocument | DidDocument | DID Document of the token signer | M | |

### Output Parameters
n/a (Throws exception if invalid)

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
`Extracts the PII claim from a JWT payload.`

Throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`) if the payload is not Base64URL JSON or has neither `pii` nor `sub` as a string.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| payload | String | Base64URL-encoded JWT payload (`JwtComponents.getPayload()`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Value of the `pii` claim, or of `sub` if `pii` is absent | M | |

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
`Validates the iat and exp claims of a JWT payload against the current time.`

`iat` and `exp` are epoch seconds (a JSON number or a numeric string) and both are required. If the current time is at or after `exp` it throws `CommonSdkException` (`EXPIRED_TOKEN`). A missing or non-numeric claim, an `iat` more than 300 seconds in the future, or `exp` not after `iat` throws `INVALID_ACCESS_TOKEN`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| payload | String | Base64URL-encoded JWT payload | M | |

### Output Parameters
n/a (Throws exception if invalid)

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
`Verifies a JWT with the signer DID Document without extracting PII.`

Runs, in order: `splitJwtToken`, `extractKidFromHeader`, `validateSignerDid`, `extractPublicKeyFromDidDocument`, `verifyJwtSignature`, `validateTokenTimeClaimsFromPayload`. The `kid` header must therefore be a DID key URL whose DID equals the document id, and the signature must verify with the document `assert` key (secp256r1). Each step throws `CommonSdkException` as described in its section.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| jwtToken | String | JWT token to verify | M | |
| signerDidDocument | DidDocument | DID Document of the token signer | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Checks whether the exp claim of a token has passed.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. A token that is not three dot-separated parts or whose payload is not Base64URL JSON throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`). A missing `exp` also throws `INVALID_ACCESS_TOKEN` instead of returning true. `exp` must be a JSON number; any other type throws `ClassCastException`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Boolean | true if the current time is at or after `exp` | M | |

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
`Returns the exp claim of a token.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. A token that is not three dot-separated parts or whose payload is not Base64URL JSON throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`). A missing `exp` throws `INVALID_ACCESS_TOKEN`; a non-number `exp` throws `ClassCastException`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| long | Expiration time in epoch seconds | M | |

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
`Returns the sub claim of a token.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. A token that is not three dot-separated parts or whose payload is not Base64URL JSON throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`). A missing `sub` throws `INVALID_ACCESS_TOKEN`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Value of the `sub` claim | M | |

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
`Returns the aud claim of a token as a list.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. A token that is not three dot-separated parts or whose payload is not Base64URL JSON throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`). A JSON array is returned as is; a single value is returned as a one-element list.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| List&lt;String&gt; | Audience values. Empty list if `aud` is absent | M | |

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
`Checks whether the aud claim of a token contains the expected audience.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. A token that is not three dot-separated parts or whose payload is not Base64URL JSON throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |
| expectedAudience | String | Expected audience (e.g. `https://verifier.example.org`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Boolean | true if `aud` contains `expectedAudience`. false if `expectedAudience` is null | M | |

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
`Returns the iss claim of a token.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. A token that is not three dot-separated parts or whose payload is not Base64URL JSON throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`). A missing `iss` throws `INVALID_ACCESS_TOKEN`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Value of the `iss` claim | M | |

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
`Parses the payload of a token into TokenData.`

It reads the payload without verifying the signature or the time claims; use it only on a token already verified with `verifyJwt` or `verifyAccessToken`. Only the fields of `TokenData` are filled. A token that is not three parts throws `CommonSdkException` (`INVALID_ACCESS_TOKEN`); other parsing failures throw `TOKEN_PARSE_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | JWT token string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| TokenData | Token data parsed from the payload | M | |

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
`Creates a new wallet.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Path to save the wallet | M | |
| password | String | Wallet password | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | Created wallet manager | M | |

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
`Loads an existing wallet.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Path to the wallet file | M | |
| password | String | Wallet password | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | Loaded wallet manager | M | |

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
`Generates a new key within the wallet.`

`SECP256R1` creates a secp256r1 key; null or any other value creates a secp256k1 key. Returns `keyId` as given. Failure throws `CommonSdkException` (`KEY_GENERATION_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Wallet manager | M | |
| keyId | String | Key ID to generate | M | |
| curveType | EccCurveType | Elliptic curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Key ID | M | |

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
`Signs data to generate a Compact Signature.`

Hashes `data` with SHA-256 and signs the hash, the same as `generateCompactSignature` (1.20.5).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Wallet manager | M | |
| keyId | String | Key ID to sign with | M | |
| data | byte[] | Data to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated signature data | M | |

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
`Hashes data with SHA-256 and signs the hash with a wallet key.`

Calls `walletManager.generateCompactSignatureFromHash(keyId, SHA-256(data))`. `sign` (1.20.4) gives the same result. Any failure throws `CommonSdkException` (`SIGNATURE_GENERATION_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Connected wallet manager | M | |
| keyId | String | Key ID to sign with | M | |
| data | byte[] | Data to sign (hashed inside the method) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Compact signature | M | |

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
`Signs a UTF-8 string with a wallet key.`

Encodes `plainText` as UTF-8 and calls 1.20.5. A null `plainText` throws `NullPointerException`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Connected wallet manager | M | |
| keyId | String | Key ID to sign with | M | |
| plainText | String | Text to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Compact signature | M | |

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
`Returns a file wallet manager that is not yet connected to a wallet file.`

Call `create` or `connect` on the result before use. Failure throws `CommonSdkException` (`FAILED_TO_GET_FILE_WALLET_MANAGER`).

### Input Parameters
n/a

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | File wallet manager (not connected) | M | |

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
`Creates a new file wallet without returning a manager.`

Creates the wallet file encrypted with AES-256-CBC (PKCS5 padding). Call `connectFileWallet` to use it. If the file already exists it throws `CommonSdkException` (`WALLET_ALREADY_EXISTS`); other wallet errors throw `WALLET_CREATION_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Path of the wallet file | M | |
| password | String | Wallet password | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Connects to an existing file wallet.`

Same as `loadWallet` (1.20.2). Failure throws `CommonSdkException` (`WALLET_LOAD_FAILED`).

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Path of the wallet file | M | |
| password | String | Wallet password | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | Connected wallet manager | M | |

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
`Generates a secp256r1 key pair in the wallet.`

The curve is fixed to secp256r1; use `generateKey` (1.20.3) for another curve. If the key ID already exists it throws `CommonSdkException` (`KEY_ALREADY_EXISTS`); other wallet errors throw `KEY_GENERATION_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Connected wallet manager | M | |
| keyId | String | Key ID of the new key pair | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Creates a file wallet, or does nothing if the file already exists.`

Calls `createFileWallet` and ignores `WALLET_ALREADY_EXISTS`. Other errors are thrown as is. The password of an existing file is not checked here.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Path of the wallet file | M | |
| password | String | Wallet password | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Generates a secp256r1 key pair, or does nothing if the key ID already exists.`

Calls `generateKeyPair` and ignores `KEY_ALREADY_EXISTS`. An existing key is kept even if it uses another curve.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletManager | WalletManagerInterface | Connected wallet manager | M | |
| keyId | String | Key ID to generate | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Prepares a file wallet with the given keys and returns it connected.`

Runs `createFileWalletSafe`, `connectFileWallet`, then `generateKeyPairSafe` for each key ID. Running it again on the same wallet is safe: the existing wallet and keys are kept. New keys are secp256r1.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Path of the wallet file | M | |
| password | String | Wallet password | M | |
| keyIds | String... | Key IDs to generate (variable arguments) | O | None means no key is generated |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | Connected wallet manager | M | |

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

| Method | Description |
| ------ | ----------- |
| `static boolean equals(Object a, Object b)` | Null-safe equality check |
| `static boolean equalsIgnoreCase(String a, String b)` | Null-safe case-insensitive comparison |
| `static int compareVersion(String v1, String v2)` | Compares dotted version strings. Returns a negative number, 0, or a positive number |
| `static boolean containsInJsonArray(String jsonArrayString, String targetValue)` | Checks whether a JSON array string contains the value |

## 1.22 OtpGenerator

### Class Name
`OtpGenerator`

| Method | Description |
| ------ | ----------- |
| `static String generateOtp()` | Generates a numeric OTP of the default length |
| `static String generateOtp(int length)` | Generates a numeric OTP of the given length |
| `static boolean isValidOtpFormat(String otp)` | Checks that the OTP is numeric and has the default length |
| `static boolean isValidOtpFormat(String otp, int length)` | Checks that the OTP is numeric and has the given length |

## 1.23 LssClient

### Class Name
`LssClient` (`org.omnione.did.common.util.lss`)

### Function Introduction
HTTP client for the LSS (Ledger Service Server). When `LssConfig` has an API key, every request carries it in the `X-API-Key` header. A failed call throws `LssException`.

| Method | LSS API | Description |
| ------ | ------- | ----------- |
| `LssClient(LssConfig config)` | - | `LssConfig(baseUrl, apiKey, timeout)`. The default timeout is 30000 ms. See 1.26 |
| `void registerDid(Object requestBody)` | `POST /did-doc` | Registers a DID Document |
| `void updateDid(Object requestBody)` | `PUT /did-doc` | Updates the DID Document status |
| `String getDid(String did)` | `GET /did-doc?did=` | Returns the DID Document (JSON) |
| `void registerVcMeta(Object vcMeta)` | `POST /vc-meta` | Registers VC metadata |
| `void updateVcMetaStatus(Object requestBody)` | `PATCH /vc-meta` | Updates the VC status |
| `String getVcMetaData(String vcId)` | `GET /vc-meta?vcId=` | Returns VC metadata (JSON) |
| `void registerVcSchema(Object requestBody)` | `POST /vc-schema` | Registers a VC schema |
| `String getVcSchema(String vcSchemaId)` | `GET /vc-schema?schemaId=` | Returns the VC schema (JSON) |

`LssException` provides `getStatusCode()`, `isClientError()` (4xx), `isServerError()` (5xx), `isAuthenticationError()` (401), and `isCommunicationError()`.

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
Interface for ledger operations on DID Documents and VC metadata. `BaseBlockChainUtil.connect(BlockChainConfig)` returns the SDK's built-in implementation, which calls Hyperledger Fabric or an EVM chain through the blockchain SDK `ContractApi`. To use another ledger or a gateway, implement this interface yourself and pass the instance to the `BaseBlockChainUtil` static methods (1.16). Inside this SDK only those static methods call it, each one passing its arguments through unchanged; when to call them is up to the integrator.

Every method declares `throws CommonSdkException` (an unchecked exception). The built-in implementation reports every failure that way, wrapping the cause with the error code given in each section; a custom implementation should follow the same rule so that callers handle errors in one place. `DidDocStatus` and `VcStatus` are the datamodel SDK enums `org.omnione.did.data.model.enums.did.DidDocStatus` and `org.omnione.did.data.model.enums.vc.VcStatus`.

### Function Usage
```java
public class GatewayBlockChainManager implements BlockChainManagerInterface {
    @Override
    public DidDocument getDidDocument(String did) throws CommonSdkException {
        /* look up the document; on failure throw new CommonSdkException(ErrorCode.BLOCKCHAIN_GET_DID_DOCUMENT_FAILED) */
    }
    // implement the other seven methods in the same way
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
`Registers a DID Document on the ledger.`

Built-in implementation: converts `didDocument` to the blockchain SDK `InvokedDidDoc` by matching JSON field names and calls `registDidDoc` with `roleType` from `BlockChainConfig`. In the current version this conversion does not produce a valid `InvokedDidDoc` (a `DidDocument` has no `didDoc` field, and its `controller` is a string while `InvokedDidDoc.controller` is an object), so registering an ordinary DID Document fails. To register, build an `InvokedDidDoc` and call `registDidDoc` on a `ContractApi` from `createContractApi` (1.16.11). Failure: `BLOCKCHAIN_REGISTER_DID_DOCUMENT_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| did | String | DID of the document | M | Not used by the built-in implementation |
| didDocument | DidDocument | DID Document to register | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Retrieves a DID Document from the ledger.`

Built-in implementation: calls `ContractApi.getDidDoc(did)` and returns only the document; use `findDidDocument` (1.16.10) when you also need the status. Failure: `BLOCKCHAIN_GET_DID_DOCUMENT_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| did | String | DID key URL to look up | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocument | Retrieved DID Document | M | |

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
`Registers VC metadata on the ledger.`

Built-in implementation: calls `ContractApi.registVcMetadata(vcMetadata)`; the ID inside `vcMetadata` is used. Failure: `BLOCKCHAIN_REGISTER_VC_METADATA_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcId | String | VC identifier | M | Not used by the built-in implementation |
| vcMetadata | VcMetadata | VC metadata to register | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Retrieves VC metadata from the ledger.`

Built-in implementation: calls `ContractApi.getVcMetadata(vcId)` and converts the result to `VcMetadata` through JSON. Failure: `BLOCKCHAIN_GET_VC_METADATA_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcId | String | VC identifier to look up | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VcMetadata | Retrieved VC metadata | M | |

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
`Changes the status of a DID Document on the ledger.`

Built-in implementation: calls `ContractApi.updateDidDocStatus(did, status)`. Fabric returns the updated document; EVM returns no document, so the result is null. On EVM, `TERMINATED` cannot be set through this method because the ledger also needs a termination time. Failure: `BLOCKCHAIN_UPDATE_DID_DOCUMENT_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| did | String | DID key URL of the target document | M | |
| status | DidDocStatus | New status | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| DidDocument | Updated DID Document. null on EVM | O | |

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
`Changes the status of a VC on the ledger.`

Built-in implementation: calls `ContractApi.updateVcStatus(vcId, status)`. Failure: `BLOCKCHAIN_UPDATE_VC_STATUS_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcId | String | Target VC identifier | M | |
| status | VcStatus | New status | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Removes one index entry from the ledger.`

Built-in implementation: Hyperledger Fabric only. Calls `FabricContractApi.removeIndex(index)`, which the blockchain SDK marks as a temporary function. On EVM, and on any failure, it throws `BLOCKCHAIN_REMOVE_INDEX_FAILED`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| index | String | Index to remove | M | |

### Output Parameters
n/a (Throws exception if failed)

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
`Removes all index entries from the ledger.`

Built-in implementation: Hyperledger Fabric only. Calls `FabricContractApi.removeAll()`, which the blockchain SDK marks as a temporary function. On EVM, and on any failure, it throws `BLOCKCHAIN_REMOVE_INDEX_FAILED`.

### Input Parameters
n/a

### Output Parameters
n/a (Throws exception if failed)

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
`Connection settings for BaseBlockChainUtil.connect and BaseBlockChainUtil.createContractApi.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| propertiesFilePath | String | Path of the blockchain SDK properties file (Fabric or EVM connection settings) | M | No default |
| roleType | RoleType | Role passed to `registDidDoc` when the built-in manager registers a DID Document | O | Default `RoleType.TAS` |
| blockChainType | BlockChainConfig.BlockChainType | Ledger type | O | Default `EVM`. null is treated as `EVM` |

Each field has a getter and a setter: `getPropertiesFilePath()`/`setPropertiesFilePath(String)`, `getRoleType()`/`setRoleType(RoleType)`, `getBlockChainType()`/`setBlockChainType(BlockChainType)`. `RoleType` is the datamodel SDK enum `org.omnione.did.data.model.enums.vc.RoleType`. `connect` and `createContractApi` read the values when they are called.

### Enum Values
`BlockChainConfig.BlockChainType`

| Value | Description |
|---|---|
| FABRIC | Hyperledger Fabric |
| EVM | EVM-compatible chain (e.g. Hyperledger Besu) |

### Function Declaration
```java
BlockChainConfig()
BlockChainConfig(String propertiesFilePath)
BlockChainConfig(String propertiesFilePath, RoleType roleType)
BlockChainConfig(String propertiesFilePath, RoleType roleType, BlockChainType blockChainType)
```

Arguments that are not given take the defaults above. The no-argument constructor leaves `propertiesFilePath` null, so set it before use.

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
`Connection settings for LssClient (1.23).`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| baseUrl | String | LSS API base URL. Each request URL is `baseUrl` + path (e.g. `/did-doc`) | M | No default |
| apiKey | String | Value of the `X-API-Key` header | O | Not sent when null or empty |
| timeout | int | Connection timeout in milliseconds | O | Default 30000. Used only as the HTTP client connect timeout |

Each field has a getter and a setter: `getBaseUrl()`/`setBaseUrl(String)`, `getApiKey()`/`setApiKey(String)`, `getTimeout()`/`setTimeout(int)`. `LssClient` copies the values in its constructor, so changing the config afterwards does not affect an existing client.

### Function Declaration
```java
LssConfig()
LssConfig(String baseUrl)
LssConfig(String baseUrl, String apiKey)
LssConfig(String baseUrl, String apiKey, int timeout)
```

Arguments that are not given keep the defaults above. The no-argument constructor leaves `baseUrl` null, so set it before creating `LssClient`.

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
`Verifies the signature of the DID Document.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocument | DidDocument | DID Document to verify | M | |
| verificationMethodId | String | Verification Method ID to use for verification | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Generates an InvokedDidDoc object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| invokerDidDoc | DidDocument | Invoker (Caller) DID Document | M | |
| ownerDidDoc | DidDocument | Owner (Target) DID Document | M | |
| proofType | ProofType | Proof type | M | |
| certificateUrl | String | Certificate URL (Optional) | O | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| InvokedDidDoc | Generated InvokedDidDoc object | M | |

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
`Signs an InvokedDidDoc.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| unsignedInvokedDidDoc | InvokedDidDoc | Unsigned InvokedDidDoc | M | |
| walletManager | WalletManagerInterface | Wallet manager | M | |
| keyId | String | Key ID to sign with | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| InvokedDidDoc | Signed InvokedDidDoc | M | |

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
`Generates a session key via ECDH.`

Same as 2.2.4 with `applyNonceHashing = false`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| clientPublicKey | byte[] | Client public key | M | |
| serverPrivateKey | byte[] | Server private key | M | |
| mergedNonce | byte[] | Merged Nonce | M | |
| cipherType | SymmetricCipherType | Symmetric cipher type | M | |
| curveType | EccCurveType | Elliptic curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated session key | M | |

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
`Verifies if the generated session key matches the expected key.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| sessionKey | byte[] | Generated session key | M | |
| expectedSessionKey | byte[] | Expected session key | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| boolean | true if they match | M | |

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
`Selects a cipher type supported by the server from the candidate list.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| candidate | Candidate | Cipher candidate list | M | |
| serverCipherType | SymmetricCipherType | Server's preferred cipher type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| SymmetricCipherType | Selected cipher type | M | |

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
`Generates a session key via ECDH, optionally hashing the merged nonce first.`

Computes the ECDH shared secret on `curveType`. If `applyNonceHashing` is true, the nonce is replaced by its SHA-256 hash. The session key is `BaseCryptoUtil.mergeSharedSecretAndNonce(sharedSecret, nonce, cipherType)`: the SHA-256 hash of the shared secret followed by the nonce, cut to the key length. A null argument throws `CommonSdkException` (`INVALID_PARAMETER`). 2.2.1 is the same as calling this with `applyNonceHashing = false`.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| clientPublicKey | byte[] | Client public key | M | |
| serverPrivateKey | byte[] | Server private key | M | |
| mergedNonce | byte[] | Merged Nonce | M | |
| cipherType | SymmetricCipherType | Symmetric cipher type | M | |
| curveType | EccCurveType | Elliptic curve type | M | |
| applyNonceHashing | boolean | Whether to hash `mergedNonce` with SHA-256 first | M | For legacy clients |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated session key (16 bytes for AES-128, 32 bytes for AES-256) | M | |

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
`Verifies a digital signature.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encodedPublicKey | String | Encoded public key | M | |
| signature | String | Signature to verify | M | |
| message | byte[] | Original message | M | |
| proofType | ProofType | Proof type | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Generates a signature message (hash of Canonical JSON).`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | Object | Data object to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated signature message hash | M | |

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
`Removes the Proof value from the data to restore it to the pre-signed state.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | T | Data to remove Proof from | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| T | Data with Proof removed (Deep Copy) | M | |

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
`Removes the Proof from the data and extracts the signature message.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | T | Data to extract signature message from | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated signature message hash | M | |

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
`Processes ECDH request data to generate an acceptor response (AccEcdh) containing the server's key and nonce.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| ecdhReqData | EcdhReqData | ECDH request data | M | |
| serverCipherType | SymmetricCipherType | Server cipher type | M | |
| serverPaddingType | SymmetricPaddingType | Server padding type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| AccEcdh | ECDH accept response data | M | |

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
`Validates the ECDH request data and the client DID.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| ecdhReqData | EcdhReqData | ECDH request data | M | |
| expectedClientDid | String | Expected client DID | M | |

### Output Parameters
n/a (Throws exception if validation fails)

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
`Generates a session key via ECDH key exchange.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| ecdhReqData | EcdhReqData | ECDH request data | M | |
| serverPrivateKey | byte[] | Server private key | M | |
| mergedNonce | byte[] | Merged Nonce (Client Nonce + Server Nonce) | M | |
| serverCipherType | SymmetricCipherType | Server cipher type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated session key | M | |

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
`Generates a Proof (signature) for the data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | Object | Data to sign | M | |
| proofPurpose | ProofPurpose | Proof purpose | M | |
| proofType | ProofType | Proof type | M | |
| verificationMethod | String | Verification method (Key ID) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| Proof | Generated Proof object | M | |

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
`Verifies the Proof contained in the data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | Object | Data to verify | M | |
| proof | Proof | Proof object to verify | M | |
| didDocument | DidDocument | Signer's DID Document | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Verifies the Proof of the DID Document itself.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDocument | DidDocument | DID Document to verify | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Generates an Access Token.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| tokenData | TokenData | Token data | M | |
| expirationSeconds | long | Expiration time (seconds) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Generated Access Token string | M | |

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
`Verifies an Access Token and returns the token data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| token | String | Access Token to verify | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| TokenData | Verified token data | M | |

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
`Refreshes the token using a Refresh Token.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| refreshToken | String | Refresh Token | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Refreshed Access Token | M | |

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
`Issues a Verifiable Credential (VC).`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueProfile | IssueProfile | Issue profile | M | |
| credentialSubject | CredentialSubject | Subject information to be included in the VC | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VerifiableCredential | Issued VC object | M | |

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
`Verifies the signature and validity of a VC.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vc | VerifiableCredential | VC to verify | M | |
| issuerDidDoc | DidDocument | Issuer's DID Document | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Revokes a VC.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcId | String | VC ID to revoke | M | |
| reason | String | Revocation reason | M | |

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
`Creates a new wallet.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Wallet file path | M | |
| password | String | Wallet password | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | Created WalletManagerInterface | M | |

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
`Loads an existing wallet.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| walletFilePath | String | Wallet file path | M | |
| password | String | Wallet password | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| WalletManagerInterface | Loaded WalletManagerInterface | M | |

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
`Generates a new key within the wallet.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| keyId | String | Key ID to generate | M | |
| curveType | EccCurveType | Elliptic curve type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Generated Key ID | M | |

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
`Generates a signature using a key from the wallet.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| keyId | String | Key ID to use for signing | M | |
| data | byte[] | Data to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated signature data | M | |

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

Abstract implementations of the services in 3.1–3.5. A server extends a class and implements only the storage and key access methods below; the protocol steps are already implemented.

| Class | Implements | Methods to implement |
| ----- | ---------- | -------------------- |
| `BaseEcdhServiceImpl` | `EcdhService` | `getClientPublicKey(String clientDid)`, `generateServerNonce()`, `saveEcdhSession(String clientDid, String sessionKey, String mergedNonce)` |
| `BaseSignatureServiceImpl` | `SignatureService` | `signData(byte[] data, ProofPurpose proofPurpose)`, `getCurrentUTCTime()` |
| `BaseTokenServiceImpl` | `TokenService` | `getWalletManager()`, `getSigningKeyId()`, `getPublicKey()`, `saveToken(String token, TokenData tokenData)`, `checkTokenRevocation(String token)` |
| `BaseVcServiceImpl` | `VcService` | `createVcManager(IssueProfile issueProfile, CredentialSubject credentialSubject)`, `signVerifiableCredential(VcManager vcManager)`, `saveVerifiableCredential(VerifiableCredential vc)`, `checkRevocationStatus(String vcId)`, and `revokeCredential(String vcId, String reason)` from `VcService`, which the base class does not implement |
| `BaseWalletServiceImpl` | `WalletService` | `initializeDefaultKeys()` |

`BaseVcServiceImpl.verifyCredential` checks the VC structure, verifies the proof with the protected method `verifyProof(Object data, Object proof, DidDocument issuerDidDoc)`, checks the expiration date (`validUntil`, ISO-8601) and calls `checkRevocationStatus`. `verifyProof` looks up the key with `BaseCoreDidUtil.getPublicKey(issuerDidDoc, verificationMethod)` (matching rule in 1.18.4) and converts `proof.type` with `ProofType.valueOf(...)`, which accepts only constant names such as `SECP_256R1_SIGNATURE_2018`. A VC that uses the standard values, such as `verificationMethod` = `did:example:issuer?versionId=1#assert` with a key whose id is `assert`, or `type` = `Secp256r1Signature2018`, therefore fails with `CommonSdkException` (`DID_DOC_VERIFICATION_METHOD_NOT_FOUND` or `SIGNATURE_VERIFICATION_FAILED`). Override `verifyProof` if your VCs use these values.

### Function Usage
```java
@Service
public class EcdhServiceImpl extends BaseEcdhServiceImpl {
    @Override
    protected String getClientPublicKey(String clientDid) { /* read the client's keyAgreement key */ }
    @Override
    protected byte[] generateServerNonce() { /* return a new nonce */ }
    @Override
    protected void saveEcdhSession(String clientDid, String sessionKey, String mergedNonce) { /* store the session */ }
}
```


# 4. APIs - Data Models

## 4.1 Enums

## 5.1.1 EccCurveType

### Enum Name
`EccCurveType`

### Enum Description
`Elliptic curve type enum used for ECC.`

### Enum Values
| Value | Description |
|---|---|
| Secp256k1 | Secp256k1 curve. Constant `SECP256K1` |
| Secp256r1 | Secp256r1(P-256) curve. Constant `SECP256R1` |

The Value column is the serialized (JSON) value. Java code uses the constant name, e.g. `EccCurveType.SECP256R1`.

<br>

## 4.2 ECDH Data

## 4.2.1 AccEcdh

### Class Name
`AccEcdh`

### Class Description
`Class containing ECDH Accept response data.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| server | String | Server DID | M | |
| serverNonce | String | Server Nonce | M | |
| publicKey | String | Server public key | M | |
| cipher | SymmetricCipherType | Symmetric cipher type | M | |
| padding | SymmetricPaddingType | Symmetric padding type | M | |
| proof | Proof | Proof object | M | |

<br>

## 4.2.2 EcdhReqData

### Class Name
`EcdhReqData`

### Class Description
`Class containing ECDH request data.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| client | String | Client DID | M | |
| clientNonce | String | Client Nonce | M | |
| curve | EccCurveType | Elliptic curve type | M | |
| publicKey | String | Client public key | M | |
| candidate | Candidate | Cipher candidate list | M | |
| proof | Proof | Proof object | M | |

<br>

## 4.3 Signature Data

## 4.3.1 Proof

### Class Name
`Proof`

### Class Description
`Class containing digital signature (Proof) information.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| type | ProofType | Proof type | M | |
| created | String | Creation timestamp (UTC ISO 8601) | M | |
| verificationMethod | String | Verification method ID | M | |
| proofPurpose | ProofPurpose | Proof purpose | M | |
| proofValue | String | Signature value (Multibase encoded) | M | |

<br>

## 4.4 Token Data

## 4.4.1 TokenData

### Class Name
`TokenData`

### Class Description
`Token data class used in Token Service.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| expirationTime | long | Expiration time (timestamp) | M | |

<br>

## 4.4.2 JwtComponents

### Class Name
`BaseAccessTokenUtil.JwtComponents`

### Class Description
`Parts of a JWT returned by BaseAccessTokenUtil.splitJwtToken and taken by verifyJwtSignature. Immutable.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| header | String | Base64URL-encoded header | M | `getHeader()` |
| payload | String | Base64URL-encoded payload | M | `getPayload()` |
| signature | String | Base64URL-encoded signature | M | `getSignature()` |
| signatureOrigin | String | Signing input, `header + "." + payload` | M | `getSignatureOrigin()` |

Constructor: `JwtComponents(String header, String payload, String signature, String signatureOrigin)`.

<br>

## 4.4.3 JwtTimeClaims

### Class Name
`BaseAccessTokenUtil.JwtTimeClaims`

### Class Description
`Container for JWT time claims. It is public, but no public method of BaseAccessTokenUtil takes or returns it.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| iat | long | Issued-at time (epoch seconds) | M | `getIat()` |
| exp | long | Expiration time (epoch seconds) | M | `getExp()` |
| currentTime | long | Time of the check (epoch seconds) | M | `getCurrentTime()` |

Constructor: `JwtTimeClaims(long iat, long exp, long currentTime)`.

<br>

## 4.5 VC Data

## 4.5.1 IssueProfile

### Class Name
`IssueProfile`

### Class Description
`Class containing VC issuance profile information.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| id | String | Profile ID | M | |
| type | ProfileType | Profile type | M | |
| title | String | Title | M | |
| description | String | Description | M | |
| encoding | Encoding | Encoding method | M | |
| language | Language | Language | M | |
| profile | VcProfile | Detailed profile information | M | |

<br>

## 4.5.2 VcProfile

### Class Name
`VcProfile`

### Class Description
`Class containing detailed VC profile information.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| id | String | Identifier | M | |
| credentialSchema | CredentialSchema | Credential schema information | M | |
| issuer | Issuer | Issuer information | M | |

<br>

## 4.5.3 VcMetadata

### Class Name
`VcMetadata`

### Class Description
`Class containing VC metadata. (Extends OmniOne VcMeta)`

### Fields
n/a (Inherits VcMeta)

<br>

## 4.5.4 CredentialSchema

### Class Name
`CredentialSchema`

### Class Description
`Class containing VC schema information.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| id | String | Schema ID | M | |
| type | CredentialSchemaType | Schema type | M | |
| value | String | Schema value/content | M | |

<br>

## 4.5.5 Issuer

### Class Name
`Issuer`

### Class Description
`Class containing VC issuer information.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| id | String | Issuer ID (DID) | M | |
| name | String | Issuer name | M | |
| url | String | Issuer URL | M | |
| certVcRef | String | Certificate VC reference URL | M | |

<br>

## 4.6 Did Data

## 4.6.1 DidDoc

### Class Name
`DidDoc`

### Class Description
`Wrapper class for DID Document.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| didDoc | DidDocument | DID Document object | M | |

<br>

## 4.6.2 AttestedDidDoc

### Class Name
`AttestedDidDoc`

### Class Description
`Class containing attested DID Document information.`

### Fields
| Name | Type | Description | M/O | Note |
|---|---|---|---|---|
| ownerDidDoc | DidDocument | Owner (Target) DID Document | M | |
| invokedDidDoc | InvokedDidDoc | Invoked DID Document | M | |
| proof | Proof | Proof object | M | |

<br>

## 4.1.2 SymmetricCipherType

### Enum Name
`SymmetricCipherType`

### Enum Description
`Enum for symmetric key encryption algorithms and modes.`

### Enum Values
| Value | Description |
|---|---|
| AES-128-CBC | AES 128 bit, CBC mode |
| AES-128-ECB | AES 128 bit, ECB mode |
| AES-256-CBC | AES 256 bit, CBC mode |
| AES-256-ECB | AES 256 bit, ECB mode |

<br>

## 4.1.3 ProofPurpose

### Enum Name
`ProofPurpose`

### Enum Description
`Enum representing the purpose of the Proof (signature).`

### Enum Values
| Value | Description |
|---|---|
| assertionMethod | Assertion Method (VC signing, etc.) |
| authentication | Authentication (Login, etc.) |
| keyAgreement | Key Agreement |
| capabilityInvocation | Capability Invocation |
| capabilityDelegation | Capability Delegation |

<br>

## 4.1.4 ProofType

### Enum Name
`ProofType`

### Enum Description
`Enum for algorithm types used in Proof generation.`

### Enum Values
| Value | Description |
|---|---|
| RsaSignature2018 | RSA Signature (2018). Constant `RSA_SIGNATURE_2018` |
| Secp256k1Signature2018 | Secp256k1 ECDSA Signature (2018). Constant `SECP_256K1_SIGNATURE_2018` |
| Secp256r1Signature2018 | Secp256r1 ECDSA Signature (2018). Constant `SECP_256R1_SIGNATURE_2018` |

The Value column is the serialized (JSON) value and the `toString()` result. `ProofType.valueOf` accepts only constant names; use `ProofType.fromDisplayName(String)` to convert a value such as `Secp256r1Signature2018`.

<br>

## 1.13 BaseMultibaseUtil

## 1.13.1 encode (Default)

### Class Name
`BaseMultibaseUtil`

### Function Name
`encode`

### Function Introduction
`Encodes data into a Multibase(Base58BTC) string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | byte[] | Data to encode | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Multibase encoded string | M | |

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
`Encodes data into the specified Multibase type string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | byte[] | Data to encode | M | |
| type | MultiBaseType | Multibase type | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Multibase encoded string | M | |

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
`Decodes a Multibase string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encoded | String | Multibase encoded string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Decoded data | M | |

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
`Encodes data into a Base64 string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | byte[] | Data to encode | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| String | Base64 encoded string | M | |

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
`Decodes a Base64 string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| encoded | String | Base64 encoded string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Decoded data | M | |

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
`Generates a SHA-256 hash for the data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| message | String | Message string to hash | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated SHA-256 hash | M | |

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
`Generates a SHA-256 hash for the data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | byte[] | Data to hash | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated SHA-256 hash | M | |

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
`Generates a SHA-512 hash for the data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| message | String | Message string to hash | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated SHA-512 hash | M | |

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
`Generates an HMAC (HmacSHA256) value.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| key | byte[] | HMAC key | M | |
| data | byte[] | Data to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated HMAC value | M | |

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
`Generates a hash with the given digest algorithm.`

Uses the crypto SDK `DigestUtils.getDigest`. `DigestType` is `org.omnione.did.crypto.enums.DigestType`. Throws `CommonSdkException` (`HASH_GENERATION_FAILED`) if `data` or `digestType` is null.

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | byte[] | Data to hash | M | |
| digestType | DigestType | Hash algorithm (`SHA256`, `SHA384`, `SHA512`) | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated hash | M | |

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
`Generates a SHA-512 hash for the data.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| data | byte[] | Data to hash | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| byte[] | Generated SHA-512 hash (64 bytes) | M | |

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
`Parses a VC Schema JSON string into a VcSchema object.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcSchemaJson | String | VC Schema JSON string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VcSchema | Parsed VcSchema object | M | |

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
`Sets issuer information in the VC issuance parameters.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC issuance parameters | M | |
| issuerDid | String | Issuer DID | M | |
| issuerName | String | Issuer name | M | |
| certVcRef | String | Certificate VC reference URL | M | |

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
`Sets the VC Schema in the VC issuance parameters.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC issuance parameters | M | |
| vcSchemaJson | String | VC Schema JSON string | M | |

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
`Sets claim information in the VC issuance parameters.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC issuance parameters | M | |
| claimInfoMap | HashMap&lt;String, ClaimInfo&gt; | Claim information map | M | |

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
`Sets VC types in the VC issuance parameters.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC issuance parameters | M | |
| vcTypeList | List&lt;VcType&gt; | VC type list | M | |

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
`Sets Evidence information in the VC issuance parameters.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC issuance parameters | M | |
| evidence | DocumentVerificationEvidence | Document verification evidence object | M | |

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
`Generates a Verifiable Credential (VC) with the input parameters.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| issueVcParam | IssueVcParam | VC issuance parameters | M | |
| did | String | Holder DID | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VerifiableCredential | Generated VC object | M | |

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
`Generates VC metadata.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vc | VerifiableCredential | Target VC for metadata generation | M | |
| certVcRef | String | Certificate VC reference URL | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VcMeta | Generated VC metadata | M | |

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
`Extracts the original message for VC signing.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| tasDidDoc | DidDocument | TAS DID Document | M | |
| verifiableCredential | VerifiableCredential | VC to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| List&lt;SignatureVcParams&gt; | Signature parameters list | M | |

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
`Sets the generated Proof (signature) in the VC.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| verifiableCredential | VerifiableCredential | VC to set Proof on | M | |
| signatureParamsList | List&lt;SignatureVcParams&gt; | Signature parameters list (including signature value) | M | |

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
`Parses a VC metadata JSON string.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcMetaJson | String | VC metadata JSON string | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VcMeta | Parsed VcMeta object | M | |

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
`Validates the structural validity of the VC.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| verifiableCredential | VerifiableCredential | VC to validate | M | |

### Output Parameters
n/a (Throws exception if invalid)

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
`Verifies the signature and validity of the VC.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| verifiableCredential | VerifiableCredential | VC to verify | M | |
| didDocument | DidDocument | Issuer's DID Document | M | |
| isRevocationCheck | boolean | Whether to check revocation | M | |

### Output Parameters
n/a (Throws exception if verification fails)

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
`Signs the VC and returns it.`

### Input Parameters
| Parameter | Type | Description | M/O | Note |
|---|---|---|---|---|
| vcManager | VcManager | VC manager | M | |
| walletManager | WalletManagerInterface | Wallet manager (provides signing function) | M | |
| issuerDidDoc | DidDocument | Issuer DID Document | M | |
| keyId | String | Key ID to sign with | M | |
| vc | VerifiableCredential | VC to sign | M | |

### Output Parameters
| Type | Description | M/O | Note |
|---|---|---|---|
| VerifiableCredential | Signed VC | M | |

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
`Custom exception class for dealing with OpenDID-related errors. It encapsulates an ErrorCode to provide detailed error information.`

<br>

## 5.2 HttpClientException

### Class Name
`HttpClientException`

### Class Description
`Exception class occurring during HTTP communication.`

<br>

## 5.3 ErrorCode

### Enum Name
`ErrorCode`

### Enum Description
`Enumeration of error codes used in the DID Verifier system.`

### Enum Values
`Refer to the source code or separate documentation for detailed error codes.`

<br>

## 5.4 ErrorResponse

### Class Name
`ErrorResponse`

### Class Description
`Error Response Object.`

<br>

# 6. Reference Classes


