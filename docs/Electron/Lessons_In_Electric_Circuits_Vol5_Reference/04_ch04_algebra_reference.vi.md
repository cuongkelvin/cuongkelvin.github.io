# Chương 4: THAM KHẢO ĐẠI SỐ (ALGEBRA REFERENCE)

## 4.1 Các đồng nhất thức cơ bản

![](images/p038_1.png)

Ghi chú: tuy người ta thường nghĩ rằng chia cho không thì bằng vô cực, điều này về mặt kỹ thuật không đúng. Trong một số ứng dụng thực tế, có thể hữu ích khi nghĩ rằng kết quả của một phân số như vậy *tiến tới* dương vô cực khi một mẫu số dương *tiến tới* không (hãy hình dung việc tính dòng điện I=E/R trong một mạch có điện trở tiến tới không – dòng điện sẽ tiến tới vô cực), nhưng giá trị thực của phân số của bất kỳ thứ gì chia cho không đều không xác định trong phạm vi cả số thực lẫn số phức.

## 4.2 Các tính chất số học

### 4.2.1 Tính chất kết hợp

Trong phép cộng và phép nhân, các số hạng có thể được *kết hợp* với nhau một cách tùy ý thông qua việc dùng dấu ngoặc:

![](images/p038_2.png)

### 4.2.2 Tính chất giao hoán

Trong phép cộng và phép nhân, các số hạng có thể được đổi chỗ, hay *giao hoán*, một cách tùy ý:

![](images/p038_3.png)

### 4.2.3 Tính chất phân phối

![](images/p038_4.png)

## 4.3 Các tính chất của lũy thừa

![](images/p038_5.png)

## 4.4 Căn thức

### 4.4.1 Định nghĩa căn thức

Khi người ta nói về ”căn bậc hai,” họ đang nói đến một căn thức có bậc căn là 2. Về mặt toán học, điều này tương đương với một số được nâng lên lũy thừa 1/2. Sự tương đương này hữu ích khi dùng máy tính bỏ túi để tìm một căn bậc lạ. Ví dụ, giả sử bạn cần tìm căn bậc bốn của một số, nhưng máy tính của bạn không có phím hay chức năng ”căn bậc 4”. Nếu nó có chức năng y<sup>x</sup> (mà máy tính khoa học nào cũng nên có), bạn có thể tìm căn bậc bốn bằng cách nâng số đó lên lũy thừa 1/4, tức x<sup>0.25</sup>.

![](images/p039_1.png)

Điều quan trọng cần nhớ là khi tìm căn bậc *chẵn* (căn bậc hai, căn bậc bốn, v.v.) của một số bất kỳ, sẽ có *hai* đáp án hợp lệ. Ví dụ, hầu hết mọi người đều biết căn bậc hai của chín là ba, nhưng *âm* ba cũng là một đáp án hợp lệ, vì (-3)<sup>2</sup> = 9 cũng như 3<sup>2</sup> = 9.

### 4.4.2 Các tính chất của căn thức

![](images/p039_2.png)

## 4.5 Các hằng số quan trọng

### 4.5.1 Số Euler

Hằng số Euler là một giá trị quan trọng đối với các hàm mũ, đặc biệt là các ứng dụng khoa học liên quan đến sự phân rã (chẳng hạn sự phân rã của một chất phóng xạ). Nó đặc biệt quan trọng trong giải tích nhờ các tính chất tự đồng dạng (self-similar) độc nhất khi lấy tích phân và vi phân.

```
e approximately equals:
2.71828 18284 59045 23536 02874 71352 66249 77572 47093 69996
```

![](images/p040_1.png)

### 4.5.2 Pi

Pi (π) được định nghĩa là tỉ số giữa chu vi của một đường tròn và đường kính của nó.

```
Pi approximately equals:
3.14159 26535 89793 23846 26433 83279 50288 41971 69399 37511
```

**Ghi chú:** Đối với cả hằng số Euler (*e*) lẫn pi (π), các khoảng trắng giữa từng nhóm năm chữ số không có ý nghĩa toán học. Chúng được đặt ở đó chỉ để mắt bạn dễ ”chia” số thành các nhóm năm chữ số (five-digit) khi chép tay.

## 4.6 Logarit

### 4.6.1 Định nghĩa logarit

