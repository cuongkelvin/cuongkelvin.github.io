# Chương 13: CHUYỂN ĐỔI DIGITAL-ANALOG (DIGITAL-ANALOG CONVERSION)

## 13.1 Giới thiệu

Nối mạch digital với các thiết bị cảm biến rất đơn giản nếu bản thân các thiết bị cảm biến vốn là digital. Switch, relay và bộ mã hoá dễ dàng giao tiếp với các mạch cổng nhờ bản chất bật/tắt của tín hiệu của chúng. Tuy nhiên, khi có thiết bị analog tham gia, việc giao tiếp trở nên phức tạp hơn nhiều. Thứ cần có là một cách chuyển đổi bằng điện tử các tín hiệu analog thành các đại lượng digital (nhị phân), và ngược lại. *Bộ chuyển đổi analog sang digital* (*analog-to-digital converter*), hay ADC, thực hiện nhiệm vụ thứ nhất, còn *bộ chuyển đổi digital sang analog* (*digital-to-analog converter*), hay DAC, thực hiện nhiệm vụ thứ hai.

ADC nhận vào một tín hiệu điện analog như điện áp hay dòng điện và xuất ra một số nhị phân. Ở dạng sơ đồ khối, nó có thể được biểu diễn như sau:

![](images/p415_1.png)

Ngược lại, DAC nhận vào một số nhị phân và xuất ra một tín hiệu điện áp hay dòng điện analog. Ở dạng sơ đồ khối, nó trông như thế này:

![](images/p415_2.png)

Kết hợp với nhau, chúng thường được dùng trong các hệ thống digital để cung cấp giao tiếp hoàn chỉnh với các cảm biến analog và thiết bị đầu ra cho các hệ thống điều khiển, như các hệ thống dùng trong điều khiển động cơ ô tô:

![](images/p415_3.png)

Chuyển một tín hiệu digital thành tín hiệu analog dễ hơn nhiều so với làm ngược lại. Vì vậy, ta sẽ bắt đầu với mạch DAC rồi chuyển sang mạch ADC.

## 13.2 DAC R/2<sup>n</sup>R

Mạch DAC này, còn được gọi là DAC *đầu vào trọng số nhị phân* (*binary-weighted-input*), là một biến thể của mạch op-amp cộng đảo. Nếu bạn còn nhớ, mạch cộng đảo kinh điển là một bộ khuếch đại thuật toán dùng hồi tiếp âm để kiểm soát hệ số khuếch đại, với nhiều đầu vào điện áp và một đầu ra điện áp. Điện áp đầu ra là tổng đảo (ngược cực tính) của tất cả các điện áp đầu vào:

![](images/p416_1.png)

Với một mạch cộng đảo đơn giản, tất cả các resistor phải có giá trị bằng nhau. Nếu bất kỳ resistor đầu vào nào khác giá trị, các điện áp đầu vào sẽ có mức tác động khác nhau lên đầu ra, và điện áp đầu ra sẽ không phải là tổng thực sự. Tuy nhiên, hãy xét việc cố ý đặt các resistor đầu vào ở các giá trị khác nhau. Giả sử ta đặt giá trị resistor đầu vào theo các bội lũy thừa của hai: R, 2R và 4R, thay vì cùng một giá trị R:

![](images/p416_2.png)

Bắt đầu từ V<sub>1</sub> và đi qua tới V<sub>3</sub>, điều này sẽ cho mỗi điện áp đầu vào tác động lên đầu ra đúng bằng một nửa so với điện áp trước nó. Nói cách khác, điện áp đầu vào V<sub>1</sub> có tác động 1:1 lên điện áp đầu ra (hệ số khuếch đại bằng 1), trong khi điện áp đầu vào V<sub>2</sub> có tác động bằng một nửa lên đầu ra (hệ số khuếch đại bằng 1/2), và V<sub>3</sub> bằng một nửa của đó nữa (hệ số khuếch đại bằng 1/4). Các tỷ số này không được chọn tuỳ tiện: chúng chính là các tỷ số tương ứng với trọng số vị trí trong hệ đếm nhị phân. Nếu ta điều khiển các đầu vào của mạch này bằng các cổng digital sao cho mỗi đầu vào hoặc là 0 volt hoặc là điện áp nguồn đầy đủ, điện áp đầu ra sẽ là một biểu diễn analog của giá trị nhị phân của ba bit này.

![](images/p417_1.png)

Nếu ta lập bảng điện áp đầu ra cho tất cả tám tổ hợp bit nhị phân (000 tới 111) đưa vào mạch này, ta sẽ có dãy điện áp sau:

```
---------------------------------
| Binary  |   Output voltage   |
---------------------------------
|  000    |        0.00 V      |
---------------------------------
|  001    |       -1.25 V      |
---------------------------------
|  010    |       -2.50 V      |
---------------------------------
|  011    |       -3.75 V      |
---------------------------------
|  100    |       -5.00 V      |
---------------------------------
|  101    |       -6.25 V      |
---------------------------------
|  110    |       -7.50 V      |
---------------------------------
|  111    |       -8.75 V      |
---------------------------------
```

Lưu ý rằng với mỗi bước trong dãy đếm nhị phân, kết quả là đầu ra thay đổi 1.25 volt. Mạch này rất dễ mô phỏng bằng SPICE. Trong mô phỏng sau, tôi lập mạch DAC với đầu vào nhị phân 110 (hãy để ý số node đầu tiên của các resistor R<sub>1</sub>, R<sub>2</sub> và R<sub>3</sub>: số node ”1” nối nó vào cực dương của một pin 5 volt, và số node ”0” nối nó xuống đất). Điện áp đầu ra xuất hiện ở node 6 trong mô phỏng:

![](images/p418_1.png)

```
binary-weighted dac
v1 1 0 dc 5
rbogus 1 0 99k
r1 1 5 1k
r2 1 5 2k
r3 0 5 4k
rfeedbk 5 6 1k
e1 6 0 5 0 999k
.end
node  voltage      node  voltage      node  voltage
(1)   5.0000       (5)   0.0000       (6)  -7.5000
```

