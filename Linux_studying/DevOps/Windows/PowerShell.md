
```
Get-ADUser Oleg33
```
получить информацию о юзере с ником Oleg33
если пользователя не существует, выйдет ошибка

```
Remove-ADUser Mike
```
удаляем юзера






```
Get-ADUser -Filter *
```
выводим всех юзеров в системе. так же там будут системные объекты, guest, administator


```
Get-ADGroup -Filter *
```
так же как с юзерами, выводим все группы. Мусора в выводе так же много


```
Get-ADUser -Filter * | select name
```
короткий вывод, только имена юзеров


```
Get-ADGroupMember "teachers group"
```
выводим участников группы учителя вместе с информацией о их юзерах


```
Get-ADPrincipalGroupMembership oleg
```
выводим все группы, в которых состоит этот пользователь


```
Enable-ADAccount Andrew

Disable-ADAccount Andrew
```
включает/выключает аккаунт. Если сотрудник уволился проще отключить его аккаунт

```
Add-ADGroupMember -Identity Teachers_Group -Member Andrew

Remove-ADGroupMember -Identity Students_Group -Member Andrew
```


```
Get-ADUser Olivia | move-adobject -TargetPath "OU=Teachers ..."
```
небольшой пайплан, который берет данные о юзере Оливия и второй командой сразу переносит ее в другой OU


# небольшие скрипты, автоматизация

создаем текстовый файл
```


cd ~/Desktop
notepad test.pr1
```

содержмое блокнота
```
$users = @("Aboba", "Biba", "Boba")

foreach ($user in $users) {
		New-ADUser `
			-Name $user `
			-SamAccountName $User `
			-AccountPassword ( ConvertTo-SecureString "77WE132ss" -AsPlainText -Force) `
			-Enabled $true `
			
		Write-Host "User -" $user "succesfully created"
}

```

```
запускаем сам файл
./test.pr1
```
создали массив с именами пользователей. Циклом создали юзеров с именами в этом массиве.

-SamAccountName задаем логин для авторизации

-AccountPassword (ConvertTo-SecureString -AsPlainText -Force)

AD требует пароль в виде объекта SecureString, поэтому конвертируем строку, где мы ввели пароль.

AsPlainText мы подтверждаем что отправяем пароль в таком виде, обычнм текстом

 -Force "да, я уверен в том что делаю. Выполняй команду"

-Enabled $true