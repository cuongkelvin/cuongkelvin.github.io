# Chương 5: MẠCH NỐI TIẾP VÀ SONG SONG

## 5.1 Mạch ”nối tiếp” và ”song song” là gì?

Các mạch chỉ gồm một pin và một điện trở load rất dễ phân tích, nhưng chúng không thường gặp trong các ứng dụng thực tế. Thông thường, ta gặp các mạch có nhiều hơn hai linh kiện nối với nhau.

Có hai cách cơ bản để nối nhiều hơn hai linh kiện của mạch: *nối tiếp* (series) và *song song* (parallel). Trước tiên, một ví dụ về mạch nối tiếp:

![](images/p140_1.png)

Ở đây, ta có ba resistor (ghi R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>), nối thành một chuỗi dài từ một cực của pin sang cực kia. (Cần lưu ý rằng các chỉ số dưới – những con số nhỏ ở góc dưới bên phải (lower-right) của chữ ”R” – không liên quan tới giá trị ohm của resistor. Chúng chỉ dùng để phân biệt resistor này với resistor khác.) Đặc điểm xác định của mạch nối tiếp là chỉ có một đường cho electron chảy. Trong mạch này, electron chảy theo chiều ngược chiều kim đồng hồ (counter-clockwise), từ điểm 4 tới điểm 3 tới điểm 2 tới điểm 1 và vòng trở lại 4.

Giờ hãy xem loại mạch kia, cấu hình song song:

![](images/p140_2.png)

Một lần nữa, ta có ba resistor, nhưng lần này chúng tạo thành nhiều hơn một đường liên tục cho electron chảy. Có một đường từ 8 tới 7 tới 2 tới 1 và trở lại 8. Có một đường khác từ 8 tới 7 tới 6 tới 3 tới 2 tới 1 và trở lại 8. Và còn có đường thứ ba từ 8 tới 7 tới 6 tới 5 tới 4 tới 3 tới 2 tới 1 và trở lại 8. Mỗi đường riêng (qua R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>) được gọi là một *nhánh* (branch).

Đặc điểm xác định của mạch song song là mọi linh kiện được nối giữa cùng một tập các điểm chung về điện. Nhìn vào sơ đồ mạch, ta thấy các điểm 1, 2, 3 và 4 đều chung về điện. Các điểm 8, 7, 6 và 5 cũng vậy. Hãy để ý rằng mọi resistor cũng như pin đều được nối giữa hai tập điểm này.

Và tất nhiên, độ phức tạp không dừng lại ở nối tiếp và song song đơn giản! Ta cũng có thể có các mạch kết hợp cả nối tiếp và song song:

![](images/p141_1.png)

Trong mạch này, ta có hai vòng cho electron chảy qua: một vòng từ 6 tới 5 tới 2 tới 1 và trở lại 6, và một vòng khác từ 6 tới 5 tới 4 tới 3 tới 2 tới 1 và trở lại 6. Hãy để ý rằng cả hai đường dòng điện đều đi qua R<sub>1</sub> (từ điểm 2 tới điểm 1). Trong cấu hình này, ta sẽ nói R<sub>2</sub> và R<sub>3</sub> song song với nhau, còn R<sub>1</sub> nối tiếp với tổ hợp song song của R<sub>2</sub> và R<sub>3</sub>.

Đây chỉ là xem trước những gì sắp tới. Đừng lo! Ta sẽ khám phá chi tiết tất cả các cấu hình mạch này, từng cái một!

Ý tưởng cơ bản của kết nối ”nối tiếp” là các linh kiện được nối đầu nối đuôi (end-to-end) thành một hàng để tạo thành một đường duy nhất cho electron chảy:

![](images/p141_2.png)

Ngược lại, ý tưởng cơ bản của kết nối ”song song” là mọi linh kiện được nối ngang qua các chân của nhau. Trong một mạch thuần song song, không bao giờ có nhiều hơn hai tập điểm chung về điện, bất kể có bao nhiêu linh kiện được nối. Có nhiều đường cho electron chảy, nhưng chỉ có một điện áp trên mọi linh kiện:

![](images/p142_1.png)

Cấu hình resistor nối tiếp và song song có các tính chất điện rất khác nhau. Ta sẽ khám phá tính chất của từng cấu hình trong các mục tới.

- **ÔN TẬP:**
- Trong mạch nối tiếp, mọi linh kiện được nối đầu nối đuôi (end-to-end), tạo thành một đường duy nhất cho electron chảy.
- Trong mạch song song, mọi linh kiện được nối ngang qua nhau, tạo thành đúng hai tập điểm chung về điện.
- Một ”nhánh” trong mạch song song là một đường cho dòng điện được tạo thành bởi một trong các linh kiện load (như một resistor).

## 5.2 Mạch nối tiếp đơn giản

Hãy bắt đầu với một mạch nối tiếp gồm ba resistor và một pin duy nhất:

![](images/p142_2.png)

Nguyên tắc đầu tiên cần hiểu về mạch nối tiếp là lượng dòng điện qua mọi linh kiện trong mạch là như nhau. Đó là vì chỉ có một đường cho electron chảy trong mạch nối tiếp, và vì electron tự do chảy qua conductor giống như những viên bi trong một cái ống, tốc độ dòng chảy (tốc độ bi) tại bất kỳ điểm nào trong mạch (ống) tại bất kỳ thời điểm cụ thể nào cũng phải bằng nhau.

Từ cách bố trí pin 9 volt, ta có thể biết electron trong mạch này sẽ chảy theo chiều ngược chiều kim đồng hồ (counter-clockwise), từ điểm 4 tới 3 tới 2 tới 1 và trở lại 4. Tuy nhiên, ta có một nguồn điện áp và ba điện trở. Ta dùng Ohm’s Law ở đây thế nào?

Một lưu ý quan trọng đối với Ohm’s Law là mọi đại lượng (điện áp, dòng điện, điện trở và power) phải liên hệ với nhau theo cùng hai điểm trong mạch. Ví dụ, với một mạch một pin, một resistor (single-battery, single-resistor), ta có thể dễ dàng tính bất kỳ đại lượng nào vì tất cả chúng đều áp dụng cho cùng hai điểm trong mạch:

![](images/p143_1.png)

Vì điểm 1 và 2 được nối với nhau bằng dây có điện trở không đáng kể, điểm 3 và 4 cũng vậy, ta có thể nói điểm 1 chung về điện với điểm 2, và điểm 3 chung về điện với điểm 4. Vì ta biết có 9 volt sức điện động giữa điểm 1 và 4 (ngay trên pin), và vì điểm 2 chung với điểm 1 và điểm 3 chung với điểm 4, ta cũng phải có 9 volt giữa điểm 2 và 3 (ngay trên resistor). Do đó, ta có thể áp dụng Ohm’s Law (I = E/R) cho dòng điện qua resistor, vì ta biết điện áp (E) trên resistor và điện trở (R) của resistor đó. Mọi số hạng (E, I, R) đều áp dụng cho cùng hai điểm trong mạch, cho cùng resistor đó, nên ta có thể dùng công thức Ohm’s Law mà không cần dè dặt gì.

Tuy nhiên, trong các mạch có nhiều hơn một resistor, ta phải cẩn thận về cách áp dụng Ohm’s Law. Trong mạch ví dụ ba resistor (three-resistor) dưới đây, ta biết có 9 volt giữa điểm 1 và 4, đó là lượng sức điện động đang cố đẩy electron qua tổ hợp nối tiếp của R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>. Tuy nhiên, ta không thể lấy giá trị 9 volt chia cho 3k, 10k hay 5k Ω để cố tìm giá trị dòng điện, vì ta không biết có bao nhiêu điện áp trên từng resistor đó.

![](images/p144_1.png)

Con số 9 volt là một đại lượng *tổng* cho cả mạch, còn các con số 3k, 10k và 5k Ω là các đại lượng *riêng* cho từng resistor. Nếu ta đưa một con số điện áp tổng vào phương trình Ohm’s Law cùng với một con số điện trở riêng, kết quả sẽ không tương ứng chính xác với bất kỳ đại lượng nào trong mạch thực.

