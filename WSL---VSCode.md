* 1a. Открыть Powershell от имени Администратора и выполнить команду: Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
* 1b. Перезагрузить компьютер.
* 2. Скачать WSL Ubuntu 18.04 по адресу: https://aka.ms/wsl-ubuntu-1804. Лучше указать папку и имя сделать короче. (У меня это C:\Ubuntu18.04onWindows.appx )
* 3. Установить скачанную программу, открыв Powershell от имени Администратора и выполнив: Add-AppxPackage C:\Ubuntu18.04onWindows.appx
* 4a. Запустить Ubuntu 18.04 LTS из меню Пуск.
* 4b. Задать имя пользователя и пароль.
* 5. Подготовка окружения в Ubuntu, последовательно запустить:
`sudo apt-get update`
`sudo apt-get install -y g++ gcc make automake libtool bison flex gdb telnet db-util libfl-dev bzip2`
`sudo apt-get install -y libcrypto++-dev libjsoncpp-dev libdb5.3-dev libdb5.3++ libdb5.3++-dev zlib1g-dev libssl-dev`
* 6. Выполнить секцию "Сборка из исходников" основного ридми.
* 7. Скачать последнюю версию Visual Studio Code тут https://code.visualstudio.com/updates у меня версия System.
* 8. Запустить Visual Studio Code.
* 9. Согласиться с предложением установить расширение "The Remote - WSL" 
* 10. Нажать на кнопку "Open a remote window" в нижнем левом углу.
* 11. Выбрать Remote-WSL: New Window using Distro...
* 12. Выбрать Ubuntu-18.04 (default distro)
* 13. Открыть меню File и выбрать Open Folder...
* 14. Ввести путь до папки с кодом, в нашем случае /home/dreamland/dreamland_code/
* 15. Установить все рекомендуемые расширения.
