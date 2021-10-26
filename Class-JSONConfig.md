<a name="jsonconfig"></a>
Full name:     **\SKien\Config\JSONConfig**    
Parent class:    **[\SKien\Config\AbstractConfig](./Class-AbstractConfig)**  

---

### Class for config component getting data from JSON file.



#### TODO
todoitem1
todoitem2






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |The constructor expects an valid filename/path to the JSON file.|
| [getArray](#getarray) |Get the array specified by path.|
| [getBool](#getbool) |Get the boolean value specified by path.|
| [getConfig](#getconfig) |Returns the internal array.|
| [getDate](#getdate) |Get the date value specified by path.|
| [getDateTime](#getdatetime) |Get the date and time value specified by path as unix timestamp.|
| [getFloat](#getfloat) |Get the float value specified by path.|
| [getInt](#getint) |Get the integer value specified by path.|
| [getString](#getstring) |Get the string value specified by path.|
| [getValue](#getvalue) |Get the value specified by path.|
| [mergeWith](#mergewith) |Merge this instance with values from onather config.|
| [setDateFormat](#setdateformat) |Set the format for date parameters.|
| [setDateTimeFormat](#setdatetimeformat) |Set the format for datetime parameters.|
| [setPathSeparator](#setpathseparator) |Set the separator character.|

## Methods

### __construct
The constructor expects an valid filename/path to the JSON file.
#### TODO
todoitem1
todoitem2



```php
public JSONConfig::__construct(string $strConfigFile)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strConfigFile` | **string**  |  |


[[go to top]](#jsonconfig)

---


## Inherited methods

### getArray
Get the array specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getArray(string $strPath, array $aDefault = []) : array

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `aDefault` | **array**  |  |

**Return Type:** *array*



[[go to top]](#jsonconfig)

---
### getBool
Get the boolean value specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getBool(string $strPath, bool $bDefault = false) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `bDefault` | **bool**  |  |

**Return Type:** *bool*



[[go to top]](#jsonconfig)

---
### getConfig
Returns the internal array.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getConfig() : array

```



**Return Type:** *array*



[[go to top]](#jsonconfig)

---
### getDate
Get the date value specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getDate(string $strPath, int $default) : int

```
If the config file contains an integer, it is seen as unix timestamp.
If the config file contains the date as string, it is parsed with the internal
date format set by `setDateFormat()` (default: 'Y-m-d')

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `default` | **int**  | default value (unix timestamp) |

**Return Type:** *int*

date as unix timestamp

[[go to top]](#jsonconfig)

---
### getDateTime
Get the date and time value specified by path as unix timestamp.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getDateTime(string $strPath, int $default) : int

```
If the config file contains an integer, it is seen as unix timestamp.
If the config file contains the date-time as string, it is parsed with the internal
date format set by `setDateTimeFormat()` (default: 'Y-m-d H:i')

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `default` | **int**  | default value (unix timestamp) |

**Return Type:** *int*

unix timestamp

[[go to top]](#jsonconfig)

---
### getFloat
Get the float value specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getFloat(string $strPath, float $fltDefault = 0.0) : float

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `fltDefault` | **float**  |  |

**Return Type:** *float*



[[go to top]](#jsonconfig)

---
### getInt
Get the integer value specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getInt(string $strPath, int $iDefault) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `iDefault` | **int**  |  |

**Return Type:** *int*



[[go to top]](#jsonconfig)

---
### getString
Get the string value specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getString(string $strPath, string $strDefault = '') : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |
| `strDefault` | **string**  |  |

**Return Type:** *string*



[[go to top]](#jsonconfig)

---
### getValue
Get the value specified by path.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::getValue(string $strPath, mixed $default = null) : mixed

```
The path addresses a value within the configuration, which can be nested at
any depth (depending on the file format).
The individual levels are specified separated by a separator (default is '.').
The separator can be changed with `setPathSeparator ()`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  | the path to the value. |
| `default` | **mixed**  | a default value that is returned if entry doesn't exist |

**Return Type:** *mixed*



**See Also:**
- [\SKien\Config\setPathSeparator()](Class-setPathSeparator())

[[go to top]](#jsonconfig)

---
### mergeWith
Merge this instance with values from onather config.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::mergeWith(\SKien\Config\AbstractConfig $oMerge) : void

```
Note that the elemenst of the config to merge with has allways higher priority than
the elements of this instance. <br/>
If both config contains elements with the same key, the value of this instance will be
replaced with the value of the config we merge with. <br/>
<b>So keep allways the order in wich you merge several configs together in mind.</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oMerge` | **\SKien\Config\AbstractConfig**  |  |


[[go to top]](#jsonconfig)

---
### setDateFormat
Set the format for date parameters.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::setDateFormat(string $strFormat) : void

```
See the formatting options DateTime::createFromFormat.
In most cases, the same letters as for the date() can be used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormat` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://www.php.net/manual/en/datetime.createfromformat.php">https://www.php.net/manual/en/datetime.createfromformat.php</a> 

[[go to top]](#jsonconfig)

---
### setDateTimeFormat
Set the format for datetime parameters.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::setDateTimeFormat(string $strFormat) : void

```
See the formatting options DateTime::createFromFormat.
In most cases, the same letters as for the date() can be used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormat` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://www.php.net/manual/en/datetime.createfromformat.php">https://www.php.net/manual/en/datetime.createfromformat.php</a> 

[[go to top]](#jsonconfig)

---
### setPathSeparator
Set the separator character.
#### TODO
todoitem1
todoitem2



```php
public AbstractConfig::setPathSeparator(string $strSeparator) : void

```
Default the '.' is used as separator.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSeparator` | **string**  |  |


[[go to top]](#jsonconfig)

---

