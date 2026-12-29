# Chương 9: CÁC HÀM LOGIC TỔ HỢP (COMBINATIONAL LOGIC FUNCTIONS)

**Tác giả gốc: David Zitzelsberger**

## 9.1 Giới thiệu

Thuật ngữ ”tổ hợp” (”combinational”) đến với ta từ toán học. Trong toán học, tổ hợp là một tập không có thứ tự, đó là cách nói chính thức rằng không ai quan tâm các phần tử đến theo thứ tự nào. Hầu hết các trò chơi hoạt động theo cách này: nếu bạn tung xúc xắc từng con một và được 2 rồi đến 3, thì cũng như khi bạn tung được 3 rồi đến 2. Với logic tổ hợp, mạch tạo ra cùng đầu ra bất kể thứ tự các đầu vào thay đổi.

Có những mạch phụ thuộc vào thời điểm các đầu vào thay đổi, các mạch này được gọi là logic tuần tự. Dù bạn sẽ không thấy thuật ngữ ”logic tuần tự” (”sequential logic”) trong tên các chương, vài chương tiếp theo sẽ bàn về logic tuần tự.

Các mạch thực tế sẽ có sự pha trộn giữa logic tổ hợp và logic tuần tự, trong đó logic tuần tự bảo đảm mọi thứ xảy ra theo đúng thứ tự, còn logic tổ hợp thực hiện các chức năng như số học, logic hay chuyển đổi.

Bạn đã dùng các mạch tổ hợp rồi. Mỗi cổng logic bàn đến trước đây là một hàm logic tổ hợp. Hãy theo dõi cách hai cổng NAND hoạt động nếu ta đưa đầu vào cho chúng theo các thứ tự khác nhau.

Ta bắt đầu với cả hai đầu vào đều là 0.

![](images/p283_1.png)

Sau đó ta đặt một đầu vào lên cao.

![](images/p283_2.png)

Sau đó ta đặt đầu vào kia lên cao.

![](images/p283_3.png)

Như vậy cổng NAND không quan tâm đến thứ tự các đầu vào, và bạn sẽ thấy điều đó cũng đúng với mọi cổng khác đã trình bày đến giờ (AND, XOR, OR, NOR, XNOR và NOT).

## 9.2 Bộ bán cộng (Half-Adder)

Làm ví dụ đầu tiên về logic tổ hợp hữu ích, hãy xây dựng một thiết bị có thể cộng hai chữ số nhị phân với nhau. Ta có thể nhanh chóng tính ra các kết quả phải là gì:

```
0 + 0 = 0          0 + 1 = 1          1 + 0 = 1          1 + 1 = 10₂
```

Vậy ta sẽ cần hai đầu vào (a và b) và hai đầu ra. Đầu ra bậc thấp sẽ được gọi là Σ vì nó biểu diễn tổng, và đầu ra bậc cao sẽ được gọi là C<sub>out</sub> vì nó biểu diễn số nhớ ra (carry out).

Bảng chân trị là

![](images/p284_1.png)

Rút gọn các phương trình Boole hay lập vài bìa Karnaugh đều sẽ cho ra cùng mạch trình bày dưới đây, nhưng hãy bắt đầu bằng cách nhìn vào kết quả. Cột Σ là cổng XOR quen thuộc của ta, còn cột C<sub>out</sub> là cổng AND. Thiết bị này được gọi là bộ bán cộng (half-adder) vì những lý do sẽ trở nên rõ ràng ở mục tiếp theo.

![](images/p284_2.png)

hoặc bằng ladder logic

![](images/p284_3.png)

## 9.3 Bộ cộng toàn phần (Full-Adder)

Bộ bán cộng (half-adder) cực kỳ hữu ích cho đến khi bạn muốn cộng các đại lượng nhiều hơn một chữ số nhị phân. Cách chậm để phát triển một bộ cộng hai chữ số nhị phân sẽ là lập bảng chân trị rồi rút gọn nó. Rồi khi bạn quyết định làm một bộ cộng ba chữ số nhị phân, lại làm lại. Rồi khi bạn quyết định làm một bộ cộng bốn chữ số, lại làm lại. Rồi khi ... Các mạch sẽ nhanh, nhưng thời gian phát triển sẽ chậm.

