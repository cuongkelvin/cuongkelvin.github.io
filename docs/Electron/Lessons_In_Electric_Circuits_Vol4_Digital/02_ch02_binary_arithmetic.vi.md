# Chương 2: SỐ HỌC NHỊ PHÂN (BINARY ARITHMETIC)

## 2.1 Con số so với hệ đếm

Điều thiết yếu là phải hiểu rằng loại hệ đếm dùng để biểu diễn con số không hề ảnh hưởng đến kết quả của bất kỳ phép tính số học nào (cộng, trừ, nhân, chia, khai căn, lũy thừa hay logarit). Một con số thì vẫn là con số; một cộng một luôn bằng hai (miễn là ta đang làm việc với số *thực*), bất kể bạn ký hiệu một, một và hai như thế nào. Một số nguyên tố ở dạng thập phân vẫn là số nguyên tố khi được viết ở dạng nhị phân, bát phân hay thập lục phân. π vẫn là tỷ số giữa chu vi và đường kính của một hình tròn, bất kể bạn dùng (những) ký hiệu nào để ghi giá trị của nó. Các hàm thiết yếu và mối quan hệ qua lại của toán học không bị ảnh hưởng bởi hệ thống ký hiệu cụ thể mà ta có thể chọn để biểu diễn các đại lượng. Sự phân biệt giữa *con số* và *hệ đếm* này là điều cốt yếu cần hiểu.

Sự khác biệt cốt lõi giữa hai thứ này giống như sự khác biệt giữa một vật và (các) từ nói mà ta gắn với nó. Một ngôi nhà vẫn là ngôi nhà, bất kể ta gọi nó bằng tên tiếng Anh *house* hay tên tiếng Tây Ban Nha *casa*. Cái thứ nhất là vật thật, còn cái thứ hai chỉ là ký hiệu cho vật đó.

Dù vậy, thực hiện một phép toán số học đơn giản như phép cộng (tính tay) ở dạng nhị phân có thể gây bối rối cho người chỉ quen làm việc với hệ đếm thập phân. Trong bài này, ta sẽ tìm hiểu các kỹ thuật dùng để thực hiện các phép toán số học đơn giản trên số nhị phân, vì chính các kỹ thuật này sẽ được dùng khi thiết kế mạch điện tử để làm việc tương tự. Có thể bạn coi việc cộng trừ bằng tay là đương nhiên, vì đã dùng máy tính bỏ túi quá lâu, nhưng sâu bên trong mạch của chiếc máy tính đó, tất cả các phép toán ấy đều được thực hiện ”bằng tay”, dùng hệ đếm nhị phân. Để hiểu việc đó được thực hiện thế nào, ta cần ôn lại những điều cơ bản của số học.

## 2.2 Phép cộng nhị phân

Cộng các số nhị phân là một việc rất đơn giản, và rất giống phép cộng tay các số thập phân. Cũng như với số thập phân, bạn bắt đầu bằng cách cộng các bit (chữ số) từng cột một, hay từng trọng số vị trí một, từ phải sang trái. Khác với phép cộng thập phân, có rất ít quy tắc phải nhớ khi cộng các bit nhị phân:

```
0 + 0 = 0
1 + 0 = 1
0 + 1 = 1
1 + 1 = 10
1 + 1 + 1 = 11
```

Cũng như phép cộng thập phân, khi tổng trong một cột là một số hai bit (two-bit), tức hai chữ số (two-digit), con số có trọng số nhỏ nhất được viết làm một phần của tổng và con số có trọng số lớn nhất được ”nhớ” sang cột kế tiếp bên trái. Hãy xét các ví dụ sau:

```
.                          11  1 <--- Carry bits ----->  11
.     1001101             1001001                     1000111
.   + 0010010           + 0011001                   + 0010110
.   ---------           ---------                   ---------
.     1011111             1100010                     1011101
```

