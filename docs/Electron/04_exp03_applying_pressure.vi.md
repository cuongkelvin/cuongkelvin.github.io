# Thí nghiệm 3: Tạo áp lực

Trong thí nghiệm này, bạn sẽ học mọi điều về điện áp.

**Bạn sẽ cần:**

- Pin 9V (1).

- Resistor, 470 ohm, yellow-purple-brown (1).

- Resistor, 1K, brown-black-red (2).

- Resistor, 1.5K, brown-green-red (1).

- Resistor, 2.2K, red-red-red (1).

- Resistor, 3.3K, orange-orange-red (1).

- LED đỏ thông dụng (1).

- Test lead (1 đỏ, 1 đen, 1 màu khác).

- Multimeter (1).

## Hiệu điện thế

Vì giờ meter của bạn sẽ đo volt, nó sẽ không được đưa vào trong mạch nữa. Mạch của bạn sẽ trông như Hình 3-1, và schematic được cho trong Hình 3-2.

Bạn sẽ đo điện áp, nên hãy rút meter lead đỏ khỏi ổ **mA** và cắm lại vào ổ **volts-**

**ohms.**

- Nếu meter của bạn có ổ riêng cho mA, luôn kiểm tra lead đỏ đang cắm ở ổ volts-ohms trước khi đo volt. Luôn luôn!

Đặt núm xoay meter để đo tới 20VDC, hoặc chỉ cần chọn volt DC nếu meter của bạn có auto-ranging. Xem hình 3-3 và 3-4.

Giờ bạn có thể dùng meter để kiểm tra điện áp giữa hai điểm bất kỳ trong mạch. Meter có điện trở rất cao khi được đặt để đo volt, nên hầu như không có dòng điện nào chạy qua nó. Bạn thậm chí có thể kiểm tra điện áp giữa hai cực của pin, như trong Hình 3-5, ở trang sau, và meter sẽ không bị hỏng. Hãy ghi lại điện áp bạn đo được.

- Khi bạn đo điện áp, meter *không được* đưa vào trong mạch. Nó nằm bên ngoài mạch, giống như một người quan sát ở một trận đấu thể thao, ghi điểm số.

![](images/fig042.png)

*Hình 3-1. Bắt đầu với mạch được nối như thế này.*

![](images/fig043.png)

*Hình 3-2. Mạch từ Hình 3-1, dưới dạng schematic.*

![](images/fig044.png)

*Hình 3-3. Đặt dải điện áp phù hợp trên meter manual-ranging.*

![](images/fig045.png)

*Hình 3-4. Đặt meter auto-ranging để đo volt.*

![](images/fig046.png)

*Hình 3-5. Kiểm tra điện áp pin trong mạch.*

![](images/fig047.png)

*Hình 3-6. Tìm độ sụt áp trên resistor.*

Nếu bạn đặt hai meter probe vào hai đầu resistor, như trong Hình 3-6, lúc này bạn đang tìm xem resistor gây ra bao nhiêu sụt áp (voltage drop) trong mạch. Hãy ghi lại.

Bạn có thể làm điều tương tự với LED.

Schematic trong Hình 3-7 cho thấy các con số tôi đo được khi thử, làm tròn đến một chữ số thập phân. Các con số của bạn sẽ không giống hệt của tôi, vì meter, resistor và pin của tôi sẽ không giống hệt của bạn. Tuy vậy, chúng sẽ tương tự. Hãy để ý rằng khi bạn cộng các độ sụt áp trên các linh kiện, tổng gần bằng điện áp mà pin cung cấp. Các linh kiện lấy đúng bằng lượng mà pin cung cấp, vì điện áp không còn chỗ nào khác để mất đi—ngoại trừ qua meter, vốn chỉ lấy một lượng rất nhỏ khi đang đo điện áp.

![](images/fig048.png)

*Hình 3-7. Kiểm tra điện áp quanh mạch.*

Đây là vài điều cần nhớ khi đo điện áp:

- Mạch phải được cấp điện.

- Meter được đặt để đo volt.

- Meter nằm ngoài mạch.

- Vì điện áp giống như áp suất, bạn luôn đo nó giữa hai điểm, một điểm có điện áp cao hơn so với điểm kia. Điều này thường được gọi là *hiệu điện thế* (potential difference) giữa chúng.

