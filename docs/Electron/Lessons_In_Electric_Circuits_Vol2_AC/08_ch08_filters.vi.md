# Chương 8: BỘ LỌC (FILTERS)

## 8.1 Bộ lọc là gì?

Đôi khi ta muốn có những mạch có khả năng lọc có chọn lọc một tần số hay một dải tần số ra khỏi một hỗn hợp các tần số khác nhau trong mạch. Một mạch được thiết kế để thực hiện việc chọn tần số này được gọi là *filter circuit* (mạch lọc), hay đơn giản là *filter* (bộ lọc). Một nhu cầu phổ biến đối với mạch lọc là trong các hệ thống stereo hiệu năng cao (high-performance), nơi một số dải tần số âm thanh cần được khuếch đại hoặc triệt bớt để có chất lượng âm thanh và hiệu suất power tốt nhất. Có thể bạn đã quen với *equalizers* (bộ chỉnh âm), cho phép chỉnh biên độ của nhiều dải tần số cho phù hợp với sở thích của người nghe và tính chất âm học của khu vực nghe. Có thể bạn cũng đã quen với *crossover networks* (mạng phân tần), chặn một số dải tần số không cho tới loa. Một loa tweeter (loa tần số cao (high-frequency)) tái tạo kém hiệu quả các tín hiệu tần số thấp (low-frequency) như tiếng trống, nên một mạch crossover được nối giữa tweeter và các cực đầu ra của dàn stereo để chặn tín hiệu tần số thấp (low-frequency), chỉ cho tín hiệu tần số cao (high-frequency) qua tới các cực nối của loa. Điều này mang lại hiệu suất hệ thống âm thanh tốt hơn và do đó hiệu năng tốt hơn. Cả equalizer lẫn crossover network đều là ví dụ về bộ lọc, được thiết kế để lọc một số tần số nhất định.

Một ứng dụng thực tế khác của mạch lọc là “điều hoà” (conditioning) các dạng sóng điện áp không sin (non-sinusoidal) trong mạch power. Một số thiết bị điện tử nhạy cảm với sự có mặt của hài trong điện áp nguồn power, nên cần điều hoà power để hoạt động đúng. Nếu một điện áp sóng sin (sine-wave) bị méo hoạt động như một chuỗi các dạng sóng hài cộng vào tần số cơ bản, thì có thể chế tạo một mạch lọc chỉ cho tần số dạng sóng cơ bản đi qua, chặn mọi hài (tần số cao hơn (higher-frequency)).

Ta sẽ học thiết kế vài mạch lọc cơ bản trong bài này. Để giảm gánh nặng toán học cho người đọc, tôi sẽ dùng nhiều SPICE làm công cụ phân tích, hiển thị Bode plot (biên độ theo tần số) cho các loại bộ lọc khác nhau. Tuy nhiên, hãy nhớ rằng các mạch này có thể được phân tích tại nhiều điểm tần số bằng cách lặp lại phân tích nối tiếp-song song (series-parallel), giống như ví dụ trước với hai nguồn (60 và 90 Hz), nếu người học sẵn lòng bỏ nhiều thời gian làm đi làm lại (re-working) các phép tính mạch cho từng tần số.

- **ÔN TẬP:**
- *Filter* (bộ lọc) là một mạch AC tách một số tần số khỏi các tần số khác trong tín hiệu nhiều tần số (mixed-frequency).
- *Equalizers* (bộ chỉnh âm) và *crossover networks* (mạng phân tần) âm thanh là hai ứng dụng nổi tiếng (well-known) của mạch lọc.
- *Bode plot* (đồ thị Bode) là một đồ thị vẽ biên độ hoặc pha của dạng sóng trên một trục và tần số trên trục kia.

## 8.2 Bộ lọc thông thấp (Low-pass)

Theo định nghĩa, bộ lọc thông thấp (low-pass) là một mạch cho tín hiệu tần số thấp (low-frequency) đi qua dễ dàng và cho tín hiệu tần số cao (high-frequency) đi qua khó khăn. Có hai loại mạch cơ bản có khả năng đạt mục tiêu này, và nhiều biến thể của mỗi loại: bộ lọc thông thấp (low-pass) điện cảm ở Hình 8.1 và bộ lọc thông thấp (low-pass) điện dung ở Hình 8.3

![](images/p201_1.png)

Hình 8.1: Bộ lọc thông thấp (low-pass) điện cảm

Trở kháng của inductor tăng khi tần số tăng. Trở kháng cao nối tiếp này có xu hướng chặn tín hiệu tần số cao (high-frequency) không cho tới load. Điều này có thể được minh hoạ bằng một phân tích SPICE: (Hình 8.2)

```
inductive lowpass filter
v1 1 0 ac 1 sin
l1 1 2 3
rload 2 0 1k
.ac lin 20 1 200
.plot ac v(2)
.end
```

![](images/p202_1.png)

Hình 8.2: Đáp ứng của bộ lọc thông thấp (low-pass) điện cảm giảm dần khi tần số tăng.

![](images/p202_2.png)

Hình 8.3: Bộ lọc thông thấp (low-pass) điện dung.

Trở kháng của capacitor giảm khi tần số tăng. Trở kháng thấp song song với điện trở load này có xu hướng làm ngắn mạch các tín hiệu tần số cao (high-frequency), làm phần lớn điện áp sụt trên resistor nối tiếp R<sub>1</sub>. (Hình 8.4)

```
capacitive lowpass filter
v1 1 0 ac 1 sin
r1 1 2 500
c1 2 0 7u
rload 2 0 1k
.ac lin 20 30 150
.plot ac v(2)
.end
```

![](images/p203_1.png)

Hình 8.4: Đáp ứng của bộ lọc thông thấp (low-pass) điện dung giảm dần khi tần số tăng.