Bài toán cộng bên trái không cần nhớ bit nào, vì tổng các bit trong mỗi cột đều là 1 hoặc 0, không phải 10 hay 11. Trong hai bài kia, chắc chắn có các bit phải nhớ, nhưng quá trình cộng vẫn khá đơn giản.

Như ta sẽ thấy sau này, có những cách xây dựng mạch điện tử để thực hiện chính việc cộng này, bằng cách biểu diễn mỗi bit của mỗi số nhị phân bằng một tín hiệu điện áp (hoặc ”cao” cho 1, hoặc ”thấp” cho 0). Đây chính là nền tảng của mọi phép tính số học mà máy tính digital hiện đại thực hiện.

## 2.3 Số nhị phân âm

Vì phép cộng dễ thực hiện, ta có thể thực hiện phép trừ bằng cùng kỹ thuật đó chỉ bằng cách biến một trong hai số thành số âm. Ví dụ, bài toán trừ 7 - 5 về bản chất giống bài toán cộng 7 + (-5). Vì ta đã biết cách biểu diễn số dương ở dạng nhị phân, tất cả những gì ta cần biết bây giờ là cách biểu diễn các số âm tương ứng, và ta sẽ có thể làm phép trừ.

Thông thường, ta biểu diễn một số thập phân âm bằng cách đặt dấu trừ ngay bên trái chữ số có nghĩa lớn nhất, giống như ví dụ ở trên với -5. Tuy nhiên, toàn bộ mục đích của việc dùng ký hiệu nhị phân là để xây dựng các mạch bật/tắt có thể biểu diễn giá trị bit dưới dạng điện áp (2 giá trị thay thế: hoặc ”cao” hoặc ”thấp”). Trong bối cảnh này, ta không có điều kiện dùng ký hiệu thứ ba như dấu ”trừ”, vì các mạch này chỉ có thể bật hoặc tắt (hai trạng thái có thể có). Một giải pháp là dành riêng một bit (mạch) không làm gì khác ngoài biểu diễn dấu toán học:

```
.                        101₂ = 5₁₀   (positive)
.
.  Extra bit, representing sign (0=positive, 1=negative)
.                       |
.                       0101₂ = 5₁₀   (positive)
.
.  Extra bit, representing sign (0=positive, 1=negative)
.                       |
.                       1101₂ = -5₁₀  (negative)
```

Như bạn thấy, ta phải cẩn thận khi bắt đầu dùng bit cho bất kỳ mục đích nào khác ngoài các giá trị có trọng số theo vị trí (place-weighted) chuẩn. Nếu không, 1101<sub>2</sub> có thể bị hiểu nhầm là số mười ba trong khi thực ra ta muốn biểu diễn âm năm. Để mọi thứ rõ ràng ở đây, trước hết ta phải quyết định cần bao nhiêu bit để biểu diễn những số lớn nhất mà ta sẽ làm việc, rồi bảo đảm không vượt quá độ dài trường bit đó trong các phép toán số học. Với ví dụ trên, tôi đã tự giới hạn ở việc biểu diễn các số từ âm bảy (1111<sub>2</sub>) đến dương bảy (0111<sub>2</sub>), và không hơn, bằng cách dùng bit thứ tư làm bit ”dấu”. Chỉ khi xác lập các giới hạn này trước, tôi mới tránh được việc nhầm một số âm với một số dương lớn hơn.

Biểu diễn âm năm là 1101<sub>2</sub> là một ví dụ của hệ *dấu-độ lớn* (*sign-magnitude*) trong hệ đếm nhị phân âm. Bằng cách dùng bit ngoài cùng bên trái làm chỉ báo dấu chứ không phải một giá trị có trọng số theo vị trí (place-weighted), tôi hy sinh dạng ”thuần” của ký hiệu nhị phân để đổi lấy một lợi thế thực tế: biểu diễn được số âm. Bit ngoài cùng bên trái được đọc là dấu, dương hoặc âm, và các bit còn lại được diễn giải theo ký hiệu nhị phân chuẩn: từ trái sang phải, trọng số vị trí là bội số của hai.

