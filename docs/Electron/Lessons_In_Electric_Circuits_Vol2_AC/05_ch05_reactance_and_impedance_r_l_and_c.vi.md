# Chương 5: ĐIỆN KHÁNG VÀ TRỞ KHÁNG – R, L VÀ C (REACTANCE AND IMPEDANCE – R, L, AND C)

## 5.1 Ôn lại R, X và Z

Trước khi bắt đầu tìm hiểu hiệu ứng của resistor, inductor và capacitor nối với nhau trong cùng một mạch AC, hãy ôn nhanh vài thuật ngữ và sự kiện cơ bản.

**Điện trở** (Resistance) về bản chất là *ma sát* chống lại chuyển động của electron. Nó có mặt trong mọi conductor ở một mức độ nào đó (trừ *super*conductor!), đáng chú ý nhất là trong resistor. Khi dòng điện xoay chiều đi qua một điện trở, một sụt áp cùng pha (in-phase) với dòng điện được tạo ra. Điện trở được ký hiệu toán học bằng chữ “R” và được đo bằng đơn vị ohm (Ω).

**Điện kháng** (Reactance) về bản chất là *quán tính* chống lại chuyển động của electron. Nó có mặt ở bất cứ đâu có điện trường phát sinh tỷ lệ với điện áp đặt vào, hoặc từ trường phát sinh tỷ lệ với dòng điện đặt vào; nhưng đáng chú ý nhất là trong capacitor và inductor. Khi dòng điện xoay chiều đi qua một điện kháng thuần, một sụt áp lệch pha 90<sup>o</sup> so với dòng điện được tạo ra. Điện kháng được ký hiệu toán học bằng chữ “X” và được đo bằng đơn vị ohm (Ω).

**Trở kháng** (Impedance) là một cách biểu diễn bao quát cho mọi dạng cản trở dòng electron, gồm cả điện trở lẫn điện kháng. Nó có mặt trong mọi mạch, và trong mọi linh kiện. Khi dòng điện xoay chiều đi qua một trở kháng, một sụt áp lệch pha đâu đó giữa 0<sup>o</sup> và 90<sup>o</sup> so với dòng điện được tạo ra. Trở kháng được ký hiệu toán học bằng chữ “Z” và được đo bằng đơn vị ohm (Ω), ở dạng phức.

Resistor lý tưởng (Hình 5.1) có điện trở, nhưng không có điện kháng. Inductor lý tưởng và capacitor lý tưởng (Hình 5.1) có điện kháng nhưng không có điện trở. Mọi linh kiện đều có trở kháng, và vì tính chất phổ quát này, việc chuyển mọi giá trị linh kiện (điện trở, điện cảm, điện dung) về chung đại lượng trở kháng là bước đầu tiên hợp lý khi phân tích một mạch AC.

![](images/p109_1.png)

Hình 5.1: Resistor, inductor và capacitor lý tưởng.

Góc pha trở kháng của bất kỳ linh kiện nào là độ lệch pha giữa điện áp trên linh kiện đó và dòng điện qua linh kiện đó. Với một resistor lý tưởng, sụt áp và dòng điện *luôn luôn* cùng pha với nhau, nên góc trở kháng của resistor được nói là 0<sup>o</sup>. Với một inductor lý tưởng, sụt áp luôn sớm pha hơn dòng điện 90<sup>o</sup>, nên góc pha trở kháng của inductor được nói là +90<sup>o</sup>. Với một capacitor lý tưởng, sụt áp luôn trễ pha so với dòng điện 90<sup>o</sup>, nên góc pha trở kháng của capacitor được nói là -90<sup>o</sup>.

Trở kháng trong AC hoạt động tương tự như điện trở trong mạch DC: chúng cộng lại khi nối tiếp, và giảm đi khi song song. Một phiên bản sửa đổi của Định luật Ohm, dựa trên trở kháng thay vì điện trở, trông như thế này:

![](images/p109_2.png)

Các định luật Kirchhoff và mọi phương pháp, định lý phân tích mạng cũng đúng với mạch AC, miễn là các đại lượng được biểu diễn ở dạng phức thay vì dạng vô hướng. Dù sự tương đương có điều kiện này có thể là thách thức về mặt số học, nó đơn giản và thanh nhã về mặt khái niệm. Khác biệt thực sự duy nhất giữa tính toán mạch DC và AC là liên quan tới *power*. Vì điện kháng không tiêu tán power như điện trở, khái niệm power trong mạch AC khác hẳn so với mạch DC. Chủ đề này sẽ nói thêm ở một chương sau!

