# Chương 3: MẠCH DC (DC CIRCUITS)

## 3.1 Giới thiệu

”DC” là viết tắt của **D**irect **C**urrent (dòng điện một chiều), có thể chỉ điện áp có cực tính không đổi hoặc dòng điện có chiều không đổi. Các thí nghiệm này được thiết kế để giới thiệu cho bạn một số khái niệm quan trọng của điện liên quan đến mạch DC.

## 3.2 Pin nối tiếp

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- Một pin 9-volt

Thực ra, pin cỡ nào cũng đủ dùng cho thí nghiệm này, nhưng nên có ít nhất hai mức điện áp khác nhau để thí nghiệm thú vị hơn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 5: ”Mạch nối tiếp và song song (Series and Parallel Circuits)”<br>*Lessons In Electric Circuits*, Tập 1, chương 11: ”Pin và hệ thống điện (Batteries and Power Systems)”

**MỤC TIÊU HỌC TẬP**

- Cách nối pin để có được các mức điện áp khác nhau

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p068_1.png)

**HÌNH MINH HỌA**

![](images/p069_1.png)

**HƯỚNG DẪN**

Nối các linh kiện *nối tiếp* nghĩa là nối chúng thẳng hàng (in-line) với nhau, sao cho chỉ có một đường duy nhất để electron chạy qua tất cả chúng. Nếu bạn nối các pin sao cho cực dương của pin này nối với cực âm của pin kia, bạn sẽ thấy các điện áp tương ứng của chúng cộng lại. Hãy đo điện áp trên từng pin riêng lẻ khi chúng đang được nối, rồi đo tổng điện áp trên cả hai, như thế này:

![](images/p070_1.png)

Hãy thử nối các pin có cỡ khác nhau nối tiếp với nhau, chẳng hạn một pin 6-volt với một pin 9-volt. Tổng điện áp trong trường hợp này là bao nhiêu? Hãy thử đảo cách nối cực của chỉ một trong hai pin này, sao cho chúng chống nhau như thế này:

![](images/p070_2.png)

Tổng điện áp trong tình huống này so với tình huống trước khi cả hai pin ”hỗ trợ nhau” thì thế nào? Hãy ghi nhận cực tính của tổng điện áp theo chỉ thị của voltmeter và hướng đặt que đo. Hãy nhớ, nếu chỉ thị số của meter là số dương, que đỏ là dương (+) và que đen là âm (-); nếu chỉ thị là số âm, cực tính bị ”ngược” (đỏ=âm, đen=dương). Meter analog đơn giản là sẽ không đọc đúng nếu bị nối ngược (reverse-connected), vì kim cố di chuyển sai chiều (sang trái thay vì sang phải). Bạn có thể dự đoán cực tính của điện áp tổng sẽ thế nào, khi biết cực tính của từng pin và độ mạnh tương ứng của chúng không?

## 3.3 Pin song song

**LINH KIỆN VÀ VẬT LIỆU**

- Bốn pin 6-volt
- Bóng đèn 12-volt, 25 hoặc 50 watt
- Đui đèn

Có thể mua bóng đèn 12-volt công suất lớn (High-wattage) ở các cửa hàng cung cấp đồ cho xe dã ngoại (recreational vehicle, RV) và tàu thuyền. Các cỡ phổ biến là 25 watt và 50 watt. Bóng đèn này sẽ được dùng làm tải ”nặng” cho các pin của bạn (tải *nặng* = tải tiêu thụ dòng điện đáng kể).

Một đui đèn gia dụng thông thường (120 volt) sẽ dùng rất tốt cho những bóng đèn ”RV” điện áp thấp (low-voltage) này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 5: ”Mạch nối tiếp và song song (Series and Parallel Circuits)”<br>*Lessons In Electric Circuits*, Tập 1, chương 11: ”Pin và hệ thống điện (Batteries and Power Systems)”

**MỤC TIÊU HỌC TẬP**

- Độ ổn định điện áp của nguồn
- Tăng khả năng cấp dòng điện bằng cách nối song song

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p071_1.png)

**HÌNH MINH HỌA**

![](images/p071_2.png)

**HƯỚNG DẪN**

Bắt đầu thí nghiệm này bằng cách nối một pin 6-volt vào bóng đèn. Bóng đèn, vốn được thiết kế để hoạt động ở 12 volt, sẽ sáng mờ khi được cấp điện bằng pin 6-volt. Dùng voltmeter để đọc điện áp trên bóng đèn như thế này:

![](images/p072_1.png)

Voltmeter sẽ ghi nhận một điện áp thấp hơn điện áp thông thường của pin. Nếu bạn dùng voltmeter đọc điện áp trực tiếp ở các cực pin, bạn cũng sẽ đo được một điện áp thấp ở đó. Tại sao vậy? Dòng điện lớn do bóng đèn công suất cao (high-power) tiêu thụ khiến điện áp ở các cực pin bị ”sụt” hay ”tụt,” do điện áp sụt trên điện trở bên trong pin.

Ta có thể khắc phục vấn đề này bằng cách nối các pin *song song* với nhau, sao cho mỗi pin chỉ phải cung cấp một phần của tổng dòng điện mà bóng đèn đòi hỏi. Nối song song nghĩa là làm cho mọi cực dương (+) của pin chung về điện với nhau bằng cách nối qua dây jumper, và mọi cực âm (-) cũng chung với nhau. Mỗi lần thêm một pin song song, ghi nhận điện áp trên bóng đèn khi thêm mỗi pin mới được nối song song (parallel-connected):

![](images/p073_1.png)

Cũng sẽ có sự khác biệt rõ rệt về cường độ sáng khi tình trạng ”sụt” điện áp được cải thiện.

Hãy thử đo dòng điện của một pin và so sánh với tổng dòng điện (dòng điện bóng đèn). Đây là cách dễ nhất để đo dòng điện của một pin (single-battery):

![](images/p073_2.png)

Bằng cách ngắt mạch của chỉ một pin, và chèn ammeter vào chỗ ngắt đó, ta chặn được dòng điện của riêng pin đó và nhờ vậy đo được nó. Đo tổng dòng điện cũng theo một quy trình tương tự: tạo một chỗ ngắt ở đâu đó trên đường mà tổng dòng điện phải đi qua, rồi chèn ammeter vào chỗ ngắt đó:

![](images/p074_1.png)

Hãy ghi nhận sự khác biệt về dòng điện giữa phép đo một pin (single-battery) và phép đo tổng.

Để bóng đèn sáng nhất, cần một cách nối nối tiếp-song song (*series-parallel*). Hai pin 6-volt nối nối tiếp hỗ trợ nhau (series-aiding) sẽ cung cấp 12 volt. Nối hai cặp pin nối tiếp (series-connected) như vậy song song với nhau sẽ cải thiện khả năng cấp dòng (current-sourcing) của chúng để điện áp sụt ít nhất:

![](images/p074_2.png)

## 3.4 Mạch chia điện áp

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính bỏ túi (hoặc bút chì và giấy để làm tính)
- Pin 6-volt
- Bộ resistor các loại có giá trị trong khoảng từ 1 KΩ đến 100 kΩ

Tôi cố ý giới hạn giá trị điện trở trong khoảng từ 1 kΩ đến 100 kΩ để có được số đọc điện áp và dòng điện chính xác với meter của bạn. Với giá trị điện trở rất thấp, điện trở trong của ammeter ảnh hưởng đáng kể đến độ chính xác của phép đo. Giá trị điện trở rất cao có thể gây vấn đề cho phép đo điện áp, vì điện trở trong của voltmeter làm thay đổi đáng kể điện trở của mạch khi nó được nối song song với một resistor giá trị cao (high-value).

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 6: ”Mạch chia và các định luật Kirchhoff (Divider Circuits and Kirchhoff’s Laws)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng voltmeter
- Cách dùng ammeter
- Cách dùng ohmmeter
- Áp dụng Định luật Ohm
- Áp dụng Định luật điện áp Kirchhoff (”KVL”)
- Thiết kế mạch chia điện áp

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p075_1.png)

**HÌNH MINH HỌA**

![](images/p076_1.png)

![](images/p077_1.png)

**HƯỚNG DẪN**

Ở đây trình bày ba phương pháp lắp mạch khác nhau: trên breadboard, trên terminal strip, và ”lắp tự do” (free-form). Hãy thử lắp cùng một mạch theo từng cách để làm quen với các kỹ thuật lắp ráp khác nhau và ưu điểm riêng của chúng. Phương pháp ”lắp tự do” (free-form) – trong đó mọi linh kiện được nối với nhau bằng dây jumper kiểu ”cá sấu” – là kém chuyên nghiệp nhất, nhưng phù hợp với một thí nghiệm đơn giản như thế này. Lắp trên breadboard linh hoạt và cho phép mật độ linh kiện cao (nhiều linh kiện trong một không gian nhỏ), nhưng khá tạm thời. Terminal strip cho một hình thức lắp ráp lâu dài hơn nhiều với cái giá là mật độ linh kiện thấp.

Hãy chọn ba resistor trong bộ resistor của bạn và đo điện trở của từng cái bằng ohmmeter. Ghi các giá trị điện trở này ra giấy bằng bút, để tham khảo khi tính toán mạch.

Nối ba resistor nối tiếp với nhau, và nối vào pin 6-volt, như trong các hình minh họa. Đo điện áp pin bằng voltmeter sau khi các resistor đã được nối vào nó, và cũng ghi con số điện áp này ra giấy. Nên đo điện áp pin trong khi nó đang cấp điện cho mạch resistor vì điện áp này có thể hơi khác so với khi không tải (no-load). Ta đã thấy hiệu ứng này một cách phóng đại trong thí nghiệm ”pin song song” khi cấp điện cho một bóng đèn công suất lớn (high-wattage): điện áp pin có xu hướng bị ”sụt” hay ”tụt” khi có tải. Mặc dù mạch ba resistor (three-resistor) này không tạo ra một tải đủ nặng (dòng điện tiêu thụ không đủ lớn) để gây ra ”sụt” điện áp đáng kể, việc đo điện áp pin khi có tải là một thói quen khoa học tốt vì nó cho dữ liệu sát thực tế hơn.

Dùng Định luật Ohm (I=E/R) để tính dòng điện của mạch, rồi kiểm chứng giá trị tính được này bằng cách đo dòng điện bằng ammeter như thế này (phiên bản ”terminal strip” của mạch được chọn tùy ý làm phương pháp lắp ráp):

![](images/p078_1.png)

Nếu các giá trị resistor của bạn đúng là nằm trong khoảng từ 1 kΩ đến 100 kΩ, và điện áp pin xấp xỉ 6 volt, dòng điện sẽ có giá trị rất nhỏ, trong khoảng milliamp (mA) hoặc microamp (µA). Khi đo dòng điện bằng meter digital, meter có thể hiển thị ký hiệu tiền tố metric thích hợp (m hoặc µ) ở một góc nào đó của màn hình. Những dấu hiệu tiền tố metric này rất dễ bị bỏ qua khi đọc màn hình meter digital, vì vậy hãy chú ý kỹ!

Giá trị dòng điện đo được phải khớp sát với phép tính theo Định luật Ohm của bạn. Bây giờ, lấy giá trị dòng điện tính được đó nhân với điện trở tương ứng của từng resistor để dự đoán điện áp sụt trên chúng (E=IR). Chuyển multimeter sang chế độ ”điện áp” và đo điện áp sụt trên từng resistor, kiểm chứng độ chính xác của các dự đoán. Một lần nữa, các con số điện áp tính được và đo được phải khớp sát nhau.

Điện áp sụt trên mỗi resistor sẽ là một phần hay một tỷ lệ phần trăm nào đó của tổng điện áp, vì thế mạch này có tên là *mạch chia điện áp* (voltage divider). Giá trị tỷ lệ này được quyết định bởi điện trở của resistor đó và tổng điện trở. Nếu một resistor làm sụt 50% tổng điện áp pin trong một mạch chia điện áp, tỷ lệ 50% đó sẽ giữ nguyên chừng nào các giá trị resistor không bị thay đổi. Vì vậy, nếu tổng điện áp là 6 volt, điện áp trên resistor đó sẽ là 50% của 6, tức 3 volt. Nếu tổng điện áp là 20 volt, resistor đó sẽ làm sụt 10 volt, tức 50% của 20 volt.

Phần tiếp theo của thí nghiệm này là kiểm chứng Định luật điện áp Kirchhoff. Để làm vậy, bạn cần đánh số cho từng điểm riêng biệt trong mạch. Các điểm chung về điện (nối trực tiếp với nhau, điện trở giữa chúng không đáng kể) phải mang cùng một số. Một ví dụ dùng các số từ 0 đến 3 được trình bày ở đây ở cả dạng hình minh họa lẫn sơ đồ nguyên lý. Trong hình minh họa, tôi cho thấy các điểm trong mạch có thể được đánh dấu bằng những mẩu băng dính nhỏ, số được viết lên băng dính:

![](images/p079_1.png)

Dùng voltmeter *digital* (điều này quan trọng!), hãy đo các điện áp sụt quanh vòng tạo bởi các điểm 0-1-2-3-0. Viết ra giấy từng điện áp này, cùng với dấu tương ứng của nó theo chỉ thị của meter. Nói cách khác, nếu voltmeter ghi nhận một điện áp âm như -1.325 volt, bạn nên viết con số đó là số âm. *Đừng* đảo cách nối que đo vào mạch để con số đọc ra ”đúng”. Dấu toán học rất quan trọng trong giai đoạn này của thí nghiệm! Đây là một chuỗi hình minh họa cho thấy cách ”đi vòng” quanh vòng mạch, bắt đầu và kết thúc ở điểm 0:

