## Работа с модулем:
1) функция `s2pMerge` принимает на вход строковый cell-массив из [блоков S-параметров](https://github.com/lazbaphilipp/electronic-circuit-design-software/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B8-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B) и возвращает один блок S-параметров. Пример:
```matlab
si = [11 12; 21 22];
for ind = 1:2
  SP(:,:,ind) = si;
end
cascade = {SP SP SP SP};
result = s2pMerge(cascade)
result(:,:,1) =
    11    12
    21    22
result(:,:,2) =
    11    12
    21    22

```
2) входные данные должны соответствовать [представлению параметров внутри программы](https://github.com/lazbaphilipp/electronic-circuit-design-software/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B8-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B), т.е. представлять собой равные по размеру и определённые в одной частотной сетке массивы квадратных матриц 2x2

## Принцип работы

%TODO%