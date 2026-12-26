# Chương 2: SỐ PHỨC (COMPLEX NUMBERS)

## 2.1 Giới thiệu

Nếu cần mô tả khoảng cách giữa hai thành phố, tôi có thể đưa ra câu trả lời gồm một con số duy nhất tính bằng dặm, kilomet hay một đơn vị đo chiều dài nào khác. Tuy nhiên, nếu tôi phải mô tả cách đi từ thành phố này sang thành phố kia, tôi sẽ phải cung cấp nhiều thông tin hơn chỉ là khoảng cách giữa hai thành phố đó; tôi cũng sẽ phải cung cấp thông tin về *hướng* đi nữa.

Loại thông tin biểu diễn một chiều duy nhất, như khoảng cách thẳng, được gọi là đại lượng *scalar* (vô hướng) trong toán học. Số vô hướng là loại số mà bạn đã dùng trong gần như mọi ứng dụng toán học của mình cho tới giờ. Ví dụ, điện áp do một pin tạo ra là một đại lượng vô hướng. Điện trở của một đoạn dây (ohm), hay dòng điện qua nó (amp), cũng vậy.

Tuy nhiên, khi bắt đầu phân tích mạch dòng điện xoay chiều, ta thấy rằng các đại lượng điện áp, dòng điện, và thậm chí điện trở (trong AC gọi là *impedance*, trở kháng) không phải là những đại lượng một chiều (one-dimensional) quen thuộc mà ta vẫn đo trong mạch DC. Thay vào đó, những đại lượng này, vì chúng động (xoay chiều về hướng và biên độ), có thêm những chiều khác cần được xét tới. Tần số và độ lệch pha là hai trong số những chiều tham gia vào. Ngay cả với các mạch AC tương đối đơn giản, khi ta chỉ làm việc với một tần số duy nhất, ta vẫn phải xử lý chiều độ lệch pha bên cạnh biên độ.

Để phân tích thành công mạch AC, ta cần làm việc với các đối tượng và kỹ thuật toán học có khả năng biểu diễn những đại lượng nhiều chiều (multi-dimensional) này. Đây là lúc ta cần bỏ số vô hướng để dùng thứ gì đó phù hợp hơn: *complex numbers* (số phức). Giống như ví dụ chỉ đường từ thành phố này sang thành phố kia, các đại lượng AC trong một mạch một tần số (single-frequency) có cả biên độ (tương tự: khoảng cách) lẫn độ lệch pha (tương tự: hướng). Số phức là một đại lượng toán học duy nhất có thể biểu diễn cùng lúc hai chiều biên độ và độ lệch pha này.

Số phức dễ nắm bắt hơn khi được biểu diễn bằng hình vẽ. Nếu tôi vẽ một đoạn thẳng có độ dài (độ lớn) và góc (hướng) nhất định, tôi có một biểu diễn hình học của số phức, mà trong vật lý thường gọi là *vector*: (Hình 2.1)

![](images/p037_1.png)

Hình 2.1: Vector có cả độ lớn lẫn hướng.

Giống như khoảng cách và hướng trên bản đồ, phải có một hệ quy chiếu chung nào đó thì các con số góc mới có ý nghĩa. Trong trường hợp này, hướng thẳng sang phải được coi là 0<sup>o</sup>, và các góc được tính theo chiều dương ngược chiều kim đồng hồ (counter-clockwise): (Hình 2.2)

Ý tưởng biểu diễn một con số dưới dạng hình vẽ chẳng có gì mới. Tất cả chúng ta đều học điều này ở trường tiểu học với “trục số:” (Hình 2.3)

Ta thậm chí đã học phép cộng và phép trừ hoạt động như thế nào bằng cách xem các độ dài (độ lớn) xếp nối nhau để cho ra kết quả cuối cùng: (Hình 2.4)

Sau đó, ta học được rằng có cách ký hiệu các giá trị *nằm giữa* các số nguyên đánh dấu trên trục. Đó là các đại lượng phân số hoặc thập phân: (Hình 2.5)

Sau nữa, ta học được rằng trục số cũng có thể kéo dài sang bên trái số không: (Hình 2.6)

![](images/p038_1.png)

Hình 2.2: La bàn vector

![](images/p038_2.png)

Hình 2.3: Trục số.

![](images/p038_3.png)

Hình 2.4: Phép cộng trên “trục số”.

![](images/p038_4.png)

Hình 2.5: Định vị một phân số trên “trục số”

![](images/p039_1.png)

Hình 2.6: “Trục số” thể hiện cả số dương lẫn số âm.

Các tập hợp số này (số tự nhiên, số nguyên, số hữu tỷ, số vô tỷ, số thực, v.v.) học ở trường tiểu học có chung một đặc điểm: tất cả đều *một chiều (one-dimensional)*. Tính thẳng của trục số minh hoạ điều này bằng hình vẽ. Bạn có thể đi lên hoặc xuống trục số, nhưng mọi “chuyển động” dọc trục đó bị giới hạn trên một trục duy nhất (nằm ngang). Số vô hướng một chiều (One-dimensional) hoàn toàn đủ dùng để đếm hạt, biểu diễn trọng lượng hay đo điện áp pin DC, nhưng chúng không đủ khả năng biểu diễn thứ gì đó phức tạp hơn như khoảng cách *và* hướng giữa hai thành phố, hay biên độ *và* pha của một dạng sóng AC. Để biểu diễn những loại đại lượng này, ta cần các biểu diễn nhiều chiều. Nói cách khác, ta cần một trục số có thể chỉ theo các hướng khác nhau, và đó chính xác là một vector.

- **ÔN TẬP:**
- Số *scalar* (vô hướng) là loại đối tượng toán học mà mọi người quen dùng trong cuộc sống hằng ngày: một đại lượng một chiều (one-dimensional) như nhiệt độ, chiều dài, trọng lượng, v.v.
- *Complex number* (số phức) là một đại lượng toán học biểu diễn hai chiều độ lớn và hướng.
- *Vector* là một biểu diễn hình học của số phức. Nó trông như một mũi tên, có điểm gốc, đầu mũi, độ dài xác định và hướng xác định. Đôi khi từ *phasor* được dùng trong các ứng dụng điện, khi góc của vector biểu diễn độ lệch pha giữa các dạng sóng.