Với R<sub>1</sub>, Ohm’s Law sẽ liên hệ lượng điện áp trên R<sub>1</sub> với dòng điện qua R<sub>1</sub>, khi biết điện trở của R<sub>1</sub> là 3kΩ:

![](images/p144_2.png)

Nhưng vì ta không biết điện áp trên R<sub>1</sub> (chỉ biết điện áp tổng do pin cấp lên tổ hợp nối tiếp ba resistor (three-resistor)) và ta không biết dòng điện qua R<sub>1</sub>, ta không thể tính toán gì với công thức nào cả. Với R<sub>2</sub> và R<sub>3</sub> cũng vậy: ta có thể áp dụng các phương trình Ohm’s Law khi và chỉ khi mọi số hạng đều biểu thị các đại lượng tương ứng giữa cùng hai điểm trong mạch.

Vậy ta có thể làm gì? Ta biết điện áp của nguồn (9 volt) đặt lên tổ hợp nối tiếp của R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>, và ta biết điện trở của từng resistor, nhưng vì các đại lượng đó không cùng ngữ cảnh, ta không thể dùng Ohm’s Law để xác định dòng điện trong mạch. Giá mà ta biết điện trở *tổng* của mạch là bao nhiêu: khi đó ta có thể tính dòng điện *tổng* với con số điện áp *tổng* (I=E/R).

Điều này đưa ta tới nguyên tắc thứ hai của mạch nối tiếp: điện trở tổng của bất kỳ mạch nối tiếp nào cũng bằng tổng các điện trở riêng. Điều này hẳn hợp với trực giác: electron phải chảy qua càng nhiều resistor nối tiếp, chúng càng khó chảy. Trong bài toán ví dụ, ta có một resistor 3 kΩ, 10 kΩ và 5 kΩ nối tiếp, cho điện trở tổng là 18 kΩ:

![](images/p144_3.png)

Về bản chất, ta đã tính điện trở tương đương của R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub> gộp lại. Biết điều này, ta có thể vẽ lại (re-draw) mạch với một resistor tương đương duy nhất biểu thị tổ hợp nối tiếp của R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>:

![](images/p145_1.png)

Giờ ta đã có mọi thông tin cần thiết để tính dòng điện trong mạch, vì ta có điện áp giữa điểm 1 và 4 (9 volt) và điện trở giữa điểm 1 và 4 (18 kΩ):

![](images/p145_2.png)

Biết rằng dòng điện bằng nhau qua mọi linh kiện của mạch nối tiếp (và ta vừa xác định dòng điện qua pin), ta có thể quay lại sơ đồ mạch ban đầu và ghi dòng điện qua từng linh kiện:

![](images/p145_3.png)

Giờ ta đã biết lượng dòng điện qua từng resistor, ta có thể dùng Ohm’s Law để xác định sụt áp trên từng cái (áp dụng Ohm’s Law đúng ngữ cảnh):

![](images/p145_4.png)

Hãy để ý sụt áp trên từng resistor, và tổng các sụt áp (1.5 + 5 + 2.5) bằng điện áp pin (nguồn cấp): 9 volt. Đây là nguyên tắc thứ ba của mạch nối tiếp: điện áp nguồn cấp bằng tổng các sụt áp riêng.

Tuy nhiên, phương pháp ta vừa dùng để phân tích mạch nối tiếp đơn giản này có thể được tinh gọn để dễ hiểu hơn. Bằng cách dùng một bảng liệt kê mọi điện áp, dòng điện và điện trở trong mạch, sẽ rất dễ thấy những đại lượng nào có thể liên hệ đúng với nhau trong một phương trình Ohm’s Law bất kỳ:

![](images/p146_1.png)

Quy tắc với bảng như vậy là chỉ áp dụng Ohm’s Law cho các giá trị trong cùng một cột dọc. Ví dụ, E<sub>R1</sub> chỉ với I<sub>R1</sub> và R<sub>1</sub>; E<sub>R2</sub> chỉ với I<sub>R2</sub> và R<sub>2</sub>; v.v. Bạn bắt đầu phân tích bằng cách điền những phần tử của bảng đã được cho từ đầu:

![](images/p146_2.png)

Như bạn có thể thấy từ cách sắp xếp dữ liệu, ta không thể áp 9 volt của E<sub>T</sub> (điện áp tổng) cho bất kỳ điện trở nào (R<sub>1</sub>, R<sub>2</sub> hay R<sub>3</sub>) trong bất kỳ công thức Ohm’s Law nào vì chúng nằm ở các cột khác nhau. 9 volt của điện áp pin *không* đặt trực tiếp lên R<sub>1</sub>, R<sub>2</sub> hay R<sub>3</sub>. Tuy nhiên, ta có thể dùng các ”quy tắc” của mạch nối tiếp để điền các ô trống trên một hàng ngang. Trong trường hợp này, ta có thể dùng quy tắc nối tiếp của điện trở để xác định điện trở tổng từ *tổng* các điện trở riêng:

![](images/p146_3.png)

Giờ, với giá trị điện trở tổng đã điền vào cột ngoài cùng bên phải (”Total”), ta có thể áp dụng Ohm’s Law I=E/R cho điện áp tổng và điện trở tổng để có dòng điện tổng là 500 µA:

![](images/p147_1.png)

Sau đó, biết rằng dòng điện được mọi linh kiện của mạch nối tiếp dùng chung như nhau (một ”quy tắc” khác của mạch nối tiếp), ta có thể điền dòng điện cho từng resistor từ con số dòng điện vừa tính:

![](images/p147_2.png)

Cuối cùng, ta có thể dùng Ohm’s Law để xác định sụt áp trên từng resistor, từng cột một:

![](images/p147_3.png)

Cho vui, ta có thể dùng máy tính để tự động phân tích chính mạch này. Đây sẽ là một cách tốt để kiểm chứng các phép tính của ta và cũng để quen hơn với phân tích bằng máy tính. Trước tiên, ta phải mô tả mạch cho máy tính theo một định dạng mà phần mềm nhận ra được. Chương trình SPICE ta sẽ dùng đòi hỏi mọi điểm riêng biệt về điện trong mạch phải được đánh số, và vị trí linh kiện được hiểu qua việc chúng dùng chung những điểm được đánh số, hay ”node”, nào. Cho rõ ràng, tôi đã đánh số bốn góc của mạch ví dụ từ 1 tới 4. Tuy nhiên, SPICE đòi hỏi phải có một node số không ở đâu đó trong mạch, nên tôi sẽ vẽ lại (re-draw) mạch, đổi cách đánh số một chút:

![](images/p148_1.png)

Tất cả những gì tôi làm ở đây là đánh số lại (re-numbered) góc dưới bên trái (lower-left) của mạch là 0 thay vì 4. Giờ, tôi có thể nhập vài dòng văn bản vào một file máy tính mô tả mạch theo cách SPICE hiểu được, kèm thêm vài dòng code bổ sung chỉ thị chương trình hiển thị dữ liệu điện áp và dòng điện cho ta xem. File máy tính này được gọi là *netlist* theo thuật ngữ SPICE:

```
series circuit
v1 1 0
r1 1 2 3k
r2 2 3 10k
r3 3 0 5k
.dc v1 9 9 1
.print dc v(1,2) v(2,3) v(3,0)
.end
```

Giờ, tất cả những gì tôi phải làm là chạy chương trình SPICE để xử lý netlist và xuất kết quả:

```
v1            v(1,2)      v(2,3)      v(3)        i(v1)
9.000E+00     1.500E+00   5.000E+00   2.500E+00  -5.000E-04
```

Bản in này cho ta biết điện áp pin là 9 volt, và sụt áp trên R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub> lần lượt là 1.5 volt, 5 volt và 2.5 volt. Trong SPICE, sụt áp trên bất kỳ linh kiện nào được tham chiếu bằng số node mà linh kiện nằm giữa, nên v(1,2) tham chiếu điện áp giữa node 1 và 2 trong mạch, là hai điểm mà R<sub>1</sub> nằm giữa. Thứ tự số node là quan trọng: khi SPICE xuất một con số cho v(1,2), nó coi cực tính giống như khi ta cầm voltmeter với dây đo đỏ ở node 1 và dây đo đen ở node 2.

