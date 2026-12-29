# Chương 1: CÁC HỆ ĐẾM (NUMERATION SYSTEMS)

*”Có ba loại người: những người biết đếm, và những người không biết đếm.”* **Khuyết danh**

## 1.1 Số và ký hiệu

Việc biểu diễn các đại lượng số là điều mà chúng ta thường coi là hiển nhiên. Điều này vừa tốt vừa không tốt trong việc học điện tử. Tốt ở chỗ chúng ta đã quen với việc sử dụng và thao tác với các con số trong rất nhiều phép tính dùng để phân tích mạch điện tử. Mặt khác, hệ thống ký hiệu cụ thể mà ta được dạy từ tiểu học trở đi lại *không* phải là hệ thống được dùng bên trong các thiết bị tính toán điện tử hiện đại, và việc học bất kỳ hệ thống ký hiệu nào khác đòi hỏi phải xem xét lại (re-examination) một số giả định đã ăn sâu.

Trước hết, ta phải phân biệt sự khác nhau giữa con số và các ký hiệu ta dùng để biểu diễn con số. Một *số* là một đại lượng toán học, trong điện tử thường gắn với một đại lượng vật lý như điện áp, dòng điện hay điện trở. Có nhiều loại số khác nhau. Dưới đây chỉ là vài loại, để làm ví dụ:

```
WHOLE NUMBERS:
1, 2, 3, 4, 5, 6, 7, 8, 9 . . .
INTEGERS:
-4, -3, -2, -1, 0, 1, 2, 3, 4 . . .
```

```
IRRATIONAL NUMBERS:
π (approx. 3.1415927), e (approx. 2.718281828),
square root of any prime
```

```
REAL NUMBERS:
(All one-dimensional numerical values, negative and positive,
including zero, whole, integer, and irrational numbers)
```

```
COMPLEX NUMBERS:
3 - j4 ,  34.5 ∠ 20°
```

Các loại số khác nhau có những ứng dụng khác nhau trong thế giới vật lý. Số tự nhiên dùng tốt cho việc đếm các vật rời rạc, chẳng hạn số resistor trong một mạch. Số nguyên cần đến khi phải có các giá trị âm tương ứng của số tự nhiên. Số vô tỷ là những số không thể biểu diễn chính xác dưới dạng tỷ số của hai số nguyên, và tỷ số giữa chu vi một hình tròn hoàn hảo với đường kính của nó (π) là một ví dụ vật lý tốt cho điều này. Các đại lượng không nguyên (non-integer) của điện áp, dòng điện và điện trở mà ta quen xử lý trong mạch DC có thể được biểu diễn bằng số thực, ở dạng phân số hoặc thập phân. Tuy nhiên, khi phân tích mạch AC, số thực không nắm bắt được bản chất kép gồm độ lớn và góc pha, nên ta chuyển sang dùng số phức ở dạng chữ nhật hoặc dạng cực.

Nếu muốn dùng các con số để hiểu các quá trình trong thế giới vật lý, đưa ra các dự đoán khoa học, hay cân đối sổ séc của mình, ta phải có cách ký hiệu chúng. Nói cách khác, ta có thể biết mình có bao nhiêu tiền trong tài khoản séc, nhưng để ghi lại nó, ta cần có một hệ thống nào đó để ký hiệu đại lượng ấy trên giấy, hoặc ở một dạng khác để lưu giữ (record-keeping) và theo dõi. Có hai cách cơ bản để làm việc này: analog và digital. Với biểu diễn analog, đại lượng được ký hiệu theo cách có thể chia nhỏ vô hạn. Với biểu diễn digital, đại lượng được ký hiệu theo cách đóng gói thành từng phần rời rạc.

Có lẽ bạn đã quen với một cách biểu diễn analog của tiền bạc mà không nhận ra nó là gì. Bạn đã bao giờ thấy một tấm áp phích gây quỹ (fund-raising) có vẽ một cái nhiệt kế, trong đó chiều cao của cột đỏ cho biết số tiền đã quyên góp được cho mục đích ấy chưa? Càng quyên được nhiều tiền, cột mực đỏ trên tấm áp phích càng cao.

![](images/p012_1.png)

Đây là một ví dụ về biểu diễn analog của một con số. Không có giới hạn thực sự nào về mức độ chia nhỏ chiều cao của cột ấy để ký hiệu số tiền trong tài khoản. Thay đổi chiều cao của cột là việc có thể làm mà không làm thay đổi bản chất của nó. Chiều dài là một đại lượng vật lý có thể chia nhỏ tuỳ ý, không có giới hạn thực tế nào. Thước loga (slide rule) là một dụng cụ cơ khí dùng chính đại lượng vật lý đó – chiều dài – để biểu diễn các con số và giúp thực hiện phép tính số học với hai hay nhiều số cùng lúc. Nó cũng là một dụng cụ analog.

Mặt khác, một biểu diễn *digital* của cùng số tiền ấy, viết bằng các ký hiệu chuẩn (đôi khi gọi là ký số (ciphers)), trông như thế này:

```
$35,955.38
```

Không giống tấm áp phích ”nhiệt kế” với cột đỏ, các ký tự ký hiệu ở trên không thể chia nhỏ được: tổ hợp ký số cụ thể ấy đại diện cho một đại lượng và chỉ một đại lượng mà thôi. Nếu có thêm tiền vào tài khoản (+ $40.12), phải dùng những ký hiệu khác để biểu diễn số dư mới ($35,995.50), hoặc ít nhất cũng là cùng các ký hiệu ấy nhưng sắp xếp theo kiểu khác. Đây là một ví dụ về biểu diễn digital. Đối trọng của thước loga (analog) cũng là một dụng cụ digital: bàn tính, với các hạt được gạt qua lại trên các thanh để ký hiệu các đại lượng số:

![](images/p013_1.png)

Hãy so sánh hai phương pháp biểu diễn số này:

```
ANALOG                              DIGITAL
------------------------------------------------------------------
Intuitively understood  ----------- Requires training to interpret
Infinitely divisible -------------- Discrete
Prone to errors of precision ------ Absolute precision
```

