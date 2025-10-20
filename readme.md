# Проект Верстка по макету по стандртам написания кода

Апгрейд одностраничного лендинга дизайнерского агентства. 

## Перечень изменений

### DRY, KISS, YAGNI, SOLID. По каждому из принципов сделаны исправления.

#### DRY

В файле style.css объединила стили для кнопок: классы button, button-none:

.button, .button-none {
    box-shadow: 0px 5px 15px rgba(227, 184, 115, 0.2);
    border-radius: 2px;
    outline: 0;
    border: 0;
    padding: 13px 33px;
    color: white;
    text-transform: uppercase;
    margin-left: 20px;
}

#### KISS

Удаление избыточных медиа-запросов:

.projects-slider {    display: flex;    gap: 50px;}
.projects-slider__right img {    width: 100%;    height: 100%;    object-fit: cover;}
.projects-slider__left {    width: 442px;    max-width: 45%;}


#### YAGNI

При адаптивной верстке убрала "бургер", т.к. это было моё авторское решение
На странице index.html:

<a href="#" class="burger-icon">
                <span></span>
                <span></span>
                <span></span>
</a>
На стрранице style.css:
    .burger-icon {
        display: block;
        width: 24px;
        order: 1;
    }

    .burger-icon span {
        display: block;
        height: 2px;
        width: 24px;
    }

#### SOLID
Разделила единый файл стилей style.css на несколько файлов по тематике:
projects.css
input.css
designer.css
measurer.css


### Проверена семантика и валидность (на сайте https://validator.w3.org)
Убрала внутренний тег <p> из тега <button>
Удалила лишние закрывающие теги </div>

### Выполнена верстка по БЭМ
Например: projects-nav__item (блок, элемент, модификатор)

Использован линтер Beautify css/sass/scss/less для проверки кода на наличие ошибок и приведения его в порядок.


## Макет

Ссылка на макет: https://www.figma.com/design/59Dn6y3GrruMK7clfeLwOf/IC-%22Repair-Design-Project%22--Copy-?node-id=159435-2&t=6HfixCNqcbB87BWl-0