Ta có thể điều chỉnh giá trị các resistor trong mạch này để có điện áp đầu ra tương ứng trực tiếp với đầu vào nhị phân. Ví dụ, bằng cách làm resistor hồi tiếp 800 Ω thay vì 1 kΩ, DAC sẽ xuất ra -1 volt cho đầu vào nhị phân 001, -4 volt cho đầu vào nhị phân 100, -7 volt cho đầu vào nhị phân 111, và cứ thế.

```
(with feedback resistor set at 800 ohms)
---------------------------------
| Binary  |   Output voltage   |
---------------------------------
|  000    |        0.00 V      |
---------------------------------
|  001    |       -1.00 V      |
---------------------------------
|  010    |       -2.00 V      |
---------------------------------
|  011    |       -3.00 V      |
---------------------------------
|  100    |       -4.00 V      |
---------------------------------
|  101    |       -5.00 V      |
---------------------------------
|  110    |       -6.00 V      |
---------------------------------
|  111    |       -7.00 V      |
---------------------------------
```

Nếu ta muốn mở rộng độ phân giải của DAC này (thêm bit vào đầu vào), tất cả những gì ta cần làm là thêm resistor đầu vào, giữ theo cùng dãy giá trị lũy thừa của hai (power-of-two):

![](images/p419_1.png)

Cần lưu ý rằng tất cả các cổng logic phải xuất ra chính xác cùng điện áp khi ở trạng thái ”cao”. Nếu một cổng xuất ra +5.02 volt cho mức ”cao” trong khi cổng khác chỉ xuất ra +4.86 volt, đầu ra analog của DAC sẽ bị ảnh hưởng xấu. Tương tự, tất cả các mức điện áp ”thấp” nên giống hệt nhau giữa các cổng, lý tưởng là chính xác 0.00 volt. Khuyến nghị dùng cổng đầu ra CMOS, và chọn giá trị resistor đầu vào/hồi tiếp sao cho giảm thiểu lượng dòng điện mỗi cổng phải cấp hay hút.

## 13.3 DAC R/2R

Một phương án thay thế cho DAC đầu vào trọng số nhị phân (binary-weighted-input) là cái gọi là (so-called) DAC R/2R, dùng ít giá trị resistor khác nhau hơn. Một nhược điểm của thiết kế DAC trước là nó đòi hỏi nhiều giá trị resistor đầu vào chính xác khác nhau: mỗi bit đầu vào nhị phân một giá trị riêng. Việc sản xuất có thể đơn giản hơn nếu có ít giá trị resistor khác nhau hơn phải mua, tồn kho và phân loại trước khi lắp ráp.

Tất nhiên, ta có thể lấy mạch DAC cuối cùng của ta và sửa nó để dùng một giá trị điện trở đầu vào duy nhất, bằng cách nối nhiều resistor nối tiếp với nhau:

![](images/p420_1.png)

Đáng tiếc, cách tiếp cận này chỉ thay một loại phức tạp bằng một loại khác: số lượng linh kiện thay cho sự đa dạng giá trị linh kiện. Tuy nhiên, có một phương pháp thiết kế hiệu quả hơn.

Bằng cách dựng một loại mạng resistor khác ở đầu vào mạch cộng, ta có thể đạt được cùng kiểu trọng số nhị phân chỉ với hai loại giá trị resistor, và chỉ tăng khiêm tốn số resistor. Mạng ”thang” (”ladder”) này trông như thế này:

![](images/p420_2.png)

Phân tích toán học mạng thang này phức tạp hơn một chút so với mạch trước, nơi mỗi resistor đầu vào cho một hệ số khuếch đại dễ tính (easily-calculated) cho bit đó. Với những ai muốn tìm hiểu sâu hơn các chi tiết phức tạp của mạch này, bạn có thể chọn dùng định lý Thevenin cho mỗi đầu vào nhị phân (nhớ xét đến tác động của *đất ảo* (*virtual ground*)), và/hoặc dùng một chương trình mô phỏng như SPICE để xác định đáp ứng của mạch. Dù theo cách nào, bạn cũng sẽ có được bảng số liệu sau:

```
---------------------------------
| Binary  |   Output voltage   |
---------------------------------
|  000    |        0.00 V      |
---------------------------------
|  001    |       -1.25 V      |
---------------------------------
|  010    |       -2.50 V      |
---------------------------------
|  011    |       -3.75 V      |
---------------------------------
|  100    |       -5.00 V      |
---------------------------------
|  101    |       -6.25 V      |
---------------------------------
|  110    |       -7.50 V      |
---------------------------------
|  111    |       -8.75 V      |
---------------------------------
```

Cũng như với thiết kế DAC trọng số nhị phân (binary-weighted), ta có thể sửa giá trị resistor hồi tiếp để có bất kỳ ”dải” (”span”) mong muốn nào. Ví dụ, nếu ta dùng +5 volt cho mức điện áp ”cao” và 0 volt cho mức điện áp ”thấp”, ta có thể có đầu ra analog tương ứng trực tiếp với đầu vào nhị phân (011 = -3 volt, 101 = -5 volt, 111 = -7 volt, v.v.) bằng cách dùng điện trở hồi tiếp có giá trị 1.6R thay vì 2R.

## 13.4 ADC Flash

Còn được gọi là bộ chuyển đổi A/D *song song* (*parallel*), mạch này là dễ hiểu nhất. Nó được tạo thành từ một chuỗi bộ so sánh, mỗi bộ so sánh tín hiệu đầu vào với một điện áp tham chiếu riêng. Đầu ra các bộ so sánh nối vào đầu vào của một mạch mã hoá ưu tiên (priority encoder), mạch này sau đó tạo ra đầu ra nhị phân. Hình minh hoạ sau cho thấy một mạch ADC flash ba bit (3-bit):

![](images/p422_1.png)

V<sub>ref</sub> là một điện áp tham chiếu ổn định do một bộ ổn áp chính xác thuộc mạch chuyển đổi cung cấp, không trình bày trong sơ đồ. Khi điện áp đầu vào analog vượt quá điện áp tham chiếu ở mỗi bộ so sánh, đầu ra các bộ so sánh sẽ lần lượt bão hoà lên trạng thái cao. Bộ mã hoá ưu tiên tạo ra một số nhị phân dựa trên đầu vào tích cực có bậc cao nhất (highest-order), bỏ qua mọi đầu vào tích cực khác.

