# Работа с Pug

В сборке используется шаблонизатор [Pug](https://pugjs.org/).

Шаблоны страниц размещаются в `src/pages/[page-name]`, шаблоны компонентов в `src/components/[components-type]/[components-name]`, а дополнительные файлы и миксины в `src/app/pug`:

```text
/
└── src
    ├── app
    │   └── pug
    │       └── mixins.pug
    └── pages
        └── [page-name]
            └──[page-name].pug
```

За сборку и преобразование Pug в HTML отвечают плагины `html-loader` и `pug-html-loader`:

После выполнения сборки в папке `build/html` появятся HTML-файлы:

```text
/
└── build
    └── html
        └── index.html
```

## Работа с dataJson

Вся верстка в pug не должна содержать зашитый текстовый контент. Такой контент прокидывается первым аргументом в при вызове миксинов компонентов.

Контент к компонентам хранится в виде обычных json-файлов в папке `src/assets/data`. Во время сборки все json-файлы объединяются в один объект, с которым потом сможет работать pug

Каждый файл в папке `src/assets/data` будет записан в поле объекта `dataJson` и будет доступен по имени файла

Например, для компонента `slider` мы создали файл `slider.json`:
```json title='src/assets/data/slider.json'
{
    "title": "Заголовок слайдера",
    "slides": [
        {
            "text": "Слайд 1",
            "img": {
                "src": "../../assets/images/slider/slide_01.jpg",
                "alt": "Картинка с котиками"
            }
        },
        {
            "text": "Слайд 2"
        },
    ]
}
```

Тогда внутри файла `src/pages/index/index.pug` вызов компонента и передача в него данных может выглядеть так:
```pug title='src/pages/index/index.pug'
extends ../../app/pug/layout

block title
    | Главная

block content
    main(data-barba="container" data-barba-namespace="common" data-page-namespace="index")
        // ...
        +slider(dataJson.slider)
        // ...
```

Компонент `slider` получит эти данные в аргументе `props` и сможет с ними работать, как с обычным объектом
```pug title='src/components/sections/slider/slider.pug'
mixin slider(props)
    .slider&attributes(attributes)(data-component='Slider')
        h3.slider__title!= props.title
        .slider__swiper.swiper
            .swiper-wrapper
                each slide in props.slides
                    .slider__slide.swiper-slide
                        if (slide.img)
                            +img(slide.img).slider__slide-bg
                        p.slider__slide-text!= slide.text
```

## Ограничения Pug

В современных проектах шаблонизатор Pug используется не только для создания HTML-файлов на стороне фронта во время сборки

На стороне бэкенда используется [pug-php](https://github.com/pug-php/pug) для автоматической генерации HTML с использованием исходных pug-шаблонов  
Бэкенд-разработчики подставляют собственные данные в пропсы вместо наших статичных json-файлов.

Таким образом удается упростить работу по интеграции php-шаблонов и внесению правок в HTML

Однако из-за того что **pug**, написанный на js, выполняется в среде **php**, не все возможности шаблонизатора могут быть использованы

### Блоки js-кода

JS-логика внутри pug может отрабатывать некорректно

Лучше избегать сложной логики, которая может быть решена только через js

```pug
mixin button(props)
    // highlight-next-line
    - var classList = [props.contrast && 'contrast', props.type || 'fill'].join(' ')
    button.button(class=classList)&attributes(attributes)
        // ...
```

### Логические операторы

В большинстве случаев логические операторы работают корректно, если используются в условных конструкциях pug.  
Однако, если логические операторы И(&&)/ИЛИ(||) используются в краткой записи для присвоения начальных значений, то это может вызывать ошибки на стороне php

```pug
mixin button(props)
    button.button&attributes(attributes)
        +spinner({
            text: {
                // highlight-start
                loading: props.loadingText || 'Отправляется',
                success: props.successText || 'Отправлено',
                error: props.errorText || 'Ошибка отправки'
                // highlight-end
            }
        })
```

В таких случаях необходимо использовать тернарные операторы:
```pug
mixin button(props)
    button.button&attributes(attributes)
        +spinner({
            text: {
                loading: props.loadingText ? props.loadingText : 'Отправляется',
                success: props.successText ? props.successText : 'Отправлено',
                error: props.errorText ? props.errorText : 'Ошибка отправки'
            }
        })
```

## Дополнительные правила

### Работа с изображениями

Изображения следует хранить в папке `src/assets/images`.

В сборке содержатся Pug-миксины для подключения изображений:
```pug title='src/common/pug/mixins.pug'
mixin img(props)
    img(src=props.src alt=props.alt ? props.alt : '')&attributes(attributes)

    
mixin picture(props)
    picture.picture(class= props.classList ? props.classList : '')&attributes(attributes)
        if (props.sources)
            each source in props.sources
                source(
                    srcset=source.srcset
                    media=source.breakpoint ? `(min-width: ${source.breakpoint}px)`: null
                    type=source.type ? source.type: null
                )
        if (props.img)
            +img(props.img)

```

Подключение изображения с использованием миксина `img`:
```pug
div
    +img({src: '../../assets/images/image.jpg', alt: 'Картинка с котиками'})
```

С использованием миксина `picture`:
```pug
div
    +picture({
        sources: [
            {srcset: '../../assets/images/image-desktop.webp', breakpoint: 1280, type: 'image/webp'}, 
            {srcset: '../../assets/images/image-tablet.webp', breakpoint: 768, type: 'image/webp'},
            {srcset: '../../assets/images/image-desktop.jpg', breakpoint: 1280, type: 'image/jpg'},
            {srcset: '../../assets/images/image-tablet.jpg', breakpoint: 768, type: 'image/jpg'},
        ],
        img: {src: '../../assets/images/image-mobile.jpg', alt: 'Картинка с котиками'}
    })
```
При работе с изображениями предпочтительнее использовать миксин `picture` с указанием разных изображений для нескольких типов устройств

> ⚠️ Путь к исходным изображениям указывается относительно pug-файла страницы

После сборки подключенные файлы из перечисленных папок копируются в `build/images`.
```text
/
├── build
│   └── images
└── src
    └── assets
        └── images
```

### Работа с SVG-спрайтами

Получаем векторные иконки в формате `.svg` (экспортируем из Figma).
Сохраняем в папку `src/assets/icons`:

```text
/
└── src
   └── assets
       └── icons
           └── only.svg
```

[SVG sprite loader](https://github.com/kisenka/svg-sprite-loader) оптимизирует и объединяет иконки в один спрайт.

В сборке содержится Pug-миксин для подключения SVG-спрайтов:
```pug title='src/common/pug/mixins.pug'
mixin svg(id)
    svg(focusable='false')&attributes(attributes)
        use(xlink:href=`#${id}`)
```

Пример добавления svg-файла `src/assets/icons/only.svg`:
```pug
div
   +svg('only')
```

Если иконку необходимо стилизовать, то из исходного svg-файла необходимо убрать атрибуты `width`, `height`, `fill` и `stroke`.  
После чего стилизовать svg с помощью css:
```scss
& > svg {
   width: 15px;
   height: 15px;
   fill: $color-1;
}
```

> Если содержимым svg-файла необходимо манипулировать с помощью JS, то такой svg-файл должен быть вставлен в разметку напрямую без использования миксина
В сборке используется шаблонизатор [Pug](https://pugjs.org/).

Шаблоны страниц размещаются в `src/pages/[page-name]`, шаблоны компонентов в `src/components/[components-type]/[components-name]`, а дополнительные файлы и миксины в `src/app/pug`:

```text
/
└── src
    ├── app
    │   └── pug
    │       └── mixins.pug
    └── pages
        └── [page-name]
            └──[page-name].pug
```

За сборку и преобразование Pug в HTML отвечают плагины `html-loader` и `pug-html-loader`:

После выполнения сборки в папке `build/html` появятся HTML-файлы:

```text
/
└── build
    └── html
        └── index.html
```

## Работа с dataJson

Вся верстка в pug не должна содержать зашитый текстовый контент. Такой контент прокидывается первым аргументом в при вызове миксинов компонентов.

Контент к компонентам хранится в виде обычных json-файлов в папке `src/assets/data`. Во время сборки все json-файлы объединяются в один объект, с которым потом сможет работать pug

Каждый файл в папке `src/assets/data` будет записан в поле объекта `dataJson` и будет доступен по имени файла

Например, для компонента `slider` мы создали файл `slider.json`:
```json title='src/assets/data/slider.json'
{
    "title": "Заголовок слайдера",
    "slides": [
        {
            "text": "Слайд 1",
            "img": {
                "src": "../../assets/images/slider/slide_01.jpg",
                "alt": "Картинка с котиками"
            }
        },
        {
            "text": "Слайд 2"
        },
    ]
}
```

Тогда внутри файла `src/pages/index/index.pug` вызов компонента и передача в него данных может выглядеть так:
```pug title='src/pages/index/index.pug'
extends ../../app/pug/layout

block title
    | Главная

block content
    main(data-barba="container" data-barba-namespace="common" data-page-namespace="index")
        // ...
        +slider(dataJson.slider)
        // ...
```

Компонент `slider` получит эти данные в аргументе `props` и сможет с ними работать, как с обычным объектом
```pug title='src/components/sections/slider/slider.pug'
mixin slider(props)
    .slider&attributes(attributes)(data-component='Slider')
        h3.slider__title!= props.title
        .slider__swiper.swiper
            .swiper-wrapper
                each slide in props.slides
                    .slider__slide.swiper-slide
                        if (slide.img)
                            +img(slide.img).slider__slide-bg
                        p.slider__slide-text!= slide.text
```

## Ограничения Pug

В современных проектах шаблонизатор Pug используется не только для создания HTML-файлов на стороне фронта во время сборки

На стороне бэкенда используется [pug-php](https://github.com/pug-php/pug) для автоматической генерации HTML с использованием исходных pug-шаблонов  
Бэкенд-разработчики подставляют собственные данные в пропсы вместо наших статичных json-файлов.

Таким образом удается упростить работу по интеграции php-шаблонов и внесению правок в HTML

Однако из-за того что **pug**, написанный на js, выполняется в среде **php**, не все возможности шаблонизатора могут быть использованы

### Блоки js-кода

JS-логика внутри pug может отрабатывать некорректно

Лучше избегать сложной логики, которая может быть решена только через js

```pug
mixin button(props)
    // highlight-next-line
    - var classList = [props.contrast && 'contrast', props.type || 'fill'].join(' ')
    button.button(class=classList)&attributes(attributes)
        // ...
```

### Логические операторы

В большинстве случаев логические операторы работают корректно, если используются в условных конструкциях pug.  
Однако, если логические операторы И(&&)/ИЛИ(||) используются в краткой записи для присвоения начальных значений, то это может вызывать ошибки на стороне php

```pug
mixin button(props)
    button.button&attributes(attributes)
        +spinner({
            text: {
                // highlight-start
                loading: props.loadingText || 'Отправляется',
                success: props.successText || 'Отправлено',
                error: props.errorText || 'Ошибка отправки'
                // highlight-end
            }
        })
```

В таких случаях необходимо использовать тернарные операторы:
```pug
mixin button(props)
    button.button&attributes(attributes)
        +spinner({
            text: {
                loading: props.loadingText ? props.loadingText : 'Отправляется',
                success: props.successText ? props.successText : 'Отправлено',
                error: props.errorText ? props.errorText : 'Ошибка отправки'
            }
        })
```

## Дополнительные правила

### Работа с изображениями

Изображения следует хранить в папке `src/assets/images`.

В сборке содержатся Pug-миксины для подключения изображений:
```pug title='src/common/pug/mixins.pug'
mixin img(props)
    img(src=props.src alt=props.alt ? props.alt : '')&attributes(attributes)

    
mixin picture(props)
    picture.picture(class= props.classList ? props.classList : '')&attributes(attributes)
        if (props.sources)
            each source in props.sources
                source(
                    srcset=source.srcset
                    media=source.breakpoint ? `(min-width: ${source.breakpoint}px)`: null
                    type=source.type ? source.type: null
                )
        if (props.img)
            +img(props.img)

```

Подключение изображения с использованием миксина `img`:
```pug
div
    +img({src: '../../assets/images/image.jpg', alt: 'Картинка с котиками'})
```

С использованием миксина `picture`:
```pug
div
    +picture({
        sources: [
            {srcset: '../../assets/images/image-desktop.webp', breakpoint: 1280, type: 'image/webp'}, 
            {srcset: '../../assets/images/image-tablet.webp', breakpoint: 768, type: 'image/webp'},
            {srcset: '../../assets/images/image-desktop.jpg', breakpoint: 1280, type: 'image/jpg'},
            {srcset: '../../assets/images/image-tablet.jpg', breakpoint: 768, type: 'image/jpg'},
        ],
        img: {src: '../../assets/images/image-mobile.jpg', alt: 'Картинка с котиками'}
    })
```
При работе с изображениями предпочтительнее использовать миксин `picture` с указанием разных изображений для нескольких типов устройств

> ⚠️ Путь к исходным изображениям указывается относительно pug-файла страницы

После сборки подключенные файлы из перечисленных папок копируются в `build/images`.
```text
/
├── build
│   └── images
└── src
    └── assets
        └── images
```

### Работа с SVG-спрайтами

Получаем векторные иконки в формате `.svg` (экспортируем из Figma).
Сохраняем в папку `src/assets/icons`:

```text
/
└── src
   └── assets
       └── icons
           └── only.svg
```

[SVG sprite loader](https://github.com/kisenka/svg-sprite-loader) оптимизирует и объединяет иконки в один спрайт.

В сборке содержится Pug-миксин для подключения SVG-спрайтов:
```pug title='src/common/pug/mixins.pug'
mixin svg(id)
    svg(focusable='false')&attributes(attributes)
        use(xlink:href=`#${id}`)
```

Пример добавления svg-файла `src/assets/icons/only.svg`:
```pug
div
   +svg('only')
```

Если иконку необходимо стилизовать, то из исходного svg-файла необходимо убрать атрибуты `width`, `height`, `fill` и `stroke`.  
После чего стилизовать svg с помощью css:
```scss
& > svg {
   width: 15px;
   height: 15px;
   fill: $color-1;
}
```

> Если содержимым svg-файла необходимо манипулировать с помощью JS, то такой svg-файл должен быть вставлен в разметку напрямую без использования миксина