# Chương 1: CÁC PHƯƠNG TRÌNH VÀ HỆ SỐ CHUYỂN ĐỔI HỮU ÍCH (USEFUL EQUATIONS AND CONVERSION FACTORS)

## 1.1 Các phương trình và định luật mạch DC

### 1.1.1 Định luật Ohm và định luật Joule

![](images/p010_1.png)

GHI CHÚ: ký hiệu ”V” (”U” ở châu Âu) đôi khi được dùng để biểu diễn điện áp thay cho ”E”. Trong một số trường hợp, tác giả hoặc người thiết kế mạch có thể chọn chỉ dùng ”V” cho điện áp, không bao giờ dùng ký hiệu ”E.” Những lúc khác, hai ký hiệu được dùng thay thế cho nhau, hoặc ”E” được dùng để biểu diễn điện áp từ một nguồn điện, còn ”V” được dùng để biểu diễn điện áp trên một tải (”sụt” áp).

### 1.1.2 Các định luật Kirchhoff

*”Tổng đại số của tất cả các điện áp trong một vòng phải bằng không.”* **Định luật điện áp Kirchhoff (Kirchhoff’s Voltage Law – KVL)**

*”Tổng đại số của tất cả các dòng điện đi vào và đi ra khỏi một nút phải bằng không.”* **Định luật dòng điện Kirchhoff (Kirchhoff’s Current Law – KCL)**

## 1.2 Các quy tắc của mạch nối tiếp

- Các linh kiện trong một mạch nối tiếp có chung một dòng điện. I<sub>total</sub> = I<sub>1</sub> = I<sub>2</sub> = . . . I<sub>n</sub>
- Điện trở tổng trong một mạch nối tiếp bằng tổng các điện trở riêng lẻ, nên nó *lớn hơn* bất kỳ điện trở riêng lẻ nào. R<sub>total</sub> = R<sub>1</sub> + R<sub>2</sub> + . . . R<sub>n</sub>
- Điện áp tổng trong một mạch nối tiếp bằng tổng các sụt áp riêng lẻ. E<sub>total</sub> = E<sub>1</sub> + E<sub>2</sub> + . . . E<sub>n</sub>

## 1.3 Các quy tắc của mạch song song

- Các linh kiện trong một mạch song song có chung một điện áp. E<sub>total</sub> = E<sub>1</sub> = E<sub>2</sub> = . . . E<sub>n</sub>
- Điện trở tổng trong một mạch song song *nhỏ hơn* bất kỳ điện trở riêng lẻ nào. R<sub>total</sub> = 1 / (1/R<sub>1</sub> + 1/R<sub>2</sub> + . . . 1/R<sub>n</sub>)
- Dòng điện tổng trong một mạch song song bằng tổng các dòng điện nhánh riêng lẻ. I<sub>total</sub> = I<sub>1</sub> + I<sub>2</sub> + . . . I<sub>n</sub>

## 1.4 Giá trị tương đương của linh kiện nối tiếp và song song

### 1.4.1 Điện trở nối tiếp và song song

![](images/p011_1.png)

### 1.4.2 Điện cảm nối tiếp và song song

![](images/p011_2.png)

### 1.4.3 Điện dung nối tiếp và song song

![](images/p012_1.png)

## 1.5 Phương trình tính kích thước tụ điện

![](images/p012_2.png)

![](images/p013_1.png)

Một công thức tính điện dung theo picofarad dùng các kích thước thực tế:

![](images/p013_2.png)

## 1.6 Phương trình tính kích thước cuộn cảm

![](images/p014_1.png)

Các công thức Wheeler cho điện cảm của cuộn dây lõi không khí dưới đây hữu ích cho các cuộn cảm tần số vô tuyến. Công thức sau cho điện cảm của một cuộn solenoid lõi không khí một lớp có độ chính xác khoảng 1% khi 2r/l < 3. Công thức cuộn dày chính xác 1% khi các số hạng ở mẫu số xấp xỉ bằng nhau. Công thức xoắn ốc của Wheeler chính xác 1% khi c>0.2r. Tuy đây là công thức cho ”dây tròn”, nó vẫn có thể áp dụng cho các cuộn cảm xoắn ốc trên mạch in với độ chính xác giảm đi.

![](images/p014_2.png)

Điện cảm tính theo henry của một cuộn cảm mạch in hình vuông được cho bởi hai công thức, ứng với p=q và p≠q.

![](images/p015_1.png)

**Chọn cỡ dây cho cuộn cảm**

Bảng dây cho biết ”số vòng trên mỗi inch” (”turns per inch”) của dây điện từ tráng men, dùng với các công thức điện cảm cho cuộn dây. Diện tích tiết diện (cross-section) tính theo circular-mil quyết định khả năng mang dòng điện của dây.

![](images/p015_2.png)

## 1.7 Các phương trình hằng số thời gian

### 1.7.1 Giá trị hằng số thời gian trong mạch RC và RL nối tiếp