Bộ lọc thông thấp (low-pass) điện cảm là đỉnh cao của sự đơn giản, chỉ có một linh kiện tạo nên bộ lọc. Phiên bản điện dung của bộ lọc này cũng không phức tạp hơn bao nhiêu, chỉ cần một resistor và một capacitor để hoạt động. Tuy nhiên, dù phức tạp hơn, các thiết kế bộ lọc điện dung nhìn chung được ưa chuộng hơn bộ lọc điện cảm, vì capacitor thường là linh kiện điện kháng “thuần” hơn inductor và do đó hoạt động dễ dự đoán hơn. “Thuần” ở đây có nghĩa là capacitor thể hiện ít hiệu ứng điện trở hơn inductor, khiến chúng gần như 100% điện kháng. Ngược lại, inductor thường thể hiện hiệu ứng tiêu tán (giống resistor (resistor-like)) đáng kể, cả ở chiều dài dây lớn dùng để chế tạo chúng lẫn ở tổn hao từ của vật liệu lõi. Capacitor cũng ít tham gia vào các hiệu ứng “ghép” với các linh kiện khác (tạo ra và/hoặc nhận nhiễu từ các linh kiện khác qua điện trường hoặc từ trường tương hỗ) hơn inductor, và rẻ hơn.

Tuy nhiên, bộ lọc thông thấp (low-pass) điện cảm thường được ưa chuộng trong các nguồn power AC-DC để lọc bỏ dạng sóng “gợn” (ripple) AC sinh ra khi AC được chuyển đổi (chỉnh lưu) thành DC, chỉ cho thành phần DC thuần đi qua. Lý do chính là yêu cầu điện trở bộ lọc thấp ở đầu ra của một nguồn power như vậy. Bộ lọc thông thấp (low-pass) điện dung cần thêm một điện trở nối tiếp với nguồn, còn bộ lọc thông thấp (low-pass) điện cảm thì không. Khi thiết kế một mạch dòng điện lớn (high-current) như nguồn power DC, nơi điện trở nối tiếp thêm vào là không mong muốn, bộ lọc thông thấp (low-pass) điện cảm là lựa chọn thiết kế tốt hơn. Mặt khác, nếu trọng lượng nhẹ và kích thước nhỏ gọn được ưu tiên hơn điện trở nội của nguồn thấp trong thiết kế nguồn power, bộ lọc thông thấp (low-pass) điện dung có thể hợp lý hơn.

Mọi bộ lọc thông thấp (low-pass) đều được định mức ở một *cutoff frequency* (tần số cắt) nhất định. Tức là tần số mà trên đó điện áp đầu ra giảm xuống dưới 70.7% điện áp đầu vào. Tỷ lệ cắt 70.7 này thực ra không tuỳ ý, dù thoạt nhìn có vẻ như vậy. Trong một bộ lọc thông thấp (low-pass) điện dung/điện trở đơn giản, đó là tần số mà tại đó dung kháng tính bằng ohm bằng điện trở tính bằng ohm. Trong một bộ lọc thông thấp (low-pass) điện dung đơn giản (một resistor, một capacitor), tần số cắt được cho bởi:

![](images/p204_1.png)

Thay giá trị R và C từ mô phỏng SPICE vừa rồi vào công thức này, ta có tần số cắt 45.473 Hz. Tuy nhiên, khi xem đồ thị do mô phỏng SPICE tạo ra, ta thấy điện áp load thấp hơn nhiều so với 70.7% điện áp nguồn (1 volt) ngay cả ở tần số thấp tới 30 Hz, dưới điểm cắt tính toán. Có gì sai? Vấn đề ở đây là điện trở load 1 kΩ ảnh hưởng tới đáp ứng tần số của bộ lọc, kéo lệch nó xuống so với giá trị mà công thức cho ta biết. Khi không có điện trở load đó, SPICE tạo ra một Bode plot có các con số hợp lý hơn: (Hình 8.5)

```
capacitive lowpass filter
v1 1 0 ac 1 sin
r1 1 2 500
c1 2 0 7u
* note: no load resistor!
.ac lin 20 40 50
.plot ac v(2)
.end
```

f<sub>cutoff</sub> = 1/(2πRC) = 1/(2π(500 Ω)(7 µF)) = 45.473 Hz

Khi làm việc với mạch lọc, luôn cần lưu ý rằng đáp ứng của bộ lọc phụ thuộc vào giá trị linh kiện của bộ lọc *và* trở kháng của load. Nếu một phương trình tần số cắt không tính tới trở kháng load, nó giả định không có load và sẽ không cho kết quả chính xác đối với một bộ lọc thực tế (real-life) đang dẫn power tới một load.

Một ứng dụng thường gặp của nguyên lý bộ lọc thông thấp (low-pass) điện dung là trong thiết kế các mạch có linh kiện hoặc phần mạch nhạy cảm với “nhiễu” điện. Như đã nói ở đầu chương trước, đôi khi tín hiệu AC có thể “ghép” từ mạch này sang mạch khác qua điện dung (C<sub>stray</sub>) và/hoặc hỗ cảm (M<sub>stray</sub>) giữa hai bộ conductor. Một ví dụ điển hình là tín hiệu AC không mong muốn (“nhiễu”) in lên các đường power DC cấp cho

![](images/p205_1.png)

Hình 8.5: Với bộ lọc thông thấp (low-pass) điện dung có R = 500 Ω và C = 7 µF, đầu ra phải bằng 70.7% tại 45.473 Hz.

các mạch nhạy cảm: (Hình 8.6)

![](images/p205_2.png)

Hình 8.6: Nhiễu được ghép vào power DC “sạch” qua điện dung ký sinh và hỗ cảm.

Meter-oscilloscope (oscilloscope-meter) bên trái cho thấy power “sạch” từ nguồn điện áp DC. Tuy nhiên, sau khi ghép với nguồn nhiễu AC qua hỗ cảm ký sinh và điện dung ký sinh, điện áp đo được tại các cực của load giờ là một hỗn hợp AC và DC, phần AC là không mong muốn. Bình thường, ta sẽ chờ đợi E<sub>load</sub> giống hệt E<sub>source</sub>, vì các conductor liền mạch nối chúng lẽ ra phải làm hai bộ điểm này là chung về điện. Tuy nhiên, trở kháng của conductor power cho phép hai điện áp khác nhau, nghĩa là độ lớn nhiễu có thể khác nhau tại các điểm khác nhau trong hệ thống DC.