Việc diễn giải các ký hiệu số là điều chúng ta thường coi là hiển nhiên, vì nó đã được dạy cho chúng ta trong nhiều năm. Tuy nhiên, nếu bạn thử truyền đạt số lượng của một thứ gì đó cho một người không biết chữ số thập phân, người đó vẫn có thể hiểu được biểu đồ nhiệt kế đơn giản!

Các phép so sánh chia nhỏ vô hạn so với rời rạc và độ chính xác thực ra là hai mặt (flip-sides) của cùng một đồng xu. Việc biểu diễn digital gồm các ký hiệu riêng lẻ, rời rạc (chữ số thập phân và hạt bàn tính) tất yếu có nghĩa là nó sẽ có thể ký hiệu các đại lượng theo những bước chính xác. Mặt khác, một biểu diễn analog (như chiều dài của thước loga) không gồm các bước riêng lẻ, mà là một dải chuyển động liên tục. Khả năng của thước loga mô tả một đại lượng số với độ phân giải vô hạn là một sự đánh đổi (trade-off) với sự thiếu chính xác. Nếu thước loga bị va chạm, một sai số sẽ xuất hiện trong biểu diễn của con số đã được ”nhập” vào nó. Tuy nhiên, bàn tính phải bị va mạnh hơn nhiều thì các hạt mới bị xô hẳn khỏi vị trí (đủ để biểu diễn một con số khác).

Xin đừng hiểu sai sự khác biệt về độ chính xác này mà nghĩ rằng biểu diễn digital nhất thiết *chính xác* hơn analog. Một chiếc đồng hồ digital không có nghĩa là nó sẽ luôn chỉ giờ chính xác hơn đồng hồ analog, mà chỉ có nghĩa là việc *đọc* màn hình của nó ít mơ hồ hơn.

Tính chia nhỏ được của biểu diễn analog so với digital có thể được làm rõ thêm khi nói về việc biểu diễn số vô tỷ. Các số như π được gọi là vô tỷ, vì chúng không thể biểu diễn chính xác dưới dạng phân số của các số nguyên. Mặc dù trước đây có thể bạn đã học rằng phân số 22/7 có thể dùng thay π trong tính toán, đó chỉ là một giá trị gần đúng. Con số ”pi” thực sự không thể được biểu diễn chính xác bằng bất kỳ số chữ số thập phân hữu hạn, hay có giới hạn, nào. Các chữ số của π kéo dài mãi mãi:

```
3.1415926535897932384 . . . . .
```

Ít nhất về lý thuyết, ta có thể đặt thước loga (hoặc thậm chí một cột nhiệt kế) sao cho biểu diễn hoàn hảo số π, vì các ký hiệu analog không có giới hạn tối thiểu nào về mức độ có thể tăng hoặc giảm. Nếu thước loga của tôi chỉ 3.141593 thay vì 3.141592654, tôi có thể gạt thanh trượt thêm một chút (hoặc bớt một chút) để đến gần hơn nữa. Tuy nhiên, với biểu diễn digital, như với bàn tính, tôi sẽ cần thêm thanh (vị trí giữ chỗ, hay chữ số) để biểu diễn π với độ chính xác cao hơn. Một bàn tính 10 thanh đơn giản là không thể biểu diễn quá 10 chữ số của số π, dù tôi có gạt các hạt thế nào đi nữa. Để biểu diễn π một cách hoàn hảo, bàn tính sẽ phải có vô số hạt và thanh! Dĩ nhiên, cái giá phải trả là giới hạn thực tế trong việc điều chỉnh và đọc các ký hiệu analog. Nói một cách thực tế, không ai có thể đọc thang chia của thước loga tới chữ số thứ 10, vì các vạch trên thang quá thô và thị lực con người quá hạn chế. Ngược lại, bàn tính có thể được đặt và đọc mà không có bất kỳ sai sót diễn giải nào.

Hơn nữa, các ký hiệu analog cần có một chuẩn nào đó để so sánh nhằm diễn giải chính xác. Thước loga có các vạch in dọc theo chiều dài thanh trượt để chuyển chiều dài thành các đại lượng chuẩn. Ngay cả biểu đồ nhiệt kế cũng có các chữ số ghi dọc chiều cao để cho biết cột đỏ biểu diễn bao nhiêu tiền (tính bằng đô la) ứng với một chiều cao nhất định. Hãy tưởng tượng nếu tất cả chúng ta đều cố truyền đạt những con số đơn giản cho nhau bằng cách dang hai bàn tay cách nhau những khoảng khác nhau. Số 1 có thể được biểu thị bằng cách giữ hai tay cách nhau 1 inch, số 2 cách 2 inch, và cứ thế. Nếu ai đó giữ hai tay cách nhau 17 inch để biểu diễn số 17, liệu mọi người xung quanh có thể ngay lập tức và chính xác hiểu khoảng cách ấy là 17 không? Có lẽ là không. Một số người sẽ đoán ngắn hơn (15 hoặc 16) và một số sẽ đoán dài hơn (18 hoặc 19). Tất nhiên, những người câu cá hay khoe chiến lợi phẩm thì chẳng ngại việc ước lượng quá lên!

Có lẽ đó là lý do con người nói chung đã chọn các ký hiệu digital để biểu diễn con số, đặc biệt là số tự nhiên và số nguyên, những loại số được dùng nhiều nhất trong đời sống hằng ngày. Với các ngón tay trên hai bàn tay, ta có sẵn phương tiện để ký hiệu các số nguyên từ 0 đến 10. Ta có thể vạch các vạch đếm trên giấy, gỗ hay đá để biểu diễn những số lượng đó khá dễ dàng:

![](images/p015_1.png)

Tuy nhiên, với những số lớn, hệ đếm bằng ”vạch đếm” quá kém hiệu quả.

## 1.2 Các hệ đếm

