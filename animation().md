Миксин `animation()` является лишь обёрткой над миксином `prefixer()`, который всего-то добавляет CSS-свойству `animation` браузерные префиксы, список которых прописан в файле [modules/_config.scss](https://github.com/91muilak/kalium19/blob/develop/modules/_config.scss) (в нашем случае префиксы прописаны в переменной `$prfxs_animation`).

> CSS-свойство `animation` это короткая запись для `animation-name`, `animation-duration`, `animation-timing-function`, `animation-delay`, `animation-iteration-count`, `animation-direction`, `animation-fill-mode` и `animation-play-state`
>
> [Подробнее на MDN →](https://developer.mozilla.org/ru/docs/Web/CSS/animation)

## Синтаксис миксина
- `$params...` - список значений без запятой
```scss
animation($params...)
```

## Пример использования
```scss
.block {
  ...
  @include animation(myFrames 3s ease-in-out infinite;);
}

@include keyframes(myFrames) { ... }
```