Khi hoạt động, ADC flash tạo ra đầu ra trông giống như thế này:

![](images/p422_2.png)

Với ứng dụng cụ thể này, không cần một bộ mã hoá ưu tiên thông thường với toàn bộ độ phức tạp vốn có của nó. Do bản chất của các trạng thái đầu ra bộ so sánh nối tiếp nhau (mỗi bộ so sánh bão hoà ”cao” lần lượt từ thấp nhất tới cao nhất), cùng hiệu ứng ”chọn đầu vào bậc cao nhất” (”highest-order-input selection”) có thể được thực hiện bằng một bộ cổng Exclusive-OR, cho phép dùng một bộ mã hoá đơn giản hơn, không ưu tiên (non-priority):

![](images/p423_1.png)

Và tất nhiên, bản thân mạch mã hoá có thể được làm từ một ma trận diode, cho thấy thiết kế bộ chuyển đổi này có thể được chế tạo đơn giản đến mức nào:

![](images/p424_1.png)

Bộ chuyển đổi flash không chỉ đơn giản nhất về lý thuyết hoạt động mà còn hiệu quả nhất trong các công nghệ ADC về tốc độ, chỉ bị giới hạn bởi trễ lan truyền của bộ so sánh và cổng. Đáng tiếc, nó lại tốn nhiều linh kiện nhất (component-intensive) cho bất kỳ số bit đầu ra cho trước nào. ADC flash ba bit (three-bit) này cần bảy bộ so sánh. Một phiên bản bốn bit (four-bit) sẽ cần 15 bộ so sánh. Với mỗi bit đầu ra thêm vào, số bộ so sánh cần thiết tăng gấp đôi. Xét rằng tám bit nói chung được coi là mức tối thiểu cần thiết cho bất kỳ ADC thực tế nào (cần 255 bộ so sánh!), phương pháp flash nhanh chóng cho thấy điểm yếu của nó.

Một ưu điểm khác của bộ chuyển đổi flash, thường bị bỏ qua, là khả năng tạo ra đầu ra phi tuyến (non-linear). Với các resistor giá trị bằng nhau (equal-value) trong mạng chia điện áp tham chiếu, mỗi số đếm nhị phân kế tiếp biểu diễn cùng một lượng tăng tín hiệu analog, cho đáp ứng tỷ lệ. Tuy nhiên, với các ứng dụng đặc biệt, giá trị resistor trong mạng chia có thể được làm không bằng nhau (non-equal). Điều này cho ADC một đáp ứng phi tuyến tuỳ biến với tín hiệu đầu vào analog. Không thiết kế ADC nào khác có thể cho hành vi điều hoà tín hiệu (signal-conditioning) này chỉ với vài thay đổi giá trị linh kiện.

## 13.5 ADC dốc digital (Digital ramp)

Còn được biết đến là bộ chuyển đổi A/D *dốc bậc thang* (*stairstep-ramp*), hay đơn giản là *bộ đếm* (*counter*), bộ chuyển đổi này cũng khá dễ hiểu nhưng đáng tiếc lại có một số hạn chế.

Ý tưởng cơ bản là nối đầu ra của một bộ đếm nhị phân chạy tự do (free-running) vào đầu vào của một DAC, rồi so sánh đầu ra analog của DAC với tín hiệu đầu vào analog cần số hoá và dùng đầu ra của bộ so sánh để báo cho bộ đếm khi nào dừng đếm và reset. Sơ đồ sau cho thấy ý tưởng cơ bản:

![](images/p425_1.png)

Khi bộ đếm đếm lên theo mỗi xung clock, DAC xuất ra một điện áp cao hơn một chút (dương hơn). Điện áp này được bộ so sánh so với điện áp đầu vào. Nếu điện áp đầu vào lớn hơn đầu ra DAC, đầu ra bộ so sánh sẽ ở mức cao và bộ đếm sẽ tiếp tục đếm bình thường. Tuy nhiên, cuối cùng đầu ra DAC sẽ vượt quá điện áp đầu vào, làm đầu ra bộ so sánh xuống thấp. Điều này sẽ làm hai việc xảy ra: thứ nhất, lần chuyển từ cao xuống thấp (high-to-low) của đầu ra bộ so sánh sẽ làm thanh ghi dịch ”nạp” bất kỳ số đếm nhị phân nào bộ đếm đang xuất ra, nhờ đó cập nhật đầu ra của mạch ADC; thứ hai, bộ đếm sẽ nhận một tín hiệu thấp ở đầu vào LOAD tích cực mức thấp (active-low), làm nó reset về 00000000 ở xung clock tiếp theo.

Tác dụng của mạch này là tạo ra một đầu ra DAC dốc lên tới bất kỳ mức nào mà tín hiệu đầu vào analog đang ở, xuất ra số nhị phân tương ứng với mức đó, rồi bắt đầu lại. Vẽ theo thời gian, nó trông như thế này:

![](images/p426_1.png)

Hãy để ý thời gian giữa các lần cập nhật (các giá trị đầu ra digital mới) thay đổi tuỳ theo điện áp đầu vào cao bao nhiêu. Với mức tín hiệu thấp, các lần cập nhật khá sát nhau (close-spaced). Với mức tín hiệu cao hơn, chúng cách xa nhau hơn về thời gian:

![](images/p426_2.png)

Với nhiều ứng dụng ADC, sự biến đổi tần số cập nhật (thời gian lấy mẫu) này sẽ không chấp nhận được. Điều này, cùng với thực tế là việc mạch cần đếm từ 0 lên ở đầu mỗi chu kỳ đếm làm cho việc lấy mẫu tín hiệu analog tương đối chậm, đặt ADC dốc digital (digital-ramp) vào thế bất lợi so với các chiến lược bộ đếm khác.

## 13.6 ADC xấp xỉ liên tiếp (Successive approximation)