Người La Mã đã nghĩ ra một hệ thống cải tiến đáng kể so với vạch đếm, vì nó dùng nhiều ký hiệu khác nhau (hay *ký số*) để biểu diễn những số lượng ngày càng lớn. Ký hiệu cho 1 là chữ in hoa `I`. Ký hiệu cho 5 là chữ in hoa `V`. Các ký số khác có giá trị tăng dần:

```
X = 10
L = 50
C = 100
D = 500
M = 1000
```

Nếu một ký số có một ký số khác bằng hoặc nhỏ hơn nó đứng ngay bên phải, và không có ký số nào lớn hơn ký số kia ở bên phải ký số kia, thì giá trị của ký số kia được cộng vào tổng. Do đó, `VIII` ký hiệu số 8, và `CLVII` ký hiệu số 157. Mặt khác, nếu một ký số có một ký số khác nhỏ hơn đứng ngay bên trái, thì giá trị của ký số kia được *trừ* đi khỏi ký số thứ nhất. Do đó, `IV` ký hiệu số 4 (`V` trừ `I`), và `CM` ký hiệu số 900 (`M` trừ `C`). Có lẽ bạn đã để ý rằng phần danh đề cuối của hầu hết các bộ phim có ghi năm sản xuất bằng số La Mã. Với năm 1987, nó sẽ là: `MCMLXXXVII`. Hãy tách chữ số này thành các phần cấu thành của nó, từ trái sang phải:

```
M = 1000
+
CM = 900
+
L = 50
+
XXX = 30
+
V = 5
+
II = 2
```

Bạn không thấy mừng vì chúng ta không dùng hệ đếm này sao? Các số lớn rất khó ghi theo cách này, và việc giá trị nằm bên trái hay bên phải / bị trừ hay được cộng cũng có thể rất rối. Một vấn đề lớn khác của hệ thống này là không có cách nào để biểu diễn số không hay số âm, cả hai đều là những khái niệm rất quan trọng trong toán học. Tuy nhiên, văn hoá La Mã thực dụng hơn hầu hết các nền văn hoá khác về mặt toán học, nên họ chỉ phát triển hệ đếm của mình tới mức cần thiết cho đời sống hằng ngày.

Chúng ta nợ người Babylon cổ đại một trong những ý tưởng quan trọng nhất của hệ đếm: họ là những người đầu tiên (theo những gì ta biết) phát triển khái niệm vị trí ký số, hay giá trị theo vị trí, để biểu diễn các số lớn hơn. Thay vì nghĩ ra ký số mới để biểu diễn số lớn hơn như người La Mã, họ dùng lại (re-used) cùng các ký số, đặt chúng ở những vị trí khác nhau từ phải sang trái. Hệ đếm thập phân của chúng ta dùng khái niệm này, chỉ với mười ký số (0, 1, 2, 3, 4, 5, 6, 7, 8 và 9) được dùng ở các vị trí ”có trọng số” để biểu diễn những số rất lớn và rất nhỏ.

Mỗi ký số biểu diễn một đại lượng nguyên, và mỗi vị trí từ phải sang trái trong ký hiệu biểu diễn một hằng số nhân, hay *trọng số* (weight), cho mỗi đại lượng nguyên ấy. Ví dụ, nếu ta thấy ký hiệu thập phân ”1206”, ta biết rằng nó có thể được tách thành các tích trọng số (weight-products) cấu thành như sau:

```
1206 = 1000 + 200 + 6
1206  =  (1 x 1000) + (2 x 100) + (0 x 10) + (6 x 1)
```

Mỗi ký số được gọi là một *chữ số* (digit) trong hệ đếm thập phân, và mỗi trọng số, hay *giá trị vị trí* (place value), gấp mười lần trọng số ngay bên phải nó. Vì vậy, ta có hàng *đơn vị*, hàng *chục*, hàng *trăm*, hàng *nghìn*, và cứ thế, tính từ phải sang trái.

Hẳn lúc này bạn đang thắc mắc tại sao tôi lại mất công mô tả một điều hiển nhiên như vậy. Ai lại cần được giải thích hệ đếm thập phân hoạt động thế nào, sau khi đã học toán tới mức đại số và lượng giác? Lý do là để hiểu rõ hơn các hệ đếm khác, bằng cách trước hết biết rõ cách thức và lý do của hệ đếm mà bạn đã quen dùng.

Hệ đếm thập phân dùng mười ký số, và các trọng số vị trí (place-weights) là bội số của mười. Nếu ta tạo một hệ đếm với cùng chiến lược vị trí có trọng số, nhưng có ít hơn hoặc nhiều hơn số ký số thì sao?

Hệ đếm nhị phân là một hệ như vậy. Thay vì mười ký hiệu ký số khác nhau, với mỗi hằng số trọng số gấp mười lần hằng số trước nó, ta chỉ có *hai* ký hiệu ký số, và mỗi hằng số trọng số lớn *gấp đôi* hằng số trước nó. Hai ký hiệu ký số được phép của hệ đếm nhị phân là ”1” và ”0,” và các ký số này được sắp xếp từ phải sang trái (right-to-left) với trọng số tăng gấp đôi. Vị trí ngoài cùng bên phải là hàng *một*, giống như trong ký hiệu thập phân. Tiến dần sang trái, ta có hàng *hai*, hàng *bốn*, hàng *tám*, hàng *mười sáu*, và cứ thế. Ví dụ, số nhị phân sau đây có thể được biểu diễn, giống như số thập phân 1206, dưới dạng tổng của từng giá trị ký số nhân với hằng số trọng số tương ứng:

```
11010 = 2 + 8 + 16 = 26
11010 = (1 x 16) + (1 x 8) + (0 x 4) + (1 x 2) + (0 x 1)
```

