<a name="nullconfig"></a>
Full name:     **\SKien\Config\NullConfig**    

---

**Class for empty config.**

All calls to getXXX() allways returns the passed default value.
This class can be used as default instance for any module that uses
an Configuration imlementing the ConfigInterface.






## Overview
| Method | Description |
|:---  |:---         |
| [getValue](#getvalue) |Allways retun the specified default value.|

## Methods

### getValue
Allways retun the specified default value.

```php
public NullConfig::getValue(string $strPath, mixed $default = null) : mixed

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **mixed** |  |

**Return Type:** *mixed*



[[go to top]](#nullconfig)

---