Nếu muốn ngăn “nhiễu” như vậy tới load DC, tất cả những gì cần làm là nối một bộ lọc thông thấp (low-pass) gần load để chặn mọi tín hiệu bị ghép. Ở dạng đơn giản nhất, đây chẳng là gì khác ngoài một capacitor nối trực tiếp qua các cực power của load, capacitor hoạt động như một trở kháng rất thấp đối với mọi nhiễu AC, và làm ngắn mạch nó. Một capacitor như vậy được gọi là *decoupling capacitor* (capacitor tách ghép): (Hình 8.7)

![](images/p206_1.png)

Hình 8.7: Decoupling capacitor đặt ở load lọc nhiễu khỏi nguồn power DC.

Liếc qua một bảng mạch in (printed-circuit board, PCB) dày đặc linh kiện thường sẽ thấy các decoupling capacitor rải khắp nơi, thường đặt càng gần các load DC nhạy cảm càng tốt. Kích thước capacitor thường là 0.1 µF hoặc hơn, lượng điện dung tối thiểu cần để tạo ra trở kháng đủ thấp để làm ngắn mạch mọi nhiễu. Điện dung lớn hơn sẽ lọc nhiễu tốt hơn, nhưng kích thước và chi phí giới hạn decoupling capacitor ở các giá trị khiêm tốn.

- **ÔN TẬP:**
- Bộ lọc thông thấp (low-pass) cho tín hiệu tần số thấp (low-frequency) đi qua dễ dàng từ nguồn tới load, và cho tín hiệu tần số cao (high-frequency) đi qua khó khăn.
- Bộ lọc thông thấp (low-pass) điện cảm chèn một inductor nối tiếp với load; bộ lọc thông thấp (low-pass) điện dung chèn một resistor nối tiếp và một capacitor song song với load. Thiết kế bộ lọc thứ nhất cố “chặn” tín hiệu tần số không mong muốn còn thiết kế thứ hai cố làm ngắn mạch nó.
- *Cutoff frequency* (tần số cắt) của bộ lọc thông thấp (low-pass) là tần số mà tại đó điện áp đầu ra (load) bằng 70.7% điện áp đầu vào (nguồn). Trên tần số cắt, điện áp đầu ra thấp hơn 70.7% đầu vào, và ngược lại.

## 8.3 Bộ lọc thông cao (High-pass)

Nhiệm vụ của bộ lọc thông cao (high-pass) hoàn toàn ngược với bộ lọc thông thấp (low-pass): cho tín hiệu tần số cao (high-frequency) đi qua dễ dàng và cho tín hiệu tần số thấp (low-frequency) đi qua khó khăn. Như có thể đoán, các phiên bản điện cảm (Hình 8.10) và điện dung (Hình 8.8) của bộ lọc thông cao (high-pass) hoàn toàn ngược với các thiết kế bộ lọc thông thấp (low-pass) tương ứng:

![](images/p207_1.png)

Hình 8.8: Bộ lọc thông cao (high-pass) điện dung.

Trở kháng của capacitor (Hình 8.8) tăng khi tần số giảm. (Hình 8.9) Trở kháng cao nối tiếp này có xu hướng chặn tín hiệu tần số thấp (low-frequency) không cho tới load.

```
capacitive highpass filter
v1 1 0 ac 1 sin
c1 1 2 0.5u
rload 2 0 1k
.ac lin 20 1 200
.plot ac v(2)
.end
```

Trở kháng của inductor (Hình 8.10) giảm khi tần số giảm. (Hình 8.11) Trở kháng thấp song song này có xu hướng làm ngắn mạch tín hiệu tần số thấp (low-frequency), không cho chúng tới resistor load. Hệ quả là phần lớn điện áp sụt trên resistor nối tiếp R<sub>1</sub>.

Lần này, thiết kế điện dung là đơn giản nhất, chỉ cần một linh kiện ngoài load. Và một lần nữa, tính thuần điện kháng của capacitor so với inductor làm chúng được ưa dùng trong thiết kế bộ lọc, nhất là với bộ lọc thông cao (high-pass), nơi tần số cao thường làm inductor hoạt động bất thường do hiệu ứng bề mặt và tổn hao lõi điện từ.

Cũng như bộ lọc thông thấp (low-pass), bộ lọc thông cao (high-pass) có một *cutoff frequency* (tần số cắt) định mức, mà trên đó điện áp đầu ra tăng lên trên 70.7% điện áp đầu vào. Cũng như trong trường hợp mạch lọc

![](images/p208_1.png)

Hình 8.9: Đáp ứng của bộ lọc thông cao (high-pass) điện dung tăng theo tần số.

![](images/p208_2.png)

Hình 8.10: Bộ lọc thông cao (high-pass) điện cảm.

```
inductive highpass filter
v1 1 0 ac 1 sin
r1 1 2 200
l1 2 0 100m
rload 2 0 1k
.ac lin 20 1 200
.plot ac v(2)
.end
```

![](images/p209_1.png)

Hình 8.11: Đáp ứng của bộ lọc thông cao (high-pass) điện cảm tăng theo tần số.

thông thấp (low-pass) điện dung, tần số cắt của bộ lọc thông cao (high-pass) điện dung có thể được tìm bằng cùng công thức:

![](images/p209_2.png)

Trong mạch ví dụ, không có điện trở nào ngoài resistor load, nên đó là giá trị R trong công thức.

Lấy hệ thống stereo làm ví dụ thực tế, một capacitor nối nối tiếp với loa tweeter (âm cao) sẽ đóng vai trò bộ lọc thông cao (high-pass), tạo trở kháng cao đối với tín hiệu bass tần số thấp (low-frequency), nhờ đó ngăn power đó bị lãng phí cho một loa tái tạo kém hiệu quả những âm thanh như vậy. Tương tự, một inductor nối nối tiếp với loa woofer (âm trầm) sẽ đóng vai trò bộ lọc thông thấp (low-pass) cho các tần số thấp mà loa đó được thiết kế để tái tạo. Trong mạch ví dụ đơn giản này, loa midrange (âm trung) chịu toàn bộ phổ tần số từ đầu ra của dàn stereo. Đôi khi người ta dùng những mạng lọc phức tạp hơn, nhưng điều này đủ cho bạn ý niệm chung. Cũng hãy nhớ rằng tôi chỉ cho bạn thấy một kênh (trái hoặc phải) của hệ thống stereo này. Một dàn stereo thực sẽ có sáu loa: 2 woofer, 2 midrange và 2 tweeter.

