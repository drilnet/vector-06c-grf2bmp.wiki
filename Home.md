### Вектор-06Ц. Конвертер графических файлов GRF в BMP.

Лицензия: **GNU GPL V3**.

![](https://github.com/drilnet/vector-06c-grf2bmp/blob/master/UA.png)

Как устроен **GRF** файл (в качестве примера взят файл [TEST.GRF](https://github.com/drilnet/vector-06c-grf2bmp/blob/master/SRC%20C%20-%20FreeBSD%2C%20Linux/Test/TEST.GRF)):

**Примечание**.
<br> 
Этот материал не является полным руководством по распаковке **GRF** файлов.

    Addr  00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
    ----  -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
    0000  ff f6 b6 ff 5b 00 9b 08 ad ad ad f6 08 00 00 00  |....[...........|

    0010  c3 b7 ee fb ff ed 6e db bb 6c ff 7e ff 6e ee f6  |......n..l.~.n..|
    0020  ff df fe db 77 dd 7e 76 77 fd dd b6 f7 b7 cd b7  |....w.~vw.......|

    ....  .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. ..  ..................
    ....  .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. ..  ..................
    ....  .. .. .. .. .. .. .. .. .. .. .. .. .. .. .. ..  ..................

    5f40  fd bf fe ff db fe 7e db ec ff fe dd db 7e db fb  |......~......~..|
    5f50  6c bb bb ee b3 99 6c 74 64 f0 ec ec f2 d9 d1 e4  |l.....ltd.......|
    5f60  b2 b1 cd b3 6c bb ec ec 93 cc cd 27 d9 91 4d 33  |....l......'..M3|
    5f70  26 99 64 26 32 24 89 22 01 13 49 20 24 08 04 00  |&.d&2$."..I $...|
    5f80  04 09 00 81 80 14 00 81 20 13 00 00 ff ff df ff  |........ .......|
    5f90  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff  |................|
    5fa0  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff  |................|
    5fb0  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff  |................|
    5fc0  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff  |................|
    5fd0  ff ff ff ff ff ff fe ff ff ff ff ff ff ff ff ff  |................|
    5fe0  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff  |................|
    5ff0  ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff  |................|

    С адреса 0000-000F (16 байт) - Цвета GRF файла.
    С адреса 0010-XXXX           - GRF данные (изображение), плюс мусор.

    Конец GRF данных неизвестен.
    Распаковка закончится, если распаковщик найдёт нулевой байт.
    Распаковка начинается после пропуска 16 байт цветов.

Тот же принцип распаковк___и что и у [SPR](https://github.com/drilnet/vector-06c-spr2bmp/wiki), но есть некоторые отличия!

Отличия при распаковк___е **SPR** и **GRF**.

    GRF.
    Если 7 бит 0 - Распаковка повторяющихся байт.
    Если 7 бит 1 - Пересылка не повторяющихся байт.

    SPR.
    Если 7 бит 0 - Пересылка не повторяющихся байт.
    Если 7 бит 1 - Распаковка повторяющихся байт.

Примечание.
Файл **GRF** не может быть больше **32** кб.