# Chương 16: HẰNG SỐ THỜI GIAN RC VÀ L/R (RC AND L/R TIME CONSTANTS)

## 16.1 Quá độ điện

Chương này khám phá đáp ứng của capacitor và inductor với những thay đổi đột ngột của điện áp DC (gọi là điện áp *quá độ*, *transient*), khi được nối tiếp với một resistor. Khác với resistor, vốn đáp ứng tức thì với điện áp đặt vào, capacitor và inductor phản ứng theo thời gian khi chúng hấp thụ và giải phóng năng lượng.

## 16.2 Đáp ứng quá độ của capacitor

Vì capacitor lưu trữ năng lượng dưới dạng điện trường, chúng có xu hướng hoạt động giống những pin secondary cell (secondary-cell) nhỏ, có thể lưu trữ và giải phóng năng lượng điện. Một capacitor đã phóng hết điện duy trì không volt trên các cực của nó, và một capacitor đã nạp duy trì một lượng điện áp ổn định trên các cực của nó, giống như một pin. Khi capacitor được đặt trong một mạch có các nguồn điện áp khác, chúng sẽ hấp thụ năng lượng từ các nguồn đó, giống như một pin secondary cell (secondary-cell) sẽ được nạp khi được nối với một máy phát. Một capacitor đã phóng hết điện, có điện áp cực bằng không, ban đầu sẽ hoạt động như một chỗ ngắn mạch (short-circuit) khi được nối với một nguồn điện áp, lấy dòng điện cực đại khi bắt đầu tích điện tích. Theo thời gian, điện áp cực của capacitor tăng lên bằng điện áp đặt vào từ nguồn, và dòng điện qua capacitor giảm tương ứng. Khi capacitor đã đạt tới toàn bộ điện áp của nguồn, nó sẽ ngừng lấy dòng điện từ nguồn, và về cơ bản hoạt động như một mạch hở (open-circuit).

![](images/p512_1.png)

Khi switch vừa đóng, điện áp trên capacitor (mà ta được cho biết là đã phóng hết điện) bằng không volt; do đó, ban đầu nó hoạt động như thể là một chỗ ngắn mạch (short-circuit). Theo thời gian, điện áp capacitor sẽ tăng lên bằng điện áp pin, kết thúc ở trạng thái capacitor hoạt động như một mạch hở (open-circuit). Dòng điện qua mạch được xác định bởi hiệu điện áp giữa pin và capacitor, chia cho điện trở 10 kΩ. Khi điện áp capacitor tiến tới điện áp pin, dòng điện tiến tới không. Khi điện áp capacitor đã đạt 15 volt, dòng điện sẽ đúng bằng không. Hãy xem điều này diễn ra thế nào với các giá trị thực:

![](images/p512_2.png)

```
---------------------------------------------
|   Time   | Battery | Capacitor | Current  |
|(seconds) | voltage |  voltage  |          |
|-------------------------------------------|
|    0     |   15 V  |     0 V   | 1500 uA  |
|-------------------------------------------|
|   0.5    |   15 V  |  5.902 V  | 909.8 uA |
|-------------------------------------------|
|    1     |   15 V  |  9.482 V  | 551.8 uA |
|-------------------------------------------|
|    2     |   15 V  |  12.970 V | 203.0 uA |
|-------------------------------------------|
|    3     |   15 V  |  14.253 V | 74.68 uA |
|-------------------------------------------|
|    4     |   15 V  |  14.725 V | 27.47 uA |
|-------------------------------------------|
|    5     |   15 V  |  14.899 V | 10.11 uA |
|-------------------------------------------|
|    6     |   15 V  |  14.963 V | 3.718 uA |
|-------------------------------------------|
|    10    |   15 V  |  14.999 V | 0.068 uA |
---------------------------------------------
```

Việc điện áp capacitor tiến tới 15 volt và dòng điện tiến tới không theo thời gian là điều mà một nhà toán học gọi là *tiệm cận* (*asymptotic*): tức là, cả hai đều tiến tới giá trị cuối cùng của chúng, ngày càng gần hơn theo thời gian, nhưng không bao giờ chạm đúng đích. Tuy nhiên, xét về mọi mục đích thực tế, ta có thể nói điện áp capacitor cuối cùng sẽ đạt 15 volt và dòng điện cuối cùng sẽ bằng không.

Dùng chương trình phân tích mạch SPICE, ta có thể biểu diễn sự tích tụ tiệm cận của điện áp capacitor và sự suy giảm của dòng điện capacitor dưới dạng đồ thị trực quan hơn (dòng điện capacitor được vẽ theo sụt áp trên resistor, dùng resistor làm shunt để đo dòng điện):