![](images/p080_1.png)

![](images/p081_1.png)

Dùng voltmeter ”đi” quanh mạch theo cách này cho ra ba con số điện áp dương và một con số âm:

![](images/p082_1.png)

Những con số này, khi cộng đại số (”đại số” = tôn trọng dấu của các số), phải bằng không. Đây là nguyên lý cơ bản của Định luật điện áp Kirchhoff: tổng đại số của mọi điện áp sụt trong một ”vòng” cộng lại bằng không.

Điều quan trọng cần nhận ra là ”vòng” được đi quanh không nhất thiết phải là đường mà dòng điện đi trong mạch, thậm chí không nhất thiết phải là một đường dòng điện hợp lệ. Vòng mà ta cộng dồn các điện áp sụt có thể là *bất kỳ tập hợp điểm nào*, miễn là nó bắt đầu và kết thúc tại cùng một điểm. Chẳng hạn, ta có thể đo và cộng các điện áp trong vòng 1-2-3-1, và chúng cũng sẽ có tổng bằng không:

![](images/p082_2.png)

![](images/p083_1.png)

![](images/p084_1.png)

Hãy thử đi giữa bất kỳ tập hợp điểm nào, theo bất kỳ thứ tự nào, quanh mạch của bạn và tự mình thấy rằng tổng đại số luôn bằng không. Định luật này luôn đúng bất kể cấu hình của mạch là gì: nối tiếp, song song, nối tiếp-song song (series-parallel), hay thậm chí một mạng không thể rút gọn.

Định luật điện áp Kirchhoff là một khái niệm mạnh mẽ, cho phép ta dự đoán độ lớn và cực tính của các điện áp trong mạch bằng cách xây dựng các phương trình toán học để phân tích dựa trên sự thật rằng mọi điện áp trong một vòng cộng lại bằng không. Thí nghiệm này nhằm cung cấp bằng chứng thực nghiệm cho, và sự hiểu biết sâu sắc về, Định luật điện áp Kirchhoff như một nguyên lý tổng quát.

**MÔ PHỎNG MÁY TÍNH**<br>Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Voltage divider
v1 3 0
r1 3 2 5k
r2 2 1 3k
r3 1 0 2k
.dc v1 6 6 1
* Voltages around 0-1-2-3-0 loop algebraically add to zero:
.print dc v(1,0) v(2,1) v(3,2) v(0,3)
* Voltages around 1-2-3-1 loop algebraically add to zero:
.print dc v(2,1) v(3,2) v(1,3)
.end
```

Mô phỏng máy tính này dựa trên các số hiệu điểm trong những sơ đồ trước dùng để minh họa Định luật điện áp Kirchhoff (các điểm từ 0 đến 3). Giá trị resistor được chọn để tạo ra tỷ lệ 50%, 30% và 20% tổng điện áp lần lượt trên R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>. Cứ thoải mái sửa giá trị nguồn điện áp (trong dòng ”`.dc`”, ở đây là 6 volt), và/hoặc các giá trị resistor.

Khi chạy, SPICE sẽ in ra một dòng văn bản chứa bốn con số điện áp, rồi một dòng văn bản khác chứa ba con số điện áp, cùng với rất nhiều dòng văn bản khác mô tả quá trình phân tích. Hãy cộng các con số điện áp trong mỗi dòng để thấy tổng bằng không.

## 3.5 Mạch chia dòng điện

**LINH KIỆN VÀ VẬT LIỆU**

- Máy tính bỏ túi (hoặc bút chì và giấy để làm tính)
- Pin 6-volt
- Bộ resistor các loại có giá trị trong khoảng từ 1 KΩ đến 100 kΩ

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 6: ”Mạch chia và các định luật Kirchhoff (Divider Circuits and Kirchhoff’s Laws)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng voltmeter
- Cách dùng ammeter
- Cách dùng ohmmeter
- Áp dụng Định luật Ohm
- Áp dụng Định luật dòng điện Kirchhoff (KCL)
- Thiết kế mạch chia dòng điện

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p086_1.png)

**HÌNH MINH HỌA**

![](images/p087_1.png)

Thông thường, việc kẹp nhiều hơn hai dây dưới một vít của terminal strip được coi là không đúng cách. Trong hình minh họa này, tôi cho thấy ba dây nối vào vít trên cùng của cọc ngoài cùng bên phải được dùng trên thanh này. Việc này được làm để dễ chứng minh một khái niệm (dòng điện *cộng dồn* tại một nút của mạch), và không thể hiện kỹ thuật lắp ráp chuyên nghiệp.

![](images/p088_1.png)

Tính không chuyên nghiệp (non-professional) của phương pháp lắp ”tự do” (free-form) thì không cần bàn thêm.

**HƯỚNG DẪN**

Một lần nữa, tôi trình bày các phương pháp lắp cùng một mạch khác nhau: breadboard, terminal strip, và ”lắp tự do” (free-form). Hãy thử nghiệm với tất cả các hình thức lắp ráp này và làm quen với ưu, nhược điểm riêng của chúng.

Hãy chọn ba resistor trong bộ resistor của bạn và đo điện trở của từng cái bằng ohmmeter. Ghi các giá trị điện trở này ra giấy bằng bút, để tham khảo khi tính toán mạch.

Nối ba resistor song song với nhau, và với pin 6-volt, như trong các hình minh họa. Đo điện áp pin bằng voltmeter sau khi các resistor đã được nối vào nó, và cũng ghi con số điện áp này ra giấy. Nên đo điện áp pin trong khi nó đang cấp điện cho mạch resistor vì điện áp này có thể hơi khác so với khi không tải (no-load).

Hãy đo điện áp trên từng resistor trong ba resistor. Bạn nhận thấy điều gì? Trong mạch nối tiếp, *dòng điện* bằng nhau qua mọi linh kiện tại bất kỳ thời điểm nào. Trong mạch song song, *điện áp* là đại lượng chung giữa mọi linh kiện.

Dùng Định luật Ohm (I=E/R) để tính dòng điện qua từng resistor, rồi kiểm chứng giá trị tính được này bằng cách đo dòng điện bằng ammeter digital. Đặt que đỏ của ammeter tại điểm mà các đầu dương (+) của các resistor nối với nhau và nhấc từng dây resistor lên một, nối que đen của meter vào dây vừa nhấc. Bằng cách này, hãy đo dòng điện của từng resistor, ghi nhận cả độ lớn lẫn cực tính của dòng điện. Trong các hình minh họa này, tôi cho thấy một ammeter dùng để đo dòng điện qua R<sub>1</sub>:

![](images/p089_1.png)

![](images/p090_1.png)

Đo dòng điện cho từng resistor trong ba resistor, so sánh với các con số dòng điện đã tính trước đó. Khi ammeter digital được nối như hình, cả ba chỉ thị phải là dương, không phải âm.

Bây giờ, hãy đo tổng dòng điện của mạch, giữ que đỏ của ammeter ở cùng điểm trên mạch, nhưng tháo dây dẫn tới cực dương (+) của pin và chạm que đen vào nó:

![](images/p091_1.png)

![](images/p092_1.png)

Ghi nhận cả độ lớn lẫn dấu của dòng điện theo chỉ thị của ammeter. Cộng con số này (theo kiểu đại số) với ba dòng điện resistor. Bạn nhận thấy điều gì ở kết quả giống với thí nghiệm Định luật điện áp Kirchhoff? Định luật dòng điện Kirchhoff đối với các dòng điện ”cộng dồn” tại một điểm (nút) trong mạch cũng giống như Định luật điện áp Kirchhoff đối với các điện áp cộng lại trong một vòng nối tiếp: trong cả hai trường hợp, tổng đại số bằng không.

Định luật này cũng rất hữu ích trong việc phân tích mạch bằng toán học. Cùng với Định luật điện áp Kirchhoff, nó cho phép ta lập các phương trình mô tả một số biến trong mạch, sau đó có thể giải bằng nhiều kỹ thuật toán học khác nhau.

Bây giờ hãy xem cả bốn số đo dòng điện như các số dương: ba số đầu biểu diễn dòng điện qua từng resistor, và số thứ tư biểu diễn tổng dòng điện của mạch như tổng dương của ba dòng điện ”nhánh”. Dòng điện của mỗi resistor (nhánh) là một phần, hay một tỷ lệ phần trăm, của tổng dòng điện. Đây là lý do mạch resistor song song thường được gọi là *mạch chia dòng điện* (current divider).

Tháo pin khỏi phần còn lại của mạch, và đo điện trở trên các resistor song song. Bạn có thể đọc tổng điện trở qua chân của *bất kỳ* resistor riêng lẻ nào và có cùng một chỉ thị: đó sẽ là một giá trị nhỏ hơn bất kỳ giá trị resistor riêng lẻ nào. Điều này thường gây ngạc nhiên cho người mới học điện, rằng bạn đọc được đúng cùng một con số điện trở (tổng) khi nối ohmmeter qua *bất kỳ một* resistor nào trong một tập resistor nối song song (parallel-connected). Tuy nhiên, điều này hợp lý nếu bạn xét các điểm trong mạch song song theo khía cạnh tính chung về điện. Mọi linh kiện song song đều được nối giữa hai tập điểm chung về điện. Vì meter không thể phân biệt các điểm chung với nhau qua kết nối trực tiếp, đọc điện trở qua một resistor cũng là đọc điện trở của tất cả chúng. Điều tương tự cũng đúng với điện áp, đó là lý do điện áp pin có thể được đọc qua bất kỳ một resistor nào dễ như đọc trực tiếp qua các cực pin.

Nếu bạn chia điện áp pin (đã đo trước đó) cho con số tổng điện trở này, bạn sẽ có một con số tổng dòng điện (I=E/R) khớp sát với con số đo được.

Tỷ số giữa dòng điện resistor và tổng dòng điện bằng tỷ số giữa tổng điện trở và điện trở riêng lẻ. Ví dụ, nếu một resistor 10 kΩ là một phần của mạch chia dòng điện có tổng điện trở 1 kΩ, resistor đó sẽ dẫn 1/10 tổng dòng điện, bất kể tổng dòng điện đó có giá trị bao nhiêu.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p093_1.png)

Ammeter trong mô phỏng SPICE thực chất là các nguồn điện áp bằng không (zero-voltage) được chèn vào đường đi của dòng electron. Bạn sẽ thấy các nguồn điện áp V<sub>ir1</sub>, V<sub>ir2</sub> và V<sub>ir3</sub> được đặt ở 0 volt trong netlist. Khi electron đi vào cực âm của một trong những pin ”giả” này và đi ra ở cực dương, chỉ thị dòng điện của pin đó sẽ là số dương. Nói cách khác, các nguồn 0-volt này được coi như ammeter có que đỏ ở phía vạch dài (long-line) của ký hiệu pin và que đen ở phía vạch ngắn (short-line).

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Current divider
v1 1 0
r1 3 0 2k
r2 4 0 3k
r3 5 0 5k
vitotal 2 1 dc 0
vir1 2 3 dc 0
vir2 2 4 dc 0
vir3 2 5 dc 0
.dc v1 6 6 1
.print dc i(vitotal) i(vir1) i(vir2) i(vir3)
.end
```

Khi chạy, SPICE sẽ in ra một dòng văn bản chứa bốn con số dòng điện, dòng điện đầu tiên biểu diễn tổng dòng điện dưới dạng một đại lượng âm, và ba dòng điện còn lại biểu diễn dòng điện của các resistor R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>. Khi cộng đại số, một con số âm và ba con số dương sẽ có tổng bằng không, như Định luật dòng điện Kirchhoff đã mô tả.

## 3.6 Potentiometer làm mạch chia điện áp

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6-volt
- ”Ruột” chì than carbon dùng cho bút chì kiểu bút chì kim (mechanical-style)
- Potentiometer, một vòng, 5 kΩ đến 50 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1714 đến 271-1716)
- Potentiometer, nhiều vòng, 1 kΩ đến 20 kΩ, (Radio Shack catalog # 271-342, 271-343, 900-8583, hoặc 900-8587 đến 900-8590)

Potentiometer là mạch chia điện áp biến đổi được, có trục xoay hoặc cần trượt để đặt tỷ lệ chia. Chúng được sản xuất ở cả phiên bản gắn panel (panel-mount) lẫn phiên bản gắn breadboard (bo mạch in (printed-circuit)). Bất kỳ kiểu potentiometer nào cũng đủ dùng cho thí nghiệm này.

Nếu bạn tận dụng một potentiometer từ một chiếc radio cũ hoặc thiết bị âm thanh khác, nhiều khả năng bạn sẽ có loại potentiometer gọi là *audio taper* (đặc tính âm thanh). Những potentiometer này có mối quan hệ logarit giữa tỷ lệ chia và vị trí trục. Ngược lại, một potentiometer *tuyến tính* (linear) có sự tương quan trực tiếp giữa vị trí trục và tỷ lệ chia điện áp. Tôi rất khuyên dùng potentiometer tuyến tính cho thí nghiệm này, và cho hầu hết các thí nghiệm nói chung.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 6: ”Mạch chia và các định luật Kirchhoff (Divider Circuits and Kirchhoff’s Laws)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng voltmeter
- Cách dùng ohmmeter
- Thiết kế và chức năng của mạch chia điện áp
- Các điện áp cộng lại như thế nào khi nối tiếp

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p095_1.png)

**HÌNH MINH HỌA**

![](images/p096_1.png)

