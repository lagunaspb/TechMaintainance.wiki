TO DO LIST
-Форматирование жесткого диска (если были замечены проблемы с работоспособностью, то проверить викторией 3.5)
-Установка Windows(разбивка на логические разделы)
- IP текущая конфигурация сервера(192.168.1.100) и адрес обслуживаемого компьютера.
Например: 13 пк 192.168.1.13 
               Драйвера
/ Directx
/Visual c++
/Видеодрайвер
/Dotnet4.5
/Java 
/Flashplayer
               Настройки Windows
-Создание 2-ух пользователей : Laguna(используемый) , Admin( Запароленный )
-Команда Netplwiz убрать галочку : требовать ввод  имени и ввод пароля
-Отключить синхронизацию времени с серверами винды
-Установить драйвер для Hp путем подключения к нему через админский компьютер 
-Игры устанавливать в  C:/Games/   
-Steam C:/Games/Steam
                Kravnet
Все необходимые файлы есть на переноске
Запуск редактора реестра
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon]
"Shell"="C:\\Windows\\System\\Navigator\\KNASystem.exe"

[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Winlogon]
"Shell"="C:\\Windows\\System\\Navigator\\KNASystem.exe"

[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\System]
"Shell"="C:\\Windows\\System\\Navigator\\KNASystem.exe"

[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Soft5\KNA\2010]
"SERVER_ADDRESS"="192.168.1.51"
Где  "Shell"="C:\\Windows\\System\\Navigator\\KNASystem.exe" путь к рабочей папке клиентского кравнета 
"SERVER_ADDRESS"="192.168.1.51" айпи админского компбютера
Установка KNAPreinstall.exe  (Start driver boot time) 
Обновить клиентскую часть с Админки , установить всё,чего не хватает
 Shadow Defender 
Пароль  Artur  или Janus 
Исключения
C : \ G a m e s \ W o r l d _ o f _ T a n k s \ W o T L a u n c h e r . e x e                                                                                  C : \ G a m e s \ W o r l d _ o f _ T a n k s \ W o T L a u n c h e r . e x e : *                                                                              C : \ G a m e s \ W o r l d _ o f _ W a r s h i p s \ W o W S L a u n c h e r . e x e                                                                          C : \ G a m e s \ W o r l d _ o f _ W a r s h i p s \ W o W S L a u n c h e r . e x e : *                                                                      C : \ P r o g r a m   F i l e s   ( x 8 6 ) \ G a m e s \ *                                                                                                    C : \ P C : \ P r o g r a m   F i l e s   ( x 8 6 ) \ K r a v N e t \ W A L L P A P E R \ *                                                                            C : \ P r o g r a m D a t a \ *                                                                                                                                C : \ P r o g r a C : \ U s e r s \ N 1 2 \ D o c u m e n t s \ *                                                                                                                C : \ U s C : \ U s e r s \ N 1 2 \ D o w n l o a d s \ *                                                                                                                C : \ U s e r s \ N 1 2 \ D o w n l o a d s \ *                                   
Отключение с перезагрузкой   