```
capacitor charging
v1 1 0 dc 15
r1 1 2 10k
c1 2 0 100u ic=0
.tran .5 10 uic
.plot tran v(2,0) v(1,2)
.end

legend:
*: v(2)   Capacitor voltage
+: v(1,2) Capacitor current
time             v(2)
(*+)-----------  0.000E+00     5.000E+00     1.000E+01     1.500E+01
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  5.976E-05 *             .             .             +
5.000E-01  5.881E+00 .             . *         + .             .
1.000E+00  9.474E+00 .             .+           *.             .
1.500E+00  1.166E+01 .        +    .             .    *        .
2.000E+00  1.297E+01 .     +       .             .       *     .
2.500E+00  1.377E+01 .  +          .             .          *  .
3.000E+00  1.426E+01 . +           .             .           * .
3.500E+00  1.455E+01 .+            .             .            *.
4.000E+00  1.473E+01 .+            .             .            *.
4.500E+00  1.484E+01 +             .             .             *
5.000E+00  1.490E+01 +             .             .             *
5.500E+00  1.494E+01 +             .             .             *
6.000E+00  1.496E+01 +             .             .             *
6.500E+00  1.498E+01 +             .             .             *
7.000E+00  1.499E+01 +             .             .             *
7.500E+00  1.499E+01 +             .             .             *
8.000E+00  1.500E+01 +             .             .             *
8.500E+00  1.500E+01 +             .             .             *
9.000E+00  1.500E+01 +             .             .             *
9.500E+00  1.500E+01 +             .             .             *
1.000E+01  1.500E+01 +             .             .             *
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

Như bạn thấy, tôi đã dùng lệnh `.plot` trong netlist thay vì lệnh `.print` quen thuộc hơn. Lệnh này tạo ra một đồ thị giả đồ hoạ (pseudo-graphic) các con số trên màn hình máy tính bằng các ký tự văn bản. SPICE vẽ đồ thị sao cho thời gian nằm trên trục tung (đi xuống) và biên độ (điện áp/dòng điện) được vẽ trên trục hoành (phải=nhiều hơn; trái=ít hơn). Hãy để ý cách điện áp tăng (sang phải đồ thị) rất nhanh lúc đầu, rồi chậm dần khi thời gian trôi qua. Dòng điện cũng thay đổi rất nhanh lúc đầu rồi đi ngang khi thời gian trôi qua, nhưng nó đang tiến tới cực tiểu (bên trái thang) trong khi điện áp tiến tới cực đại.

- **ÔN TẬP:**
- Capacitor hoạt động phần nào giống pin secondary cell (secondary-cell) khi gặp thay đổi đột ngột của điện áp đặt vào: ban đầu chúng phản ứng bằng cách tạo ra một dòng điện lớn, dòng điện này giảm dần theo thời gian.
- Một capacitor đã phóng hết điện ban đầu hoạt động như một chỗ ngắn mạch (dòng điện mà không có sụt áp) khi gặp điện áp đặt vào đột ngột. Sau khi nạp đầy tới mức điện áp đó, nó hoạt động như một mạch hở (sụt áp mà không có dòng điện).
- Trong một mạch nạp resistor-capacitor (resistor-capacitor), điện áp capacitor đi từ không lên toàn bộ điện áp nguồn trong khi dòng điện đi từ cực đại xuống không, cả hai biến đều thay đổi nhanh nhất lúc đầu, tiến tới giá trị cuối cùng ngày càng chậm hơn khi thời gian trôi qua.

## 16.3 Đáp ứng quá độ của inductor

Inductor có đặc tính hoàn toàn ngược với capacitor. Trong khi capacitor lưu trữ năng lượng trong *điện* trường (do điện áp giữa hai bản tạo ra), inductor lưu trữ năng lượng trong *từ* trường (do dòng điện qua dây tạo ra). Do đó, trong khi năng lượng lưu trữ trong capacitor cố duy trì một điện áp không đổi trên các cực của nó, năng lượng lưu trữ trong inductor cố duy trì một dòng điện không đổi qua các vòng dây của nó. Vì vậy, inductor chống lại thay đổi dòng điện, và hoạt động hoàn toàn ngược với capacitor, vốn chống lại thay đổi điện áp. Một inductor đã phóng hết điện (không có từ trường), có dòng điện bằng không qua nó, ban đầu sẽ hoạt động như một mạch hở (open-circuit) khi được nối với một nguồn điện áp (vì nó cố duy trì dòng điện bằng không), làm rơi điện áp cực đại trên hai chân của nó. Theo thời gian, dòng điện của inductor tăng lên giá trị cực đại mà mạch cho phép, và điện áp cực giảm tương ứng. Khi điện áp cực của inductor đã giảm tới mức tối thiểu (bằng không với một inductor ”hoàn hảo”), dòng điện sẽ giữ ở mức cực đại, và về cơ bản nó sẽ hoạt động như một chỗ ngắn mạch (short-circuit).

![](images/p515_1.png)

Khi switch vừa đóng, điện áp trên inductor sẽ lập tức nhảy lên bằng điện áp pin (hoạt động như thể là một mạch hở (open-circuit)) và giảm dần về không theo thời gian (cuối cùng hoạt động như thể là một chỗ ngắn mạch (short-circuit)). Điện áp trên inductor được xác định bằng cách tính lượng điện áp đang rơi trên R, với dòng điện qua inductor, rồi lấy điện áp pin trừ đi giá trị điện áp đó để xem còn lại bao nhiêu. Khi switch vừa đóng, dòng điện bằng không, rồi nó tăng theo thời gian cho tới khi bằng điện áp pin chia cho điện trở nối tiếp 1 Ω. Hành vi này hoàn toàn ngược với mạch resistor-capacitor (resistor-capacitor) nối tiếp, nơi dòng điện bắt đầu ở mức cực đại và điện áp capacitor ở mức không. Hãy xem điều này diễn ra thế nào với các giá trị thực:

![](images/p515_2.png)

```
---------------------------------------------
|   Time   | Battery | Inductor  | Current  |
|(seconds) | voltage |  voltage  |          |
|-------------------------------------------|
|    0     |   15 V  |    15 V   |    0     |
|-------------------------------------------|
|   0.5    |   15 V  |  9.098 V  |  5.902 A |
|-------------------------------------------|
|    1     |   15 V  |  5.518 V  |  9.482 A |
|-------------------------------------------|
|    2     |   15 V  |  2.030 V  |  12.97 A |
|-------------------------------------------|
|    3     |   15 V  |  0.747 V  |  14.25 A |
|-------------------------------------------|
|    4     |   15 V  |  0.275 V  |  14.73 A |
|-------------------------------------------|
|    5     |   15 V  |  0.101 V  |  14.90 A |
|-------------------------------------------|
|    6     |   15 V  | 37.181 mV |  14.96 A |
|-------------------------------------------|
|    10    |   15 V  |  0.681 mV |  14.99 A |
---------------------------------------------
```

Cũng như với mạch RC, việc điện áp inductor tiến tới 0 volt và dòng điện tiến tới 15 amp theo thời gian là *tiệm cận* (*asymptotic*). Tuy nhiên, xét về mọi mục đích thực tế, ta có thể nói điện áp inductor cuối cùng sẽ đạt 0 volt và dòng điện cuối cùng sẽ bằng mức cực đại 15 amp.

Một lần nữa, ta có thể dùng chương trình phân tích mạch SPICE để biểu diễn sự suy giảm tiệm cận của điện áp inductor và sự tích tụ của dòng điện inductor dưới dạng đồ thị trực quan hơn (dòng điện inductor được vẽ theo sụt áp trên resistor, dùng resistor làm shunt để đo dòng điện):

```
inductor charging
v1 1 0 dc 15
r1 1 2 1
l1 2 0 1 ic=0
.tran .5 10 uic
.plot tran v(2,0) v(1,2)
.end