Ta cũng có phần hiển thị dòng điện (dù với giá trị âm) là 0.5 milliamp, hay 500 microamp. Vậy phân tích toán học của ta đã được máy tính xác nhận. Con số này hiện ra là số âm trong phân tích SPICE, do một đặc điểm kỳ quặc trong cách SPICE xử lý tính toán dòng điện.

Tóm lại, mạch nối tiếp được định nghĩa là chỉ có một đường cho electron chảy. Từ định nghĩa này, suy ra ba quy tắc của mạch nối tiếp: mọi linh kiện dùng chung một dòng điện; các điện trở cộng lại thành một điện trở tổng lớn hơn; và các sụt áp cộng lại thành một điện áp tổng lớn hơn. Tất cả các quy tắc này đều bắt nguồn từ định nghĩa mạch nối tiếp. Nếu bạn hiểu đầy đủ định nghĩa đó, thì các quy tắc chẳng qua chỉ là chú thích cho định nghĩa.

- **ÔN TẬP:**
- Các linh kiện trong mạch nối tiếp dùng chung một dòng điện: I<sub>Total</sub> = I<sub>1</sub> = I<sub>2</sub> = . . . I<sub>n</sub>
- Điện trở tổng trong mạch nối tiếp bằng tổng các điện trở riêng: R<sub>Total</sub> = R<sub>1</sub> + R<sub>2</sub> + . . . R<sub>n</sub>
- Điện áp tổng trong mạch nối tiếp bằng tổng các sụt áp riêng: E<sub>Total</sub> = E<sub>1</sub> + E<sub>2</sub> + . . . E<sub>n</sub>

## 5.3 Mạch song song đơn giản

Hãy bắt đầu với một mạch song song gồm ba resistor và một pin duy nhất:

![](images/p149_1.png)

Nguyên tắc đầu tiên cần hiểu về mạch song song là điện áp bằng nhau trên mọi linh kiện trong mạch. Đó là vì chỉ có hai tập điểm chung về điện trong mạch song song, và điện áp đo giữa các tập điểm chung luôn phải như nhau tại bất kỳ thời điểm nào. Do đó, trong mạch trên, điện áp trên R<sub>1</sub> bằng điện áp trên R<sub>2</sub>, bằng điện áp trên R<sub>3</sub>, bằng điện áp trên pin. Sự bằng nhau của các điện áp này có thể biểu diễn trong một bảng khác cho các giá trị ban đầu:

![](images/p149_2.png)

Cũng như trường hợp mạch nối tiếp, lưu ý tương tự đối với Ohm’s Law vẫn áp dụng: các giá trị điện áp, dòng điện và điện trở phải cùng ngữ cảnh thì phép tính mới đúng. Tuy nhiên, trong mạch ví dụ trên, ta có thể ngay lập tức áp dụng Ohm’s Law cho từng resistor để tìm dòng điện của nó vì ta biết điện áp trên từng resistor (9 volt) và điện trở của từng resistor:

![](images/p150_1.png)

Tới đây ta vẫn chưa biết dòng điện tổng hay điện trở tổng của mạch song song này là bao nhiêu, nên ta không thể áp dụng Ohm’s Law cho cột ngoài cùng bên phải (”Total”). Tuy nhiên, nếu suy nghĩ kỹ về điều đang xảy ra, sẽ thấy rõ dòng điện tổng phải bằng tổng các dòng điện resistor (”nhánh”) riêng:

![](images/p150_2.png)

Khi dòng điện tổng ra khỏi cực âm (-) của pin tại điểm 8 và đi qua mạch, một phần dòng chảy tách ra tại điểm 7 để đi lên qua R<sub>1</sub>, một phần nữa tách ra tại điểm 6 để đi lên qua R<sub>2</sub>, và phần còn lại đi lên qua R<sub>3</sub>. Giống như một con sông chia thành nhiều dòng nhỏ hơn, tổng lưu lượng của mọi dòng nhỏ phải bằng lưu lượng của cả con sông. Điều tương tự cũng xảy ra ở chỗ các dòng điện qua R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub> nhập lại để chảy về cực dương của pin (+) hướng tới điểm 1: dòng electron từ điểm 2 tới điểm 1 phải bằng tổng các dòng điện (nhánh) qua R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>.

Đây là nguyên tắc thứ hai của mạch song song: dòng điện tổng của mạch bằng tổng các dòng điện nhánh riêng. Dùng nguyên tắc này, ta có thể điền ô I<sub>T</sub> trong bảng bằng tổng của I<sub>R1</sub>, I<sub>R2</sub> và I<sub>R3</sub>:

![](images/p151_1.png)

Cuối cùng, áp dụng Ohm’s Law cho cột ngoài cùng bên phải (”Total”), ta có thể tính điện trở tổng của mạch:

![](images/p151_2.png)

Xin lưu ý một điều rất quan trọng ở đây. Điện trở tổng của mạch chỉ là 625 Ω: *nhỏ hơn* bất kỳ resistor riêng nào. Trong mạch nối tiếp, nơi điện trở tổng là tổng các điện trở riêng, tổng chắc chắn *lớn hơn* bất kỳ resistor riêng nào. Tuy nhiên, ở mạch song song này, điều ngược lại là đúng: ta nói các điện trở riêng *giảm bớt* chứ không *cộng thêm* để tạo thành tổng. Nguyên tắc này hoàn thiện bộ ba ”quy tắc” của mạch song song, cũng như mạch nối tiếp có ba quy tắc cho điện áp, dòng điện và điện trở. Về mặt toán học, quan hệ giữa điện trở tổng và các điện trở riêng trong mạch song song trông như sau:

![](images/p151_3.png)

Cùng dạng phương trình cơ bản đó áp dụng được cho *bất kỳ* số lượng resistor nào nối song song với nhau, chỉ cần thêm bao nhiêu số hạng 1/R vào mẫu số của phân số tuỳ theo cần thiết để bao gồm mọi resistor song song trong mạch.

Cũng như với mạch nối tiếp, ta có thể dùng phân tích bằng máy tính để kiểm tra lại (double-check) các phép tính của mình. Tất nhiên, trước tiên ta phải mô tả mạch ví dụ cho máy tính theo cách nó hiểu được. Tôi sẽ bắt đầu bằng việc vẽ lại (re-drawing) mạch:

![](images/p152_1.png)

Một lần nữa ta thấy cách đánh số ban đầu dùng để xác định các điểm trong mạch sẽ phải thay đổi cho phù hợp với SPICE. Trong SPICE, mọi điểm chung về điện phải dùng chung số node giống hệt nhau. Đây là cách SPICE biết cái gì được nối với cái gì, và nối thế nào. Trong một mạch song song đơn giản, mọi điểm đều chung về điện trong một trong hai tập điểm. Với mạch ví dụ của ta, dây nối đỉnh của mọi linh kiện sẽ có một số node và dây nối đáy của các linh kiện sẽ có số node kia. Giữ đúng quy ước có số không làm số node, tôi chọn các số 0 và 1:

![](images/p152_2.png)

Một ví dụ như thế này làm cho lý do của số node trong SPICE khá dễ hiểu. Bằng cách cho mọi linh kiện dùng chung các tập số chung, máy tính ”biết” chúng đều được nối song song với nhau.

Để hiển thị dòng điện nhánh trong SPICE, ta cần chèn các nguồn điện áp bằng không (zero-voltage) nối tiếp (in series) với từng resistor, rồi tham chiếu các phép đo dòng điện tới các nguồn đó. Không rõ vì lý do gì, những người tạo ra chương trình SPICE đã làm cho dòng điện chỉ có thể được tính *qua* một nguồn điện áp. Đây là một đòi hỏi có phần phiền toái của chương trình mô phỏng SPICE. Với mỗi nguồn điện áp ”giả” (”dummy”) này được thêm vào, phải tạo thêm một số số node mới để nối chúng với resistor nhánh tương ứng:

