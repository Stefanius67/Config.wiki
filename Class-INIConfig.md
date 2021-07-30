<a name="iniconfig"></a>
Full name:     **\SKien\Config\INIConfig**    

---

**Class for config component getting data from INI file.**

Lines begin with semikolon are ignored as comments.
The begin of a section have to be set in square brackets.
A section is active until next section begins or to the end of file.






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |The constructor expects an valid filename/path to the JSON file.|

## Methods

### __construct
The constructor expects an valid filename/path to the JSON file.

```php
public INIConfig::__construct(string $strConfigFile)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strConfigFile` | **string** |  |


[[go to top]](#iniconfig)

---

