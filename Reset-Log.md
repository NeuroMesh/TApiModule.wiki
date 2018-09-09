## SYNOPSIS
Internal function used to roll the log files

## SYNTAX

### Set 1
```
Reset-Log [[-fileName] <String>] [[-filesize] <Int64>] [[-logcount] <Int32>]
```

## DESCRIPTION
This function is implemented to ensure the log files to do not grow to fill the disk

## EXAMPLES

## PARAMETERS

### fileName


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: 
Pipeline Input: false
```

### filesize


```yaml
Type: Int64
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 1
Default Value: 
Pipeline Input: false
```

### logcount


```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: 
Pipeline Input: false
```

## OUTPUTS

### System.Object