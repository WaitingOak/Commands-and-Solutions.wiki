# Capture Results
`$result = foreach ($user in $MyListOfUserSamAccountNames) {`

`Get-ADUser -Filter "samaccountname -eq '$user' -and enabled -eq '$False'" -Properties displayname, emailaddress, LastLogonDate |
Select-Object samaccountname, displayname, emailaddress, LastLogonDate`

`}`
# Sort Results
`$result | Sort-Object -Property LastLogonDate`

# Filter Results
`Get-ADUser -filter * -Properties "LastLogonDate" | select name, LastLogonDate`