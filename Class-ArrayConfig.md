<a name="arrayconfig"></a>
Full name:     **\SKien\Config\ArrayConfig**    

---

**Class for config component getting data directly from Array.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |The array containing comnfiguartion data can directly be passed to the constructor.|
| [addConfig](#addconfig) |Add additional data to the current config.|
| [setValue](#setvalue) |Add new value to the config.|

## Methods

### __construct
The array containing comnfiguartion data can directly be passed to the constructor.

```php
public ArrayConfig::__construct(array $aConfig = [])
```
Addition data can be passed with the addValue() and addConfig() methods.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aConfig` | **array** |  |


[[go to top]](#arrayconfig)

---
### addConfig
Add additional data to the current config.

```php
public ArrayConfig::addConfig(array $aConfig) : void

```
<b>Note: This method uses the php array_merge() function! </b><br/>
If the additional data contains section(s) the current config at least
contains, the complete section is overwritten! <br/>
If you want to 'realy' merge two configurations, you have to use separate
instances and use the mergeWith() method!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aConfig` | **array** |  |


[[go to top]](#arrayconfig)

---
### setValue
Add new value to the config.

```php
public ArrayConfig::setValue(string $strName, mixed $value) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `value` | **mixed** |  |


[[go to top]](#arrayconfig)

---

