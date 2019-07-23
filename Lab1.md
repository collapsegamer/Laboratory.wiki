# Сборка ядра на CentOS (Шпаргалка).

1. Подключить репозиторий

`rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-4.el7.elrepo.noarch.rpm`

2. Установка дополнительных пакетов

`yum install rpm-build ncurses ncurses-devel yum-utils rpmdevtools`

3. Создадим структуру каталогов для создание .rpm пакетов

`rpmdev-setuptree`

4. Загрузим исходники ядра

`yumdownloader --source kernel`

5. Установим наш .plus.src.rpm

`rpm -Uvh kernel-3.10.0-957.21.3.el7.centos.plus.src.rpm`

6. Подготовим дерево исходников

`cd ~/rpmbuild/SPECS`
`rpmbuild -bp --target=`uname -m` kernel.spec`

-bp означает выполнить до стадии %prep. Подготовка к сборке.

При подготовки к сборке может выйти следующая ошибка:

`Платформы для сборки: x86_64`

`Сборка для платформы x86_64`

`ошибка: Неудовлетворенные зависимости сборки:`

           net-tools нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           bc нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           xmlto нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           asciidoc нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           hmaccalc нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           python-devel нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           newt-devel нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64
           perl(ExtUtils::Embed) нужен для kernel-3.10.0-957.21.3.el7.centos.plus.x86_64

Это означает что в системе нет данных пакетов и их нужно до установить либо командой yum install, либо командой yum-
builddep

Пример: 

`yum-builddep kernel-3.10.0-957.21.3.el7.centos.plus.src.rpm `

7. Далее скопируем существующий конфиг ядра и приведем к виду .config

`cp /boot/config-3.10.0-957.21.3.el7.x86_64 /root/rpmbuild/BUILD/kernel-3.10.0-957.21.3.el7/linux-3.10.0-957.21.3.el7.centos.plus.x86_64`
`mv .config .config.old1 && mv config-3.10.0-957.21.3.el7.x86_64 .config`

8. Далее выполните следующую команду

`make oldconfig`

9. Перейдем в каталог SPECS и откроем файл kernel.spec и отредактируйте строку # %%define buildid .local например так # %%define buildid My_kernel

10. Начинаем сборку пакетов

`rpmbuild -bb --target=`uname -m` kernel.spec`

11. Установка собранного ядра

`rpm -ivh kernel-3.10.0-957.21.3.el7.centos.plus.x86_64.rpm`

## Примечание

При получении данного предупреждения:

`предупреждение: пользователь mockbuild не существует - используется root`

`предупреждение: группа mockbuild не существует - используется root`

Его можно игнорировать, но сборка пакетов из под рута не лучшая практика. 

### Полезные ссылки:

**https://fedoraproject.org/wiki/Building_a_custom_kernel/ru** (Более подробная описана здесь)

**https://www.ibm.com/developerworks/ru/library/l-linux_kernel_77/index.html**

**https://www.kernel.org/**

**https://www.redhat.com/archives/fedora-list/2009-July/msg02308.html**

**https://www.youtube.com/watch?v=tFiY_MYnaoc**

* **Documentation** — документация (в текстовом формате разметки asciidoc)
* **include** — заголовочные файлы для разработчиков модулей ядра
* **kernel** — непосредственно ядро
* **fs** — файловые системы
* **net** — поддержка сети (включая беспроводные сети)
* **security** — средства защиты ядра (например, SELinux)
* **crypto** — криптосистема
* **lib** — различные библиотеки, общие для всех компонентов ядра
* **arch** — поддержка микропроцессоров (архитектурно-зависимый код, для каждой архитектуры компилируется только соотвествующая часть кода)
* **drivers** — драйвера устройств
* **sound** — драйвера звуковых карт
* **firmware** — для работы многих устройств недостаточно иметь только драйвер в операционной системе — требуется специализированный объектный код (прошивка), который загружается непосредственно в устройство и взаимодействует с драйвером в операционной системе