Điều này có thể khá rối, vì tôi đã viết một số bằng hệ đếm nhị phân (11010), rồi chỉ ra các giá trị vị trí và tổng của nó ở dạng hệ đếm thập phân chuẩn (16 + 8 + 2 = 26). Trong ví dụ trên, ta đang trộn lẫn hai loại ký hiệu số khác nhau. Để tránh nhầm lẫn không cần thiết, ta phải chỉ rõ mình đang dùng hệ đếm nào khi viết (hoặc gõ!). Thông thường, việc này được làm bằng chỉ số dưới, với ”2” cho nhị phân và ”10” cho thập phân, vì vậy số nhị phân 11010<sub>2</sub> bằng số thập phân 26<sub>10</sub>.

Các chỉ số dưới không phải là ký hiệu phép toán như các chỉ số trên (số mũ). Tất cả những gì chúng làm là cho biết ta đang dùng hệ đếm nào khi viết các ký hiệu này cho người khác đọc. Nếu bạn thấy ”3<sub>10</sub>”, điều đó chỉ có nghĩa là số ba được viết bằng hệ đếm *thập phân*. Tuy nhiên, nếu bạn thấy ”3<sup>10</sup>”, nó có nghĩa hoàn toàn khác: ba lũy thừa mười (59,049). Như thường lệ, nếu không có chỉ số dưới, (các) ký số được ngầm hiểu là biểu diễn một số thập phân.

Thông thường, số loại ký số (và do đó, hệ số nhân của giá trị vị trí (place-value)) được dùng trong một hệ đếm được gọi là *cơ số* (base) của hệ đó. Nhị phân được gọi là hệ đếm ”cơ số hai”, và thập phân là ”cơ số mười.” Ngoài ra, ta gọi mỗi vị trí ký số trong nhị phân là một *bit* thay vì từ quen thuộc *chữ số* (digit) dùng trong hệ thập phân.

Vậy, tại sao lại có người dùng hệ đếm nhị phân? Hệ thập phân, với mười ký số của nó, rất hợp lý vì ta có mười ngón tay để đếm trên hai bàn tay. (Điều thú vị là một số nền văn hoá cổ ở Trung Mỹ đã dùng hệ đếm có cơ số hai mươi. Có lẽ họ dùng cả ngón tay lẫn ngón chân để đếm!!). Nhưng lý do chính khiến hệ đếm nhị phân được dùng trong máy tính điện tử hiện đại là vì dễ biểu diễn hai trạng thái ký số (0 và 1) bằng điện tử. Với mạch điện tương đối đơn giản, ta có thể thực hiện các phép toán trên số nhị phân bằng cách biểu diễn mỗi bit của các số bằng một mạch hoặc bật (có dòng điện) hoặc tắt (không có dòng điện). Giống như bàn tính với mỗi thanh biểu diễn thêm một chữ số thập phân, ta chỉ cần thêm mạch để có thêm bit nhằm ký hiệu những số lớn hơn. Hệ đếm nhị phân cũng rất thích hợp cho việc lưu trữ và truy xuất thông tin số: trên băng từ (các điểm oxit sắt trên băng hoặc được từ hoá cho một ”1” nhị phân, hoặc bị khử từ cho một ”0” nhị phân), đĩa quang (một hố đốt bằng laser (laser-burned) trên lá nhôm biểu diễn một ”1” nhị phân và một điểm không bị đốt biểu diễn một ”0” nhị phân), hay nhiều loại phương tiện khác.

Trước khi đi vào tìm hiểu chính xác cách tất cả những việc này được thực hiện trong mạch digital, ta cần làm quen hơn với hệ nhị phân và các hệ đếm liên quan khác.

## 1.3 Hệ đếm thập phân so với nhị phân

Hãy đếm từ không đến hai mươi bằng bốn loại hệ đếm khác nhau: vạch đếm, số La Mã, thập phân và nhị phân:

```
System:    Hash Marks               Roman     Decimal     Binary
-------    ----------               -----     -------     ------
Zero       n/a                       n/a         0          0
One        |                         I          1          1
Two        ||                        II         2          10
Three      |||                      III        3          11
Four       ||||                     IV         4          100
Five       /|||/                    V          5          101
Six        /|||/|                   VI         6          110
Seven      /|||/||                 VII        7          111
Eight      /|||/|||                VIII       8          1000
Nine       /|||/||||              IX         9          1001
Ten        /|||/ /|||/             X          10         1010
Eleven     /|||/ /|||/|           XI         11         1011
Twelve     /|||/ /|||/||          XII        12        1100
Thirteen   /|||/ /|||/|||        XIII       13         1101
Fourteen   /|||/ /|||/||||       XIV       14         1110
Fifteen    /|||/ /|||/ /|||/     XV         15         1111
Sixteen    /|||/ /|||/ /|||/|    XVI       16         10000
Seventeen  /|||/ /|||/ /|||/||  XVII       17         10001
Eighteen   /|||/ /|||/ /|||/||| XVIII     18         10010
Nineteen   /|||/ /|||/ /|||/||||XIX       19         10011
Twenty     /|||/ /|||/ /|||/ /|||/XX      20         10100
```

Cả vạch đếm lẫn hệ La Mã đều không thực tế lắm để ký hiệu những số lớn. Rõ ràng, các hệ có trọng số theo vị trí (place-weighted) như thập phân và nhị phân hiệu quả hơn cho việc này. Tuy nhiên, hãy để ý ký hiệu thập phân ngắn hơn bao nhiêu so với ký hiệu nhị phân, với cùng một số lượng. Cái cần năm bit trong ký hiệu nhị phân thì chỉ cần hai chữ số trong ký hiệu thập phân.

