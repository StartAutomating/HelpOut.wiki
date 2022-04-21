
Save-MarkdownHelp
-----------------
### Synopsis
Saves a Module's Markdown Help

---

Get markdown help for each command in a module and saves it to the appropriate location.

---
### Related:
* [Get-MarkdownHelp](Get-MarkdownHelp)
---
### Examples:
#### EXAMPLE 1
```PowerShell
Save-MarkdownHelp -Module HelpOut
```

---
### Parameters:
#### **Module**

The name of one or more modules.



|Type            |Requried|Postion|PipelineInput        |
|----------------|--------|-------|---------------------|
|```[String[]]```|false   |named  |true (ByPropertyName)|
---
#### **OutputPath**

The output path.  
If not provided, will be assumed to be the "docs" folder of a given module (unless -Wiki is specified)



|Type          |Requried|Postion|PipelineInput        |
|--------------|--------|-------|---------------------|
|```[String]```|false   |named  |true (ByPropertyName)|
---
#### **Wiki**

If set, will interlink documentation as if it were a wiki.  Implied when -OutputPath contains 'wiki'.
If provided without -OutputPath, will assume that a wiki resides in a sibling directory of the module.



|Type          |Requried|Postion|PipelineInput        |
|--------------|--------|-------|---------------------|
|```[Switch]```|false   |named  |true (ByPropertyName)|
---
### Syntax:
```PowerShell

```
```PowerShell
Save-MarkdownHelp [-Module <String[]>] [-OutputPath <String>] [-Wiki] [<CommonParameters>]
```
```PowerShell

```
```PowerShell

```
```PowerShell

```
```PowerShell

```