![](images/p097_1.png)

**HƯỚNG DẪN**

Hãy bắt đầu thí nghiệm này với mạch ”ruột” bút chì. Bút chì dùng một thanh làm từ hỗn hợp graphite và đất sét, không phải chì (kim loại), để tạo vệt đen trên giấy. Graphite, vốn là một conductor dẫn điện tầm thường, hoạt động như một resistor được nối qua pin bằng hai dây jumper kẹp cá sấu (alligator-clip). Nối voltmeter như hình và chạm que đo đỏ vào thanh graphite. Di chuyển que đỏ dọc theo chiều dài thanh và để ý chỉ thị của voltmeter thay đổi. Vị trí que đo nào cho chỉ thị điện áp lớn nhất?

Về cơ bản, thanh này hoạt động như một *cặp* resistor, tỷ số giữa hai điện trở được thiết lập bởi vị trí của que đo đỏ dọc theo chiều dài thanh:

![](images/p098_1.png)

Bây giờ, hãy đổi cách nối voltmeter vào mạch để đo điện áp trên ”resistor phía trên” của ruột bút chì, như thế này:

![](images/p098_2.png)

Di chuyển vị trí que đo đen dọc theo chiều dài thanh, ghi nhận chỉ thị của voltmeter. Vị trí nào cho điện áp sụt lớn nhất để meter đo? Điều này có khác với cách bố trí trước không? Tại sao?

Potentiometer chế tạo sẵn có một dải điện trở nằm trong vỏ kim loại hoặc nhựa, và có một cơ cấu nào đó để di chuyển một ”con trượt” (wiper) dọc theo chiều dài dải điện trở đó. Đây là hình minh họa cấu tạo của một potentiometer xoay:

![](images/p099_1.png)

Một số potentiometer xoay có dải điện trở hình xoắn ốc, và một con trượt di chuyển dọc trục khi nó xoay, nên cần xoay trục nhiều vòng mới đưa được con trượt từ đầu này sang đầu kia của dải điều chỉnh của potentiometer. Potentiometer nhiều vòng (Multi-turn) được dùng trong các ứng dụng mà việc đặt giá trị chính xác là quan trọng.

Potentiometer thẳng cũng chứa một dải điện trở, khác biệt duy nhất là hướng di chuyển của con trượt. Một số potentiometer thẳng dùng cơ cấu cần trượt để di chuyển con trượt, số khác dùng một con vít, để có thể vận hành nhiều vòng (multiple-turn):

![](images/p099_2.png)

Cần lưu ý rằng không phải mọi potentiometer thẳng đều có cách bố trí chân giống nhau. Ở một số loại, chân giữa là con trượt.

Hãy lắp một mạch dùng potentiometer chế tạo sẵn, không phải loại ”tự làm” (home-made) từ ruột bút chì. Bạn có thể dùng bất kỳ hình thức lắp ráp nào tiện lợi.

Đo điện áp pin trong khi nó đang cấp điện cho potentiometer, và ghi con số điện áp này ra giấy. Đo điện áp giữa con trượt và đầu potentiometer nối với cực âm (-) của pin. Chỉnh cơ cấu potentiometer cho đến khi voltmeter ghi nhận đúng 1/3 tổng điện áp. Với pin 6-volt, giá trị này sẽ xấp xỉ 2 volt.

Bây giờ, hãy nối hai pin theo cấu hình nối tiếp hỗ trợ nhau (series-aiding), để cấp xấp xỉ 12 volt qua potentiometer. Đo tổng điện áp pin, rồi đo điện áp giữa cùng hai điểm đó trên potentiometer (con trượt và phía âm). Chia điện áp ra đo được của potentiometer cho tổng điện áp đo được. Thương số phải là 1/3, đúng bằng tỷ lệ chia điện áp đã đặt trước đó:

![](images/p100_1.png)

## 3.7 Potentiometer làm rheostat

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6 volt
- Potentiometer, một vòng, 5 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1714)
- Motor ”hobby” nhỏ, loại nam châm vĩnh cửu (permanent-magnet) (Radio Shack catalog # 273-223 hoặc tương đương)

Cho thí nghiệm này, bạn sẽ cần một potentiometer có giá trị tương đối thấp (low-value), chắc chắn không quá 5 kΩ.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 2: ”Định luật Ohm (Ohm’s Law)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng rheostat
- Đấu dây potentiometer thành rheostat
- Điều khiển tốc độ motor đơn giản
- Dùng voltmeter thay vì ammeter để kiểm chứng một mạch liên tục

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p101_1.png)

**HÌNH MINH HỌA**

![](images/p102_1.png)

**HƯỚNG DẪN**

Ứng dụng tinh tế nhất của potentiometer là làm mạch chia điện áp, trong đó vị trí trục quyết định một tỷ lệ chia điện áp cụ thể. Tuy nhiên, có những ứng dụng mà ta không nhất thiết cần một mạch chia điện áp biến đổi được, mà chỉ cần một điện trở biến đổi được: một linh kiện hai chân (two-terminal). Về mặt kỹ thuật, một điện trở biến đổi được gọi là *rheostat*, nhưng potentiometer có thể được làm cho hoạt động như rheostat khá dễ dàng.

Ở cấu hình đơn giản nhất, một potentiometer có thể được dùng làm rheostat bằng cách chỉ dùng chân con trượt và một trong hai chân còn lại, chân thứ ba để trống, không nối và không dùng:

![](images/p102_2.png)

![](images/p103_1.png)

Di chuyển núm điều khiển của potentiometer theo hướng đưa con trượt lại gần chân đang dùng còn lại nhất sẽ làm điện trở thấp hơn. Có thể thay đổi hướng di chuyển cần thiết để tăng hoặc giảm điện trở bằng cách dùng một cặp chân khác:

![](images/p103_2.png)

Tuy nhiên, hãy cẩn thận đừng dùng hai chân ngoài cùng, vì như vậy sẽ dẫn đến *điện trở không thay đổi* khi xoay trục potentiometer. Nói cách khác, nó sẽ không còn hoạt động như một điện trở *biến đổi được* nữa:

![](images/p104_1.png)

Hãy lắp mạch như trong sơ đồ nguyên lý và hình minh họa, chỉ dùng hai chân của potentiometer, và xem tốc độ motor có thể được điều khiển ra sao bằng cách chỉnh vị trí trục. Hãy thử các cách nối chân khác nhau trên potentiometer, ghi nhận những thay đổi trong việc điều khiển tốc độ motor. Nếu potentiometer của bạn có điện trở lớn (đo giữa hai chân ngoài cùng), motor có thể hoàn toàn không quay cho đến khi con trượt được đưa đến rất gần chân ngoài đang được nối.

Như bạn có thể thấy, tốc độ motor có thể được làm cho biến đổi bằng cách dùng một rheostat nối tiếp (series-connected) để thay đổi tổng điện trở của mạch và giới hạn tổng dòng điện. Tuy nhiên, phương pháp điều khiển tốc độ motor đơn giản này kém hiệu quả, vì nó khiến một lượng công suất đáng kể bị rheostat tiêu tán (lãng phí). Một phương tiện điều khiển motor hiệu quả hơn nhiều dựa vào việc cấp nguồn cho motor theo kiểu ”xung” nhanh, dùng một linh kiện chuyển mạch tốc độ cao (high-speed) như *transistor*. Một phương pháp điều khiển công suất tương tự được dùng trong các công tắc ”dimmer” chỉnh độ sáng đèn gia dụng. Đáng tiếc là những kỹ thuật này quá phức tạp để khám phá ở giai đoạn này của các thí nghiệm.

Khi một potentiometer được dùng làm rheostat, chân ”không dùng” thường được nối với chân con trượt, như thế này:

![](images/p104_2.png)

Thoạt đầu, việc này có vẻ khá vô nghĩa, vì nó không ảnh hưởng gì đến việc điều khiển điện trở. Bạn có thể tự kiểm chứng điều này bằng cách chèn thêm một dây khác vào mạch và so sánh hành vi của motor trước và sau khi thay đổi:

![](images/p105_1.png)

Nếu potentiometer đang ở tình trạng hoạt động tốt, dây bổ sung này hoàn toàn không tạo ra khác biệt nào. Tuy nhiên, nếu có lúc con trượt mất tiếp xúc với dải điện trở bên trong potentiometer, kết nối này bảo đảm mạch không bị hở hoàn toàn: vẫn sẽ có một đường điện trở cho dòng điện qua motor. Trong một số ứng dụng, điều này có thể quan trọng. Potentiometer cũ thường bị mất tiếp xúc chập chờn giữa con trượt và dải điện trở, và nếu một mạch không thể chịu được việc mất hoàn toàn tính liên tục (điện trở vô cùng) do tình trạng này gây ra, dây ”thừa” đó cung cấp một mức độ bảo vệ bằng cách duy trì tính liên tục của mạch.

Bạn có thể mô phỏng một ”sự cố” tiếp xúc con trượt như vậy bằng cách tháo chân giữa của potentiometer khỏi terminal strip, rồi đo điện áp trên motor để bảo đảm vẫn có điện đến được nó, dù nhỏ đến đâu:

![](images/p106_1.png)

Đo dòng điện của mạch thay vì điện áp motor để kiểm chứng một mạch khép kín cũng hợp lệ, nhưng đây là phương pháp an toàn hơn vì nó không cần ngắt mạch để chèn ammeter nối tiếp. Bất cứ khi nào dùng ammeter, đều có rủi ro gây ngắn mạch nếu nối nó qua một nguồn điện áp đáng kể, có thể dẫn đến hỏng dụng cụ hoặc thương tích cho bản thân. Voltmeter không có rủi ro an toàn cố hữu này, vì vậy bất cứ khi nào có thể đo điện áp thay vì đo dòng điện để kiểm chứng cùng một điều, đó là lựa chọn khôn ngoan hơn.

## 3.8 Potentiometer chính xác

**LINH KIỆN VÀ VẬT LIỆU**