Dù cách tiếp cận dấu-độ lớn (sign-magnitude) đơn giản như vậy, nó không thực tế lắm cho mục đích số học. Chẳng hạn, làm sao tôi cộng âm năm (1101<sub>2</sub>) với bất kỳ số nào khác bằng kỹ thuật cộng nhị phân chuẩn? Tôi sẽ phải nghĩ ra một cách cộng mới để nó hoạt động được, và nếu làm vậy thì thà tôi làm luôn bằng phép trừ tay cho xong; chẳng có lợi thế số học nào trong việc dùng số âm để thực hiện phép trừ thông qua phép cộng nếu ta phải làm với hệ đếm dấu-độ lớn (sign-magnitude), mà đó lại chính là mục tiêu của ta!

Có một phương pháp khác để biểu diễn số âm, dùng được với kỹ thuật cộng tay quen thuộc, và cũng hợp lý hơn xét từ góc độ hệ đếm có trọng số theo vị trí (place-weighted), gọi là *phép lấy bù* (*complementation*). Với chiến lược này, ta giao cho bit ngoài cùng bên trái một mục đích đặc biệt, giống như với cách tiếp cận dấu-độ lớn (sign-magnitude), và xác định giới hạn số giống như trước. Tuy nhiên, lần này, bit ngoài cùng bên trái không chỉ là bit dấu; thay vào đó, nó mang một giá trị trọng số vị trí (place-weight) âm. Ví dụ, giá trị âm năm sẽ được biểu diễn như sau:

```
Extra bit, place weight = negative eight
.                    |
.                    1011₂ = 5₁₀  (negative)
.
.          (1 x -8₁₀) +  (0 x 4₁₀)  +  (1 x 2₁₀) +  (1 x 1₁₀) =  -5₁₀
```

Với ba bit bên phải có thể biểu diễn độ lớn từ không đến bảy, và bit ngoài cùng bên trái biểu diễn hoặc không hoặc âm tám, ta có thể biểu diễn thành công bất kỳ số nguyên nào từ âm bảy (1001<sub>2</sub> = -8<sub>10</sub> + 1<sub>10</sub> = -7<sub>10</sub>) đến dương bảy (0111<sub>2</sub> = 0<sub>10</sub> + 7<sub>10</sub> = 7<sub>10</sub>).

Biểu diễn số dương theo sơ đồ này (với bit thứ tư được chỉ định làm trọng số âm) không khác gì ký hiệu nhị phân thông thường. Tuy nhiên, biểu diễn số âm thì không hoàn toàn đơn giản như vậy:

```
zero             0000
positive one     0001          negative one     1111
positive two     0010          negative two     1110
positive three   0011          negative three   1101
positive four    0100          negative four    1100
positive five    0101          negative five    1011
positive six     0110          negative six     1010
positive seven   0111          negative seven   1001
.                              negative eight   1000
```

Lưu ý rằng các số nhị phân âm ở cột bên phải, là tổng của ba bit bên phải cộng với âm tám của bit ngoài cùng bên trái, không ”đếm” theo cùng thứ tự với các số nhị phân dương ở cột bên trái. Thay vào đó, ba bit bên phải phải được đặt đúng giá trị để khi cộng với giá trị vị trí âm tám của bit ngoài cùng bên trái thì bằng tổng (âm) mong muốn.

Ba bit bên phải đó được gọi là *bù hai* (*two’s complement*) của số dương tương ứng. Hãy xét phép so sánh sau:

```
positive number       two’s complement
---------------       ----------------
001                    111
010                    110
011                    101
100                    100
101                    011
110                    010
111                    001
```