![](images/p153_1.png)

Các nguồn điện áp giả (dummy) đều được đặt ở 0 volt để không ảnh hưởng gì tới hoạt động của mạch. File mô tả mạch, hay *netlist*, trông như sau:

```
Parallel circuit
v1 1 0
r1 2 0 10k
r2 3 0 2k
r3 4 0 1k
vr1 1 2 dc 0
vr2 1 3 dc 0
vr3 1 4 dc 0
.dc v1 9 9 1
.print dc v(2,0) v(3,0) v(4,0)
.print dc i(vr1) i(vr2) i(vr3)
.end
```

Chạy phân tích bằng máy tính, ta được các kết quả này (tôi đã chú thích bản in bằng các nhãn mô tả):

```
v1            v(2)        v(3)        v(4)
9.000E+00     9.000E+00   9.000E+00   9.000E+00
battery       R1 voltage  R2 voltage  R3 voltage
voltage

v1            i(vr1)      i(vr2)      i(vr3)
9.000E+00     9.000E-04   4.500E-03   9.000E-03
battery       R1 current  R2 current  R3 current
voltage
```

Các giá trị này quả thực khớp với các giá trị đã tính bằng Ohm’s Law trước đó: 0.9 mA cho I<sub>R1</sub>, 4.5 mA cho I<sub>R2</sub>, và 9 mA cho I<sub>R3</sub>. Tất nhiên, vì được nối song song, mọi resistor đều có cùng điện áp rơi trên chúng (9 volt, bằng pin).

Tóm lại, mạch song song được định nghĩa là mạch mà mọi linh kiện được nối giữa cùng một tập các điểm chung về điện. Một cách nói khác là mọi linh kiện được nối ngang qua các cực của nhau. Từ định nghĩa này, suy ra ba quy tắc của mạch song song: mọi linh kiện dùng chung một điện áp; các điện trở giảm bớt thành một điện trở tổng nhỏ hơn; và các dòng điện nhánh cộng lại thành một dòng điện tổng lớn hơn. Cũng như trường hợp mạch nối tiếp, tất cả các quy tắc này đều bắt nguồn từ định nghĩa mạch song song. Nếu bạn hiểu đầy đủ định nghĩa đó, thì các quy tắc chẳng qua chỉ là chú thích cho định nghĩa.

- **ÔN TẬP:**
- Các linh kiện trong mạch song song dùng chung một điện áp: E<sub>Total</sub> = E<sub>1</sub> = E<sub>2</sub> = . . . E<sub>n</sub>
- Điện trở tổng trong mạch song song *nhỏ hơn* bất kỳ điện trở riêng nào: R<sub>Total</sub> = 1 / (1/R<sub>1</sub> + 1/R<sub>2</sub> + . . . 1/R<sub>n</sub>)
- Dòng điện tổng trong mạch song song bằng tổng các dòng điện nhánh riêng: I<sub>Total</sub> = I<sub>1</sub> + I<sub>2</sub> + . . . I<sub>n</sub>.

## 5.4 Điện dẫn (Conductance)

Khi người học lần đầu thấy phương trình điện trở song song, câu hỏi tự nhiên là: ”Cái *đó* ở đâu ra vậy?” Nó thực sự là một phép tính kỳ lạ, và nguồn gốc của nó đáng được giải thích cặn kẽ.

Theo định nghĩa, điện trở là thước đo *ma sát* mà một linh kiện tạo ra đối với dòng electron chảy qua nó. Điện trở được ký hiệu bằng chữ in hoa ”R” và được đo bằng đơn vị ”ohm”. Tuy nhiên, ta cũng có thể nghĩ về tính chất điện này theo chiều nghịch đảo của nó: electron chảy qua một linh kiện *dễ* đến mức nào, thay vì *khó* đến mức nào. Nếu *điện trở* (resistance) là từ ta dùng để chỉ thước đo electron khó chảy đến mức nào, thì một từ thích hợp để diễn tả electron dễ chảy đến mức nào sẽ là *điện dẫn* (conductance).

Về mặt toán học, điện dẫn là số nghịch đảo của điện trở:

![](images/p154_1.png)

Điện trở càng lớn, điện dẫn càng nhỏ, và ngược lại (vice versa). Điều này hẳn hợp với trực giác, vì điện trở và điện dẫn là hai cách ngược nhau để biểu thị cùng một tính chất điện cốt lõi. Nếu so sánh điện trở của hai linh kiện và thấy linh kiện ”A” có điện trở bằng một nửa (one-half) linh kiện ”B”, thì ta cũng có thể diễn tả quan hệ này bằng cách nói linh kiện ”A” dẫn điện *gấp đôi* linh kiện ”B”. Nếu linh kiện ”A” chỉ có điện trở bằng một phần ba (one-third) linh kiện ”B”, thì ta có thể nói nó dẫn điện *gấp ba* linh kiện ”B”, v.v.

Phát triển ý tưởng này xa hơn, người ta đã tạo ra một ký hiệu và đơn vị để biểu diễn điện dẫn. Ký hiệu là chữ in hoa ”G” và đơn vị là *mho*, tức ”ohm” viết ngược (vậy mà bạn cứ tưởng kỹ sư điện tử không có khiếu hài hước!). Dù rất thích hợp, đơn vị mho về sau đã được thay bằng đơn vị *siemens* (viết tắt bằng chữ in hoa ”S”). Quyết định đổi tên đơn vị này gợi nhớ việc đổi đơn vị nhiệt độ từ độ *Centigrade* sang độ *Celsius*, hay đổi đơn vị tần số từ *c.p.s.* (cycles per second, chu kỳ mỗi giây) sang *Hertz*. Nếu bạn đang tìm một quy luật ở đây, thì Siemens, Celsius và Hertz đều là họ của các nhà khoa học nổi tiếng, những cái tên mà đáng tiếc là cho ta biết về bản chất của đơn vị ít hơn so với tên gọi ban đầu của các đơn vị.

Xin chú thích thêm, đơn vị siemens không bao giờ được viết thiếu chữ cái cuối ”s”. Nói cách khác, không có đơn vị ”siemen” như trường hợp ”ohm” hay ”mho”. Lý do là cách viết đúng họ của các nhà khoa học tương ứng. Đơn vị điện trở được đặt theo tên một người tên là ”Ohm”, còn đơn vị điện dẫn được đặt theo tên một người tên là ”Siemens”, do đó sẽ là sai nếu ”chuyển về số ít” đơn vị sau vì chữ ”s” cuối của nó không biểu thị số nhiều.

Quay lại ví dụ mạch song song, ta hẳn có thể thấy rằng nhiều đường (nhánh) cho dòng điện làm giảm điện trở tổng của cả mạch, vì electron có thể chảy qua cả mạng nhiều nhánh dễ hơn so với qua bất kỳ điện trở nhánh đơn lẻ nào. Xét theo *điện trở*, thêm nhánh cho tổng nhỏ hơn (dòng điện gặp ít cản trở hơn). Tuy nhiên, xét theo *điện dẫn*, thêm nhánh cho tổng lớn hơn (electron chảy với điện dẫn lớn hơn):

Điện trở song song tổng *nhỏ hơn* bất kỳ điện trở nhánh riêng nào vì các resistor song song cùng nhau cản trở ít hơn so với khi tách riêng:

![](images/p155_1.png)

Điện dẫn song song tổng *lớn hơn* bất kỳ điện dẫn nhánh riêng nào vì các resistor song song cùng nhau dẫn điện tốt hơn so với khi tách riêng:

![](images/p155_2.png)

Chính xác hơn, điện dẫn tổng trong mạch song song bằng tổng các điện dẫn riêng:

![](images/p155_3.png)

Nếu ta biết rằng điện dẫn chẳng qua chỉ là số nghịch đảo toán học (1/x) của điện trở, ta có thể chuyển từng số hạng của công thức trên sang điện trở bằng cách thay mỗi điện dẫn bằng số nghịch đảo tương ứng:

![](images/p156_1.png)

