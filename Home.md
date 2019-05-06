### Вектор-06Ц. Конвертер графических файлов GRF в BMP.

Лицензия: **GNU GPL V3**.

![](https://github.com/drilnet/vector-06c-grf2bmp/blob/master/UA.png)

Как устроен **GRF**-файл (в качестве примера взят файл [TEST.GRF](https://github.com/drilnet/vector-06c-grf2bmp/blob/master/SRC%20C%20-%20FreeBSD%2C%20Linux/Test/TEST.GRF)):

**Примечание**.
<br> 
Этот материал не является полным руководством по распаковке **GRF**-файлов.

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

    С адреса 0000-000f (16 байт) - Цвета GRF-файла.
    С адреса 0010-5fff           - GRF-данные (изображение) с мусором в конце.

    Конец GRF-данных, без мусора в конце, не известен!
    Распаковка закончится, если распаковщик найдёт нулевой байт.
    Распаковка начинается после пропуска 16 байт цветов.

Тот же принцип распаковки что и у [SPR](https://github.com/drilnet/vector-06c-spr2bmp/wiki), но есть некоторые отличия!

Отличия при распаковке **SPR** и **GRF**.
```
    GRF.
    Если 7 бит 0 - Повтор повторяющегося байта.
    Если 7 бит 1 - Пересылка неповторяющихся байт.
```
```
    SPR.
    Если 7 бит 0 - Пересылка неповторяющихся байт.
    Если 7 бит 1 - Повтор повторяющегося байта.
```
**Примечание**.
<br>
Файл **GRF** не может быть больше **32** кб.
<br>
Это связано с алгоритмом, и архитектурой [Вектор'а-06Ц](https://ru.wikipedia.org/wiki/Вектор-06Ц) ([UKR](https://uk.wikipedia.org/wiki/Вектор-06Ц)).
<br> 
С [SPR](https://github.com/drilnet/vector-06c-spr2bmp/wiki) файлом дело обстоит чуть иначе.

**Oops!**
<br>
![](https://github.com/drilnet/vector-06c-grf2bmp/blob/master/Graphics%20Files%20Vector-06C%20(GRF).gif)
<br>
**XX век**, **90-е года**.

Распаковщик (**ассемблер**):

    ;
    ; Распаковщик графики формата GRF (для процессора КР580ВМ80А, Intel 8080).
    ; В HL - начальный адрес GRF-данных в памяти.
    ;

            PUBLIC DEPACK                                      ; ---
                                                               ;
    DEPACK:                                                    ; Логическое "И"
            LXI     D,08000H                                   ; Команды: ANA, ANI
            LXI     H,DATA+010H ; GRF-данные.                  ;
    ;                                                          ;    0 0 | 0
    LOOP1:                                                     ;    0 1 | 0
            MOV     A,M                                        ;    1 0 | 0
            ANA     A                                          ;    1 1 | 1
            JZ      EXIT ; Распаковка закончена.               ;
            JP      FILL                                       ; Логическое "ИЛИ"
    ;                                                          ; Команды: ORA, ORI
            ANI     07FH                                       ;
            MOV     C,A ; В регистре C сколько раз пересылать. ;    0 0 | 0
            INX     H                                          ;    0 1 | 1
    ;                                                          ;    1 0 | 1
    ; Неповторяющиеся байты.                                   ;    1 1 | 1
    ; Пересылка байт.                                          ;
    LOOP2:                                                     ; Исключающее "ИЛИ"
            MOV     A,M                                        ; Команды: XRA, XRI
            STAX    D ; Записать в экранную область.           ;
            INX     H                                          ;    0 0 | 0
            INX     D                                          ;    0 1 | 1
            DCR     C ; Пересылка байт C раз подряд.           ;    1 0 | 1
            JNZ     LOOP2                                      ;    1 1 | 0
            JMP     LOOP1                                      ;
    ;                                                          ; ---
    ; Повторяющиеся байты.
    ; Повтор байта.
    FILL:
            MOV     C,A ; В регистре C сколько раз записать.
            INX     H                                        ; ---
            MOV     A,M ; Взять байт из памяти, адрес в HL.  ;
                                                             ; Бит 7 - признак отрицательного результата.
    LOOP3:                                                   ; S = 0 - команда JP.
            STAX    D ; Записать в экранную область.         ; S = 1 - команда JM.
            INX     D                                        ;
            DCR     C ; Записать байт C раз подряд.          ; ---
            JNZ     LOOP3
    ;                                           ; ---
            INX     H                           ;
            JMP     LOOP1                       ; Бит 6 - признак нулевого результата.
    ;                                           ; Команды JZ и JNZ.
    EXIT:   RET                                 ;
                                                ; ---

[Информация об Ассемблере в русской Wiki](https://ru.wikipedia.org/wiki/Ассемблер).
<br>
[Информация об Ассемблере в украинской Wiki](https://uk.wikipedia.org/wiki/Асемблер).

**Биты они как искусство - вечны!**
<br>
В первые это услышал от Рыкова В. в 90-х годах XX века.
<br>
**Здорово!**

<hr>

Посмотрите ещё это: [Как устроен SPR файл](https://github.com/drilnet/vector-06c-spr2bmp/wiki).
<br>
И это: [RLE кодирование своими руками (vRLE8)](https://github.com/drilnet/rle).

Дополнительно посмотрите ещё это:
<br>
[RLE кодирование в русской Wiki](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%B4%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5_%D0%B4%D0%BB%D0%B8%D0%BD_%D1%81%D0%B5%D1%80%D0%B8%D0%B9),
[RLE кодирование в украинской Wiki](https://uk.wikipedia.org/wiki/RLE).

<hr>

Украина. (C) Демидов С.В.