Trong trường hợp này, với bit trọng số âm là bit thứ tư (giá trị vị trí âm tám), bù hai của bất kỳ số dương nào sẽ là giá trị cần cộng với âm tám để được số âm tương ứng của giá trị dương đó. May thay, có một cách dễ để tìm bù hai của bất kỳ số nhị phân nào: chỉ cần đảo tất cả các bit của số đó, đổi mọi số 1 thành 0 và ngược lại (để được cái gọi là *bù một* (*one’s complement*)) rồi cộng thêm một! Ví dụ, để có bù hai của năm (101<sub>2</sub>), trước hết ta đảo tất cả các bit để được 010<sub>2</sub> (”bù một”), rồi cộng một để được 011<sub>2</sub>, tức -5<sub>10</sub> ở dạng bù hai ba bit (three-bit).

Thú vị là việc tạo bù hai của một số nhị phân cũng cho kết quả như vậy nếu bạn thao tác trên *tất cả* các bit, kể cả bit (dấu) ngoài cùng bên trái, cùng lúc với các bit độ lớn. Hãy thử với ví dụ trước, đổi dương năm thành âm năm, nhưng thực hiện quá trình lấy bù trên cả bốn bit. Ta phải nhớ đưa bit dấu 0 (dương) vào số ban đầu, năm (0101<sub>2</sub>). Trước hết, đảo tất cả các bit để được bù một: 1010<sub>2</sub>. Sau đó, cộng một, ta được kết quả cuối cùng: 1011<sub>2</sub>, tức -5<sub>10</sub> biểu diễn ở dạng bù hai bốn bit (four-bit).

Điều cực kỳ quan trọng cần nhớ là vị trí của bit trọng số âm (negative-weight) phải được xác định trước khi có thể thực hiện bất kỳ phép chuyển đổi bù hai nào. Nếu trường số nhị phân của ta được quy định sao cho bit thứ tám là bit trọng số âm (negative-weight) (10000000<sub>2</sub>), ta sẽ phải xác định bù hai dựa trên cả bảy bit còn lại. Ở đây, bù hai của năm (0000101<sub>2</sub>) sẽ là 1111011<sub>2</sub>. Một số dương năm trong hệ này sẽ được biểu diễn là 00000101<sub>2</sub>, và âm năm là 11111011<sub>2</sub>.

## 2.4 Phép trừ

Ta có thể trừ một số nhị phân cho một số khác bằng các kỹ thuật chuẩn được điều chỉnh từ số thập phân (trừ từng cặp bit, từ phải sang trái, ”mượn” từ các bit bên trái khi cần). Tuy nhiên, nếu ta có thể tận dụng kỹ thuật cộng nhị phân vốn đã quen thuộc (và dễ hơn) để làm phép trừ thì sẽ tốt hơn. Như ta vừa học, ta có thể biểu diễn số nhị phân âm bằng phương pháp ”bù hai” và một bit trọng số vị trí (place-weight) âm. Ở đây, ta sẽ dùng các số nhị phân âm đó để trừ thông qua phép cộng. Đây là một bài toán mẫu:

```
Subtraction: 7₁₀ - 5₁₀        Addition equivalent:  7₁₀ + (-5₁₀)
```

Nếu tất cả những gì ta cần là biểu diễn bảy và âm năm ở dạng nhị phân (đã lấy bù hai), thì tất cả những gì ta cần là ba bit cộng với bit trọng số âm (negative-weight):

```
positive seven = 0111₂
negative five  = 1011₂
```

Bây giờ, hãy cộng chúng lại với nhau:

```
.                    1111  <--- Carry bits
.                     0111
.                   + 1011
.                   ------
.                    10010
.                    |
.             Discard extra bit
.
.            Answer = 0010₂
```

Vì ta đã định nghĩa trường bit của số là ba bit cộng với bit trọng số âm (negative-weight), bit thứ năm trong kết quả (1) sẽ bị loại bỏ để cho ta kết quả 0010<sub>2</sub>, tức dương hai, là đáp số đúng.