Để có hiệu năng còn tốt hơn, ta có thể muốn có một kiểu mạch lọc nào đó có khả năng cho các tần số nằm giữa thấp (bass) và cao (treble) đi qua tới loa midrange, sao cho không có chút power tín hiệu tần số thấp hay cao (low- or high-frequency) nào bị lãng phí cho một loa không có khả năng tái tạo hiệu quả những âm thanh đó. Thứ ta đang tìm được gọi là bộ lọc *thông dải (band-pass)*, chủ đề của mục tiếp theo.

- **ÔN TẬP:**

![](images/p210_1.png)

Hình 8.12: Bộ lọc thông cao (High-pass) dẫn tần số cao tới tweeter, còn bộ lọc thông thấp (low-pass) dẫn tần số thấp tới woofer.

- Bộ lọc thông cao (high-pass) cho tín hiệu tần số cao (high-frequency) đi qua dễ dàng từ nguồn tới load, và cho tín hiệu tần số thấp (low-frequency) đi qua khó khăn.
- Bộ lọc thông cao (high-pass) điện dung chèn một capacitor nối tiếp với load; bộ lọc thông cao (high-pass) điện cảm chèn một resistor nối tiếp và một inductor song song với load. Thiết kế bộ lọc thứ nhất cố “chặn” tín hiệu tần số không mong muốn còn thiết kế thứ hai cố làm ngắn mạch nó.
- *Cutoff frequency* (tần số cắt) của bộ lọc thông cao (high-pass) là tần số mà tại đó điện áp đầu ra (load) bằng 70.7% điện áp đầu vào (nguồn). Trên tần số cắt, điện áp đầu ra lớn hơn 70.7% đầu vào, và ngược lại.

## 8.4 Bộ lọc thông dải (Band-pass)

Có những ứng dụng cần lọc một băng, hay một khoảng, tần số cụ thể ra khỏi một dải tín hiệu trộn lẫn rộng hơn. Mạch lọc có thể được thiết kế để thực hiện nhiệm vụ này bằng cách kết hợp tính chất thông thấp (low-pass) và thông cao (high-pass) vào một bộ lọc duy nhất. Kết quả được gọi là bộ lọc *thông dải (band-pass)*. Việc tạo một bộ lọc thông dải từ một bộ lọc thông thấp (low-pass) và một bộ lọc thông cao (high-pass) có thể được minh hoạ bằng sơ đồ khối: (Hình 8.14)

Thứ hình thành từ tổ hợp nối tiếp của hai mạch lọc này là một mạch chỉ cho qua những tần số không quá cao cũng không quá thấp. Dùng linh kiện thực, đây là sơ đồ điển hình có thể trông như thế nào, Hình 8.14. Đáp ứng của bộ lọc thông dải (band-pass) được cho trong (Hình 8.15)

Bộ lọc thông dải (Band-pass) cũng có thể được chế tạo bằng inductor, nhưng như đã nói trước đây, “tính thuần” điện kháng của capacitor mang lại cho chúng một lợi thế về thiết kế. Nếu ta thiết kế một bộ lọc thông dải

![](images/p211_1.png)

Hình 8.13: Sơ đồ khối mức hệ thống của một bộ lọc thông dải (band-pass).

![](images/p211_2.png)

Hình 8.14: Bộ lọc thông dải (band-pass) điện dung.

```
capacitive bandpass filter
v1 1 0 ac 1 sin
r1 1 2 200
c1 2 0 2.5u
c2 2 3 1u
rload 3 0 1k
.ac lin 20 100 500
.plot ac v(3)
.end
```

![](images/p212_1.png)

Hình 8.15: Đáp ứng của bộ lọc thông dải điện dung đạt đỉnh trong một dải tần số hẹp.

dùng inductor, nó có thể trông đại loại như Hình 8.16.

![](images/p212_2.png)

Hình 8.16: Bộ lọc thông dải (band-pass) điện cảm.

Việc phần thông cao (high-pass) đứng “trước” phần thông thấp (low-pass) trong thiết kế này không tạo ra khác biệt gì trong hoạt động tổng thể của nó. Nó vẫn sẽ lọc bỏ mọi tần số quá cao hoặc quá thấp.

Dù ý tưởng chung kết hợp bộ lọc thông thấp (low-pass) và thông cao (high-pass) với nhau để tạo bộ lọc thông dải là đúng đắn, nó không phải không có những hạn chế nhất định. Vì loại bộ lọc thông dải (band-pass) này hoạt động dựa vào từng phần để *chặn* các tần số không mong muốn, có thể khó thiết kế một bộ lọc như vậy để tín hiệu trong dải tần số mong muốn đi qua mà không bị cản trở. Cả phần thông thấp (low-pass) lẫn thông cao (high-pass) sẽ luôn chặn tín hiệu ở một mức độ nào đó, và nỗ lực kết hợp của chúng cùng lắm cũng cho ra một tín hiệu bị suy giảm (biên độ giảm), ngay cả ở đỉnh của dải tần số “dải thông” (pass-band). Hãy để ý đỉnh đường cong trong phân tích SPICE trước: điện áp load của bộ lọc này không bao giờ vượt quá 0.59 volt, dù điện áp nguồn là trọn một volt. Sự suy giảm tín hiệu này càng rõ rệt nếu bộ lọc được thiết kế chọn lọc hơn (đường cong dốc hơn, dải tần số cho qua hẹp hơn).

Có những phương pháp khác để đạt được hoạt động thông dải (band-pass) mà không phải hy sinh cường độ tín hiệu trong dải thông (pass-band). Ta sẽ thảo luận các phương pháp đó ở phần sau của chương này.