Xem xét một tổng hai chữ số nhị phân cho thấy những gì ta cần để mở rộng phép cộng cho nhiều chữ số nhị phân.

```
11
 11
 11
---
110
```

Hãy xem cột giữa dùng bao nhiêu đầu vào. Bộ cộng của ta cần ba đầu vào: a, b, và số nhớ từ tổng trước, và ta có thể dùng bộ cộng hai đầu vào (two-input) để xây dựng một bộ cộng ba đầu vào.

Σ là phần dễ. Số học thông thường cho ta biết rằng nếu Σ = a + b + C<sub>in</sub> và Σ<sub>1</sub> = a + b, thì Σ = Σ<sub>1</sub> + C<sub>in</sub>.

![](images/p285_1.png)

Ta làm gì với C<sub>1</sub> và C<sub>2</sub>? Hãy xem các tổng ba đầu vào và tính nhanh:

C<sub>in</sub> + a + b = ?

```
0 + 0 + 0 = 0       0 + 0 + 1 =  1       0 + 1 + 0 =  1      0 + 1 + 1 = 10
1 + 0 + 0 = 1       1 + 0 + 1 = 10       1 + 1 + 0 = 10      1 + 1 + 1 = 11
```

Nếu bạn có bất kỳ băn khoăn nào về bit bậc thấp, hãy xác nhận rằng mạch và ladder tính nó đúng.

Để tính bit bậc cao, hãy để ý rằng nó bằng 1 trong cả hai trường hợp khi a + b tạo ra C<sub>1</sub>. Ngoài ra, bit bậc cao bằng 1 khi a + b tạo ra Σ<sub>1</sub> và C<sub>in</sub> bằng 1. Vậy ta sẽ có số nhớ khi C<sub>1</sub> OR (Σ<sub>1</sub> AND C<sub>in</sub>). Bộ cộng ba đầu vào hoàn chỉnh của ta là:

![](images/p286_1.png)

Với một số thiết kế, việc có thể loại bỏ một hay nhiều loại cổng có thể quan trọng, và bạn có thể thay cổng OR cuối cùng bằng một cổng XOR mà không làm thay đổi kết quả.

Bây giờ ta có thể nối hai bộ cộng để cộng các đại lượng 2 bit.

![](images/p287_1.png)

A<sub>0</sub> là bit bậc thấp của A, A<sub>1</sub> là bit bậc cao của A, B<sub>0</sub> là bit bậc thấp của B, B<sub>1</sub> là bit bậc cao của B, Σ<sub>0</sub>là bit bậc thấp của tổng, Σ<sub>1</sub> là bit bậc cao của tổng, và C<sub>out</sub> là số nhớ (Carry).

Một bộ cộng hai chữ số nhị phân sẽ không bao giờ được làm theo cách này. Thay vào đó, các bit bậc thấp nhất cũng sẽ đi qua một bộ cộng toàn phần.

![](images/p288_1.png)

![](images/p289_1.png)

Có vài lý do cho điều này, một là khi đó ta có thể cho phép một mạch quyết định có đưa số nhớ bậc thấp nhất vào tổng hay không. Điều này cho phép nối chuỗi để tính các tổng còn lớn hơn. Hãy xét hai cách khác nhau để nhìn một tổng bốn bit.

```
111            1<-+  11<+-
 0110             | 01  |  10
 1011             | 10  |  11
-----          -  | ---- |---
10001          1  +-100 +-101
```

Nếu ta cho phép chương trình cộng một số hai bit và ghi nhớ số nhớ để dùng sau, rồi dùng số nhớ đó trong tổng tiếp theo, chương trình có thể cộng bao nhiêu bit tuỳ người dùng muốn dù ta chỉ cung cấp một bộ cộng hai bit (two-bit). Các PLC nhỏ cũng có thể được nối chuỗi với nhau cho các số lớn hơn.

Các bộ cộng toàn phần này cũng có thể được mở rộng ra bao nhiêu bit tuỳ không gian cho phép. Ví dụ, đây là cách làm một bộ cộng 8 bit.

![](images/p290_1.png)

Kết quả này giống như dùng hai bộ cộng 2-bit để làm một bộ cộng 4-bit rồi dùng hai bộ cộng 4-bit để làm một bộ cộng 8-bit, hoặc nhân bản lại (re-duplicating) ladder logic và cập nhật các con số.

