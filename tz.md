# Общее описание
Реализовать всё, что есть сейчас на gorod-mechty.org в текущем дизайне на БЭМ-стеке.
Если есть желание изменить дизайн — давайте обсуждать отдельно.

## Макеты
https://yadi.sk/d/LpUKArG8j7RbX

## Фирстиль
https://yadi.sk/d/qiZMf0S9j7Rss

## Текущий код (Wordpress)
https://github.com/gorod-mechty/gorod-mechty-wordpress
* в мастере вроде статичная БЭМ-верстка
* в php — тема для WP
* остальные ветки скорее всего бесполезны

# Разделы
## Главная (/)
Вид как сейчас: http://gorod-mechty.org/
Обсудить как хранить данные для страницы.

## О фонде (/fund)
Данные лежат в `content/fund.ru.md`. Обычный .md файл.

Содержимое взять со страниц http://gorod-mechty.org/fund и http://gorod-mechty.org/fund/director, сделать из этого одну страницу.

## Проекты (/projects)
http://gorod-mechty.org/projects
TODO: обсудить как хранить данные о проектах

## Новости (/news)
Данные новостей лежат в `content/news` в файлах `yyyy-mm-dd.ru.md`, каждый файл содержит одну новость и метаданные: `title, date, project-id (optional)` (можно для этого использовать https://github.com/jaydson/marked-metadata, если нет чего-то лучшего).

На странице /news выводится список новостей, отсортированный по убыванию (как сейчас на странице http://gorod-mechty.org/novosti). Дата должна выводиться в формате «12 мая 2013», текст «Новость проекта» не нужен.

На странице `/news/yyyy-mm-dd` показывается одна новость, как на текущем сайте:
http://gorod-mechty.org/novosti/v-detskom-parke-simferopolya-volontery-vysadili-neskolko-desyatkov-dekorativnyx-kustarnikov

## Сотрудничество (/partners)
Данные лежат в `content/partners.ru.md`. Обычный .md файл. Если будет жать — позже переделаем на json формат для описания партнёров.

http://gorod-mechty.org/partners

## Деньги (/cashflow)
http://gorod-mechty.org/money
TODO: обсудить как хранить данные о деньгах и как показывать, сейчас не нравится вид таблицы

## Контакты (/contacts)
Данные лежат в `content/contacts.ru.md`. Обычный .md файл (или лучше сделать bemjson?)
Содержимое взять со страницы http://gorod-mechty.org/contacts

Для первой версии можно сделать без формы отправки email. Потом поискать сервис для отправки email, чтобы вставить от него форму.