Điều này đặt ra một câu hỏi thú vị về các hệ đếm khác nhau: với một số lượng vị trí ký số, hay hàng, có giới hạn thì có thể biểu diễn được số lớn đến mức nào? Với hệ vạch đếm (hash-mark) thô sơ, số vị trí CHÍNH LÀ số lớn nhất có thể biểu diễn, vì mỗi bước nguyên cần một ”vị trí” vạch đếm. Tuy nhiên, với các hệ đếm có trọng số theo vị trí (place-weighted), câu trả lời được tìm bằng cách lấy cơ số của hệ đếm (10 cho thập phân, 2 cho nhị phân) rồi nâng lên lũy thừa bằng số vị trí. Ví dụ, 5 chữ số trong hệ đếm thập phân có thể biểu diễn 100,000 giá trị số nguyên khác nhau, từ 0 đến 99,999 (10 lũy thừa 5 = 100,000). 8 bit trong hệ đếm nhị phân có thể biểu diễn 256 giá trị số nguyên khác nhau, từ 0 đến 11111111 (nhị phân), hay 0 đến 255 (thập phân), vì 2 lũy thừa 8 bằng 256. Với mỗi vị trí thêm vào trường số, khả năng biểu diễn số tăng lên theo hệ số bằng cơ số (10 cho thập phân, 2 cho nhị phân).

Một chú thích thú vị cho chủ đề này là một trong những máy tính digital điện tử đầu tiên, máy Eniac. Những người thiết kế Eniac đã chọn biểu diễn số ở dạng thập phân, theo cách digital, dùng một loạt mạch gọi là ”bộ đếm vòng” (”ring counters”) thay vì chỉ dùng hệ đếm nhị phân, nhằm giảm thiểu số mạch cần để biểu diễn và tính toán những số rất lớn. Cách tiếp cận này hoá ra lại phản tác dụng (counter-productive), và hầu như mọi máy tính digital kể từ đó đều được thiết kế thuần nhị phân.

Để đổi một số trong hệ đếm nhị phân sang số tương đương ở dạng thập phân, bạn chỉ cần tính tổng của tất cả các tích của từng bit với hằng số trọng số vị trí (place-weight) tương ứng. Để minh hoạ:

```
Convert 11001101₂  to decimal form:
bits =         1  1  0  0  1  1  0  1
.              -  -  -  -  -  -  -  -
weight =       1  6  3  1  8  4  2  1
(in decimal    2  4  2  6
notation)      8
```

Bit ở tận cùng bên phải được gọi là Bit có trọng số nhỏ nhất (Least Significant Bit, LSB), vì nó đứng ở vị trí có trọng số thấp nhất (hàng một). Bit ở tận cùng bên trái được gọi là Bit có trọng số lớn nhất (Most Significant Bit, MSB), vì nó đứng ở vị trí có trọng số cao nhất (hàng một trăm hai mươi tám (one hundred twenty-eight)). Hãy nhớ, một bit có giá trị ”1” nghĩa là trọng số vị trí tương ứng được cộng vào tổng, và một bit có giá trị ”0” nghĩa là trọng số vị trí tương ứng *không* được cộng vào tổng. Với ví dụ trên, ta có:

```
128₁₀ + 64₁₀  + 8₁₀ + 4₁₀  + 1₁₀ = 205₁₀
```

Nếu gặp một số nhị phân có dấu chấm (.), gọi là ”dấu chấm nhị phân” thay vì dấu chấm thập phân, ta làm theo cùng quy trình, lưu ý rằng mỗi trọng số vị trí ở bên phải dấu chấm bằng một nửa (one-half) giá trị của trọng số bên trái nó (giống như mỗi trọng số vị trí ở bên phải dấu chấm *thập phân* bằng một phần mười (one-tenth) trọng số bên trái nó). Ví dụ:

```
Convert 101.011₂  to decimal form:
.
bits =         1  0  1  .  0  1  1
.              -  -  -  -  -  -  -
weight =       4  2  1     1  1  1
(in decimal                /  /  /
notation)                  2  4  8

4₁₀ + 1₁₀  + 0.25₁₀ + 0.125₁₀  = 5.375₁₀
```

## 1.4 Hệ đếm bát phân và thập lục phân

Vì hệ đếm nhị phân cần rất nhiều bit để biểu diễn những số tương đối nhỏ so với sự tiết kiệm của hệ thập phân, việc phân tích các trạng thái số bên trong mạch điện tử digital có thể là một công việc nhàm chán. Các lập trình viên máy tính, những người thiết kế các chuỗi mã số chỉ thị cho máy tính phải làm gì, sẽ gặp rất nhiều khó khăn nếu buộc phải làm việc chỉ với những chuỗi dài các số 1 và 0, ”ngôn ngữ bản địa” của mọi mạch digital. Để giúp các kỹ sư, kỹ thuật viên và lập trình viên con người dễ ”nói” ngôn ngữ này của thế giới digital hơn, người ta đã tạo ra các hệ đếm có trọng số theo vị trí (place-weighted) khác, rất dễ chuyển qua lại với nhị phân.

Một trong những hệ đếm đó được gọi là *bát phân* (octal), vì nó là một hệ có trọng số theo vị trí (place-weighted) với cơ số tám. Các ký số hợp lệ gồm các ký hiệu 0, 1, 2, 3, 4, 5, 6 và 7. Mỗi trọng số vị trí khác trọng số kề nó một hệ số tám.

Một hệ khác được gọi là *thập lục phân* (hexadecimal), vì nó là một hệ có trọng số theo vị trí (place-weighted) với cơ số mười sáu. Các ký số hợp lệ gồm các ký hiệu thập phân thông thường 0, 1, 2, 3, 4, 5, 6, 7, 8 và 9, cộng thêm sáu ký tự chữ cái A, B, C, D, E và F, tổng cộng là mười sáu. Có lẽ bạn đã đoán ra, mỗi trọng số vị trí khác trọng số trước nó một hệ số mười sáu.

Hãy đếm lại từ không đến hai mươi bằng thập phân, nhị phân, bát phân và thập lục phân để so sánh các hệ đếm này:

```
Number       Decimal      Binary        Octal      Hexadecimal
------       -------      -------       -----      -----------
Zero            0           0             0             0
One             1           1             1             1
Two             2           10            2             2
Three           3           11            3             3
Four            4           100           4             4
Five            5           101           5             5
Six             6           110           6             6
Seven           7           111           7             7
Eight           8           1000          10            8
Nine            9           1001          11            9
Ten             10          1010          12            A
Eleven          11          1011          13            B
Twelve          12          1100          14            C
Thirteen        13          1101          15            D
Fourteen        14          1110          16            E
Fifteen         15          1111          17            F
Sixteen         16          10000         20            10
Seventeen       17          10001         21            11
Eighteen        18          10010         22            12
Nineteen        19          10011         23            13
Twenty          20          10100         24            14
```

