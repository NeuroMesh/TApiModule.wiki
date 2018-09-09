```powershell
#Install TApi from NuGet
Install-module TApi

#Import TApi
Import-Module TApi

#Configure Tapi with your private key and wallet
Set-TApiSettings

#Modify the current settings store
Set-TApiSettings -privateKey ASDFGHJKL12345678ZXCVBNM -tronscanApiUri 'https://YourLocalInstance:9000/api'

#Permanently delete the encrypted private key from the TApi settings store
Set-TApiSettings -clear

#List the current settings from the TApi settings store
Get-TApiSettings

#Get a list of all the current full nodes an output the url, total votes received and how many blocks they have missed
$obj = Get-TApiFullWitness
$obj | Select-Object -Property url, voteCount, totalMissed

#Get a list of all the exchanges currently trading TRX, trade pair, rank, url, current price, and volume then display it in a spreadsheet for further sorting, searching and exporting.  You can export by selecting the values you desire, pressing Crtl+C then pasting it in to Excel or Google Sheets.
Get-TApiExchanges | Out-GridView

#Or export directly to a csv file for direct editing
Get-TApiExchanges | Export-Csv -Path C:\TApi\Exchanges.csv -NoTypeInformation

#Perform a dry run, sending to one address.  As long as -Broadcast is set to $false, it will not #send.  Set it to $true to perform the send once you are happy with the results.  If you omit the -ownerAddr and -privateKey parameters it will used the saved settings from the settings store. You can specify these parameters to perform a once off override of the saved settings
New-TApiTransferAsset -toAddr TGzV4L1NffXTd2NqXF7iWfsMbAJcD1qApU -assetName TERC -amount 500 -broadcast $false

#Send TRX to one address, overriding stored settings
New-TApiTransferAsset -toAddr TGzV4L1NffXTd2NqXF7iWfsMbAJcD1qApU -amount 500 -ownerAddr TNNm3pYGStWEzcgKdSNfZ8cBdDB9cnkQZ9 -privateKey ASDFGHJKL234567890-OIUYTREW

#Get a list of all of the transactions in the latest block and open in a spreadsheet for further analysis. Selecting objects via Ctrl/Shift clicking then clicking OK returns the selected values as an array for further processing
$lb = Get-TApiLatestBlock
$lt = Get-TApiTransfer -block $lb.number
$st = $lt.data | Out-GridView -Title 'Transfers in last block' -PassThru

#Get all voters from last round and perform an action such as send them rewards.  By default transactions are logged in ‘$env:LOCALAPPDATA\neuromesh\tapi\transactions.csv’.
$myVotes = Get-TApiVoters -address TMEQ4hu7DtLTHPn6qPsYktk1QGdTbAyTEK -start 0
Foreach($obj in $myVotes.data)
{
  $amount = $obj.votes #Some math in here to calculate the drop to send
  New-TApiTransferAsset -toAddr $obj.voterAddress -amount $amount -assetName TERC
}

```