- Nếu bạn nối meter ngược chiều, nó vẫn đo, nhưng bạn thấy dấu trừ trên màn hình.

Điện áp trên LED được gọi là *điện áp thuận* (forward voltage) của nó, và datasheet trong Hình 2-13 gợi ý một giá trị điển hình từ 2.1 volt đến 2.6 volt. Vậy mạch này hơi thấp hơn đầu dưới của dải.

Với một LED, điều datasheet thực sự muốn nói là *nếu* bạn đặt áp lực từ 2.1 đến 2.6 volt, *thì* LED sẽ đáp ứng thông số của nhà sản xuất, đặc biệt về lượng ánh sáng nó phát ra.

## Cơ bản về volt

Volt là một đơn vị quốc tế, viết tắt bằng chữ hoa **V**. Một millivolt (thường viết **mV**) bằng 1/1,000 volt. (Bạn sẽ không đo microvolt trong bất kỳ thí nghiệm nào của *Make: Electronics*.)

```
1V = 1,000mV
```

Các giá trị trung gian được cho trong Hình 3-8. Kilovolt thường chỉ gặp ở những nơi như đường dây điện cao thế (high-voltage).

![](images/fig049.png)

*Hình 3.8. Bảng quy đổi điện áp.*

## Người phát minh ra pin

Alessandro Volta, trong Hình 3-9 ở trang sau, sinh ra ở Ý năm 1745, rất lâu trước khi khoa học bị chia thành các chuyên ngành. Sau khi học hoá học (ông khám phá ra methane năm 1776), ông trở thành giáo sư vật lý và bắt đầu quan tâm đến cái gọi là (so-called) phản ứng galvanic, theo đó chân ếch sẽ co giật khi bị một luồng điện giật.

![](images/fig050.png)

*Hình 3-9. Alessandro Volta khám phá ra rằng phản ứng hoá học có thể tạo ra điện.*

Dùng một ly rượu vang đầy nước muối, Volta đã chứng minh rằng phản ứng hoá học giữa hai điện cực (một bằng đồng, một bằng kẽm) sẽ tạo ra một dòng điện đều đặn. Năm 1800, ông cải tiến thiết bị bằng cách xếp chồng thêm các tấm đồng và kẽm, ngăn cách bởi bìa các-tông thấm nước muối. “Cột volta” (voltaic pile) này là viên pin điện đầu tiên.

Hãy tưởng tượng sống vào thời mà bạn có thể thực hiện một khám phá lớn về điện chỉ với vài tấm kim loại, nước muối và bìa các-tông.

## Điện áp và amperage

Bạn đã thấy rằng nếu giảm điện trở, sẽ có nhiều dòng điện chạy qua hơn. Nếu bạn tăng điện áp mà giữ nguyên điện trở thì sao? Bạn có nghĩ đây là một cách khác để đẩy nhiều dòng điện qua hơn không?

Đúng vậy, đó là điều xảy ra, và cách tốt nhất để hình dung là nghĩ rằng điện hoạt động giống như nước. Thực tế, trong giai đoạn đầu của lịch sử khoa học, một số nhà nghiên cứu đã thực sự nghĩ điện là một loại chất lỏng, vì dòng electron hoạt động như vậy.

![](images/fig051.png)

*Hình 3-10. Phép so sánh với nước.*

Trong Hình 3-10, chiều cao của nước trong bình trụ, so với lỗ thủng, sẽ tạo ra áp suất nước. Tốc độ dòng chảy sẽ tương tự amperage, còn đường kính lỗ tương tự điện trở.

Khi bạn đổ thêm nước vào bình, bạn tạo ra áp suất lớn hơn, như trong Hình 3-11. Nếu lỗ trên bình trụ vẫn giữ nguyên kích thước, việc tăng áp suất sẽ làm tăng dòng chảy.

- Hãy nghĩ về điện áp như áp suất. Nó được đo giữa hai điểm.

- Hãy nghĩ về ampere, hay amp, như tốc độ dòng chảy, gọi đúng tên là dòng điện.

- Hãy nghĩ về điện trở như thứ hạn chế dòng chảy.

Trong Hình 3-12, bạn có thể thấy một cách nhìn khác về tình huống này.

![](images/fig052.png)