Các hệ đếm bát phân và thập lục phân sẽ vô nghĩa nếu không có khả năng dễ dàng chuyển qua lại với ký hiệu nhị phân. Mục đích tồn tại chính của chúng là làm phương pháp ghi ”tốc ký” cho một con số được biểu diễn bằng điện tử ở dạng nhị phân. Vì cơ số của bát phân (tám) và thập lục phân (mười sáu) là bội số chẵn của cơ số nhị phân (hai), các bit nhị phân có thể được gom nhóm lại và chuyển trực tiếp sang hoặc từ các chữ số bát phân hay thập lục phân tương ứng. Với bát phân, các bit nhị phân được gom thành nhóm ba (vì 2<sup>3</sup> = 8), và với thập lục phân, các bit nhị phân được gom thành nhóm bốn (vì 2<sup>4</sup> = 16):

```
BINARY TO OCTAL CONVERSION
Convert 10110111.1₂  to octal:
.
.                         implied zero       implied zeros
.                              |                 ||
.                              010   110   111   100
Convert each group of bits     ###   ###   ### . ###
to its octal equivalent:        2     6     7     4
.
Answer:     10110111.1₂  =  267.4₈
```

Ta đã phải gom các bit thành nhóm ba, từ dấu chấm nhị phân sang trái và từ dấu chấm nhị phân sang phải, thêm các số không (ngầm định) khi cần để tạo thành các nhóm 3-bit đầy đủ. Mỗi chữ số bát phân được chuyển từ một nhóm nhị phân 3-bit. Việc chuyển từ nhị phân sang thập lục phân (Binary-to-Hexadecimal) cũng gần như vậy:

```
BINARY TO HEXADECIMAL CONVERSION
Convert 10110111.1₂  to hexadecimal:
.
.                                        implied zeros
.                                             |||
.                              1011   0111   1000
Convert each group of bits     ----   ---- . ----
to its hexadecimal equivalent:   B      7      8
.
Answer:     10110111.1₂  =  B7.8₁₆
```

Ở đây ta đã phải gom các bit thành nhóm bốn, từ dấu chấm nhị phân sang trái và từ dấu chấm nhị phân sang phải, thêm các số không (ngầm định) khi cần để tạo thành các nhóm 4-bit đầy đủ:

Tương tự, việc chuyển từ bát phân hoặc thập lục phân sang nhị phân được thực hiện bằng cách lấy từng chữ số bát phân hay thập lục phân, đổi nó sang nhóm nhị phân tương đương (3 hoặc 4 bit), rồi ghép tất cả các nhóm bit nhị phân lại với nhau.

Nhân tiện, ký hiệu thập lục phân phổ biến hơn, vì các nhóm bit nhị phân trong thiết bị digital thường là bội số của tám (8, 16, 32, 64 và 128 bit), mà các số này cũng là bội số của 4. Bát phân, dựa trên các nhóm bit nhị phân gồm 3 bit, không chia đều được với các kích thước nhóm bit phổ biến đó.

## 1.5 Chuyển từ bát phân và thập lục phân sang thập phân

Mặc dù mục đích chính của các hệ đếm bát phân và thập lục phân là biểu diễn ”tốc ký” các số nhị phân trong điện tử digital, đôi khi ta cũng cần chuyển từ một trong hai hệ đó sang dạng thập phân. Tất nhiên, ta có thể đơn giản chuyển dạng thập lục phân hoặc bát phân sang nhị phân, rồi chuyển từ nhị phân sang thập phân, vì ta đã biết cách làm cả hai, nhưng ta cũng có thể chuyển trực tiếp.

Vì bát phân là một hệ đếm cơ số tám (base-eight), mỗi giá trị trọng số vị trí (place-weight) khác các vị trí kề bên một hệ số tám. Ví dụ, số bát phân 245.37 có thể được tách thành các giá trị vị trí như sau:

```
octal
digits =       2  4  5  .  3  7
.              -  -  -  -  -  -
weight =       6  8  1     1  1
(in decimal    4           /  /
notation)                  8  6
.                             4
```

Giá trị thập phân của mỗi trọng số vị trí (place-weight) bát phân nhân với ký số tương ứng của nó có thể được xác định như sau:

```
(2 x 64₁₀) +  (4 x 8₁₀)  +  (5 x 1₁₀) +  (3 x 0.125₁₀) +
(7 x 0.015625₁₀) =  165.484375₁₀
```

Kỹ thuật chuyển ký hiệu thập lục phân sang thập phân cũng vậy, chỉ khác là mỗi trọng số vị trí (place-weight) kế tiếp thay đổi theo hệ số mười sáu. Chỉ cần ghi trọng số của từng chữ số, nhân giá trị của từng chữ số thập lục phân với trọng số tương ứng (ở dạng thập phân), rồi cộng tất cả các giá trị thập phân lại để có tổng. Ví dụ, số thập lục phân 30F.A9<sub>16</sub> có thể được chuyển như sau:

```
hexadecimal
digits =       3  0  F  .  A  9
.              -  -  -  -  -  -
weight =       2  1  1     1  1
(in decimal    5  6        /  /
notation)      6           1  2
.                          6  5
.                             6

(3 x 256₁₀) +  (0 x 16₁₀)  +  (15 x 1₁₀) +  (10 x 0.0625₁₀) +
(9 x 0.00390625₁₀) = 783.66015625₁₀
```

Các kỹ thuật cơ bản này có thể được dùng để chuyển một ký hiệu số thuộc cơ số *bất kỳ* sang dạng thập phân, nếu bạn biết giá trị cơ số của hệ đếm đó.

## 1.6 Chuyển từ hệ đếm thập phân

