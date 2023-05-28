Скачать `MGM.js`, создать файл `index.html`, и написать там код:

```html
<script src="MGM.js"></script>
<script>
    const Mgm = new MGM()
</script>
```
_____

MGM принимает параметры при создании. Например:
```javascript
const Mgm = new MGM({
    name: 'My game',
    bodyColor: 'black',
    textColor: '#ff0',
    ratio: 1.7,
    platform: 'pc',
})
```

Ниже перечислены принимаемые поля:
______

### name
_(string)_

Название игры. Это будет написано на вкладке браузера. 
______

### bodyColor
_(css)_

Цвет фона страницы. 
______

### canvasColor
_(css)_

Цвет фона канваса. 
______

### textColor
_(css)_

Цвет текста игры. 
______

### ratio
_(float)_

Соотношение сторон канваса, отношение ширины к высоте. 
______

### orderY
_(boolean)_

Сортировать объекты по координате `Y` (для 2.5D-игр). 
______

### autorun
_(boolean)_

Автостарт игры. По умолчанию `true`. Если `false`, то выведется надпись `click to run`, либо текст, который указан в поле `startText` при создании игры.
_____

### startText
_(string)_

Текст для вывода при начале игры, если `autorun == false`.
______

### fpsLimit
_(int)_

Ограничение по fps. По умолчанию 63.
______