## 2.2 Vector và dạng sóng AC

OK, vậy chính xác thì làm thế nào để biểu diễn các đại lượng điện áp hoặc dòng điện AC dưới dạng vector? Độ dài của vector biểu diễn độ lớn (hay biên độ) của dạng sóng, như thế này: (Hình 2.7)

Biên độ của dạng sóng càng lớn thì độ dài vector tương ứng càng lớn. Còn góc của vector thì biểu diễn độ lệch pha tính bằng độ giữa dạng sóng đang xét và một dạng sóng khác làm “mốc chuẩn” về thời gian. Thường thì khi biểu diễn pha của một dạng sóng trong mạch, nó được lấy mốc theo dạng sóng điện áp nguồn power (được quy ước tuỳ ý là “ở” 0<sup>o</sup>). Hãy nhớ rằng pha luôn là một số đo *tương đối* giữa hai dạng sóng chứ không phải một tính chất tuyệt đối. (Hình 2.8) (Hình 2.9)

Độ lệch pha tính bằng độ giữa hai dạng sóng càng lớn thì độ chênh góc giữa các vector tương ứng càng lớn. Là một số đo tương đối, giống như điện áp, độ lệch pha (góc vector) chỉ có ý nghĩa khi so với một dạng sóng chuẩn nào đó. Thường thì dạng sóng “mốc chuẩn” này là điện áp nguồn power AC chính trong mạch. Nếu có nhiều hơn

![](images/p040_1.png)

Hình 2.7: Độ dài vector biểu diễn độ lớn điện áp AC.

![](images/p040_2.png)

Hình 2.8: Góc vector là pha so với một dạng sóng khác.

![](images/p041_1.png)

Hình 2.9: Độ lệch pha giữa các sóng và góc pha của vector

một nguồn điện áp AC, thì một trong các nguồn đó được chọn tuỳ ý làm mốc pha cho mọi số đo khác trong mạch.

Khái niệm điểm mốc này không khác gì khái niệm điểm “ground” trong mạch dùng làm mốc điện áp. Với một điểm được xác định rõ trong mạch được coi là “ground,” ta có thể nói về điện áp “trên” hay “tại” từng điểm trong mạch, với ngầm hiểu rằng các điện áp đó (luôn là tương đối giữa *hai* điểm) được lấy mốc theo “ground.” Tương tự, với một điểm mốc pha được xác định rõ, ta có thể nói về điện áp và dòng điện trong mạch AC có góc pha xác định. Ví dụ, nếu dòng điện trong một mạch AC được mô tả là “24.3 milliamp tại -64 độ,” điều đó có nghĩa là dạng sóng dòng điện có biên độ 24.3 mA, và nó trễ 64<sup>o</sup> so với dạng sóng mốc, thường được giả định là dạng sóng điện áp nguồn chính.

- **ÔN TẬP:**
- Khi dùng để mô tả một đại lượng AC, độ dài của vector biểu diễn biên độ của sóng, còn góc của vector biểu diễn góc pha của sóng so với một dạng sóng (mốc) nào đó khác.

## 2.3 Phép cộng vector đơn giản

Hãy nhớ rằng vector là các đối tượng toán học giống như các con số trên trục số: chúng có thể được cộng, trừ, nhân và chia. Phép cộng có lẽ là phép toán vector dễ hình dung nhất, nên ta sẽ bắt đầu với nó. Nếu cộng các vector có cùng góc, độ lớn (độ dài) của chúng cộng lại giống như các đại lượng vô hướng thông thường: (Hình 2.10)

![](images/p041_2.png)

Hình 2.10: Với cùng một góc, độ lớn vector cộng lại như số vô hướng.

Tương tự, nếu các nguồn điện áp AC có cùng góc pha được nối nối tiếp với nhau, điện áp của chúng cộng lại đúng như bạn có thể chờ đợi với các pin DC: (Hình 2.11)

Xin lưu ý các ký hiệu cực tính (+) và (-) cạnh các đầu dây của hai nguồn AC. Dù ta biết AC không có “cực tính” theo nghĩa như DC, những ký hiệu này

![](images/p042_1.png)

Hình 2.11: Các điện áp AC “cùng pha” cộng lại như điện áp pin DC.

là thiết yếu để biết cách lấy mốc cho các góc pha đã cho của các điện áp. Điều này sẽ rõ hơn trong ví dụ tiếp theo.

Nếu cộng các vector ngược chiều trực tiếp với nhau (lệch pha 180<sup>o</sup>), độ lớn (độ dài) của chúng trừ đi nhau, giống như các đại lượng vô hướng dương và âm trừ nhau khi cộng: (Hình 2.12)

![](images/p042_2.png)

Hình 2.12: Độ lớn của các vector ngược chiều trực tiếp trừ đi nhau.

Tương tự, nếu các nguồn điện áp AC ngược chiều được nối nối tiếp, điện áp của chúng trừ đi nhau đúng như bạn có thể chờ đợi với các pin DC nối ngược chiều nhau: (Hình 2.13)

Để xác định các nguồn điện áp này có ngược chiều nhau hay không cần xem xét các ký hiệu cực tính *và* góc pha của chúng. Hãy để ý các ký hiệu cực tính trong sơ đồ trên dường như chỉ ra điện áp cộng dồn (từ trái sang phải, ta thấy - và + trên nguồn 6 volt, - và + trên nguồn 8 volt). Dù những ký hiệu cực tính này bình thường sẽ chỉ ra hiệu ứng *cộng dồn* trong mạch DC (hai điện áp cùng tác động để tạo ra điện áp tổng lớn hơn), trong mạch AC này chúng thực ra đẩy theo hai hướng ngược nhau, vì một điện áp có góc pha 0<sup>o</sup> còn điện áp kia có góc pha 180<sup>o</sup>. Tất nhiên, kết quả là điện áp tổng bằng 2 volt.

