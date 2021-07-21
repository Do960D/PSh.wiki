#вывод на экран и изменение цвета текста на Magenta
Write-Host -ForegroundColor Magenta

#вывод с передачей в пайплайн
Write-Output

#получить развёрнутый коментарий, если он не влезает (...)
-wrap

#Выполняет командлет присоенный в переменную
$Date="Get-date"
&$Date

#Дата последненго входа АД юзера 
Get-Aduser -filter * -Properties * -SearchBase 'OU=Регионы на удаление,OU=Персонал,OU=VP,DC=VP,DC=local' | where name -like 'ФИО' | select lastlogondate

#Смотрим на значение PasswordLastSet
Get-ADUser ‘ov.baranova’ -properties PasswordLastSet | Format-List

#Тест соединения пк в домене
Get-ADComputer -Filter * -Property * |
    Select -Property @{name='computername';expression={$PSItem.dnshostname}} |
        Test-NetConnection 

#Трассировка команды
Trace-Command -Name ParameterBinding -Option All -Expression {Command}

# когда был установлен пароль для User0
Get-LocalUser -Name 'User0' | Select-Object PasswordLastSet 

#Все доменные пк в сети
Get-ADComputer -Filter * -Properties *  |
 	Sort LastLogonDate |
		FT Name, ipv4*, oper*, LastLogonDate -Autosize

# вся информация о локальном пользователе User0
Get-LocalUser -Name ‘User0’ | Select-Object *

#  каталог, в котором расположен исполняемый объект chrome
 ps chrome | ls

#  уровень безопасности
set-executionpolicy ...

# дополнить (-append) запись текста в файл 
Out-File -FilePath $filepath -InputObject $VAR -Append

#запись вывода в файл дополнив уже написанное (-append)
Export-csv -path c:\temp\1.csv -Append  -Encoding UTF8

#импорт данных из файла
Import-CSV "C:\ps\1.csv" 

# список запущенных служб
Get-Service | WHERE {$_.status -eq “Running”} | SELECT displayname

# подсчёт занимаемого места всеми локальными пользователями
gci -force 'C:\Users'-ErrorAction SilentlyContinue | ? { $_ -is [io.directoryinfo] } | % {
>> $len = 0
>> gci -recurse -force $_.fullname -ErrorAction SilentlyContinue | % { $len += $_.length }
>> $_.fullname, '{0:N2} GB' -f ($len / 1Gb)
>> $sum = $sum + $len
>> }
>> "Total size of profiles",'{0:N2} GB' -f ($sum / 1Gb)

#найти и удалить локальный профиль ад пользователя User0
Get-WMIObject -class Win32_UserProfile | where localpath -like '*User0' | Remove-WmiObject

# количество пользователей не активных более 60 дней
>> Get-WMIObject -class Win32_UserProfile | Where {(!$_.Special) -and ($_.ConvertToDateTime($_.LastUseTime) -lt (Get-Date).AddDays(-60))}| Measure-Object

# искать файлы больше определенного размера.
Get-ChildItem -Recurse  -Path 'c:\' -Force |Where-Object {$_.Length -ge 40000000}

#все ПК в сети
$strCategory = "computer"
$objDomain = New-Object System.DirectoryServices.DirectoryEntry
$objSearcher = New-Object System.DirectoryServices.DirectorySearcher
$objSearcher.SearchRoot = $objDomain
$objSearcher.Filter = ("(objectCategory=$strCategory)")
$colProplist = "name"
foreach ($i in $colPropList){$objSearcher.PropertiesToLoad.Add($i)}
$colResults = $objSearcher.FindAll()
foreach ($objResult in $colResults)
    {$objComputer = $objResult.Properties; $objComputer.name}

# Получение всей инфы об адаптере
1)Get-NetAdapter

2)Get-NetAdapter | Select-Object -Property *

3)$nic =Get-Netadapter 
$nic.MacAdress

#вызов экземпляра Powershell на удалённой машине Server0
Enter-PSSession Server0

#посчитать объекты
Measure-Object

#просмотр сертификатов (вставлять построчно)
Set-Location cert:
Get-ChildItem
set-location .\localmachine   
Get-ChildItem 
Set-Location .\root
Get-ChildItem | Sort-Object 

#сброс пароля User
Set-ADAccountPassword User -NewPassword
(ConvertTo-SecureString -AsPlainText -String
"P@ssw0rd1z3" -force)