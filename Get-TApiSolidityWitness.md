## SYNOPSIS
Gets the current list of solidity witnesses

## SYNTAX

### Set 1
```
Get-TApiSolidityWitness [<CommonParameters>]
```

## DESCRIPTION
Gets all of the current solidity witnesses on the tron network

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>$sw = Get-TApiSolidityWitness
```

Gets a list of the full witnesses and returns them as an object

## PARAMETERS

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

### [System.Object] PSCustomObject