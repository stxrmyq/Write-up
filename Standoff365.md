Standoff 365 Write-up

web-1-1 Удаленное выполнение кода (RCE) на узле library.edu.stf

1. Подготовить php-shell.php.png
2. Включить прослушиватель в netcat
3. [CVE-2023-2068 poc](https://wpscan.com/vulnerability/58f72953-56d2-4d86-a49b-311b5fc58056/)
4. Поймать загрузку в интерсепторе в бюрпе и отправить в репитор.
5. Изменить формат файла и добавить поддерживаемые форматы при загрузке
<img width="764" height="222" alt="image" src="https://github.com/user-attachments/assets/87c6d4d8-f57b-411d-96cc-96f868324388" />

6. В библиотеке найти свой файл и перейти по нему.
7. Получаем шелл в nc
8. Вводим /home/rceflag