![](images/p040_2.png)

”log” ký hiệu logarit thập phân (cơ số = 10), còn ”ln” ký hiệu logarit tự nhiên (cơ số = e).

### 4.6.2 Các tính chất của logarit

![](images/p041_1.png)

Các tính chất này của logarit rất tiện cho việc thực hiện các phép nhân và chia phức tạp. Chúng là ví dụ của một thứ gọi là *hàm biến đổi* (*transform function*), qua đó một loại phép toán được biến đổi thành một loại phép toán khác dễ giải hơn. Dùng một bảng giá trị logarit, người ta có thể nhân hoặc chia các số bằng cách lần lượt cộng hoặc trừ logarit của chúng. rồi tra giá trị logarit đó trong bảng để xem tích hoặc thương cuối cùng là bao nhiêu.

Thước loga (slide rule) hoạt động theo nguyên lý này của logarit, thực hiện phép nhân và chia thông qua phép cộng và trừ khoảng cách trên thước trượt.

![](images/p041_2.png)

Các vạch trên thang đo của thước loga được chia theo kiểu logarit, nên việc dịch chuyển tuyến tính thang đo hoặc con trượt sẽ cho một chỉ thị phi tuyến khi đọc trên (các) thang đo. Cộng hoặc trừ các độ dài trên những thang logarit này sẽ cho một chỉ thị tương ứng lần lượt với tích hoặc thương của các độ dài đó.

Hầu hết thước loga cũng được trang bị các thang đặc biệt cho hàm lượng giác, lũy thừa, căn và các hàm số học hữu ích khác.

## 4.7 Các đẳng thức phân tích thành nhân tử

![](images/p041_3.png)

## 4.8 Công thức nghiệm bậc hai

![](images/p042_1.png)

## 4.9 Dãy số

### 4.9.1 Cấp số cộng

Một *cấp số cộng* (*arithmetic sequence*) là một dãy số có được bằng cách cộng (hoặc trừ) cùng một giá trị ở mỗi bước. Dãy đếm của trẻ em (1, 2, 3, 4, . . .) là một cấp số cộng đơn giản, trong đó *công sai* (*common difference*) bằng 1: nghĩa là mỗi số liền kề trong dãy chênh nhau một giá trị bằng một. Một cấp số cộng chỉ đếm số chẵn (2, 4, 6, 8, . . .) hoặc chỉ đếm số lẻ (1, 3, 5, 7, 9, . . .) sẽ có công sai bằng 2.

Trong ký hiệu chuẩn của dãy số, một chữ ”a” viết thường (lower-case) biểu diễn một phần tử (một số đơn lẻ) trong dãy. Số hạng ”a<sub>n</sub>” chỉ phần tử ở bước thứ n<sup>th</sup> của dãy. Ví dụ, ”a<sub>3</sub>” trong một cấp số cộng đếm số chẵn (even-counting) (công sai = 2) bắt đầu từ 2 sẽ là số 6, ”a<sub>2</sub>” biểu diễn 4 và ”a<sub>1</sub>” biểu diễn điểm bắt đầu của dãy (trong ví dụ này là 2).

Chữ ”A” viết hoa biểu diễn *tổng* của một cấp số cộng. Chẳng hạn, trong cùng dãy đếm số chẵn (even-counting) bắt đầu từ 2, A<sub>4</sub> bằng tổng của mọi phần tử từ a<sub>1</sub> đến a<sub>4</sub>, mà tất nhiên sẽ là 2 + 4 + 6 + 8, tức 20.

![](images/p042_2.png)

### 4.9.2 Cấp số nhân

Mặt khác, một *cấp số nhân* (*geometric sequence*) là một dãy số có được bằng cách nhân (hoặc chia) cho cùng một giá trị ở mỗi bước. Dãy trọng số vị trí (place-weight) nhị phân (1, 2, 4, 8, 16, 32, 64, . . .) là một cấp số nhân đơn giản, trong đó *công bội* (*common ratio*) bằng 2: nghĩa là mỗi số liền kề trong dãy chênh nhau một *thừa số* hai.

![](images/p043_1.png)

## 4.10 Giai thừa

### 4.10.1 Định nghĩa giai thừa