Một cách khác để hiểu tại sao ta loại bỏ bit thừa đó là nhớ rằng bit ngoài cùng bên trái của số bên dưới mang trọng số âm, trong trường hợp này bằng âm tám. Khi ta cộng hai số nhị phân này với nhau, điều ta thực sự làm với các MSB là trừ MSB của số bên dưới khỏi MSB của số bên trên. Trong phép trừ, ta không bao giờ ”nhớ” một chữ số hay bit sang trọng số vị trí (place-weight) kế tiếp bên trái.

Hãy thử một ví dụ khác, lần này với số lớn hơn. Nếu muốn cộng -25<sub>10</sub> với 18<sub>10</sub>, trước hết ta phải quyết định trường bit nhị phân cần lớn đến mức nào. Để biểu diễn số lớn nhất (theo giá trị tuyệt đối) trong bài toán, là hai mươi lăm (twenty-five), ta cần ít nhất năm bit, cộng thêm bit thứ sáu làm bit trọng số âm (negative-weight). Hãy bắt đầu bằng cách biểu diễn dương hai mươi lăm (twenty-five), rồi tìm bù hai và ghép tất cả lại thành một số:

```
+25₁₀ = 011001₂ (showing all six bits)
One’s complement of 11001₂ = 100110₂
One’s complement + 1 = two’s complement = 100111₂
-25₁₀ = 100111₂
```

Về bản chất, ta đang biểu diễn âm hai mươi lăm (twenty-five) bằng cách dùng bit trọng số âm (negative-weight) (bit thứ sáu) có giá trị âm ba mươi hai (thirty-two), cộng với dương bảy (nhị phân 111<sub>2</sub>).

Bây giờ, hãy biểu diễn dương mười tám ở dạng nhị phân, ghi đủ cả sáu bit:

```
.              18₁₀ = 010010₂
.
.       Now, let’s add them together and see what we get:
.
.                     11   <--- Carry bits
.                   100111
.                 + 010010
.                 --------
.                   111001
```

Vì không có bit ”thừa” nào ở bên trái, nên không có bit nào phải loại bỏ. Bit ngoài cùng bên trái của kết quả là 1, nghĩa là kết quả là số âm, ở dạng bù hai, đúng như phải thế. Đổi kết quả sang dạng thập phân bằng cách cộng tất cả các bit nhân với giá trị trọng số tương ứng, ta được:

```
(1 x -32₁₀) +  (1 x 16₁₀)  +  (1 x 8₁₀) +  (1 x 1₁₀) = -7₁₀
```

Quả thật, -7<sub>10</sub> là tổng đúng của -25<sub>10</sub> và 18<sub>10</sub>.

## 2.5 Tràn số

Một điều cần lưu ý với số nhị phân có dấu là hiện tượng *tràn số* (*overflow*), khi kết quả của một bài toán cộng hay trừ vượt quá độ lớn có thể biểu diễn bằng số bit đã phân bổ. Hãy nhớ rằng vị trí của bit dấu được cố định ngay từ đầu bài toán. Với bài toán ví dụ vừa rồi, ta đã dùng năm bit nhị phân để biểu diễn độ lớn của số, và bit ngoài cùng bên trái (left-most) (bit thứ sáu) làm bit trọng số âm (negative-weight), hay bit dấu. Với năm bit để biểu diễn độ lớn, ta có phạm vi biểu diễn 2<sup>5</sup>, tức ba mươi hai (thirty-two) bước nguyên từ 0 đến cực đại. Điều này có nghĩa là ta có thể biểu diễn một số cao nhất là +31<sub>10</sub> (011111<sub>2</sub>), hoặc thấp nhất là -32<sub>10</sub> (100000<sub>2</sub>). Nếu ta lập một bài toán cộng với hai số nhị phân, dùng bit thứ sáu làm dấu, và kết quả hoặc vượt quá +31<sub>10</sub> hoặc nhỏ hơn -32<sub>10</sub>, đáp số của ta sẽ sai. Hãy thử cộng 17<sub>10</sub> và 19<sub>10</sub> để xem tình trạng tràn số này xảy ra thế nào với các số dương quá lớn:

