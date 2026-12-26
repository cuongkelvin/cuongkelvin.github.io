# Chương 7: MẠCH TỔ HỢP NỐI TIẾP-SONG SONG (SERIES-PARALLEL)

## 7.1 Mạch nối tiếp-song song (series-parallel) là gì?

Với các mạch nối tiếp đơn giản, mọi linh kiện được nối đầu nối đuôi (end-to-end) để tạo thành chỉ một đường cho electron chảy qua mạch:

![](images/p207_1.png)

Với các mạch song song đơn giản, mọi linh kiện được nối giữa cùng hai tập điểm chung về điện, tạo ra nhiều đường cho electron chảy từ đầu này của pin sang đầu kia:

![](images/p208_1.png)

Với mỗi cấu hình mạch cơ bản trong hai cấu hình này, ta có những bộ quy tắc cụ thể mô tả quan hệ điện áp, dòng điện và điện trở.

- **Mạch nối tiếp:**
- Các sụt áp cộng lại bằng điện áp tổng.
- Mọi linh kiện dùng chung một dòng điện (bằng nhau).
- Các điện trở cộng lại bằng điện trở tổng.
- **Mạch song song:**
- Mọi linh kiện dùng chung một điện áp (bằng nhau).
- Các dòng điện nhánh cộng lại bằng dòng điện tổng.
- Các điện trở giảm bớt thành điện trở tổng.

Tuy nhiên, nếu các linh kiện của mạch được nối tiếp (series-connected) ở một số phần và song song ở các phần khác, ta sẽ không thể áp dụng *một* bộ quy tắc duy nhất cho mọi phần của mạch đó. Thay vào đó, ta sẽ phải xác định phần nào của mạch là nối tiếp và phần nào là song song, rồi áp dụng có chọn lọc các quy tắc nối tiếp và song song khi cần để xác định điều đang xảy ra. Hãy lấy mạch sau làm ví dụ:

![](images/p209_1.png)

Mạch này không phải nối tiếp đơn giản cũng không phải song song đơn giản. Đúng hơn, nó chứa các yếu tố của cả hai. Dòng điện ra khỏi đáy pin, tách ra để đi qua R<sub>3</sub> và R<sub>4</sub>, nhập lại, rồi lại tách ra để đi qua R<sub>1</sub> và R<sub>2</sub>, rồi lại nhập lại để trở về đỉnh pin. Có nhiều hơn một đường cho dòng điện đi (không phải nối tiếp), nhưng lại có nhiều hơn hai tập điểm chung về điện trong mạch (không phải song song).

Vì mạch là tổ hợp của cả nối tiếp và song song, ta không thể áp dụng các quy tắc điện áp, dòng điện và điện trở ”theo hàng ngang của bảng” để bắt đầu phân tích như khi các mạch chỉ thuộc một loại. Ví dụ, nếu mạch trên là nối tiếp đơn giản, ta chỉ cần cộng R<sub>1</sub> tới R<sub>4</sub> để có điện trở tổng, giải dòng điện tổng, rồi giải mọi sụt áp. Tương tự, nếu mạch trên là song song đơn giản, ta chỉ cần giải các dòng điện nhánh, cộng các dòng điện nhánh để tính dòng điện tổng, rồi tính điện trở tổng từ điện áp tổng và dòng điện tổng. Tuy nhiên, lời giải của mạch này sẽ phức tạp hơn.

Bảng vẫn sẽ giúp ta quản lý các giá trị khác nhau cho các mạch tổ hợp nối tiếp-song song (series-parallel), nhưng ta sẽ phải cẩn thận về cách và chỗ áp dụng các quy tắc khác nhau cho nối tiếp và song song. Tất nhiên, Ohm’s Law vẫn đúng như cũ để xác định các giá trị trong một cột dọc của bảng.

Nếu ta xác định được phần nào của mạch là nối tiếp và phần nào là song song, ta có thể phân tích nó theo từng giai đoạn, tiếp cận từng phần một, dùng các quy tắc thích hợp để xác định quan hệ điện áp, dòng điện và điện trở. Phần còn lại của chương này sẽ dành để chỉ cho bạn các kỹ thuật làm việc này.

- **ÔN TẬP:**
- Các quy tắc của mạch nối tiếp và song song phải được áp dụng có chọn lọc cho các mạch chứa cả hai kiểu kết nối.

## 7.2 Kỹ thuật phân tích

Mục tiêu của việc phân tích mạch resistor nối tiếp-song song (series-parallel) là có thể xác định mọi sụt áp, dòng điện và power tiêu tán trong mạch. Chiến lược chung để đạt mục tiêu này như sau:

- Bước 1: Đánh giá những resistor nào trong mạch được nối với nhau theo kiểu nối tiếp đơn giản hoặc song song đơn giản.
- Bước 2: Vẽ lại (Re-draw) mạch, thay mỗi tổ hợp resistor nối tiếp hoặc song song đã xác định ở bước 1 bằng một resistor duy nhất có giá trị tương đương (equivalent-value). Nếu dùng bảng để quản lý các biến, hãy tạo một cột mới trong bảng cho mỗi điện trở tương đương.
- Bước 3: Lặp lại bước 1 và 2 cho tới khi toàn bộ mạch được rút gọn về một resistor tương đương.
- Bước 4: Tính dòng điện tổng từ điện áp tổng và điện trở tổng (I=E/R).
- Bước 5: Lấy các giá trị điện áp tổng và dòng điện tổng, quay lại bước cuối cùng trong quá trình rút gọn mạch và điền các giá trị đó vào chỗ thích hợp.
- Bước 6: Từ các điện trở đã biết và các giá trị điện áp tổng / dòng điện tổng ở bước 5, dùng Ohm’s Law để tính các giá trị chưa biết (điện áp hoặc dòng điện) (E=IR hoặc I=E/R).
- Bước 7: Lặp lại bước 5 và 6 cho tới khi biết mọi giá trị điện áp và dòng điện trong cấu hình mạch ban đầu. Về cơ bản, bạn sẽ đi từng bước một (step-by-step) từ phiên bản đơn giản hoá của mạch trở lại dạng phức tạp ban đầu của nó, điền các giá trị điện áp và dòng điện vào chỗ thích hợp cho tới khi biết mọi giá trị điện áp và dòng điện.
- Bước 8: Tính power tiêu tán từ các giá trị điện áp, dòng điện và/hoặc điện trở đã biết.