Vì các hệ đếm bát phân và thập lục phân có cơ số là bội số của nhị phân (cơ số 2), việc chuyển qua lại giữa thập lục phân hoặc bát phân với nhị phân rất dễ. Ngoài ra, vì ta rất quen với hệ thập phân, việc chuyển nhị phân, bát phân hay thập lục phân sang dạng thập phân tương đối dễ (chỉ cần cộng các tích của giá trị ký số với trọng số vị trí (place-weights)). Tuy nhiên, chuyển từ thập phân sang bất kỳ hệ đếm ”lạ” nào trong số này lại là chuyện khác.

Phương pháp có lẽ dễ hiểu nhất là phương pháp ”thử và khớp” (”trial-and-fit”), trong đó bạn thử ”khớp” ký hiệu nhị phân, bát phân hoặc thập lục phân với giá trị mong muốn biểu diễn ở dạng thập phân. Ví dụ, giả sử tôi muốn biểu diễn giá trị thập phân 87 ở dạng nhị phân. Hãy bắt đầu bằng cách vẽ một trường số nhị phân, kèm đầy đủ các giá trị trọng số vị trí (place-weight):

```
.
.              -  -  -  -  -  -  -  -
weight =       1  6  3  1  8  4  2  1
(in decimal    2  4  2  6
notation)      8
```

Ta biết rằng sẽ không có bit ”1” ở hàng 128, vì như vậy ngay lập tức sẽ cho giá trị lớn hơn 87. Tuy nhiên, vì trọng số kế tiếp bên phải (64) nhỏ hơn 87, ta biết rằng phải có một ”1” ở đó.

```
.              1
.              -  -  -  -  -  -  -    Decimal value so far = 64₁₀
weight =       6  3  1  8  4  2  1
(in decimal    4  2  6
notation)
```

Nếu ta cũng đặt vị trí kế tiếp bên phải là ”1”, tổng giá trị sẽ là 64<sub>10</sub> + 32<sub>10</sub>, tức 96<sub>10</sub>. Giá trị này lớn hơn 87<sub>10</sub>, nên ta biết bit này phải là ”0”. Nếu ta đặt bit ở hàng kế tiếp (hàng 16) bằng ”1,” tổng giá trị sẽ thành 64<sub>10</sub> + 16<sub>10</sub>, tức 80<sub>10</sub>, gần hơn với giá trị mong muốn (87<sub>10</sub>) mà không vượt quá nó:

```
.              1  0  1
.              -  -  -  -  -  -  -    Decimal value so far = 80₁₀
weight =       6  3  1  8  4  2  1
(in decimal    4  2  6
notation)
```

Tiếp tục theo cách này, đặt từng bit có trọng số nhỏ hơn (lesser-weight) theo nhu cầu để đạt tổng giá trị mong muốn mà không vượt quá, cuối cùng ta sẽ đến được con số đúng:

```
.              1  0  1  0  1  1  1
.              -  -  -  -  -  -  -    Decimal value so far = 87₁₀
weight =       6  3  1  8  4  2  1
(in decimal    4  2  6
notation)
```

Chiến lược thử và khớp (trial-and-fit) này cũng dùng được cho việc chuyển sang bát phân và thập lục phân. Hãy lấy cùng con số thập phân 87<sub>10</sub> và chuyển nó sang hệ đếm bát phân:

```
.
.              -  -  -
weight =       6  8  1
(in decimal    4
notation)
```

Nếu ta đặt ký số ”1” ở hàng 64, ta sẽ có tổng giá trị 64<sub>10</sub> (nhỏ hơn 87<sub>10</sub>). Nếu ta đặt ký số ”2” ở hàng 64, ta sẽ có tổng giá trị 128<sub>10</sub> (lớn hơn 87<sub>10</sub>). Điều này cho ta biết số bát phân phải bắt đầu bằng ”1” ở hàng 64:

```
.              1
.              -  -  -    Decimal value so far = 64₁₀
weight =       6  8  1
(in decimal    4
notation)
```

Bây giờ, ta cần thử các giá trị ký số ở hàng 8 để cố đạt tổng giá trị (thập phân) càng gần 87 càng tốt mà không vượt quá. Thử vài lựa chọn ký số đầu tiên, ta được:

```
"1" = 64₁₀ + 8₁₀ = 72₁₀
"2" = 64₁₀ + 16₁₀ = 80₁₀
"3" = 64₁₀ + 24₁₀ = 88₁₀
```

Giá trị ký số ”3” ở hàng 8 sẽ đưa ta vượt quá tổng mong muốn 87<sub>10</sub>, nên chọn ”2”!

```
.              1  2
.              -  -  -    Decimal value so far = 80₁₀
weight =       6  8  1
(in decimal    4
notation)
```

Bây giờ, tất cả những gì ta cần để có tổng 87 là ký số ”7” ở hàng 1:

```
.              1  2  7
.              -  -  -    Decimal value so far = 87₁₀
weight =       6  8  1
(in decimal    4
notation)
```

Tất nhiên, nếu bạn đã chú ý ở mục trước về chuyển đổi bát phân/nhị phân, bạn sẽ nhận ra rằng ta có thể lấy biểu diễn nhị phân của số (thập phân) 87<sub>10</sub>, mà ta đã xác định trước đó là 1010111<sub>2</sub>, rồi dễ dàng chuyển nó sang bát phân để kiểm tra kết quả:

```
.          Implied zeros
.               ||
.               001 010 111   Binary
.               --- --- ---
.                1   2   7    Octal
.
Answer: 1010111₂ = 127₈
```

Liệu ta có thể chuyển từ thập phân sang thập lục phân (decimal-to-hexadecimal) theo cùng cách đó không? Được chứ, nhưng ai muốn làm thế? Phương pháp này dễ hiểu, nhưng thực hiện thì tốn công. Có một cách khác để thực hiện các phép chuyển này, về bản chất (toán học) là giống nhau, nhưng dễ thực hiện hơn.