## 5.2 R, L và C nối tiếp

Hãy lấy mạch ví dụ sau và phân tích nó: (Hình 5.2)

![](images/p110_1.png)

Hình 5.2: Mạch ví dụ R, L và C nối tiếp.

Bước đầu tiên là xác định điện kháng (tính bằng ohm) của inductor và capacitor.

![](images/p110_2.png)

Bước tiếp theo là biểu diễn mọi điện trở và điện kháng ở một dạng chung về mặt toán học: trở kháng. (Hình 5.3) Hãy nhớ rằng cảm kháng chuyển thành trở kháng ảo dương (hay trở kháng ở +90<sup>o</sup>), còn dung kháng chuyển thành trở kháng ảo âm (trở kháng ở -90<sup>o</sup>). Điện trở, tất nhiên, vẫn được coi là trở kháng thuần “thực” (góc cực 0<sup>o</sup>):

![](images/p110_3.png)

![](images/p111_1.png)

Hình 5.3: Mạch ví dụ R, L và C nối tiếp với giá trị linh kiện được thay bằng trở kháng.

Giờ đây, với mọi đại lượng cản trở dòng điện được biểu diễn ở một định dạng số phức chung (là trở kháng, chứ không phải điện trở hay điện kháng), chúng có thể được xử lý theo cùng cách như điện trở thông thường trong mạch DC. Đây là lúc lý tưởng để lập bảng phân tích cho mạch này và điền mọi con số “đã cho” (điện áp tổng, và trở kháng của resistor, inductor và capacitor).

![](images/p111_2.png)

Trừ khi có nói khác, điện áp nguồn sẽ là mốc độ lệch pha của ta, nên sẽ được ghi ở góc 0<sup>o</sup>. Hãy nhớ rằng không có góc lệch pha “tuyệt đối” nào cho điện áp hay dòng điện, vì nó luôn là một đại lượng tương đối so với một dạng sóng khác. Tuy nhiên, góc pha của trở kháng (như của resistor, inductor và capacitor) thì được biết một cách tuyệt đối, vì quan hệ pha giữa điện áp và dòng điện ở mỗi linh kiện được xác định tuyệt đối.

Hãy để ý rằng tôi đang giả định inductor và capacitor thuần điện kháng hoàn hảo, với góc pha trở kháng lần lượt đúng bằng +90 và -90<sup>o</sup>. Dù linh kiện thực sẽ không hoàn hảo về mặt này, chúng sẽ khá gần. Để đơn giản, từ giờ trở đi tôi sẽ giả định inductor và capacitor thuần điện kháng hoàn hảo trong các phép tính ví dụ, trừ chỗ có ghi chú khác.

Vì mạch ví dụ trên là mạch nối tiếp, ta biết rằng tổng trở kháng của mạch bằng tổng các trở kháng riêng lẻ, nên:

![](images/p111_3.png)

Điền con số tổng trở kháng này vào bảng:

![](images/p112_1.png)

Giờ ta có thể áp dụng Định luật Ohm (I=E/R) *(ghi chú: đúng là I=E/Z)* theo chiều dọc trong cột “Total” để tìm dòng điện tổng của mạch nối tiếp này:

![](images/p112_2.png)

Là mạch nối tiếp, dòng điện phải bằng nhau qua mọi linh kiện. Do đó, ta có thể lấy con số dòng điện tổng thu được và phân bổ nó sang mỗi cột khác:

![](images/p112_3.png)

Giờ ta đã sẵn sàng áp dụng Định luật Ohm (E=IZ) cho mỗi cột linh kiện riêng lẻ trong bảng, để xác định các sụt áp:

![](images/p113_1.png)

Hãy để ý một điều lạ ở đây: dù điện áp nguồn chỉ có 120 volt, điện áp trên capacitor lại là 137.46 volt! Sao có thể như vậy? Câu trả lời nằm ở sự tương tác giữa cảm kháng và dung kháng. Biểu diễn thành trở kháng, ta có thể thấy inductor cản trở dòng điện theo cách hoàn toàn ngược với capacitor. Biểu diễn ở dạng chữ nhật, trở kháng của inductor có số hạng ảo dương còn capacitor có số hạng ảo âm. Khi hai trở kháng trái ngược này được cộng lại (nối tiếp), chúng có xu hướng triệt tiêu lẫn nhau! Dù chúng vẫn được *cộng với nhau* để cho ra một tổng, tổng đó thực ra lại *nhỏ hơn* từng trở kháng riêng lẻ (dung hay cảm). Điều này tương tự như cộng một số (vô hướng) dương với một số âm: tổng là một đại lượng nhỏ hơn giá trị tuyệt đối của từng số.