Để giải phương trình trên theo điện trở tổng (thay vì số nghịch đảo của điện trở tổng), ta có thể nghịch đảo cả hai vế của phương trình:

![](images/p156_2.png)

Vậy là cuối cùng ta đã đi tới công thức điện trở bí hiểm của mình! Điện dẫn (G) hiếm khi được dùng như một phép đo thực tế, nên công thức trên thường thấy trong phân tích mạch song song.

- **ÔN TẬP:**
- Điện dẫn là nghịch đảo của điện trở: thước đo electron chảy qua một vật *dễ* đến mức nào.
- Điện dẫn được ký hiệu bằng chữ ”G” và được đo bằng đơn vị *mho* hoặc *Siemens*.
- Về mặt toán học, điện dẫn bằng số nghịch đảo của điện trở: G = 1/R

## 5.5 Tính power

Khi tính power tiêu tán của các linh kiện điện trở, hãy dùng bất kỳ một trong ba phương trình power để tìm đáp số từ các giá trị điện áp, dòng điện và/hoặc điện trở của từng linh kiện:

![](images/p156_3.png)

Việc này dễ thực hiện bằng cách thêm một hàng nữa vào bảng điện áp, dòng điện và điện trở quen thuộc:

![](images/p156_4.png)

Power cho bất kỳ cột nào trong bảng có thể được tìm bằng phương trình Ohm’s Law thích hợp (*thích hợp* dựa trên những con số nào có sẵn cho E, I và R trong cột đó).

Một quy tắc thú vị về power tổng so với power riêng là nó cộng dồn được cho *bất kỳ* cấu hình mạch nào: nối tiếp, song song, nối tiếp/song song, hay cấu hình khác. Power là thước đo tốc độ thực hiện công, và vì power tiêu tán *phải* bằng power tổng do (các) nguồn cấp vào (theo Law of Conservation of Energy trong vật lý), cấu hình mạch không ảnh hưởng gì tới phép toán.

- **ÔN TẬP:**
- Power cộng dồn được trong *bất kỳ* cấu hình mạch điện trở nào: P<sub>Total</sub> = P<sub>1</sub> + P<sub>2</sub> + . . . P<sub>n</sub>

## 5.6 Dùng Ohm’s Law đúng cách

Một trong những lỗi phổ biến nhất mà người mới học điện tử mắc phải khi áp dụng Ohm’s Law là trộn lẫn ngữ cảnh của điện áp, dòng điện và điện trở. Nói cách khác, người học có thể dùng nhầm giá trị I qua một resistor và giá trị E trên một tập resistor nối với nhau, nghĩ rằng sẽ tìm được điện trở của một resistor đó. Không phải vậy! Hãy nhớ quy tắc quan trọng này: Các biến dùng trong phương trình Ohm’s Law phải *chung* cho cùng hai điểm trong mạch đang xét. Tôi không thể nhấn mạnh quy tắc này quá mức. Điều này đặc biệt quan trọng trong các mạch tổ hợp nối tiếp-song song (series-parallel) nơi các linh kiện gần nhau có thể có giá trị khác nhau cho cả sụt áp *lẫn* dòng điện.

Khi dùng Ohm’s Law để tính một biến thuộc về một linh kiện đơn lẻ, hãy chắc chắn rằng điện áp bạn tham chiếu chỉ là điện áp trên linh kiện đơn lẻ đó, dòng điện bạn tham chiếu chỉ là dòng điện qua linh kiện đơn lẻ đó và điện trở bạn tham chiếu chỉ là điện trở của linh kiện đơn lẻ đó. Tương tự, khi tính một biến thuộc về một tập linh kiện trong mạch, hãy chắc chắn rằng các giá trị điện áp, dòng điện và điện trở chỉ thuộc riêng về toàn bộ tập linh kiện đó! Một cách tốt để nhớ điều này là chú ý kỹ tới *hai điểm* ở hai đầu linh kiện hoặc tập linh kiện đang được phân tích, đảm bảo rằng điện áp đang xét là điện áp giữa hai điểm đó, dòng điện đang xét là dòng electron từ một trong hai điểm đó đi suốt tới điểm kia, điện trở đang xét là điện trở tương đương của một resistor duy nhất giữa hai điểm đó, và power đang xét là power tổng tiêu tán bởi mọi linh kiện giữa hai điểm đó.

Phương pháp ”bảng” được trình bày cho cả mạch nối tiếp và song song trong chương này là một cách tốt để giữ đúng ngữ cảnh của Ohm’s Law cho bất kỳ loại cấu hình mạch nào. Trong một bảng như bảng dưới đây, bạn chỉ được phép áp dụng phương trình Ohm’s Law cho các giá trị của một cột *dọc* tại một thời điểm:

![](images/p158_1.png)

Suy ra giá trị theo chiều *ngang* qua các cột thì được phép theo các nguyên tắc của mạch nối tiếp và song song:

![](images/p158_2.png)

![](images/p159_1.png)

Phương pháp ”bảng” không chỉ đơn giản hoá việc quản lý mọi đại lượng liên quan, nó còn tạo thuận lợi cho việc kiểm tra chéo (cross-checking) đáp số bằng cách giúp dễ dàng giải các biến chưa biết ban đầu qua các phương pháp khác, hoặc bằng cách làm ngược lại từ lời giải để tìm các giá trị đã cho ban đầu. Ví dụ, nếu bạn vừa giải xong mọi điện áp, dòng điện và điện trở chưa biết trong một mạch, bạn có thể kiểm tra bài làm bằng cách thêm một hàng ở dưới cùng để tính power trên từng resistor, xem các giá trị power riêng có cộng lại bằng power tổng hay không. Nếu không, chắc hẳn bạn đã mắc lỗi ở đâu đó! Dù kỹ thuật ”kiểm tra chéo” (”cross-checking”) bài làm này không có gì mới, việc dùng bảng để sắp xếp mọi dữ liệu cho (các) lần kiểm tra chéo (cross-check) giúp giảm thiểu sự nhầm lẫn.

- **ÔN TẬP:**
- Áp dụng Ohm’s Law cho các cột dọc trong bảng.
- Áp dụng quy tắc nối tiếp/song song cho các hàng ngang trong bảng.
- Kiểm tra phép tính bằng cách làm ”ngược” để cố tìm lại các giá trị đã cho ban đầu (từ những đáp số tính được đầu tiên), hoặc bằng cách giải một đại lượng bằng nhiều hơn một phương pháp (từ các giá trị đã cho khác nhau).

## 5.7 Phân tích hỏng hóc linh kiện

Công việc của một kỹ thuật viên thường bao gồm ”troubleshooting” (tìm và khắc phục sự cố) trong các mạch bị trục trặc. Troubleshooting tốt là một công việc đòi hỏi cao và đáng giá, cần hiểu thấu đáo các khái niệm cơ bản, khả năng đặt giả thuyết (các lời giải thích đề xuất cho một hiện tượng), khả năng đánh giá giá trị của các giả thuyết khác nhau dựa trên xác suất của chúng (một nguyên nhân cụ thể có khả năng xảy ra hơn nguyên nhân khác đến mức nào), và óc sáng tạo trong việc đưa ra giải pháp để khắc phục sự cố. Dù có thể chắt lọc các kỹ năng này thành một phương pháp luận khoa học, phần lớn những người troubleshooting lành nghề đều đồng ý rằng troubleshooting có phần là nghệ thuật, và có thể mất nhiều năm kinh nghiệm mới phát triển đầy đủ nghệ thuật này.

Một kỹ năng thiết yếu cần có là hiểu một cách nhanh nhạy và trực giác việc hỏng hóc linh kiện ảnh hưởng tới mạch ở các cấu hình khác nhau thế nào. Ở đây ta sẽ khám phá một số ảnh hưởng của hỏng hóc linh kiện trong cả mạch nối tiếp và song song, rồi sâu hơn ở cuối chương ”Series-Parallel Combination Circuits”.

Hãy bắt đầu với một mạch nối tiếp đơn giản:

![](images/p160_1.png)