Được ký hiệu bằng dấu ”!” đặt sau một số nguyên; là tích của số nguyên đó với mọi số nguyên giảm dần đến 1.

Ví dụ về một giai thừa:

![](images/p043_2.png)

### 4.10.2 Những giai thừa lạ

![](images/p043_3.png)

## 4.11 Giải hệ phương trình

Các thuật ngữ *phương trình đồng thời* (*simultaneous equations*) và *hệ phương trình* (*systems of equations*) chỉ những tình huống trong đó hai hay nhiều biến chưa biết liên hệ với nhau qua một số lượng phương trình bằng với số biến. Hãy xét ví dụ sau:

![](images/p044_1.png)

Với hệ phương trình này, chỉ có duy nhất một tổ hợp giá trị của `x` và `y` thỏa mãn cả hai. Mỗi phương trình, xét riêng, có vô số nghiệm `(x,y)` hợp lệ, nhưng *xét chung* thì chỉ có một. Khi vẽ trên đồ thị, điều này trở nên hiển nhiên:

![](images/p044_2.png)

Mỗi đường thực ra là một tập liên tục các điểm biểu diễn những cặp nghiệm `x` và `y` khả dĩ của từng phương trình. Mỗi phương trình, xét riêng, có vô số nghiệm là cặp có thứ tự (`x`,`y`). Chỉ có một điểm mà hai hàm tuyến tính `x + y = 24` và `2x - y = -6` cắt nhau (nơi một trong vô số nghiệm độc lập của chúng tình cờ đúng cho cả hai phương trình), và đó là nơi `x` có giá trị bằng 6 và `y` có giá trị bằng 18.

Tuy nhiên, thường thì vẽ đồ thị không phải là cách hiệu quả lắm để xác định tập nghiệm chung của hai hay nhiều phương trình. Nó đặc biệt không thực tế với các hệ có ba biến trở lên. Ví dụ, trong một hệ ba biến (three-variable), nghiệm sẽ được tìm tại giao điểm của ba mặt phẳng trong một không gian tọa độ ba chiều (three-dimensional) – không phải là một tình huống dễ hình dung.

### 4.11.1 Phương pháp thế

Có một số kỹ thuật đại số để giải hệ phương trình. Có lẽ dễ hiểu nhất là phương pháp *thế* (*substitution*). Lấy ví dụ bài toán hai biến (two-variable) của chúng ta:

![](images/p044_3.png)

Trong phương pháp thế, ta biến đổi một trong các phương trình sao cho một biến được định nghĩa theo biến kia:

![](images/p045_1.png)

Sau đó, ta lấy *định nghĩa* mới này của một biến và *thế* nó vào chỗ của cùng biến đó trong phương trình kia. Trong trường hợp này, ta lấy định nghĩa của `y`, là `24 - x`, và thế nó vào số hạng `y` trong phương trình kia:

![](images/p045_2.png)

Giờ khi đã có một phương trình chỉ có một biến (`x`), ta có thể giải nó bằng các kỹ thuật đại số ”thông thường”:

![](images/p045_3.png)

Giờ khi đã biết `x`, ta có thể thế giá trị này vào bất kỳ phương trình ban đầu nào và tìm được giá trị của y. Hoặc, để đỡ tốn công, ta có thể thế giá trị này (6) vào phương trình vừa lập để định nghĩa `y` theo `x`, vì nó đã ở dạng sẵn sàng để giải tìm `y`:

![](images/p046_1.png)

Áp dụng phương pháp thế cho hệ có ba biến trở lên cũng theo một khuôn mẫu tương tự, chỉ là tốn nhiều công hơn. Điều này nói chung đúng với mọi phương pháp giải: số bước cần để tìm nghiệm tăng nhanh theo mỗi biến được thêm vào hệ.

Để giải ba biến chưa biết, ta cần ít nhất ba phương trình. Hãy xét ví dụ này:

![](images/p046_2.png)

Vì phương trình đầu tiên có các hệ số đơn giản nhất (lần lượt là 1, -1 và 1 cho `x`, `y` và `z`), có vẻ hợp lý khi dùng nó để lập định nghĩa của một biến theo hai biến còn lại. Trong ví dụ này, tôi sẽ giải `x` theo `y` và `z`:

![](images/p046_3.png)

Giờ ta có thể thế định nghĩa này của `x` vào những chỗ `x` xuất hiện trong hai phương trình còn lại:

![](images/p046_4.png)

Rút gọn hai phương trình này về dạng đơn giản nhất:

![](images/p047_1.png)

Đến đây, công sức của ta đã rút gọn hệ từ ba biến trong ba phương trình xuống còn hai biến trong hai phương trình. Giờ ta có thể áp dụng lại kỹ thuật thế cho hai phương trình `4y - z = 4` và `-3y + 4z = 36` để giải tìm `y` hoặc `z`. Trước hết, tôi sẽ biến đổi phương trình đầu để định nghĩa `z` theo `y`:

![](images/p047_2.png)

Tiếp theo, ta sẽ thế định nghĩa này của `z` theo `y` vào chỗ có `z` trong phương trình kia:

![](images/p047_3.png)

Giờ khi `y` đã là giá trị đã biết, ta có thể thế nó vào phương trình định nghĩa `z` theo `y` để tìm ra giá trị của `z`:

![](images/p048_1.png)

Giờ khi đã biết giá trị của `y` và `z`, ta có thể thế chúng vào phương trình mà ta đã định nghĩa `x` theo `y` và `z`, để tìm giá trị của `x`:

![](images/p048_2.png)

Tóm lại, ta đã tìm được các giá trị của `x`, `y` và `z` lần lượt là 2, 4 và 12, thỏa mãn cả ba phương trình.

### 4.11.2 Phương pháp cộng

Tuy phương pháp thế có thể là dễ nắm bắt nhất ở mức khái niệm, vẫn có những phương pháp giải khác. Một phương pháp như vậy là phương pháp gọi là (so-called) *cộng* (*addition*), trong đó các phương trình được cộng với nhau nhằm triệt tiêu các số hạng chứa biến.

Hãy lấy hệ hai biến (two-variable) mà ta đã dùng để minh họa phương pháp thế:

![](images/p048_3.png)

Một trong những quy tắc được dùng nhiều nhất (most-used) của đại số là bạn có thể thực hiện bất kỳ phép toán số học nào bạn muốn lên một phương trình, miễn là bạn làm *như nhau ở cả hai vế*. Với phép cộng, điều này có nghĩa là ta có thể cộng bất kỳ lượng nào ta muốn vào cả hai vế của một phương trình – miễn là *cùng* một lượng – mà không làm thay đổi tính đúng của phương trình.

Như vậy, một lựa chọn của ta là cộng các vế tương ứng của các phương trình với nhau để tạo thành một phương trình mới. Vì mỗi phương trình là một biểu thức bằng nhau (cùng một lượng ở hai bên dấu `=`), việc cộng vế trái (left-hand) của phương trình này với vế trái (left-hand) của phương trình kia là hợp lệ, miễn là ta cũng cộng hai vế phải (right-hand) của hai phương trình với nhau. Chẳng hạn, trong hệ phương trình ví dụ của ta, ta có thể cộng `x + y` với `2x - y`, và cũng cộng `24` với `-6` để tạo thành một phương trình mới. Điều này mang lại lợi ích gì cho ta? Hãy xem điều gì xảy ra khi ta làm vậy với hệ phương trình ví dụ:

![](images/p049_1.png)

Vì phương trình trên tình cờ chứa một số hạng `y` dương còn phương trình dưới tình cờ chứa một số hạng `y` âm, hai số hạng này triệt tiêu nhau trong quá trình cộng, không để lại số hạng `y` nào trong tổng. Cái còn lại là một phương trình mới, nhưng chỉ có một biến chưa biết là `x`! Điều này cho phép ta dễ dàng giải tìm giá trị của `x`:

![](images/p049_2.png)

Tất nhiên, một khi đã biết giá trị của `x`, việc xác định giá trị của `y` chỉ đơn giản là thế (thay `x` bằng số `6`) vào một trong các phương trình ban đầu. Trong ví dụ này, kỹ thuật cộng các phương trình với nhau đã hiệu quả trong việc tạo ra một phương trình chỉ có một biến chưa biết. Vậy còn một ví dụ mà mọi thứ không đơn giản như vậy thì sao? Hãy xét hệ phương trình sau:

![](images/p049_3.png)