- Hai potentiometer một vòng (single-turn), đặc tính tuyến tính (linear-taper), mỗi cái 5 kΩ (Radio Shack catalog # 271-1714)
- Một potentiometer một vòng (single-turn), đặc tính tuyến tính (linear-taper), 50 kΩ (Radio Shack catalog # 271-1716)
- Hộp lắp ráp bằng nhựa hoặc kim loại
- Ba cọc đấu dây (binding post) kiểu jack ”banana”, hoặc phụ kiện đầu nối khác, để nối vào mạch potentiometer (Radio Shack catalog # 274-662 hoặc tương đương)

Đây là một dự án hữu ích cho những ai muốn có một potentiometer chính xác mà không tốn nhiều tiền. Thông thường, potentiometer nhiều vòng (multi-turn) được dùng để có được các tỷ lệ chia điện áp chính xác, nhưng có một lựa chọn rẻ hơn là dùng nhiều potentiometer một vòng (single-turn) (đôi khi gọi là ”3/4-turn”) nối với nhau thành một mạng chia phức hợp.

Vì đây là một dự án hữu ích, tôi khuyên nên lắp nó ở dạng cố định, dùng một loại hộp vỏ dự án nào đó. Các nhà cung cấp như Radio Shack có bán những hộp dự án đẹp, nhưng hộp mua ở một cửa hàng kim khí thông thường rẻ hơn nhiều, dù có hơi xấu. Rẻ nhất trong các loại hộp mới là những hộp nhựa bán làm hộp công tắc đèn và hộp ổ cắm cho hệ thống dây điện gia dụng.

Jack ”banana” cho phép nối tạm thời các dây đo và dây jumper có đầu phích ”banana” tương ứng. Hầu hết dây đo của multimeter có loại phích này để cắm vào các jack của meter. Phích banana được đặt tên như vậy vì hình dạng thuôn dài của chúng, tạo bởi các lá thép lò xo, vốn duy trì tiếp xúc chắc chắn với thành jack khi được cắm vào. Một số jack banana được gọi là *binding post* (cọc đấu dây) vì chúng cũng cho phép gắn chặt dây trần. Binding post có ống bọc vặn ren (screw-on) lắp bên ngoài một cọc kim loại. Ống bọc được dùng như một đai ốc để giữ chặt một sợi dây quấn quanh cọc, hoặc luồn qua một lỗ khoan vuông góc xuyên qua cọc. Chỉ cần xem qua một binding post bất kỳ là sẽ hiểu rõ phần mô tả bằng lời này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 6: ”Mạch chia và các định luật Kirchhoff (Divider Circuits and Kirchhoff’s Laws)”

**MỤC TIÊU HỌC TẬP**

- Thực hành hàn
- Chức năng và cách vận hành của potentiometer

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p108_1.png)

**HÌNH MINH HỌA**

![](images/p108_2.png)

**HƯỚNG DẪN**

Điều thiết yếu là các dây nối phải được *hàn* vào chân potentiometer, chứ không được xoắn hay quấn băng keo. Vì hoạt động của potentiometer phụ thuộc vào điện trở, điện trở của mọi mối nối dây phải được kiểm soát cẩn thận ở mức tối thiểu. Hàn bảo đảm điện trở thấp giữa các conductor được nối với nhau, đồng thời cho các mối nối độ bền cơ học rất tốt.

Khi mạch đã được lắp xong, nối một pin 6-volt vào hai binding post bên ngoài. Nối một voltmeter giữa cọc ”con trượt” và cực âm (-) của pin. Voltmeter này sẽ đo ”đầu ra” của mạch.

Mạch hoạt động theo nguyên lý thu hẹp dải: dải điện áp ra của mạch này có được khi chỉnh potentiometer R<sub>3</sub> bị giới hạn giữa các mức do potentiometer R<sub>1</sub> và R<sub>2</sub> đặt ra. Nói cách khác, nếu R<sub>1</sub> và R<sub>2</sub> được đặt để cho ra lần lượt 5 volt và 3 volt từ một pin 6-volt, dải điện áp ra có được khi chỉnh R<sub>3</sub> sẽ bị giới hạn từ 3 đến 5 volt cho toàn bộ hành trình xoay của potentiometer đó. Nếu chỉ dùng một potentiometer thay cho mạch ba potentiometer (three-potentiometer) này, xoay hết hành trình sẽ cho điện áp ra từ 0 volt đến toàn bộ điện áp pin. Sự ”thu hẹp dải” mà mạch này mang lại cho phép chỉnh điện áp chính xác hơn mức thường có được khi dùng một potentiometer duy nhất.

Vận hành mạng potentiometer này phức tạp hơn dùng một potentiometer duy nhất. Để bắt đầu, xoay potentiometer R<sub>3</sub> hết cỡ theo chiều kim đồng hồ, sao cho con trượt của nó ở vị trí ”trên” cùng theo sơ đồ nguyên lý (”gần” chân con trượt của R<sub>1</sub> nhất về mặt điện). Chỉnh potentiometer R<sub>1</sub> cho đến khi đạt được giới hạn điện áp trên, theo chỉ thị của voltmeter.

Xoay potentiometer R<sub>3</sub> hết cỡ ngược chiều kim đồng hồ (counter-clockwise), sao cho con trượt của nó ở vị trí ”dưới” cùng theo sơ đồ nguyên lý (”gần” chân con trượt của R<sub>2</sub> nhất về mặt điện). Chỉnh potentiometer R<sub>2</sub> cho đến khi đạt được giới hạn điện áp dưới, theo chỉ thị của voltmeter.

Khi chỉnh potentiometer R<sub>1</sub> hoặc R<sub>2</sub>, nó làm ảnh hưởng đến giá trị đã đặt trước đó của cái kia. Nói cách khác, nếu ban đầu R<sub>1</sub> được chỉnh để cho giới hạn điện áp trên là 5.000 volt từ một pin 6 volt, rồi R<sub>2</sub> được chỉnh để cho một điện áp giới hạn dưới khác với trước, R<sub>1</sub> sẽ không còn ở mức 5.000 volt nữa.

Để có được giới hạn điện áp trên và dưới chính xác, hãy xoay R<sub>3</sub> hết cỡ theo chiều kim đồng hồ để đọc và chỉnh điện áp của R<sub>1</sub>, rồi xoay R<sub>3</sub> hết cỡ ngược chiều kim đồng hồ (counter-clockwise) để đọc và chỉnh điện áp của R<sub>2</sub>, lặp lại khi cần.

Về mặt kỹ thuật, hiện tượng phép chỉnh này ảnh hưởng đến phép chỉnh kia được gọi là *tương tác* (interaction), và nó thường không được mong muốn vì tốn thêm công sức để đặt và đặt lại (re-set) các phép chỉnh. Lý do R<sub>1</sub> và R<sub>2</sub> được chỉ định có điện trở nhỏ hơn R<sub>3</sub> 10 lần là để giảm thiểu hiệu ứng này. Nếu cả ba potentiometer có cùng giá trị điện trở, sự tương tác giữa R<sub>1</sub> và R<sub>2</sub> sẽ nghiêm trọng hơn, dù vẫn xử lý được nếu kiên nhẫn. Hãy nhớ rằng các giới hạn điện áp trên và dưới không cần được đặt chính xác thì mạch này mới đạt được mục tiêu tăng độ chính xác. Chừng nào dải chỉnh của R<sub>3</sub> còn bị thu hẹp về một giá trị nhỏ hơn toàn bộ điện áp pin, ta sẽ có được độ chính xác cao hơn mức một potentiometer duy nhất có thể cung cấp.

Một khi các giới hạn điện áp trên và dưới đã được đặt, có thể chỉnh potentiometer R<sub>3</sub> để cho ra điện áp ở bất kỳ đâu giữa các giới hạn đó.

## 3.9 Giới hạn dải của rheostat

**LINH KIỆN VÀ VẬT LIỆU**

- Vài resistor 10 kΩ
- Một potentiometer 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 5: ”Mạch nối tiếp và song song (Series and Parallel Circuits)”<br>*Lessons In Electric Circuits*, Tập 1, chương 7: ”Mạch tổ hợp nối tiếp-song song (Series-Parallel Combination Circuits)”<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Điện trở nối tiếp-song song (Series-parallel)
- Lý thuyết và thực hành hiệu chuẩn

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p110_1.png)

**HÌNH MINH HỌA**

![](images/p111_1.png)

**HƯỚNG DẪN**

Thí nghiệm này khám phá các dải điện trở khác nhau có được khi kết hợp các resistor giá trị cố định (fixed-value) với một potentiometer được nối làm rheostat. Để bắt đầu, hãy nối một potentiometer 10 kΩ làm rheostat mà không nối thêm resistor nào khác. Chỉnh potentiometer qua toàn bộ hành trình của nó sẽ cho một điện trở biến đổi liên tục từ 0 Ω đến 10,000 Ω:

![](images/p112_1.png)

Giả sử ta muốn nâng đầu thấp của dải điện trở này lên sao cho có một dải điều chỉnh từ 10 kΩ đến 20 kΩ khi quét hết hành trình chỉnh của potentiometer. Điều này có thể thực hiện dễ dàng bằng cách thêm một resistor 10 kΩ *nối tiếp* với potentiometer. Hãy thêm một resistor vào mạch như hình và đo lại (re-measure) tổng điện trở trong khi chỉnh potentiometer:

![](images/p113_1.png)

Sự dịch chuyển đầu thấp của một dải điều chỉnh được gọi là *hiệu chuẩn điểm không* (zero calibration), theo thuật ngữ đo lường học. Khi thêm một resistor 10 kΩ nối tiếp, ”điểm không” đã được dịch lên 10,000 Ω. Tuy nhiên, hiệu số giữa đầu cao và đầu thấp của một dải – gọi là *độ rộng dải* (span) của mạch – không thay đổi: dải từ 10 kΩ đến 20 kΩ có cùng độ rộng 10,000 Ω như dải từ 0 Ω đến 10 kΩ. Nếu ta muốn thay đổi cả độ rộng dải của mạch rheostat này, ta phải thay đổi dải của chính potentiometer. Ta có thể thay potentiometer bằng một cái có giá trị khác, hoặc có thể mô phỏng một potentiometer giá trị thấp hơn (lower-value) bằng cách đặt một resistor *song song* với nó, làm giảm điện trở tối đa có thể đạt được của nó. Điều này sẽ làm giảm độ rộng dải của mạch từ 10 kΩ xuống một giá trị nhỏ hơn.

Hãy thêm một resistor 10 kΩ song song với potentiometer, để giảm độ rộng dải xuống còn một nửa (one-half) giá trị trước đó: từ 10 KΩ xuống 5 kΩ. Lúc này dải điện trở đã hiệu chuẩn của mạch này sẽ là từ 10 kΩ đến 15 kΩ:

![](images/p114_1.png)

Ta không thể làm gì để *tăng* độ rộng dải của mạch rheostat này, ngoại trừ thay potentiometer bằng một cái khác có tổng điện trở lớn hơn. Thêm resistor song song chỉ có thể làm giảm độ rộng dải. Tuy nhiên, không có hạn chế như vậy đối với việc hiệu chuẩn điểm không của mạch này, vì nó bắt đầu ở 0 Ω và có thể được nâng lên lớn bao nhiêu tùy ý bằng cách thêm điện trở nối tiếp.

Có thể có được vô số dải điện trở chỉ bằng các resistor giá trị cố định (fixed-value) 10 KΩ, nếu ta sáng tạo với các tổ hợp nối tiếp-song song (series-parallel) của chúng. Chẳng hạn, ta có thể tạo ra dải từ 7.5 kΩ đến 10 kΩ bằng cách lắp mạch sau:

![](images/p115_1.png)

Tạo ra một dải điện trở tùy chỉnh từ các resistor giá trị cố định (fixed-value) và một potentiometer là một kỹ thuật rất hữu ích để tạo ra các điện trở chính xác mà một số mạch đòi hỏi, nhất là các mạch meter. Trong nhiều dụng cụ đo điện – đặc biệt là multimeter – điện trở là yếu tố quyết định thang đo của dụng cụ. Nếu các giá trị điện trở bên trong của dụng cụ không chính xác, các chỉ thị của nó cũng sẽ không chính xác. Khó có thể tìm được một resistor giá trị cố định (fixed-value) có đúng điện trở cần thiết để đặt vào một thiết kế mạch dụng cụ đo, vì vậy có thể cần lắp các ”mạng” điện trở tùy chỉnh để có được điện trở mong muốn. Có một potentiometer trong mạng resistor cung cấp một phương tiện hiệu chỉnh nếu điện trở của mạng bị ”trôi” khỏi giá trị ban đầu. Thiết kế mạng với độ rộng dải tối thiểu bảo đảm ảnh hưởng của potentiometer sẽ nhỏ, để có thể chỉnh chính xác và để việc vô tình xê dịch cơ cấu của nó không gây ra sai số hiệu chuẩn nghiêm trọng.

Hãy thử nghiệm với các ”mạng” resistor khác nhau và ghi nhận ảnh hưởng đến dải tổng điện trở.

## 3.10 Nhiệt điện

**LINH KIỆN VÀ VẬT LIỆU**

- Một đoạn dây đồng trần (không cách điện)
- Một đoạn dây sắt trần (không cách điện)
- Nến
- Đá viên

Có thể mua dây sắt ở cửa hàng kim khí. Nếu không tìm được, dây nhôm cũng dùng được.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 9: ”Tín hiệu đo lường điện (Electrical Instrumentation Signals)”

**MỤC TIÊU HỌC TẬP**

- Chức năng và mục đích của thermocouple (cặp nhiệt điện)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p117_1.png)

**HÌNH MINH HỌA**

![](images/p118_1.png)

**HƯỚNG DẪN**

Xoắn một đầu dây sắt với một đầu dây đồng. Nối các đầu tự do của những dây này vào các cọc tương ứng trên terminal strip. Đặt voltmeter ở thang nhạy nhất và nối nó vào các cọc nơi gắn dây. Meter sẽ chỉ điện áp gần bằng không.

Thứ bạn vừa tạo ra là một *thermocouple* (cặp nhiệt điện): một thiết bị sinh ra một điện áp nhỏ tỷ lệ với chênh lệch nhiệt độ giữa đầu mối nối và các điểm nối meter. Khi đầu mối nối có nhiệt độ bằng terminal strip, sẽ không có điện áp nào được tạo ra, và do đó không thấy chỉ thị nào trên voltmeter.

Thắp một ngọn nến và đưa đầu dây xoắn (twisted-wire) vào ngọn lửa. Bạn sẽ thấy có chỉ thị trên voltmeter. Lấy đầu thermocouple ra khỏi ngọn lửa và để nguội cho đến khi chỉ thị của voltmeter lại gần bằng không. Bây giờ, chạm đầu thermocouple vào một viên đá và ghi nhận điện áp do meter chỉ thị. Nó có độ lớn lớn hơn hay nhỏ hơn chỉ thị có được với ngọn lửa? Cực tính của điện áp này so với điện áp do ngọn lửa tạo ra thì thế nào?

Sau khi chạm đầu thermocouple vào viên đá, hãy làm ấm nó bằng cách cầm nó giữa các ngón tay. Có thể mất một lúc để nó đạt đến thân nhiệt, vì vậy hãy kiên nhẫn khi quan sát chỉ thị của voltmeter.

Thermocouple là một ứng dụng của *hiệu ứng Seebeck* (Seebeck effect): sự tạo ra một điện áp nhỏ tỷ lệ với gradient nhiệt độ dọc theo chiều dài một sợi dây. Điện áp này phụ thuộc vào độ lớn của chênh lệch nhiệt độ và loại dây. Đo trực tiếp điện áp Seebeck sinh ra dọc theo một đoạn dây liên tục do gradient nhiệt độ là khá khó, nên sẽ không được thử trong thí nghiệm này.

Thermocouple, được làm từ hai kim loại khác nhau nối với nhau ở một đầu, tạo ra một điện áp tỷ lệ với nhiệt độ của mối nối. Gradient nhiệt độ dọc theo cả hai dây do nhiệt độ không đổi tại mối nối gây ra tạo ra các điện áp Seebeck khác nhau dọc theo chiều dài các dây đó, vì các dây được làm từ những kim loại khác nhau. Điện áp tổng hợp giữa hai đầu dây tự do là *hiệu* của hai điện áp Seebeck:

![](images/p119_1.png)

Thermocouple được dùng rộng rãi làm thiết bị cảm biến nhiệt độ (temperature-sensing) vì mối quan hệ toán học giữa chênh lệch nhiệt độ và điện áp tổng hợp vừa lặp lại được vừa khá tuyến tính. Bằng cách đo điện áp, có thể suy ra nhiệt độ. Có thể có các dải đo nhiệt độ khác nhau bằng cách chọn các cặp kim loại khác nhau để nối với nhau.

## 3.11 Tự làm multimeter

**LINH KIỆN VÀ VẬT LIỆU**