```
.       17₁₀ = 10001₂            19₁₀ = 10011₂
.
.                           1  11  <--- Carry bits
.    (Showing sign bits)    010001
.                         + 010011
.                         --------
.                           100100
```

Kết quả (100100<sub>2</sub>), khi diễn giải với bit thứ sáu là hàng -32<sub>10</sub>, thực ra bằng -28<sub>10</sub>, chứ không phải +36<sub>10</sub> như ta phải nhận được khi cộng +17<sub>10</sub> với +19<sub>10</sub>! Rõ ràng, kết quả này không đúng. Sai ở đâu? Câu trả lời nằm ở các giới hạn của trường số sáu bit (six-bit) mà ta đang làm việc. Vì độ lớn của tổng thực sự và đúng (36<sub>10</sub>) vượt quá giới hạn cho phép của trường bit đã chỉ định, ta gặp *lỗi tràn số* (*overflow error*). Nói đơn giản, sáu vị trí không đủ bit để biểu diễn tổng đúng, nên bất cứ con số nào ta nhận được bằng chiến lược loại bỏ bit ”nhớ” ngoài cùng bên trái (left-most) đều sẽ sai.

Một lỗi tương tự sẽ xảy ra nếu ta cộng hai số âm với nhau để được một tổng quá thấp so với trường nhị phân sáu bit (six-bit). Hãy thử cộng -17<sub>10</sub> và -19<sub>10</sub> để xem điều này diễn ra thế nào (hay không diễn ra, tuỳ trường hợp!):

```
.      -17₁₀ = 101111₂           -19₁₀ = 101101₂
.
.                          1 1111  <--- Carry bits
.    (Showing sign bits)    101111
.                         + 101101
.                         --------
.                          1011100
.                          |
.                  Discard extra bit
.
FINAL ANSWER:   011100₂   = +28₁₀
```

Kết quả (sai) là *dương* hai mươi tám (twenty-eight). Việc tổng thực sự của âm mười bảy và âm mười chín quá thấp để có thể biểu diễn đúng bằng một trường độ lớn năm bit và một bit dấu thứ sáu là nguyên nhân gốc rễ của khó khăn này.

Hãy thử lại hai bài toán này, nhưng lần này dùng bit thứ bảy làm bit dấu, và cho phép dùng 6 bit để biểu diễn độ lớn:

```
.         17₁₀ + 19₁₀                    (-17₁₀) + (-19₁₀)
.
.          1  11                           11 1111
.         0010001                           1101111
.       + 0010011                         + 1101101
.       ---------                         ---------
.         0100100₂                         11011100₂
.                                          |
.                                  Discard extra bit
.
. ANSWERS:  0100100₂ = +36₁₀
.           1011100₂ = -36₁₀
```

Bằng cách dùng các trường bit đủ lớn để chứa độ lớn của các tổng, ta có được các đáp số đúng.

Trong các bài toán mẫu này, ta đã có thể phát hiện lỗi tràn số bằng cách làm các bài toán cộng ở dạng thập phân rồi so sánh kết quả với đáp số nhị phân. Ví dụ, khi cộng +17<sub>10</sub> và +19<sub>10</sub>, ta biết đáp số *phải* là +36<sub>10</sub>, nên khi tổng nhị phân ra -28<sub>10</sub>, ta biết là đã có gì đó sai. Mặc dù đây là một cách hợp lệ để phát hiện tràn số, nó không hiệu quả lắm. Rốt cuộc, toàn bộ ý tưởng của phép lấy bù là để có thể cộng các số nhị phân một cách tin cậy mà không phải kiểm tra lại (double-check) kết quả bằng cách cộng các số đó ở dạng thập phân! Điều này đặc biệt đúng cho mục đích xây dựng mạch điện tử để cộng các đại lượng nhị phân: mạch phải có khả năng tự kiểm tra tràn số mà không cần sự giám sát của một con người đã biết sẵn đáp số đúng.