Nghe có vẻ là một quy trình đáng sợ, nhưng nó dễ hiểu hơn nhiều qua ví dụ so với qua mô tả.

![](images/p211_1.png)

Trong mạch ví dụ trên, R<sub>1</sub> và R<sub>2</sub> được nối theo kiểu song song đơn giản, R<sub>3</sub> và R<sub>4</sub> cũng vậy. Sau khi đã xác định, các phần này cần được chuyển thành các resistor đơn tương đương, và mạch được vẽ lại (re-drawn):

![](images/p211_2.png)

Ký hiệu gạch chéo kép (//) biểu thị ”song song” để cho thấy các giá trị resistor tương đương được tính bằng công thức 1/(1/R). Resistor 71.429 Ω ở trên cùng của mạch là tương đương của R<sub>1</sub> và R<sub>2</sub> song song với nhau. Resistor 127.27 Ω ở dưới cùng là tương đương của R<sub>3</sub> và R<sub>4</sub> song song với nhau.

Bảng của ta có thể được mở rộng để gồm các resistor tương đương này trong các cột riêng của chúng:

![](images/p212_1.png)

Giờ hẳn đã thấy rõ mạch đã được rút gọn về một cấu hình nối tiếp đơn giản chỉ với hai điện trở (tương đương). Bước rút gọn cuối cùng là cộng hai điện trở này để có điện trở tổng của mạch. Khi cộng hai điện trở tương đương đó, ta được điện trở 198.70 Ω. Giờ, ta có thể vẽ lại (re-draw) mạch thành một điện trở tương đương duy nhất và thêm con số điện trở tổng vào cột ngoài cùng bên phải của bảng. Hãy để ý rằng cột ”Total” đã được ghi nhãn lại (R<sub>1</sub>//R<sub>2</sub>−−R<sub>3</sub>//R<sub>4</sub>) để cho biết nó liên hệ về điện thế nào với các cột số liệu khác. Ký hiệu ”−−” được dùng ở đây để biểu thị ”nối tiếp”, cũng như ký hiệu ”//” được dùng để biểu thị ”song song”.

![](images/p212_2.png)

Giờ, có thể xác định dòng điện tổng của mạch bằng cách áp dụng Ohm’s Law (I=E/R) cho cột ”Total” trong bảng:

![](images/p213_1.png)

Quay lại hình vẽ mạch tương đương, giá trị dòng điện tổng 120.78 milliamp được cho thấy là dòng điện duy nhất ở đây:

![](images/p213_2.png)

Giờ ta bắt đầu làm ngược lại trong chuỗi các lần vẽ lại (re-drawings) mạch để trở về cấu hình ban đầu. Bước tiếp theo là tới mạch trong đó R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> nối tiếp:

![](images/p213_3.png)

Vì R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> nối tiếp với nhau, dòng điện qua hai bộ điện trở tương đương đó phải như nhau. Hơn nữa, dòng điện qua chúng phải bằng dòng điện tổng, nên ta có thể điền các giá trị dòng điện thích hợp vào bảng, chỉ cần chép con số dòng điện từ cột Total sang các cột R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub>:

![](images/p214_1.png)

Giờ, biết dòng điện qua các resistor tương đương R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub>, ta có thể áp dụng Ohm’s Law (E=IR) cho hai cột dọc bên phải để tìm sụt áp trên chúng:

![](images/p214_2.png)

Vì ta biết R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> là các tương đương của resistor song song, và ta biết sụt áp trong mạch song song là như nhau, ta có thể chuyển các sụt áp tương ứng sang các cột thích hợp trong bảng cho từng resistor riêng đó. Nói cách khác, ta lùi thêm một bước nữa trong chuỗi hình vẽ về cấu hình ban đầu, và hoàn thành bảng tương ứng:

![](images/p215_1.png)

Cuối cùng, phần ban đầu của bảng (các cột R<sub>1</sub> tới R<sub>4</sub>) đã có đủ giá trị để hoàn tất. Áp dụng Ohm’s Law cho các cột dọc còn lại (I=E/R), ta có thể xác định dòng điện qua từng R<sub>1</sub>, R<sub>2</sub>, R<sub>3</sub> và R<sub>4</sub>:

![](images/p215_2.png)

Sau khi đã tìm được mọi giá trị điện áp và dòng điện của mạch này, ta có thể ghi các giá trị đó lên sơ đồ mạch như sau:

![](images/p216_1.png)

Để kiểm tra lần cuối bài làm, ta có thể xem các giá trị dòng điện đã tính có cộng lại đúng bằng tổng hay không. Vì R<sub>1</sub> và R<sub>2</sub> song song, các dòng điện của chúng cộng lại phải bằng tổng 120.78 mA. Tương tự, vì R<sub>3</sub> và R<sub>4</sub> song song, các dòng điện của chúng cộng lại cũng phải bằng tổng 120.78 mA. Bạn có thể tự kiểm tra để xác minh rằng các con số này quả thực cộng lại đúng như mong đợi.

Cũng có thể dùng mô phỏng máy tính để kiểm chứng độ chính xác của các con số này. Phân tích SPICE sau sẽ cho thấy mọi điện áp và dòng điện của resistor (hãy để ý các nguồn điện áp ”giả” (”dummy”) cảm nhận dòng điện (current-sensing) vi1, vi2, . . . nối tiếp với từng resistor trong netlist, cần thiết để chương trình máy tính SPICE theo dõi dòng điện qua từng đường). Các nguồn điện áp này sẽ được đặt giá trị không volt mỗi cái để chúng hoàn toàn không ảnh hưởng tới mạch.

![](images/p217_1.png)

```
series-parallel circuit
v1 1 0
vi1 1 2 dc 0
vi2 1 3 dc 0
r1 2 4 100
r2 3 4 250
vi3 4 5 dc 0
vi4 4 6 dc 0
r3 5 0 350
r4 6 0 200
.dc v1 24 24 1
.print dc v(2,4) v(3,4) v(5,0) v(6,0)
.print dc i(vi1) i(vi2) i(vi3) i(vi4)
.end
```

Tôi đã chú thích các con số đầu ra của SPICE để chúng dễ đọc hơn, ghi rõ con số điện áp và dòng điện nào thuộc về resistor nào.

```
v1            v(2,4)      v(3,4)      v(5)        v(6)
2.400E+01     8.627E+00   8.627E+00   1.537E+01   1.537E+01
Battery       R1 voltage  R2 voltage  R3 voltage  R4 voltage
voltage

v1            i(vi1)      i(vi2)      i(vi3)      i(vi4)
2.400E+01     8.627E-02   3.451E-02   4.392E-02   7.686E-02
Battery       R1 current  R2 current  R3 current  R4 current
voltage
```

Như bạn thấy, mọi con số đều khớp với các giá trị ta đã tính.

- **ÔN TẬP:**
- Để phân tích một mạch tổ hợp nối tiếp-song song (series-parallel), hãy làm theo các bước sau:
- Rút gọn mạch ban đầu về một resistor tương đương duy nhất, vẽ lại (re-drawing) mạch ở mỗi bước rút gọn khi các phần nối tiếp đơn giản và song song đơn giản được rút gọn thành các resistor đơn tương đương.
- Giải điện trở tổng.
- Giải dòng điện tổng (I=E/R).
- Xác định sụt áp trên các resistor tương đương và các dòng điện nhánh từng giai đoạn một, làm ngược lại để trở về cấu hình mạch ban đầu.

## 7.3 Vẽ lại (Re-drawing) các sơ đồ phức tạp

Thông thường, các mạch phức tạp không được sắp xếp thành những sơ đồ mạch đẹp đẽ, gọn gàng, sạch sẽ cho ta theo dõi. Chúng thường được vẽ theo cách khiến khó theo dõi linh kiện nào nối tiếp và linh kiện nào song song với nhau. Mục đích của mục này là chỉ cho bạn một phương pháp hữu ích để vẽ lại (re-drawing) sơ đồ mạch một cách gọn gàng và ngăn nắp. Giống như chiến lược rút gọn theo giai đoạn (stage-reduction) để giải các mạch tổ hợp nối tiếp-song song (series-parallel), đây là một phương pháp dễ minh hoạ hơn là mô tả.

Hãy bắt đầu với sơ đồ mạch (rối rắm) sau. Có lẽ sơ đồ này ban đầu được một kỹ thuật viên hay kỹ sư vẽ như vậy. Có lẽ nó được phác ra khi ai đó lần theo dây và các mối nối của một mạch thực. Dù thế nào, đây là nó với tất cả sự xấu xí:

![](images/p218_1.png)

Với mạch điện và sơ đồ mạch, chiều dài và cách đi dây nối các linh kiện trong mạch không quan trọng lắm. (Thực ra, trong một số mạch AC nó trở nên then chốt, và dây rất dài có thể góp thêm điện trở không mong muốn cho cả mạch AC lẫn DC, nhưng trong phần lớn trường hợp chiều dài dây không liên quan.) Điều này có nghĩa là ta có thể kéo dài, thu ngắn và/hoặc uốn cong dây nối mà không ảnh hưởng tới hoạt động của mạch.

Chiến lược tôi thấy dễ áp dụng nhất là bắt đầu bằng việc lần theo dòng điện từ một cực của pin vòng sang cực kia, đi theo vòng linh kiện gần pin nhất và tạm thời bỏ qua mọi dây và linh kiện khác. Trong khi lần theo đường của vòng, hãy đánh dấu mỗi resistor với cực tính thích hợp của sụt áp.

Trong trường hợp này, tôi sẽ bắt đầu lần theo mạch này tại cực âm của pin và kết thúc tại cực dương, theo cùng hướng chung mà electron sẽ chảy. Khi lần theo hướng này, tôi sẽ đánh dấu mỗi resistor với cực tính âm ở phía đi vào và dương ở phía đi ra, vì đó là cực tính thực tế khi electron (mang điện tích âm) đi vào và đi ra khỏi một resistor:

![](images/p219_1.png)

Mọi linh kiện gặp trên vòng ngắn này được vẽ theo chiều dọc theo thứ tự:

![](images/p220_1.png)

Giờ, tiếp tục lần theo các vòng linh kiện bất kỳ được nối quanh các linh kiện vừa lần theo. Trong trường hợp này, có một vòng quanh R<sub>1</sub> tạo bởi R<sub>2</sub>, và một vòng khác quanh R<sub>3</sub> tạo bởi R<sub>4</sub>:

![](images/p220_2.png)

Lần theo các vòng đó, tôi vẽ R<sub>2</sub> và R<sub>4</sub> song song lần lượt với R<sub>1</sub> và R<sub>3</sub> trên sơ đồ dọc. Ghi nhận cực tính của sụt áp trên R<sub>3</sub> và R<sub>1</sub>, tôi đánh dấu R<sub>4</sub> và R<sub>2</sub> tương tự:

![](images/p221_1.png)

Giờ ta có một mạch rất dễ hiểu và dễ phân tích. Trong trường hợp này, nó giống hệt cấu hình nối tiếp-song song (series-parallel) bốn resistor (four-resistor) ta đã xem xét ở đầu chương.

Hãy xem một ví dụ khác, còn xấu xí hơn ví dụ trước:

![](images/p221_2.png)

Vòng đầu tiên tôi sẽ lần theo là từ phía âm (-) của pin, qua R<sub>6</sub>, qua R<sub>1</sub>, và trở về đầu dương (+) của pin:

![](images/p222_1.png)

Vẽ lại (Re-drawing) theo chiều dọc và theo dõi cực tính sụt áp dọc đường, mạch tương đương của ta ban đầu trông như sau:

![](images/p222_2.png)

Tiếp theo, ta có thể tiếp tục đi theo vòng kế tiếp quanh một trong các resistor đã lần theo (R<sub>6</sub>), trong trường hợp này là vòng tạo bởi R<sub>5</sub> và R<sub>7</sub>. Như trước, ta bắt đầu ở đầu âm của R<sub>6</sub> và đi tới đầu dương của R<sub>6</sub>, đánh dấu cực tính sụt áp trên R<sub>7</sub> và R<sub>5</sub> khi đi qua:

![](images/p223_1.png)

Giờ ta thêm vòng R<sub>5</sub>−−R<sub>7</sub> vào hình vẽ dọc. Hãy để ý cực tính sụt áp trên R<sub>7</sub> và R<sub>5</sub> tương ứng với cực tính của R<sub>6</sub> thế nào, và điều này giống với những gì ta thấy khi lần theo R<sub>7</sub> và R<sub>5</sub> trong mạch ban đầu:

![](images/p223_2.png)

Ta lặp lại quy trình một lần nữa, xác định và lần theo một vòng khác quanh một resistor đã lần theo (already-traced). Trong trường hợp này, vòng R<sub>3</sub>−−R<sub>4</sub> quanh R<sub>5</sub> có vẻ là vòng tốt để lần theo tiếp:

![](images/p224_1.png)

Thêm vòng R<sub>3</sub>−−R<sub>4</sub> vào hình vẽ dọc, cũng đánh dấu đúng cực tính:

![](images/p224_2.png)

Khi chỉ còn một resistor cuối cùng cần lần theo, bước tiếp theo là hiển nhiên: lần theo vòng tạo bởi R<sub>2</sub> quanh R<sub>3</sub>:

![](images/p225_1.png)

Thêm R<sub>2</sub> vào hình vẽ dọc, và ta đã xong! Kết quả là một sơ đồ rất dễ hiểu so với sơ đồ ban đầu:

![](images/p225_2.png)

Bố trí đơn giản hoá này giúp rất nhiều cho việc xác định bắt đầu từ đâu và tiến hành thế nào khi rút gọn mạch về một điện trở tương đương (tổng) duy nhất. Hãy để ý rằng khi mạch đã được vẽ lại (re-drawn), tất cả những gì ta phải làm là bắt đầu từ phía bên phải (right-hand) và làm dần sang trái, rút gọn các tổ hợp resistor nối tiếp đơn giản (simple-series) và song song đơn giản (simple-parallel) từng nhóm một cho tới khi xong.

Trong trường hợp cụ thể này, ta sẽ bắt đầu với tổ hợp song song đơn giản của R<sub>2</sub> và R<sub>3</sub>, rút gọn nó về một điện trở duy nhất. Sau đó, ta sẽ lấy điện trở tương đương đó (R<sub>2</sub>//R<sub>3</sub>) và điện trở nối tiếp với nó (R<sub>4</sub>), rút gọn chúng về một điện trở tương đương khác (R<sub>2</sub>//R<sub>3</sub>−−R<sub>4</sub>). Tiếp theo, ta sẽ tính tương đương song song của điện trở đó (R<sub>2</sub>//R<sub>3</sub>−−R<sub>4</sub>) với R<sub>5</sub>, rồi nối tiếp với R<sub>7</sub>, rồi song song với R<sub>6</sub>, rồi nối tiếp với R<sub>1</sub> để có điện trở tổng của cả mạch.

Từ đó ta có thể tính dòng điện tổng từ điện áp tổng và điện trở tổng (I=E/R), rồi ”mở rộng” mạch trở lại dạng ban đầu từng giai đoạn một, phân bổ các giá trị điện áp và dòng điện thích hợp cho các điện trở khi đi qua.

- **ÔN TẬP:**
- Dây trong sơ đồ và trong mạch thực có thể được kéo dài, thu ngắn và/hoặc di chuyển mà không ảnh hưởng tới hoạt động của mạch.
- Để đơn giản hoá một sơ đồ mạch rối rắm, hãy làm theo các bước sau:
- Lần theo dòng điện từ một phía của pin sang phía kia, đi theo bất kỳ đường đơn (”vòng”) nào về pin. Đôi khi bắt đầu với vòng chứa nhiều linh kiện nhất sẽ tốt hơn, nhưng bất kể đi đường nào kết quả cũng sẽ chính xác. Đánh dấu cực tính sụt áp trên từng resistor khi lần theo vòng. Vẽ những linh kiện gặp dọc vòng này vào một sơ đồ dọc.
- Đánh dấu các linh kiện đã lần theo trong sơ đồ ban đầu và lần theo các vòng linh kiện còn lại trong mạch. Dùng các dấu cực tính trên các linh kiện đã lần theo làm hướng dẫn cho việc cái gì nối vào đâu. Cũng ghi các linh kiện mới trong các vòng lên sơ đồ vẽ lại (re-draw) dọc.
- Lặp lại bước cuối bao nhiêu lần tuỳ cần cho tới khi mọi linh kiện trong sơ đồ ban đầu đã được lần theo.

## 7.4 Phân tích hỏng hóc linh kiện

*”Tôi cho rằng tôi hiểu một phương trình khi tôi có thể dự đoán các tính chất của nghiệm của nó, mà không thực sự giải nó.”*

**P.A.M Dirac, nhà vật lý**

Câu nói đó của Dirac rất đúng. Sửa đổi một chút, tôi có thể mở rộng sự sáng suốt của ông sang mạch điện bằng cách nói: ”Tôi cho rằng tôi hiểu một mạch khi tôi có thể dự đoán ảnh hưởng gần đúng của các thay đổi khác nhau lên nó mà không thực sự thực hiện phép tính nào.”

Ở cuối chương mạch nối tiếp và song song, ta đã xem xét ngắn gọn cách phân tích mạch theo kiểu *định tính* thay vì *định lượng*. Xây dựng kỹ năng này là một bước quan trọng để trở thành người troubleshooting mạch điện thành thạo. Một khi bạn hiểu thấu đáo một hỏng hóc cụ thể bất kỳ sẽ ảnh hưởng tới mạch thế nào (tức là bạn không phải làm phép tính nào để dự đoán kết quả), sẽ dễ hơn nhiều để làm theo chiều ngược lại: xác định chính xác nguồn gốc sự cố bằng cách đánh giá mạch đang hoạt động thế nào.

Cũng ở cuối chương mạch nối tiếp và song song, ta đã thấy phương pháp bảng hỗ trợ phân tích hỏng hóc cũng tốt như khi phân tích các mạch khoẻ mạnh. Ta có thể đưa kỹ thuật này tiến thêm một bước và điều chỉnh nó cho phân tích hoàn toàn định tính. *”Định tính”* (*”qualitative”*) ở đây, ý tôi là làm việc với các ký hiệu biểu thị ”tăng”, ”giảm” và ”như cũ” thay vì các con số chính xác. Ta vẫn có thể dùng các nguyên tắc của mạch nối tiếp và song song, và các khái niệm của Ohm’s Law, chỉ là ta sẽ dùng các *tính chất* bằng ký hiệu thay vì các *lượng* bằng số. Làm như vậy, ta có thể có thêm ”cảm nhận” trực giác về cách mạch hoạt động thay vì dựa vào các phương trình trừu tượng, đạt tới định nghĩa ”hiểu” của Dirac.

Nói thế đủ rồi. Hãy thử kỹ thuật này trên một ví dụ mạch thực và xem nó hoạt động thế nào:

![](images/p227_1.png)

Đây là mạch ”rối rắm” đầu tiên ta đã sắp xếp lại để phân tích ở mục trước. Vì bạn đã biết mạch cụ thể này rút gọn thành các phần nối tiếp và song song thế nào, tôi sẽ bỏ qua quy trình và đi thẳng tới dạng cuối cùng:

![](images/p227_2.png)

R<sub>3</sub> và R<sub>4</sub> song song với nhau; R<sub>1</sub> và R<sub>2</sub> cũng vậy. Các tương đương song song của R<sub>3</sub>//R<sub>4</sub> và R<sub>1</sub>//R<sub>2</sub> nối tiếp với nhau. Biểu diễn ở dạng ký hiệu, điện trở tổng của mạch này như sau:

R<sub>Total</sub> = (R<sub>1</sub>//R<sub>2</sub>)−−(R<sub>3</sub>//R<sub>4</sub>)

Trước tiên, ta cần lập một bảng với mọi hàng và cột cần thiết cho mạch này:

![](images/p228_1.png)

Tiếp theo, ta cần một kịch bản hỏng hóc. Giả sử resistor R<sub>2</sub> bị hỏng ngắn mạch. Ta sẽ giả định mọi linh kiện khác giữ nguyên giá trị ban đầu. Vì ta sẽ phân tích mạch này theo kiểu định tính thay vì định lượng, ta sẽ không điền con số thực nào vào bảng. Với đại lượng nào không đổi sau hỏng hóc linh kiện, ta sẽ dùng từ ”same” (như cũ) để biểu thị ”không thay đổi so với trước”. Với đại lượng nào đã thay đổi do hỏng hóc, ta sẽ dùng mũi tên xuống cho ”giảm” và mũi tên lên cho ”tăng”. Như thường lệ, ta bắt đầu bằng việc điền các ô của bảng cho các điện trở riêng và điện áp tổng, tức các giá trị ”đã cho”:

![](images/p228_2.png)

Giá trị ”đã cho” duy nhất khác với trạng thái bình thường của mạch là R<sub>2</sub>, mà ta đã nói là bị hỏng ngắn mạch (điện trở thấp bất thường). Mọi giá trị ban đầu khác đều như trước, được biểu thị bằng các ô ”same”. Tất cả những gì ta phải làm bây giờ là áp dụng Ohm’s Law và các nguyên tắc nối tiếp-song song (series-parallel) quen thuộc để xác định điều gì sẽ xảy ra với mọi giá trị khác của mạch.

Trước tiên, ta cần xác định điều gì xảy ra với điện trở của các phần song song R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub>. Nếu cả R<sub>3</sub> lẫn R<sub>4</sub> đều không đổi giá trị điện trở, thì tổ hợp song song của chúng cũng không đổi. Tuy nhiên, vì điện trở của R<sub>2</sub> đã giảm trong khi R<sub>1</sub> giữ nguyên, tổ hợp song song của chúng cũng phải giảm điện trở:

![](images/p228_3.png)

Giờ, ta cần tìm xem điều gì xảy ra với điện trở tổng. Phần này dễ: khi ta chỉ xử lý một thay đổi linh kiện trong mạch, thay đổi của điện trở tổng sẽ cùng hướng với thay đổi của linh kiện hỏng. Điều này không có nghĩa là *độ lớn* thay đổi giữa linh kiện riêng và cả mạch sẽ như nhau, mà chỉ là *hướng* thay đổi. Nói cách khác, nếu bất kỳ resistor đơn lẻ nào giảm giá trị, thì điện trở tổng của mạch cũng phải giảm, và ngược lại (vice versa). Trong trường hợp này, vì R<sub>2</sub> là linh kiện hỏng duy nhất, và điện trở của nó đã giảm, điện trở tổng *phải* giảm:

![](images/p228_4.png)

Giờ ta có thể áp dụng Ohm’s Law (theo kiểu định tính) cho cột Total trong bảng. Với việc điện áp tổng giữ nguyên và điện trở tổng giảm, ta có thể kết luận rằng dòng điện tổng phải tăng (I=E/R).

Trong trường hợp bạn chưa quen với việc đánh giá định tính một phương trình, nó hoạt động như sau. Trước tiên, ta viết phương trình đã giải theo đại lượng chưa biết. Trong trường hợp này, ta đang cố giải dòng điện, khi biết điện áp và điện trở:

![](images/p229_1.png)

Giờ phương trình đã ở dạng đúng, ta đánh giá ”I” sẽ có thay đổi gì (nếu có), khi biết (các) thay đổi của ”E” và ”R”:

![](images/p229_2.png)

Nếu mẫu số của một phân số giảm giá trị trong khi tử số giữ nguyên, thì giá trị tổng thể của phân số phải tăng:

![](images/p229_3.png)

Do đó, Ohm’s Law (I=E/R) cho ta biết dòng điện (I) sẽ tăng. Ta sẽ đánh dấu kết luận này trong bảng bằng một mũi tên ”lên”:

![](images/p229_4.png)

Khi mọi ô điện trở trong bảng đã được điền và mọi đại lượng trong cột Total đã được xác định, ta có thể tiếp tục xác định các điện áp và dòng điện khác. Biết rằng điện trở tổng trong bảng này là kết quả của R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> *nối tiếp*, ta biết giá trị dòng điện tổng sẽ bằng dòng điện trong R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> (vì các linh kiện nối tiếp dùng chung một dòng điện). Do đó, nếu dòng điện tổng tăng, thì dòng điện qua R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> cũng phải tăng khi R<sub>2</sub> hỏng:

![](images/p229_5.png)

Về cơ bản, những gì ta đang làm ở đây với cách dùng định tính Ohm’s Law và các quy tắc của mạch nối tiếp và song song không khác gì những gì ta đã làm trước đây với các con số. Thực ra, nó dễ hơn nhiều vì bạn không phải lo mắc lỗi số học hay lỗi bấm phím máy tính trong một phép tính. Thay vào đó, bạn chỉ tập trung vào các *nguyên tắc* đằng sau các phương trình. Từ bảng trên, ta có thể thấy Ohm’s Law sẽ áp dụng được cho các cột R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub>. Với R<sub>3</sub>//R<sub>4</sub>, ta tìm xem điều gì xảy ra với điện áp, khi dòng điện tăng và điện trở không đổi. Theo trực giác, ta có thể thấy điều này phải dẫn tới tăng điện áp trên tổ hợp song song R<sub>3</sub>//R<sub>4</sub>:

![](images/p230_1.png)

Nhưng làm sao ta áp dụng cùng công thức Ohm’s Law (E=IR) cho cột R<sub>1</sub>//R<sub>2</sub>, nơi điện trở giảm *và* dòng điện tăng? Rất dễ xác định nếu chỉ có một biến thay đổi, như với R<sub>3</sub>//R<sub>4</sub>, nhưng khi hai biến cùng thay đổi và không có con số cụ thể nào để làm việc, Ohm’s Law sẽ không giúp được nhiều. Tuy nhiên, có một quy tắc khác ta có thể áp dụng theo chiều *ngang* để xác định điều gì xảy ra với điện áp trên R<sub>1</sub>//R<sub>2</sub>: quy tắc điện áp trong mạch nối tiếp. Nếu các điện áp trên R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub> cộng lại bằng điện áp tổng (pin) và ta biết điện áp R<sub>3</sub>//R<sub>4</sub> đã tăng trong khi điện áp tổng giữ nguyên, thì điện áp trên R<sub>1</sub>//R<sub>2</sub> *phải* giảm khi giá trị điện trở của R<sub>2</sub> thay đổi:

![](images/p230_2.png)

Giờ ta đã sẵn sàng chuyển sang một số cột mới trong bảng. Biết rằng R<sub>3</sub> và R<sub>4</sub> tạo thành phần song song R<sub>3</sub>//R<sub>4</sub>, và biết rằng điện áp là như nhau trên các linh kiện song song, sự tăng điện áp thấy trên tổ hợp song song R<sub>3</sub>//R<sub>4</sub> cũng phải thấy trên riêng R<sub>3</sub> và R<sub>4</sub>:

![](images/p230_3.png)

Với R<sub>1</sub> và R<sub>2</sub> cũng vậy. Sự giảm điện áp thấy trên tổ hợp song song của R<sub>1</sub> và R<sub>2</sub> sẽ được thấy trên riêng R<sub>1</sub> và R<sub>2</sub>:

![](images/p230_4.png)

Áp dụng Ohm’s Law theo chiều dọc cho các cột có giá trị điện trở không đổi (”same”), ta có thể biết dòng điện qua các linh kiện đó sẽ thế nào. Điện áp tăng trên một điện trở không đổi dẫn tới dòng điện tăng. Ngược lại, điện áp giảm trên một điện trở không đổi dẫn tới dòng điện giảm:

![](images/p230_5.png)

Một lần nữa ta lại ở vào tình thế mà Ohm’s Law không giúp được: với R<sub>2</sub>, cả điện áp và điện trở đều đã giảm, nhưng không biết mỗi cái đã thay đổi *bao nhiêu*, ta không thể dùng công thức I=E/R để xác định định tính thay đổi dòng điện kết quả. Tuy nhiên, ta vẫn có thể áp dụng các quy tắc của mạch nối tiếp và song song theo chiều *ngang*. Ta biết dòng điện qua tổ hợp song song R<sub>1</sub>//R<sub>2</sub> đã tăng, và ta cũng biết dòng điện qua R<sub>1</sub> đã giảm. Một trong các quy tắc của mạch song song là dòng điện tổng bằng tổng các dòng điện nhánh riêng. Trong trường hợp này, dòng điện qua R<sub>1</sub>//R<sub>2</sub> bằng dòng điện qua R<sub>1</sub> cộng với dòng điện qua R<sub>2</sub>. Nếu dòng điện qua R<sub>1</sub>//R<sub>2</sub> đã tăng trong khi dòng điện qua R<sub>1</sub> đã giảm, dòng điện qua R<sub>2</sub> *phải* tăng:

![](images/p231_1.png)

Và như vậy, bảng giá trị định tính của ta đã hoàn thành. Bài tập cụ thể này có thể trông vất vả do tất cả những lời bình chi tiết, nhưng quy trình thực tế có thể được thực hiện rất nhanh khi đã thực hành một chút. Một điều quan trọng cần nhận ra ở đây là quy trình chung không khác mấy so với phân tích định lượng: bắt đầu với các giá trị đã biết, rồi xác định điện trở tổng, rồi dòng điện tổng, rồi chuyển các con số điện áp và dòng điện sang các cột thích hợp theo những gì quy tắc của mạch nối tiếp và song song cho phép.

Có thể ghi nhớ một vài quy tắc chung để hỗ trợ và/hoặc kiểm tra tiến độ khi tiến hành phân tích như vậy:

- Với bất kỳ hỏng hóc *một* linh kiện nào (hở hoặc ngắn mạch), điện trở tổng sẽ luôn thay đổi cùng hướng (tăng hoặc giảm) với thay đổi điện trở của linh kiện hỏng.
- Khi một linh kiện bị hỏng ngắn mạch, điện trở của nó luôn giảm. Ngoài ra, dòng điện qua nó sẽ tăng, và điện áp trên nó *có thể* giảm. Tôi nói ”có thể” vì trong một số trường hợp nó sẽ giữ nguyên (ví dụ điển hình: một mạch song song đơn giản với nguồn điện lý tưởng).
- Khi một linh kiện bị hỏng hở, điện trở của nó luôn tăng. Dòng điện qua linh kiện đó sẽ giảm về không, vì nó là một đường điện không hoàn chỉnh (không thông mạch). Điều này *có thể* dẫn tới tăng điện áp trên nó. Ngoại lệ nêu trên cũng áp dụng ở đây: trong một mạch song song đơn giản với nguồn điện áp lý tưởng, điện áp trên một linh kiện hỏng hở (open-failed) sẽ không đổi.

## 7.5 Lắp ráp các mạch resistor nối tiếp-song song (series-parallel)

Một lần nữa, khi lắp các mạch pin/resistor, người học hay người chơi điện tử đứng trước nhiều cách lắp ráp khác nhau. Có lẽ phổ biến nhất là *solderless breadboard*: một nền tảng để lắp các mạch tạm thời bằng cách cắm linh kiện và dây vào một lưới các điểm nối với nhau. Breadboard trông chẳng khác gì một khung nhựa có hàng trăm lỗ nhỏ. Tuy nhiên, bên dưới mỗi lỗ là một kẹp lò xo nối với các kẹp lò xo khác bên dưới các lỗ khác. Kiểu kết nối giữa các lỗ đơn giản và đồng đều:

![](images/p232_1.png)

Giả sử ta muốn lắp mạch tổ hợp nối tiếp-song song (series-parallel) sau trên breadboard:

![](images/p232_2.png)

Cách được khuyến nghị để làm việc này trên breadboard là sắp xếp các resistor theo gần đúng cùng kiểu như trong sơ đồ, để dễ đối chiếu với sơ đồ. Nếu cần 24 volt mà ta chỉ có pin 6-volt, có thể nối bốn pin nối tiếp để đạt cùng hiệu quả:

![](images/p233_1.png)

Đây hoàn toàn không phải cách duy nhất để nối bốn resistor này với nhau tạo thành mạch trong sơ đồ. Hãy xét cách bố trí thay thế này:

![](images/p233_2.png)

Nếu muốn bền lâu hơn mà không phải dùng tới hàn hay quấn dây (wire-wrapping), có thể chọn lắp mạch này trên một *terminal strip* (còn gọi là *barrier strip*, hay *terminal block*). Trong phương pháp này, linh kiện và dây được cố định bằng lực kẹp cơ học bên dưới các vít hoặc kẹp chắc gắn vào các thanh kim loại nhỏ. Đến lượt mình, các thanh kim loại được gắn trên một thân không dẫn điện để giữ chúng cách ly về điện với nhau.

Lắp mạch với linh kiện cố định trên terminal strip không dễ như cắm linh kiện vào breadboard, chủ yếu vì các linh kiện không thể được sắp xếp vật lý cho giống bố trí sơ đồ. Thay vào đó, người lắp phải hiểu cách ”uốn” cách biểu diễn của sơ đồ thành bố trí thực tế (real-world) của terminal strip. Hãy xét một ví dụ về cách cùng mạch bốn resistor (four-resistor) đó có thể được lắp trên terminal strip:

![](images/p234_1.png)

Một bố trí terminal strip khác, dễ hiểu và dễ đối chiếu với sơ đồ hơn, là gắn các resistor song song (R<sub>1</sub>//R<sub>2</sub> và R<sub>3</sub>//R<sub>4</sub>) vào cùng hai điểm cực trên terminal strip như thế này:

![](images/p234_2.png)

Lắp các mạch phức tạp hơn trên terminal strip cần cùng các kỹ năng suy luận không gian (spatial-reasoning), nhưng tất nhiên đòi hỏi cẩn thận và lên kế hoạch kỹ hơn. Hãy lấy ví dụ mạch phức tạp này, biểu diễn ở dạng sơ đồ:

![](images/p235_1.png)

Terminal strip dùng trong ví dụ trước chỉ vừa đủ cực để gắn cả bảy resistor cần cho mạch này! Sẽ là một thử thách để xác định mọi kết nối dây cần thiết giữa các resistor, nhưng với sự kiên nhẫn thì có thể làm được. Trước tiên, bắt đầu bằng việc lắp và ghi nhãn mọi resistor trên terminal strip. Sơ đồ mạch ban đầu sẽ được đặt cạnh mạch trên terminal strip để tham khảo:

![](images/p235_2.png)

Tiếp theo, bắt đầu nối các linh kiện với nhau từng dây một như trong sơ đồ. Tô đè (Over-draw) các đường nối trong sơ đồ để đánh dấu đã hoàn thành trên mạch thực. Hãy theo dõi chuỗi hình minh hoạ này khi từng dây riêng được xác định trên sơ đồ, rồi được thêm vào mạch thực:

![](images/p236_1.png)

![](images/p237_1.png)

![](images/p238_1.png)

![](images/p239_1.png)

![](images/p240_1.png)

![](images/p241_1.png)

Dù có thể có những biến thể nhỏ với mạch terminal strip này, cách chọn kết nối trong chuỗi ví dụ này vừa chính xác về điện (giống hệt về điện với sơ đồ mạch) vừa có thêm lợi ích là không bắt bất kỳ cực vít nào trên terminal strip chịu quá hai đầu dây, một thực hành tốt trong bất kỳ mạch terminal strip nào.

Một ví dụ về kết nối dây ”biến thể” có thể là dây được thêm cuối cùng (bước 11), mà tôi đặt giữa cực trái của R<sub>2</sub> và cực trái của R<sub>3</sub>. Dây cuối cùng này hoàn thành kết nối song song giữa R<sub>2</sub> và R<sub>3</sub> trong mạch. Tuy nhiên, tôi có thể đã đặt dây này giữa cực trái của R<sub>2</sub> và cực phải của R<sub>1</sub>, vì cực phải của R<sub>1</sub> đã được nối với cực trái của R<sub>3</sub> (đã đặt ở bước 9) nên chung về điện với điểm đó. Tuy nhiên, làm vậy sẽ khiến có *ba* dây cố định vào cực phải của R<sub>1</sub> thay vì hai, một điều vụng về (*faux pas*) trong phép tắc đấu nối terminal strip. Mạch có hoạt động theo cách này không? Chắc chắn có! Chỉ là việc có hơn hai dây cố định tại một cực tạo ra một mối nối ”lộn xộn”: một mối nối không đẹp mắt và có thể gây ứng suất không đáng có lên cực vít.

Một biến thể khác là đảo các kết nối cực của resistor R<sub>7</sub>. Như trong sơ đồ cuối, cực tính điện áp trên R<sub>7</sub> âm ở bên trái và dương ở bên phải (- , +), trong khi cực tính của mọi resistor khác đều dương ở bên trái và âm ở bên phải (+ , -):

![](images/p242_1.png)

Dù điều này không gây vấn đề gì về điện, nó có thể gây nhầm lẫn cho bất kỳ ai đo sụt áp trên resistor bằng voltmeter, đặc biệt là voltmeter analog vốn sẽ ”đập kim” về dưới thang khi chịu một điện áp sai cực tính. Vì sự nhất quán, có lẽ nên sắp xếp mọi kết nối dây sao cho cực tính sụt áp trên mọi resistor đều như nhau, như thế này:

![](images/p243_1.png)

Dù electron không quan tâm tới sự nhất quán như vậy trong bố trí linh kiện, con người thì có. Điều này minh hoạ một khía cạnh quan trọng của bất kỳ nỗ lực kỹ thuật nào: yếu tố con người. Bất cứ khi nào một thiết kế có thể được sửa đổi để dễ hiểu hơn và/hoặc dễ bảo trì hơn – mà không hy sinh hiệu năng chức năng – thì nên làm như vậy.

- **ÔN TẬP:**
- Các mạch lắp trên terminal strip có thể khó bố trí, nhưng khi đã lắp xong chúng đủ chắc chắn để được coi là cố định, mà vẫn dễ sửa đổi.
- Việc cố định hơn hai đầu dây và/hoặc chân linh kiện dưới một vít hay kẹp cực duy nhất trên terminal strip là một thực hành tồi. Hãy cố sắp xếp các dây nối để tránh tình trạng này.
- Bất cứ khi nào có thể, hãy lắp mạch với tinh thần rõ ràng và dễ hiểu. Dù bố trí linh kiện và dây thường không ảnh hưởng mấy tới chức năng mạch DC, nó rất quan trọng đối với người phải sửa đổi hoặc troubleshooting mạch về sau.

## 7.6 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Tony Armstrong** (23 tháng 1 năm 2003): Đề xuất đảo cực tính của resistor R<sub>7</sub> trong mạch terminal strip cuối cùng.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).

**Ron LaPlante** (tháng 10 năm 1998): đã giúp tạo ra phương pháp ”bảng” để phân tích mạch nối tiếp và song song.
