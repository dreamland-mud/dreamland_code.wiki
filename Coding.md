# Разработка и администрирование проекта

<img src="https://raw.githubusercontent.com/wiki/dreamland-mud/dreamland_code/images/code02.png" height="400">

Код Мира Мечты, а также его конфигурация, веб-клиент, сайт и другое — проекты с открытым исходным кодом. Полный список проектов есть на странице организации [DreamLand MUD](https://github.com/dreamland-mud/). Желающие принять участие в разработке могут начать с [доски на Trello](https://trello.com/b/r2gUQ6TY/make-dreamland-great-again), колонка 'Готово к работе'. Или же предложить что-то свое.
Документации по коду не так много, как хотелось бы. В основном это различные how-to и руководства, а не строгое описание кода.

## Документация игровых механик и работа с кодом
* [[Основные игровые команды|Docs:-Commands]]
* [[Время и пульсы|Docs:-Time]]
* [[Уровни заклинаний|Docs:-spell-level]]
* [[Чармисы и приказы|Docs:-Charmed-creatures,-orders,-overcharmed]]
* [[Задержки, оглушение|Docs:-waitstate,-daze,-stun,-weak_stun]]
* [[Тэги, ссылки, форматирование|Docs:-links,-formatting-tags,-colors]]
* [[Тэги и макросы статей справки|Docs:-hedit-macros,-help-formatting]]
* [[Функции и методы вывода сообщений персонажу|Docs:-ACT-format]]
* [[Функции для работы с темнотой|Docs:-Darkness,-isDark,-infravision,-dark-rooms]]

## Администрирование и модерация
* [[FAQ по локальному тестированию|Admin:-Local-testing-FAQ]]
* [[Божественные услуги|Admin:-God-favors]]
* [[Как обновлять карты зон|Admin:-Maps]]
* [[Как добавить новую профессию для крафта|Admin:-new-craft-profession]]
* [[Как запускать глобальные квесты|Admin:-Global-quests]]
* [[Как редактировать описания игроков|Admin:-Player-description-editing]]
* [[Краши мира и критические ситуации|Admin:-Crushes,-critical-failures]]

***

# Инструкции по созданию локального окружения
* [README проекта](https://github.com/dreamland-mud/dreamland_code/blob/master/README.md) содержит инструкцию по сборке и запуску локальной копии
* [Visual Studio Code](https://code.visualstudio.com/) с установленным плагином `C/C++` от `Microsoft` хорошо зарекомендовал себя как редактор кода.
* Подробная [инструкция по запуску VS Code из-под Windows (WSL)](https://github.com/dreamland-mud/dreamland_code/wiki/Coding#%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-%D0%B8-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D0%B2-windows)
* [gitpod.io](https://gitpod.io/) также заслуживает внимания как онлайн-среда разработки

# Goorm Online IDE — позволяет кодить и запускать мир в браузере
* [Cоздание новой учетной записи](#account)
* [Работа с проектом дримленд](#browse)
* [Сборка и запуск своего сервера](#build)
* [Совместная разработка](#collaboration)
* [Песочница](#sandbox)

Корейская компания Goorm бесплатно предоставляет онлайн-среду разработки в облаке и один контейнер для запуска своего кода, с доступом к нему как через браузер, так и по ssh. Помимо основного владельца, к одной и той же среде могут подключаться до 5 разработчиков одновременно, наблюдая за правками друг друга в реальном времени (shared cursor). Для проектов на С++ этой среде, конечно, далеко до полноценных IDE наподобие Visual Studio или Eclipse, но как минимум можно читать и править исходники с подсветкой синтаксиса, искать по всему проекту, быстро открывать нужные файлы, быстро перемещаться внутри файла и так далее. Есть поддержка работы с репозиторием, просмотр и сравнение разных версий, разрешения конфликтов.

Итак, если хочется поковыряться с исходниками и поэкспериментировать, но неохота для этого поднимать виртуальную машину или свой докер-контейнер, можно воспользоваться Goorm IDE. Создать свою учетную запись, скачать код дримленда, собрать его и запустить муд-сервер на стандартных портах 9000 и 9001. Эти же порты можно сделать доступными снаружи, и заходить в мир с помощью любого удобного клиента. 

Вот как выглядит запущенная среда в браузере и окно терминала поверх нее: 

![Goorm IDE with a terminal](https://dreamland.rocks/downloads/goorm01.png)

##  <a name="account">Cоздание новой учетной записи</a>

Вот какие шаги понадобятся для этого:

0. Убедиться, что у вас уже есть учетная запись на гитхабе и создан форк репозитория [dreamland_code](https://github.com/dreamland-mud/dreamland_code) как описано в [инструкции](https://github.com/dreamland-mud/dreamland_code/#git).
1. Создать новый аккаунт на https://goorm.io, перейти на https://ide.goorm.io, кликнуть на Dashboard
2. Там вы увидите сводную инфу по бесплатному аккаунту и кнопку Create a New Container, нажмите на нее.
3. В появившейся форме введите свой логин/пароль на Github, выберите нужный репозиторий из списка, тип контейнера - C/C++, template - C/C++ Console Project:

![Create new container](https://dreamland.rocks/downloads/goorm05.png)

## <a name="browse">Работа с проектом дримленд</a>

С этого момента можно начинать бродить по исходникам. Полезные сочетания горячих клавиш
(их всех можно переопределить по нажатию на меню Goorm IDE -> Properties или Alt+P)

* Иконка Find: поиск внутри файла

![Icons](https://dreamland.rocks/downloads/goorm15.png)

* Иконка Search: поиск по всему проекту с подсветкой результатов и быстрому переходу по клику на результат

![Search query](https://dreamland.rocks/downloads/goorm12.png)
![Search result](https://dreamland.rocks/downloads/goorm11.png)

* Быстрый переход к нужному файлу по имени: Alt+Shift+F

![Navigation](https://dreamland.rocks/downloads/goorm14.png)

## <a name="build">Сборка и запуск своего сервера</a>

По сути необходимо проделать те же шаги, что и на любом другом окружении c операционной системой Ubuntu, как описано в [инструкции](https://github.com/dreamland-mud/dreamland_code/#env): cкачать нужные пакеты, сконфигурировать исходники и скомпилировать их. Для удобства в каталоге admin/goorm лежат несколько скриптов, которые выполнят все эти действия. 

* Кликните на окно терминала и запустите сперва скрипт **init.sh**. Он скачает и установит все необходимые пакеты:

![init.sh](https://dreamland.rocks/downloads/goorm06.png)

* Затем запустите подряд **config.sh** и **build.sh**. И отправляйтесь пить чай на час. Именно столько занимает сборка всех исходников на довольно маломощном контейнере, который Goorm предоставляет для бесплатных учетных записей.
С другой стороны, даже если потом менять исходники, пересобирать придется только один-два измененных плагина, а это довольно быстро.

* Для краткости можно запустить все три разом, например:
```bash
cd admin/goorm
./init.sh && ./config.sh && ./build.sh
```
* Запустить сервер дримленд можно с помощью скрипта **run.sh**:

![run.sh](https://dreamland.rocks/downloads/goorm16.png)

* Зайти в мир можно, запустив еще один терминал (меню Window -> New Terminal Window или Alt+Shift+T) и набрав там 
```bash
telnet localhost 9000
```
Кодировка UTF-8, имя персонажа Kadm, пароль KadmKadm.

* Для более удобной работы можно использовать обычный муд-клиент. Нажмите на кнопку Port Forwarding и задайте forwarding для портов 9000 и/или 9001:

![Port Forwarding](https://dreamland.rocks/downloads/goorm13.png)

Теперь можно соединяться с муд-сервером по адресу ```52.78.43.69 53802```.

## <a name="collaboration">Совместная разработка</a>

Можно пригласить других разработчиков в вашу среду, сообщив им краткий URL рядом с кнокой Share:

![Share](https://dreamland.rocks/downloads/goorm17.png)

В правой панели на вкладке Collaboration будет видно всех, кто присоединился, и появится чат:

![Collaboration](https://dreamland.rocks/downloads/goorm18.png)

Также можно приглашать коллег, нажав на вкладку Friends и отправив им приглашение по почте.

# Сборка и работа в Windows

Дримленд собирается только под Ubuntu, однако и под Windows можно достичь вполне комфортной работы с помощью Windows Subsystem for Linux (WSL) и редактора Visual Studio Code. 

## Установка Windows Subsystem for Linux
Для установки WSL можно воспользоваться [официальной инструкцией Microsoft](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Вкратце:

* Открыть Powershell от имени Администратора и выполнить команду:  
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`  
```
* Перезагрузить компьютер.  
* Скачать WSL Ubuntu 18.04 по адресу: https://aka.ms/wsl-ubuntu-1804. Лучше указать папку и имя сделать короче.  
(Например, C:\Ubuntu18.04onWindows.appx )  
* Установить скачанную программу, открыв Powershell от имени Администратора и выполнив: 
```powershell
Add-AppxPackage C:\Ubuntu18.04onWindows.appx  
```
* Запустить Ubuntu 18.04 LTS из меню Пуск.  
* Задать имя пользователя и пароль.  

## Подготовка окружения в Ubuntu

Установить все необходимые пакеты из секции ["Подготовка окружения"](https://github.com/dreamland-mud/dreamland_code/blob/master/README.md#env) основного README; собрать из исходников и запустить как описано там же.

> **Внимание!** Из-за [баги в WSL](https://github.com/microsoft/WSL/issues/658) при первой попытке запустить мир он может упасть. Эта бага исчезнет в очередном обновлении Windows 10 в мае 2020, также она исправлена в WSL2. Пока что можно временно обойти багу, удалив феневую базу данных командой `rm /home/dreamland/runtime/var/db/fenia/*`

## Установка Visual Studio Code

* Скачать последнюю версию [Visual Studio Code для Windows](https://code.visualstudio.com/updates), версия System.
* Запустить Visual Studio Code.
* Согласиться с предложением установить расширение "The Remote - WSL" 
![](https://dreamland.rocks/img/wsl1.png)

* Нажать на кнопку "Open a remote window" в нижнем левом углу.
* Выбрать Remote-WSL: New Window using Distro...
![](https://dreamland.rocks/img/wsl2.png)

* Выбрать Ubuntu-18.04 (default distro)
![](https://dreamland.rocks/img/wsl3.png)

* Открыть меню File и выбрать Open Folder...
![](https://dreamland.rocks/img/wsl4.png)

* Ввести путь до папки с кодом, в нашем случае /home/dreamland/dreamland_code/
* Установить все рекомендуемые расширения.
![](https://dreamland.rocks/img/wsl5.png)
