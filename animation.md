# `animation`
Универсальное свойство, которое задаёт сразу несколько параметров анимации.

[Подробнее →](https://webref.ru/css/animation)

## Синтаксис свойства
```
animation: animation-duration || animation-timing-function || animation-delay || animation-iteration-count || animation-direction || animation-fill-mode ||animation-play-state || [none | animation-name]
```

## Значение по умолчанию
- `animation-name: none`
- `animation-duration: 0s`
- `animation-timing-function: ease`
- `animation-delay: 0s`
- `animation-iteration-count: 1`
- `animation-direction: normal`
- `animation-fill-mode: none`
- `animation-play-state: running`

## Синтаксис миксина
```scss
animation($params...)
```

## Глобальные переменные
- `$prfxs_animation`

## Пример использования
```scss
.class {
  @include animation(slide 3s ease-in-out infinite);
}

@include keyframes(slide) { ... }
```