Phương pháp kia dùng các vòng chia lặp lại (dùng ký hiệu thập phân) để tách số thập phân thành các bội số của các giá trị trọng số vị trí (place-weight) nhị phân, bát phân hoặc thập lục phân. Trong vòng chia đầu tiên, ta lấy số thập phân ban đầu chia cho cơ số của hệ đếm mà ta đang chuyển sang (nhị phân=2 bát phân=8, thập lục phân=16). Sau đó, ta lấy phần nguyên (whole-number) của kết quả phép chia (thương) rồi lại chia nó cho giá trị cơ số, và cứ thế, cho đến khi được thương nhỏ hơn 1. Các chữ số nhị phân, bát phân hoặc thập lục phân được xác định bởi các ”số dư” còn lại sau mỗi bước chia. Hãy xem cách này hoạt động thế nào với nhị phân, với ví dụ thập phân 87<sub>10</sub>:

```
.   87               Divide 87 by 2, to get a quotient of 43.5
.  --- = 43.5        Division "remainder" = 1, or the < 1 portion
.   2                of the quotient times the divisor (0.5 x 2)
.
.   43               Take the whole-number portion of 43.5 (43)
.  --- = 21.5        and divide it by 2 to get 21.5, or 21 with
.   2                a remainder of 1
.
.   21               And so on . . . remainder = 1 (0.5 x 2)
.  --- = 10.5
.   2
.
.   10               And so on . . . remainder = 0
.  --- = 5.0
.   2
.
.   5                And so on . . . remainder = 1 (0.5 x 2)
.  --- = 2.5
.   2
.
.   2                And so on . . . remainder = 0
.  --- = 1.0
.   2
.
.   1                . . . until we get a quotient of less than 1
.  --- = 0.5         remainder = 1 (0.5 x 2)
.   2
```

Các bit nhị phân được ghép từ các số dư của các bước chia liên tiếp, bắt đầu từ LSB và tiến dần tới MSB. Trong trường hợp này, ta có ký hiệu nhị phân 1010111<sub>2</sub>. Khi chia cho 2, ta sẽ luôn được thương có phần đuôi ”.0” hoặc ”.5”, tức là số dư bằng 0 hoặc 1. Như đã nói trước đây, kỹ thuật chia lặp (repeat-division) để chuyển đổi này dùng được cho các hệ đếm khác ngoài nhị phân. Nếu ta thực hiện các phép chia liên tiếp với một số khác, chẳng hạn 8 để chuyển sang bát phân, ta tất nhiên sẽ được các số dư từ 0 đến 7. Hãy thử với cùng số thập phân 87<sub>10</sub>:

```
.   87               Divide 87 by 8, to get a quotient of 10.875
.  --- = 10.875      Division "remainder" = 7, or the < 1 portion
.   8                of the quotient times the divisor (.875 x 8)
.
.   10
.  --- = 1.25        Remainder = 2
.   8
.
.   1
.  --- = 0.125       Quotient is less than 1, so we’ll stop here.
.   8                Remainder = 1
.
.  RESULT:   87₁₀  = 127₈
```

Ta cũng có thể dùng một kỹ thuật tương tự để chuyển đổi hệ đếm cho các đại lượng nhỏ hơn 1. Để chuyển một số thập phân nhỏ hơn 1 sang nhị phân, bát phân hoặc thập lục phân, ta dùng phép nhân lặp lại, lấy phần nguyên của tích ở mỗi bước làm chữ số kế tiếp của số đã chuyển. Hãy dùng số thập phân 0.8125<sub>10</sub> làm ví dụ, chuyển sang nhị phân:

```
.  0.8125 x 2 = 1.625     Integer portion of product = 1
.
.  0.625 x 2 = 1.25       Take < 1 portion of product and remultiply
.                         Integer portion of product = 1
.
.  0.25 x 2 = 0.5         Integer portion of product = 0
.
.  0.5 x 2 = 1.0          Integer portion of product = 1
.                         Stop when product is a pure integer
.                         (ends with .0)
.
.  RESULT:   0.8125₁₀  = 0.1101₂
```

Cũng như quy trình chia lặp (repeat-division) cho số nguyên, mỗi bước cho ta chữ số (hay bit) kế tiếp, xa dần ”dấu chấm.” Với số nguyên (phép chia), ta làm từ LSB tới MSB (từ phải sang trái (right-to-left)), còn với phép nhân lặp, ta làm từ trái sang phải. Để chuyển một số thập phân lớn hơn 1, có thành phần ¡ 1 *(ghi chú: đúng là < 1)*, ta phải dùng *cả hai* kỹ thuật, lần lượt từng kỹ thuật một. Hãy lấy ví dụ số thập phân 54.40625<sub>10</sub>, chuyển sang nhị phân:

```
REPEATED DIVISION FOR THE INTEGER PORTION:
.
.     54
.    --- = 27.0          Remainder = 0
.     2
.
.     27
.    --- = 13.5          Remainder = 1  (0.5 x 2)
.     2
.
.     13
.    --- = 6.5           Remainder = 1 (0.5 x 2)
.     2
.
.     6
.    --- = 3.0           Remainder = 0
.     2
.
.     3
.    --- = 1.5           Remainder = 1 (0.5 x 2)
.     2
.
.     1
.    --- = 0.5           Remainder = 1 (0.5 x 2)
.     2
.
PARTIAL ANSWER:  54₁₀  = 110110₂

REPEATED MULTIPLICATION FOR THE < 1 PORTION:
.
.  0.40625 x 2 = 0.8125  Integer portion of product = 0
.
.  0.8125 x 2 = 1.625    Integer portion of product = 1
.
.  0.625 x 2 = 1.25      Integer portion of product = 1
.
.  0.25 x 2 = 0.5        Integer portion of product = 0
.
.  0.5 x 2 = 1.0         Integer portion of product = 1
.
.  PARTIAL ANSWER:  0.40625₁₀ = 0.01101₂
.
.  COMPLETE ANSWER: 54₁₀ + 0.40625₁₀  = 54.40625₁₀
.
.                   110110₂ + 0.01101₂ = 110110.01101₂
```