Ta cũng có thể vẽ các điện áp ngược chiều trừ nhau khi nối tiếp như thế này: (Hình 2.14)

Hãy để ý rằng giờ đây các cực tính có vẻ ngược nhau, do đảo các đầu nối dây trên nguồn 8 volt. Vì cả hai nguồn được mô tả là có góc pha bằng nhau

![](images/p043_1.png)

Hình 2.13: Các điện áp AC ngược chiều trừ nhau như các điện áp pin ngược chiều.

![](images/p043_2.png)

Hình 2.14: Các điện áp ngược chiều dù góc pha bằng nhau.

(0<sup>o</sup>), chúng thực sự ngược chiều nhau, và hiệu ứng tổng thể giống như tình huống trước với các cực tính “cộng dồn” và góc pha khác nhau: điện áp tổng chỉ có 2 volt. (Hình 2.15)

![](images/p044_1.png)

Hình 2.15: Cũng như có hai cách biểu diễn pha của các nguồn, có hai cách biểu diễn kết quả tổng của chúng.

Điện áp kết quả có thể được biểu diễn theo hai cách khác nhau: 2 volt tại 180<sup>o</sup> với ký hiệu (-) ở bên trái và ký hiệu (+) ở bên phải, hoặc 2 volt tại 0<sup>o</sup> với ký hiệu (+) ở bên trái và ký hiệu (-) ở bên phải. Đảo dây của một nguồn điện áp AC cũng giống như dịch pha (phase-shifting) nguồn đó 180<sup>o</sup>. (Hình 2.16)

![](images/p044_2.png)

Hình 2.16: Ví dụ về các nguồn điện áp tương đương.

## 2.4 Phép cộng vector phức

Nếu cộng các vector có góc khác nhau, độ lớn (độ dài) của chúng cộng lại khá khác so với độ lớn vô hướng: (Hình 2.17)

Nếu hai điện áp AC – lệch pha 90<sup>o</sup> – được cộng với nhau bằng cách nối nối tiếp, độ lớn điện áp của chúng không cộng hay trừ trực tiếp như với các điện áp vô hướng trong DC. Thay vào đó, các đại lượng điện áp này là đại lượng phức, và giống như các vector ở trên, vốn cộng lại theo kiểu lượng giác, một nguồn 6 volt tại 0<sup>o</sup> cộng với một nguồn 8 volt tại 90<sup>o</sup> cho kết quả 10 volt tại góc pha 53.13<sup>o</sup>: (Hình 2.18)

So với phân tích mạch DC, điều này quả thật rất lạ. Hãy để ý rằng ta có thể có số chỉ voltmeter lần lượt là 6 và 8 volt trên hai nguồn điện áp AC,

![](images/p045_1.png)

Hình 2.17: Với các góc khác nhau, độ lớn vector không cộng trực tiếp.

![](images/p045_2.png)

Hình 2.18: Các nguồn 6V và 8V cộng lại thành 10V nhờ lượng giác.

vậy mà điện áp tổng chỉ đọc được 10 volt!

Không có phép tương tự DC nào phù hợp cho điều ta đang thấy ở đây với hai điện áp AC hơi lệch pha. Điện áp DC chỉ có thể trợ giúp trực tiếp hoặc chống lại trực tiếp, không có gì ở giữa. Với AC, hai điện áp có thể trợ giúp hoặc chống lại nhau *ở bất kỳ mức độ nào* giữa trợ giúp hoàn toàn (fully-aiding) và chống lại hoàn toàn (fully-opposing), kể cả hai đầu mút. Nếu không dùng ký hiệu vector (số phức) để mô tả các đại lượng AC, việc thực hiện các phép tính toán học để phân tích mạch AC sẽ *rất* khó khăn.

Trong mục tiếp theo, ta sẽ học cách biểu diễn các đại lượng vector bằng ký hiệu thay vì bằng hình vẽ. Sơ đồ vector và tam giác đủ để minh hoạ khái niệm chung, nhưng cần dùng các phương pháp ký hiệu chính xác hơn nếu muốn thực hiện bất kỳ phép tính nghiêm túc nào trên các đại lượng này.

- **ÔN TẬP:**
- Điện áp DC chỉ có thể hoặc trợ giúp trực tiếp hoặc chống lại trực tiếp nhau khi nối nối tiếp. Điện áp AC có thể trợ giúp hoặc chống lại nhau *ở bất kỳ mức độ nào* tuỳ thuộc vào độ lệch pha giữa chúng.

## 2.5 Ký hiệu dạng cực và dạng chữ nhật

Để làm việc với các số phức này mà không cần vẽ vector, trước hết ta cần một kiểu ký hiệu toán học chuẩn nào đó. Có hai dạng ký hiệu số phức cơ bản: *polar* (dạng cực) và *rectangular* (dạng chữ nhật).

Dạng cực là khi số phức được ký hiệu bằng *độ dài* (còn gọi là *độ lớn* (magnitude), *giá trị tuyệt đối* (absolute value), hay *mô-đun* (modulus)) và *góc* của vector của nó (thường ký hiệu bằng một ký hiệu góc trông như thế này: ∠). Dùng phép tương tự bản đồ, ký hiệu dạng cực cho vector từ thành phố New York tới San Diego sẽ kiểu như “2400 dặm, hướng tây nam.” Dưới đây là hai ví dụ về vector và ký hiệu dạng cực của chúng: (Hình 2.19)

![](images/p046_1.png)

Hình 2.19: Các vector với ký hiệu dạng cực.