Nếu tổng trở kháng trong một mạch nối tiếp có cả phần tử điện cảm lẫn điện dung nhỏ hơn trở kháng của từng phần tử riêng rẽ, thì dòng điện tổng trong mạch đó phải *lớn hơn* so với khi chỉ có phần tử điện cảm hoặc chỉ có phần tử điện dung. Với dòng điện cao bất thường này qua mỗi linh kiện, có thể có điện áp lớn hơn điện áp nguồn trên một số linh kiện riêng lẻ! Các hệ quả khác của điện kháng ngược nhau của inductor và capacitor trong cùng một mạch sẽ được tìm hiểu trong chương tiếp theo.

Một khi bạn đã thành thạo kỹ thuật quy mọi giá trị linh kiện về trở kháng (Z), phân tích bất kỳ mạch AC nào cũng chỉ khó cỡ phân tích bất kỳ mạch DC nào, chỉ khác là các đại lượng phải xử lý là vector thay vì vô hướng. Trừ các phương trình liên quan tới power (P), các phương trình trong mạch AC giống như trong mạch DC, dùng trở kháng (Z) thay vì điện trở (R). Định luật Ohm (E=IZ) vẫn đúng, và Định luật Kirchhoff về Điện áp và Dòng điện cũng vậy.

Để minh hoạ Định luật Kirchhoff về Điện áp trong mạch AC, ta có thể xem các đáp số ta đã tính cho sụt áp trên các linh kiện trong mạch vừa rồi. KVL cho ta biết tổng đại số của các sụt áp trên resistor, inductor và capacitor phải bằng điện áp đặt vào từ nguồn. Dù thoạt nhìn điều này có vẻ không đúng, một chút phép cộng số phức sẽ chứng minh điều ngược lại:

![](images/p114_1.png)

Ngoài một chút sai số làm tròn, tổng các sụt áp này đúng là bằng 120 volt. Làm trên máy tính (giữ mọi chữ số), đáp số bạn nhận được sẽ là *chính xác* 120 + j0 volt.

Ta cũng có thể dùng SPICE để kiểm tra các con số cho mạch này: (Hình 5.4)

![](images/p114_2.png)

Hình 5.4: Mạch SPICE ví dụ R, L và C nối tiếp.

```
ac r-l-c circuit
v1 1 0 ac 120 sin
r1 1 2 250
l1 2 3 650m
c1 3 0 1.5u
.ac lin 1 60 60
.print ac v(1,2) v(2,3) v(3,0) i(v1)
.print ac vp(1,2) vp(2,3) vp(3,0) ip(v1)
.end
```

```
freq          v(1,2)      v(2,3)      v(3)        i(v1)
6.000E+01     1.943E+01   1.905E+01   1.375E+02   7.773E-02
freq          vp(1,2)     vp(2,3)     vp(3)       ip(v1)
6.000E+01     8.068E+01   1.707E+02  -9.320E+00  -9.932E+01
```

![](images/p115_1.png)

Mô phỏng SPICE cho thấy các kết quả tính tay (hand-calculated) của ta là chính xác. Như bạn thấy, có rất ít khác biệt giữa phân tích mạch AC và phân tích mạch DC, chỉ khác là mọi đại lượng điện áp, dòng điện và điện trở (thực ra là *trở kháng*) phải được xử lý ở dạng phức thay vì vô hướng để tính tới góc pha. Điều này tốt, vì nó có nghĩa là mọi điều bạn đã học về mạch điện DC đều áp dụng cho điều bạn đang học ở đây. Ngoại lệ duy nhất cho sự nhất quán này là việc tính power, vốn đặc thù đến mức xứng đáng có một chương riêng cho chủ đề đó.

- **ÔN TẬP:**
- Trở kháng loại nào cũng cộng lại khi nối tiếp: Z<sub>Total</sub> = Z<sub>1</sub> + Z<sub>2</sub> + . . . Z<sub>n</sub>
- Dù trở kháng cộng lại khi nối tiếp, tổng trở kháng của một mạch có cả điện cảm lẫn điện dung có thể nhỏ hơn một hoặc nhiều trở kháng riêng lẻ, vì trở kháng điện cảm và điện dung nối tiếp có xu hướng triệt tiêu lẫn nhau. Điều này có thể dẫn tới sụt áp trên các linh kiện vượt quá điện áp nguồn!
- Mọi quy tắc và định luật của mạch DC đều áp dụng cho mạch AC, miễn là các giá trị được biểu diễn ở dạng phức thay vì vô hướng. Ngoại lệ duy nhất cho nguyên lý này là việc tính *power*, vốn rất khác đối với AC.

