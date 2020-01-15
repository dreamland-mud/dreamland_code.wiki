* Открыть Powershell от имени Администратора и выполнить команду:  
`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`  
Перезагрузить компьютер.  
* Скачать WSL Ubuntu 18.04 по адресу: https://aka.ms/wsl-ubuntu-1804. Лучше указать папку и имя сделать короче.  
(У меня это C:\Ubuntu18.04onWindows.appx )  
* Установить скачанную программу, открыв Powershell от имени Администратора и выполнив: Add-AppxPackage C:\Ubuntu18.04onWindows.appx  
* Запустить Ubuntu 18.04 LTS из меню Пуск.  
Задать имя пользователя и пароль.  
* Подготовка окружения в Ubuntu, последовательно запустить:  
`sudo apt-get update`  
`sudo apt-get install -y g++ gcc make automake libtool bison flex gdb telnet db-util libfl-dev bzip2`  
`sudo apt-get install -y libcrypto++-dev libjsoncpp-dev libdb5.3-dev libdb5.3++ libdb5.3++-dev zlib1g-dev libssl-dev`  
* Выполнить секцию "Сборка из исходников" основного ридми.
* Скачать последнюю версию Visual Studio Code тут https://code.visualstudio.com/updates у меня версия System.
* Запустить Visual Studio Code.
* Согласиться с предложением установить расширение "The Remote - WSL" 
* Нажать на кнопку "Open a remote window" в нижнем левом углу.
* Выбрать Remote-WSL: New Window using Distro...
* Выбрать Ubuntu-18.04 (default distro)
* Открыть меню File и выбрать Open Folder...
* Ввести путь до папки с кодом, в нашем случае /home/dreamland/dreamland_code/
* Установить все рекомендуемые расширения.