![](images/p290_2.png)

Mỗi ”2+” là một bộ cộng 2-bit và được làm từ hai bộ cộng toàn phần. Mỗi ”4+” là một bộ cộng 4-bit và được làm từ hai bộ cộng 2-bit. Và kết quả của hai bộ cộng 4-bit là chính bộ cộng 8-bit mà ta đã dùng các bộ cộng toàn phần để xây dựng.

Với bất kỳ mạch tổ hợp lớn nào, nói chung có hai cách tiếp cận thiết kế: bạn có thể lấy các mạch đơn giản hơn rồi nhân bản chúng; hoặc bạn có thể thiết kế mạch phức tạp như một thiết bị hoàn chỉnh.

Dùng các mạch đơn giản hơn để xây dựng mạch phức tạp cho phép bạn tốn ít thời gian thiết kế hơn nhưng lại đòi hỏi nhiều thời gian hơn để tín hiệu lan truyền qua các transistor. Thiết kế bộ cộng 8-bit ở trên phải đợi tất cả các tín hiệu C*x*<sub>out</sub> di chuyển từ A<sub>0</sub> + B<sub>0</sub> lên tới các đầu vào của Σ<sub>7</sub>.

Nếu người thiết kế xây dựng một bộ cộng 8-bit như một thiết bị hoàn chỉnh được rút gọn về dạng tổng các tích, thì mỗi tín hiệu chỉ đi qua một cổng NOT, một cổng AND và một cổng OR. Một thiết bị mười bảy đầu vào có bảng chân trị với 131,072 mục, và rút gọn 131,072 mục về dạng tổng các tích sẽ tốn khá nhiều thời gian.

Khi thiết kế cho các hệ thống có thời gian đáp ứng tối đa cho phép để đưa ra kết quả cuối cùng, bạn có thể bắt đầu bằng cách dùng các mạch đơn giản hơn rồi cố thay các phần của mạch quá chậm. Bằng cách đó, bạn dành phần lớn thời gian cho những phần quan trọng của mạch.

## 9.4 Bộ giải mã (Decoder)

*Bộ giải mã* (decoder) là một mạch biến một mã thành một tập tín hiệu. Nó được gọi là bộ giải mã vì nó làm ngược lại việc mã hoá, nhưng ta sẽ bắt đầu tìm hiểu bộ mã hoá và bộ giải mã bằng bộ giải mã vì chúng dễ thiết kế hơn.

Một loại bộ giải mã phổ biến là bộ giải mã dòng (line decoder), nhận một số nhị phân n chữ số (n-digit) và giải mã nó thành 2<sup>n</sup> đường dữ liệu. Đơn giản nhất là bộ giải mã dòng 1-to-2. Bảng chân trị là

![](images/p291_1.png)

A là địa chỉ và D là đường dữ liệu. D<sub>0</sub> là NOT A và D<sub>1</sub> là A. Mạch trông như thế này

![](images/p291_2.png)

Phức tạp hơn một chút là bộ giải mã dòng 2-to-4. Bảng chân trị là

![](images/p292_1.png)

Phát triển thành mạch, nó trông như thế này

![](images/p292_2.png)

![](images/p293_1.png)

Các bộ giải mã dòng lớn hơn có thể được thiết kế theo cách tương tự, nhưng giống như với bộ cộng nhị phân, có một cách làm bộ giải mã lớn hơn bằng cách kết hợp các bộ giải mã nhỏ hơn. Một mạch thay thế cho bộ giải mã dòng 2-to-4 là

![](images/p293_2.png)

Thay các bộ giải mã 1-to-2 bằng mạch của chúng sẽ cho thấy hai mạch là tương đương. Theo cách tương tự, một bộ giải mã dòng 3-to-8 có thể được làm từ một bộ giải mã dòng 1-to-2 và một bộ giải mã dòng 2-to-4, và một bộ giải mã dòng 4-to-16 có thể được làm từ hai bộ giải mã dòng 2-to-4.

Bạn cũng có thể xét việc làm một ladder bộ giải mã 2-to-4 từ các ladder bộ giải mã 1-to-2. Nếu làm vậy, nó có thể trông giống như thế này:

![](images/p294_1.png)