Khi mọi linh kiện trong mạch này hoạt động ở giá trị đúng của chúng, ta có thể xác định bằng toán học mọi dòng điện và sụt áp:

![](images/p160_2.png)

Giờ giả sử R<sub>2</sub> bị hỏng ngắn mạch. *Ngắn mạch* (shorted) nghĩa là resistor giờ hoạt động như một đoạn dây thẳng, có rất ít hoặc không có điện trở. Mạch sẽ hoạt động như thể có một dây ”jumper” (dây nối tắt) nối qua R<sub>2</sub> (trong trường hợp bạn thắc mắc, ”jumper wire” là một thuật ngữ thông dụng chỉ một kết nối dây tạm thời trong mạch). Điều gì gây ra tình trạng ngắn mạch của R<sub>2</sub> không quan trọng với ta trong ví dụ này; ta chỉ quan tâm tới ảnh hưởng của nó lên mạch:

![](images/p160_3.png)

Khi R<sub>2</sub> bị ngắn mạch, dù do dây jumper hay do resistor hỏng bên trong, điện trở tổng của mạch sẽ *giảm*. Vì điện áp đầu ra của pin là hằng số (ít nhất là trong mô phỏng lý tưởng ở đây), điện trở tổng của mạch giảm nghĩa là dòng điện tổng của mạch *phải tăng*:

![](images/p161_1.png)

Khi dòng điện trong mạch tăng từ 20 milliamp lên 60 milliamp, sụt áp trên R<sub>1</sub> và R<sub>3</sub> (vốn không đổi điện trở) cũng tăng theo, sao cho hai resistor này chịu toàn bộ 9 volt. R<sub>2</sub>, bị dây jumper có điện trở rất thấp nối tắt qua, thực chất bị loại khỏi mạch, vì điện trở từ chân này sang chân kia đã giảm về không. Do đó, sụt áp trên R<sub>2</sub>, dù dòng điện tổng tăng, vẫn là không volt.

Ngược lại, nếu R<sub>2</sub> bị hỏng ”hở” – điện trở tăng tới mức gần như vô cùng – nó cũng sẽ gây ra những ảnh hưởng sâu rộng (wide-reaching) trong phần còn lại của mạch:

![](images/p161_2.png)

Khi R<sub>2</sub> có điện trở vô cùng và điện trở tổng là tổng mọi điện trở riêng trong mạch nối tiếp, dòng điện tổng giảm về không. Khi dòng điện trong mạch bằng không, không có dòng electron nào để tạo ra sụt áp trên R<sub>1</sub> hay R<sub>3</sub>. Ngược lại, R<sub>2</sub> sẽ thể hiện toàn bộ điện áp nguồn cấp trên hai cực của nó.

Ta cũng có thể áp dụng cùng kỹ thuật phân tích trước/sau (before/after) cho mạch song song. Trước tiên, ta xác định một mạch song song ”khoẻ mạnh” sẽ hoạt động thế nào.

![](images/p162_1.png)

Giả sử R<sub>2</sub> bị hở trong mạch song song này, các ảnh hưởng sẽ như sau:

![](images/p162_2.png)

Hãy để ý rằng trong mạch song song này, một nhánh hở chỉ ảnh hưởng tới dòng điện qua nhánh đó và dòng điện tổng của mạch. Điện áp tổng – vốn như nhau trên mọi linh kiện trong mạch song song – sẽ như nhau cho mọi resistor. Do nguồn điện áp có xu hướng giữ điện áp *không đổi*, điện áp của nó sẽ không thay đổi, và vì song song với mọi resistor, nó sẽ giữ điện áp của mọi resistor như trước: 9 volt. Vì điện áp là thông số chung duy nhất trong mạch song song, và các resistor khác không đổi giá trị điện trở, các dòng điện nhánh tương ứng của chúng vẫn không đổi.

Đây là điều xảy ra trong mạch đèn gia đình: mọi bóng đèn lấy điện áp hoạt động từ hệ thống dây điện bố trí theo kiểu song song. Bật và tắt một bóng đèn (một nhánh trong mạch song song đó đóng và mở) không ảnh hưởng tới hoạt động của các bóng đèn khác trong phòng, chỉ ảnh hưởng tới dòng điện trong một bóng đèn đó (mạch nhánh) và dòng điện tổng cấp cho mọi bóng đèn trong phòng:

![](images/p163_1.png)

Trong trường hợp lý tưởng (với nguồn điện áp hoàn hảo và dây nối có điện trở bằng không (zero-resistance)), các resistor bị ngắn mạch trong một mạch song song đơn giản cũng sẽ không ảnh hưởng gì tới điều đang xảy ra ở các nhánh khác của mạch. Trong thực tế, ảnh hưởng không hoàn toàn như vậy, và ta sẽ thấy tại sao trong ví dụ sau:

![](images/p163_2.png)

Về lý thuyết, một resistor bị ngắn mạch (điện trở 0 Ω) sẽ lấy dòng điện vô cùng từ bất kỳ nguồn điện áp hữu hạn nào (I=E/0). Trong trường hợp này, điện trở bằng không của R<sub>2</sub> cũng làm điện trở tổng của mạch giảm về không Ω, làm dòng điện tổng tăng tới giá trị vô cùng. Tuy nhiên, chừng nào nguồn điện áp còn giữ ổn định ở 9 volt, các dòng điện nhánh khác (I<sub>R1</sub> và I<sub>R3</sub>) sẽ vẫn không đổi.

Tuy nhiên, giả định then chốt trong sơ đồ ”hoàn hảo” này là nguồn cấp điện áp sẽ giữ ổn định ở điện áp định mức trong khi cấp một lượng dòng điện vô cùng cho một load ngắn mạch (short-circuit). Điều này đơn giản là không thực tế. Ngay cả khi chỗ ngắn mạch có một lượng điện trở nhỏ (thay vì điện trở tuyệt đối bằng không), không nguồn điện áp *thực* nào có thể tuỳ ý cấp một dòng điện quá tải cực lớn mà đồng thời duy trì điện áp ổn định. Điều này chủ yếu là do điện trở trong vốn có của mọi nguồn điện, bắt nguồn từ các tính chất vật lý không thể tránh khỏi của vật liệu cấu tạo nên chúng:

![](images/p164_1.png)

Các điện trở trong này, dù nhỏ đến đâu, cũng biến mạch song song đơn giản của ta thành một mạch tổ hợp nối tiếp-song song (series-parallel). Thông thường, điện trở trong của các nguồn điện áp đủ thấp để có thể bỏ qua một cách an toàn, nhưng khi gặp dòng điện cao do linh kiện bị ngắn mạch, ảnh hưởng của chúng trở nên rất đáng chú ý. Trong trường hợp này, R<sub>2</sub> bị ngắn mạch sẽ khiến gần như toàn bộ điện áp rơi trên điện trở trong của pin, gần như không còn điện áp nào cho các resistor R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>:

![](images/p164_2.png)

Chỉ cần nói rằng, cố ý gây ngắn mạch (short-circuits) trực tiếp qua hai cực của bất kỳ nguồn điện áp nào là một ý tồi. Ngay cả khi dòng điện cao gây ra (nhiệt, chớp sáng, tia lửa) không gây hại cho người ở gần, nguồn điện áp nhiều khả năng sẽ bị hư hại, trừ khi nó được thiết kế đặc biệt để chịu ngắn mạch (short-circuits), mà phần lớn nguồn điện áp thì không.

Ở phần sau của cuốn sách này, tôi sẽ hướng dẫn bạn phân tích mạch *mà không dùng con số nào*, tức là phân tích ảnh hưởng của hỏng hóc linh kiện trong mạch mà không biết chính xác pin tạo ra bao nhiêu volt, mỗi resistor có bao nhiêu ohm điện trở, v.v. Mục này đóng vai trò bước nhập môn cho kiểu phân tích đó.