- **ÔN TẬP:**
- Bộ lọc *thông dải (band-pass)* hoạt động để sàng lọc bỏ các tần số quá thấp hoặc quá cao, chỉ cho các tần số trong một dải nhất định đi qua dễ dàng.
- Bộ lọc thông dải (Band-pass) có thể được tạo bằng cách nối thêm một bộ lọc thông thấp (low-pass) vào đầu ra của một bộ lọc thông cao (high-pass), hoặc ngược lại.
- “Attenuate” (suy giảm) có nghĩa là giảm hoặc làm nhỏ đi về biên độ. Khi bạn vặn nhỏ núm âm lượng trên dàn stereo, bạn đang “làm suy giảm” tín hiệu được gửi tới loa.

## 8.5 Bộ lọc chặn dải (Band-stop)

Còn được gọi là bộ lọc *loại dải (band-elimination)*, *triệt dải (band-reject)*, hay *notch* (bộ lọc khấc), loại bộ lọc này cho qua mọi tần số ở trên và dưới một dải cụ thể do giá trị linh kiện đặt ra. Chẳng có gì ngạc nhiên, nó có thể được tạo từ một bộ lọc thông thấp (low-pass) và một bộ lọc thông cao (high-pass), giống như thiết kế thông dải (band-pass), chỉ khác là lần này ta nối hai phần lọc song song với nhau thay vì nối tiếp. (Hình 8.17)

![](images/p213_1.png)

Hình 8.17: Sơ đồ khối mức hệ thống của một bộ lọc chặn dải (band-stop).

Được chế tạo bằng hai phần lọc điện dung, nó trông đại loại như (Hình 8.18). Phần lọc thông thấp (low-pass) gồm R<sub>1</sub>, R<sub>2</sub> và C<sub>1</sub> theo cấu hình “T”. Phần lọc thông cao (high-pass) cũng gồm C<sub>2</sub>, C<sub>3</sub> và R<sub>3</sub> theo cấu hình “T”. Gộp lại, cách sắp xếp này thường được biết với tên bộ lọc “T kép (Twin-T)”, cho đáp ứng sắc nét khi các giá trị linh kiện được chọn theo các tỷ lệ sau:

![](images/p214_1.png)

Hình 8.18: Bộ lọc chặn dải (band-stop) “T kép (Twin-T)”.

![](images/p214_2.png)

Với các tỷ lệ linh kiện này, tần số triệt cực đại (“tần số notch”) có thể được tính như sau:

![](images/p214_3.png)

Khả năng chặn dải (band-stopping) ấn tượng của bộ lọc này được minh hoạ bằng phân tích SPICE sau: (Hình 8.19)

```
twin-t bandstop filter
v1 1 0 ac 1 sin
r1 1 2 200
c1 2 0 2u
r2 2 3 200
c2 1 4 1u
r3 4 0 100
c3 4 3 1u
rload 3 0 1k
.ac lin 20 200 1.5k
.plot ac v(3)
.end
```

- **ÔN TẬP:**
- Bộ lọc *chặn dải (band-stop)* hoạt động để sàng lọc bỏ các tần số nằm trong một dải nhất định, chỉ cho các tần số nằm ngoài dải đó đi qua dễ dàng. Còn được gọi là bộ lọc *loại dải (band-elimination)*, *triệt dải (band-reject)*, hay *notch*.

![](images/p215_1.png)

Hình 8.19: Đáp ứng của bộ lọc chặn dải (band-stop) “T kép (twin-T)”.

- Bộ lọc chặn dải (Band-stop) có thể được tạo bằng cách đặt một bộ lọc thông thấp (low-pass) song song với một bộ lọc thông cao (high-pass). Thông thường, cả phần lọc thông thấp (low-pass) lẫn thông cao (high-pass) đều theo cấu hình “T”, nên tổ hợp chặn dải (band-stop) mang tên “T kép (Twin-T)”.
- Tần số suy giảm cực đại được gọi là tần số *notch* (tần số khấc).

## 8.6 Bộ lọc cộng hưởng

Cho tới giờ, các thiết kế bộ lọc ta tập trung vào đều dùng *hoặc* capacitor *hoặc* inductor, nhưng không bao giờ cả hai cùng lúc. Giờ ta hẳn đã biết rằng tổ hợp L và C sẽ có xu hướng cộng hưởng, và tính chất này có thể được tận dụng khi thiết kế các mạch lọc thông dải (band-pass) và chặn dải (band-stop).

Mạch LC nối tiếp cho trở kháng cực tiểu khi cộng hưởng, còn mạch LC song song (“tank”) cho trở kháng cực đại tại tần số cộng hưởng của chúng. Biết điều này, ta có hai chiến lược cơ bản để thiết kế bộ lọc thông dải (band-pass) hoặc chặn dải (band-stop).

Với bộ lọc thông dải (band-pass), hai chiến lược cộng hưởng cơ bản là: LC nối tiếp để cho tín hiệu qua (Hình 8.20), hoặc LC song song (Hình 8.22) để làm ngắn mạch tín hiệu. Hai phương án sẽ được đối chiếu và mô phỏng ở đây:

Các linh kiện LC nối tiếp cho tín hiệu qua khi cộng hưởng, và chặn tín hiệu ở mọi tần số khác không cho tới load. (Hình 8.21)

Vài điểm cần lưu ý: hãy xem gần như không có sự suy giảm tín hiệu nào trong “dải thông” (pass band) (dải tần số gần đỉnh điện áp load), không giống các bộ lọc thông dải (band-pass) chỉ làm từ capacitor hoặc inductor. Ngoài ra, vì bộ lọc này hoạt động theo nguyên lý cộng hưởng LC nối tiếp,

![](images/p216_1.png)

Hình 8.20: Bộ lọc thông dải (band-pass) LC cộng hưởng nối tiếp.

```
series resonant bandpass filter
v1 1 0 ac 1 sin
l1 1 2 1
c1 2 3 1u
rload 3 0 1k
.ac lin 20 50 250
.plot ac v(3)
.end
```

![](images/p216_2.png)

Hình 8.21: Bộ lọc thông dải (band-pass) cộng hưởng nối tiếp: điện áp đạt đỉnh tại tần số cộng hưởng 159.15 Hz.