Hướng chuẩn của góc vector trong tính toán mạch AC định nghĩa 0<sup>o</sup> là hướng sang phải (nằm ngang), khi đó 90<sup>o</sup> là thẳng lên, 180<sup>o</sup> là sang trái, và 270<sup>o</sup> là thẳng xuống. Xin lưu ý rằng các vector hướng “xuống” có thể có góc biểu diễn ở dạng cực là số dương lớn hơn 180, hoặc số âm nhỏ hơn 180. Ví dụ, một vector có góc ∠270<sup>o</sup> (thẳng xuống) cũng có thể được nói là có góc -90<sup>o</sup>. (Hình 2.20) Vector bên phải ở trên (7.81 ∠230.19<sup>o</sup>) cũng có thể được ký hiệu là 7.81 ∠-129.81<sup>o</sup>.

![](images/p047_1.png)

Hình 2.20: La bàn vector

Còn dạng chữ nhật là khi số phức được ký hiệu bằng các thành phần ngang và dọc tương ứng của nó. Về bản chất, vector nghiêng được coi là cạnh huyền của một tam giác vuông, mô tả bằng độ dài của cạnh kề và cạnh đối. Thay vì mô tả độ dài và hướng của vector bằng cách ký hiệu độ lớn và góc, nó được mô tả theo kiểu “sang trái/phải bao xa” và “lên/xuống bao xa.”

Hai đại lượng theo hai chiều này (ngang và dọc) được ký hiệu bằng hai con số. Để phân biệt chiều ngang và chiều dọc với nhau, chiều dọc được đặt tiền tố bằng chữ thường (lower-case) “i” (trong toán học thuần tuý) hoặc “j” (trong điện tử). Những chữ thường (lower-case) này không biểu diễn một biến vật lý (như dòng điện tức thời, cũng được ký hiệu bằng chữ thường (lower-case) “i”), mà là các *toán tử* (operators) toán học dùng để phân biệt thành phần dọc của vector với thành phần ngang của nó. Là một số phức hoàn chỉnh, các đại lượng ngang và dọc được viết thành một tổng: (Hình 2.21)

Thành phần ngang được gọi là thành phần *real* (thực), vì chiều đó tương thích với các số vô hướng (“thực”) thông thường. Thành phần dọc được gọi là thành phần *imaginary* (ảo), vì chiều đó nằm theo một hướng khác, hoàn toàn xa lạ với thang của các số thực. (Hình 2.22)

Trục “thực” của đồ thị tương ứng với trục số quen thuộc mà ta đã thấy trước đó: trục có cả giá trị dương lẫn âm trên đó. Trục “ảo” của đồ thị tương ứng với một trục số khác đặt vuông góc 90<sup>o</sup> với trục “thực”. Vì vector là những thứ hai chiều (two-dimensional),

![](images/p048_1.png)

Hình 2.21: Ở dạng “chữ nhật”, độ dài và hướng của vector được ký hiệu theo khoảng trải ngang và dọc của nó, số thứ nhất biểu diễn chiều ngang (“thực”) và số thứ hai (có tiền tố “j”) biểu diễn chiều dọc (“ảo”).

![](images/p048_2.png)

Hình 2.22: La bàn vector với trục thực và trục ảo

ta phải có một “bản đồ” hai chiều (two-dimensional) để biểu diễn chúng, do đó có hai trục số vuông góc với nhau: (Hình 2.23)

![](images/p049_1.png)

Hình 2.23: La bàn vector với trục số thực và trục số ảo (“j”).

Phương pháp ký hiệu nào cũng hợp lệ cho số phức. Lý do chính để có hai phương pháp ký hiệu là cho dễ tính tay, dạng chữ nhật thuận tiện cho phép cộng và phép trừ, còn dạng cực thuận tiện cho phép nhân và phép chia.

Chuyển đổi giữa hai dạng ký hiệu chỉ cần lượng giác đơn giản. Để chuyển từ dạng cực sang dạng chữ nhật, tìm thành phần thực bằng cách nhân độ lớn dạng cực với cosin của góc, và thành phần ảo bằng cách nhân độ lớn dạng cực với sin của góc. Điều này có thể dễ hiểu hơn nếu vẽ các đại lượng thành các cạnh của một tam giác vuông, cạnh huyền của tam giác biểu diễn chính vector (độ dài và góc của nó so với phương ngang tạo thành dạng cực), các cạnh ngang và dọc lần lượt biểu diễn các thành phần dạng chữ nhật “thực” và “ảo”: (Hình 2.24)

![](images/p050_1.png)

Hình 2.24: Vector độ lớn theo các thành phần thực (4) và ảo (j3).

![](images/p050_2.png)

Để chuyển từ dạng chữ nhật sang dạng cực, tìm độ lớn dạng cực bằng Định lý Pythagore (độ lớn dạng cực là cạnh huyền của tam giác vuông, còn các thành phần thực và ảo lần lượt là cạnh kề và cạnh đối), và tìm góc bằng cách lấy arctang của thành phần ảo chia cho thành phần thực:

![](images/p050_3.png)

- **ÔN TẬP:**
- Ký hiệu *dạng cực* (Polar) biểu diễn số phức theo độ dài và hướng góc của vector của nó tính từ điểm gốc. Ví dụ: bay 45 dặm ∠203<sup>o</sup> (Tây theo Tây Nam).
- Ký hiệu *dạng chữ nhật* (Rectangular) biểu diễn số phức theo các chiều ngang và dọc của nó. Ví dụ: lái xe 41 dặm về hướng Tây, rồi rẽ và lái 18 dặm về hướng Nam.
- Trong ký hiệu dạng chữ nhật, đại lượng thứ nhất là thành phần “thực” (chiều ngang của vector) và đại lượng thứ hai là thành phần “ảo” (chiều dọc của vector). Thành phần ảo được đặt sau chữ thường (lower-case) “j,” đôi khi gọi là *toán tử j* (j operator).
- Cả hai dạng ký hiệu cực và chữ nhật của số phức có thể được liên hệ bằng hình vẽ dưới dạng một tam giác vuông, với cạnh huyền biểu diễn chính vector (dạng cực: độ dài cạnh huyền = độ lớn; góc so với cạnh ngang = góc), cạnh ngang biểu diễn thành phần “thực” của dạng chữ nhật, và cạnh dọc biểu diễn thành phần “ảo” của dạng chữ nhật.