Hằng số thời gian tính bằng giây = RC

Hằng số thời gian tính bằng giây = L/R

### 1.7.2 Tính điện áp hoặc dòng điện tại một thời điểm cho trước

![](images/p016_1.png)

### 1.7.3 Tính thời gian tại một điện áp hoặc dòng điện cho trước

![](images/p016_2.png)

## 1.8 Các phương trình mạch AC

### 1.8.1 Cảm kháng

![](images/p016_3.png)

### 1.8.2 Dung kháng

![](images/p017_1.png)

### 1.8.3 Trở kháng theo R và X

Z<sub>L</sub> = R + jX<sub>L</sub>

Z<sub>C</sub> = R - jX<sub>C</sub>

### 1.8.4 Định luật Ohm cho AC

![](images/p017_2.png)

### 1.8.5 Trở kháng nối tiếp và song song

![](images/p017_3.png)

GHI CHÚ: Mọi trở kháng phải được tính ở dạng số *phức* thì các phương trình này mới đúng.

### 1.8.6 Cộng hưởng

![](images/p018_1.png)

GHI CHÚ: Phương trình này áp dụng cho một mạch LC không có điện trở (non-resistive). Trong các mạch có điện trở cũng như điện cảm và điện dung, phương trình này chỉ áp dụng cho cấu hình nối tiếp và cho cấu hình song song khi R rất nhỏ.

### 1.8.7 Công suất AC

![](images/p018_2.png)

## 1.9 Decibel

![](images/p019_1.png)

## 1.10 Tiền tố hệ mét và chuyển đổi đơn vị

- **Tiền tố hệ mét**
- Yotta = 10<sup>24</sup> Ký hiệu: Y
- Zetta = 10<sup>21</sup> Ký hiệu: Z
- Exa = 10<sup>18</sup> Ký hiệu: E
- Peta = 10<sup>15</sup> Ký hiệu: P
- Tera = 10<sup>12</sup> Ký hiệu: T
- Giga = 10<sup>9</sup> Ký hiệu: G
- Mega = 10<sup>6</sup> Ký hiệu: M
- Kilo = 10<sup>3</sup> Ký hiệu: k
- Hecto = 10<sup>2</sup> Ký hiệu: h
- Deca = 10<sup>1</sup> Ký hiệu: da
- Deci = 10<sup>−1</sup> Ký hiệu: d
- Centi = 10<sup>−2</sup> Ký hiệu: c
- Milli = 10<sup>−3</sup> Ký hiệu: m
- Micro = 10<sup>−6</sup> Ký hiệu: µ
- Nano = 10<sup>−9</sup> Ký hiệu: n
- Pico = 10<sup>−12</sup> Ký hiệu: p
- Femto = 10<sup>−15</sup> Ký hiệu: f
- Atto = 10<sup>−18</sup> Ký hiệu: a
- Zepto = 10<sup>−21</sup> Ký hiệu: z
- Yocto = 10<sup>−24</sup> Ký hiệu: y

![](images/p020_1.png)

- **Hệ số chuyển đổi nhiệt độ**
- <sup>o</sup>F = (<sup>o</sup>C)(9/5) + 32
- <sup>o</sup>C = (<sup>o</sup>F - 32)(5/9)
- <sup>o</sup>R = <sup>o</sup>F + 459.67
- <sup>o</sup>K = <sup>o</sup>C + 273.15

**Quan hệ tương đương về thể tích**

1 gallon Mỹ (gal) = 231.0 inch khối (in<sup>3</sup>) = 4 quart (qt) = 8 pint (pt) = 128 ounce chất lỏng (fl. oz.) = 3.7854 lít (l)

1 gallon Anh (Imperial gallon, gal) = 160 ounce chất lỏng (fl. oz.) = 4.546 lít (l)

**Quan hệ tương đương về khoảng cách**

1 inch (in) = 2.540000 centimet (cm)

**Quan hệ tương đương về vận tốc**

1 dặm mỗi giờ (mi/h) = 88 foot mỗi phút (ft/m) = 1.46667 foot mỗi giây (ft/s) = 1.60934 kilomet mỗi giờ (km/h) = 0.44704 mét mỗi giây (m/s) = 0.868976 knot (knot – quốc tế)

**Quan hệ tương đương về trọng lượng**

1 pound (lb) = 16 ounce (oz) = 0.45359 kilogram (kg)

**Quan hệ tương đương về lực**

1 pound-force (lbf) = 4.44822 newton (N)

**Gia tốc trọng trường (rơi tự do), chuẩn Trái Đất**

9.806650 mét trên giây trên giây (m/s<sup>2</sup>) = 32.1740 foot trên giây trên giây (ft/s<sup>2</sup>)

**Quan hệ tương đương về diện tích**

1 acre = 43560 foot vuông (ft<sup>2</sup>) = 4840 yard vuông (yd<sup>2</sup>) = 4046.86 mét vuông (m<sup>2</sup>)