vốn có tần số cộng hưởng không bị điện trở trong mạch ảnh hưởng, giá trị của resistor load sẽ không làm lệch tần số đỉnh. Tuy nhiên, các giá trị khác nhau của resistor load *sẽ* làm thay đổi “độ dốc” của Bode plot (“độ chọn lọc” của bộ lọc).

Kiểu cơ bản còn lại của bộ lọc thông dải (band-pass) cộng hưởng dùng một tank circuit (tổ hợp LC song song) để làm ngắn mạch các tín hiệu có tần số quá cao hoặc quá thấp không cho tới load: (Hình 8.22)

![](images/p217_1.png)

Hình 8.22: Bộ lọc thông dải (band-pass) cộng hưởng song song.

Tank circuit sẽ có trở kháng rất lớn khi cộng hưởng, cho tín hiệu tới load với độ suy giảm tối thiểu. Tuy nhiên, dưới hoặc trên tần số cộng hưởng, tank circuit sẽ có trở kháng thấp, làm ngắn mạch tín hiệu và làm phần lớn tín hiệu sụt trên resistor nối tiếp R<sub>1</sub>. (Hình 8.23)

```
parallel resonant bandpass filter
v1 1 0 ac 1 sin
r1 1 2 500
l1 2 0 100m
c1 2 0 10u
rload 2 0 1k
.ac lin 20 50 250
.plot ac v(2)
.end
```

Cũng như các thiết kế bộ lọc thông thấp (low-pass) và thông cao (high-pass) dựa vào một điện trở nối tiếp và một linh kiện “làm ngắn mạch” song song để làm suy giảm các tần số không mong muốn, mạch cộng hưởng này không bao giờ có thể cấp trọn điện áp đầu vào (nguồn) cho load. Điện trở nối tiếp đó sẽ luôn làm sụt một lượng điện áp nào đó, miễn là có một điện trở load nối ở đầu ra của bộ lọc.

Cần lưu ý rằng dạng mạch lọc thông dải (band-pass) này rất phổ biến trong mạch dò đài vô tuyến analog, để chọn một tần số vô tuyến cụ thể từ vô số tần số có từ antenna. Trong hầu hết các mạch tuner vô tuyến analog, núm xoay chọn đài làm dịch chuyển một capacitor biến đổi trong một tank circuit.

Capacitor biến đổi và inductor lõi không khí (air-core) trong bức ảnh một máy thu thanh đơn giản ở Hình 8.24 là các phần tử chính của bộ lọc tank circuit dùng để phân biệt tín hiệu của đài phát thanh này với đài khác.

![](images/p218_1.png)

Hình 8.23: Bộ lọc cộng hưởng song song: điện áp đạt đỉnh tại tần số cộng hưởng 159.15 Hz.

![](images/p218_2.png)

Hình 8.24: Capacitor biến đổi điều chỉnh tank circuit của máy thu vô tuyến để chọn một trong nhiều đài phát sóng.

Cũng như ta có thể dùng mạch cộng hưởng LC nối tiếp và song song để chỉ cho qua những tần số trong một dải nhất định, ta cũng có thể dùng chúng để chặn các tần số trong một dải nhất định, tạo ra một bộ lọc chặn dải (band-stop). Một lần nữa, ta có hai chiến lược chính để làm việc này, dùng cộng hưởng nối tiếp hoặc song song. Trước hết, ta sẽ xem loại nối tiếp: (Hình 8.25)

![](images/p219_1.png)

Hình 8.25: Bộ lọc chặn dải (band-stop) cộng hưởng nối tiếp.

Khi tổ hợp LC nối tiếp đạt cộng hưởng, trở kháng rất thấp của nó làm ngắn mạch tín hiệu, làm tín hiệu sụt trên resistor R<sub>1</sub> và ngăn nó đi tiếp tới load. (Hình 8.26)

```
series resonant bandstop filter
v1 1 0 ac 1 sin
r1 1 2 500
l1 2 3 100m
c1 3 0 10u
rload 2 0 1k
.ac lin 20 70 230
.plot ac v(2)
.end
```

Tiếp theo, ta sẽ khảo sát bộ lọc chặn dải (band-stop) cộng hưởng song song: (Hình 8.27) Các linh kiện LC song song tạo trở kháng cao tại tần số cộng hưởng, nhờ đó chặn tín hiệu không cho tới load ở tần số đó. Ngược lại, nó cho tín hiệu tới load ở mọi tần số khác. (Hình 8.28)

```
parallel resonant bandstop filter
v1 1 0 ac 1 sin
l1 1 2 100m
c1 1 2 10u
rload 2 0 1k
.ac lin 20 100 200
.plot ac v(2)
.end
```

![](images/p220_1.png)

Hình 8.26: Bộ lọc chặn dải (band-stop) cộng hưởng nối tiếp: tần số notch = tần số cộng hưởng LC (159.15 Hz).

![](images/p220_2.png)

Hình 8.27: Bộ lọc chặn dải (band-stop) cộng hưởng song song.

![](images/p221_1.png)

Hình 8.28: Bộ lọc chặn dải (band-stop) cộng hưởng song song: tần số notch = tần số cộng hưởng LC (159.15 Hz).

Một lần nữa, hãy để ý việc không có resistor nối tiếp làm cho mọi tín hiệu mong muốn (được cho qua) bị suy giảm tối thiểu. Còn biên độ tại tần số notch thì rất thấp. Nói cách khác, đây là một bộ lọc rất “chọn lọc”.

Trong tất cả các thiết kế bộ lọc cộng hưởng này, độ chọn lọc phụ thuộc rất nhiều vào “tính thuần” của điện cảm và điện dung được dùng. Nếu có bất kỳ điện trở ký sinh nào (đặc biệt dễ có trong inductor), điều này sẽ làm giảm khả năng phân biệt tần số tinh tế của bộ lọc, đồng thời gây ra các hiệu ứng phản cộng hưởng làm lệch tần số đỉnh/notch.

Tới đây cần một lời cảnh báo cho những ai thiết kế bộ lọc thông thấp (low-pass) và thông cao (high-pass). Sau khi đánh giá các thiết kế bộ lọc thông thấp (low-pass) và thông cao (high-pass) RC và LR tiêu chuẩn, người học có thể nghĩ rằng một thiết kế bộ lọc thông thấp (low-pass) hay thông cao (high-pass) tốt hơn, hiệu quả hơn có thể đạt được bằng cách kết hợp các phần tử điện dung và điện cảm với nhau như Hình 8.29.