## 2.6 Số học số phức

Vì số phức là những thực thể toán học chính danh, giống như số vô hướng, chúng có thể được cộng, trừ, nhân, chia, bình phương, nghịch đảo, v.v., giống như bất kỳ loại số nào khác. Một số máy tính khoa học được lập trình để thực hiện trực tiếp các phép toán này trên hai hay nhiều số phức, nhưng các phép toán này cũng có thể làm “bằng tay.” Mục này sẽ cho bạn thấy các phép toán cơ bản được thực hiện như thế nào. *Rất* nên trang bị cho mình một máy tính khoa học có khả năng thực hiện các phép tính số học trên số phức một cách dễ dàng. Nó sẽ làm việc học mạch AC của bạn dễ chịu hơn nhiều so với khi phải làm mọi phép tính theo cách dài hơn.

Phép cộng và phép trừ số phức ở dạng chữ nhật rất dễ. Với phép cộng, chỉ cần cộng các thành phần thực của các số phức để có thành phần thực của tổng, và cộng các thành phần ảo của các số phức để có thành phần ảo của tổng:

![](images/p051_1.png)

Khi trừ các số phức ở dạng chữ nhật, chỉ cần lấy thành phần thực của số phức thứ nhất trừ đi thành phần thực của số phức thứ hai để có thành phần thực của hiệu, và lấy thành phần ảo của số phức thứ nhất trừ đi thành phần ảo của số phức thứ hai để có thành phần ảo của hiệu:

![](images/p051_2.png)

Với phép nhân và phép chia tính tay, dạng cực là ký hiệu được ưa dùng. Khi nhân các số phức ở dạng cực, chỉ cần *nhân* các độ lớn dạng cực của các số phức để có độ lớn dạng cực của tích, và *cộng* các góc của các số phức để có góc của tích:

![](images/p052_1.png)

Phép chia số phức dạng cực (polar-form) cũng dễ: chỉ cần chia độ lớn dạng cực của số phức thứ nhất cho độ lớn dạng cực của số phức thứ hai để có độ lớn dạng cực của thương, và lấy góc của số phức thứ nhất trừ đi góc của số phức thứ hai để có góc của thương:

![](images/p052_2.png)

Để lấy nghịch đảo, hay “đảo” (1/x) một số phức, chỉ cần lấy giá trị vô hướng 1 chia cho số đó (ở dạng cực), giá trị 1 này chẳng qua là một số phức không có thành phần ảo (góc = 0):

![](images/p052_3.png)

Đây là những phép toán cơ bản bạn cần biết để thao tác với số phức khi phân tích mạch AC. Tuy nhiên, các phép toán với số phức hoàn toàn không chỉ giới hạn ở cộng, trừ, nhân, chia và nghịch đảo. Hầu như mọi phép toán số học làm được với số vô hướng đều làm được với số phức, kể cả luỹ thừa, khai căn, giải hệ phương trình với hệ số phức, và cả các hàm lượng giác (dù điều này đòi hỏi một góc nhìn hoàn toàn mới trong lượng giác gọi là *hyperbolic functions* (hàm hyperbolic), nằm ngoài phạm vi thảo luận này). Hãy chắc rằng bạn quen với các phép toán số học cơ bản gồm cộng, trừ, nhân, chia và nghịch đảo, và bạn sẽ ít gặp khó khăn khi phân tích mạch AC.

- **ÔN TẬP:**
- Để cộng các số phức ở dạng chữ nhật, cộng các thành phần thực và cộng các thành phần ảo. Phép trừ cũng tương tự.
- Để nhân các số phức ở dạng cực, nhân các độ lớn và cộng các góc. Để chia, chia các độ lớn và lấy góc này trừ góc kia.

## 2.7 Thêm về ”cực tính” AC

Số phức hữu ích cho phân tích mạch AC vì chúng cung cấp một phương pháp thuận tiện để ký hiệu độ lệch pha giữa các đại lượng AC như điện áp và dòng điện. Tuy nhiên, với hầu hết mọi người, sự tương đương giữa các vector trừu tượng và các đại lượng thực trong mạch không dễ nắm bắt. Trước đây trong chương này, ta đã thấy các nguồn điện áp AC được cho giá trị điện áp ở dạng phức (độ lớn *và* góc pha), cùng với các ký hiệu cực tính. Vì dòng điện xoay chiều không có “cực tính” cố định như dòng điện một chiều, những ký hiệu cực tính này và mối quan hệ của chúng với góc pha thường gây khó hiểu. Mục này được viết nhằm làm rõ một số vấn đề đó.

Điện áp vốn là một đại lượng *tương đối*. Khi đo một điện áp, ta có lựa chọn về cách nối voltmeter hay thiết bị đo điện áp (voltage-measuring) khác với nguồn điện áp, vì có hai điểm mà giữa chúng điện áp tồn tại, và hai dây đo trên thiết bị để nối vào. Trong mạch DC, ta ký hiệu rõ ràng cực tính của các nguồn điện áp và sụt áp, dùng các ký hiệu “+” và “-”, và dùng dây đo meter có mã màu (color-coded) (đỏ và đen). Nếu một voltmeter số chỉ điện áp DC âm, ta biết rằng các dây đo của nó đang được nối “ngược” với điện áp (dây đỏ nối vào “-” và dây đen nối vào “+”).

Pin có cực tính được chỉ định bằng chính ký hiệu của nó: phía vạch ngắn (short-line) của pin luôn là phía âm (-) và phía vạch dài (long-line) luôn là phía dương (+): (Hình 2.25)

![](images/p053_1.png)

Hình 2.25: Cực tính pin theo quy ước.

Dù về mặt toán học, biểu diễn điện áp của pin bằng một con số âm với các ký hiệu cực tính đảo ngược là đúng, cách làm đó rõ ràng là trái quy ước: (Hình 2.26)

![](images/p053_2.png)