## 5.3 R, L và C song song

Ta có thể lấy chính các linh kiện từ mạch nối tiếp và sắp xếp lại thành cấu hình song song để có một mạch ví dụ dễ: (Hình 5.5)

![](images/p115_2.png)

Hình 5.5: Mạch ví dụ R, L và C song song.

Việc các linh kiện này giờ được nối song song thay vì nối tiếp hoàn toàn không ảnh hưởng gì tới trở kháng riêng lẻ của chúng. Miễn là nguồn power có cùng

![](images/p116_1.png)

Hình 5.6: Mạch ví dụ R, L và C song song với trở kháng thay cho giá trị linh kiện.

tần số như trước, cảm kháng và dung kháng sẽ không thay đổi chút nào: (Hình 5.6)

Với mọi giá trị linh kiện được biểu diễn thành trở kháng (Z), ta có thể lập bảng phân tích và tiến hành như trong bài toán ví dụ vừa rồi, chỉ khác là lần này tuân theo các quy tắc của mạch song song thay vì nối tiếp:

![](images/p116_2.png)

Biết rằng điện áp là như nhau trên mọi linh kiện trong mạch song song, ta có thể chuyển con số điện áp tổng vào mọi cột linh kiện trong bảng:

![](images/p116_3.png)

Giờ ta có thể áp dụng Định luật Ohm (I=E/Z) theo chiều dọc trong mỗi cột để xác định dòng điện qua mỗi linh kiện:

![](images/p117_1.png)