Trong khi việc áp dụng thông thường Ohm’s Law và các quy tắc của mạch nối tiếp và song song được thực hiện với các đại lượng số (*”định lượng”*, ”quantitative”), kiểu phân tích mới này không có con số chính xác là thứ tôi thích gọi là phân tích *định tính* (qualitative). Nói cách khác, ta sẽ phân tích *tính chất* của các ảnh hưởng trong mạch thay vì *lượng* chính xác. Kết quả, với bạn, sẽ là một sự hiểu biết trực giác sâu sắc hơn nhiều về hoạt động của mạch điện.

- **ÔN TẬP:**
- Để xác định điều gì sẽ xảy ra trong mạch nếu một linh kiện hỏng, hãy vẽ lại (re-draw) mạch đó với điện trở tương đương của linh kiện hỏng đặt vào vị trí và tính lại (re-calculate) mọi giá trị.
- Khả năng xác định một cách trực giác điều gì sẽ xảy ra với mạch khi có một hỏng hóc linh kiện bất kỳ là một kỹ năng *then chốt* mà bất kỳ người troubleshooting điện tử nào cũng cần phát triển. Cách tốt nhất để học là thử nghiệm với các phép tính mạch và các mạch thực tế (real-life), chú ý kỹ cái gì thay đổi khi có hỏng hóc, cái gì giữ nguyên, và *tại sao*!
- Một linh kiện *ngắn mạch* (shorted) là linh kiện có điện trở giảm mạnh.
- Một linh kiện *hở* (open) là linh kiện có điện trở tăng mạnh. Cần nói thêm, resistor có xu hướng hỏng hở thường hơn hỏng ngắn mạch, và chúng hầu như không bao giờ hỏng trừ khi bị quá tải về cơ hoặc về điện (bị tác động cơ học mạnh hoặc quá nhiệt).

## 5.8 Lắp ráp các mạch resistor đơn giản

Trong quá trình học về điện, bạn sẽ muốn tự lắp các mạch của mình bằng resistor và pin. Có một số lựa chọn cho việc lắp ráp mạch này, một số dễ hơn số khác. Trong mục này, tôi sẽ khám phá vài kỹ thuật chế tạo không chỉ giúp bạn lắp các mạch trong chương này, mà cả các mạch nâng cao hơn.

Nếu tất cả những gì ta muốn lắp là một mạch một pin, một resistor (single-battery, single-resistor) đơn giản, ta có thể dễ dàng dùng dây jumper có *alligator clip* như thế này:

![](images/p166_1.png)

Dây jumper có kẹp lò xo kiểu ”alligator” ở mỗi đầu là một cách an toàn và tiện lợi để nối điện các linh kiện với nhau.

Nếu ta muốn lắp một mạch nối tiếp đơn giản với một pin và ba resistor, có thể áp dụng cùng kỹ thuật lắp ráp ”điểm nối điểm” (”point-to-point”) bằng dây jumper:

![](images/p166_2.png)

Tuy nhiên, kỹ thuật này tỏ ra không thực tế với các mạch phức tạp hơn thế này nhiều, do sự vướng víu của dây jumper và độ mỏng manh về cơ học của các mối nối. Một phương pháp lắp ráp tạm thời phổ biến hơn cho người chơi điện tử là *solderless breadboard* (breadboard không cần hàn), một thiết bị bằng nhựa có hàng trăm ổ nối có lò xo (spring-loaded) giữ các đầu linh kiện và/hoặc các đoạn dây lõi đặc cỡ 22 (22-gauge) được cắm vào. Dưới đây là ảnh chụp một breadboard thực, tiếp theo là hình minh hoạ một mạch nối tiếp đơn giản lắp trên breadboard:

![](images/p167_1.png)

Bên dưới mỗi lỗ trên mặt breadboard là một kẹp lò xo kim loại, được thiết kế để giữ bất kỳ dây hay chân linh kiện nào được cắm vào. Các kẹp lò xo kim loại này được nối với nhau bên dưới mặt breadboard, tạo kết nối giữa các chân được cắm vào. Kiểu kết nối nối mỗi năm lỗ dọc theo một cột dọc (như hình, với trục dài của breadboard đặt nằm ngang):

![](images/p168_1.png)

Vì vậy, khi một dây hay chân linh kiện được cắm vào một lỗ trên breadboard, có thêm bốn lỗ nữa trong cột đó làm các điểm nối tiềm năng tới các dây và/hoặc chân linh kiện khác. Kết quả là một nền tảng cực kỳ linh hoạt để lắp các mạch tạm thời. Ví dụ, mạch ba resistor (three-resistor) vừa thấy cũng có thể được lắp trên breadboard như thế này:

![](images/p168_2.png)

Mạch song song cũng dễ lắp trên solderless breadboard:

![](images/p169_1.png)

Tuy nhiên, breadboard có những hạn chế. Trước hết và quan trọng nhất, chúng chỉ dành cho việc lắp ráp *tạm thời*. Nếu bạn nhấc breadboard lên, lật úp (upside-down) nó, và lắc, mọi linh kiện cắm trên đó chắc chắn sẽ lỏng ra, và có thể rơi khỏi lỗ. Ngoài ra, breadboard bị giới hạn ở các mạch dòng điện khá thấp (low-current) (dưới 1 amp). Các kẹp lò xo đó có diện tích tiếp xúc nhỏ, nên không thể chịu dòng điện cao mà không nóng quá mức.

Để bền lâu hơn, người ta có thể chọn hàn hoặc quấn dây (wire-wrapping). Các kỹ thuật này gồm việc cố định linh kiện và dây vào một kết cấu nào đó tạo vị trí cơ học chắc chắn (như một tấm phenolic hay sợi thuỷ tinh có khoan lỗ, giống như breadboard nhưng không có các kết nối kẹp lò xo (spring-clip) sẵn có), rồi gắn dây vào các chân linh kiện đã cố định. Hàn là một dạng hàn nóng chảy ở nhiệt độ thấp (low-temperature), dùng hợp kim thiếc/chì hoặc thiếc/bạc nóng chảy bám vào và liên kết điện các vật bằng đồng. Các đầu dây được hàn vào chân linh kiện hoặc vào các ”pad” vòng đồng nhỏ gắn trên bề mặt bảng mạch dùng để nối các linh kiện với nhau. Trong quấn dây, một sợi dây cỡ nhỏ (small-gauge) được quấn chặt quanh chân linh kiện thay vì hàn vào chân hay pad đồng, lực căng của dây quấn tạo ra một mối nối cơ và điện chắc chắn để nối các linh kiện với nhau.

Một ví dụ về *bảng mạch in* (*printed circuit board*), hay *PCB*, dành cho người chơi điện tử được cho thấy trong ảnh này:

![](images/p170_1.png)

Bảng mạch này đang ngửa mặt đồng lên (copper-side-up): mặt nơi mọi mối hàn được thực hiện. Mỗi lỗ được bao quanh bởi một lớp kim loại đồng mỏng để liên kết với thiếc hàn. Trên bảng mạch cụ thể này, mọi lỗ đều độc lập với nhau, khác với các lỗ trên solderless breadboard được nối với nhau theo nhóm năm. Tuy vậy, có thể mua các bảng mạch in có cùng kiểu kết nối 5 lỗ (5-hole) như breadboard để lắp mạch theo sở thích.

Các bảng mạch in sản xuất hàng loạt có các *đường mạch* (*traces*) bằng đồng trải trên vật liệu nền phenolic hay sợi thuỷ tinh để tạo thành các đường kết nối được thiết kế sẵn (pre-engineered), có chức năng như dây trong mạch. Một ví dụ về bảng mạch như vậy được cho thấy ở đây, thiết bị này thực ra là một mạch ”nguồn cấp” (”power supply”) được thiết kế để lấy điện xoay chiều (AC) 120 volt từ ổ cắm trên tường trong nhà và biến đổi nó thành điện một chiều (DC) điện áp thấp (low-voltage). Có một resistor trên bảng mạch này, là linh kiện thứ năm đếm từ dưới lên, nằm ở khu vực giữa bên phải (middle-right) của bảng mạch.

![](images/p170_2.png)