Hình 2.26: Cách ghi cực tính rõ ràng là trái quy ước.

Diễn giải kiểu ký hiệu như vậy có thể dễ hơn nếu coi các ký hiệu cực tính “+” và “-” là điểm mốc cho các dây đo của voltmeter, “+” nghĩa là “đỏ” và “-” nghĩa là “đen.” Một voltmeter nối với pin ở trên, dây đỏ vào cực dưới và dây đen vào cực trên, quả thật sẽ chỉ một điện áp âm (-6 volt). Thực ra, kiểu ký hiệu và diễn giải này không lạ như bạn nghĩ: nó thường gặp trong các bài toán phân tích mạng DC, khi các ký hiệu cực tính “+” và “-” ban đầu được vẽ theo phỏng đoán có cơ sở, rồi sau đó được diễn giải là đúng hay “ngược” tuỳ theo dấu toán học của con số tính ra.

Tuy nhiên, trong mạch AC, ta không làm việc với các đại lượng điện áp “âm”. Thay vào đó, ta mô tả mức độ một điện áp trợ giúp hay chống lại điện áp khác bằng *pha*: độ lệch thời gian (time-shift) giữa hai dạng sóng. Ta không bao giờ mô tả một điện áp AC là mang dấu âm, vì ký hiệu dạng cực cho phép vector chỉ theo hướng ngược lại. Nếu một điện áp AC chống lại trực tiếp một điện áp AC khác, ta chỉ đơn giản nói rằng điện áp này lệch pha 180<sup>o</sup> so với điện áp kia.

Dù vậy, điện áp vẫn là tương đối giữa hai điểm, và ta có lựa chọn về cách nối một thiết bị đo điện áp (voltage-measuring) giữa hai điểm đó. Dấu toán học của số đọc trên voltmeter DC chỉ có ý nghĩa trong bối cảnh cách nối dây đo của nó: dây đỏ đang chạm vào cực nào, và dây đen đang chạm vào cực nào. Tương tự, góc pha của một điện áp AC chỉ có ý nghĩa trong bối cảnh biết điểm nào trong hai điểm được coi là điểm “mốc”. Vì thực tế này, các ký hiệu cực tính “+” và “-” thường được đặt cạnh các cực của một điện áp AC trong sơ đồ mạch để cho góc pha đã nêu một hệ quy chiếu.

Hãy ôn lại các nguyên lý này với vài hình minh hoạ. Trước hết là nguyên lý liên hệ cách nối dây đo với dấu toán học của số chỉ trên voltmeter DC: (Hình 2.27)

Dấu toán học trên màn hình của voltmeter DC số chỉ có ý nghĩa trong bối cảnh cách nối dây đo của nó. Hãy xét việc dùng voltmeter DC để xác định hai nguồn điện áp DC có trợ giúp hay chống lại nhau hay không, giả sử cả hai nguồn đều không ghi cực tính. Dùng voltmeter đo trên nguồn thứ nhất: (Hình 2.28)

Số đo đầu tiên +24 trên nguồn điện áp bên trái (left-hand) cho ta biết dây đen của meter quả thật đang chạm vào phía âm của nguồn điện áp #1, và dây đỏ của meter quả thật đang chạm vào phía dương. Như vậy, ta biết nguồn #1 là một pin đặt theo chiều này: (Hình 2.29)

Đo nguồn điện áp chưa biết còn lại: (Hình 2.30) Tuy nhiên, số đọc voltmeter thứ hai này là 17 volt *âm* (-), cho ta biết rằng dây đo đen thực ra đang chạm vào phía dương của nguồn điện áp #2, còn dây đo đỏ thực ra đang chạm vào phía âm. Như vậy, ta biết nguồn #2 là một pin đặt theo chiều *ngược lại*: (Hình 2.31)

Bất kỳ người học nào có kinh nghiệm về điện DC đều thấy rõ rằng hai pin này đang chống lại nhau. Theo định nghĩa, các điện áp ngược chiều *trừ* đi nhau, nên ta lấy 24 volt trừ 17 volt để có điện áp tổng trên cả hai: 7 volt.

Tuy nhiên, ta cũng có thể vẽ hai nguồn thành những hộp không đặc điểm gì, ghi đúng các con số điện áp mà voltmeter đo được, với các ký hiệu cực tính chỉ vị trí đặt dây đo của voltmeter: (Hình 2.32)

Theo sơ đồ này, các ký hiệu cực tính (chỉ vị trí đặt dây đo của meter) cho thấy các nguồn đang *trợ giúp* nhau. Theo định nghĩa, các nguồn điện áp trợ giúp nhau *cộng* với nhau để tạo thành điện áp tổng, nên ta cộng 24 volt với -17 volt để có 7 volt: vẫn là câu trả lời

![](images/p055_1.png)

Hình 2.27: Màu dây đo cung cấp hệ quy chiếu để diễn giải dấu (+ hoặc -) của số chỉ trên meter.

![](images/p055_2.png)

Hình 2.28: Số đọc (+) cho biết dây đen là (-), dây đỏ là (+).

![](images/p056_1.png)

Hình 2.29: Nguồn 24V có cực tính từ (-) tới (+).

![](images/p056_2.png)

Hình 2.30: Số đọc (-) cho biết dây đen là (+), dây đỏ là (-).

![](images/p056_3.png)

Hình 2.31: Nguồn 17V có cực tính từ (+) tới (-)

![](images/p056_4.png)

Hình 2.32: Các số đọc voltmeter như đọc được trên meter.

đúng. Nếu ta để các ký hiệu cực tính dẫn dắt quyết định cộng hay trừ các con số điện áp – dù các ký hiệu cực tính đó biểu diễn cực tính *thực* hay chỉ là hướng đặt dây đo của meter – và đưa cả dấu toán học của các con số điện áp đó vào phép tính, kết quả sẽ luôn đúng. Một lần nữa, các ký hiệu cực tính đóng vai trò *hệ quy chiếu* để đặt dấu toán học của các con số điện áp vào đúng bối cảnh.

