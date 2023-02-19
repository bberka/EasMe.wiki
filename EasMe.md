# Table of Contents
* Abstact
  * IResult
  * IResultData
* Exceptions
* Extensions
* Helpers
  * HttpContextHelper
* Models
  * Result
  * ResultData
* EasAPI
* EasCache
* EasCheck
* EasFile
* EasGenerate
* EasHash
* EasHttp
* EasINI
* EasJWT
* EasMail
* EasQL
* EasReCaptcha
* EasTask
* EasValidate
* EasZip



# EasReCaptcha
Google Captcha Helper for AspNetCore Web projects

You must create your site secret key in Google Captcha website

### Requirements
- Newtonsoft.Json
- System.Net

### Definitions
```c#
public static CaptchaResponseModel Validate(string Secret, string? CaptchaResponse);
```

### CaptchaResponseModel
```c#
public bool Success { get; set; } = false;
public DateTime ChallengeTS { get; set; }
public string ApkPackageName { get; set; }
public string ErrorCodes { get; set; }
```

### Usage
appsettings.json
```json
  "ReCaptcha": {  
    "SiteKey": "YOUR-SITE-KEY",  
    "SecretKey": "YOUR-SECRET-KEY",  
    "Version": "v2"
    }
```

View 
```html
<div class="g-recaptcha" data-sitekey="YOUR-SITE-KEY"></div>		
<script src="https://www.google.com/recaptcha/api.js" async defer></script>
```

Controller
```c#
var CaptchaResponse = HttpContext.Request.Form["g-recaptcha-response"];
string Secret = "your-super-secret-key";       
var Captcha = EasReCaptcha.Validate(Secret, CaptchaResponse);
```

#EasValidate
# EasValidate

```c#
public static bool IsValidEmail(this string str);
public static bool IsValidIPAddress(this string value, out IPAddress? IpAddress);
public static bool IsValidIPAddress(this string IpAddress);
public static bool IsValidFilePath(this string path);
public static bool IsValidMACAddress(this string macAddress);
public static bool IsValidPort(this int port);
public static bool HasSpecialChars(this string yourString, string allowedChars = "");
public static bool IsStrongPassword(this string password, 
                                    string allowedChars, 
                                    byte minLength = 6, 
                                    byte maxLength = 16, 
                                    byte minUpperCaseCount = 1, 
                                    byte minLowerCaseCount = 1, 
                                    byte minNumberCount = 1, 
                                    byte minSpecialCharCount = 1);
public static bool IsUrlImage(this string URL);
public static bool IsUrlVideo(this string URL);
public static bool IsValidURL(this string url);
public static bool IsValidConnectionString(this string yourConn);
public static bool IsCreditCardInfoValid(string cardNo, string expiryDate, string cvv);
```

# EasZip

```c#
//Archives given file paths to destination zip file path
public static void MakeZip(string[] files, string destination);

//Extracts Zip tfrom given file path to extract folder path
//If extract path does not exist it will create directory
public static void UnZip(string sourceZip, string extractFolder);
```

# Exceptions
- AlreadyExistsException
- AlreadyInUseException
- AlreadyLoadedException
- AlreadyUsedException
- ApiFailedToGetResponseException
- ApiSendFailedToDeleteException
- ApiSendFailedToGetException
- ApiSendFailedToPatchException
- ApiSendFailedToPostException
- ApiSendFailedToPutException
- ApiSendFailedToSendException
- CannotConnectException
- EmailAlreadySentException
- EmailIncorrectException
- EmailSendFailedException
- EmptyFileException
- ExpiredException
- FailedToAddException
- FailedToApplyException
- FailedToAuthenticateException
- FailedToCheck
- FailedToConvertException
- FailedToCopyException
- FailedToCreateException
- FailedToDeleteException
- FailedToDeserializeException
- FailedToGetException
- FailedToInitializeException
- FailedToLoadException
- FailedToLogException
- FailedToMoveException
- FailedToParseException
- FailedToReadException
- FailedToReloadException
- FailedToRemoveException
- FailedToSaveException
- FailedToSearchException
- FailedToSendException
- FailedToSerializeException
- FailedToUpdateException
- FailedToValidateException
- FailedToWriteException
- InternalDbException
- InvalidTokenException
- LoggingFailedException
- NoEntryFoundException
- NoOnlineNetworkException
- NotAllowedException
- NotAuthenticatedException
- NotAuthorizedException
- NotAvaliableException
- NotConnectedException
- NotEnabledException
- NotExistException
- NotFoundException
- NotInitializedException
- NotLoadedException
- NotReadyException
- NotSupportedException
- NotValidException
- PasswordIncorrectException
- SqlErrorException
- TooBigValueException
- TooSmallValueException
- UsernameIncorrectException


# HttpContextHelper
Access HttpContext via HttpContextAccessor for AspNetCore Web applications

## Usage
Program.cs
```c#
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHttpContextAccessor();
```
Anywhere in the application

```c#
using EasMe.Helpers;

//Be careful with this when using Async Tasks if not awaited
//Context might be null on those cases since thread will go on and Context can be disposed
//It is recommended to access and save this to a variable before starting an Async task in the background 
//Example: Logging
var context = HttpContextHelper.Current;
```