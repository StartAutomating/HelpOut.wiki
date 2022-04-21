
Save-MAML
---------
Saves a Module's MAML
---

Generates a Module's MAML file, and then saves it to the appropriate location.

---
### Related:
* ConvertTo-MAML
---
### Examples:
#### -------------------------- EXAMPLE 1 -------------------------
```PowerShell
Save-Maml -Module HelpOut
```













#### -------------------------- EXAMPLE 2 -------------------------
```PowerShell
Save-Maml -Module HelpOut -WhatIf
```













#### -------------------------- EXAMPLE 3 -------------------------
```PowerShell
Save-Maml -Module HelpOut -PassThru
```













---
### Parameters:
#### **Module**
##### Type: String[]

The name of one or more modules.



#### **Compact**
##### Type: SwitchParameter

If set, the generated MAML will be compact (no extra whitespace or indentation).  If not set, the MAML will be indented.



#### **Culture**
##### Type: CultureInfo

If provided, will save the MAML to a different directory than the current UI culture.



#### **NoVersion**
##### Type: SwitchParameter

If set, the generate MAML will not contain a version number.  
This slightly reduces the size of the MAML file, and reduces the rate of changes in the MAML file.



#### **PassThru**
##### Type: SwitchParameter

If set, will return the files that were generated.



#### **WhatIf**
##### Type: SwitchParameter

#### **Confirm**
##### Type: SwitchParameter