**Quan hệ tương đương về áp suất**

1 pound trên inch vuông (psi) = 2.03603 inch thủy ngân (in. Hg) = 27.6807 inch nước (in. W.C.) = 6894.757 pascal (Pa) = 0.0680460 atmosphere (Atm) = 0.0689476 bar (bar)

**Quan hệ tương đương về năng lượng hoặc công**

1 british thermal unit (BTU – ”International Table”) = 251.996 calorie (cal – ”International Table”) = 1055.06 joule (J) = 1055.06 watt-seconds (W-s) = 0.293071 watt-hour (W-hr) = 1.05506 x 10<sup>10</sup> erg (erg) = 778.169 foot-pound-force (ft-lbf)

**Quan hệ tương đương về công suất**

1 mã lực (hp – 550 ft-lbf/s) = 745.7 watt (W) = 2544.43 british thermal unit mỗi giờ (BTU/hr) = 0.0760181 mã lực nồi hơi (hp – boiler)

**Quan hệ tương đương về mô-men xoắn động cơ**

![](images/p022_1.png)

Tìm hàng ứng với đơn vị mô-men xoắn đã biết ở bên trái bảng. Nhân với hệ số nằm dưới cột của đơn vị mong muốn. Ví dụ, để đổi mô-men xoắn 2 oz-in sang n-m, tìm hàng oz-in ở bên trái bảng. Tìm 7.062 x 10<sup>−3</sup> tại giao điểm với cột đơn vị n-m mong muốn. Nhân 2 oz-in x (7.062 x 10<sup>−3</sup> ) = 14.12 x 10<sup>−3</sup> n-m.

Việc chuyển đổi giữa các đơn vị rất dễ nếu bạn có sẵn một bộ quan hệ tương đương để dùng. Giả sử ta muốn đổi một lượng năng lượng 2500 calorie sang watt-hours. Việc ta cần làm là tìm một cặp giá trị tương đương cho các đơn vị đó. Trong phần tham khảo ở đây, ta thấy 251.996 calorie bằng về mặt vật lý với 0.293071 watt hour. Để đổi từ calorie sang watt-hours, ta phải lập một ”phân số đơn vị” (”unity fraction”) từ các giá trị bằng nhau về mặt vật lý này (một phân số gồm các con số khác nhau và đơn vị khác nhau, với tử số và mẫu số bằng nhau về mặt *vật lý*), đặt đơn vị mong muốn ở tử số và đơn vị ban đầu ở mẫu số, rồi nhân giá trị calorie ban đầu với phân số đó.

Vì hai số hạng của ”phân số đơn vị” bằng nhau về mặt vật lý, nên xét toàn bộ, phân số đó có giá trị *vật lý* bằng 1, và do đó không làm thay đổi giá trị thực của bất kỳ con số nào khi nhân với nó. Tuy nhiên, khi các đơn vị được triệt tiêu, đơn vị sẽ thay đổi. Ví dụ, 2500 calorie nhân với phân số đơn vị (0.293071 w-hr / 251.996 cal) = 2.9075 watt-hours.

![](images/p023_1.png)

Cách chuyển đổi đơn vị bằng ”phân số đơn vị” có thể mở rộng ra nhiều bước. Giả sử ta muốn đổi một số đo lưu lượng chất lỏng 175 gallon mỗi giờ sang lít mỗi ngày. Ở đây ta có hai đơn vị cần đổi: gallon sang lít, và giờ sang ngày. Hãy nhớ rằng chữ ”per” (”mỗi”) trong toán học có nghĩa là ”chia cho,” nên con số ban đầu 175 gallon *mỗi* giờ nghĩa là 175 gallon chia cho giờ. Biểu diễn con số ban đầu thành một phân số như vậy, ta nhân nó với các phân số đơn vị cần thiết để đổi gallon sang lít (3.7854 lít = 1 gallon), và giờ sang ngày (1 ngày = 24 giờ). Các đơn vị phải được sắp xếp trong phân số đơn vị sao cho những đơn vị không mong muốn triệt tiêu lẫn nhau ở trên và dưới các gạch phân số. Với bài toán này, điều đó có nghĩa là dùng phân số đơn vị đổi gallon sang lít (gallons-to-liters) (3.7854 liters / 1 gallon) và phân số đơn vị đổi giờ sang ngày (hours-to-days) (24 hours / 1 day):

![](images/p024_1.png)

Đáp số cuối cùng (đã chuyển đổi) của ta là 15898.68 lít mỗi ngày.

## 1.11 Dữ liệu

Các hệ số chuyển đổi được lấy từ ấn bản 78<sup>th</sup> của *CRC Handbook of Chemistry and Physics*, và ấn bản 3<sup>rd</sup> của *Instrument Engineers’ Handbook – Process Measurement and Analysis* của Bela Liptak.

## 1.12 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Gerald Gardner** (Tháng 1 năm 2003): Bổ sung phép chuyển đổi gallon Anh (Imperial gallon).