Điều tương tự cũng đúng với điện áp AC, chỉ khác là *góc pha* thay cho *dấu* toán học. Để liên hệ nhiều điện áp AC ở các góc pha khác nhau với nhau, ta cần các ký hiệu cực tính để cung cấp hệ quy chiếu cho góc pha của các điện áp đó. (Hình 2.33)

Lấy ví dụ mạch sau:

![](images/p057_1.png)

Hình 2.33: Góc pha thay cho dấu ±.

Các ký hiệu cực tính cho thấy hai nguồn điện áp này trợ giúp nhau, nên để xác định điện áp tổng trên resistor, ta phải *cộng* các con số điện áp 10 V ∠0<sup>o</sup> và 6 V ∠45<sup>o</sup> với nhau để có 14.861 V ∠16.59<sup>o</sup>. Tuy nhiên, hoàn toàn có thể biểu diễn nguồn 6 volt là 6 V ∠225<sup>o</sup>, với bộ ký hiệu cực tính đảo ngược, và vẫn đi tới cùng điện áp tổng: (Hình 2.34)

![](images/p057_2.png)

Hình 2.34: Đảo dây đo voltmeter trên nguồn 6V làm góc pha thay đổi 180<sup>o</sup>.

6 V ∠45<sup>o</sup> với cực âm bên trái và cực dương bên phải hoàn toàn giống với 6 V ∠225<sup>o</sup> với cực dương bên trái và cực âm bên phải: việc đảo ký hiệu cực tính bù trừ hoàn hảo cho việc cộng thêm 180<sup>o</sup> vào góc pha được ghi: (Hình 2.35)

Không giống các nguồn điện áp DC, vốn có ký hiệu tự xác định cực tính bằng các vạch ngắn và dài, ký hiệu điện áp AC không có sẵn ký hiệu cực tính. Do đó, mọi ký hiệu cực tính phải được thêm vào sơ đồ như các ký hiệu bổ sung, và không có một cách “đúng” duy nhất nào để đặt chúng. Tuy nhiên, chúng phải tương ứng với góc pha đã cho để biểu diễn đúng quan hệ pha thực của điện áp đó với các điện áp khác trong mạch.

![](images/p058_1.png)

Hình 2.35: Đảo cực tính cộng thêm 180<sup>o</sup> vào góc pha

- **ÔN TẬP:**
- Các ký hiệu cực tính đôi khi được ghi cho điện áp AC trong sơ đồ mạch để cung cấp hệ quy chiếu cho góc pha của chúng.

## 2.8 Vài ví dụ với mạch AC

Hãy nối ba nguồn điện áp AC nối tiếp nhau và dùng số phức để xác định điện áp cộng dồn. Mọi quy tắc và định luật học được khi nghiên cứu mạch DC cũng áp dụng cho mạch AC (Định luật Ohm, Định luật Kirchhoff, các phương pháp phân tích mạng), trừ các phép tính power (Định luật Joule). Điều kiện duy nhất là mọi biến *phải* được biểu diễn ở dạng phức, xét cả pha lẫn độ lớn, và mọi điện áp và dòng điện phải cùng tần số (để quan hệ pha của chúng giữ không đổi). (Hình 2.36)

![](images/p058_2.png)

Hình 2.36: KVL cho phép cộng các điện áp phức.

Các ký hiệu cực tính của cả ba nguồn điện áp được đặt theo cách sao cho các điện áp đã nêu của chúng cộng lại thành điện áp tổng trên resistor load. Hãy để ý rằng dù độ lớn và góc pha được cho cho mỗi nguồn điện áp AC, không có giá trị tần số nào được nêu. Trong trường hợp này, ta giả định mọi tần số đều bằng nhau, nhờ đó thoả điều kiện để áp dụng quy tắc DC cho mạch AC (mọi con số cho ở dạng phức, tất cả cùng tần số). Phương trình để tìm điện áp tổng được lập như sau:

![](images/p059_1.png)

Về mặt hình học, các vector cộng lại như trong Hình 2.37.

![](images/p059_2.png)

Hình 2.37: Cộng các vector điện áp bằng hình vẽ.

Tổng của các vector này sẽ là một vector kết quả bắt đầu tại điểm gốc của vector 22 volt (chấm ở góc trên bên trái (upper-left) sơ đồ) và kết thúc tại điểm cuối của vector 15 volt (đầu mũi tên ở giữa bên phải (middle-right) sơ đồ): (Hình 2.38)

![](images/p059_3.png)

Hình 2.38: Vector kết quả tương đương tổng vector của ba điện áp ban đầu.

Để xác định độ lớn và góc của vector kết quả mà không phải dựa vào hình vẽ, ta có thể chuyển từng số phức dạng cực (polar-form) này sang dạng chữ nhật rồi cộng lại. Hãy nhớ rằng ta *cộng* các con số này với nhau vì các ký hiệu cực tính của ba nguồn điện áp được đặt theo kiểu cộng dồn:

![](images/p060_1.png)

Ở dạng cực, kết quả này bằng 36.8052 volt ∠-20.5018<sup>o</sup>. Điều này nghĩa là trong thực tế, điện áp đo trên ba nguồn điện áp này sẽ là 36.8052 volt, trễ pha 20.5018<sup>o</sup> so với nguồn 15 volt (mốc pha 0<sup>o</sup>). Một voltmeter nối giữa các điểm này trong mạch thực sẽ chỉ chỉ thị độ lớn dạng cực của điện áp (36.8052 volt), chứ không chỉ góc. Có thể dùng oscilloscope để hiển thị hai dạng sóng điện áp và nhờ đó đo được độ lệch pha, nhưng voltmeter thì không. Nguyên lý tương tự cũng đúng với ammeter AC: chúng chỉ thị độ lớn dạng cực của dòng điện, không chỉ góc pha.

