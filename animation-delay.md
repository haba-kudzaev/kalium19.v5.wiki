> Свойство `animation-delay` устанавливает время ожидания перед запуском цикла анимации. Значение `0s` или `0ms` запускает анимацию сразу же. Отрицательное значение также включает анимацию без задержек, но может привести к изменению вида начала анимации.
>
> [MDN](https://developer.mozilla.org/ru/docs/Web/CSS/animation-delay), [WebRef](https://webref.ru/css/animation-delay)

## Значения по умолчанию
- `animation-delay: 0s`

## Синтаксис миксина
```scss
animation-delay($delay)
```

## Глобальные переменные
- `$prfxs_animation-delay`

## Пример использования
```scss
.class {
  @include animation-delay(1s);
```