Một phương pháp khắc phục các nhược điểm của ADC dốc digital là cái gọi là (so-called) ADC *xấp xỉ liên tiếp* (*successive-approximation*). Thay đổi duy nhất trong thiết kế này là một mạch bộ đếm rất đặc biệt gọi là *thanh ghi xấp xỉ liên tiếp* (*successive-approximation register*). Thay vì đếm lên theo dãy nhị phân, thanh ghi này đếm bằng cách thử mọi giá trị bit bắt đầu với bit có trọng số lớn nhất (most-significant) và kết thúc ở bit có trọng số nhỏ nhất (least-significant). Trong suốt quá trình đếm, thanh ghi theo dõi đầu ra bộ so sánh để xem số đếm nhị phân nhỏ hơn hay lớn hơn tín hiệu đầu vào analog, điều chỉnh giá trị các bit cho phù hợp. Cách thanh ghi đếm giống hệt phương pháp ”thử và khớp” (”trial-and-fit”) trong chuyển đổi thập phân sang nhị phân (decimal-to-binary), trong đó các giá trị bit khác nhau được thử từ MSB tới LSB để có một số nhị phân bằng số thập phân ban đầu. Ưu điểm của chiến lược đếm này là kết quả nhanh hơn nhiều: đầu ra DAC hội tụ về tín hiệu đầu vào analog theo các bước lớn hơn nhiều so với dãy đếm từ không tới đầy thang (0-to-full) của một bộ đếm thông thường.

Không trình bày cơ chế hoạt động bên trong của thanh ghi xấp xỉ liên tiếp (successive-approximation) (SAR), mạch trông như thế này:

![](images/p427_1.png)

Cần lưu ý rằng SAR nói chung có khả năng xuất số nhị phân ở định dạng *nối tiếp* (mỗi lần một bit), nhờ đó loại bỏ nhu cầu dùng thanh ghi dịch. Vẽ theo thời gian, hoạt động của một ADC xấp xỉ liên tiếp (successive-approximation) trông như thế này:

![](images/p427_2.png)

Hãy để ý cách các lần cập nhật của ADC này xảy ra theo những khoảng đều đặn, khác với mạch ADC dốc digital.

## 13.7 ADC bám (Tracking ADC)

Biến thể thứ ba thuộc chủ đề bộ chuyển đổi dựa trên bộ đếm-DAC (counter-DAC-based), theo đánh giá của tôi, là thanh lịch nhất. Thay vì một bộ đếm ”lên” thông thường điều khiển DAC, mạch này dùng một bộ đếm lên/xuống. Bộ đếm được clock liên tục, và đường điều khiển lên/xuống được điều khiển bởi đầu ra của bộ so sánh. Vì vậy, khi tín hiệu đầu vào analog vượt quá đầu ra DAC, bộ đếm chuyển sang chế độ ”đếm lên”. Khi đầu ra DAC vượt quá đầu vào analog, bộ đếm chuyển sang chế độ ”đếm xuống”. Dù theo cách nào, đầu ra DAC luôn đếm theo đúng chiều để *bám* theo tín hiệu đầu vào.

![](images/p428_1.png)

Hãy để ý rằng không cần thanh ghi dịch nào để đệm số đếm nhị phân ở cuối một chu kỳ. Vì đầu ra bộ đếm liên tục bám theo đầu vào (thay vì đếm cho đến khi gặp đầu vào rồi reset về không), đầu ra nhị phân được cập nhật hợp lệ ở mỗi xung clock.

Một ưu điểm của mạch chuyển đổi này là tốc độ, vì bộ đếm không bao giờ phải reset. Hãy để ý hành vi của mạch này:

![](images/p429_1.png)

Hãy để ý thời gian cập nhật nhanh hơn nhiều so với bất kỳ mạch ADC ”đếm” nào khác. Cũng hãy để ý rằng ở ngay đầu đồ thị, nơi bộ đếm phải ”đuổi kịp” tín hiệu analog, tốc độ thay đổi của đầu ra giống hệt tốc độ của ADC đếm đầu tiên. Ngoài ra, vì không có thanh ghi dịch trong mạch này, đầu ra nhị phân thực ra sẽ dốc lên thay vì nhảy từ không tới một số đếm chính xác như nó đã làm với các mạch ADC bộ đếm và ADC xấp xỉ liên tiếp.

Có lẽ nhược điểm lớn nhất của thiết kế ADC này là đầu ra nhị phân không bao giờ ổn định: nó luôn chuyển qua lại giữa các số đếm ở mỗi xung clock, ngay cả với một tín hiệu đầu vào analog ổn định hoàn toàn. Hiện tượng này được gọi một cách không chính thức là *bit bobble* (lắc bit), và nó có thể gây rắc rối trong một số hệ thống digital.

Tuy nhiên, xu hướng này có thể được khắc phục nhờ việc dùng sáng tạo một thanh ghi dịch. Ví dụ, đầu ra của bộ đếm có thể được chốt qua một thanh ghi dịch vào song song/ra song song (parallel-in/parallel-out) chỉ khi đầu ra thay đổi hai bước trở lên. Xây dựng một mạch phát hiện hai hay nhiều số đếm liên tiếp theo cùng một chiều cần một chút khéo léo, nhưng đáng công sức.

## 13.8 ADC độ dốc (tích phân)

Đến giờ, ta chỉ có thể thoát khỏi số lượng linh kiện khổng lồ của bộ chuyển đổi flash bằng cách dùng một DAC làm một phần của mạch ADC. Tuy nhiên, đó không phải lựa chọn duy nhất. Có thể tránh dùng DAC nếu ta thay bằng một mạch tạo dốc analog và một bộ đếm digital có định thời chính xác.

Đây là ý tưởng cơ bản đằng sau cái gọi là (so-called) ADC *độ dốc đơn* (*single-slope*), hay ADC *tích phân* (*integrating*). Thay vì dùng một DAC có đầu ra dạng dốc, ta dùng một mạch op-amp gọi là *mạch tích phân* (*integrator*) để tạo một dạng sóng răng cưa, dạng sóng này sau đó được bộ so sánh so với đầu vào analog. Thời gian để dạng sóng răng cưa vượt quá mức điện áp tín hiệu đầu vào được đo bằng một bộ đếm digital được clock bởi một sóng vuông tần số chính xác (precise-frequency) (thường từ một bộ dao động thạch anh). Sơ đồ nguyên lý cơ bản được trình bày ở đây:

![](images/p430_1.png)