Điều này cực kỳ quan trọng khi liên hệ các con số điện áp và dòng điện tính toán được với mạch thực. Dù ký hiệu dạng chữ nhật thuận tiện cho phép cộng và phép trừ, và quả thật là bước cuối cùng trong bài toán mẫu ở đây, nó không mấy áp dụng được cho đo đạc thực tế. Các con số dạng chữ nhật phải được chuyển sang dạng cực (cụ thể là *độ lớn* dạng cực) trước khi có thể liên hệ chúng với số đo thực trong mạch.

Ta có thể dùng SPICE để kiểm tra độ chính xác của kết quả. Trong mạch thử này, giá trị resistor 10 kΩ là khá tuỳ ý. Nó có mặt để SPICE không báo lỗi hở mạch (open-circuit) và huỷ phân tích. Ngoài ra, việc chọn tần số cho mô phỏng (60 Hz) cũng khá tuỳ ý, vì resistor đáp ứng như nhau với mọi tần số của điện áp và dòng điện AC. Có những linh kiện khác (đáng chú ý là capacitor và inductor) không đáp ứng như nhau với các tần số khác nhau, nhưng đó là chuyện khác! (Hình 2.39)

```
ac voltage addition
v1 1 0 ac 15 0 sin
v2 2 1 ac 12 35 sin
v3 3 2 ac 22 -64 sin
r1 3 0 10k
.ac lin 1 60 60            I’m using a frequency of 60 Hz
.print ac v(3,0) vp(3,0)   as a default value
.end

freq          v(3)        vp(3)
6.000E+01     3.681E+01  -2.050E+01
```

Quả nhiên, ta có điện áp tổng 36.81 volt ∠-20.5<sup>o</sup> (so với nguồn 15 volt, nguồn có góc pha được quy ước tuỳ ý là không độ để làm dạng sóng

![](images/p061_1.png)

Hình 2.39: Sơ đồ mạch Spice.

“mốc”).

Thoạt nhìn, điều này trái với trực giác (counter-intuitive). Làm sao có thể có điện áp tổng chỉ hơn 36 volt một chút với các nguồn 15 volt, 12 volt và 22 volt nối nối tiếp? Với DC, điều này là không thể, vì các con số điện áp sẽ hoặc cộng trực tiếp hoặc trừ trực tiếp, tuỳ theo cực tính. Nhưng với AC, “cực tính” (độ lệch pha) của ta có thể thay đổi ở bất cứ đâu giữa trợ giúp hoàn toàn (full-aiding) và chống lại hoàn toàn (full-opposing), và điều này cho phép những phép cộng nghịch lý như vậy.

Nếu ta lấy cùng mạch đó và đảo đầu nối của một nguồn thì sao? Đóng góp của nó vào điện áp tổng khi đó sẽ ngược với trước: (Hình 2.40)

![](images/p061_2.png)

Hình 2.40: Cực tính của E<sub>2</sub> (12V) bị đảo.

Hãy để ý rằng góc pha của nguồn 12 volt vẫn được ghi là 35<sup>o</sup>, dù các đầu dây đã bị đảo. Hãy nhớ rằng góc pha của bất kỳ sụt áp nào cũng được nêu theo cực tính đã ghi của nó. Dù góc vẫn được viết là 35<sup>o</sup>, vector sẽ được vẽ ngược 180<sup>o</sup> so với trước: (Hình 2.41)

Vector kết quả (tổng) phải bắt đầu tại điểm trên bên trái (upper-left) (gốc của vector 22 volt)

![](images/p062_1.png)

Hình 2.41: Hướng của E<sub>2</sub> bị đảo.

và kết thúc tại đầu mũi tên bên phải của vector 15 volt: (Hình 2.42)

![](images/p062_2.png)

Hình 2.42: Vector kết quả là tổng vector của các nguồn điện áp.

Việc đảo đầu nối trên nguồn 12 volt có thể được biểu diễn ở dạng cực theo hai cách khác nhau: cộng thêm 180<sup>o</sup> vào góc vector của nó (thành 12 volt ∠215<sup>o</sup>), hoặc đảo dấu độ lớn (thành -12 volt ∠35<sup>o</sup>). Cách nào thì chuyển sang dạng chữ nhật cũng cho cùng kết quả:

![](images/p063_1.png)

Vậy kết quả cộng các điện áp ở dạng chữ nhật là:

![](images/p063_2.png)

Ở dạng cực, kết quả này bằng 30.4964 V ∠-60.9368<sup>o</sup>. Một lần nữa, ta sẽ dùng SPICE để kiểm tra kết quả tính toán:

```
ac voltage addition
v1 1 0 ac 15 0 sin
v2 1 2 ac 12 35 sin    Note the reversal of node numbers 2 and 1
v3 3 2 ac 22 -64 sin   to simulate the swapping of connections
r1 3 0 10k
.ac lin 1 60 60
.print ac v(3,0) vp(3,0)
.end

freq          v(3)        vp(3)
6.000E+01     3.050E+01  -6.094E+01
```

- **ÔN TẬP:**
- Mọi định luật và quy tắc của mạch DC đều áp dụng cho mạch AC, trừ các phép tính power (Định luật Joule), miễn là mọi giá trị được biểu diễn và xử lý ở dạng phức, và mọi điện áp và dòng điện cùng một tần số.
- Khi đảo hướng của một vector (tương đương với đảo cực tính của một nguồn điện áp AC so với các nguồn điện áp khác), có thể biểu diễn nó theo một trong hai cách khác nhau: cộng thêm 180<sup>o</sup> vào góc, hoặc đảo dấu độ lớn.
- Số đo của meter trong mạch AC tương ứng với *độ lớn dạng cực* của các giá trị tính toán. Các biểu thức dạng chữ nhật của đại lượng phức trong mạch AC không có tương đương thực nghiệm trực tiếp nào, dù chúng thuận tiện cho việc thực hiện phép cộng và phép trừ, như Định luật Kirchhoff về Điện áp và Dòng điện đòi hỏi.

## 2.9 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): Định dạng tài liệu HTML, nhờ đó có ấn bản thứ hai đẹp hơn nhiều (better-looking).
