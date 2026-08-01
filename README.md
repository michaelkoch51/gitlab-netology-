Отчёт по домашнему заданию «Основы Git»

Выполненные задачи
Задание 1. Работа с несколькими удалёнными репозиториями (GitHub и GitLab)
Локальный репозиторий настроен для работы сразу с двумя площадками:

origin — GitHub (https://github.com/michaelkoch51/devops-netology.git)
gitlab — GitLab (https://gitlab.com/mikoch51/devops-netology.git)
Ветка main была успешно отправлена в оба репозитория командой git push -u gitlab main.
Проверка настройки remote подтверждается выводом команды git remote -v.

Задание 2. Работа с тегами
Созданы и запушены теги для маркировки версий:

Лёгковесный тег v0.0 — для быстрой отметки состояния кода.
Аннотированный тег v0.1 с сообщением (-m "Release version 0.1") — для формальной версии релиза.
Оба тега установлены на коммите 5c1e2cf и видны в интерфейсе GitLab во вкладке Tags.
Задание 3. Работа с ветками и историей коммитов
Для демонстрации ветвления от старого состояния:

Выполнен переход на коммит cbbeedc («Prepare to delete and move») через git checkout cbbeedc.
На базе этого коммита создана новая ветка fix (git switch -c fix). Это гарантирует, что ветка не наследует последние изменения main, а начинается именно с указанного состояния.
Ветка fix отправлена в GitHub (git push -u origin fix), так как по условию задания ветка с исправлениями должна находиться в основном репозитории проекта.
В ветке fix был изменён файл README.md: добавлена строка Fix branch created from old commit cbbeedc. для подтверждения, что изменения относятся именно к этой ветке. Правка закоммичена и запушена.
Граф истории (git log --oneline --graph --all) подтверждает корректную структуру: ветка fix ответвляется от коммита cbbeedc, а теги v0.0 и v0.1 находятся на ветке main.

Задание 4. Работа с Git в IDE
Git используется преимущественно через консоль (macOS Terminal), что полностью соответствует требованиям по освоению CLI-интерфейса.

Bitbucket (задание со звёздочкой)
Не выполнялось. В условии задания указано, что из‑за сложностей доступа к Bitbucket достаточно использовать GitHub и GitLab.


Скриншот вкладки Tags в GitLab	GitLab → проект devops-netology → вкладка Tags	Подтверждает, что теги v0.0 и v0.1 созданы и запушены.
Скриншот ветки fix в GitHub	GitHub → репозиторий → вкладка Branches → выбрать ветку fix	Подтверждает существование ветки в удалённом репозитории.
Скриншот README.md в ветке fix	GitHub → открыть README.md, убедиться, что выбрана ветка fix, сделать скриншот текста	Доказывает, что правка была сделана именно в этой ветке, а не в main.
Скриншот графа истории (Network Graph) в GitHub	GitHub → репозиторий → Insights → Network	Визуально показывает, что ветка fix начинается от старого коммита, а не от main.
Вывод команды git log --oneline --graph --all	Скопировать из терминала (ты уже присылал этот вывод)	Текстовое подтверждение структуры истории коммитов.
Вывод git remote -v	Выполнить в терминале git remote -v и скопировать результат	Подтверждает наличие двух remote: origin и gitlab.
Файл .gitignore	В корне проекта	Показывает, что Terraform‑файлы намеренно исключены из Git (это правильно).
Файлы проекта (вроде terraform/*.tf и т. п.) не прикладывай к отчёту: они не должны быть в Git из‑за правил .gitignore. Для задания по Git важны только метаданные (теги, ветки, граф истории, remote), а не содержимое Terraform.
Вывод git remote -v (скопируй и вставь как текст)
text
origin	https://github.com/michaelkoch51/devops-netology.git (fetch)
origin	https://github.com/michaelkoch51/devops-netology.git (push)
gitlab	https://gitlab.com/mikoch51/devops-netology.git (fetch)
gitlab	https://gitlab.com/mikoch51/devops-netology.git (push)
Вывод git log --oneline --graph --all (уже готов)
text
* e5d7914 (HEAD -> fix, origin/fix) Add note in fix branch
| * 5c1e2cf (tag: v0.1, tag: v0.0, origin/main, gitlab/main, main) Update gitignore for Terraform
| * 764dc7d Moved and deleted
|/  
* cbbeedc Prepare to delete and move
* 83e8179 Added gitignore
* cdef099 First commit
* e64fd5a Initial commit
Ссылки на репозитории (обязательно укажи в поле сдачи)
GitHub: https://github.com/michaelkoch51/devops-netology
GitLab: https://gitlab.com/mikoch51/devops-netology