- Cơ cấu meter nhạy (meter movement) (Radio Shack catalog # 22-410)
- Công tắc chọn, một cực (single-pole), nhiều vị trí (multi-throw), loại ngắt trước khi đóng (break-before-make) (Radio Shack catalog # 275-1386 là loại 2 cực (2-pole), 6 vị trí (6-position) dùng tốt)
- Potentiometer nhiều vòng (Multi-turn), loại gắn PCB (Radio Shack catalog # 271-342 và 271-343 lần lượt là các loại ”trimmer” 15 vòng (15-turn), 1 kΩ và 10 kΩ)
- Các loại resistor khác nhau, tốt nhất là loại màng kim loại độ chính xác cao (high-precision) hoặc loại dây quấn (wire-wound) (Radio Shack catalog # 271-309 là một bộ resistor màng kim loại (metal-film) các loại, dung sai +/- 1%)
- Hộp lắp ráp bằng nhựa hoặc kim loại
- Ba cọc đấu dây (binding post) kiểu jack ”banana”, hoặc phụ kiện đầu nối khác, để nối vào mạch potentiometer (Radio Shack catalog # 274-662 hoặc tương đương)

Linh kiện quan trọng nhất và đắt nhất trong một meter là *cơ cấu chỉ thị* (movement): cơ cấu kim và thang chia (needle-and-scale) thực tế, có nhiệm vụ chuyển một dòng điện thành độ dịch chuyển cơ học để có thể đọc được bằng mắt. Cơ cấu meter lý tưởng có kích thước lớn (để dễ nhìn) và nhạy nhất có thể (cần dòng điện tối thiểu để kim lệch hết thang (full-scale)). Cơ cấu meter chất lượng cao (High-quality) đắt tiền, nhưng Radio Shack có bán một số loại chất lượng chấp nhận được với giá hợp lý. Model được khuyên dùng trong danh sách linh kiện được bán như một voltmeter có thang đo 0-15 volt, nhưng thực ra là một milliammeter có kèm riêng một resistor thang đo (”multiplier”).

Có thể sẽ rẻ hơn nếu mua một meter analog rẻ tiền và tháo nó ra chỉ để lấy cơ cấu meter. Mặc dù ý nghĩ phá hủy một multimeter đang hoạt động để có linh kiện tự làm meter của riêng mình nghe có vẻ phản tác dụng (counter-productive), mục tiêu ở đây là *học tập*, chứ không phải chức năng của meter.

Tôi không thể chỉ định giá trị resistor cho thí nghiệm này, vì chúng phụ thuộc vào cơ cấu meter cụ thể và các thang đo được chọn. Hãy nhớ dùng resistor giá trị cố định (fixed-value) độ chính xác cao (high-precision) thay vì resistor carbon tổng hợp (carbon-composition). Ngay cả khi bạn tình cờ tìm được resistor carbon tổng hợp (carbon-composition) có đúng (những) giá trị cần thiết, các giá trị đó sẽ thay đổi hay ”trôi” theo thời gian do lão hóa và dao động nhiệt độ. Tất nhiên, nếu bạn không quan tâm đến độ ổn định lâu dài (long-term) của meter này mà chỉ làm nó để có kinh nghiệm học tập, độ chính xác của resistor không mấy quan trọng.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Thiết kế và sử dụng voltmeter
- Thiết kế và sử dụng ammeter
- Giới hạn dải của rheostat
- Lý thuyết và thực hành hiệu chuẩn
- Thực hành hàn

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p121_1.png)

**HÌNH MINH HỌA**

![](images/p122_1.png)

**HƯỚNG DẪN**

Trước hết, bạn cần xác định các đặc tính của cơ cấu meter. Quan trọng nhất là biết *dòng điện lệch hết thang* (full scale deflection) tính bằng milliamp hoặc microamp. Để xác định điều này, hãy nối cơ cấu meter, một potentiometer, pin và ammeter digital nối tiếp với nhau. Chỉnh potentiometer cho đến khi cơ cấu meter lệch đúng hết thang (full-scale). Đọc màn hình ammeter để biết giá trị dòng điện hết thang (full-scale):

![](images/p123_1.png)

Hãy hết sức cẩn thận đừng cấp quá nhiều dòng điện cho cơ cấu meter, vì cơ cấu meter là những thiết bị rất nhạy và dễ bị hỏng do quá dòng. Hầu hết cơ cấu meter có dòng điện lệch hết thang (full-scale) định mức từ 1 mA trở xuống, vì vậy hãy chọn giá trị potentiometer đủ cao để giới hạn dòng điện một cách thích hợp, và bắt đầu thử với potentiometer được vặn đến điện trở tối đa. Dòng điện hết thang (full-scale) định mức của một cơ cấu càng thấp thì nó càng nhạy.

Sau khi xác định dòng điện hết thang (full-scale) định mức của cơ cấu meter, bạn phải đo chính xác điện trở trong của nó. Để làm vậy, hãy tháo mọi linh kiện khỏi mạch thử trước và nối ohmmeter digital qua các chân của cơ cấu meter. Ghi lại con số điện trở này cùng với con số dòng điện hết thang (full-scale) có được ở quy trình trước.

Có lẽ phần khó nhất của dự án này là xác định các giá trị điện trở thang đo thích hợp và triển khai các giá trị đó dưới dạng các mạng rheostat. Các phép tính được trình bày sơ lược ở chương 8 của tập 1 (”Mạch đo”), nhưng một ví dụ được đưa ra ở đây. Giả sử cơ cấu meter của bạn có dòng điện hết thang (full-scale) định mức 1 mA và điện trở trong 400 Ω. Nếu ta muốn xác định điện trở thang đo cần thiết (”R<sub>multiplier</sub>”) để cơ cấu này có thang đo từ 0 đến 15 volt, ta sẽ phải chia 15 volt (tổng điện áp đặt vào) cho 1 mA (dòng điện hết thang (full-scale)) để có tổng điện trở từ que đo sang que đo (probe-to-probe) của voltmeter (R=E/I). Trong ví dụ này, tổng điện trở đó là 15 kΩ. Từ con số tổng điện trở này, ta trừ đi điện trở trong của cơ cấu, còn lại 14.6 kΩ cho giá trị resistor thang đo. Một mạng rheostat đơn giản để tạo ra 14.6 kΩ (chỉnh được) sẽ là một potentiometer 10 kΩ song song với một resistor cố định 10 kΩ, tất cả nối tiếp với một resistor cố định 10 kΩ khác:

![](images/p124_1.png)

Một vị trí của công tắc chọn nối trực tiếp cơ cấu meter giữa binding post màu đen **Common** và binding post màu đỏ **V/mA**. Ở vị trí này, meter là một ammeter nhạy có thang đo bằng dòng điện hết thang (full-scale) định mức của cơ cấu meter. Vị trí tận cùng theo chiều kim đồng hồ của công tắc ngắt cực dương (+) của cơ cấu khỏi cả hai binding post màu đỏ và nối tắt nó trực tiếp với cực âm (-). Điều này bảo vệ meter khỏi hư hỏng về điện bằng cách cách ly nó khỏi que đo đỏ, và nó ”hãm” cơ cấu kim để bảo vệ thêm chống va đập cơ học.

Resistor shunt (R<sub>shunt</sub>) cần cho chức năng ammeter dòng điện lớn (high-current) phải là loại điện trở thấp (low-resistance) có công suất tiêu tán lớn. Chắc chắn bạn sẽ *không* dùng resistor 1/4 watt nào cho việc này, trừ khi bạn tạo một mạng điện trở gồm nhiều resistor nhỏ hơn mắc song song. Nếu bạn định có một thang ammeter vượt quá 1 amp, tôi khuyên nên dùng một đoạn dây dày hoặc thậm chí một mẩu kim loại tấm mảnh làm ”resistor,” được giũa hoặc khía thích hợp để cho đúng lượng điện trở cần thiết.

Để hiệu chuẩn một resistor shunt tự làm (home-made), bạn sẽ cần nối bộ multimeter của mình vào một nguồn dòng điện lớn đã hiệu chuẩn, hoặc một nguồn dòng điện lớn (high-current) nối tiếp với một ammeter digital để làm chuẩn tham chiếu. Dùng một cái giũa kim loại nhỏ để giũa mỏng sợi dây shunt hoặc khía dải kim loại tấm từng chút nhỏ, cẩn thận. Điện trở của shunt sẽ tăng sau mỗi lần giũa, khiến cơ cấu meter lệch mạnh hơn. Hãy nhớ rằng bạn luôn có thể tiến tới giá trị chính xác bằng những bước ngày càng chậm hơn (các lần giũa), nhưng bạn không thể đi ”lùi” và *giảm* điện trở shunt!

Hãy lắp mạch multimeter trên breadboard trước trong khi xác định các giá trị điện trở thang đo thích hợp, và thực hiện mọi phép chỉnh hiệu chuẩn ở đó. Khi lắp hoàn chỉnh, hãy hàn các linh kiện lên một bo mạch in (printed-circuit). Radio Shack có bán bo mạch in có cùng cách bố trí như breadboard, cho tiện (catalog # 276-170). Cứ thoải mái thay đổi cách bố trí linh kiện so với hình.

Tôi đặc biệt khuyên bạn nên gắn bo mạch và mọi linh kiện vào một hộp chắc chắn, để meter được hoàn thiện bền bỉ. Mặc dù multimeter này có những hạn chế (không có chức năng đo điện trở, không đo được dòng điện xoay chiều, và độ chính xác thấp hơn hầu hết các multimeter analog mua sẵn), đây là một dự án tuyệt vời giúp học các nguyên lý cơ bản của dụng cụ đo và chức năng của mạch. Một multimeter chính xác và đa năng hơn nhiều có thể được chế tạo bằng nhiều linh kiện giống vậy nếu thêm vào một mạch khuếch đại, vì vậy hãy giữ lại các linh kiện và chi tiết cho một thí nghiệm về sau!

## 3.12 Bộ dò điện áp nhạy

**LINH KIỆN VÀ VẬT LIỆU**

- Tai nghe âm thanh chất lượng cao (High-quality) loại ”chụp kín” (closed-cup)
- Jack tai nghe: ổ cắm cái cho phích tai nghe (Radio Shack catalog # 274-312)
- Transformer nguồn hạ áp (step-down) nhỏ (Radio Shack catalog # 273-1365 hoặc tương đương, dùng đầu ra cuộn thứ cấp 6-volt)
- Hai diode chỉnh lưu 1N4001 (Radio Shack catalog # 276-1101)
- Resistor 1 kΩ
- Potentiometer 100 kΩ (Radio Shack catalog # 271-092)
- Hai binding post kiểu jack ”banana”, hoặc phụ kiện đầu nối khác, để nối vào mạch potentiometer (Radio Shack catalog # 274-662 hoặc tương đương)
- Hộp lắp ráp bằng nhựa hoặc kim loại

Về tai nghe, chỉ số ”độ nhạy” tính bằng decibel (dB) càng cao càng tốt, nhưng nghe mới tin: nếu bạn nghiêm túc muốn làm một bộ dò có độ nhạy tối đa với các tín hiệu điện nhỏ, bạn nên thử vài model tai nghe khác nhau ở một cửa hàng âm thanh chất lượng cao (high-quality) và ”nghe” xem loại nào cho ra âm thanh nghe được ở mức âm lượng *thấp nhất* trên radio hoặc máy CD. Cẩn thận, vì bạn có thể tiêu hàng trăm đô la cho một bộ tai nghe để có độ nhạy tốt nhất tuyệt đối! Nhưng hãy yên tâm: tôi đã dùng một bộ tai nghe hiệu ”Realistic” *cũ* của Radio Shack với kết quả hoàn toàn đủ dùng, nên bạn không cần mua loại tốt nhất.

*Transformer* là một thiết bị thường dùng với các mạch dòng điện xoay chiều (”AC”), dùng để chuyển nguồn AC điện áp cao (high-voltage) thành nguồn AC điện áp thấp (low-voltage), và cho nhiều mục đích khác. Trong thí nghiệm này, bạn không cần hiểu chức năng dự định của nó, ngoài việc nó làm cho tai nghe trở nên nhạy hơn với các tín hiệu điện dòng nhỏ (low-current).

Thông thường, transformer dùng trong loại ứng dụng này (phối hợp trở kháng loa âm thanh) được gọi là ”audio transformer,” với cuộn sơ cấp và thứ cấp được biểu thị bằng giá trị trở kháng (1000 Ω : 8 Ω) thay vì điện áp. Audio transformer cũng dùng được, nhưng tôi thấy các transformer nguồn hạ áp (step-down) nhỏ tỷ số 120/6 volt hoàn toàn đủ dùng cho nhiệm vụ này, rẻ hơn (nhất là khi tháo từ một chiếc radio đồng hồ báo thức cũ mua ở cửa hàng đồ cũ (thrift-store)), và bền hơn nhiều.

Chỉ số dung sai (độ chính xác) của resistor 1 kΩ không quan trọng. Potentiometer 100 kΩ là một tùy chọn được khuyên nên đưa vào dự án này, vì nó cho người dùng quyền điều khiển độ lớn âm thanh với bất kỳ tín hiệu nào. Mặc dù potentiometer đặc tính âm thanh (*audio-taper*) sẽ phù hợp cho ứng dụng này, nó không bắt buộc. Potentiometer đặc tính tuyến tính (*linear-taper*) dùng khá tốt.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

*Lessons In Electric Circuits*, Tập 1, chương 10: ”Phân tích mạng DC (DC Network Analysis)” (về Định lý truyền công suất cực đại)

*Lessons In Electric Circuits*, Tập 2, chương 9: ”Transformer (Transformers)”<br>*Lessons In Electric Circuits*, Tập 2, chương 12: ”Mạch đo lường AC (AC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Thực hành hàn
- Phát hiện các tín hiệu điện cực nhỏ
- Dùng potentiometer làm mạch chia điện áp/bộ suy giảm tín hiệu
- Dùng diode để ”xén” điện áp ở một mức tối đa nào đó

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p126_1.png)

**HÌNH MINH HỌA**

![](images/p126_2.png)

**HƯỚNG DẪN**

Tai nghe, nhiều khả năng là loại stereo (loa trái và phải riêng biệt), sẽ có phích ba tiếp điểm (three-contact). Bạn sẽ chỉ nối vào hai trong ba điểm tiếp xúc đó. Nếu bạn chỉ có một bộ tai nghe ”mono” với phích hai tiếp điểm (two-contact), chỉ cần nối vào hai điểm tiếp xúc đó. Bạn có thể nối hai loa stereo nối tiếp hoặc song song. Tôi thấy cách nối tiếp cho kết quả tốt nhất, tức là cho ra nhiều âm thanh nhất từ một tín hiệu nhỏ:

![](images/p127_1.png)

Hàn kỹ mọi mối nối dây. Hệ thống bộ dò này cực kỳ nhạy, và mọi mối nối dây lỏng trong mạch sẽ thêm nhiễu không mong muốn vào âm thanh do tín hiệu điện áp đo được tạo ra. Hai diode (ký hiệu linh kiện hình mũi tên (arrow-like)) nối song song với cuộn sơ cấp của transformer, cùng với resistor 1 kΩ nối tiếp (series-connected), phối hợp với nhau để ngăn không cho điện áp sụt trên cuộn sơ cấp của transformer vượt quá khoảng 0.7 volt. Việc này làm một việc và chỉ một việc duy nhất: giới hạn lượng âm thanh mà tai nghe có thể phát ra. Hệ thống vẫn hoạt động khi không có diode và resistor, nhưng âm lượng trong mạch sẽ không bị giới hạn, và âm thanh phát ra khi vô tình nối các dây đo qua một nguồn điện áp đáng kể (như một viên pin) có thể làm điếc tai!

Các binding post cung cấp điểm nối cho một cặp que đo có phích kiểu banana (banana-style), một khi các linh kiện của bộ dò đã được gắn vào trong hộp. Bạn có thể dùng que đo multimeter thông thường, hoặc tự làm que đo có kẹp cá sấu ở đầu để nối chắc chắn vào mạch.

Bộ dò được dùng để cân bằng các mạch đo cầu, các mạch voltmeter kiểu potentiometric (cân bằng điểm không (null-balance)), và để phát hiện các tín hiệu AC (”dòng điện xoay chiều”) biên độ cực thấp (low-amplitude) trong dải tần số âm thanh. Đây là một thiết bị đo có giá trị, nhất là với người thí nghiệm ít tiền (low-budget) không có oscilloscope. Nó cũng có giá trị ở chỗ cho phép bạn dùng một giác quan khác của cơ thể để diễn giải hành vi của mạch.

Khi nối qua bất kỳ nguồn điện áp đáng kể (non-trivial) nào (từ 1 volt trở lên), độ nhạy cực cao của bộ dò cần được suy giảm. Điều này có thể thực hiện bằng cách nối một mạch chia điện áp vào ”phía trước” của mạch:

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p127_2.png)

**HÌNH MINH HỌA**

![](images/p128_1.png)

Chỉnh potentiometer chia điện áp 100 kΩ về khoảng giữa dải (mid-range) khi bắt đầu dò một tín hiệu điện áp chưa biết độ lớn. Nếu âm thanh quá to, vặn nhỏ potentiometer và thử lại. Nếu quá nhỏ, vặn to lên và thử lại. Bộ dò phát ra tiếng ”click” mỗi khi các dây đo chạm vào hoặc rời khỏi nguồn điện áp đang thử. Với bộ tai nghe rẻ tiền của mình, tôi đã phát hiện được các dòng điện nhỏ hơn 1/10 microamp (< 0.1 µA).

Một cách minh họa tốt độ nhạy của bộ dò là chạm cả hai dây đo vào đầu lưỡi của bạn, với núm chỉnh độ nhạy đặt ở mức tối đa. Điện áp sinh ra do tiếp xúc kim loại với chất điện phân (metal-to-electrolyte) (gọi là *điện áp galvanic*) rất nhỏ, nhưng đủ để tạo ra những tiếng ”click” nhỏ mỗi lần các dây đo chạm vào và rời khỏi lớp da ướt trên lưỡi.

Hãy thử rút phích tai nghe khỏi jack (ổ cắm) và cũng chạm nó vào đầu lưỡi như vậy. Bạn vẫn sẽ nghe thấy những tiếng click nhỏ, nhưng biên độ của chúng sẽ nhỏ hơn nhiều. Loa tai nghe là thiết bị ”trở kháng thấp”: chúng cần điện áp thấp và dòng điện ”lớn” để phát ra công suất âm thanh đáng kể. Trở kháng là thước đo sự cản trở đối với mọi dạng dòng điện, kể cả dòng điện xoay chiều (AC). Điện trở, để so sánh, thuần túy là thước đo sự cản trở đối với dòng điện *một chiều* (DC). Cũng như điện trở, trở kháng được đo bằng đơn vị Ohm (Ω), nhưng trong phương trình nó được ký hiệu bằng chữ in hoa ”Z” thay vì chữ in hoa ”R”. Ta dùng thuật ngữ ”trở kháng” để mô tả sự cản trở dòng điện của tai nghe vì tai nghe thường chủ yếu phải chịu tín hiệu AC, chứ không phải DC.

Hầu hết các nguồn tín hiệu nhỏ có trở kháng trong lớn, một số lớn hơn nhiều so với trở kháng danh định 8 Ω của loa tai nghe. Đây là một cách nói kỹ thuật rằng chúng không có khả năng cung cấp lượng dòng điện đáng kể. Như Định lý truyền công suất cực đại dự đoán, loa tai nghe sẽ phát ra công suất âm thanh cực đại khi trở kháng của chúng được ”phối hợp” với trở kháng của nguồn điện áp. Transformer làm việc này. Transformer cũng giúp phát hiện các tín hiệu DC nhỏ bằng cách tạo ra ”kickback” cảm ứng mỗi khi mạch dây đo bị ngắt, nhờ đó ”khuếch đại” tín hiệu bằng cách tích trữ năng lượng điện dưới dạng từ và đột ngột giải phóng nó vào loa tai nghe.

Tôi khuyên nên làm bộ dò này ở dạng cố định (gắn mọi linh kiện vào trong một hộp, và làm dây đo đẹp) để có thể dễ dàng dùng về sau. Khi được chế tạo như vậy, nó có thể trông giống thế này:

![](images/p129_1.png)

## 3.13 Voltmeter kiểu potentiometric

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6 volt
- Một potentiometer, một vòng, 10 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1715)
- Hai resistor giá trị cao (high-value) (mỗi cái ít nhất 1 MΩ)
- Bộ dò điện áp nhạy (từ thí nghiệm trước)
- Voltmeter analog (từ thí nghiệm trước)

Giá trị potentiometer không quan trọng: bất kỳ giá trị nào từ 1 kΩ đến 100 kΩ đều chấp nhận được. Nếu bạn đã làm ”potentiometer chính xác” được mô tả trước đây trong chương này, nên dùng nó trong thí nghiệm này.

Tương tự, giá trị thực tế của các resistor không quan trọng. Trong thí nghiệm cụ thể này, giá trị càng lớn thì kết quả càng tốt. Chúng cũng không cần có giá trị bằng nhau chính xác.

Nếu bạn chưa làm bộ dò điện áp nhạy, nên làm một bộ trước khi tiến hành thí nghiệm này! Đó là một thiết bị đo rất hữu ích nhưng đơn giản mà bạn không nên thiếu. Bạn có thể dùng một multimeter digital đặt ở thang ”DC millivolt” (DC mV) thay cho bộ dò điện áp, nhưng bộ dò điện áp dùng tai nghe (headphone-based) phù hợp hơn vì nó cho thấy bạn có thể thực hiện các phép đo điện áp chính xác *mà không* cần dùng thiết bị đo đắt tiền hay hiện đại. Tôi khuyên dùng multimeter tự làm (home-made) của bạn cũng vì lý do đó, dù bất kỳ voltmeter nào cũng đủ dùng cho thí nghiệm này.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Hiệu ứng tải của voltmeter: nguyên nhân và cách khắc phục
- Dùng potentiometer làm nguồn điện áp biến đổi được
- Phương pháp đo điện áp kiểu potentiometric

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p130_1.png)

**HÌNH MINH HỌA**

![](images/p131_1.png)

**HƯỚNG DẪN**

Hãy lắp mạch chia điện áp hai resistor (two-resistor) ở bên trái sơ đồ nguyên lý và hình minh họa. Nếu hai resistor giá trị cao (high-value) có giá trị bằng nhau, điện áp pin sẽ được chia đôi, với xấp xỉ 3 volt sụt trên mỗi resistor.

Hãy đo trực tiếp điện áp pin bằng voltmeter, rồi đo điện áp sụt trên từng resistor. Bạn có thấy điều gì bất thường ở các số đọc của voltmeter không? Thông thường, các điện áp sụt nối tiếp cộng lại bằng tổng điện áp đặt vào, nhưng trong trường hợp này bạn sẽ thấy một sự sai lệch nghiêm trọng. Định luật điện áp Kirchhoff sai chăng? Đây có phải là một ngoại lệ đối với một trong những định luật cơ bản nhất của mạch điện? Không! Điều đang xảy ra là thế này: khi bạn nối một voltmeter qua một trong hai resistor, chính voltmeter *làm thay đổi* mạch, khiến điện áp không còn như khi không có meter nối vào.

Tôi thích dùng phép so sánh với một đồng hồ đo áp suất khí dùng để kiểm tra áp suất của lốp hơi. Khi gắn đồng hồ vào van bơm của lốp, nó xả một ít khí ra khỏi lốp. Điều này ảnh hưởng đến áp suất trong lốp, và vì vậy đồng hồ đọc được áp suất hơi thấp hơn so với áp suất trong lốp trước khi gắn đồng hồ. Nói cách khác, chính hành động đo áp suất lốp *làm thay đổi* áp suất của lốp. Tuy nhiên, hy vọng là lượng khí xả ra khỏi lốp trong lúc đo ít đến mức độ giảm áp suất là không đáng kể. Voltmeter cũng tác động tương tự lên điện áp mà chúng đo, bằng cách rẽ một phần dòng điện đi vòng qua linh kiện có điện áp sụt đang được đo. Điều này ảnh hưởng đến điện áp sụt, nhưng ảnh hưởng nhỏ đến mức thường bạn không nhận ra.

Tuy nhiên, trong mạch này, ảnh hưởng đó rất rõ rệt. Tại sao vậy? Hãy thử thay hai resistor giá trị cao (high-value) bằng hai resistor mỗi cái 100 kΩ và lặp lại thí nghiệm. Thay các resistor đó bằng hai cái 10 KΩ và lặp lại. Bạn nhận thấy gì về các số đọc điện áp với resistor giá trị thấp hơn (lower-value)? Điều này cho bạn biết gì về ”tác động” của voltmeter lên một mạch trong mối liên hệ với điện trở của mạch đó? Hãy thay mọi resistor giá trị thấp (low-value) bằng các resistor giá trị cao (high-value) ban đầu (>= 1 MΩ) trước khi tiếp tục.

Hãy thử đo điện áp trên hai resistor giá trị cao (high-value) – mỗi lần một cái – bằng voltmeter digital thay vì voltmeter analog. Bạn nhận thấy gì về số đọc của meter digital so với của meter analog? Voltmeter digital thường có điện trở trong (từ que đo sang que đo (probe-to-probe)) lớn hơn, nghĩa là chúng tiêu thụ ít dòng điện hơn một voltmeter analog tương đương khi đo cùng một nguồn điện áp. Một voltmeter lý tưởng sẽ không lấy dòng điện nào từ mạch đang thử, và do đó không gặp vấn đề ”tác động” điện áp.

Nếu bạn tình cờ có hai voltmeter, hãy thử thế này: nối một voltmeter qua một resistor, và voltmeter kia qua resistor còn lại. Lần này các số đọc điện áp bạn có được sẽ cộng lại bằng tổng điện áp, bất kể giá trị resistor là gì, dù chúng khác với các số đọc có được khi dùng một meter hai lần. Tuy nhiên, đáng tiếc là các số đọc điện áp có được theo cách này khó có thể bằng các điện áp sụt thực khi không có meter nào nối vào, vì vậy đây không phải là một giải pháp thực tế cho vấn đề.

Có cách nào để làm một voltmeter ”hoàn hảo” không: một voltmeter có điện trở vô cùng và không lấy dòng điện nào từ mạch đang thử? Các voltmeter phòng thí nghiệm hiện đại tiến gần mục tiêu này bằng cách dùng các mạch ”khuếch đại” bán dẫn, nhưng phương pháp này quá tiên tiến về công nghệ để học viên hay người chơi điện tử có thể làm lại. Một kỹ thuật đơn giản hơn nhiều và lâu đời hơn nhiều được gọi là phương pháp *potentiometric* hay *cân bằng điểm không* (null-balance). Phương pháp này dùng một nguồn điện áp chỉnh được để ”cân bằng” điện áp cần đo. Khi hai điện áp bằng nhau, theo chỉ thị của một *bộ dò điểm không* (null detector) rất nhạy, nguồn điện áp chỉnh được sẽ được đo bằng một voltmeter thông thường. Vì hai nguồn điện áp bằng nhau, đo nguồn chỉnh được cũng giống như đo qua mạch thử, chỉ khác là không có sai số ”tác động” vì nguồn chỉnh được cung cấp mọi dòng điện mà voltmeter cần. Do đó, mạch đang thử vẫn không bị ảnh hưởng, cho phép đo được điện áp sụt thực của nó.

Hãy xem sơ đồ nguyên lý sau để thấy phương pháp voltmeter kiểu potentiometric được thực hiện như thế nào:

![](images/p132_1.png)

Ký hiệu hình tròn có chữ ”null” bên trong biểu diễn bộ dò điểm không. Nó có thể là bất kỳ cơ cấu meter hay bộ chỉ thị điện áp nào nhạy tùy ý. Mục đích duy nhất của nó trong mạch này là cho biết khi nào điện áp bằng *không*: khi nguồn điện áp chỉnh được (potentiometer) bằng đúng điện áp sụt trong mạch đang thử. Bộ dò điểm không này càng nhạy thì nguồn chỉnh được càng có thể được chỉnh chính xác để bằng điện áp đang thử, và điện áp thử đó càng có thể được đo chính xác.

Hãy lắp mạch này như trong hình minh họa và thử hoạt động của nó bằng cách đo điện áp sụt trên một trong các resistor giá trị cao (high-value) trong mạch thử. Lúc đầu có thể dễ hơn nếu dùng một multimeter thông thường làm bộ dò điểm không, cho đến khi bạn quen với quy trình chỉnh potentiometer để có chỉ thị ”null”, rồi đọc voltmeter nối qua potentiometer.

Nếu bạn dùng bộ dò điện áp dùng tai nghe (headphone-based) làm meter điểm không, bạn sẽ cần chạm vào rồi rời khỏi mạch đang thử một cách ngắt quãng và lắng nghe tiếng ”click”. Làm việc này bằng cách giữ chặt một que đo vào mạch thử và chạm nhanh que đo còn lại vào điểm kia trong mạch thử hết lần này đến lần khác, lắng nghe âm thanh trong tai nghe cho thấy có chênh lệch điện áp giữa mạch thử và potentiometer. Chỉnh potentiometer cho đến khi không còn nghe thấy tiếng click nào từ tai nghe. Điều này cho thấy trạng thái ”null” hay ”cân bằng”, và bạn có thể đọc chỉ thị của voltmeter để biết có bao nhiêu điện áp sụt trên resistor của mạch thử. Đáng tiếc là bộ dò điểm không dùng tai nghe (headphone-based) không cho biết điện áp potentiometer *lớn hơn* hay *nhỏ hơn* điện áp mạch thử, vì vậy bạn sẽ phải lắng nghe cường độ tiếng ”click” *giảm dần* trong khi xoay potentiometer để xác định xem cần chỉnh điện áp cao lên hay thấp xuống.

Bạn có thể thấy potentiometer một vòng (single-turn) (”3/4 vòng”) là một linh kiện chỉnh quá thô để ”đưa về null” chính xác cho mạch đo. Có thể dùng potentiometer nhiều vòng (multi-turn) thay cho loại một vòng (single-turn) để chỉnh chính xác hơn, hoặc có thể dùng mạch ”potentiometer chính xác” được mô tả ở một thí nghiệm trước.

Trước khi có công nghệ voltmeter có khuếch đại, phương pháp potentiometric là phương pháp *duy nhất* để thực hiện các phép đo điện áp có độ chính xác cao. Ngay cả hiện nay, các phòng thí nghiệm chuẩn điện vẫn dùng kỹ thuật này cùng với công nghệ meter mới nhất để giảm thiểu sai số ”tác động” của meter và tối đa hóa độ chính xác đo. Mặc dù phương pháp potentiometric đòi hỏi nhiều kỹ năng hơn so với chỉ việc nối một voltmeter digital hiện đại qua một linh kiện, và được coi là lỗi thời đối với mọi ứng dụng trừ những ứng dụng đo chính xác nhất, nó vẫn là một quá trình học tập có giá trị cho người mới học điện tử, và là một kỹ thuật hữu ích cho người chơi điện tử có thể không có dụng cụ đo đắt tiền trong phòng thí nghiệm tại nhà.

**MÔ PHỎNG MÁY TÍNH**

Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p134_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Potentiometric voltmeter
v1 1 0 dc 6
v2 3 0
r1 1 2 1meg
r2 2 0 1meg
rnull 2 3 10k
rmeter 3 0 50k
.dc v2 0 6 0.5
.print dc v(2,0) v(2,3) v(3,0)
.end
```

Mô phỏng SPICE này cho thấy điện áp thực trên R<sub>2</sub> của mạch thử, điện áp của bộ dò điểm không, và điện áp trên nguồn điện áp chỉnh được, khi nguồn đó được chỉnh từ 0 volt đến 6 volt theo các bước 0.5 volt. Trong kết quả của mô phỏng này, bạn sẽ thấy điện áp trên R<sub>2</sub> *bị* tác động đáng kể khi mạch đo không cân bằng, chỉ trở về điện áp thực của nó khi điện áp trên bộ dò điểm không thực tế bằng không. Tất nhiên, tại thời điểm đó, nguồn điện áp chỉnh được có giá trị 3.000 volt: bằng đúng điện áp sụt (không bị ảnh hưởng) của mạch thử.

Bài học rút ra từ mô phỏng này là gì? Đó là một voltmeter kiểu potentiometric tránh được việc tác động lên mạch thử *chỉ* khi nó ở trạng thái cân bằng hoàn hảo (”null”) với mạch thử!

## 3.14 Đo điện trở 4 dây (4-wire)

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6-volt
- Nam châm điện làm từ thí nghiệm ở chương trước, hoặc một cuộn dây lớn

Lý tưởng nhất là có hai meter trong thí nghiệm này: một voltmeter và một ammeter. Với người thí nghiệm có ngân sách hạn hẹp, điều này có thể không thực hiện được. Ammeter nào được dùng cũng phải có khả năng đo ít nhất vài ampe dòng điện. Một pin ”đèn lồng” 6-volt về cơ bản bị nối tắt (short-circuited) bởi một đoạn dây dài có thể tạo ra dòng điện cỡ này, và ammeter của bạn cần có khả năng đo nó mà không bị đứt cầu chì hay hư hỏng khác. Hãy bảo đảm thang dòng điện cao nhất trên meter ít nhất là 5 ampe!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 8: ”Mạch đo DC (DC Metering Circuits)”

**MỤC TIÊU HỌC TẬP**

- Nguyên lý hoạt động của phép đo điện trở Kelvin (4 dây (4-wire))
- Cách đo các điện trở nhỏ bằng thiết bị đo thông thường

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p135_1.png)

**HÌNH MINH HỌA**

![](images/p136_1.png)

**HƯỚNG DẪN**

Mặc dù thí nghiệm này được thực hiện tốt nhất với hai meter, và thực tế được vẽ như vậy trong sơ đồ nguyên lý và hình minh họa, một multimeter là đủ.

Hầu hết ohmmeter hoạt động theo nguyên lý đặt một điện áp nhỏ qua một điện trở chưa biết (R<sub>unknown</sub>) và suy ra điện trở từ lượng dòng điện mà nó tiêu thụ. Trừ các trường hợp đặc biệt như *megger*, cả điện áp lẫn dòng điện mà meter dùng đều khá nhỏ.

Điều này gây ra vấn đề khi đo các điện trở nhỏ, vì một mẫu điện trở nhỏ có thể có giá trị điện trở nhỏ hơn nhiều so với chính mạch của meter. Hãy hình dung việc thử đo đường kính một sợi chỉ cotton bằng một cây thước yard, hay đo khối lượng một đồng xu bằng một cái cân dùng để cân xe tải chở hàng, và bạn sẽ hiểu vấn đề đang bàn.

Một trong nhiều nguồn sai số khi đo các điện trở nhỏ bằng ohmmeter thông thường là điện trở của chính các dây đo của ohmmeter. Là một phần của mạch đo, các dây đo có thể có điện trở lớn hơn điện trở của mẫu thử, gây ra sai số đo đáng kể do sự có mặt của chúng:

![](images/p137_1.png)

Một giải pháp được gọi là phương pháp đo điện trở *Kelvin*, hay *4 dây (4-wire)*. Phương pháp này dùng một ammeter và một voltmeter, xác định điện trở của mẫu bằng phép tính theo Định luật Ohm. Một dòng điện được cho chạy qua điện trở chưa biết và được đo. Điện áp sụt trên điện trở được đo bằng voltmeter, và điện trở được tính bằng Định luật Ohm (R=E/I). Các điện trở rất nhỏ có thể được đo dễ dàng bằng cách dùng dòng điện lớn, tạo ra một điện áp sụt dễ đo hơn để suy ra điện trở so với khi dùng dòng điện nhỏ.

Vì chỉ có điện áp sụt trên điện trở chưa biết được đưa vào phép tính – không phải điện áp sụt trên các dây đo của ammeter hay bất kỳ dây nối nào khác mang dòng điện chính – các sai số lẽ ra do những điện trở ký sinh này gây ra được loại bỏ hoàn toàn.

Trước hết, hãy chọn một mẫu điện trở đủ nhỏ để dùng trong thí nghiệm này. Tôi gợi ý cuộn nam châm điện được nêu ở chương trước, hoặc một cuộn dây có thể tiếp cận được cả hai đầu. Nối một pin 6-volt vào mẫu này, với một ammeter nối tiếp. **CẢNH BÁO:** ammeter được dùng phải có khả năng đo ít nhất 5 ampe dòng điện, để nó không bị hỏng bởi dòng điện (có thể) lớn sinh ra trong tình trạng gần như ngắn mạch (near-short) này. Nếu bạn có meter thứ hai, hãy dùng nó để đo điện áp qua các điểm nối của mẫu, như trong hình minh họa, và ghi lại chỉ thị của cả hai meter.

Nếu bạn chỉ có một meter, hãy dùng nó đo dòng điện trước, ghi lại chỉ thị càng nhanh càng tốt, rồi lập tức ngắt hở mạch. Chuyển meter sang chế độ điện áp, nối nó qua các điểm nối của mẫu, rồi nối lại (re-connect) pin, nhanh chóng ghi lại chỉ thị điện áp. Bạn không nên để pin nối với mẫu lâu hơn mức cần thiết để lấy số đo của meter, vì nó sẽ bắt đầu xả nhanh do dòng điện mạch lớn, làm giảm độ chính xác đo khi meter được cấu hình lại (re-configured) và mạch được đóng lại lần nữa cho phép đo tiếp theo. Khi dùng hai meter, đây không phải là vấn đề đáng kể như vậy, vì các chỉ thị dòng điện và điện áp có thể được ghi lại *đồng thời*.

Lấy số đo điện áp chia cho số đo dòng điện. Thương số sẽ bằng điện trở của mẫu tính bằng ohm.

## 3.15 Một máy tính rất đơn giản

**LINH KIỆN VÀ VẬT LIỆU**

- Ba pin, mỗi pin có một điện áp khác nhau
- Ba resistor có giá trị bằng nhau (equal-value), mỗi cái trong khoảng từ 10 kΩ đến 47 kΩ

Khi chọn resistor, hãy đo từng cái bằng ohmmeter và chọn ba cái có giá trị gần nhau nhất. Độ chính xác rất quan trọng cho thí nghiệm này!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 10: ”Phân tích mạng DC (DC Network Analysis)”

**MỤC TIÊU HỌC TẬP**

- Một mạng resistor có thể hoạt động như một bộ lấy trung bình tín hiệu điện áp như thế nào
- Áp dụng Định lý Millman

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p139_1.png)

**HÌNH MINH HỌA**

![](images/p140_1.png)

![](images/p141_1.png)

**HƯỚNG DẪN**

Mạch thô sơ đến mức dễ đánh lừa này thực hiện chức năng *lấy trung bình* ba tín hiệu điện áp theo kiểu toán học, và vì vậy đảm nhận một vai trò tính toán chuyên biệt. Nói cách khác, nó là một máy tính chỉ làm được một phép toán: lấy trung bình ba đại lượng.

Hãy lắp mạch này như hình và đo mọi điện áp pin bằng voltmeter. Viết các con số điện áp này ra giấy và lấy trung bình của chúng (E<sub>1</sub> + E<sub>2</sub> + E<sub>3</sub>, chia cho ba). Khi đo từng điện áp pin, hãy giữ que đo đen nối vào điểm ”đất” (ground) (phía của pin được nối trực tiếp với các pin khác bằng dây jumper), và chạm que đỏ vào cực còn lại của pin. Cực tính ở đây rất quan trọng! Bạn sẽ thấy trong sơ đồ nguyên lý có một pin được nối ”ngược” so với hai pin kia, phía âm hướng ”lên”. Điện áp của pin này sẽ đọc ra một đại lượng âm khi được đo bằng một meter digital nối đúng, còn các pin khác đo ra dương.

Khi voltmeter được nối vào mạch tại điểm như trong sơ đồ nguyên lý và các hình minh họa, nó sẽ ghi nhận trung bình đại số của các điện áp của ba pin. Nếu các giá trị resistor được chọn khớp với nhau rất sát, điện áp ”ra” của mạch này cũng sẽ khớp rất sát với giá trị trung bình tính được.

Nếu tháo một pin, điện áp ra sẽ bằng điện áp trung bình của các pin còn lại. Nếu các dây jumper trước đây nối pin bị tháo vào mạch lấy trung bình được nối với nhau, mạch sẽ lấy trung bình hai điện áp còn lại cùng với 0 volt, cho ra một tín hiệu ra nhỏ hơn:

![](images/p142_1.png)

Chính sự đơn giản tuyệt đối của mạch này khiến hầu hết mọi người không muốn gọi nó là một ”máy tính,” nhưng không thể phủ nhận rằng nó thực hiện chức năng toán học lấy trung bình. Không chỉ thực hiện chức năng này, nó còn thực hiện nhanh hơn nhiều so với bất kỳ máy tính digital hiện đại nào! Máy tính digital, như máy tính cá nhân (PC) và máy tính bỏ túi bấm nút, thực hiện các phép toán theo một chuỗi các bước rời rạc. Máy tính analog thực hiện phép tính theo cách liên tục, khai thác các định luật Ohm và Kirchhoff cho một mục đích số học, ”đáp số” được tính nhanh như tốc độ điện áp lan truyền qua mạch (lý tưởng là ở tốc độ ánh sáng!).

Khi thêm vào các mạch gọi là *bộ khuếch đại* (amplifier), các tín hiệu điện áp trong mạng máy tính analog có thể được tăng cường và dùng lại (re-used) trong các mạng khác để thực hiện nhiều hàm toán học khác nhau. Những máy tính analog như vậy vượt trội trong việc thực hiện các phép toán giải tích như vi phân và tích phân số, và vì thế có thể được dùng để mô phỏng hành vi của các hệ cơ học, điện, và thậm chí cả hóa học phức tạp. Đã có thời máy tính analog là công cụ tối thượng cho nghiên cứu kỹ thuật, nhưng từ đó đến nay chúng đã phần lớn bị công nghệ máy tính digital thay thế. Máy tính digital có ưu điểm là thực hiện các phép toán với độ chính xác tốt hơn nhiều so với máy tính analog, dù tốc độ lý thuyết chậm hơn nhiều.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p143_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Voltage averager
v1 1 0
v2 0 2 dc 9
v3 3 0 dc 1.5
r1 1 4 10k
r2 2 4 10k
r3 3 4 10k
.dc v1 6 6 1
.print dc v(4,0)
.end
```

Với netlist SPICE này, ta có thể buộc một máy tính digital mô phỏng một máy tính analog, vốn lấy trung bình ba con số. Rõ ràng là ta không làm việc này cho nhiệm vụ thực tế là lấy trung bình các con số, mà là để học thêm về mạch và về mô phỏng mạch bằng máy tính!

## 3.16 Pin khoai tây

**LINH KIỆN VÀ VẬT LIỆU**

- Một củ khoai tây lớn
- Một quả chanh (tùy chọn)
- Một dải kẽm, hoặc kim loại mạ kẽm
- Một đoạn dây đồng dày

Thí nghiệm cơ bản dựa trên việc dùng một củ khoai tây, nhưng nhiều loại trái cây và rau củ đều có thể dùng làm pin!

Đối với điện cực kẽm, một chiếc đinh mạ kẽm lớn dùng tốt. Đinh có lớp kẽm dày, sần sùi được ưa chuộng hơn đinh mạ kẽm trơn nhẵn.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 11: ”Pin và hệ thống điện (Batteries and Power Systems)”

**MỤC TIÊU HỌC TẬP**

- Tầm quan trọng của hoạt động hóa học trong hoạt động của pin
- Diện tích bề mặt điện cực ảnh hưởng đến hoạt động của pin như thế nào

**HÌNH MINH HỌA**

![](images/p144_1.png)

**HƯỚNG DẪN**

Cắm cả đinh lẫn dây sâu vào củ khoai tây. Đo điện áp ra của pin khoai tây bằng voltmeter. Đấy, chẳng phải dễ sao?

Tuy nhiên, nói nghiêm túc, hãy thử nghiệm với các kim loại khác nhau, độ sâu điện cực và khoảng cách điện cực khác nhau để có được điện áp lớn nhất có thể từ củ khoai tây. Thử các loại rau củ hay trái cây khác và so sánh điện áp ra với cùng các kim loại điện cực.

Có thể khó cấp điện cho một tải bằng một viên pin ”khoai tây” duy nhất, vì vậy đừng mong thắp sáng được một bóng đèn sợi đốt hay chạy được một motor hobby hay làm điều gì tương tự. Ngay cả khi điện áp ra đủ, pin khoai tây có điện trở trong khá lớn, khiến điện áp của nó bị ”sụt” nặng ngay cả khi tải nhẹ. Tuy nhiên, với nhiều pin khoai tây nối theo cách bố trí nối tiếp, song song, hoặc nối tiếp-song song (series-parallel), có thể có được đủ điện áp và khả năng cấp dòng điện để cấp điện cho một tải nhỏ.

## 3.17 Nạp và xả capacitor

**LINH KIỆN VÀ VẬT LIỆU**

- Pin 6 volt
- Hai capacitor điện phân lớn, tối thiểu 1000 µF (Radio Shack catalog # 272-1019, 272-1032, hoặc tương đương)
- Hai resistor 1 kΩ
- Một công tắc gạt, SPST (”Single-Pole, Single-Throw” – một cực, một vị trí)

Thí nghiệm này cần capacitor có giá trị lớn (Large-value) để tạo ra hằng số thời gian đủ chậm để theo dõi được bằng voltmeter và đồng hồ bấm giờ. Xin lưu ý rằng hầu hết capacitor lớn thuộc loại ”điện phân” (electrolytic), và chúng *nhạy cực tính*! Một chân của mỗi capacitor phải được đánh dấu một ký hiệu cực tính rõ ràng. Thường thì capacitor cỡ như đã nêu có một dấu âm (-) hoặc một dãy dấu âm chỉ về phía chân âm. Các capacitor rất lớn thường được ghi cực tính (polarity-labeled) bằng một dấu dương (+) cạnh một chân. Không tuân thủ đúng cực tính gần như chắc chắn sẽ làm hỏng capacitor, ngay cả với điện áp nguồn thấp tới 6 volt. Khi capacitor điện phân hỏng, chúng thường **nổ**, phun ra hóa chất ăn mòn và tỏa mùi hôi. Xin hãy cố tránh điều này!

Tôi khuyên dùng một công tắc đèn gia dụng làm ”công tắc gạt SPST” được nêu trong danh sách linh kiện.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 13: ”Capacitor (Capacitors)”<br>*Lessons In Electric Circuits*, Tập 1, chương 16: ”Hằng số thời gian RC và L/R (RC and L/R Time Constants)”

**MỤC TIÊU HỌC TẬP**

- Quá trình nạp của capacitor
- Quá trình xả của capacitor
- Tính hằng số thời gian
- Điện dung nối tiếp và song song

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p147_1.png)

**HÌNH MINH HỌA**

![](images/p147_2.png)

![](images/p148_1.png)

**HƯỚNG DẪN**

Hãy lắp mạch ”nạp” và đo điện áp trên capacitor khi công tắc đóng. Để ý cách nó tăng chậm theo thời gian, thay vì tăng đột ngột như trường hợp với resistor. Bạn có thể ”reset” capacitor về điện áp bằng không bằng cách nối tắt hai chân của nó bằng một đoạn dây.

”Hằng số thời gian” (τ) của một mạch resistor capacitor được tính bằng cách lấy điện trở của mạch nhân với điện dung của mạch. Với một resistor 1 kΩ và một capacitor 1000 µF, hằng số thời gian sẽ là 1 giây. Đây là khoảng thời gian cần để điện áp capacitor tăng xấp xỉ 63.2% từ giá trị hiện tại đến giá trị cuối cùng: điện áp của pin.

Việc vẽ đồ thị điện áp của một capacitor đang nạp theo thời gian trên một tờ giấy kẻ ô rất có tính giáo dục, để thấy đường cong hàm mũ nghịch đảo hình thành ra sao. Tuy nhiên, để vẽ được hoạt động của mạch này, ta phải tìm cách làm chậm nó lại. Hằng số thời gian một giây (one-second) không cho nhiều thời gian để lấy số đọc voltmeter!

Ta có thể tăng hằng số thời gian của mạch này theo hai cách khác nhau: thay đổi tổng điện trở của mạch, và/hoặc thay đổi tổng điện dung của mạch. Với một cặp resistor giống hệt nhau và một cặp capacitor giống hệt nhau, hãy thử các tổ hợp nối tiếp và song song khác nhau để có được quá trình nạp chậm nhất. Đến giờ bạn hẳn đã biết nhiều resistor cần được nối thế nào để tạo thành một tổng điện trở lớn hơn, nhưng còn capacitor thì sao? Mạch này sẽ cho bạn thấy điện dung thay đổi thế nào với các cách nối capacitor nối tiếp và song song. Chỉ cần nhớ cắm (các) capacitor đúng chiều: với các đầu đánh dấu âm (-) ”gần” cực âm của pin nhất về mặt điện!

Mạch xả cung cấp cùng một kiểu điện áp capacitor biến đổi, chỉ khác là lần này điện áp nhảy lên toàn bộ điện áp pin khi công tắc đóng và giảm từ từ khi công tắc mở. Một lần nữa hãy thử nghiệm với các tổ hợp resistor và capacitor khác nhau, như mọi khi nhớ bảo đảm cực tính của capacitor là đúng.

**MÔ PHỎNG MÁY TÍNH**<br>Sơ đồ nguyên lý với số hiệu nút SPICE:

![](images/p149_1.png)

Netlist (tạo một file văn bản chứa đúng nguyên văn nội dung sau):

```
Capacitor charging circuit
v1 1 0 dc 6
r1 1 2 1k
c1 2 0 1000u ic=0
.tran 0.1 5 uic
.plot tran v(2,0)
.end
```

## 3.18 Bộ chỉ thị tốc độ biến thiên (Rate-of-change)

**LINH KIỆN VÀ VẬT LIỆU**

- Hai pin 6 volt
- Capacitor, 0.1 µF (Radio Shack catalog # 272-135)
- Resistor 1 MΩ
- Potentiometer, một vòng, 5 kΩ, đặc tính tuyến tính (linear taper) (Radio Shack catalog # 271-1714)

Giá trị potentiometer không đặc biệt quan trọng, dù về lý thuyết các loại có điện trở thấp hơn (lower-resistance) sẽ hoạt động tốt hơn cho thí nghiệm này so với các loại điện trở cao (high-resistance). Tôi đã dùng một potentiometer 10 kΩ cho mạch này với kết quả tuyệt vời.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 1, chương 13: ”Capacitor (Capacitors)”

**MỤC TIÊU HỌC TẬP**

- Cách lắp một mạch vi phân
- Có được sự hiểu biết thực nghiệm về hàm giải tích *đạo hàm* (derivative)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p150_1.png)

**HÌNH MINH HỌA**

![](images/p151_1.png)

**HƯỚNG DẪN**

Hãy đo điện áp giữa chân con trượt của potentiometer và điểm ”đất” (ground) như trong sơ đồ nguyên lý (cực âm của pin 6-volt phía dưới). Đây là điện áp vào của mạch, và bạn có thể thấy nó biến đổi liên tục giữa không và 12 volt khi núm potentiometer được xoay hết dải (full-range). Vì potentiometer ở đây được dùng làm mạch chia điện áp, hành vi này hẳn không làm bạn ngạc nhiên.

Bây giờ, hãy đo điện áp trên resistor 1 MΩ trong khi di chuyển núm potentiometer. Rất nên dùng voltmeter digital, và tôi khuyên đặt nó ở thang rất nhạy (millivolt) để có các chỉ thị mạnh nhất. Voltmeter chỉ thị gì khi potentiometer *không* bị di chuyển? Xoay potentiometer từ từ theo chiều kim đồng hồ và ghi nhận chỉ thị của voltmeter. Xoay potentiometer từ từ ngược chiều kim đồng hồ (counter-clockwise) và ghi nhận chỉ thị của voltmeter. Bạn thấy khác biệt gì giữa hai chiều di chuyển núm potentiometer?

Hãy thử di chuyển potentiometer sao cho voltmeter cho một chỉ thị nhỏ, ổn định. Kiểu di chuyển potentiometer nào cho điện áp *ổn định nhất* trên resistor 1 MΩ?

Trong giải tích, một hàm biểu diễn tốc độ biến thiên của một biến so với một biến khác được gọi là *đạo hàm* (derivative). Mạch đơn giản này minh họa khái niệm đạo hàm bằng cách tạo ra một điện áp ra tỷ lệ với *tốc độ biến thiên theo thời gian* của điện áp vào. Vì mạch này thực hiện hàm giải tích lấy vi phân theo thời gian (cho ra đạo hàm theo thời gian (time-derivative) của một tín hiệu vào), nó được gọi là mạch *vi phân* (differentiator).

Giống như mạch *lấy trung bình* trình bày trước đây trong chương này, mạch vi phân là một loại máy tính analog. Lấy vi phân là một hàm toán học phức tạp hơn nhiều so với lấy trung bình, nhất là khi thực hiện trên máy tính digital, vì vậy mạch này là một minh chứng tuyệt vời cho sự tinh tế của mạch analog trong việc thực hiện các phép tính toán học.

Có thể lắp các mạch vi phân chính xác hơn bằng cách kết hợp các mạng resistor-capacitor với các mạch *khuếch đại* điện tử. Để biết thêm chi tiết về mạch tính toán, hãy xem chương ”Mạch tích hợp analog” (”Analog Integrated Circuits”) trong tập Thí nghiệm này.