legend:
*: v(2)   Inductor voltage
+: v(1,2) Inductor current
time             v(2)
(*+)------------ 0.000E+00     5.000E+00     1.000E+01     1.500E+01
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

0.000E+00  1.500E+01 +             .             .             *
5.000E-01  9.119E+00 .             . +         * .             .
1.000E+00  5.526E+00 .             .*           +.             .
1.500E+00  3.343E+00 .        *    .             .    +        .
2.000E+00  2.026E+00 .     *       .             .       +     .
2.500E+00  1.226E+00 .  *          .             .          +  .
3.000E+00  7.429E-01 . *           .             .           + .
3.500E+00  4.495E-01 .*            .             .            +.
4.000E+00  2.724E-01 .*            .             .            +.
4.500E+00  1.648E-01 *             .             .             +
5.000E+00  9.987E-02 *             .             .             +
5.500E+00  6.042E-02 *             .             .             +
6.000E+00  3.662E-02 *             .             .             +
6.500E+00  2.215E-02 *             .             .             +
7.000E+00  1.343E-02 *             .             .             +
7.500E+00  8.123E-03 *             .             .             +
8.000E+00  4.922E-03 *             .             .             +
8.500E+00  2.978E-03 *             .             .             +
9.000E+00  1.805E-03 *             .             .             +
9.500E+00  1.092E-03 *             .             .             +
1.000E+01  6.591E-04 *             .             .             +
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

