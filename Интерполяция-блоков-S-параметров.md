## Работа с модулем:

1. Функция `s2pInterp` принимает на вход [cell-массив S-параметров](https://github.com/lazbaphilipp/electronic-circuit-design-software/wiki/%D0%98%D0%BC%D0%BF%D0%BE%D1%80%D1%82-s2p-%D0%B8-%D1%85%D1%80%D0%B0%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%B4%D0%BE-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BF%D0%BE%D0%BB%D1%8F%D1%86%D0%B8%D0%B8) и требуемую сетку частот:
2. Функция возвращает [блок S-параметров](https://github.com/lazbaphilipp/electronic-circuit-design-software/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B8-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B) определённый в заданной сетке

Пример:
```matlab
freqs = 0:500:100500;
result = s2pInterp(s2p,freqs)
```

## Принцип работы

%TODO%