Sơ đồ transistor xả tụ (capacitor-discharging) bằng IGFET trình bày ở đây hơi bị đơn giản hoá quá mức. Thực tế, rất có thể sẽ phải nối một mạch chốt được định thời theo tín hiệu clock vào gate của IGFET để bảo đảm tụ được xả hoàn toàn khi đầu ra bộ so sánh lên cao. Tuy nhiên, ý tưởng cơ bản thể hiện rõ trong sơ đồ này. Khi đầu ra bộ so sánh ở mức thấp (điện áp đầu vào lớn hơn đầu ra mạch tích phân), mạch tích phân được phép nạp tụ một cách tuyến tính. Trong khi đó, bộ đếm đếm lên với tốc độ cố định bởi tần số clock chính xác. Thời gian để tụ nạp lên tới cùng mức điện áp với đầu vào phụ thuộc vào mức tín hiệu đầu vào và tổ hợp -V<sub>ref</sub> , R và C. Khi tụ đạt tới mức điện áp đó, đầu ra bộ so sánh lên cao, nạp đầu ra bộ đếm vào thanh ghi dịch làm đầu ra cuối cùng. IGFET được kích ”bật” bởi đầu ra cao của bộ so sánh, xả tụ trở về không volt. Khi điện áp đầu ra mạch tích phân giảm về không, đầu ra bộ so sánh chuyển trở lại trạng thái thấp, xoá bộ đếm và cho phép mạch tích phân lại dốc điện áp lên.

Mạch ADC này hoạt động rất giống ADC dốc digital, chỉ khác là điện áp tham chiếu của bộ so sánh là một dạng sóng răng cưa trơn thay vì dạng ”bậc thang:”

![](images/p430_2.png)

ADC độ dốc đơn (single-slope) chịu mọi nhược điểm của ADC dốc digital, cộng thêm nhược điểm *trôi hiệu chuẩn* (*calibration drift*). Sự tương ứng chính xác giữa đầu ra và đầu vào của ADC này phụ thuộc vào việc độ dốc điện áp của mạch tích phân khớp với tốc độ đếm của bộ đếm (tần số clock). Với ADC dốc digital, tần số clock không ảnh hưởng đến độ chính xác chuyển đổi, chỉ ảnh hưởng đến thời gian cập nhật. Trong mạch này, vì tốc độ tích phân và tốc độ đếm độc lập với nhau, sự chênh lệch giữa hai đại lượng là không tránh khỏi khi mạch lão hoá, và sẽ dẫn đến mất độ chính xác. Điều tốt duy nhất có thể nói về mạch này là nó tránh dùng DAC, giúp giảm độ phức tạp của mạch.

Một lời giải cho thế khó trôi hiệu chuẩn này nằm ở một biến thể thiết kế gọi là bộ chuyển đổi *độ dốc kép* (*dual-slope*). Trong bộ chuyển đổi độ dốc kép (dual-slope), một mạch tích phân được điều khiển dương và âm theo các chu kỳ xen kẽ để dốc xuống rồi dốc lên, thay vì bị reset về 0 volt ở cuối mỗi chu kỳ. Theo một chiều dốc, mạch tích phân được điều khiển bởi tín hiệu đầu vào analog dương (tạo ra một tốc độ thay đổi điện áp đầu ra âm và biến đổi, hay *độ dốc* đầu ra) trong một khoảng thời gian cố định, được đo bằng một bộ đếm có clock tần số chính xác. Sau đó, theo chiều kia, với một điện áp tham chiếu cố định (tạo ra tốc độ thay đổi điện áp đầu ra cố định), với thời gian được đo bằng cùng bộ đếm đó. Bộ đếm dừng đếm khi đầu ra mạch tích phân đạt tới cùng điện áp như khi nó bắt đầu phần thời gian cố định (fixed-time) của chu kỳ. Khoảng thời gian để tụ của mạch tích phân xả về điện áp đầu ra ban đầu, được đo bằng độ lớn mà bộ đếm tích luỹ được, trở thành đầu ra digital của mạch ADC.

Phương pháp độ dốc kép (dual-slope) có thể được hình dung tương tự như một lò xo xoắn, như loại dùng trong cơ cấu đồng hồ cơ. Hãy tưởng tượng ta đang chế tạo một cơ cấu để đo tốc độ quay của một trục. Như vậy, tốc độ trục là ”tín hiệu đầu vào” cần được thiết bị này đo. Chu kỳ đo bắt đầu với lò xo ở trạng thái chùng. Sau đó lò xo được trục quay (tín hiệu đầu vào) vặn, hay ”lên dây cót,” trong một khoảng thời gian cố định. Điều này đặt lò xo vào một lực căng nhất định tỷ lệ với tốc độ trục: tốc độ trục lớn hơn tương ứng với tốc độ lên dây nhanh hơn và lực căng lò xo tích luỹ lớn hơn trong khoảng thời gian đó. Sau đó, lò xo được tách khỏi trục và được phép nhả ra với tốc độ cố định, thời gian để nó nhả về trạng thái chùng được đo bằng một thiết bị định thời. Khoảng *thời gian* để lò xo nhả ra với tốc độ cố định đó sẽ tỷ lệ thuận với *tốc độ* mà nó đã được lên dây (độ lớn tín hiệu đầu vào) trong phần thời gian cố định (fixed-time) của chu kỳ.

Kỹ thuật chuyển đổi analog sang digital (analog-to-digital) này thoát khỏi vấn đề trôi hiệu chuẩn của ADC độ dốc đơn (single-slope) vì cả hệ số tích phân (hay ”hệ số khuếch đại”) của mạch tích phân lẫn tốc độ của bộ đếm đều có tác dụng trong suốt cả hai phần chu kỳ ”lên dây” và ”nhả dây”. Nếu tốc độ clock của bộ đếm đột ngột tăng, điều này sẽ rút ngắn khoảng thời gian cố định mà mạch tích phân ”lên dây” (dẫn đến điện áp tích luỹ bởi mạch tích phân nhỏ hơn), nhưng nó cũng có nghĩa là bộ đếm sẽ đếm nhanh hơn trong khoảng thời gian mạch tích phân được phép ”nhả dây” với tốc độ cố định. Tỷ lệ bộ đếm đếm nhanh hơn sẽ đúng bằng tỷ lệ điện áp tích luỹ của mạch tích phân bị giảm so với trước khi tốc độ clock thay đổi. Như vậy, sai số tốc độ clock sẽ tự triệt tiêu và đầu ra digital sẽ đúng chính xác như nó phải là.