```

Hãy để ý cách điện áp giảm (sang trái đồ thị) rất nhanh lúc đầu, rồi chậm dần khi thời gian trôi qua. Dòng điện cũng thay đổi rất nhanh lúc đầu rồi đi ngang khi thời gian trôi qua, nhưng nó đang tiến tới cực đại (bên phải thang) trong khi điện áp tiến tới cực tiểu.

- **ÔN TẬP:**
- Một inductor đã ”phóng hết điện” (không có dòng điện qua nó) ban đầu hoạt động như một mạch hở (sụt áp mà không có dòng điện) khi gặp điện áp đặt vào đột ngột. Sau khi ”nạp” đầy tới mức dòng điện cuối cùng, nó hoạt động như một chỗ ngắn mạch (dòng điện mà không có sụt áp).
- Trong một mạch ”nạp” resistor-inductor (resistor-inductor), dòng điện inductor đi từ không lên giá trị đầy đủ trong khi điện áp đi từ cực đại xuống không, cả hai biến đều thay đổi nhanh nhất lúc đầu, tiến tới giá trị cuối cùng ngày càng chậm hơn khi thời gian trôi qua.

## 16.4 Tính điện áp và dòng điện

Có một cách chắc chắn để tính bất kỳ giá trị nào trong một mạch DC có phần tử phản kháng theo thời gian. Bước đầu tiên là xác định giá trị ban đầu và giá trị cuối cùng của đại lượng mà capacitor hay inductor chống lại thay đổi; tức là, đại lượng mà linh kiện phản kháng đang cố giữ không đổi. Với capacitor, đại lượng này là *điện áp*; với inductor, đại lượng này là *dòng điện*. Khi switch trong mạch đóng (hoặc mở), linh kiện phản kháng sẽ cố duy trì đại lượng đó ở cùng mức như trước khi switch chuyển trạng thái, nên giá trị đó được dùng làm giá trị ”ban đầu”. Giá trị cuối cùng của đại lượng này là giá trị mà đại lượng đó sẽ có sau một khoảng thời gian vô hạn. Có thể xác định giá trị này bằng cách phân tích mạch điện dung như thể capacitor là một mạch hở (open-circuit), và mạch điện cảm như thể inductor là một chỗ ngắn mạch (short-circuit), vì đó là cách các linh kiện này hoạt động khi chúng đã đạt ”nạp đầy”, sau một khoảng thời gian vô hạn.

Bước tiếp theo là tính *hằng số thời gian* (*time constant*) của mạch: khoảng thời gian cần để các giá trị điện áp hay dòng điện thay đổi khoảng 63 phần trăm từ giá trị ban đầu tới giá trị cuối cùng trong một tình huống quá độ. Trong một mạch RC nối tiếp, hằng số thời gian bằng điện trở tổng tính bằng ohm nhân với điện dung tổng tính bằng farad. Với một mạch L/R nối tiếp, nó là điện cảm tổng tính bằng henry chia cho điện trở tổng tính bằng ohm. Trong cả hai trường hợp, hằng số thời gian được biểu diễn theo đơn vị *giây* và được ký hiệu bằng chữ Hy Lạp ”tau” (τ):

![](images/p518_1.png)

Như đã nói trước đây, sự tăng và giảm của các giá trị mạch như điện áp và dòng điện đáp ứng với một quá độ là tiệm cận. Vì vậy, các giá trị bắt đầu thay đổi nhanh ngay sau quá độ và ổn định dần theo thời gian. Nếu vẽ trên đồ thị, sự tiến tới giá trị cuối cùng của điện áp và dòng điện tạo thành các đường cong hàm mũ.

Như đã nói trước đây, một hằng số thời gian là khoảng thời gian cần để bất kỳ giá trị nào trong số này thay đổi khoảng 63 phần trăm từ giá trị ban đầu tới giá trị cuối cùng (sau rốt) của chúng. Cứ mỗi hằng số thời gian, các giá trị này dịch chuyển (gần đúng) 63 phần trăm gần hơn tới đích cuối cùng. Công thức toán học để xác định phần trăm chính xác khá đơn giản:

![](images/p518_2.png)

Chữ *e* là hằng số Euler, xấp xỉ bằng 2.7182818. Nó được rút ra từ các kỹ thuật giải tích, sau khi phân tích bằng toán học sự tiến tới tiệm cận của các giá trị mạch. Sau một khoảng thời gian bằng một hằng số thời gian, phần trăm thay đổi từ giá trị ban đầu tới giá trị cuối cùng là:

![](images/p518_3.png)

Sau một khoảng thời gian bằng hai hằng số thời gian, phần trăm thay đổi từ giá trị ban đầu tới giá trị cuối cùng là:

![](images/p518_4.png)

Sau một khoảng thời gian bằng mười hằng số thời gian, phần trăm là:

![](images/p519_1.png)

Càng nhiều thời gian trôi qua kể từ khi điện áp quá độ từ pin được đặt vào, giá trị mẫu số của phân số càng lớn, làm cho giá trị của cả phân số càng nhỏ, làm cho tổng cuối cùng (1 trừ phân số) tiến tới 1, hay 100 phần trăm.

Ta có thể tạo ra một công thức tổng quát hơn từ công thức này để xác định giá trị điện áp và dòng điện trong các mạch quá độ, bằng cách nhân đại lượng này với hiệu giữa giá trị cuối cùng và giá trị ban đầu của mạch:

![](images/p519_2.png)

Hãy phân tích sự tăng điện áp trên mạch resistor-capacitor (resistor-capacitor) nối tiếp trình bày ở đầu chương.

![](images/p519_3.png)

Hãy để ý rằng ta đang chọn phân tích điện áp vì đó là đại lượng mà capacitor có xu hướng giữ không đổi. Dù công thức hoạt động khá tốt với dòng điện, giá trị ban đầu và cuối cùng của dòng điện thực ra được rút ra từ điện áp của capacitor, nên tính điện áp là cách trực tiếp hơn. Điện trở là 10 kΩ, và điện dung là 100 µF (microfarad). Vì hằng số thời gian (τ) của một mạch RC là tích của điện trở và điện dung, ta có giá trị 1 giây:

![](images/p520_1.png)

Nếu capacitor bắt đầu ở trạng thái phóng hết điện hoàn toàn (0 volt), thì ta có thể dùng giá trị điện áp đó làm giá trị ”ban đầu”. Tất nhiên, giá trị cuối cùng sẽ là điện áp pin (15 volt). Công thức tổng quát cho điện áp capacitor trong mạch này trông như sau:

![](images/p520_2.png)

Vậy, sau 7.25 giây đặt điện áp qua switch đã đóng, điện áp capacitor của ta sẽ đã tăng thêm:

![](images/p520_3.png)

Vì ta bắt đầu ở điện áp capacitor 0 volt, mức tăng 14.989 volt này có nghĩa là ta có 14.989 volt sau 7.25 giây.

Cùng công thức đó cũng dùng được để xác định dòng điện trong mạch đó. Vì ta biết một capacitor đã phóng hết điện ban đầu hoạt động như một chỗ ngắn mạch (short-circuit), dòng điện ban đầu sẽ là lượng cực đại có thể: 15 volt (từ pin) chia cho 10 kΩ (sự cản trở duy nhất đối với dòng điện trong mạch lúc ban đầu):

![](images/p520_4.png)

Ta cũng biết rằng dòng điện cuối cùng sẽ bằng không, vì capacitor cuối cùng sẽ hoạt động như một mạch hở (open-circuit), nghĩa là cuối cùng sẽ không có electron nào chảy trong mạch. Giờ ta đã biết cả giá trị dòng điện ban đầu lẫn cuối cùng, ta có thể dùng công thức tổng quát để xác định dòng điện sau 7.25 giây kể từ khi đóng switch trong cùng mạch RC đó:

![](images/p521_1.png)

Hãy để ý rằng con số có được cho thay đổi là âm, không phải dương! Điều này cho ta biết dòng điện đã *giảm* thay vì tăng theo thời gian. Vì ta bắt đầu ở dòng điện 1.5 mA, mức giảm này (-1.4989 mA) có nghĩa là ta có 0.001065 mA (1.065 µA) sau 7.25 giây.

Ta cũng có thể xác định dòng điện mạch ở thời điểm time=7.25 giây bằng cách lấy điện áp pin (15 volt) trừ điện áp capacitor (14.989 volt) để có sụt áp trên resistor 10 kΩ, rồi tính dòng điện qua resistor (và cả mạch nối tiếp) bằng Ohm’s Law (I=E/R). Cách nào thì ta cũng sẽ có cùng đáp số:

![](images/p521_2.png)

Công thức hằng số thời gian tổng quát cũng hoạt động tốt để phân tích mạch điện cảm. Hãy áp dụng nó cho mạch L/R ví dụ ở đầu chương:

![](images/p521_3.png)

Với điện cảm 1 henry và điện trở nối tiếp 1 Ω, hằng số thời gian của ta bằng 1 giây:

![](images/p521_4.png)

Vì đây là một mạch điện cảm, và ta biết inductor chống lại thay đổi dòng điện, ta sẽ lập công thức hằng số thời gian cho giá trị dòng điện ban đầu và cuối cùng. Nếu ta bắt đầu với switch ở vị trí mở, dòng điện sẽ bằng không, nên không là giá trị dòng điện ban đầu của ta. Sau khi switch được để đóng một thời gian dài, dòng điện sẽ ổn định ở giá trị cuối cùng, bằng điện áp nguồn chia cho điện trở tổng của mạch (I=E/R), tức 15 amp trong trường hợp mạch này.

Nếu ta muốn xác định giá trị dòng điện ở 3.5 giây, ta sẽ áp dụng công thức hằng số thời gian tổng quát như sau:

![](images/p522_1.png)

Vì dòng điện ban đầu của ta bằng không, điều này cho ta dòng điện mạch 14.547 amp ở thời điểm 3.5 giây.

Việc xác định điện áp trong một mạch điện cảm tốt nhất là tính dòng điện mạch trước rồi tính sụt áp trên các điện trở để tìm phần còn lại rơi trên inductor. Với chỉ một resistor trong mạch ví dụ (có giá trị 1 Ω), việc này khá dễ:

![](images/p522_2.png)

Lấy điện áp pin 15 volt trừ đi giá trị này, còn lại 0.453 volt trên inductor ở thời điểm time=3.5 giây.

![](images/p522_3.png)

- **ÔN TẬP:**
- Công thức hằng số thời gian tổng quát:
- ![](images/p523_1.png)
- Để phân tích một mạch RC hay L/R, hãy làm theo các bước sau:
- (1): Xác định hằng số thời gian của mạch (RC hay L/R).
- (2): Xác định đại lượng cần tính (đại lượng mà sự thay đổi của nó bị linh kiện phản kháng chống lại trực tiếp. Với capacitor đó là điện áp; với inductor đó là dòng điện).
- (3): Xác định giá trị ban đầu và giá trị cuối cùng của đại lượng đó.
- (4): Điền tất cả các giá trị này (Cuối cùng, Ban đầu, thời gian, hằng số thời gian) vào công thức hằng số thời gian tổng quát và giải tìm *thay đổi* của đại lượng.
- (5): Nếu giá trị ban đầu bằng không, thì giá trị thực tại thời điểm đã định bằng thay đổi tính được từ công thức tổng quát. Nếu không, cộng thay đổi vào giá trị ban đầu để biết bạn đang ở đâu.

## 16.5 Tại sao là L/R mà không phải LR?

Học viên điện tử mới thường thấy khó hiểu tại sao phép tính hằng số thời gian (time-constant) cho mạch điện cảm lại khác với mạch điện dung. Với một mạch resistor-capacitor (resistor-capacitor), hằng số thời gian (tính bằng giây) được tính từ tích (phép nhân) của điện trở tính bằng ohm và điện dung tính bằng farad: τ=RC. Tuy nhiên, với một mạch resistor-inductor (resistor-inductor), hằng số thời gian được tính từ thương (phép chia) của điện cảm tính bằng henry cho điện trở tính bằng ohm: τ=L/R.

Sự khác biệt trong cách tính này có ảnh hưởng sâu sắc tới việc phân tích *định tính* đáp ứng của mạch quá độ. Mạch resistor-capacitor (Resistor-capacitor) đáp ứng nhanh hơn với điện trở thấp và chậm hơn với điện trở cao; mạch resistor-inductor (resistor-inductor) thì ngược lại, đáp ứng nhanh hơn với điện trở cao và chậm hơn với điện trở thấp. Trong khi mạch điện dung có vẻ không gây khó khăn trực giác gì cho học viên mới, mạch điện cảm có xu hướng khó hiểu hơn.

Chìa khoá để hiểu các mạch quá độ là nắm vững khái niệm truyền năng lượng và bản chất điện của nó. Cả capacitor và inductor đều có khả năng lưu trữ một lượng năng lượng, capacitor lưu trữ năng lượng trong môi trường điện trường còn inductor lưu trữ năng lượng trong môi trường từ trường. Việc lưu trữ năng lượng tĩnh điện của capacitor biểu hiện ở xu hướng duy trì điện áp không đổi trên các cực. Việc lưu trữ năng lượng điện từ của inductor biểu hiện ở xu hướng duy trì dòng điện không đổi qua nó.

Hãy xét điều gì xảy ra với mỗi linh kiện phản kháng này trong điều kiện *phóng điện*: tức là, khi năng lượng đang được giải phóng khỏi capacitor hay inductor để được resistor tiêu tán dưới dạng nhiệt:

![](images/p524_1.png)

Trong cả hai trường hợp, nhiệt do resistor tiêu tán tạo thành năng lượng *rời khỏi* mạch, và do đó linh kiện phản kháng mất dần nguồn dự trữ năng lượng theo thời gian, dẫn tới sự giảm đo được của điện áp (capacitor) hoặc dòng điện (inductor) thể hiện trên đồ thị. Power do resistor tiêu tán càng nhiều, tác dụng phóng điện này xảy ra càng nhanh, vì theo định nghĩa power là tốc độ truyền năng lượng theo thời gian.

Do đó, hằng số thời gian của một mạch quá độ sẽ phụ thuộc vào điện trở của mạch. Tất nhiên, nó cũng phụ thuộc vào kích thước (khả năng lưu trữ) của linh kiện phản kháng, nhưng vì quan hệ giữa điện trở và hằng số thời gian là vấn đề của phần này, ta sẽ tập trung vào ảnh hưởng của riêng điện trở. Hằng số thời gian của một mạch sẽ nhỏ hơn (tốc độ phóng điện nhanh hơn) nếu giá trị điện trở sao cho tối đa hoá power tiêu tán (tốc độ chuyển năng lượng thành nhiệt). Với một mạch điện dung, nơi năng lượng lưu trữ biểu hiện dưới dạng điện áp, điều này có nghĩa là resistor phải có giá trị điện trở thấp để tối đa hoá dòng điện với bất kỳ lượng điện áp nào (điện áp cho trước nhân dòng điện cao bằng power cao). Với một mạch điện cảm, nơi năng lượng lưu trữ biểu hiện dưới dạng dòng điện, điều này có nghĩa là resistor phải có giá trị điện trở cao để tối đa hoá sụt áp với bất kỳ lượng dòng điện nào (dòng điện cho trước nhân điện áp cao bằng power cao).

Điều này có thể được hiểu theo cách tương tự bằng cách xét việc lưu trữ năng lượng điện dung và điện cảm theo ngôn ngữ cơ học. Capacitor, lưu trữ năng lượng theo kiểu tĩnh điện, là nơi chứa *thế năng* (*potential energy*). Inductor, lưu trữ năng lượng theo kiểu điện từ (điện *động*, electro*dynamically*), là nơi chứa *động năng* (*kinetic energy*). Theo ngôn ngữ cơ học, thế năng có thể được minh hoạ bằng một khối lượng được treo, còn động năng có thể được minh hoạ bằng một khối lượng đang chuyển động. Hãy xét hình minh hoạ sau như một phép tương tự cho capacitor:

![](images/p525_1.png)

Chiếc xe đẩy, đậu ở đỉnh dốc, có thế năng do ảnh hưởng của trọng lực và vị trí cao của nó trên đồi. Nếu ta coi hệ thống phanh của xe tương tự điện trở của hệ thống và chính chiếc xe là capacitor, giá trị điện trở nào sẽ giúp giải phóng nhanh thế năng đó? Tất nhiên, điện trở tối thiểu (không phanh) sẽ làm giảm độ cao của xe nhanh nhất! Không có tác dụng phanh nào, xe sẽ tự do lăn xuống dốc, do đó tiêu hao thế năng đó khi mất độ cao. Với tác dụng phanh tối đa (phanh được hãm chặt), xe sẽ không chịu lăn (hoặc sẽ lăn rất chậm) và nó sẽ giữ thế năng trong một thời gian dài. Tương tự, một mạch điện dung sẽ phóng điện nhanh nếu điện trở của nó thấp và phóng điện chậm nếu điện trở của nó cao.

Giờ hãy xét một phép tương tự cơ học cho inductor, cho thấy năng lượng lưu trữ của nó ở dạng động năng:

![](images/p525_2.png)

Lần này xe đẩy ở trên mặt đất bằng, đang chuyển động. Năng lượng của nó là động năng (chuyển động), không phải thế năng (độ cao). Một lần nữa nếu ta coi hệ thống phanh của xe tương tự điện trở mạch và chính chiếc xe là inductor, giá trị điện trở nào sẽ giúp giải phóng nhanh động năng đó? Tất nhiên, điện trở tối đa (tác dụng phanh tối đa) sẽ làm nó chậm lại nhanh nhất! Với tác dụng phanh tối đa, xe sẽ nhanh chóng dừng hẳn, do đó tiêu hao động năng khi chậm lại. Không có tác dụng phanh nào, xe sẽ được tự do lăn mãi (trừ khi có các nguồn ma sát khác như lực cản khí động học và lực cản lăn), và nó sẽ giữ động năng trong một thời gian dài. Tương tự, một mạch điện cảm sẽ phóng điện nhanh nếu điện trở của nó cao và phóng điện chậm nếu điện trở của nó thấp.

Hy vọng phần giải thích này làm sáng tỏ hơn chủ đề hằng số thời gian và điện trở, và tại sao quan hệ giữa hai đại lượng là ngược nhau với mạch điện dung và mạch điện cảm.

## 16.6 Tính điện áp và dòng điện phức tạp

Có những trường hợp bạn có thể cần phân tích một mạch DC có phần tử phản kháng khi giá trị điện áp và dòng điện ban đầu không ứng với trạng thái ”phóng hết điện” hoàn toàn. Nói cách khác, capacitor có thể bắt đầu ở trạng thái nạp một phần (partially-charged) thay vì bắt đầu ở không volt, và một inductor có thể bắt đầu với một lượng dòng điện đã chạy qua nó, thay vì bằng không như ta đã giả định tới giờ. Lấy mạch này làm ví dụ, bắt đầu với switch mở và kết thúc với switch ở vị trí đóng:

![](images/p526_1.png)

Vì đây là một mạch điện cảm, ta sẽ bắt đầu phân tích bằng cách xác định giá trị ban đầu và cuối cùng của *dòng điện*. Bước này cực kỳ quan trọng khi phân tích mạch điện cảm, vì chỉ có thể biết *điện áp* ban đầu và cuối cùng sau khi đã xác định dòng điện! Khi switch mở (điều kiện ban đầu), có điện trở tổng (nối tiếp) 3 Ω, giới hạn dòng điện cuối cùng trong mạch ở 5 amp:

![](images/p526_2.png)

Vậy, ngay cả trước khi switch đóng, ta đã có dòng điện 5 amp qua inductor, thay vì bắt đầu từ 0 amp như trong ví dụ inductor trước. Khi switch đóng (điều kiện cuối cùng), resistor 1 Ω bị nối tắt (đi vòng), làm điện trở tổng của mạch đổi thành 2 Ω. Khi switch đóng, giá trị cuối cùng của dòng điện qua inductor khi đó sẽ là:

![](images/p526_3.png)

Vậy, inductor trong mạch này có dòng điện ban đầu 5 amp và dòng điện cuối cùng 7.5 amp. Vì quá trình ”định thời” sẽ diễn ra trong thời gian switch đóng và R<sub>2</sub> bị nối tắt, ta cần tính hằng số thời gian từ L<sub>1</sub> và R<sub>1</sub>: 1 Henry chia cho 2 Ω, tức τ = 1/2 giây. Với các giá trị này, ta có thể tính điều gì sẽ xảy ra với dòng điện theo thời gian. Điện áp trên inductor sẽ được tính bằng cách nhân dòng điện với 2 (để có điện áp trên resistor 2 Ω), rồi lấy 15 volt trừ đi giá trị đó để xem còn lại bao nhiêu. Nếu bạn nhận ra rằng điện áp trên inductor bắt đầu ở 5 volt (khi switch vừa đóng) và giảm dần về 0 volt theo thời gian, bạn cũng có thể dùng các con số này làm giá trị ban đầu/cuối cùng trong công thức tổng quát và rút ra cùng kết quả:

![](images/p527_1.png)

```
---------------------------------------------
|   Time   | Battery | Inductor  | Current  |
|(seconds) | voltage |  voltage  |          |
|-------------------------------------------|
|    0     |   15 V  |    5 V    |    5 A   |
|-------------------------------------------|
|   0.1    |   15 V  |  4.094 V  |  5.453 A |
|-------------------------------------------|
|   0.25   |   15 V  |  3.033 V  |  5.984 A |
|-------------------------------------------|
|   0.5    |   15 V  |  1.839 V  |  6.580 A |
|-------------------------------------------|
|    1     |   15 V  |  0.677 V  |  7.162 A |
|-------------------------------------------|
|    2     |   15 V  |  0.092 V  |  7.454 A |
|-------------------------------------------|
|    3     |   15 V  |  0.012 V  |  7.494 A |
---------------------------------------------
```

## 16.7 Mạch phức tạp

Ta làm gì nếu gặp một mạch phức tạp hơn các cấu hình nối tiếp đơn giản đã thấy tới giờ? Lấy mạch này làm ví dụ:

![](images/p528_1.png)

Công thức hằng số thời gian đơn giản (τ=RC) dựa trên một điện trở nối tiếp đơn giản nối với capacitor. Cũng vậy, công thức hằng số thời gian cho mạch điện cảm (τ=L/R) cũng dựa trên giả định một điện trở nối tiếp đơn giản. Vậy, ta có thể làm gì trong một tình huống như thế này, khi các resistor được nối theo kiểu nối tiếp-song song (series-parallel) với capacitor (hay inductor)?

Câu trả lời đến từ những gì ta đã học về phân tích mạng. Thevenin’s Theorem cho ta biết ta có thể rút gọn *bất kỳ* mạch tuyến tính nào thành tương đương gồm một nguồn điện áp, một điện trở nối tiếp và một linh kiện load qua vài bước đơn giản. Để áp dụng Thevenin’s Theorem cho tình huống này, ta sẽ coi linh kiện phản kháng (trong mạch ví dụ trên là capacitor) là load và tạm thời gỡ nó khỏi mạch để tìm điện áp Thevenin và điện trở Thevenin. Sau đó, khi đã xác định được các giá trị mạch tương đương Thevenin, ta sẽ nối lại (re-connect) capacitor và giải các giá trị điện áp hay dòng điện theo thời gian như đã làm tới giờ.

Sau khi xác định capacitor là ”load”, ta gỡ nó khỏi mạch và giải điện áp trên các cực load (tất nhiên giả định switch đóng):

![](images/p528_2.png)

Bước phân tích này cho ta biết điện áp trên các cực load (giống điện áp trên resistor R<sub>2</sub>) sẽ là 1.8182 volt khi không nối load. Suy nghĩ một chút, hẳn sẽ rõ rằng đây sẽ là điện áp cuối cùng trên capacitor, vì một capacitor đã nạp đầy (fully-charged) hoạt động như một mạch hở, lấy dòng điện bằng không. Ta sẽ dùng giá trị điện áp này làm điện áp nguồn của mạch tương đương Thevenin.

Giờ, để giải điện trở Thevenin, ta cần loại bỏ mọi nguồn điện trong mạch ban đầu và tính điện trở khi nhìn từ các cực load:

![](images/p529_1.png)

Vẽ lại (Re-drawing) mạch thành một tương đương Thevenin, ta được:

![](images/p529_2.png)

Hằng số thời gian của mạch này sẽ bằng điện trở Thevenin nhân với điện dung (τ=RC). Với các giá trị trên, ta tính được:

![](images/p529_3.png)

Giờ ta có thể giải điện áp trên capacitor trực tiếp bằng công thức hằng số thời gian tổng quát. Hãy tính cho giá trị 60 millisecond. Vì đây là công thức điện dung, ta sẽ lập phép tính cho điện áp:

![](images/p530_1.png)

Một lần nữa, vì giá trị ban đầu của điện áp capacitor được giả định bằng không, điện áp thực trên capacitor ở 60 millisecond bằng lượng thay đổi điện áp tính từ không, tức 1.3325 volt.

Ta có thể tiến thêm một bước và chứng minh sự tương đương giữa mạch RC Thevenin và mạch ban đầu bằng phân tích trên máy tính. Tôi sẽ dùng chương trình phân tích SPICE để chứng minh điều này:

```
Comparison RC analysis
* first, the netlist for the original circuit:
v1 1 0 dc 20
r1 1 2 2k
r2 2 3 500
r3 3 0 3k
c1 2 3 100u ic=0
* then, the netlist for the thevenin equivalent:
v2 4 0 dc 1.818182
r4 4 5 454.545
c2 5 0 100u ic=0
* now, we analyze for a transient, sampling every .005 seconds
* over a time period of .37 seconds total, printing a list of
* values for voltage across the capacitor in the original
* circuit (between modes 2 and 3) and across the capacitor in
* the thevenin equivalent circuit (between nodes 5 and 0)
.tran .005 0.37 uic
.print tran v(2,3) v(5,0)
.end