Nhìn mặt dưới của bảng mạch này sẽ thấy các ”đường mạch” (”traces”) bằng đồng nối các linh kiện với nhau, cũng như các lớp thiếc hàn màu bạc (silver-colored) liên kết chân linh kiện với các đường mạch đó:

![](images/p171_1.png)

Một mạch được hàn hay quấn dây (wire-wrapped) được coi là cố định lâu dài: tức là khó có khả năng bị bung ra một cách ngẫu nhiên. Tuy nhiên, các kỹ thuật lắp ráp này đôi khi bị coi là cố định *quá mức*. Nếu ai đó muốn thay một linh kiện hoặc thay đổi mạch theo cách đáng kể nào, họ phải bỏ ra kha khá thời gian để gỡ các mối nối. Ngoài ra, cả hàn và quấn dây (wire-wrapping) đều đòi hỏi dụng cụ chuyên dụng mà có thể không có sẵn ngay.

Một kỹ thuật lắp ráp thay thế được dùng khắp thế giới công nghiệp là *terminal strip* (cầu đấu dây). Terminal strip, còn được gọi là *barrier strip* hay *terminal block*, gồm một thanh vật liệu không dẫn điện có gắn nhiều thanh kim loại nhỏ bên trong. Mỗi thanh kim loại có ít nhất một vít máy hoặc chi tiết kẹp khác, bên dưới đó có thể cố định một dây hay chân linh kiện. Nhiều dây được kẹp bởi một vít trở nên chung về điện với nhau, các dây được kẹp vào nhiều vít trên cùng một thanh cũng vậy. Ảnh sau cho thấy một kiểu terminal strip, có gắn vài dây.

![](images/p171_2.png)

Một terminal strip khác, nhỏ hơn, được cho thấy trong ảnh tiếp theo. Loại này, đôi khi được gọi là kiểu ”châu Âu”, có vít chìm để giúp tránh vô tình gây ngắn mạch giữa các cực do tua vít hay vật kim loại khác:

![](images/p172_1.png)

Trong hình minh hoạ sau, một mạch một pin, ba resistor (single-battery, three-resistor) được lắp trên một terminal strip:

![](images/p172_2.png)

Nếu terminal strip dùng vít máy để giữ các đầu linh kiện và dây, chỉ cần một chiếc tua vít để cố định các mối nối mới hoặc tháo các mối nối cũ. Một số terminal strip dùng kẹp có lò xo (spring-loaded) – tương tự kẹp của breadboard nhưng chắc chắn hơn – được đóng và mở bằng cách dùng tua vít làm dụng cụ ấn (không cần vặn). Các kết nối điện do terminal strip tạo ra khá chắc chắn, và được coi là thích hợp cho cả lắp ráp cố định lẫn tạm thời.

Một trong những kỹ năng thiết yếu cho bất kỳ ai quan tâm tới điện và điện tử là có thể ”chuyển” một sơ đồ mạch thành một bố trí mạch thực tế, nơi các linh kiện có thể không được định hướng giống như vậy. Sơ đồ mạch thường được vẽ sao cho dễ đọc nhất (trừ một vài ví dụ đáng chú ý được vẽ ra để gây rối nhất!), nhưng việc lắp mạch thực tế thường đòi hỏi định hướng linh kiện khác. Lắp các mạch đơn giản trên terminal strip là một cách để phát triển kỹ năng suy luận không gian (spatial-reasoning) ”kéo dãn” dây để tạo cùng các đường kết nối. Hãy xét trường hợp một mạch song song một pin, ba resistor (single-battery, three-resistor) được lắp trên terminal strip:

![](images/p173_1.png)

Việc đi từ một sơ đồ mạch đẹp đẽ, gọn gàng tới mạch thực – đặc biệt khi các resistor cần nối được bố trí vật lý theo kiểu *thẳng hàng* trên terminal strip – không hiển nhiên với nhiều người, nên tôi sẽ trình bày quy trình từng bước một (step-by-step). Trước tiên, bắt đầu với sơ đồ mạch sạch sẽ và mọi linh kiện đã được cố định vào terminal strip, chưa có dây nối nào:

![](images/p174_1.png)

Tiếp theo, lần theo kết nối dây từ một phía của pin tới linh kiện đầu tiên trong sơ đồ, cố định một dây nối giữa cùng hai điểm đó trên mạch thực. Tôi thấy việc tô đè (over-draw) dây của sơ đồ bằng một đường khác để đánh dấu những kết nối mình đã làm trong thực tế là hữu ích:

![](images/p175_1.png)

Tiếp tục quy trình này, từng dây một, cho tới khi mọi kết nối trong sơ đồ mạch đều đã được thực hiện. Có thể hữu ích khi xem các dây chung theo kiểu giống SPICE (SPICE-like): thực hiện mọi kết nối tới một dây chung trong mạch thành một bước, đảm bảo mỗi linh kiện có kết nối tới dây đó thực sự đã được nối với dây đó trước khi chuyển sang dây tiếp theo. Ở bước tiếp theo, tôi sẽ cho thấy cách đầu trên của hai resistor còn lại được nối với nhau, chung với dây đã cố định ở bước trước:

![](images/p176_1.png)

Khi đầu trên của mọi resistor (như trong sơ đồ) đã được nối với nhau, và nối với cực dương (+) của pin, tất cả những gì ta phải làm bây giờ là nối các đầu dưới với nhau và với phía kia của pin:

![](images/p177_1.png)

Thông thường trong công nghiệp, mọi dây đều được dán nhãn số, và các dây chung về điện mang cùng số nhãn, giống như trong mô phỏng SPICE. Trong trường hợp này, ta có thể đánh số các dây là 1 và 2:

![](images/p178_1.png)

Một quy ước công nghiệp khác là sửa sơ đồ mạch một chút để chỉ ra các điểm nối dây thực tế trên terminal strip. Điều này đòi hỏi một hệ thống đánh nhãn cho chính terminal strip: một số ”TB” (terminal block number, số hiệu terminal block) cho thanh, theo sau là một số khác biểu thị từng thanh kim loại trên đó.

![](images/p179_1.png)

Bằng cách này, sơ đồ có thể được dùng làm ”bản đồ” để định vị các điểm trong mạch thực, bất kể hệ thống dây nối trông rối rắm và phức tạp đến đâu. Điều này có vẻ thừa thãi với mạch ba resistor (three-resistor) đơn giản ở đây, nhưng mức chi tiết như vậy là hoàn toàn cần thiết cho việc lắp ráp và bảo trì các mạch lớn, đặc biệt khi các mạch đó có thể trải dài trên một khoảng cách vật lý lớn, dùng nhiều hơn một terminal strip đặt trong nhiều hơn một tủ hay hộp.

- **ÔN TẬP:**
- *Solderless breadboard* là một thiết bị dùng để lắp nhanh các mạch tạm thời bằng cách cắm dây và linh kiện vào các kẹp lò xo (spring-clips) chung về điện bố trí bên dưới các hàng lỗ trên một tấm nhựa.
- *Hàn* (soldering) là một quá trình hàn nóng chảy ở nhiệt độ thấp (low-temperature) dùng hợp kim chì/thiếc hoặc thiếc/bạc để liên kết dây và chân linh kiện với nhau, thường với các linh kiện được cố định trên một tấm sợi thuỷ tinh.
- *Quấn dây* (*Wire-wrapping*) là một cách thay thế cho hàn, gồm việc quấn chặt dây cỡ nhỏ (small-gauge) quanh chân linh kiện thay vì dùng mối hàn để nối các linh kiện với nhau.
- *Terminal strip*, còn được gọi là *barrier strip* hay *terminal block*, là một thiết bị khác dùng để gắn linh kiện và dây để lắp mạch. Các cực vít hoặc kẹp lò xo chắc gắn vào các thanh kim loại tạo điểm nối cho các đầu dây và chân linh kiện, các thanh kim loại này được gắn riêng rẽ vào một miếng vật liệu không dẫn điện như nhựa, bakelite hay gốm.

## 5.9 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).

**Ron LaPlante** (tháng 10 năm 1998): đã giúp tạo ra phương pháp ”bảng” để phân tích mạch nối tiếp và song song.