*Hình 3-11. Khi áp suất tăng, dòng chảy tăng, nếu điện trở giữ nguyên.*

Giờ tôi muốn tìm hiểu *chính xác* điện áp, dòng điện và điện trở liên hệ với nhau thế nào—và may mắn là điều này có thể khám phá khá dễ dàng.

## Dấu sao và dấu ngoặc đơn

Thí nghiệm này sẽ có một ít phép tính đơn giản, trong đó tôi sẽ dùng các ký hiệu sau:

```
– minus
+ plus
/ divided-by
* multiplied-by
```

Ký hiệu cuối trong danh sách có lẽ là cái duy nhất có vẻ lạ. Lý do tôi dùng dấu sao cho phép nhân, mà không dùng ký hiệu **x**, là hầu hết các ngôn ngữ máy tính dùng dấu sao theo cách này.

Ngoài ra, tôi sẽ dùng *dấu ngoặc đơn* (parentheses). Chúng đôi khi được gọi là *brackets*, nhưng thực ra [ và ] mới là brackets, còn ( và ) là parentheses. Giả sử tôi cho bạn một phép tính như thế này:

![](images/fig053.png)

*Hình 3-12. Một phép so sánh khác cho áp suất, dòng chảy và điện trở của điện.*

```
A = 13 * ( 12 / ( 7 – 3 ) )
```

Nếu bạn băn khoăn phép tính nào phải làm trước, các dấu ngoặc đơn sẽ chỉ dẫn. Hãy để ý có một cặp nằm bên trong một cặp khác. Bạn luôn bắt đầu với cặp nằm sâu nhất. Ở đây đó là `(7-3)`, bằng `4`. Vậy bạn có thể rút gọn công thức như sau:

```
A = 13 * ( 12 / 4 )
```

Và vì `12` / `4` nằm trong dấu ngoặc đơn, hãy xử lý nó tiếp theo, thay bằng `3`.

```
A = 13 * 3
```

Vậy đáp số là `A = 39`.

Các quy tắc tương tự áp dụng nếu bạn làm việc với các chữ cái biểu diễn giá trị như điện áp hoặc dòng điện. Luôn bắt đầu với cặp ngoặc đơn nằm sâu nhất, rồi làm dần ra ngoài.

## Đó là định luật!

Mục đích của thí nghiệm này là thực hiện bốn phép đo, rồi rút ra một kết luận về cách điện hoạt động. Khoa học được tiến hành như vậy: Trước tiên bạn cần dữ liệu, rồi có thể bạn dùng nó để rút ra kết luận.

Tháo các linh kiện ra và để LED sang một bên. Bây giờ bạn chưa cần nó. Bạn sẽ cần bốn resistor có giá trị 1K, 1.5K, 2.2K và 3.3K.

Kiểm tra điện áp của pin như trong Hình 3-13. Làm việc này khi meter đang đặt để đo điện áp thì không sao, vì meter có điện trở rất cao, điều này bảo vệ nó khỏi dòng điện quá lớn. Đừng bao giờ làm việc này khi meter đang đặt để đo mA; bạn có thể làm đứt fuse trong meter. Ghi lại giá trị bạn đo được.

![](images/fig054.png)

*Hình 3-13. Nếu meter của bạn đang đặt để đo volt, bạn có thể làm thế này.*

Giờ hãy chuyển meter lead đỏ sang ổ mA, nếu meter của bạn có ổ này, và đặt meter đo tới 20mA (hoặc 200mA nếu dải không xuống thấp tới 20mA). Tôi muốn bạn thực hiện bốn phép đo như gợi ý trong Hình 3-14, hình cho thấy các giá trị tôi đo được, làm tròn đến hai chữ số.

Hãy để ý rằng tôi đã ghi cả điện áp thực tế của pin 9V của tôi. Nó là 9.6V, vì đó là pin mới tinh (brand-new).

Tiếp theo, tôi chép các giá trị vào một bảng, như trong Hình 3-15. Với cột cuối của bảng, tôi dùng máy tính để nhân các số mA và K đứng trước. Bạn có thể làm tương tự với các giá trị của mình. Một lần nữa, tôi làm tròn các số của mình đến một chữ số thập phân.

![](images/fig055.png)

*Hình 3-14. Bốn phép đo dòng điện thu được với bốn resistor khác nhau.*