Một ưu điểm quan trọng khác của phương pháp này là tín hiệu đầu vào được lấy trung bình khi nó điều khiển mạch tích phân trong phần thời gian cố định (fixed-time) của chu kỳ. Mọi thay đổi của tín hiệu analog trong khoảng thời gian đó đều có tác động tích luỹ lên đầu ra digital ở cuối chu kỳ đó. Các chiến lược ADC khác chỉ ”chụp” mức tín hiệu analog tại một thời điểm duy nhất trong mỗi chu kỳ. Nếu tín hiệu analog ”nhiễu” (chứa các gai/sụt điện áp giả đáng kể), một trong các công nghệ ADC khác thỉnh thoảng có thể chuyển đổi trúng một gai hay một chỗ sụt vì nó lấy tín hiệu lặp lại tại một thời điểm duy nhất. Ngược lại, ADC độ dốc kép (dual-slope) lấy trung bình mọi gai và chỗ sụt trong khoảng thời gian tích phân, nhờ đó cho đầu ra có khả năng chống nhiễu cao hơn. ADC độ dốc kép (Dual-slope) được dùng trong các ứng dụng đòi hỏi độ chính xác cao.

## 13.9 ADC Delta-Sigma (∆Σ)

Một trong các công nghệ ADC tiên tiến hơn là cái gọi là (so-called) delta-sigma, hay ∆Σ (dùng ký hiệu chữ Hy Lạp đúng). Trong toán học và vật lý, chữ Hy Lạp hoa delta (∆) biểu thị *hiệu* hay *sự thay đổi*, còn chữ hoa sigma (Σ) biểu thị *phép lấy tổng*: việc cộng nhiều số hạng với nhau. Đôi khi bộ chuyển đổi này được gọi bằng cùng các chữ Hy Lạp theo thứ tự ngược lại: sigma-delta, hay Σ∆.

Trong một bộ chuyển đổi ∆Σ, tín hiệu điện áp đầu vào analog được nối vào đầu vào của một mạch tích phân, tạo ra một tốc độ thay đổi (rate-of-change) điện áp, hay độ dốc, ở đầu ra tương ứng với độ lớn đầu vào. Điện áp dốc này sau đó được bộ so sánh so với điện thế đất (0 volt). Bộ so sánh đóng vai trò như một kiểu ADC một bit (1-bit), tạo ra 1 bit đầu ra (”cao” hoặc ”thấp”) tuỳ theo đầu ra mạch tích phân dương hay âm. Đầu ra bộ so sánh sau đó được chốt qua một flip-flop loại D (D-type) được clock ở tần số cao, và được *hồi tiếp* về một kênh đầu vào khác trên mạch tích phân, để điều khiển mạch tích phân theo hướng đầu ra 0 volt. Mạch cơ bản trông như thế này:

![](images/p432_1.png)

Mạch op-amp ngoài cùng bên trái là mạch tích phân (cộng). Mạch op-amp tiếp theo mà mạch tích phân đưa vào là bộ so sánh, hay ADC một bit (1-bit). Tiếp theo là flip-flop loại D (D-type), chốt đầu ra bộ so sánh ở mỗi xung clock, gửi tín hiệu ”cao” hoặc ”thấp” tới bộ so sánh tiếp theo ở phía trên mạch. Bộ so sánh cuối cùng này cần thiết để chuyển điện áp đầu ra mức logic đơn cực tính (single-polarity) 0V / 5V của flip-flop thành một tín hiệu điện áp +V / -V để hồi tiếp về mạch tích phân.

Nếu đầu ra mạch tích phân dương, bộ so sánh thứ nhất sẽ xuất tín hiệu ”cao” tới đầu vào D của flip-flop. Ở xung clock tiếp theo, tín hiệu ”cao” này sẽ được xuất từ đường Q vào đầu vào không đảo của bộ so sánh cuối cùng. Bộ so sánh cuối cùng này, thấy một điện áp đầu vào lớn hơn điện áp ngưỡng 1/2 +V, bão hoà theo chiều dương, gửi một tín hiệu +V đầy đủ tới đầu vào kia của mạch tích phân. Tín hiệu hồi tiếp +V này có xu hướng đẩy đầu ra mạch tích phân theo chiều âm. Nếu điện áp đầu ra đó trở nên âm, vòng hồi tiếp sẽ gửi một tín hiệu hiệu chỉnh (-V) vòng về đầu vào phía trên của mạch tích phân để đẩy nó theo chiều dương. Đây là khái niệm delta-sigma trong thực tế: bộ so sánh thứ nhất cảm nhận một *hiệu* (∆) giữa đầu ra mạch tích phân và không volt. Mạch tích phân *cộng dồn* (Σ) đầu ra bộ so sánh với tín hiệu đầu vào analog.

Về mặt chức năng, điều này tạo ra một dòng bit nối tiếp ở đầu ra flip-flop. Nếu đầu vào analog là không volt, mạch tích phân sẽ không có xu hướng dốc theo chiều dương hay âm, ngoại trừ để đáp ứng với điện áp hồi tiếp. Trong tình huống này, đầu ra flip-flop sẽ liên tục dao động giữa ”cao” và ”thấp,” khi hệ thống hồi tiếp ”dò” qua lại, cố duy trì đầu ra mạch tích phân ở không volt:

![](images/p433_1.png)

Tuy nhiên, nếu ta đặt một điện áp đầu vào analog âm, mạch tích phân sẽ có xu hướng dốc đầu ra theo chiều dương. Hồi tiếp chỉ có thể cộng thêm vào sự dốc của mạch tích phân một điện áp cố định trong một thời gian cố định, nên dòng bit ở đầu ra flip-flop sẽ không còn hoàn toàn như cũ:

![](images/p433_2.png)

Bằng cách đặt một tín hiệu đầu vào analog (âm) lớn hơn vào mạch tích phân, ta buộc đầu ra của nó dốc mạnh hơn theo chiều dương. Do đó, hệ thống hồi tiếp phải xuất ra nhiều số 1 hơn trước để đưa đầu ra mạch tích phân về không volt:

![](images/p434_1.png)

