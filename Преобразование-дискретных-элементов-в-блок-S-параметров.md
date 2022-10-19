## Работа с модулем:
1) функция `e2s2p` принимает на вход три параметра:
    1. Имя элемента из списка: `Rpar, Rser`, `L...`, `C...`
    2. Номинал в единицах СИ(Ом, Гн, Ф)
    3. частотная сетка
2) функция возвращает [блок S-параметров](https://github.com/lazbaphilipp/electronic-circuit-design-software/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B8-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)

Пример:
```matlab
freqs = 0:500:100500;
result = e2s2p("Rpar", 69420,freqs);
```

## Принцип работы

%TODO%