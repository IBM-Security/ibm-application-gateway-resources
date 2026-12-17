# Logging

## Description

The `logging` node defines the configuration entries which are used to manage the various logging capabilities of the IBM Application Gateway.


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** | Specifies the language in which the log messages will be displayed.  The LANG environment variable, if set, will take precedence over this configuration entry.  The following languages are supported:  | Language Code | Language | | ------------- | -------- | | &#x60;cs&#x60;          | Czech | | &#x60;de&#x60;          | German | | &#x60;en&#x60;          | English | | &#x60;es&#x60;          | Spanish | | &#x60;fr&#x60;          | French | | &#x60;hu&#x60;          | Hungarian | | &#x60;it&#x60;          | Italian | | &#x60;ja&#x60;          | Japanese | | &#x60;ko&#x60;          | Korean | | &#x60;pl&#x60;          | Polish | | &#x60;pt&#x60;          | Brazilian Portuguese | | &#x60;ru&#x60;          | Russian | | &#x60;zh_CN&#x60;       | Chinese (Simplified) | | &#x60;zh_TW&#x60;       | Chinese (Traditional) |  | [optional] [default to 'en']
**json_logging** | **bool** | A boolean which indicates whether the logging will be in JSON format or not. If not specified logging will not be in JSON format.  | [optional] [default to False]
**components** | **list[str]** | Specifies an array of auditing components to be enabled.  | [optional] 
**request_log** | [**LoggingRequestLog**](LoggingRequestLog.md) |  | [optional] 
**tracing** | [**list[LoggingTracing]**](LoggingTracing.md) | Specifies an array of trace components to be enabled. Tracing can be used to assist with problem determination in the environment.  | [optional] 
**transaction** | [**LoggingTransaction**](LoggingTransaction.md) |  | [optional] 
**statistics** | [**LoggingStatistics**](LoggingStatistics.md) |  | [optional] 

[[Back to README]](../README.md)



