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

# IResult
# IResult
A readonly struct to implement Result


## Definition
```c#
//ReturnValue indicating where exactly method is ended
//It is used to replace Exception StackTrace 
//Every Fail Result a method returns each one should have different Rv
//This is needed in case where returning same Result Error for different if statements. 
//So Dev Team can keep track of where exactly problem come from inside Logs 
//This value should NOT be given to client, it may cause security leaks
public ushort Rv { get; init; } = ushort.MaxValue;

//Result Success Status
public bool IsSuccess => Rv == 0;

//Result Fail Status
public bool IsFailure => !IsSuccess;

//Result Error Code
//It is recommended to use Enum objects
public string ErrorCode { get; init; } = "None";

//An extra Error Array in case where you need to return multiple errors at once
//Example: Validation errors
public string[] Errors { get; init; }

//Indicates the importance of the Error Result
//If it is Success this is set to INFO
public ResultSeverity Severity { get; init; }
```
## Static Methods to create Result 
```c#
public static Result Success();
public static Result Success(string operationName);
public static Result Warn(ushort rv, object errorCode, params string[] errors);
public static Result Error(ushort rv, object errorCode, params string[] errors);
public static Result Fatal(ushort rv, object errorCode, params string[] errors);
```

## Usage 
```c#
var exampleSuccessResult = Result.Success("Auth.Login");
var exampleWarnResult = Result.Warn(1,"Auth.Login","User is deleted");
var exampleErrorResult = Result.Error(2,"ValidationError","Username is too short");
var exampleFatalResult = Result.Fatal(100,"DbInternalError");
```

# IResultData<{T}> and IResultData<{T}>
A readonly struct to implement IResultData<{T}>

## Definition
Inherits from IResult and addition to that implements nullable Data property
```c#
T? Data { get; init; }
```

## Static Methods to create Result 
```c#
public static ResultData<T> Success(T data);
public static ResultData<T> Success(T data,string operationName);
public static ResultData<T> Warn(ushort rv, object errorCode, params string[] errors);
public static ResultData<T> Error(ushort rv, object errorCode, params string[] errors);
public static ResultData<T> Fatal(ushort rv, object errorCode, params string[] errors);
```
## Other Methods in IResultData<{T}>
```c#
//Rv value sometimes can be a security leak so when returning Result from API its better to send it without Rv (Return Value)
public ResultData<T> WithoutRv();

//Converts ResultData<T> to Result if its success T Data will not be in it
public Result ToResult();

//In case where using methods returning Result inside of a method returns Result
//It may be required to multiply the ReturnValue (Rv) from the inner method
public Result ToResult(byte multiplyRv);
```

## Implicit Operators
```c#
public static implicit operator ResultData<T>(T? value);

//You can only convert from Result to IResultData<{T}> when Result status is failed
//In case when Result is success it will thro InvalidOperationException
public static implicit operator ResultData<T>(Result result); 
```

## Usage 
```c#
var exampleSuccessResult = Result.Success("Auth.Login");
var exampleWarnResult = Result.Warn(1,"Auth.Login","User is deleted");
var exampleErrorResult = Result.Error(2,"ValidationError","Username is too short");
var exampleFatalResult = Result.Fatal(100,"DbInternalError");
```