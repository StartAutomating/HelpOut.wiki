
Measure-Documentation
---------------------
### Synopsis
Determines the percentage of documentation

---

Determines the percentage of documentation in a given script

---
### Examples:
#### EXAMPLE 1
```PowerShell
dir -Filter *.ps1 | Measure-Documentation
```

#### EXAMPLE 2
```PowerShell
Measure-Documentation {
    # This script has some documentation, and then a bunch of code that literally does nothing
    $null = $null # The null equivilancy 
    $null * 500 # x times nothing is still nothing
    $null / 100 # Nothing out of 100             
} | Select-Object -ExpandProperty PercentageDocumented
```

---
### Parameters:
#### **FilePath**

The path to the file



|Type          |Requried|Postion|PipelineInput        |
|--------------|--------|-------|---------------------|
|```[String]```|true    |1      |true (ByPropertyName)|
---
#### **ScriptBlock**

A PowerShell script block



|Type               |Requried|Postion|PipelineInput        |
|-------------------|--------|-------|---------------------|
|```[ScriptBlock]```|true    |named  |true (ByPropertyName)|
---
#### **Name**

The name of the script being measured.



|Type          |Requried|Postion|PipelineInput        |
|--------------|--------|-------|---------------------|
|```[String]```|false   |named  |true (ByPropertyName)|
---
### Syntax:
```PowerShell

```
```PowerShell
Measure-Documentation [-FilePath] <String> [<CommonParameters>]
```
```PowerShell

```
```PowerShell
Measure-Documentation -ScriptBlock <ScriptBlock> [-Name <String>] [<CommonParameters>]
```
```PowerShell

```
```PowerShell

```
```PowerShell

```
```PowerShell

```