Điều ta cần là một phương pháp phát hiện lỗi (error-detection) đơn giản, không đòi hỏi thêm phép tính số học nào. Có lẽ giải pháp tinh tế nhất là kiểm tra *dấu* của tổng và so sánh nó với dấu của các số được cộng. Rõ ràng, hai số dương cộng với nhau phải cho kết quả dương, và hai số âm cộng với nhau phải cho kết quả âm. Hãy để ý rằng bất cứ khi nào có tình trạng tràn số trong các bài toán ví dụ, dấu của tổng luôn *ngược* với dấu của hai số được cộng: +17<sub>10</sub> cộng +19<sub>10</sub> cho -28<sub>10</sub>, hoặc -17<sub>10</sub> cộng -19<sub>10</sub> cho +28<sub>10</sub>. Chỉ bằng cách kiểm tra dấu, ta đã có thể biết có gì đó sai.

Nhưng còn các trường hợp một số dương được cộng với một số âm thì sao? Tổng phải mang dấu gì thì mới đúng? Hay chính xác hơn, dấu nào của tổng nhất định cho thấy có lỗi tràn số? Câu trả lời cho điều này cũng tinh tế không kém: sẽ *không bao giờ* có lỗi tràn số khi cộng hai số trái dấu với nhau! Lý do trở nên rõ ràng khi xét bản chất của tràn số. Tràn số xảy ra khi độ lớn của một số vượt quá phạm vi cho phép bởi kích thước của trường bit. Tổng của hai số cùng dấu (identically-signed) hoàn toàn có thể vượt quá phạm vi trường bit của hai số đó, nên trong trường hợp này có khả năng tràn số. Tuy nhiên, nếu một số dương được cộng với một số âm, tổng sẽ luôn gần không hơn cả hai số được cộng: độ lớn của nó *phải* nhỏ hơn độ lớn của mỗi số ban đầu, nên không thể có tràn số.

May thay, kỹ thuật phát hiện tràn số này dễ triển khai bằng mạch điện tử, và nó là một tính năng chuẩn trong các mạch cộng digital: một chủ đề cho chương sau.

## 2.6 Nhóm bit

Lý do duy nhất để học và dùng hệ đếm nhị phân trong điện tử là để hiểu cách thiết kế, xây dựng và xử lý sự cố các mạch biểu diễn và xử lý các đại lượng số ở dạng digital. Vì hệ đếm bit nhị phân hai trị (bivalent), tức hai giá trị (two-valued), rất dễ biểu diễn bằng các trạng thái ”bật” và ”tắt” của transistor (lần lượt là bão hoà và ngắt), việc thiết kế và xây dựng các mạch tận dụng nguyên lý này để thực hiện các phép tính nhị phân là hợp lý.

Nếu ta xây dựng một mạch để biểu diễn một số nhị phân, ta sẽ phải phân bổ đủ mạch transistor để biểu diễn số bit mà ta mong muốn. Nói cách khác, khi thiết kế một mạch digital, trước hết ta phải quyết định muốn có thể biểu diễn bao nhiêu bit (tối đa), vì mỗi bit cần một mạch bật/tắt để biểu diễn nó. Điều này tương tự như thiết kế một bàn tính để biểu diễn số thập phân theo cách digital: ta phải quyết định muốn xử lý bao nhiêu chữ số trên dụng cụ ”máy tính” thô sơ này, vì mỗi chữ số cần một thanh riêng với các hạt của nó.

![](images/p036_1.png)

Một bàn tính mười thanh (ten-rod) có thể biểu diễn một số thập phân mười chữ số (ten-digit), tức giá trị lớn nhất là 9,999,999,999. Nếu muốn biểu diễn một số lớn hơn trên bàn tính này, ta sẽ không làm được, trừ khi có thể gắn thêm thanh vào nó.