time          v(2,3)      v(5)
0.000E+00     4.803E-06   4.803E-06
5.000E-03     1.890E-01   1.890E-01
1.000E-02     3.580E-01   3.580E-01
1.500E-02     5.082E-01   5.082E-01
2.000E-02     6.442E-01   6.442E-01
2.500E-02     7.689E-01   7.689E-01
3.000E-02     8.772E-01   8.772E-01
3.500E-02     9.747E-01   9.747E-01
4.000E-02     1.064E+00   1.064E+00
4.500E-02     1.142E+00   1.142E+00
5.000E-02     1.212E+00   1.212E+00
5.500E-02     1.276E+00   1.276E+00
6.000E-02     1.333E+00   1.333E+00
6.500E-02     1.383E+00   1.383E+00
7.000E-02     1.429E+00   1.429E+00
7.500E-02     1.470E+00   1.470E+00
8.000E-02     1.505E+00   1.505E+00
8.500E-02     1.538E+00   1.538E+00
9.000E-02     1.568E+00   1.568E+00
9.500E-02     1.594E+00   1.594E+00
1.000E-01     1.617E+00   1.617E+00
1.050E-01     1.638E+00   1.638E+00
1.100E-01     1.657E+00   1.657E+00
1.150E-01     1.674E+00   1.674E+00
1.200E-01     1.689E+00   1.689E+00
1.250E-01     1.702E+00   1.702E+00
1.300E-01     1.714E+00   1.714E+00
1.350E-01     1.725E+00   1.725E+00
1.400E-01     1.735E+00   1.735E+00
1.450E-01     1.744E+00   1.744E+00
1.500E-01     1.752E+00   1.752E+00
1.550E-01     1.758E+00   1.758E+00
1.600E-01     1.765E+00   1.765E+00
1.650E-01     1.770E+00   1.770E+00
1.700E-01     1.775E+00   1.775E+00
1.750E-01     1.780E+00   1.780E+00
1.800E-01     1.784E+00   1.784E+00
1.850E-01     1.787E+00   1.787E+00
1.900E-01     1.791E+00   1.791E+00
1.950E-01     1.793E+00   1.793E+00
2.000E-01     1.796E+00   1.796E+00
2.050E-01     1.798E+00   1.798E+00
2.100E-01     1.800E+00   1.800E+00
2.150E-01     1.802E+00   1.802E+00
2.200E-01     1.804E+00   1.804E+00
2.250E-01     1.805E+00   1.805E+00
2.300E-01     1.807E+00   1.807E+00
2.350E-01     1.808E+00   1.808E+00
2.400E-01     1.809E+00   1.809E+00
2.450E-01     1.810E+00   1.810E+00
2.500E-01     1.811E+00   1.811E+00
2.550E-01     1.812E+00   1.812E+00
2.600E-01     1.812E+00   1.812E+00
2.650E-01     1.813E+00   1.813E+00
2.700E-01     1.813E+00   1.813E+00
2.750E-01     1.814E+00   1.814E+00
2.800E-01     1.814E+00   1.814E+00
2.850E-01     1.815E+00   1.815E+00
2.900E-01     1.815E+00   1.815E+00
2.950E-01     1.815E+00   1.815E+00
3.000E-01     1.816E+00   1.816E+00
3.050E-01     1.816E+00   1.816E+00
3.100E-01     1.816E+00   1.816E+00
3.150E-01     1.816E+00   1.816E+00
3.200E-01     1.817E+00   1.817E+00
3.250E-01     1.817E+00   1.817E+00
3.300E-01     1.817E+00   1.817E+00
3.350E-01     1.817E+00   1.817E+00
3.400E-01     1.817E+00   1.817E+00
3.450E-01     1.817E+00   1.817E+00
3.500E-01     1.817E+00   1.817E+00
3.550E-01     1.817E+00   1.817E+00
3.600E-01     1.818E+00   1.818E+00
3.650E-01     1.818E+00   1.818E+00
3.700E-01     1.818E+00   1.818E+00
```

Ở mọi bước trong suốt quá trình phân tích, các capacitor trong hai mạch (mạch ban đầu so với mạch tương đương Thevenin) đều có điện áp bằng nhau, do đó chứng minh sự tương đương của hai mạch.

- **ÔN TẬP:**
- Để phân tích một mạch RC hay L/R phức tạp hơn mạch nối tiếp đơn giản, hãy chuyển mạch thành một tương đương Thevenin bằng cách coi linh kiện phản kháng (capacitor hay inductor) là ”load” và rút gọn mọi thứ còn lại thành một mạch tương đương gồm một nguồn điện áp và một resistor nối tiếp. Sau đó, phân tích điều xảy ra theo thời gian bằng công thức hằng số thời gian tổng quát.

## 16.8 Giải tìm thời gian chưa biết

Đôi khi cần xác định khoảng thời gian một mạch phản kháng sẽ cần để đạt tới một giá trị định trước. Điều này đặc biệt đúng trong những trường hợp ta đang thiết kế một mạch RC hay L/R để thực hiện một chức năng định thời chính xác. Để tính điều này, ta cần sửa đổi ”công thức hằng số thời gian tổng quát”. Công thức ban đầu trông như sau:

![](images/p532_1.png)

Tuy nhiên, ta muốn giải tìm thời gian, không phải lượng thay đổi. Để làm vậy, ta biến đổi đại số công thức sao cho thời gian đứng riêng một mình ở một vế của dấu bằng, mọi thứ còn lại ở vế kia:

![](images/p533_1.png)

Ký hiệu *ln* ngay bên phải số hạng hằng số thời gian là hàm *logarit tự nhiên* (*natural logarithm*): phép ngược hoàn toàn của việc lấy luỹ thừa của *e*. Thực ra, hai hàm (luỹ thừa của e và logarit tự nhiên) có thể được liên hệ như sau:

Nếu e<sup>x</sup> = a, thì ln a = x.

Nếu e<sup>x</sup> = a, thì logarit tự nhiên của a sẽ cho bạn x: số mũ mà *e* phải được nâng lên để tạo ra *a*.

Hãy xem tất cả điều này hoạt động thế nào trên một mạch ví dụ thực. Lấy cùng mạch resistor-capacitor (resistor-capacitor) ở đầu chương, ta có thể làm ”ngược” từ các giá trị điện áp đã xác định trước đó để tìm xem mất bao lâu để đạt tới đó.

![](images/p533_2.png)

Hằng số thời gian vẫn như cũ: 1 giây (10 kΩ nhân 100 µF), và các giá trị ban đầu/cuối cùng cũng không đổi (E<sub>C</sub> = 0 volt ban đầu và 15 volt cuối cùng). Theo bảng ở đầu chương, capacitor sẽ được nạp tới 12.970 volt vào cuối 2 giây. Hãy điền 12.970 volt làm ”Thay đổi” (”Change”) cho công thức mới và xem ta có ra đáp số 2 giây không:

![](images/p534_1.png)

Quả thực, ta có giá trị 2 giây cho thời gian cần để đi từ 0 tới 12.970 volt trên capacitor. Biến thể này của công thức hằng số thời gian tổng quát sẽ hoạt động với mọi mạch điện dung và điện cảm, cả ”nạp” lẫn ”phóng điện”, với điều kiện các giá trị hằng số thời gian, Ban đầu (Start), Cuối cùng (Final) và Thay đổi (Change) được xác định đúng từ trước. Hãy nhớ, bước quan trọng nhất khi giải những bài toán này là thiết lập (set-up) ban đầu. Sau đó, chỉ còn là bấm thật nhiều nút (button-pushing) trên máy tính!

- **ÔN TẬP:**
- Để xác định thời gian cần để một mạch RC hay L/R đạt tới một giá trị điện áp hay dòng điện nhất định, bạn sẽ phải sửa đổi công thức hằng số thời gian tổng quát để giải tìm *thời gian* thay vì *thay đổi*.
- ![](images/p534_2.png)
- Hàm toán học để đảo ngược một số mũ của ”e” là logarit tự nhiên (ln), có sẵn trên bất kỳ máy tính khoa học nào.

## 16.9 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).
