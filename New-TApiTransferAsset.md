## SYNOPSIS
Creates a new asset transfer transaction

## SYNTAX

### Set 1
```
New-TApiTransferAsset [[-ownerAddr] <String>] [-toAddr] <String> [[-assetName] <String>] [-amount] <Int32> [-privateKey] <String> [-broadcast] [<CommonParameters>]
```

## DESCRIPTION
Creates and submits new asset transfer transaction and signs it with the public key. If assetName is not provided, trx will be used

## EXAMPLES

### 
-------------------------- EXAMPLE 1 --------------------------
```powershell
PS C:\>New-TApiTransferAsset -ownerAddr TNv9VoBUyzu1fMitzffJpTStT3s2f83vdp -toAddr TNv9VoBUyzu1fMitzffJpTStT3s26Eseop -amount 1000000
```

Sends 1Trx to the supplied address



### 
-------------------------- EXAMPLE 2 --------------------------
```powershell
C:\PS> New-TApiTransferAsset -ownerAddr TNv9VoBUyzu1fMitzffJpTStT3s2f83vdp -toAddr TNv9VoBUyzu1fMitzffJpTStT3s26Eseop -amount 100000
```

To send 0.1 TRX



### 
-------------------------- EXAMPLE 3 --------------------------
```powershell
C:\PS>New-TApiTransferAsset -ownerAddr TNv9VoBUyzu1fMitzffJpTStT3s2f83vdp -toAddr TNv9VoBUyzu1fMitzffJpTStT3s26Eseop -assetName TERC -amount 1
```

To send 1 TERC Token to the supplied address


### 
-------------------------- EXAMPLE 4 --------------------------
```powershell
C:\PS>New-TApiTransferAsset -ownerAddr TNv9VoBUyzu1fMitzffJpTStT3s2f83vdp -toAddr TNv9VoBUyzu1fMitzffJpTStT3s26Eseop -assetName TERC -amount 5000 -broadcast $false
```

To perform a dry run without actually sending anything


## PARAMETERS

### ownerAddr


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 0
Default Value: $ownerAddr
Pipeline Input: false
```

### toAddr


```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: true
Position: 1
Default Value: 
Pipeline Input: false
```

### assetName
This is the type of asset to send.  If not specified, trx will be used

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 2
Default Value: 
Pipeline Input: false
```

### amount
Amount to send. Tokens are sent in a 1=1 ratio wheras TRX is sent in SUN (1000000 SUN = 1 TRX)

```yaml
Type: Int32
Parameter Sets: Set 1
Aliases: 

Required: true
Position: 3
Default Value: 0
Pipeline Input: false
```

### privateKey
The private key should be set in the config.ps1 file located in the script root directory.  You can however override it with this switch

```yaml
Type: String
Parameter Sets: Set 1
Aliases: 

Required: true
Position: 4
Default Value: $privateKey
Pipeline Input: false
```

### broadcast
Set to $false to perform a dry run.  If specified it takes a boolean $true \| $false value. It is set to $true by default

```yaml
Type: Boolean
Parameter Sets: Set 1
Aliases: 

Required: false
Position: 5
Default Value: True
Pipeline Input: false
```

### \<CommonParameters\>
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).