Trong thiết kế máy tính điện tử digital, người ta thường thiết kế hệ thống theo một ”độ rộng bit” (”bit width”) chung: số bit tối đa được phân bổ để biểu diễn các đại lượng số. Các máy tính digital đời đầu xử lý bit theo nhóm bốn hoặc tám. Các hệ thống hiện đại hơn xử lý số theo cụm 32 bit trở lên. Để tiện diễn đạt ”độ rộng bit” của những cụm như vậy trong máy tính digital, người ta đặt những tên gọi riêng cho các cách nhóm phổ biến hơn.

Tám bit, được nhóm lại để tạo thành một đại lượng nhị phân duy nhất, được gọi là một *byte*. Bốn bit, được nhóm lại thành một số nhị phân, được gọi bằng cái tên hài hước *nibble*, thường được viết là *nybble*.

Rất nhiều thuật ngữ đã ra đời sau byte và nibble để gọi tên những cách nhóm bit nhị phân cụ thể. Hầu hết các thuật ngữ nêu ở đây là không chính thức, và chưa được bất kỳ nhóm tiêu chuẩn hay tổ chức có thẩm quyền nào công nhận là ”chính thống”. Tuy nhiên, việc đưa chúng vào chương này là có lý do, vì thỉnh thoảng chúng xuất hiện trong tài liệu kỹ thuật, cũng như vì sự vui nhộn chúng thêm vào một chủ đề vốn khô khan:

- **Bit**: Một đơn vị hai trị duy nhất của ký hiệu nhị phân. Tương đương với một ”chữ số” thập phân.
- **Crumb**, **Tydbit**, hoặc **Tayste**: Hai bit.
- **Nibble**, hoặc **Nybble**: Bốn bit.
- **Nickle**: Năm bit.
- **Byte**: Tám bit.
- **Deckle**: Mười bit.
- **Playte**: Mười sáu bit.
- **Dynner**: Ba mươi hai bit (Thirty-two bits).
- **Word**: (tuỳ thuộc hệ thống).

Thuật ngữ mơ hồ nhất, mơ hồ hơn hẳn những thuật ngữ khác, là *word*, chỉ cách nhóm bit (bit-grouping) chuẩn trong một hệ thống digital cụ thể. Với một hệ thống máy tính dùng ”đường dữ liệu” (”data path”) rộng 32 bit (bit-wide), một ”word” sẽ là 32 bit. Nếu hệ thống dùng 16 bit làm cách nhóm chuẩn cho các đại lượng nhị phân, một ”word” sẽ là 16 bit. Ngược lại, các thuật ngữ *playte* và *dynner* luôn chỉ lần lượt 16 và 32 bit, bất kể bối cảnh hệ thống mà chúng được dùng.

Sự phụ thuộc vào bối cảnh cũng đúng với các thuật ngữ phái sinh từ *word*, như *double word* và *longword* (cả hai đều có nghĩa là gấp đôi độ rộng bit (bit-width) chuẩn), *half-word* (một nửa độ rộng bit (bit-width) chuẩn), và *quad* (có nghĩa là gấp bốn lần độ rộng bit (bit-width) chuẩn). Một bổ sung hài hước cho bộ sưu tập các từ phái sinh từ *word* (*word*-derivatives) hơi nhàm chán này là thuật ngữ *chawmp*, có nghĩa giống như *half-word*. Ví dụ, một *chawmp* sẽ là 16 bit trong bối cảnh một hệ thống digital 32-bit, và 18 bit trong bối cảnh một hệ thống 36-bit. Ngoài ra, thuật ngữ *gawble* đôi khi đồng nghĩa với *word*.

Định nghĩa của các thuật ngữ nhóm bit được lấy từ ”Jargon Lexicon” của Eric S. Raymond, một bộ sưu tập có đánh chỉ mục các thuật ngữ – cả phổ biến lẫn ít người biết – liên quan đến thế giới lập trình máy tính.
