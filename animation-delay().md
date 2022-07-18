Миксин `animation-delay()` является лишь обёрткой над миксином `prefixer()`, который всего-то добавляет CSS-свойству `animation-delay` браузерные префиксы, список которых прописан в файле [modules/_config.scss](https://github.com/91muilak/kalium19/blob/develop/modules/_config.scss) (в нашем случае префиксы прописаны в переменной `$prfxs_animation-delay`).

> Свойство `animation-delay` устанавливает время ожидания перед запуском цикла анимации. Значение `0s` или `0ms` запускает анимацию сразу же. Отрицательное значение также включает анимацию без задержек, но может привести к изменению вида начала анимации.
>
> [Подробнее на WebRef →](https://webref.ru/css/animation-delay)

## Синтаксис миксина
- `$delay` - время задержки
```scss
animation-delay($delay)
```

## Пример использования
```scss
.block {
  ...
  @include animation-delay(3s);
}
```