Ta có thể cộng hai phương trình này với nhau – đây là một phép toán đại số hoàn toàn hợp lệ – nhưng nó sẽ không giúp gì cho mục tiêu tìm giá trị của `x` và `y`:

![](images/p049_4.png)

Phương trình thu được vẫn chứa hai biến chưa biết, giống như các phương trình ban đầu, nên ta chẳng tiến thêm được bước nào trong việc tìm nghiệm. Tuy nhiên, nếu ta có thể biến đổi một trong các phương trình sao cho có một số hạng âm *sẽ* triệt tiêu số hạng tương ứng trong phương trình kia khi cộng thì sao? Khi đó, hệ sẽ rút gọn thành một phương trình duy nhất với một biến chưa biết, giống như ví dụ (may mắn) trước đó.

Giá như ta có thể biến số hạng `y` trong phương trình dưới thành số hạng `- 2y`, để khi cộng hai phương trình với nhau, cả hai số hạng `y` trong các phương trình sẽ triệt tiêu, chỉ còn lại số hạng `x`, thì điều này sẽ đưa ta đến gần nghiệm hơn. May thay, việc này không khó. Nếu ta *nhân* từng số hạng của phương trình dưới với `-2`, nó sẽ cho ra kết quả ta cần:

![](images/p050_1.png)

Giờ ta có thể cộng phương trình mới này với phương trình ban đầu ở trên:

![](images/p050_2.png)

Giải tìm `x`, ta được giá trị `3`:

![](images/p050_3.png)

Thế giá trị mới tìm được (new-found) của `x` vào một trong các phương trình ban đầu, giá trị của `y` được xác định dễ dàng:

![](images/p050_4.png)

Dùng kỹ thuật giải này cho một hệ ba biến (three-variable) thì phức tạp hơn một chút. Cũng như với phương pháp thế, bạn phải dùng kỹ thuật này để rút gọn hệ ba phương trình (three-equation) ba biến xuống còn hai phương trình hai biến, rồi áp dụng nó lần nữa để có một phương trình duy nhất với một biến chưa biết. Để minh họa, tôi sẽ dùng hệ phương trình ba biến (three-variable) từ phần phương pháp thế:

![](images/p051_1.png)

Vì phương trình trên cùng có hệ số bằng `1` cho mỗi biến, nó sẽ là một phương trình dễ biến đổi và dùng làm công cụ triệt tiêu. Chẳng hạn, nếu ta muốn triệt tiêu số hạng `3x` khỏi phương trình giữa, tất cả những gì ta cần làm là lấy phương trình trên cùng, nhân từng số hạng của nó với `-3`, rồi cộng nó vào phương trình giữa như sau:

![](images/p051_2.png)

Ta có thể loại bỏ số hạng `-5x` khỏi phương trình dưới cùng theo cách tương tự: lấy phương trình trên cùng ban đầu, nhân từng số hạng của nó với `5`, rồi cộng phương trình đã biến đổi đó vào phương trình dưới cùng, để lại một phương trình mới chỉ có các số hạng `y` và `z`:

![](images/p052_1.png)

Đến đây, ta có hai phương trình với cùng hai biến chưa biết là `y` và `z`:

![](images/p052_2.png)

Quan sát, có thể thấy rõ rằng số hạng `-z` của phương trình trên có thể được tận dụng để triệt tiêu số hạng `4z` trong phương trình dưới, chỉ cần ta nhân từng số hạng của phương trình trên với `4` rồi cộng hai phương trình với nhau:

![](images/p052_3.png)

Lấy phương trình mới `13y = 52` và giải tìm `y` (bằng cách chia cả hai vế cho `13`), ta được giá trị `4` cho `y`. Thế giá trị `4` này của `y` vào một trong hai phương trình hai biến (two-variable) cho phép ta giải tìm `z`. Thế cả hai giá trị của `y` và `z` vào bất kỳ phương trình ba biến (three-variable) ban đầu nào cho phép ta giải tìm `x`. Kết quả cuối cùng (tôi sẽ bỏ qua các bước đại số, vì đến giờ bạn hẳn đã quen với chúng!) là `x = 2`, `y = 4` và `z = 12`.

## 4.12 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Chirvasuta Constantin** (Ngày 2 tháng 4 năm 2003): Chỉ ra lỗi trong công thức nghiệm phương trình bậc hai.