Các inductor sẽ chặn mọi tần số cao, còn capacitor cũng sẽ làm ngắn mạch mọi tần số cao, cả hai cùng phối hợp để chỉ cho tín hiệu tần số thấp tới load.

Thoạt đầu, đây có vẻ là một chiến lược tốt, và loại bỏ được nhu cầu dùng điện trở nối tiếp. Tuy nhiên, người học sâu sắc hơn sẽ nhận ra rằng bất kỳ tổ hợp capacitor và inductor nào trong một mạch cũng có khả năng gây ra hiệu ứng cộng hưởng tại một tần số nhất định. Cộng hưởng, như ta đã thấy trước đây, có thể gây ra những điều kỳ lạ. Hãy vẽ một phân tích SPICE và xem điều gì xảy ra trên một dải tần số rộng: (Hình 8.30)

Thứ lẽ ra là một bộ lọc thông thấp (low-pass) hoá ra lại là một bộ lọc thông dải (band-pass) với đỉnh ở đâu đó quanh 526 Hz! Điện dung và điện cảm trong mạch lọc này đạt cộng hưởng tại điểm đó, tạo ra một sụt áp lớn trên C<sub>1</sub>, sụt áp này hiện ra tại load,

![](images/p222_1.png)

Hình 8.29: Bộ lọc thông thấp (low-pass) điện dung-điện cảm.

```
lc lowpass filter
v1 1 0 ac 1 sin
l1 1 2 100m
c1 2 0 1u
l2 2 3 100m
rload 3 0 1k
.ac lin 20 100 1k
.plot ac v(3)
.end
```

![](images/p222_2.png)

Hình 8.30: Đáp ứng bất ngờ của bộ lọc thông thấp (low-pass) L-C.

bất kể ảnh hưởng làm suy giảm của L<sub>2</sub>. Điện áp đầu ra tới load tại điểm này thực ra vượt quá điện áp đầu vào (nguồn)! Suy nghĩ thêm một chút sẽ thấy rằng nếu L<sub>1</sub> và C<sub>2</sub> ở trạng thái cộng hưởng, chúng sẽ đặt một load rất nặng (trở kháng rất thấp) lên nguồn AC, điều này cũng có thể không tốt. Ta sẽ chạy lại cùng phân tích đó, chỉ khác là lần này vẽ điện áp của C<sub>1</sub>, vm(2) trong Hình 8.31, và dòng điện nguồn, I(v1), cùng với điện áp load, vm(3):

![](images/p223_1.png)

Hình 8.31: Dòng điện tăng tại điểm cộng hưởng không mong muốn của bộ lọc thông thấp (low-pass) L-C.

Quả nhiên, ta thấy điện áp trên C<sub>1</sub> và dòng điện nguồn vọt lên cao tại cùng tần số mà điện áp load cực đại. Nếu ta chờ đợi bộ lọc này đảm nhận một chức năng thông thấp (low-pass) đơn giản, ta có thể thất vọng với kết quả.

Vấn đề là bộ lọc L-C có một trở kháng đầu vào và một trở kháng đầu ra phải được phối hợp. Trở kháng của nguồn điện áp phải khớp với trở kháng đầu vào của bộ lọc, và trở kháng đầu ra của bộ lọc phải được “rload” phối hợp để có đáp ứng phẳng. Trở kháng đầu vào và đầu ra được cho bởi căn bậc hai của (L/C).

Z = (L/C)<sup>1/2</sup>

Lấy các giá trị linh kiện từ (Hình 8.29), ta có thể tìm trở kháng của bộ lọc, và các giá trị R<sub>g</sub> và R<sub>load</sub> cần thiết để phối hợp với nó.

```
For L= 100 mH,   C= 1µF
```

Z = (L/C)<sup>1/2</sup>=((100 mH)/(1 µF))<sup>1/2</sup> = 316 Ω

Trong Hình 8.32, ta đã thêm R<sub>g</sub> = 316 Ω vào máy phát tín hiệu, và đổi load R<sub>load</sub> từ 1000 Ω thành 316 Ω. Hãy để ý rằng nếu ta cần lái một load 1000 Ω, tỷ số L/C có thể được điều chỉnh để phối hợp với điện trở đó.

![](images/p224_1.png)

Hình 8.32: Mạch bộ lọc thông thấp (low-pass) L-C có nguồn và load được phối hợp.

```
LC matched lowpass filter
V1 1 0 ac 1 SIN
Rg 1 4 316
L1 4 2 100m
C1 2 0 1.0u
L2 2 3 100m
Rload 3 0 316
.ac lin 20 100 1k
.plot ac v(3)
.end
```

Hình 8.33 cho thấy đáp ứng “phẳng” của bộ lọc thông thấp L-C khi trở kháng nguồn và load khớp với trở kháng đầu vào và đầu ra của bộ lọc.

![](images/p225_1.png)

Hình 8.33: Đáp ứng của bộ lọc thông thấp (low-pass) L-C có phối hợp trở kháng gần như phẳng cho tới tần số cắt (cut-off).

Điểm cần rút ra khi so sánh đáp ứng của bộ lọc không phối hợp (Hình 8.30) với bộ lọc có phối hợp (Hình 8.33) là load thay đổi trên bộ lọc tạo ra thay đổi điện áp đáng kể. Tính chất này áp dụng trực tiếp cho các nguồn power có lọc L-C – *độ ổn định* (regulation) kém. Điện áp nguồn power thay đổi khi load thay đổi. Điều này là không mong muốn.

Độ ổn định theo load kém này có thể được giảm nhẹ bằng một *swinging choke* (cuộn chặn biến thiên). Đây là một *choke* (cuộn chặn), tức inductor, được thiết kế để *bão hoà* khi có dòng điện DC lớn chạy qua nó. Bão hoà ở đây có nghĩa là dòng điện DC tạo ra mức từ thông “quá” cao trong lõi từ, đến mức thành phần AC của dòng điện không thể làm từ thông thay đổi. Vì cảm ứng tỷ lệ với dΦ/dt, điện cảm bị giảm bởi dòng điện DC lớn. Điện cảm giảm làm giảm điện kháng X<sub>L</sub>. Điện kháng giảm làm giảm sụt áp trên inductor; do đó làm tăng điện áp ở đầu ra bộ lọc. Điều này cải thiện độ ổn định điện áp đối với load thay đổi.

