## SYNOPSIS
Internal function used to flatten objects.

## SYNTAX

### Set 1
```
Invoke-Flatten [[-Objects] <Object[]>] [[-Separator] <String>] [[-Base] <Object>] [[-Depth] <Int32>] [[-Uncut] <Int32>] [[-ToString] <String[]>] [[-path] <String[]>] [<CommonParameters>]
```

## DESCRIPTION
Takes a piped multi-depth object and flattens it to an easily understandable text for output to a log or console. Each property enumerated down the value, is strung together and prefixed as the parent property

## EXAMPLES

## PARAMETERS

### Objects


```yaml
Type: Object[]
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: True (ByValue)
```

### Separator


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: .
Pipeline Input: false
```

### Base


```yaml
Type: Object
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: 1
Accepted Values: 0
                 1
Pipeline Input: false
```

### Depth


```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 3
Default Value: 5
Pipeline Input: false
```

### Uncut


```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 4
Default Value: 1
Pipeline Input: false
```

### ToString


```yaml
Type: String[]
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 5
Default Value: ([String], [DateTime], [TimeSpan], [Version], [Enum])
Pipeline Input: false
```

### path


```yaml
Type: String[]
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 6
Default Value: @()
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## NOTES

Only used by the TApi Module