Có hai cách để tính dòng điện tổng và tổng trở kháng. Cách thứ nhất, ta có thể tính tổng trở kháng từ mọi trở kháng riêng lẻ mắc song song (Z<sub>Total</sub> = 1/(1/Z<sub>R</sub> + 1/Z<sub>L</sub> + 1/Z<sub>C</sub>), rồi tính dòng điện tổng bằng cách chia điện áp nguồn cho tổng trở kháng (I=E/Z). Tuy nhiên, giải phương trình trở kháng song song với số phức không phải là việc dễ, với tất cả các phép nghịch đảo (1/Z). Điều này càng đúng nếu bạn không may không có máy tính xử lý được số phức và buộc phải làm tất cả bằng tay (nghịch đảo các trở kháng riêng lẻ ở dạng cực, rồi chuyển tất cả sang dạng chữ nhật để cộng, rồi chuyển lại dạng cực cho phép nghịch đảo cuối cùng, rồi nghịch đảo). Cách thứ hai để tính dòng điện tổng và tổng trở kháng là cộng mọi dòng điện nhánh để có dòng điện tổng (dòng điện tổng trong mạch song song – AC hay DC – bằng tổng các dòng điện nhánh), rồi dùng Định luật Ohm để xác định tổng trở kháng từ điện áp tổng và dòng điện tổng (Z=E/I).

![](images/p117_2.png)

Phương pháp nào, nếu làm đúng, cũng sẽ cho đáp số đúng. Hãy thử phân tích mạch này bằng SPICE và xem điều gì xảy ra: (Hình 5.7)

![](images/p118_1.png)

Hình 5.7: Mạch SPICE ví dụ R, L và C song song. Các ký hiệu pin là nguồn điện áp “giả” (dummy) để SPICE dùng làm điểm đo dòng điện. Tất cả đều đặt ở 0 volt.

```
ac r-l-c circuit
v1 1 0 ac 120 sin
vi 1 2 ac 0
vir 2 3 ac 0
vil 2 4 ac 0
rbogus 4 5 1e-12
vic 2 6 ac 0
r1 3 0 250
l1 5 0 650m
c1 6 0 1.5u
.ac lin 1 60 60
.print ac i(vi) i(vir) i(vil) i(vic)
.print ac ip(vi) ip(vir) ip(vil) ip(vic)
.end
```

```
freq          i(vi)       i(vir)      i(vil)      i(vic)
6.000E+01     6.390E-01   4.800E-01   4.897E-01   6.786E-02
freq          ip(vi)      ip(vir)     ip(vil)     ip(vic)
6.000E+01    -4.131E+01   0.000E+00  -9.000E+01   9.000E+01
```

![](images/p119_1.png)

Phải dùng một chút mẹo để SPICE chạy như ta muốn trên mạch này (lắp các nguồn điện áp “giả” (dummy) ở mỗi nhánh để lấy con số dòng điện và lắp resistor “giả” ở nhánh inductor để tránh vòng nối trực tiếp từ inductor tới nguồn điện áp (inductor-to-voltage), thứ SPICE không chấp nhận), nhưng ta đã có được số đọc đúng. Hơn thế nữa, nhờ lắp các nguồn điện áp giả (meter đo dòng điện) đúng chiều, ta đã tránh được đặc điểm riêng của SPICE là in các con số dòng điện lệch pha 180<sup>o</sup>. Nhờ vậy, các số đọc pha dòng điện của ta khớp chính xác với các phép tính tay.

## 5.4 R, L và C nối tiếp-song song (Series-parallel)

Giờ ta đã thấy phân tích mạch AC nối tiếp và song song về cơ bản không khác gì phân tích mạch DC, nên chẳng có gì ngạc nhiên khi phân tích nối tiếp-song song (series-parallel) cũng vậy, chỉ là dùng số phức thay vì số vô hướng để biểu diễn điện áp, dòng điện và trở kháng.

Lấy mạch nối tiếp-song song (series-parallel) này làm ví dụ: (Hình 5.8)

![](images/p119_2.png)

Hình 5.8: Mạch ví dụ R, L và C nối tiếp-song song (series-parallel).

Việc đầu tiên, như thường lệ, là xác định giá trị trở kháng (Z) của mọi linh kiện dựa trên tần số của nguồn power AC. Để làm điều này, trước hết ta cần xác định giá trị điện kháng (X) của mọi inductor và capacitor, rồi chuyển các con số điện kháng (X) và điện trở (R) sang dạng trở kháng (Z) phù hợp:

![](images/p120_1.png)

Giờ ta có thể lập các giá trị ban đầu trong bảng:

![](images/p120_2.png)

Là một mạch *tổ hợp* nối tiếp-song song (series-parallel), ta phải quy nó về một tổng trở kháng qua nhiều hơn một bước. Bước đầu tiên là kết hợp L và C<sub>2</sub> thành một tổ hợp trở kháng nối tiếp, bằng cách cộng trở kháng của chúng với nhau. Sau đó, trở kháng đó sẽ được kết hợp song song với trở kháng của resistor, để có một tổ hợp trở kháng khác. Cuối cùng, đại lượng đó sẽ được cộng với trở kháng của C<sub>1</sub> để có tổng trở kháng.

Để bảng có thể theo kịp tất cả các bước này, cần thêm các cột vào bảng để mỗi bước đều được biểu diễn. Thêm cột theo chiều ngang vào bảng ở trên sẽ không thực tế vì lý do trình bày, nên tôi sẽ đặt một hàng cột mới ở bên dưới, mỗi cột được đặt tên theo tổ hợp linh kiện tương ứng:

![](images/p121_1.png)

Tính các trở kháng (tổ hợp) mới này sẽ đòi hỏi phép cộng phức cho các tổ hợp nối tiếp, và công thức “nghịch đảo” cho các trở kháng phức song song. Lần này, không có cách nào tránh công thức nghịch đảo: các con số cần thiết không thể tính ra theo cách nào khác!

![](images/p121_2.png)

Vì bảng thứ hai của ta có một cột “Total”, ta có thể yên tâm bỏ cột đó khỏi bảng thứ nhất. Điều này cho ta một bảng có bốn cột và một bảng khác có ba cột.

Giờ ta đã biết tổng trở kháng (818.34 Ω ∠-58.371<sup>o</sup>) và điện áp tổng (120 volt ∠0<sup>o</sup>), ta có thể áp dụng Định luật Ohm (I=E/Z) theo chiều dọc trong cột “Total” để có con số dòng điện tổng:

![](images/p122_1.png)

Tới đây ta tự hỏi: có linh kiện hay tổ hợp linh kiện nào chung điện áp tổng hoặc dòng điện tổng không? Trong trường hợp này, cả C<sub>1</sub> lẫn tổ hợp song song R//(L−−C<sub>2</sub>) có chung dòng điện (tổng), vì tổng trở kháng gồm hai bộ trở kháng nối tiếp. Do đó, ta có thể chuyển con số dòng điện tổng vào cả hai cột:

![](images/p122_2.png)

Giờ ta có thể tính sụt áp trên C<sub>1</sub> và tổ hợp nối tiếp-song song (series-parallel) R//(L−−C<sub>2</sub>) bằng Định luật Ohm (E=IZ) theo chiều dọc trong các cột đó của bảng:

![](images/p123_1.png)

Một cách kiểm tra lại (double-check) nhanh kết quả tại điểm này là xem sụt áp trên C<sub>1</sub> và tổ hợp nối tiếp-song song (series-parallel) R//(L−−C<sub>2</sub>) có thật sự cộng lại bằng điện áp tổng hay không. Theo Định luật Kirchhoff về Điện áp, chúng phải bằng nhau!

![](images/p123_2.png)

Bước vừa rồi chỉ là một biện pháp phòng ngừa. Trong một bài toán có nhiều bước như bài này, có rất nhiều cơ hội mắc lỗi. Những lần kiểm tra chéo (cross-checks) thỉnh thoảng như thế có thể giúp tiết kiệm rất nhiều công sức và sự bực bội không cần thiết nhờ phát hiện vấn đề trước bước cuối cùng của bài toán.

Sau khi đã giải ra sụt áp trên C<sub>1</sub> và tổ hợp R//(L−−C<sub>2</sub>), ta lại tự hỏi: những linh kiện nào khác có chung điện áp hoặc dòng điện? Trong trường hợp này, resistor (R) và tổ hợp của inductor với capacitor thứ hai (L−−C<sub>2</sub>) có chung điện áp, vì các bộ trở kháng đó song song với nhau. Do đó, ta có thể chuyển con số điện áp vừa giải ra vào các cột của R và L−−C<sub>2</sub>:

![](images/p124_1.png)

Giờ ta đã sẵn sàng tính dòng điện qua resistor và qua tổ hợp nối tiếp L−−C<sub>2</sub>. Tất cả những gì cần làm là áp dụng Định luật Ohm (I=E/Z) theo chiều dọc trong cả hai cột đó:

![](images/p124_2.png)

![](images/p125_1.png)

Một cách kiểm tra lại (double-check) nhanh khác tại điểm này là xem các con số dòng điện của L−−C<sub>2</sub> và R có cộng lại bằng dòng điện tổng không. Theo Định luật Kirchhoff về Dòng điện, chúng phải bằng nhau:

![](images/p125_2.png)

Vì L và C<sub>2</sub> được nối nối tiếp, và vì ta đã biết dòng điện qua trở kháng tổ hợp nối tiếp của chúng, ta có thể phân bổ con số dòng điện đó vào các cột L và C<sub>2</sub> theo quy tắc của mạch nối tiếp, theo đó các linh kiện nối tiếp có chung dòng điện:

![](images/p125_3.png)

Với một bước cuối cùng (thực ra là hai phép tính), ta có thể hoàn thành bảng phân tích cho mạch này. Với các con số trở kháng và dòng điện đã có cho L và C<sub>2</sub>, tất cả những gì cần làm là áp dụng Định luật Ohm (E=IZ) theo chiều dọc trong hai cột đó để tính sụt áp.

![](images/p126_1.png)

Giờ hãy chuyển sang SPICE để kiểm chứng kết quả bằng máy tính:

![](images/p126_2.png)

Hình 5.9: Mạch SPICE ví dụ R, L, C nối tiếp-song song (series-parallel).

Mỗi dòng của danh sách output SPICE cho điện áp, góc pha điện áp, dòng điện và góc pha dòng điện của C<sub>1</sub>, L, C<sub>2</sub> và R, theo thứ tự đó. Như bạn thấy, các con số này đúng là khớp với các con số tính tay (hand-calculated) trong bảng phân tích mạch.

Dù phân tích mạch AC nối tiếp-song song (series-parallel) có vẻ là một việc nặng nề, cần nhấn mạnh rằng thực sự không có gì mới ở đây ngoài việc dùng số phức. Định luật Ohm (ở dạng mới E=IZ) vẫn đúng, các định luật điện áp và dòng điện của Kirchhoff cũng vậy. Dù có nhiều khả năng mắc lỗi hơn khi thực hiện các phép tính số phức cần thiết, các nguyên lý và kỹ thuật cơ bản để rút gọn mạch nối tiếp-song song (series-parallel) hoàn toàn giống nhau.

```
ac series-parallel r-l-c circuit
v1 1 0 ac 120 sin
vit 1 2 ac 0
vilc 3 4 ac 0
vir 3 6 ac 0
c1 2 3 4.7u
l 4 5 650m
c2 5 0 1.5u
r 6 0 470
.ac lin 1 60 60
.print ac v(2,3) vp(2,3) i(vit) ip(vit)
.print ac v(4,5) vp(4,5) i(vilc) ip(vilc)
.print ac v(5,0) vp(5,0) i(vilc) ip(vilc)
.print ac v(6,0) vp(6,0) i(vir) ip(vir)
.end

freq          v(2,3)      vp(2,3)     i(vit)      ip(vit)     C1
6.000E+01     8.276E+01  -3.163E+01   1.466E-01   5.837E+01

freq          v(4,5)      vp(4,5)     i(vilc)     ip(vilc)    L
6.000E+01     1.059E+01  -1.388E+02   4.323E-02   1.312E+02

freq          v(5)        vp(5)       i(vilc)     ip(vilc)    C2
6.000E+01     7.645E+01   4.122E+01   4.323E-02   1.312E+02

freq          v(6)        vp(6)       i(vir)      ip(vir)     R
6.000E+01     6.586E+01   4.122E+01   1.401E-01   4.122E+01
```

- **ÔN TẬP:**
- Phân tích mạch AC nối tiếp-song song (series-parallel) gần như giống hệt mạch DC nối tiếp-song song (series-parallel). Khác biệt thực chất duy nhất là mọi con số và phép tính đều ở dạng phức (không phải vô hướng).
- Điều quan trọng cần nhớ là trước khi có thể bắt đầu rút gọn (đơn giản hoá) nối tiếp-song song (series-parallel), bạn phải xác định trở kháng (Z) của mọi resistor, inductor và capacitor. Bằng cách đó, mọi giá trị linh kiện sẽ được biểu diễn theo cùng một đại lượng (Z) thay vì một mớ hỗn hợp không tương thích gồm điện trở (R), điện cảm (L) và điện dung (C).

## 5.5 Điện nạp (Susceptance) và dẫn nạp (Admittance)

Khi học mạch DC, người học về điện bắt gặp một thuật ngữ có nghĩa ngược với điện trở: *conductance* (điện dẫn). Đây là một thuật ngữ hữu ích khi tìm hiểu công thức toán học cho điện trở song song: R<sub>parallel</sub> = 1 / (1/R<sub>1</sub> + 1/R<sub>2</sub> + . . . 1/R<sub>n</sub>). Không như điện trở, vốn giảm đi khi có thêm linh kiện song song trong mạch, điện dẫn chỉ đơn giản là cộng lại. Về mặt toán học, điện dẫn là nghịch đảo của điện trở, và mỗi số hạng 1/R trong “công thức điện trở song song” thực ra là một điện dẫn.

Trong khi thuật ngữ “điện trở” biểu thị mức độ cản trở dòng electron trong mạch, “điện dẫn” biểu thị mức độ dễ dàng mà electron có thể chạy. Điện trở là số đo mạch *cản trở* dòng điện bao nhiêu, còn điện dẫn là số đo mạch *dẫn* dòng điện bao nhiêu. Điện dẫn từng được đo bằng đơn vị *mho*, tức “ohm” đánh vần ngược. Ngày nay, đơn vị đo đúng là *Siemens*. Khi ký hiệu trong công thức toán học, chữ cái đúng dùng cho điện dẫn là “G”.

Các linh kiện điện kháng như inductor và capacitor cản trở dòng electron theo thời gian, chứ không phải bằng một lực ma sát không đổi như resistor. Ta gọi sự cản trở dựa trên thời gian (time-based) này là *reactance* (điện kháng), và giống như điện trở, ta cũng đo nó bằng đơn vị *ohm*.

Cũng như điện dẫn là đại lượng bù của điện trở, cũng có một đại lượng bù của điện kháng, gọi là *susceptance* (điện nạp). Về mặt toán học, nó bằng 1/X, nghịch đảo của điện kháng. Giống như điện dẫn, nó từng được đo bằng đơn vị mho, nhưng ngày nay được đo bằng Siemens. Ký hiệu toán học của nó là “B”, không may lại trùng với ký hiệu dùng để biểu diễn mật độ từ thông.

Các thuật ngữ “reactance” và “susceptance” có một logic ngôn ngữ nhất định, giống như resistance và conductance. Trong khi reactance là số đo mạch *phản ứng* (reacts) chống lại sự thay đổi dòng điện theo thời gian bao nhiêu, susceptance là số đo mạch *dễ tiếp nhận* (susceptible) việc dẫn một dòng điện biến thiên bao nhiêu.

Nếu ai đó được giao xác định hiệu ứng tổng của một số điện kháng thuần nối song song (parallel-connected), có thể chuyển mỗi điện kháng (X) thành một điện nạp (B), rồi cộng các điện nạp thay vì giảm các điện kháng: X<sub>parallel</sub> = 1/(1/X<sub>1</sub> + 1/X<sub>2</sub> + . . . 1/X<sub>n</sub>). Giống như điện dẫn (G), điện nạp (B) cộng lại khi song song và giảm đi khi nối tiếp. Cũng giống như điện dẫn, điện nạp là một đại lượng vô hướng.

Khi các linh kiện điện trở và điện kháng được nối với nhau, hiệu ứng kết hợp của chúng không còn có thể phân tích bằng các đại lượng vô hướng điện trở (R) và điện kháng (X). Tương tự, các con số điện dẫn (G) và điện nạp (B) hữu ích nhất trong các mạch mà hai loại cản trở không trộn lẫn, tức là hoặc mạch thuần điện trở (điện dẫn), hoặc mạch thuần điện kháng (điện nạp). Để biểu diễn và định lượng hiệu ứng của các linh kiện điện trở và điện kháng trộn lẫn, ta đã phải có một thuật ngữ mới: *impedance* (trở kháng), đo bằng ohm và ký hiệu bằng chữ “Z”.

Để nhất quán, ta cần một đại lượng bù biểu diễn nghịch đảo của trở kháng. Tên của đại lượng này là *admittance* (dẫn nạp). Dẫn nạp được đo bằng (đoán xem?) đơn vị Siemens, và ký hiệu của nó là “Y”. Giống như trở kháng, dẫn nạp là một đại lượng phức chứ không phải vô hướng. Một lần nữa, ta thấy một logic nhất định trong việc đặt tên thuật ngữ mới này: trong khi impedance là số đo dòng điện xoay chiều bị *cản trở* (impeded) bao nhiêu trong mạch, admittance là số đo dòng điện được *cho phép* (admitted) bao nhiêu.

Với một máy tính khoa học có khả năng xử lý số học số phức ở cả dạng cực lẫn dạng chữ nhật, có thể bạn sẽ không bao giờ phải làm việc với các con số điện nạp (B) hay dẫn nạp (Y). Dù vậy, hãy biết về sự tồn tại và ý nghĩa của chúng.

## 5.6 Tóm tắt

Trừ ngoại lệ đáng chú ý là các phép tính power (P), mọi phép tính mạch AC đều dựa trên cùng các nguyên lý chung như các phép tính mạch DC. Khác biệt đáng kể duy nhất là các phép tính AC dùng đại lượng phức còn các phép tính DC dùng đại lượng vô hướng. Định luật Ohm, Định luật Kirchhoff, và cả các định lý mạng học trong DC vẫn đúng với AC khi điện áp, dòng điện và trở kháng đều được biểu diễn bằng số phức. Các chiến lược khắc phục sự cố áp dụng cho mạch DC cũng đúng cho AC, dù AC chắc chắn có thể khó làm việc hơn do có góc pha mà multimeter cầm tay không đo được.

Power là một chủ đề hoàn toàn khác, và sẽ được trình bày trong một chương riêng của cuốn sách này. Vì power trong một mạch điện kháng vừa được hấp thụ vừa được giải phóng – chứ không chỉ bị tiêu tán như với resistor – việc xử lý nó bằng toán học đòi hỏi áp dụng lượng giác trực tiếp hơn để giải.

Khi phải phân tích một mạch AC, bước đầu tiên là chuyển mọi giá trị linh kiện resistor, inductor và capacitor thành trở kháng (Z), dựa trên tần số của nguồn power. Sau đó, tiến hành theo cùng các bước và chiến lược đã học để phân tích mạch DC, dùng dạng “mới” của Định luật Ohm: E=IZ ; I=E/Z ; và Z=E/I

Hãy nhớ rằng chỉ những con số tính toán biểu diễn ở dạng *cực* mới áp dụng trực tiếp cho số đo thực nghiệm của điện áp và dòng điện. Ký hiệu dạng chữ nhật chỉ là một công cụ hữu ích để ta cộng và trừ các đại lượng phức với nhau. Ký hiệu dạng cực, nơi độ lớn (độ dài vector) liên hệ trực tiếp với độ lớn của điện áp hoặc dòng điện đo được, và góc liên hệ trực tiếp với độ lệch pha tính bằng độ, là cách thực tế nhất để biểu diễn các đại lượng phức khi phân tích mạch.

## 5.7 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