Với một số logic, có thể cần xây dựng logic dần lên như thế này. Với một bộ cộng tám bit (eight-bit), ta chỉ biết cách cộng tám bit bằng cách cộng từng bit một. Thông thường thiết kế ladder logic từ phương trình Boole hay bảng chân trị dễ hơn là thiết kế cổng logic rồi ”dịch” nó sang ladder logic.

Một ứng dụng điển hình của mạch giải mã dòng là chọn giữa nhiều thiết bị. Một mạch cần chọn giữa mười sáu thiết bị có thể có mười sáu đường điều khiển để chọn thiết bị nào sẽ ”lắng nghe”. Với một bộ giải mã, chỉ cần bốn đường điều khiển.

## 9.5 Bộ mã hoá (Encoder)

*Bộ mã hoá* (encoder) là một mạch biến một tập tín hiệu thành một mã. Hãy bắt đầu lập bảng chân trị của bộ mã hoá dòng 2-to-1 bằng cách đảo ngược bảng chân trị của bộ giải mã 1-to-2.

![](images/p295_1.png)

bảng.

Bảng chân trị này hơi ngắn. Một bảng chân trị đầy đủ sẽ là

![](images/p295_2.png)

Một câu hỏi ta cần trả lời là làm gì với các đầu vào khác đó? Ta có bỏ qua chúng không? Ta có cho chúng tạo thêm một đầu ra báo lỗi không? Trong nhiều mạch, vấn đề này được giải quyết bằng cách thêm logic tuần tự để biết không chỉ đầu vào nào đang tích cực mà cả thứ tự các đầu vào trở nên tích cực.

Một ứng dụng hữu ích hơn của thiết kế bộ mã hoá tổ hợp là bộ mã hoá nhị phân sang bảy đoạn (7-segment). Bảy đoạn được đặt tên theo

![](images/p295_3.png)

Bảng chân trị của ta là:

![](images/p296_1.png)

Quyết định làm gì với sáu mục còn lại của bảng chân trị dễ hơn với mạch này. Không nên chờ đợi mạch này mã hoá một tổ hợp đầu vào không xác định, nên ta có thể để chúng là ”tuỳ định” (”don’t care”) khi thiết kế mạch. Các phương trình đã được rút gọn bằng bìa Karnaugh.

![](images/p296_2.png)

![](images/p297_1.png)

Tập hợp các phương trình được tóm tắt ở đây:

![](images/p297_2.png)

Mạch là:

(Xem Hình 9.1.)

![](images/p298_1.png)

Hình 9.1: Sơ đồ mức cổng của bộ giải mã bảy đoạn (Seven-segment).

Và sơ đồ ladder tương ứng:

![](images/p299_1.png)

## 9.6 Bộ phân kênh (Demultiplexer)

*Bộ phân kênh* (demultiplexer), đôi khi viết tắt là dmux, là một mạch có một đầu vào và nhiều hơn một đầu ra. Nó được dùng khi một mạch muốn gửi một tín hiệu tới một trong nhiều thiết bị. Mô tả này nghe giống mô tả của bộ giải mã, nhưng bộ giải mã được dùng để chọn giữa nhiều thiết bị, còn bộ phân kênh được dùng để gửi một tín hiệu tới một trong nhiều thiết bị.

Bộ phân kênh được dùng thường xuyên đến mức nó có ký hiệu sơ đồ mạch riêng

![](images/p299_2.png)

Bảng chân trị của bộ phân kênh 1-to-2 là

![](images/p300_1.png)

Dùng bộ giải mã 1-to-2 làm một phần của mạch, ta có thể biểu diễn mạch này dễ dàng

![](images/p300_2.png)

Mạch này có thể được mở rộng theo hai cách khác nhau. Bạn có thể tăng số tín hiệu được truyền đi, hoặc tăng số đầu vào được cho đi qua. Để tăng số đầu vào được cho đi qua chỉ cần một bộ giải mã dòng lớn hơn. Tăng số tín hiệu được truyền đi còn dễ hơn.

Ví dụ, một thiết bị chuyển một bộ hai tín hiệu tới một trong bốn tín hiệu là một ”bộ phân kênh 1-to-2 hai bit (two-bit)”. Mạch của nó là

![](images/p301_1.png)

hoặc bằng cách biểu diễn mạch như

![](images/p301_2.png)

