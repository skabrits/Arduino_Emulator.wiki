# Как работать когда master *PROTECTED*
1. Если репозиторий не скачан использовать: `git clone https://github.com/skabrits/Arduino_Emulator.git`
2. Перед началом работы убедиться что версия кода последняя: `git fetch && git pull && git status`
3. Для реализации фичи (решения issue) создать ветку: `git checkout -b branch_name`
4. Убедится что выбрана правильная ветка: `git branch`
5. Периодически не забывать делать коммиты: `git add . && git commit -m "commit message" && git push -u origin branch_name`
6. Можно работать сразу с несколькими ветками параллельно, для этого можно проследовать пункту 3, а для переключения между ветками использовать `git checkout branch_name`
7. После успешного завершения ветки сделать в интерфейсе гитхаба merge request
8. После этого удалить ветку в гитхабе и выполнить: `git fetch --prune`