Dù có cộng hưởng ngoài ý muốn, các bộ lọc thông thấp (low-pass) làm từ capacitor và inductor vẫn thường được dùng làm tầng cuối trong các nguồn power AC/DC để lọc bỏ điện áp “gợn” (ripple) AC không mong muốn khỏi DC được chuyển đổi từ AC. Tại sao lại như vậy, nếu thiết kế bộ lọc cụ thể này có một điểm cộng hưởng có thể gây rắc rối?

Câu trả lời nằm ở việc chọn kích thước linh kiện bộ lọc và các tần số gặp phải từ một bộ chuyển đổi AC/DC (bộ chỉnh lưu). Điều ta đang cố làm trong một bộ lọc nguồn power AC/DC là tách điện áp DC khỏi một lượng nhỏ điện áp AC tần số tương đối cao (high-frequency). Các inductor và capacitor của bộ lọc nhìn chung khá lớn (thường là vài Henry cho inductor và hàng nghìn µF cho capacitor), khiến tần số cộng hưởng của bộ lọc rất, rất thấp. DC tất nhiên có “tần số” bằng không, nên không có cách nào nó làm một mạch LC cộng hưởng. Còn điện áp gợn là một điện áp AC không sin (non-sinusoidal) gồm một tần số cơ bản ít nhất gấp đôi tần số của điện áp AC được chuyển đổi, cộng thêm các hài lớn gấp nhiều lần tần số đó. Với các nguồn power cắm tường (plug-in-the-wall) chạy bằng power AC 60 Hz (60 Hz ở Hoa Kỳ; 50 Hz ở châu Âu), tần số thấp nhất mà bộ lọc gặp là 120 Hz (100 Hz ở châu Âu), cao hơn nhiều so với điểm cộng hưởng của nó. Do đó, điểm cộng hưởng có thể gây rắc rối trong một bộ lọc như vậy hoàn toàn được tránh.

Phân tích SPICE sau tính điện áp đầu ra (AC và DC) cho một bộ lọc như vậy, với các nguồn điện áp DC và AC (120 Hz) nối tiếp tạo ra một xấp xỉ thô của đầu ra nhiều tần số (mixed-frequency) của một bộ chuyển đổi AC/DC.

![](images/p226_1.png)

Hình 8.34: Bộ lọc nguồn power AC/DC cung cấp power DC “không gợn”.

```
ac/dc power supply filter
v1 1 0 ac 1 sin
v2 2 1 dc
l1 2 3 3
c1 3 0 9500u
l2 3 4 2
rload 4 0 1k
.dc v2 12 12 1
.ac lin 1 120 120
.print dc v(4)
.print ac v(4)
.end

v2            v(4)
1.200E+01     1.200E+01   DC voltage at load = 12 volts

freq          v(4)
1.200E+02     3.412E-05   AC voltage at load = 34.12 microvolts
```

Với trọn 12 volt DC tại load và chỉ còn 34.12 µV AC từ nguồn AC 1 volt in lên load, thiết kế mạch này chứng tỏ là một bộ lọc nguồn power rất hiệu quả.

Bài học rút ra ở đây về hiệu ứng cộng hưởng cũng áp dụng cho việc thiết kế bộ lọc thông cao (high-pass) dùng cả capacitor lẫn inductor. Miễn là các tần số mong muốn và không mong muốn nằm xa hẳn về hai phía của điểm cộng hưởng, bộ lọc sẽ hoạt động OK. Nhưng nếu có bất kỳ tín hiệu nào có độ lớn đáng kể gần tần số cộng hưởng được đưa vào đầu vào bộ lọc, những điều kỳ lạ sẽ xảy ra!

- **ÔN TẬP:**
- Các tổ hợp cộng hưởng của điện dung và điện cảm có thể được dùng để tạo ra các bộ lọc thông dải (band-pass) và chặn dải (band-stop) rất hiệu quả mà không cần thêm điện trở vào mạch, thứ sẽ làm giảm sự đi qua của các tần số mong muốn.
- ![](images/p227_1.png)

## 8.7 Tóm tắt

Dù chương này đã dài như vậy cho tới đây, nó mới chỉ bắt đầu chạm vào bề mặt của thiết kế bộ lọc. Lướt nhanh qua bất kỳ sách giáo khoa thiết kế bộ lọc nâng cao nào cũng đủ chứng minh quan điểm của tôi. Phần toán liên quan tới việc chọn linh kiện và dự đoán đáp ứng tần số ít nhất cũng là đáng ngại – vượt xa phạm vi của người mới học điện tử. Ý định của tôi ở đây là trình bày các nguyên lý cơ bản của thiết kế bộ lọc với càng ít toán càng tốt, dựa vào sức mạnh của chương trình phân tích mạch SPICE để tìm hiểu hiệu năng bộ lọc. Lợi ích của phần mềm mô phỏng máy tính như vậy không thể bị xem nhẹ, đối với người mới học hay đối với kỹ sư đang làm việc.

Phần mềm mô phỏng mạch giúp người học tìm hiểu các thiết kế mạch vượt xa tầm kỹ năng toán của họ. Với khả năng tạo Bode plot và các con số chính xác, có thể đạt được sự hiểu biết trực giác về các khái niệm mạch, thứ thường bị mất đi khi người học phải gánh nhiệm vụ giải các phương trình dài bằng tay. Nếu bạn chưa quen dùng SPICE hay các chương trình mô phỏng mạch khác, hãy dành thời gian làm quen! Nó sẽ rất có lợi cho việc học của bạn. Xem các phân tích SPICE trình bày trong sách này giúp hiểu mạch, nhưng tự mình lập và phân tích các mô phỏng mạch thì hấp dẫn và đáng giá hơn nhiều đối với người học.

## 8.8 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