![](images/p302_1.png)

cho thấy nó có thể là hai bộ phân kênh 1-to-2 một bit (one-bit) mà không làm thay đổi hành vi mong đợi.

Một bộ phân kênh 1-to-4 có thể dễ dàng được xây dựng từ các bộ phân kênh 1-to-2 như sau.

![](images/p302_2.png)

## 9.7 Bộ dồn kênh (Multiplexer)

*Bộ dồn kênh* (multiplexer), viết tắt là mux, là một thiết bị có nhiều đầu vào và một đầu ra.

Ký hiệu sơ đồ mạch của bộ dồn kênh là

![](images/p302_3.png)

Bảng chân trị của bộ dồn kênh 2-to-1 là

![](images/p303_1.png)

Dùng một bộ giải mã 1-to-2 làm một phần của mạch, ta có thể biểu diễn mạch này dễ dàng.

![](images/p303_2.png)

Bộ dồn kênh cũng có thể được mở rộng với cùng quy ước đặt tên như bộ phân kênh. Một mạch bộ dồn kênh 4-to-1 là

![](images/p304_1.png)

Đó là định nghĩa chính thức của bộ dồn kênh. Trong cách nói không chính thức, có rất nhiều nhầm lẫn. Cả bộ phân kênh lẫn bộ dồn kênh đều có tên gọi, chữ viết tắt, ký hiệu sơ đồ và mạch tương tự nhau, nên dễ nhầm lẫn. Thuật ngữ multiplexer, và chữ viết tắt mux, thường cũng được dùng để chỉ một bộ phân kênh, hoặc một bộ dồn kênh và một bộ phân kênh làm việc cùng nhau. Vì vậy, khi bạn nghe nói về một multiplexer, nó có thể có nghĩa khá khác.

## 9.8 Dùng nhiều mạch tổ hợp

Làm ví dụ về việc dùng nhiều mạch cùng nhau, ta sẽ làm một thiết bị có 16 đầu vào, biểu diễn một số bốn chữ số, đưa tới một màn hiển thị bảy đoạn (7-segment) bốn chữ số nhưng chỉ dùng một bộ mã hoá nhị phân sang bảy đoạn (binary-to-7-segment).

Trước hết, kiến trúc tổng thể của mạch cho ta thứ trông giống như mô tả đã đưa ra.

![](images/p305_1.png)

Hãy theo dõi mạch này và bạn có thể xác nhận rằng nó khớp với mô tả ở trên. Có 16 đầu vào chính. Có thêm hai đầu vào dùng để chọn chữ số nào sẽ được hiển thị. Có 28 đầu ra để điều khiển màn hiển thị bảy đoạn (7-segment) bốn chữ số. Mỗi lần chỉ có bốn đầu vào chính được mã hoá. Tuy nhiên, có thể bạn đã nhận ra một câu hỏi tiềm ẩn.

Khi một trong các chữ số được chọn, ba chữ số kia hiển thị gì? Hãy xem lại mạch của các bộ phân kênh và để ý rằng bất kỳ đường nào không được đầu vào A chọn đều bằng không. Vì vậy ba chữ số kia đều trống. Ta không có vấn đề gì, mỗi lần chỉ một chữ số hiển thị.

Hãy hình dung mạch này phức tạp đến mức nào bằng cách xem ladder logic tương đương.

![](images/p306_1.png)

Hãy để ý mạch lớn này được phát triển từ các phần nhỏ hơn nhanh như thế nào. Điều này đúng với hầu hết các mạch phức tạp: chúng được tạo thành từ các phần nhỏ hơn, cho phép người thiết kế trừu tượng hoá bớt một phần độ phức tạp và hiểu mạch như một tổng thể. Đôi khi người thiết kế thậm chí có thể lấy các thành phần mà người khác đã thiết kế và bỏ qua công việc thiết kế chi tiết.

Ngoài số lượng cổng tăng thêm, thiết kế này còn có một điểm yếu nữa. Bạn chỉ có thể thấy màn hiển thị từng chữ số một. Nếu có cách nào đó để xoay vòng qua bốn chữ số thật nhanh, bạn có thể có cảm giác cả bốn chữ số được hiển thị cùng lúc. Đó là việc của một mạch tuần tự, là chủ đề của vài chương tiếp theo.