Khi tín hiệu đầu vào analog tăng về độ lớn, tần suất xuất hiện số 1 trong đầu ra digital của flip-flop cũng tăng:

![](images/p434_2.png)

Một số nhị phân song song ở đầu ra có được từ mạch này bằng cách lấy trung bình dòng bit nối tiếp. Ví dụ, có thể thiết kế một mạch bộ đếm để thu tổng số các số 1 mà flip-flop xuất ra trong một số xung clock cho trước. Số đếm này khi đó sẽ chỉ thị điện áp đầu vào analog.

Có những biến thể của chủ đề này, dùng nhiều tầng tích phân và/hoặc các mạch so sánh xuất ra nhiều hơn 1 bit, nhưng một khái niệm chung cho mọi bộ chuyển đổi ∆Σ là *lấy mẫu quá mức* (*oversampling*). Lấy mẫu quá mức là khi ADC (trong trường hợp này là ADC một bit (1-bit)) lấy nhiều mẫu của một tín hiệu analog, và các mẫu đã số hoá đó được lấy trung bình. Kết quả cuối cùng là tăng hiệu quả số bit phân giải được từ tín hiệu. Nói cách khác, một ADC một bit (1-bit) lấy mẫu quá mức có thể làm cùng việc như một ADC 8-bit lấy mẫu một lần (one-time), dù ở tốc độ chậm hơn.

## 13.10 Những lưu ý thực tế về mạch ADC

Có lẽ lưu ý quan trọng nhất của một ADC là *độ phân giải* (*resolution*). Độ phân giải là số bit nhị phân mà bộ chuyển đổi xuất ra. Vì mạch ADC nhận vào một tín hiệu analog biến thiên liên tục và phân giải nó thành một trong nhiều bước rời rạc, điều quan trọng là phải biết có tổng cộng bao nhiêu bước như vậy.

Ví dụ, một ADC có đầu ra 10-bit có thể biểu diễn tới 1024 (2<sup>10</sup>) điều kiện đo tín hiệu khác nhau. Trên dải đo từ 0% tới 100%, sẽ có đúng 1024 số nhị phân khác nhau do bộ chuyển đổi xuất ra (từ 0000000000 tới 1111111111, tính cả hai đầu). Một ADC 11-bit sẽ có số trạng thái đầu ra gấp đôi (2048, hay 2<sup>11</sup>), biểu diễn số điều kiện đo tín hiệu khác nhau gấp đôi giữa 0% và 100%.

Độ phân giải rất quan trọng trong các hệ thống thu thập dữ liệu (các mạch được thiết kế để diễn giải và ghi lại các phép đo vật lý dưới dạng điện tử). Giả sử ta đo chiều cao mực nước trong một bồn chứa cao bốn mươi foot (40-foot) bằng một thiết bị có ADC 10-bit. 0 foot nước trong bồn tương ứng với 0% phép đo, còn 40 foot nước trong bồn tương ứng với 100% phép đo. Vì ADC cố định ở 10 bit dữ liệu nhị phân đầu ra, nó sẽ diễn giải bất kỳ mực bồn nào thành một trong 1024 trạng thái có thể có. Để xác định mỗi *bước* của ADC biểu diễn bao nhiêu mực nước vật lý, ta cần chia dải đo 40 foot cho số bước trong dải khả năng (0-to-1024), tức là 1023 (ít hơn 1024 một). Làm vậy, ta được con số 0.039101 foot mỗi bước. Con số này tương đương 0.46921 inch mỗi bước, ít hơn nửa inch mực nước một chút cho mỗi số đếm nhị phân của ADC.

![](images/p435_1.png)

Giá trị bước 0.039101 foot (0.46921 inch) này biểu diễn lượng thay đổi mực bồn nhỏ nhất mà thiết bị phát hiện được. Phải thừa nhận, đây là một lượng nhỏ, ít hơn 0.1% toàn bộ dải đo 40 foot. Tuy nhiên, với một số ứng dụng, nó có thể chưa đủ mịn. Giả sử ta cần thiết bị này có thể chỉ thị thay đổi mực bồn nhỏ tới một phần mười (one-tenth) inch. Để đạt được độ phân giải này mà vẫn duy trì dải đo 40 foot, ta sẽ cần một thiết bị có hơn mười bit ADC.

Để xác định cần bao nhiêu bit ADC, trước hết ta cần xác định có bao nhiêu bước 1/10 inch trong 40 foot. Câu trả lời là 40/(0.1/12), hay 4800 bước 1/10 inch trong 40 foot. Như vậy, ta cần đủ bit để cung cấp ít nhất 4800 bước rời rạc trong một dãy đếm nhị phân. 10 bit cho ta 1023 bước, và ta biết điều này bằng cách tính 2 mũ 10 (2<sup>10</sup> = 1024) rồi trừ đi một. Theo cùng quy trình toán học, 2<sup>11</sup>-1 = 2047, 2<sup>12</sup>-1 = 4095, và 2<sup>13</sup>-1 = 8191. 12 bit thiếu so với lượng cần cho 4800 bước, còn 13 bit thì thừa đủ. Vì vậy, ta cần một thiết bị có độ phân giải ít nhất 13 bit.

Một lưu ý quan trọng khác của mạch ADC là *tần số lấy mẫu* (*sample frequency*), hay *tốc độ chuyển đổi* (*conversion rate*). Đây đơn giản là tốc độ bộ chuyển đổi xuất ra một số nhị phân mới. Cũng như độ phân giải, lưu ý này gắn với ứng dụng cụ thể của ADC. Nếu bộ chuyển đổi được dùng để đo các tín hiệu thay đổi chậm (slow-changing) như mực nước trong bồn chứa, có lẽ nó có thể có tần số lấy mẫu rất chậm mà vẫn hoạt động đủ tốt. Ngược lại, nếu nó được dùng để số hoá một tín hiệu âm tần dao động vài nghìn lần mỗi giây, bộ chuyển đổi cần nhanh hơn đáng kể.

Hãy xét hình minh hoạ sau về tốc độ chuyển đổi ADC so với loại tín hiệu, điển hình cho một ADC xấp xỉ liên tiếp (successive-approximation) với các khoảng lấy mẫu đều đặn:

![](images/p436_1.png)