Bạn có để ý điều gì lạ trong bảng này không? Các giá trị ở cột cuối đều rất giống nhau. Và tất cả đều gần với điện áp của pin.

Bất cứ khi nào thấy một sự trùng hợp như thế này, bạn phải tự hỏi liệu có một quy luật nào không. Nếu đang nghiên cứu nghiêm túc, bạn sẽ thử thí nghiệm này nhiều lần với nhiều resistor khác và các nguồn điện khác nhau, để chắc chắn. Bạn cũng sẽ dùng một hệ thống đo rất chính xác. Nhưng tôi có thể nói với bạn rằng kết quả lần nào cũng sẽ như nhau. Nó sẽ trông như thế này:

```
voltage = milliamps * kilohms
```

![](images/fig056.png)

*Hình 3-15. Bảng giá trị chép lại từ các phép đo trong Hình 3-14.*

Tôi có thể viết lại nó dùng các giá trị cơ bản là amp và ohm thay vì milliamp và kilohm. Hãy nhớ:

```
1mA = 1 amp / 1,000
1K = 1 ohm * 1,000
```

Do đó:

```
voltage = (amps / 1,000) * (ohms * 1,000)
```

Nhưng các thừa số nghìn triệt tiêu nhau. Vậy:

```
volts = amps * ohms
```

Giả sử tôi dùng chữ `V` cho volt, chữ `R` cho điện trở tính bằng ohm, và chữ `I` cho amp. Tại sao lại là chữ `I`? Vì trước đây dòng điện được đo qua các hiệu ứng mà nó *cảm ứng* (induced). Đây là một chủ đề phức tạp, nhưng trong bất kỳ công thức điện tử nào, khi bạn thấy `I`, nó có nghĩa là dòng điện. Vậy:

```
V = I * R
```

Hãy nhớ, `V` phải tính bằng volt, `I` phải tính bằng amp, và `R` phải tính bằng ohm. Đây được gọi là *Định luật Ohm*, công thức cơ bản nhất trong điện tử. Bạn vừa khám phá ra nó—hoặc khám phá lại nó.

Trong Hình 3-16, điện trở có thể gồm một resistor hoặc cả một chuỗi resistor nối tiếp.

![](images/fig057.png)

*Hình 3-16. Cách áp dụng Định luật Ohm.*

## Chuyển đổi dạng công thức

Nếu bạn còn nhớ đại số trung học (high-school), bạn sẽ nhận ra rằng công thức của Định luật Ohm có thể viết lại bằng cách chuyển các chữ cái qua lại.

Nếu muốn biết điện trở, bạn dùng dạng công thức này:

```
R = V / I
```

Nếu muốn biết dòng điện, bạn dùng dạng công thức này:

```
I = V / R
```

Nếu muốn biết điện áp, bạn dùng công thức gốc:

```
V = I * R
```

## Chuyển đổi số thập phân

Chính trị gia huyền thoại người Anh Sir Winston Churchill nổi tiếng vì từng than phiền về “những dấu chấm chết tiệt đó.” Ông muốn nói đến dấu thập phân. Vì Churchill khi đó là Bộ trưởng Tài chính (Chancellor of the Exchequer), giám sát mọi khoản chi tiêu của chính phủ, việc ông gặp khó với số thập phân là một vấn đề không nhỏ. Dù vậy, ông vẫn xoay xở vượt qua theo kiểu Anh quốc truyền thống lâu đời, và bạn cũng có thể làm được.

Vì Định luật Ohm dùng các giá trị tính bằng volt, amp và ohm, bạn sẽ thường cần đổi milliamp sang amp, kilohm sang ohm, và ngược lại. Giả sử bạn có giá trị 1.2mA và muốn biết nó bằng bao nhiêu amp. Khi đổi từ đơn vị nhỏ sang đơn vị lớn gấp 1,000 lần, hãy dời dấu thập phân sang trái ba chỗ:

```
1.2 milliamps = 0.0012 amps
```

Giả sử bạn có 230 ohm và muốn biết nó bằng bao nhiêu kilohm. Một lần nữa bạn đang đổi từ đơn vị nhỏ sang đơn vị lớn gấp 1,000 lần. Hãy tưởng tượng có một dấu thập phân sau 230, vì thực ra nó là 230.0. Giờ dời dấu thập phân sang trái ba chỗ:

```
230 ohms = 0.23 kilohms
```

Hoặc, dĩ nhiên, bạn có thể dùng máy tính để nhân hoặc chia cho 1,000.

![](images/fig058.png)

*Hình 3-17. Để tìm tổng điện trở của hai resistor bằng nhau mắc nối tiếp, chỉ cần cộng giá trị của chúng.*

## Ảnh hưởng của meter

Tôi đã lướt qua ảnh hưởng chính xác mà meter có thể gây ra khi đo volt. Tôi đã nói điện trở của nó rất cao, nhưng chắc chắn nó phải có ảnh hưởng nhỏ nào đó chứ?

Đúng vậy, và đó là một lý do khiến tôi không nhận được kết quả nhất quán khi nhân `mA * K`. Nhưng bạn không thể làm gì được. Tôi làm tròn các số xuống 2 chữ số vì tôi biết meter sẽ ảnh hưởng đến độ chính xác của chính các phép đo của nó.

Nghe có vẻ không thoả đáng lắm, nhưng theo quy tắc chung, trong mọi lĩnh vực khoa học, quá trình đo một thứ gì đó có xu hướng ảnh hưởng đến chính giá trị bạn đang cố đo.

![](images/fig059.png)

*Hình 3-18. Để tìm tổng điện trở của hai resistor bằng nhau mắc song song, chỉ cần chia giá trị của một resistor cho 2.*

## Nối tiếp và song song

Trong các mạch đơn giản bạn đã lắp đến giờ, điện chạy qua hết linh kiện này đến linh kiện khác. Các linh kiện được mắc *nối tiếp* (series).

- Khi có hai điện trở mắc nối tiếp, bạn cộng giá trị của chúng để có tổng điện trở. Xem Hình 3-17.

Nếu bạn đặt hai resistor bằng nhau cạnh nhau, như trong Hình 3-18, thì sao? Lúc này điện có hai đường để đi, nên nếu các resistor có giá trị bằng nhau, điện trở tổng bị chia cho 2. Khi đó ta nói các resistor được mắc *song song* (parallel).

Nếu các resistor không bằng nhau về giá trị thì sao? Nếu chúng mắc nối tiếp, bạn cộng giá trị của chúng như trước; nhưng nếu chúng mắc song song, mọi thứ phức tạp hơn một chút.

Bạn có thể khảo sát điều này bằng cách kết hợp nhiều resistor khác nhau, và dùng meter đo điện trở của chúng khi mắc song song. Nhưng hãy để tôi làm cho bạn dễ hơn. Nếu R1 là giá trị của một resistor, và R2 là giá trị của một resistor khác, và chúng mắc song song, điện trở tổng R được tìm như sau:

```
1 / R = ( 1 / R1 ) + ( 1 / R2 )
```

Như vậy không hữu ích lắm! Bạn muốn biết R, chứ không phải 1 chia cho R. Được thôi, đại số trung học (high-school) cho bạn biết có thể chuyển đổi công thức như sau:

```
1 / R = ( R1 + R2 ) / ( R1 * R2 )
```

Và do đó:

```
R = ( R1 * R2 ) / ( R1 + R2 )
```

Bạn có thực sự cần biết điều này không? Ừ, có, nó có thể hữu ích, và tôi sẽ không làm tròn bổn phận nếu không nhắc đến nó. Tôi biết một số người không thích đại số lắm, nên tôi sẽ không đi vào chi tiết hơn ở đây. Nhưng tôi buộc phải đưa vào một chút toán trong thí nghiệm tiếp theo, chỉ bạn cách tính *công suất* (power) mà một mạch cần. Điều đó quan trọng.

## Dọn dẹp và tái sử dụng

Bạn sẽ không dùng LED trong thí nghiệm tiếp theo, và resistor duy nhất sẽ là chiếc định mức 15 ohm. Bạn có thể cất các resistor không dùng bằng cách cho chúng vào túi hoặc phong bì nhỏ, và ghi giá trị lên mỗi túi. Các hộp nhỏ người ta dùng để đựng hạt cườm là lựa chọn cất giữ tốt hơn, và tôi sẽ nói thêm về điều đó ở đầu Phần Năm.

Pin 9V vẫn còn tốt.
