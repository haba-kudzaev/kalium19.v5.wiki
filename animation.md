> [`animation`](https://webref.ru/css/animation): это универсальное свойство, которое задаёт сразу несколько параметров анимации: `animation-name`, `animation-duration`, `animation-timing-function`, `animation-delay`, `animation-iteration-count`, `animation-direction`, `animation-fill-mode`, `animation-play-state`.
>
> [MDN](https://developer.mozilla.org/ru/docs/Web/CSS/animation), [WebRef](https://webref.ru/css/animation)

## Значения по умолчанию
- `animation-name: none`
- `animation-duration: 0s`
- `animation-timing-function: ease`
- `animation-delay: 0s`
- `animation-iteration-count: 1`
- `animation-direction: normal`
- `animation-fill-mode: none`
- `animation-play-state: running`

## Синтаксис миксина
Синтаксис такой 
```scss
animation(animation-duration animation-timing-function animation-delay animation-iteration-count animation-direction animation-fill-mode animation-play-state | none | animation-name);
```

## Глобальные переменные
- `$prfxs_animation`

## Пример использования
```scss
.class
  @include animation(slideAnim 3s ease-in-out infinite);
}

@include keyframes(slideAnim) { ... }
```