Ở đây, với tín hiệu thay đổi chậm (slow-changing) này, tốc độ lấy mẫu là thừa đủ để nắm bắt xu hướng chung của nó. Nhưng hãy xét ví dụ *này* với cùng thời gian lấy mẫu:

![](images/p436_2.png)

Khi chu kỳ lấy mẫu quá dài (quá chậm), các chi tiết đáng kể của tín hiệu analog sẽ bị bỏ lỡ. Hãy để ý, đặc biệt ở các phần sau của tín hiệu analog, đầu ra digital hoàn toàn không tái tạo được hình dạng thật. Ngay cả ở đoạn đầu của dạng sóng analog, bản tái tạo digital cũng lệch đáng kể so với hình dạng thật của sóng.

Bắt buộc thời gian lấy mẫu của ADC phải đủ nhanh để nắm bắt các thay đổi thiết yếu trong dạng sóng analog. Theo thuật ngữ thu thập dữ liệu, dạng sóng tần số cao nhất (highest-frequency) mà về lý thuyết một ADC có thể nắm bắt là cái gọi là (so-called) *tần số Nyquist* (*Nyquist frequency*), bằng một nửa (one-half) tần số lấy mẫu của ADC. Vì vậy, nếu một mạch ADC có tần số lấy mẫu 5000 Hz, dạng sóng tần số cao nhất (highest-frequency) mà nó có thể phân giải thành công sẽ là tần số Nyquist 2500 Hz.

Nếu một ADC nhận một tín hiệu đầu vào analog có tần số vượt quá tần số Nyquist của ADC đó, bộ chuyển đổi sẽ xuất ra một tín hiệu đã số hoá có tần số thấp giả. Hiện tượng này được gọi là *aliasing* (chồng phổ). Hãy quan sát hình minh hoạ sau để thấy aliasing xảy ra thế nào:

![](images/p437_1.png)

Hãy để ý chu kỳ của dạng sóng đầu ra dài hơn (chậm hơn) nhiều so với dạng sóng đầu vào, và hai hình dạng sóng thậm chí còn không giống nhau:

![](images/p437_2.png)

Cần hiểu rằng tần số Nyquist là giới hạn tần số tối đa *tuyệt đối* của một ADC, và không biểu thị tần số *thực tế* cao nhất đo được. Để an toàn, không nên chờ đợi một ADC phân giải thành công bất kỳ tần số nào lớn hơn một phần năm (one-fifth) tới một phần mười (one-tenth) tần số lấy mẫu của nó.

Một cách thực tế để ngăn aliasing là đặt một bộ lọc thông thấp (low-pass) trước đầu vào của ADC, để chặn mọi tần số tín hiệu lớn hơn giới hạn thực tế. Bằng cách này, mạch ADC sẽ không thấy bất kỳ tần số quá cao nào và do đó sẽ không cố số hoá chúng. Nói chung, người ta coi việc để các tần số đó không được chuyển đổi tốt hơn là để chúng bị ”chồng phổ” (”aliased”) và xuất hiện ở đầu ra thành tín hiệu giả.

Một thước đo khác về hiệu năng ADC là thứ gọi là *phục hồi bước* (*step recovery*). Đây là thước đo ADC thay đổi đầu ra nhanh đến đâu để khớp với một thay đổi lớn, đột ngột ở đầu vào analog. Đặc biệt ở một số công nghệ bộ chuyển đổi, phục hồi bước là một hạn chế nghiêm trọng. Một ví dụ là bộ chuyển đổi bám, có chu kỳ cập nhật thường nhanh nhưng phục hồi bước chậm một cách không tương xứng.

Một ADC lý tưởng có rất nhiều bit cho độ phân giải rất mịn, lấy mẫu ở tốc độ nhanh như chớp (lightning-fast), và phục hồi từ các bước ngay tức thì. Đáng tiếc, nó cũng không tồn tại trong thế giới thực. Tất nhiên, bất kỳ đặc tính nào trong số này cũng có thể được cải thiện nhờ tăng độ phức tạp mạch, hoặc về mặt tăng số linh kiện và/hoặc các thiết kế mạch đặc biệt được làm để chạy ở tốc độ clock cao hơn. Tuy nhiên, các công nghệ ADC khác nhau có điểm mạnh khác nhau. Đây là bản tóm tắt xếp hạng chúng từ tốt nhất tới kém nhất:

**Tỷ số độ phân giải/độ phức tạp:**

Tích phân độ dốc đơn (Single-slope), tích phân độ dốc kép (dual-slope), bộ đếm, bám, xấp xỉ liên tiếp, flash.

**Tốc độ:**

Flash, bám, xấp xỉ liên tiếp, tích phân độ dốc đơn (single-slope) & bộ đếm, tích phân độ dốc kép (dual-slope).

**Phục hồi bước:**

Flash, xấp xỉ liên tiếp (successive-approximation), tích phân độ dốc đơn (single-slope) & bộ đếm, tích phân độ dốc kép (dual-slope), bám.

Xin hãy nhớ rằng thứ hạng của các công nghệ ADC khác nhau này phụ thuộc vào các yếu tố khác. Chẳng hạn, ADC được đánh giá thế nào về phục hồi bước phụ thuộc vào bản chất của thay đổi bước. ADC bám chậm như nhau khi đáp ứng mọi thay đổi bước, trong khi ADC độ dốc đơn (single-slope) hay ADC bộ đếm sẽ ghi nhận thay đổi bước từ cao xuống thấp (high-to-low) nhanh hơn thay đổi bước từ thấp lên cao (low-to-high). ADC xấp xỉ liên tiếp (Successive-approximation) phân giải bất kỳ tín hiệu analog nào nhanh gần như nhau, nhưng ADC bám sẽ luôn thắng ADC xấp xỉ liên tiếp (successive-approximation) nếu tín hiệu thay đổi chậm hơn một bước phân giải mỗi xung clock. Tôi xếp các bộ chuyển đổi tích phân có tỷ số độ phân giải/độ phức tạp cao hơn các bộ chuyển đổi bộ đếm, nhưng điều này giả định rằng các mạch tích phân analog chính xác ít phức tạp để thiết kế và sản xuất hơn các DAC chính xác cần có trong các bộ chuyển đổi dựa trên bộ đếm (counter-based). Những người khác có thể không đồng ý với giả định này.
