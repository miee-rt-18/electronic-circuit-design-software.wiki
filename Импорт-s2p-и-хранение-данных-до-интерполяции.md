## Работа с модулем:
1) Все s2p файлы для импорта должны лежать в папке `s2p-src`
2) В качестве результата функция возвращает cell-массив из двух элементов
```matlab
result = {frequencies s2p}
```
где `frequencies` — столбец частот, а `s2p` - массив матриц S-параметров.

[Представление параметров внутри программы](https://github.com/lazbaphilipp/electronic-circuit-design-software/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D1%81%D1%82%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D0%BE%D0%B2-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B8-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)

3) Передача файлов в функцию `s2pImport` будет происходить по имени файла:
```matlab
result = s2pImport('myfile.s2p')
```
## Принцип работы

%TODO%