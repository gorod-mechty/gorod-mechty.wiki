# Общее описание
Реализовать всё, что есть сейчас на gorod-mechty.org в текущем дизайне на БЭМ-стеке.

Дизайн нам сделают новый, так что с вёрсткой сейчас лучше не заморачиваться, делать пока "backend" часть.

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

Содержимое взять со страниц http://gorod-mechty.org/fund, http://gorod-mechty.org/fund/director, http://gorod-mechty.org/partners, http://gorod-mechty.org/contacts, сделать из этого одну страницу.

## Проекты (/projects)
http://gorod-mechty.org/projects
TODO: обсудить как хранить данные о проектах

## Новости (/news)
!!Раздел удаляется в пользу событий в проектах!!

## Сотрудничество (/partners)
Содержимое страницы переносится в `/fund`

## Деньги (/cashflow)
http://gorod-mechty.org/money
TODO: обсудить как хранить данные о деньгах.

## Контакты (/contacts)
Содержимое страницы переносится в `/fund`
