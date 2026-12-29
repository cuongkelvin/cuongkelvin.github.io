# Chương 7: MẠCH TÍCH HỢP DIGITAL (DIGITAL INTEGRATED CIRCUITS)

## 7.1 Giới thiệu

Mạch *digital* là các mạch xử lý tín hiệu bị giới hạn ở các cực trị không và một mức đầy đủ nào đó. Điều này tương phản với mạch *analog*, trong đó tín hiệu được tự do biến đổi liên tục giữa các giới hạn do điện áp nguồn và điện trở của mạch đặt ra. Các mạch này được dùng trong các phép toán logic ”đúng/sai” và tính toán digital.

Các mạch trong chương này dùng các linh kiện *IC*, hay *mạch tích hợp* (integrated circuit). Những linh kiện như vậy thực ra là các mạng linh kiện nối với nhau được chế tạo trên một tấm vật liệu bán dẫn duy nhất. Các mạch tích hợp cung cấp vô số chức năng được thiết kế sẵn (pre-engineered) có giá rất thấp, mang lại lợi ích cho học viên, người chơi điện tử và cả nhà thiết kế mạch chuyên nghiệp. Hầu hết mạch tích hợp cung cấp cùng chức năng như các mạch bán dẫn ”rời” với độ tin cậy cao hơn và chỉ bằng một phần nhỏ chi phí.

Các mạch trong chương này chủ yếu sẽ dùng công nghệ *CMOS*, vì hình thức thiết kế IC này cho phép dải điện áp nguồn rộng trong khi nói chung vẫn duy trì mức tiêu thụ công suất thấp. Dù mạch CMOS dễ bị hư hỏng do tĩnh điện (điện áp cao sẽ đâm thủng các lớp cách điện trong transistor MOSFET), các IC CMOS hiện đại chịu phóng tĩnh điện tốt hơn nhiều so với các IC CMOS ngày trước, giảm nguy cơ hỏng chip do thao tác sai. Thao tác đúng cách với CMOS bao gồm việc dùng xốp chống tĩnh điện (anti-static) để cất giữ và vận chuyển IC, và các biện pháp ngăn điện tích tĩnh tích tụ trên cơ thể bạn (dùng vòng đeo tay nối đất, hoặc thường xuyên chạm vào một vật đã nối đất).

Các mạch dùng công nghệ *TTL* cần điện áp nguồn ổn định 5 volt, và sẽ không chịu được bất kỳ sai lệch đáng kể nào so với mức điện áp này. Mọi mạch TTL trong chương này sẽ được ghi chú rõ như vậy, và bạn sẽ được mong đợi là nhận ra yêu cầu nguồn đặc biệt của nó.

Khi lắp mạch digital dùng các ”chip” mạch tích hợp, rất nên dùng breadboard có các đường ”rail” nguồn chạy dọc theo chiều dài. Đây là các dãy lỗ trên breadboard chung về điện suốt toàn bộ chiều dài của bo. Nối một dãy vào cực dương của pin, và dãy kia vào cực âm, và nguồn DC sẽ có sẵn cho bất kỳ khu vực nào của breadboard qua kết nối bằng các dây jumper ngắn:

![](images/p340_1.png)

Với rất nhiều mạch tích hợp loại này có các cực ”reset,” ”enable,” và ”disable” cần được duy trì ở trạng thái ”cao” hoặc ”thấp”, chưa kể các cực nguồn V<sub>DD</sub> (hoặc V<sub>CC</sub> ) và đất cần nối với nguồn, việc có sẵn cả hai cực của nguồn để nối tại bất kỳ điểm nào dọc theo chiều dài bo là rất hữu ích.

Hầu hết breadboard mà tôi từng thấy đều có các lỗ ”rail” nguồn này, nhưng một số thì không. Cho đến thời điểm này, tôi đã minh họa các mạch dùng breadboard không có tính năng này, chỉ để cho thấy nó không hoàn toàn cần thiết. Tuy nhiên, mạch digital dường như cần nhiều kết nối tới nguồn hơn các loại mạch breadboard khác, khiến tính năng này không chỉ là một sự tiện lợi.

## 7.2 Chức năng cơ bản của cổng

**LINH KIỆN VÀ VẬT LIỆU**

- 4011 gồm bốn cổng NAND (quad) (Radio Shack catalog # 276-2411)
- Công tắc DIP tám vị trí (Eight-position) (Radio Shack catalog # 275-1301)
- LED bargraph mười đoạn (Ten-segment) (Radio Shack catalog # 276-081)
- Một pin 6 volt
- Hai resistor 10 kΩ
- Ba resistor 470 Ω

**Cẩn thận!** IC 4011 là CMOS, và do đó nhạy với tĩnh điện!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 3: ”Cổng logic (Logic Gates)”

**MỤC TIÊU HỌC TẬP**

- Mục đích của resistor ”kéo xuống” (”pulldown”)
- Cách xác định bảng chân lý của một cổng bằng thực nghiệm
- Cách nối các cổng logic với nhau
- Cách tạo ra các hàm logic khác nhau bằng cổng NAND

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p341_1.png)

**HÌNH MINH HỌA**

![](images/p342_1.png)

**HƯỚNG DẪN**

Để bắt đầu, hãy nối một cổng NAND với hai công tắc vào và một LED, như hình. Thoạt đầu, việc dùng công tắc 8 vị trí (8-position) và LED bargraph 10 đoạn (10-segment) có vẻ thừa, vì chỉ cần hai công tắc và một LED để cho thấy hoạt động của một cổng NAND. Tuy nhiên, sự có mặt của các công tắc và LED thừa đó giúp mở rộng mạch rất thuận tiện, và giúp cách bố trí mạch vừa gọn gàng vừa nhỏ gọn.

Rất nên có sẵn datasheet của chip 4011 khi bạn lắp mạch. Đừng chỉ làm theo hình minh họa ở trên! Điều quan trọng là bạn phát triển kỹ năng đọc datasheet, nhất là các sơ đồ ”chân” (”pinout”), khi nối các chân IC với các phần tử mạch khác. Sơ đồ kết nối của datasheet là một thông tin thiết yếu cần có. Dưới đây là bản vẽ lại của tôi về những gì mọi datasheet 4011 đều có:

![](images/p342_2.png)

Trong hình minh họa breadboard, tôi vẽ mạch được lắp dùng cổng NAND ở góc dưới bên trái (lower-left): chân số 1 và 2 là các đầu vào, và chân số 3 là đầu ra. Chân số 14 và 7 dẫn nguồn DC tới cả bốn mạch cổng bên trong chip IC, ”V<sub>DD</sub>” biểu thị phía dương của nguồn (+V), và ”Gnd” biểu thị phía âm của nguồn (-V), hay đất. Đôi khi cực nguồn âm sẽ được ghi là ”V<sub>SS</sub> ” thay vì ”Gnd” trên datasheet, nhưng nó có cùng ý nghĩa.

Mạch logic digital không dùng nguồn chia đôi như op-amps. Tuy nhiên, giống như các mạch op-amp, đất vẫn là điểm tham chiếu ngầm định cho mọi phép đo điện áp. Nếu tôi nói về một tín hiệu ”cao” có mặt trên một chân nào đó của chip, tôi muốn nói có toàn bộ điện áp giữa chân đó và phía âm của nguồn (đất).

Để ý cách mọi đầu vào của các cổng không dùng bên trong chip 4011 được nối vào V<sub>DD</sub> hoặc đất. Đây không phải là sai sót, mà là một hành động thiết kế có chủ ý. Vì 4011 là một mạch tích hợp CMOS, và các đầu vào mạch CMOS bị để không nối (*thả nổi*) có thể nhận bất kỳ mức điện áp nào chỉ do bắt được điện tích tĩnh điện từ một vật ở gần, để thả nổi các đầu vào có nghĩa là những cổng không dùng đó có thể nhận bất kỳ tổ hợp ngẫu nhiên nào của tín hiệu ”cao” và ”thấp”.

Tại sao điều này không mong muốn, nếu ta không dùng những cổng đó? Ai quan tâm chúng nhận tín hiệu gì, nếu ta không làm gì với đầu ra của chúng? Vấn đề là, nếu các tín hiệu điện áp tĩnh điện xuất hiện tại đầu vào cổng không hoàn toàn ”cao” hay hoàn toàn ”thấp”, các transistor bên trong cổng có thể bắt đầu bật theo cách tiêu thụ dòng điện quá mức. Tệ nhất, điều này có thể dẫn đến hư hỏng chip. Tốt nhất thì nó cũng có nghĩa là tiêu thụ công suất quá mức. Việc ta chọn nối các đầu vào cổng không dùng này lên ”cao” (V<sub>DD</sub>) hay xuống ”thấp” (đất) không quan trọng mấy, miễn là ta nối chúng vào một trong hai chỗ đó. Trong hình minh họa breadboard, tôi vẽ mọi đầu vào phía trên nối vào V<sub>DD</sub>, và mọi đầu vào phía dưới (của các cổng không dùng) nối xuống đất. Việc này được làm chỉ vì các lỗ rail nguồn đó gần hơn và không cần dây jumper dài!

Xin lưu ý rằng không *đầu ra* nào của các cổng không dùng được nối vào V<sub>DD</sub> hay đất, và có lý do chính đáng! Nếu tôi làm vậy, tôi có thể đang ép một cổng nhận trạng thái ra ngược với trạng thái nó đang cố đạt, đó là một cách nói phức tạp rằng tôi sẽ tạo ra một ngắn mạch (short-circuit). Hãy hình dung một cổng lẽ ra phải cho ra mức logic ”cao” (với cổng NAND, điều này đúng nếu bất kỳ đầu vào nào của nó ”thấp”). Nếu cực ra của một cổng như vậy được nối trực tiếp xuống đất, nó không bao giờ có thể đạt trạng thái ”cao” (vì bị làm chung về điện với đất qua kết nối dây jumper). Thay vào đó, transistor ra phía trên (kênh P (P-channel)) của nó sẽ bật lên vô ích, cấp dòng điện tối đa cho một tải không tồn tại. Điều này rất có thể làm hỏng cổng! Cực ra của cổng, do bản chất của chúng, tự tạo ra mức logic của riêng mình và không bao giờ ”thả nổi” theo cách mà đầu vào cổng CMOS bị.

Hai resistor 10 kΩ được đặt vào mạch để tránh tình trạng đầu vào thả nổi ở cổng đang dùng. Khi công tắc đóng, đầu vào tương ứng sẽ được nối trực tiếp vào V<sub>DD</sub> và do đó ở mức ”cao.” Khi công tắc mở, resistor ”*kéo xuống*” (”pulldown”) 10 kΩ cung cấp một kết nối điện trở xuống đất, bảo đảm trạng thái ”thấp” chắc chắn tại cực vào của cổng. Như vậy, đầu vào sẽ không bị ảnh hưởng bởi các điện áp tĩnh điện ký sinh.

Với cổng NAND được nối vào hai công tắc và một LED như hình, bạn đã sẵn sàng lập một ”bảng chân lý” cho cổng NAND. Ngay cả khi bạn đã biết bảng chân lý của cổng NAND trông thế nào, đây vẫn là một bài tập thực nghiệm tốt: khám phá các nguyên lý hành vi của một mạch bằng quy nạp. Hãy vẽ một bảng chân lý lên một tờ giấy như thế này:

![](images/p344_1.png)

Các cột ”A” và ”B” lần lượt biểu thị hai công tắc vào. Khi công tắc bật, trạng thái của nó là ”cao” hay 1. Khi công tắc tắt, trạng thái của nó là ”thấp,” hay 0, nhờ resistor kéo xuống (pulldown) của nó bảo đảm. Tất nhiên, đầu ra của cổng được biểu thị bằng LED: sáng (1) hay không sáng (0). Sau khi đặt các công tắc ở mọi tổ hợp trạng thái có thể và ghi lại trạng thái của LED, hãy so sánh bảng chân lý thu được với bảng chân lý lẽ ra phải có của cổng NAND.

Như bạn có thể hình dung, mạch breadboard này không chỉ giới hạn ở việc thử cổng NAND. Bất kỳ loại cổng nào cũng có thể được thử với hai công tắc, hai resistor kéo xuống (pulldown), và một LED để chỉ thị trạng thái ra. Chỉ cần nhớ kiểm tra lại (double-check) sơ đồ ”pinout” của chip trước khi thay nó từng chân (pin-for-pin) vào chỗ của 4011. Không phải mọi chip cổng ”quad” (bốn cổng) đều có cùng cách gán chân!

Một cải tiến bạn có thể muốn thực hiện cho mạch này là gán một vài LED để chỉ thị trạng thái vào, bên cạnh LED được gán để chỉ thị đầu ra. Điều này làm cho hoạt động thú vị hơn một chút khi quan sát, và có thêm lợi ích là cho biết nếu một công tắc không đóng (hoặc không mở) bằng cách hiển thị tín hiệu vào *thực* tới cổng, thay vì buộc bạn phải suy ra trạng thái vào từ vị trí công tắc:

![](images/p344_2.png)

## 7.3 Mạch chốt S-R (S-R latch) dùng cổng NOR

**LINH KIỆN VÀ VẬT LIỆU**

- 4001 gồm bốn cổng NOR (quad) (Radio Shack catalog # 276-2401)
- Công tắc DIP tám vị trí (Eight-position) (Radio Shack catalog # 275-1301)
- LED bargraph mười đoạn (Ten-segment) (Radio Shack catalog # 276-081)
- Một pin 6 volt
- Hai resistor 10 kΩ
- Hai resistor 470 Ω
- Hai resistor 100 Ω

**Cẩn thận!** IC 4001 là CMOS, và do đó nhạy với tĩnh điện!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 3: ”Cổng logic (Logic Gates)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Ảnh hưởng của hồi tiếp dương trong một mạch digital
- Trạng thái ”không hợp lệ” của một mạch chốt có nghĩa là gì
- *Điều kiện tranh đua* (race condition) trong một mạch digital là gì
- Tầm quan trọng của các mức điện áp tín hiệu CMOS ”cao” hợp lệ

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p345_1.png)

**HÌNH MINH HỌA**

![](images/p346_1.png)

**HƯỚNG DẪN**

Mạch tích hợp 4001 là một chip CMOS bốn cổng NOR, có cách gán chân vào, ra, và nguồn giống hệt chip bốn cổng NAND 4011. Sơ đồ ”pinout” (sơ đồ chân), hay sơ đồ ”kết nối”, của nó như sau:

![](images/p346_2.png)

Khi hai cổng NOR được nối chéo (cross-connected) như trong sơ đồ nguyên lý, sẽ có hồi tiếp dương từ đầu ra về đầu vào. Tức là, tín hiệu ra có xu hướng duy trì cổng ở trạng thái ra cuối cùng của nó. Cũng như trong mạch op-amp, hồi tiếp dương tạo ra *trễ* (hysteresis). Xu hướng giữ ở trạng thái ra cuối cùng này cho mạch một dạng ”bộ nhớ”. Thực ra, có những công nghệ bộ nhớ máy tính bán dẫn (solid-state) dựa trên mạch như thế này!

Nếu ta chỉ định công tắc bên trái là đầu vào ”Set” và công tắc bên phải là ”Reset”, LED bên trái sẽ là đầu ra ”Q” và LED bên phải là đầu ra ”Q-not”. Khi đầu vào Set ”cao” (công tắc bật) và đầu vào Reset ”thấp”, Q sẽ lên ”cao” và Q-not sẽ xuống ”thấp”. Đây được gọi là trạng thái *set* của mạch. Đặt đầu vào Reset ”cao” và đầu vào Set ”thấp” sẽ đảo trạng thái ra của mạch chốt: Q ”thấp” và Q-not ”cao”. Đây được gọi là trạng thái *reset* của mạch. Nếu cả hai đầu vào được đặt ở trạng thái ”thấp”, các đầu ra Q và Q-not của mạch sẽ giữ ở trạng thái cuối cùng, ”nhớ” các thiết lập trước đó. Đây được gọi là trạng thái *chốt* (latched) của mạch.

Vì các đầu ra được chỉ định là ”Q” và ”Q-not”, điều đó ngụ ý rằng trạng thái của chúng sẽ luôn bổ sung cho nhau (ngược nhau). Vì vậy, nếu có điều gì đó xảy ra buộc cả hai đầu ra về *cùng* một trạng thái, ta sẽ có xu hướng gọi chế độ đó của mạch là ”không hợp lệ”. Đây chính xác là điều sẽ xảy ra nếu ta đặt cả hai đầu vào Set và Reset ”cao:” cả hai đầu ra Q và Q-not sẽ bị buộc về cùng trạng thái logic ”thấp”. Đây được gọi là trạng thái *không hợp lệ* (invalid) hay *bất hợp lệ* (illegal) của mạch, không phải vì có gì đó sai, mà vì các đầu ra đã không đáp ứng kỳ vọng do nhãn của chúng thiết lập.

Vì trạng thái ”chốt” là một điều kiện có trễ, theo đó các trạng thái ra cuối cùng được ”nhớ”, người ta có thể thắc mắc điều gì sẽ xảy ra nếu mạch được cấp điện ở trạng thái này, khi *không có trạng thái trước nào để giữ*. Để thử nghiệm, hãy đặt cả hai công tắc ở vị trí tắt, khiến cả hai đầu vào Set và Reset ở mức thấp, rồi tháo một trong các dây pin khỏi breadboard. Sau đó, nhanh chóng chạm và rời dây pin đó khỏi điểm nối đúng của nó trên breadboard, ghi nhận trạng thái của hai LED khi mạch được cấp điện hết lần này đến lần khác:

![](images/p347_1.png)

Khi một mạch chốt như thế này được cấp điện vào trạng thái ”chốt”, các cổng tranh đua với nhau để giành quyền điều khiển. Với các đầu vào ”thấp”, cả hai cổng đều cố cho ra tín hiệu ”cao”. Nếu một trong hai cổng đạt trạng thái ra ”cao” trước cổng kia, trạng thái ”cao” đó sẽ được hồi tiếp về đầu vào của cổng kia để buộc đầu ra của nó xuống ”thấp”, và cổng nhanh hơn thắng cuộc đua.

Luôn luôn có một cổng thắng cuộc đua, do các biến động bên trong giữa các cổng trong chip, và/hoặc các điện trở và điện dung bên ngoài có tác dụng làm trễ cổng này nhiều hơn cổng kia. Điều này thường có nghĩa là mạch có xu hướng được cấp điện vào cùng một chế độ, hết lần này đến lần khác. Tuy nhiên, nếu bạn kiên trì với các chu kỳ cấp điện/ngắt điện, bạn sẽ thấy ít nhất vài lần mạch chốt được cấp điện và chốt ở trạng thái *ngược* với bình thường.

Điều kiện tranh đua nói chung không mong muốn trong bất kỳ loại hệ thống nào, vì chúng dẫn đến hoạt động không dự đoán được. Chúng có thể đặc biệt khó xác định vị trí, như thí nghiệm này cho thấy, vì tính không dự đoán được mà chúng tạo ra. Chẳng hạn, hãy hình dung một kịch bản trong đó một trong hai cổng NOR tác động đặc biệt chậm (slow-acting), do một khiếm khuyết trong chip. Khiếm khuyết này sẽ khiến cổng kia thắng cuộc đua cấp điện (power-up) mọi lần. Nói cách khác, mạch sẽ rất dễ dự đoán khi cấp điện (power-up) với cả hai đầu vào ”thấp”. Tuy nhiên, giả sử chip bất thường đó được thay bằng một chip có các cổng khớp nhau đồng đều hơn, hoặc bằng một chip mà cổng NOR *kia* luôn chậm hơn. Hành vi bình thường của mạch không được phép thay đổi khi một linh kiện được thay thế, nhưng nếu có điều kiện tranh đua, việc thay linh kiện rất có thể gây ra đúng điều đó.

Do xu hướng tranh đua cố hữu của mạch chốt S-R (S-R latch), không nên thiết kế mạch với kỳ vọng có một trạng thái cấp điện (power-up) nhất quán, mà nên dùng phương tiện bên ngoài để ”ép” cuộc đua sao cho cổng mong muốn luôn ”thắng”.

Một sửa đổi thú vị nên thử trong mạch này là thay một trong các resistor ”hạ áp” (”dropping”) 470 Ω của LED bằng một cái giá trị thấp hơn (lower-value), như 100 Ω. Tác dụng hiển nhiên của thay đổi này là LED sáng hơn, vì có nhiều dòng điện được cho đi qua hơn. Cũng sẽ có một tác dụng không mấy hiển nhiên (not-so-obvious), và chính tác dụng này có giá trị học tập lớn. Hãy thử thay một trong các resistor 470 Ω bằng một resistor 100 Ω, và vận hành các công tắc tín hiệu vào qua cả bốn tổ hợp thiết lập có thể, ghi nhận hành vi của mạch.

Bạn sẽ thấy mạch từ chối chốt ở một trong các trạng thái của nó (Set hoặc Reset), mà chỉ chốt ở trạng thái kia, khi cả hai công tắc vào đều đặt ”thấp” (chế độ ”chốt”). Tại sao vậy? Hãy lấy một voltmeter và đo điện áp ra của cổng có đầu ra ”cao” khi cả hai đầu vào ”thấp”. Ghi lại chỉ thị điện áp này, rồi đặt các công tắc vào sao cho trạng thái *kia* (Reset hoặc Set) bị ép, và đo điện áp ra của cổng kia khi đầu ra của nó ”cao”. Hãy ghi nhận sự khác biệt giữa hai mức điện áp ra của cổng, một cổng chịu tải là một LED với resistor 470 Ω, và cổng kia chịu tải là một LED với resistor 100 Ω. Cổng chịu tải ”nặng hơn” (resistor 100 Ω) sẽ có điện áp nhỏ hơn nhiều: nhỏ đến mức điện áp này hoàn toàn không được đầu vào của cổng NOR kia hiểu là tín hiệu ”cao” khi được hồi tiếp về! Mọi cổng logic đều có các dải điện áp tín hiệu vào ”cao” và ”thấp” cho phép, và nếu điện áp của một tín hiệu digital rơi ra ngoài dải cho phép này, nó có thể không được cổng nhận hiểu đúng. Trong một mạch chốt như thế này, vốn phụ thuộc vào một tín hiệu ”cao” chắc chắn được hồi tiếp từ đầu ra của cổng này về đầu vào của cổng kia, một tín hiệu ”yếu” sẽ không thể duy trì hồi tiếp dương cần thiết để giữ mạch chốt ở một trong các trạng thái của nó.

Đây là một lý do tôi ưa dùng voltmeter làm ”que đo” logic để xác định mức tín hiệu digital, thay vì một que đo logic thực sự có đèn ”cao” và ”thấp”. Que đo logic có thể không chỉ thị sự có mặt của một tín hiệu ”yếu”, trong khi voltmeter chắc chắn sẽ chỉ thị nhờ số đọc định lượng của nó. Loại vấn đề này, phổ biến trong các mạch trộn lẫn các ”họ” mạch tích hợp khác nhau (chẳng hạn TTL và CMOS), chỉ có thể tìm ra bằng thiết bị đo cung cấp số đo định lượng về mức tín hiệu.

## 7.4 Mạch chốt S-R có cho phép (S-R enabled latch) dùng cổng NAND

**LINH KIỆN VÀ VẬT LIỆU**

- 4011 gồm bốn cổng NAND (quad) (Radio Shack catalog # 276-2411)
- Công tắc DIP tám vị trí (Eight-position) (Radio Shack catalog # 275-1301)
- LED bargraph mười đoạn (Ten-segment) (Radio Shack catalog # 276-081)
- Một pin 6 volt
- Ba resistor 10 kΩ
- Hai resistor 470 Ω

**Cẩn thận!** IC 4011 là CMOS, và do đó nhạy với tĩnh điện!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 3: ”Cổng logic (Logic Gates)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Nguyên lý và chức năng của mạch chốt có cho phép

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p349_1.png)

**HÌNH MINH HỌA**

![](images/p350_1.png)

**HƯỚNG DẪN**

Mặc dù mạch này dùng cổng NAND thay vì cổng NOR, hành vi của nó giống hệt mạch chốt S-R (S-R latch) dùng cổng NOR (đầu vào Set ”cao” đẩy Q lên ”cao”, và đầu vào Reset ”cao” đẩy Q-not lên ”cao”), ngoại trừ có thêm một đầu vào thứ ba: Enable. Mục đích của đầu vào Enable là cho phép hoặc vô hiệu hóa ảnh hưởng của các đầu vào Set và Reset lên trạng thái ra của mạch. Khi đầu vào Enable ”cao”, mạch hoạt động y như mạch chốt S-R (S-R latch) dùng cổng NOR. Khi đầu vào Enable ”thấp”, các đầu vào Set và Reset bị vô hiệu hóa và hoàn toàn không ảnh hưởng gì đến các đầu ra, để mạch ở trạng thái chốt.

Loại mạch chốt này (còn gọi là *mạch chốt S-R có cổng* (gated S-R latch)), có thể được lắp từ hai cổng NOR và hai cổng AND, nhưng thiết kế dùng cổng NAND dễ lắp hơn vì nó dùng cả bốn cổng trong một mạch tích hợp duy nhất.

![](images/p350_2.png)

## 7.5 Flip-flop S-R (S-R flip-flop) dùng cổng NAND

**LINH KIỆN VÀ VẬT LIỆU**

- 4011 gồm bốn cổng NAND (quad) (Radio Shack catalog # 276-2411)
- 4001 gồm bốn cổng NOR (quad) (Radio Shack catalog # 276-2401)
- Công tắc DIP tám vị trí (Eight-position) (Radio Shack catalog # 275-1301)
- LED bargraph mười đoạn (Ten-segment) (Radio Shack catalog # 276-081)
- Một pin 6 volt
- Ba resistor 10 kΩ
- Hai resistor 470 Ω

**Cẩn thận!** IC 4011 là CMOS, và do đó nhạy với tĩnh điện!

Mặc dù danh sách linh kiện yêu cầu một khối LED mười đoạn (ten-segment), hình minh họa cho thấy thay vào đó dùng hai LED riêng lẻ. Điều này là do trên breadboard của tôi không đủ chỗ để gắn cụm công tắc, hai mạch tích hợp, và thanh bargraph. Nếu breadboard của bạn còn chỗ, cứ thoải mái dùng thanh bargraph như danh sách linh kiện yêu cầu, và như trong các mạch chốt trước.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 3: ”Cổng logic (Logic Gates)”<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”

**MỤC TIÊU HỌC TẬP**

- Khác biệt giữa mạch chốt có cổng và flip-flop
- Cách lắp một mạch ”phát hiện xung”
- Tìm hiểu ảnh hưởng của hiện tượng ”nảy” tiếp điểm công tắc lên các mạch digital

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p352_1.png)

**HÌNH MINH HỌA**

![](images/p352_2.png)

**HƯỚNG DẪN**

Khác biệt duy nhất giữa một mạch chốt *có cổng* (gated) (hay *có cho phép* (enabled)) và một flip-flop là flip-flop chỉ được cho phép tại *sườn* (edge) lên hoặc xuống của một tín hiệu ”clock”, thay vì trong toàn bộ thời gian của một tín hiệu cho phép ”cao”. Chuyển một mạch chốt có cho phép thành flip-flop chỉ đơn giản đòi hỏi thêm một mạch ”phát hiện xung” vào đầu vào Enable, sao cho sườn của một xung clock tạo ra một xung Enable ”cao” ngắn:

![](images/p353_1.png)

Một cổng NOR và ba cổng đảo tạo ra hiệu ứng này bằng cách khai thác thời gian trễ lan truyền của nhiều cổng nối tầng. Trong thí nghiệm này, tôi dùng ba cổng NOR có các đầu vào nối song song để tạo ra ba cổng đảo, nhờ đó dùng cả bốn cổng NOR của một mạch tích hợp 4001:

![](images/p353_2.png)

Thông thường, khi dùng cổng NOR làm cổng đảo, một đầu vào sẽ được nối đất trong khi đầu vào kia làm đầu vào của cổng đảo, để giảm thiểu điện dung vào và tăng tốc độ. Tuy nhiên, ở đây đáp ứng chậm lại là điều *mong muốn*, vì vậy tôi nối song song các đầu vào NOR để làm cổng đảo thay vì dùng phương pháp thông thường hơn.

Xin lưu ý rằng mạch phát hiện xung cụ thể này tạo ra một xung ra ”cao” tại mỗi *sườn xuống* (falling edge) của tín hiệu clock (vào). Điều này có nghĩa là mạch flip-flop sẽ chỉ đáp ứng với các trạng thái của đầu vào Set và Reset khi công tắc giữa được chuyển từ ”on” sang ”off”, không phải từ ”off” sang ”on”.

Tuy nhiên, khi lắp mạch này, bạn có thể phát hiện rằng các đầu ra đáp ứng với tín hiệu vào Set và Reset trong *cả hai* lần chuyển trạng thái của đầu vào Clock, không chỉ khi nó được chuyển từ trạng thái ”cao” sang trạng thái ”thấp”. Lý do là hiện tượng *nảy* (bounce) tiếp điểm: hiệu ứng một công tắc cơ khí đóng-và-ngắt (making-and-breaking) nhanh khi các tiếp điểm của nó vừa đóng, do va chạm đàn hồi của các miếng tiếp điểm kim loại. Thay vì công tắc Clock tạo ra một lần chuyển tín hiệu thấp lên cao (low-to-high) duy nhất, sạch sẽ khi đóng, nhiều khả năng sẽ có vài ”chu kỳ” thấp-cao-thấp (low-high-low) khi các miếng tiếp điểm ”nảy” lúc chuyển từ tắt sang bật (off-to-on). Lần chuyển cao xuống thấp (high-to-low) đầu tiên do nảy gây ra sẽ kích hoạt mạch phát hiện xung, cho phép mạch chốt S-R trong khoảnh khắc đó, khiến nó đáp ứng với các đầu vào Set và Reset.

Tất nhiên, lý tưởng là công tắc hoàn hảo và không nảy (bounce-free). Tuy nhiên, trong thế giới thực, nảy tiếp điểm là một vấn đề rất phổ biến đối với các mạch cổng digital được điều khiển bằng công tắc, và phải được hiểu rõ nếu muốn khắc phục nó.

## 7.6 Bộ chạy LED tuần tự

**LINH KIỆN VÀ VẬT LIỆU**

- 4017 bộ đếm/chia thập phân (Radio Shack catalog # 276-2417)
- IC định thời 555 (Radio Shack catalog # 276-1723)
- LED bargraph mười đoạn (Ten-segment) (Radio Shack catalog # 276-081)
- Một công tắc SPST
- Một pin 6 volt
- Resistor 10 kΩ
- Resistor 1 MΩ
- Capacitor 0.1 µF (Radio Shack catalog # 272-135 hoặc tương đương)
- Capacitor ghép, 0.047 đến 0.001 µF
- Mười resistor 470 Ω
- Bộ dò âm thanh có tai nghe

**Cẩn thận!** IC 4017 là CMOS, và do đó nhạy với tĩnh điện!

Bất kỳ công tắc một cực (single-pole), một vị trí (single-throw) nào cũng đủ dùng. Một công tắc đèn gia dụng sẽ dùng tốt, và có sẵn ở bất kỳ cửa hàng kim khí nào.

Bộ dò âm thanh sẽ được dùng để đánh giá tần số tín hiệu. Nếu bạn có oscilloscope, không cần bộ dò âm thanh.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 3: ”Cổng logic (Logic Gates)”<br>*Lessons In Electric Circuits*, Tập 4, chương 4: ”Switch (Switches)”<br>*Lessons In Electric Circuits*, Tập 4, chương 11: ”Bộ đếm (Counters)”

**MỤC TIÊU HỌC TẬP**

- Dùng mạch định thời 555 để tạo xung ”clock” (multivibrator *astable* (phi ổn))
- Dùng mạch đếm/chia thập phân 4017 để tạo ra một chuỗi xung
- Dùng mạch đếm/chia thập phân 4017 để chia tần số
- Dùng bộ chia tần số và đồng hồ để đo tần số
- Mục đích của resistor ”kéo xuống” (”pulldown”)
- Tìm hiểu ảnh hưởng của hiện tượng ”nảy” tiếp điểm công tắc lên các mạch digital
- Dùng mạch định thời 555 để ”chống nảy” cho công tắc cơ khí (multivibrator *monostable* (đơn ổn))

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p356_1.png)

**HÌNH MINH HỌA**

![](images/p356_2.png)

**HƯỚNG DẪN**

Mạch tích hợp model 4017 là một bộ đếm CMOS có mười cực ra. Tại bất kỳ thời điểm nào, một trong mười cực này sẽ ở trạng thái ”cao”, còn tất cả các cực khác ”thấp”, cho ra một chuỗi ra ”một-trong-mười” (”one-of-ten”). Nếu các xung điện áp thấp lên cao (low-to-high) được đặt vào cực ”clock” (Clk) của 4017, nó sẽ tăng số đếm, buộc đầu ra tiếp theo lên trạng thái ”cao”.

Khi một bộ định thời 555 được nối làm astable multivibrator (đa hài phi ổn) (bộ dao động) tần số thấp, 4017 sẽ chạy vòng qua chuỗi đếm mười bước (ten-count) của nó, lần lượt thắp sáng từng LED, mỗi lần một cái, và ”quay vòng” trở lại LED đầu tiên. Kết quả là một chuỗi đèn nhấp nháy đẹp mắt. Cứ thoải mái thử nghiệm với các giá trị resistor và capacitor trên bộ định thời 555 để tạo ra các tốc độ nhấp nháy khác nhau.

Hãy thử tháo dây jumper đi từ cực ”Clock” của 4017 (chân số 14) tới cực ”Output” của 555 (chân số 3) tại chỗ nó nối vào chip định thời 555, và cầm đầu dây trong tay. Nếu xung quanh bạn có đủ ”nhiễu” điện lưới (power-line) 60 Hz, 4017 sẽ phát hiện nó như một tín hiệu clock nhanh, khiến các LED nhấp nháy rất nhanh.

Hai cực trên chip 4017, ”Reset” và ”Clock Enable”, được duy trì ở trạng thái ”thấp” nhờ nối vào phía âm của pin (đất). Điều này cần thiết nếu chip đếm tự do. Nếu cực ”Reset” được đặt ”cao”, đầu ra của 4017 sẽ được reset về 0 (chân số 3 ”cao”, tất cả các chân ra khác ”thấp”). Nếu ”Clock Enable” được đặt ”cao”, chip sẽ ngừng đáp ứng với tín hiệu clock và tạm dừng chuỗi đếm.

Nếu cực ”Reset” của 4017 được nối vào một trong mười cực ra của nó, chuỗi đếm của nó sẽ bị cắt ngắn, hay *rút gọn* (truncated). Bạn có thể thử nghiệm điều này bằng cách tháo cực ”Reset” khỏi đất, rồi nối một dây jumper dài vào cực ”Reset” để dễ nối vào các đầu ra tại thanh LED bargraph mười đoạn (ten-segment). Để ý có bao nhiêu (hay ít) LED sáng khi ”Reset” được nối vào một đầu ra bất kỳ:

![](images/p357_1.png)

Các bộ đếm như 4017 có thể được dùng làm bộ chia tần số digital, để nhận một tín hiệu clock và tạo ra một xung xảy ra theo một hệ số nguyên nào đó của tần số clock. Chẳng hạn, nếu tín hiệu clock từ bộ định thời 555 là 200 Hz, và 4017 được cấu hình cho chuỗi đếm đầy đủ (full-count) (cực ”Reset” nối đất, cho số đếm đầy đủ mười bước (ten-step)), một tín hiệu có chu kỳ dài gấp mười lần (20 Hz) sẽ có mặt tại bất kỳ cực ra nào của 4017. Nói cách khác, mỗi cực ra sẽ chạy hết chu kỳ *một lần* cho mỗi *mười* chu kỳ của tín hiệu clock: một tần số chậm hơn mười lần.

Để thử nghiệm nguyên lý này, hãy nối bộ dò âm thanh giữa đầu ra 0 (chân số 3) của 4017 và đất, qua một capacitor rất nhỏ (0.047 µF đến 0.001 µF). Capacitor được dùng để chỉ ”ghép” các tín hiệu AC, để bạn có thể phát hiện xung bằng tai mà không đặt tải DC (điện trở) lên đầu ra của chip đếm. Với cực ”Reset” của 4017 nối đất, bạn sẽ có chuỗi đếm đầy đủ (full-count), và bạn sẽ nghe một tiếng ”click” trong tai nghe mỗi khi LED ”0” sáng, tương ứng với 1/10 tần số ra thực của 555:

![](images/p358_1.png)

Thực ra, biết được quan hệ toán học này giữa số tiếng click nghe trong tai nghe và tần số clock cho phép ta đo tần số clock với độ chính xác khá tốt. Dùng đồng hồ bấm giờ hoặc dụng cụ đo thời gian khác, hãy đếm số tiếng click nghe được trong trọn một phút khi nối vào đầu ra ”0” của 4017. Dùng resistor 1 MΩ và capacitor 0.1 µF trong mạch định thời 555, và điện áp nguồn 13 volt (thay vì 6), tôi đếm được 79 tiếng click trong một phút từ mạch của mình. Mạch của bạn có thể cho kết quả hơi khác. Nhân số xung đếm được tại đầu ra ”0” với 10 để có số chu kỳ do bộ định thời 555 tạo ra trong cùng thời gian đó (mạch của tôi: 79 x 10 = 790 chu kỳ). Chia số này cho 60 để có số chu kỳ định thời trôi qua trong mỗi giây (mạch của tôi: 790/60 = 13.17). Con số cuối cùng này là tần số clock tính bằng Hz.

Bây giờ, để nguyên một que đo của bộ dò âm thanh nối xuống đất, lấy que đo kia (que có capacitor ghép nối tiếp) và nối nó vào chân số 3 của bộ định thời 555. Tiếng rè bạn nghe thấy là tần số clock chưa chia:

![](images/p359_1.png)

Khi nối cực ”Reset” của 4017 vào một trong các cực ra, sẽ có một chuỗi bị rút gọn. Nếu ta đang dùng 4017 làm bộ chia tần số, điều này có nghĩa là tần số ra sẽ là một hệ số khác của tần số clock: 1/9, 1/8, 1/7, 1/6, 1/5, 1/4, 1/3, hoặc 1/2, tùy theo cực ra nào ta nối dây jumper ”Reset” vào. Nối lại (Re-connect) que đo của bộ dò âm thanh vào đầu ra ”0” của 4017 (chân số 3), và nối jumper của cực ”Reset” vào LED thứ sáu tính từ trái trên thanh bargraph. Điều này sẽ cho tỷ số chia tần 1/5:

![](images/p360_1.png)

Đếm lại số tiếng click nghe được trong một phút, bạn sẽ có một con số xấp xỉ gấp đôi số đã đếm khi 4017 được cấu hình cho tỷ số 1/10, vì 1/5 là tỷ số lớn gấp đôi 1/10. Nếu bạn không có số đếm đúng gấp đôi số trước, đó là do sai số cố hữu của phương pháp đếm chu kỳ: phối hợp thính giác của bạn với màn hình của đồng hồ bấm giờ hay dụng cụ đo thời gian (time-keeping) khác.

Hãy thử thay resistor định thời 1 MΩ trong mạch 555 bằng một cái có giá trị nhỏ hơn nhiều, như 10 kΩ. Việc này sẽ tăng tần số clock điều khiển chip 4017. Dùng bộ dò âm thanh để nghe tần số đã chia tại chân số 3 của 4017, ghi nhận các âm khác nhau tạo ra khi bạn chuyển dây jumper ”Reset” sang các đầu ra khác nhau, tạo ra các tỷ số chia tần khác nhau. Hãy xem bạn có thể tạo ra các quãng tám bằng cách chia tần số ban đầu cho 2, rồi cho 4, rồi cho 8 không (mỗi quãng tám đi xuống biểu thị một nửa (one-half) tần số trước). Quãng tám dễ dàng phân biệt với các tần số đã chia khác nhờ cao độ tương tự với âm ban đầu.

Bài học cuối cùng có thể rút ra từ mạch này là hiện tượng ”nảy” tiếp điểm công tắc. Để làm điều này, bạn sẽ cần một công tắc để cung cấp tín hiệu clock cho chip 4017, thay cho bộ định thời 555. Nối lại (Re-connect) dây jumper ”Reset” xuống đất để cho phép chuỗi đếm đầy đủ mười bước (ten-step), và tháo đầu ra của 555 khỏi cực vào ”Clock” của 4017. Nối một công tắc nối tiếp với một resistor *kéo xuống* (pulldown) 10 kΩ, và nối cụm này vào đầu vào ”Clock” của 4017 như hình:

![](images/p361_1.png)

Mục đích của resistor ”kéo xuống” (”pulldown”) là cung cấp một trạng thái logic ”thấp” xác định khi tiếp điểm công tắc mở. Nếu không có resistor này, dây vào ”Clock” của 4017 sẽ bị *thả nổi* mỗi khi tiếp điểm công tắc mở, khiến nó dễ bị nhiễu từ các điện áp tĩnh điện ký sinh hoặc ”nhiễu” điện, cả hai đều có khả năng làm 4017 đếm ngẫu nhiên. Khi có resistor kéo xuống (pulldown), đầu vào ”Clock” của 4017 sẽ có một kết nối xác định, dù qua điện trở, xuống đất, cung cấp một trạng thái logic ”thấp” ổn định, loại trừ mọi nhiễu từ tĩnh điện hoặc ”nhiễu” ghép từ dây dẫn mạch AC ở gần.

Hãy bật tắt công tắc, ghi nhận hoạt động của các LED. Với mỗi lần công tắc chuyển từ tắt sang bật (off-to-on), 4017 sẽ tăng số đếm một lần. Tuy nhiên, bạn có thể nhận thấy một số hành vi lạ: đôi khi, chuỗi LED sẽ ”nhảy cóc” một hoặc thậm chí vài bước chỉ với một lần đóng công tắc. Tại sao vậy? Đó là do sự ”nảy” cơ học rất nhanh của các tiếp điểm công tắc. Khi hai tiếp điểm kim loại được đưa lại gần nhau nhanh như vẫn xảy ra bên trong hầu hết công tắc, sẽ có một va chạm đàn hồi. Va chạm này dẫn đến việc các tiếp điểm đóng và ngắt rất nhanh khi chúng ”nảy” khỏi nhau. Thông thường, sự ”nảy” này quá nhanh để bạn thấy được tác động của nó, nhưng trong một mạch digital như thế này, nơi chip đếm có khả năng đáp ứng với các xung clock rất nhanh, những lần ”nảy” này được hiểu là các tín hiệu clock riêng biệt, và số đếm được tăng theo đó.

Một cách chống lại vấn đề này là dùng một mạch định thời để tạo ra một xung duy nhất cho bất kỳ số lượng tín hiệu xung vào nào nhận được trong một khoảng thời gian ngắn. Mạch này được gọi là *monostable multivibrator* (đa hài đơn ổn), và bất kỳ kỹ thuật nào loại bỏ các xung giả do ”nảy” tiếp điểm công tắc gây ra đều được gọi là *chống nảy* (debouncing).

Mạch định thời 555 có khả năng hoạt động như một bộ chống nảy, nếu đầu vào ”Trigger” được nối với công tắc như sau:

![](images/p362_1.png)

Xin lưu ý rằng vì ta lại dùng 555 để cung cấp tín hiệu clock cho 4017, ta phải nối lại (re-connect) chân số 3 của chip 555 với chân số 14 của chip 4017! Ngoài ra, nếu bạn đã thay đổi giá trị resistor hoặc capacitor trong mạch định thời 555, bạn nên trả về các linh kiện 1 MΩ và 0.1 µF ban đầu.

Hãy bật tắt công tắc lần nữa và ghi nhận hành vi đếm của 4017. Sẽ không còn các số đếm bị ”nhảy cóc” như trước, vì bộ định thời 555 cho ra một xung duy nhất, sắc nét cho mỗi lần tác động *từ bật sang tắt* (on-to-off) (để ý sự đảo ngược hoạt động ở đây!) của công tắc. Điều quan trọng là định thời của mạch 555 phải thích hợp: thời gian nạp capacitor phải dài hơn thời đoạn ”ổn định” của công tắc (thời gian cần để các tiếp điểm ngừng nảy), nhưng không dài đến mức bộ định thời ”bỏ lỡ” một chuỗi tác động công tắc nhanh, nếu có xảy ra.

## 7.7 Khóa số đơn giản

**LINH KIỆN VÀ VẬT LIỆU**

- 4001 gồm bốn cổng NOR (quad) (Radio Shack catalog # 276-2401)
- 4070 gồm bốn cổng XOR (quad) (Radio Shack catalog # 900-6906)
- Hai công tắc DIP tám vị trí (eight-position) (Radio Shack catalog # 275-1301)
- Hai diode phát quang (light-emitting) (Radio Shack catalog # 276-026 hoặc tương đương)
- Bốn diode ”chuyển mạch” 1N914 (Radio Shack catalog # 276-1122)
- Mười resistor 10 kΩ
- Hai resistor 470 Ω
- Công tắc nút nhấn, thường mở (Radio Shack catalog # 275-1556)
- Hai pin 6 volt

**Cẩn thận!** Cả IC 4001 lẫn 4070 đều là CMOS, và do đó nhạy với tĩnh điện!

Thí nghiệm này có thể được lắp chỉ với một công tắc DIP 8 vị trí (8-position), nhưng khái niệm sẽ dễ hiểu hơn nếu dùng hai cụm công tắc. Ý tưởng là, một công tắc dùng để giữ mã đúng để mở khóa, còn công tắc kia đóng vai trò điểm nhập dữ liệu cho người đang cố mở khóa. Tất nhiên, trong đời thực, cụm công tắc có đặt mã ”chìa khóa” phải được giấu khỏi tầm nhìn của người mở khóa, nghĩa là nó phải được đặt về mặt vật lý ở *nơi khác* so với cụm công tắc nhập dữ liệu. Điều này đòi hỏi hai cụm công tắc. Tuy nhiên, nếu bạn hiểu rõ khái niệm này, bạn có thể lắp một mạch hoạt động được chỉ với một công tắc 8 vị trí (8-position), dùng bốn công tắc bên trái để nhập dữ liệu và bốn công tắc bên phải để giữ mã ”chìa khóa”.

Để thêm hiệu ứng, hãy chọn LED màu khác nhau: xanh lá cho ”Go” và đỏ cho ”No go”.

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 3: ”Cổng logic (Logic Gates)”

**MỤC TIÊU HỌC TẬP**

- Dùng cổng XOR làm bộ so sánh bit
- Cách lắp các hàm cổng đơn giản bằng diode và một resistor kéo lên/xuống
- Dùng cổng NOR làm cổng đảo có điều khiển

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p365_1.png)

**HÌNH MINH HỌA**

![](images/p365_2.png)

**HƯỚNG DẪN**

Mạch này minh họa việc dùng cổng XOR (Exclusive-OR) làm bộ so sánh bit. Bốn cổng XOR này so sánh các bit tương ứng của hai số nhị phân 4 bit (4-bit), mỗi số được ”nhập” vào mạch qua một bộ công tắc. Nếu hai số khớp nhau, từng bit một, LED xanh lá ”Go” sẽ sáng khi nhấn công tắc nút nhấn ”Enter”. Nếu hai số không khớp chính xác, LED đỏ ”No go” sẽ sáng khi nhấn nút ”Enter”.

Vì bốn bit chỉ cho mười sáu tổ hợp có thể, mạch khóa này không tinh vi lắm. Nếu nó được dùng trong một ứng dụng thực như hệ thống an ninh gia đình, đầu ra ”No go” sẽ phải được nối với một loại còi hú hay thiết bị báo động khác nào đó, để việc nhập mã sai sẽ ngăn người không được phép thử nhập mã khác. Nếu không, sẽ không mất nhiều thời gian để thử mọi tổ hợp (0000 đến 1111) cho đến khi tìm ra mã đúng! Trong thí nghiệm này, tôi không mô tả cách đưa mạch này vào một hệ thống an ninh hay cơ cấu khóa thực, mà chỉ mô tả cách làm cho nó nhận ra một mã đã nhập trước (pre-entered).

Tất nhiên, mã ”chìa khóa” phải khớp ở dãy công tắc nhập dữ liệu nên được giấu khỏi tầm nhìn. Nếu đây là một phần của hệ thống an ninh thực, cụm công tắc nhập dữ liệu sẽ được đặt *bên ngoài* cửa, còn cụm công tắc mã chìa khóa đặt *phía sau* cửa cùng với phần còn lại của mạch. Trong thí nghiệm này, nhiều khả năng bạn sẽ đặt hai cụm công tắc trên hai breadboard khác nhau, nhưng hoàn toàn có thể lắp mạch chỉ dùng một cụm công tắc DIP duy nhất (8 vị trí (8-position)). Một lần nữa, mục đích của thí nghiệm không phải là làm một hệ thống an ninh thực, mà chỉ là giới thiệu cho bạn nguyên lý so sánh mã bằng cổng XOR.

Bản chất của cổng XOR là cho ra tín hiệu ”cao” (1) nếu các tín hiệu vào *không* ở cùng trạng thái logic. Các cực ra của bốn cổng XOR được nối qua một mạng diode hoạt động như một cổng OR bốn đầu vào (four-input): nếu *bất kỳ* cổng nào trong bốn cổng XOR cho ra tín hiệu ”cao” – cho thấy mã đã nhập và mã chìa khóa không giống hệt nhau – thì một tín hiệu ”cao” sẽ được chuyển tới logic cổng NOR. Nếu hai mã 4 bit (4-bit) giống hệt nhau, thì không đầu ra nào của cổng XOR ở mức ”cao”, và resistor kéo xuống (pull-down) nối vào phía chung của các diode sẽ cung cấp trạng thái tín hiệu ”thấp” cho logic NOR.

Logic cổng NOR thực hiện một nhiệm vụ đơn giản: ngăn không cho LED nào bật nếu nút nhấn ”Enter” chưa được nhấn. Chỉ khi nút nhấn này được nhấn thì một trong hai LED mới có thể sáng. Nếu công tắc Enter được nhấn và các đầu ra XOR đều ”thấp”, LED ”Go” sẽ sáng, cho thấy mã đúng đã được nhập. Nếu công tắc Enter được nhấn và bất kỳ đầu ra XOR nào ”cao”, LED ”No go” sẽ sáng, cho thấy mã sai đã được nhập. Một lần nữa, nếu đây là một hệ thống an ninh thực, sẽ khôn ngoan nếu để đầu ra ”No go” làm điều gì đó ngăn người không được phép tìm ra mã đúng bằng cách thử-và-sai (trial-and-error). Nói cách khác, nên có một loại *hình phạt* nào đó cho việc nhập mã sai. Hãy để trí tưởng tượng dẫn dắt thiết kế của bạn cho chi tiết này!

## 7.8 Bộ đếm nhị phân 3 bit (3-bit)

**LINH KIỆN VÀ VẬT LIỆU**

- IC định thời 555 (Radio Shack catalog # 276-1723)
- Một diode ”chuyển mạch” 1N914 (Radio Shack catalog # 276-1122)
- Hai resistor 10 kΩ
- Một capacitor 100 µF (Radio Shack catalog # 272-1028)
- 4027 flip-flop J-K (J-K flip-flop) kép (Radio Shack catalog # 900-4394)
- LED bargraph mười đoạn (Ten-segment) (Radio Shack catalog # 276-081)
- Ba resistor 470 Ω
- Một pin 6 volt

**Cẩn thận!** IC 4027 là CMOS, và do đó nhạy với tĩnh điện!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 10: ”Multivibrator (Multivibrators)”<br>*Lessons In Electric Circuits*, Tập 4, chương 11: ”Bộ đếm (Counters)”

**MỤC TIÊU HỌC TẬP**

- Dùng bộ định thời 555 làm bộ dao động sóng vuông (square-wave)
- Cách làm một bộ đếm không đồng bộ dùng flip-flop J-K (J-K flip-flops)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p367_1.png)

**HÌNH MINH HỌA**

![](images/p368_1.png)

**HƯỚNG DẪN**

Theo một nghĩa nào đó, mạch này ”ăn gian” bằng cách chỉ dùng hai flip-flop J-K (J-K flip-flops) để làm một bộ đếm nhị phân ba bit (three-bit). Thông thường, sẽ dùng ba flip-flop (flip-flops) – mỗi cái cho một bit nhị phân – nhưng trong trường hợp này ta có thể dùng chính xung clock (đầu ra bộ định thời 555) làm một bit. Khi lắp mạch này, bạn sẽ thấy nó là một bộ đếm ”xuống”. Tức là, chuỗi đếm của nó đi từ 111 xuống 110 xuống 101 xuống 100 xuống 011 xuống 010 xuống 001 xuống 000 rồi quay lại 111. Dù có thể lắp một bộ đếm ”lên” dùng flip-flop J-K (J-K flip-flops), việc này sẽ cần thêm linh kiện và làm mạch phức tạp hơn.

Bộ định thời 555 hoạt động như một bộ dao động sóng vuông (square-wave) chậm với chu kỳ nhiệm vụ xấp xỉ 50 phần trăm. Chu kỳ nhiệm vụ này có được nhờ dùng một diode để ”đi tắt” qua resistor dưới trong chu kỳ nạp của capacitor, sao cho hằng số thời gian nạp chỉ là RC chứ không phải 2RC như khi không có diode.

Rất nên, trong thí nghiệm này cũng như trong mọi thí nghiệm, lắp mạch theo từng giai đoạn: xác định các phần của mạch có chức năng cụ thể, và lắp từng phần một, thử từng phần và kiểm chứng hiệu năng của nó trước khi lắp phần tiếp theo. Một sai lầm rất phổ biến của học viên điện tử mới là lắp toàn bộ mạch một lần mà không thử các phần của nó trong quá trình lắp, rồi phải đối mặt với khả năng có nhiều vấn đề cùng lúc khi đến lúc cuối cùng cấp điện cho nó. Hãy nhớ rằng một chút chú ý thêm đến chi tiết ở gần đầu dự án đáng giá bằng một khối lượng khổng lồ công việc troubleshooting (dò lỗi) ở gần cuối! Những học viên mắc sai lầm không thử các phần mạch trước khi vận hành toàn bộ mạch thường (sai lầm) nghĩ rằng thời gian thử các phần đó không đáng, để rồi mất *nhiều ngày* cố tìm ra (các) vấn đề có thể có với thí nghiệm của họ.

Theo triết lý này, hãy lắp mạch định thời 555 trước, trước cả khi cắm IC 4027 vào breadboard. Nối đầu ra của 555 (chân số 3) vào LED ”Least Significant Bit” (LSB – bit có trọng số thấp nhất), để bạn có chỉ thị trực quan về trạng thái của nó. Hãy bảo đảm đầu ra dao động theo dạng sóng vuông (square-wave) chậm (LED ”sáng” khoảng bằng thời gian nó ”tắt” trong một chu kỳ), và đó là một tín hiệu tin cậy (không có hành vi thất thường, không có những lần tạm dừng không giải thích được). Nếu bộ định thời 555 không hoạt động đúng, phần còn lại của mạch đếm cũng sẽ không! Một khi mạch định thời đã được chứng minh là tốt, hãy tiếp tục cắm IC 4027 vào breadboard và hoàn tất các kết nối cần thiết còn lại giữa nó, mạch định thời 555, và cụm LED.

## 7.9 Màn hình 7 đoạn (7-segment)

**LINH KIỆN VÀ VẬT LIỆU**

- 4511 mạch chốt/giải mã/điều khiển BCD sang 7 đoạn (BCD-to-7seg) (Radio Shack catalog # 900-4437)
- Màn hình LED 7 đoạn (7-segment) cathode chung (Common-cathode) (Radio Shack catalog # 276-075)
- Công tắc DIP tám vị trí (Eight-position) (Radio Shack catalog # 275-1301)
- Bốn resistor 10 kΩ
- Bảy resistor 470 Ω
- Một pin 6 volt

**Cẩn thận!** IC 4511 là CMOS, và do đó nhạy với tĩnh điện!

**THAM KHẢO CHÉO (CROSS-REFERENCES)**<br>*Lessons In Electric Circuits*, Tập 4, chương 9: ”Các hàm logic tổ hợp (Combinational Logic Functions)”

**MỤC TIÊU HỌC TẬP**

- Cách dùng IC giải mã/điều khiển màn hình 7 đoạn (7-segment) 4511
- Làm quen với mã BCD
- Cách dùng các cụm LED 7 đoạn (7-segment) để tạo màn hình hiển thị chữ số thập phân
- Cách nhận biết và dùng cả đầu vào logic ”tích cực mức thấp” (”active-low”) lẫn ”tích cực mức cao” (”active-high”)

**SƠ ĐỒ NGUYÊN LÝ**

![](images/p369_1.png)

**HÌNH MINH HỌA**

![](images/p370_1.png)

**HƯỚNG DẪN**

Thí nghiệm này mang tính giới thiệu IC giải mã/điều khiển màn hình 4511 nhiều hơn là một bài học về cách ”xây dựng” một chức năng digital từ các linh kiện cấp thấp hơn (lower-level). Vì màn hình 7 đoạn (7-segment) là linh kiện *rất* phổ biến của các thiết bị digital, sẽ tốt nếu làm quen với các mạch ”điều khiển” đằng sau chúng, và 4511 là một ví dụ tốt về một IC điều khiển điển hình.

Nguyên lý hoạt động của nó là nhận vào một giá trị BCD (Binary-Coded Decimal – thập phân mã hóa nhị phân) bốn bit (four-bit), và cấp điện cho các đường ra thích hợp để tạo thành chữ số thập phân tương ứng trên màn hình LED 7 đoạn (7-segment). Các đầu vào BCD được ký hiệu A, B, C, và D theo thứ tự từ trọng số thấp nhất (least-significant) đến trọng số cao nhất (most-significant). Các đầu ra được ghi a, b, c, d, e, f, và g, mỗi chữ cái tương ứng với một ký hiệu đoạn chuẩn hóa cho màn hình 7 đoạn (7-segment). Tất nhiên, vì mỗi đoạn LED cần resistor hạ áp riêng, ta phải dùng bảy resistor 470 Ω đặt nối tiếp giữa các cực ra của 4511 và các cực tương ứng của khối màn hình.

Hầu hết màn hình 7 đoạn (7-segment) cũng có một dấu chấm thập phân (đôi khi có hai!), với một LED và cực riêng dành cho hoạt động của nó. Mọi LED bên trong khối màn hình đều được làm chung với nhau ở một phía, hoặc cathode hoặc anode. IC điều khiển màn hình 4511 cần một khối màn hình 7 đoạn (7-segment) cathode chung (common-cathode), và vì vậy đó là loại được dùng ở đây.

Sau khi lắp mạch và cấp điện, hãy vận hành bốn công tắc theo chuỗi đếm nhị phân (0000 đến 1111), ghi nhận màn hình 7 đoạn (7-segment). Đầu vào 0000 sẽ cho hiển thị số thập phân ”0”, đầu vào 0001 sẽ cho hiển thị số thập phân ”1”, và cứ thế đến 1001 (thập phân ”9”). Điều gì xảy ra với các số nhị phân 1010 (10) đến 1111 (15)? Hãy đọc datasheet của IC 4511 và xem nhà sản xuất quy định gì cho hoạt động khi giá trị vào trên 9. Trong mã BCD, 1010, 1011, 1100, 1101, 1110, hay 1111 không có ý nghĩa thực sự nào. Đây là các giá trị nhị phân vượt ngoài phạm vi của một chữ số thập phân, và vì vậy không có chức năng gì trong hệ BCD. IC 4511 được chế tạo để nhận ra điều này, và cho ra (hoặc không cho ra!) tương ứng.

Ba đầu vào trên chip 4511 đã được nối cố định vào V<sub>dd</sub> hoặc đất: ”Lamp Test,” ”Blanking Input,” và ”Latch Enable.” Để tìm hiểu các đầu vào này làm gì, hãy tháo các jumper ngắn nối chúng vào rail nguồn (từng cái một!), và thay jumper ngắn bằng một jumper dài hơn có thể với tới rail nguồn *kia*. Chẳng hạn, tháo jumper ngắn nối đầu vào ”Latch Enable” (chân số 5) xuống đất, và thay bằng một dây jumper dài có thể với tới tận rail nguồn V<sub>dd</sub>. Hãy thử đặt đầu vào này ”cao” và ”thấp”, quan sát kết quả trên màn hình 7 đoạn (7-segment) khi bạn thay đổi mã BCD bằng bốn công tắc vào. Sau khi đã biết chức năng của đầu vào, hãy nối nó vào rail nguồn cho phép hoạt động bình thường, và tiếp tục thử nghiệm với đầu vào tiếp theo (”Lamp Test” hoặc ”Blanking Input”).

Một lần nữa, datasheet của nhà sản xuất sẽ cung cấp thông tin về mục đích của từng đầu vào trong ba đầu vào này. Lưu ý rằng nhãn của các đầu vào ”Lamp Test” (LT) và ”Blanking Input” (BI) được viết với vạch bù boolean phía trên các chữ viết tắt. Ký hiệu vạch cho biết các đầu vào này là *tích cực mức thấp* (active-low), nghĩa là bạn phải đặt từng đầu vào ”thấp” để kích hoạt chức năng riêng của nó. Đặt một đầu vào tích cực mức thấp (active-low) ”cao” sẽ đưa đầu vào đó vào trạng thái ”thụ động”, nơi chức năng của nó không được kích hoạt. Ngược lại, đầu vào ”Latch Enable” (LE) không có vạch bù viết trên chữ viết tắt, và tương ứng nó được vẽ nối xuống đất (”thấp”) trong sơ đồ nguyên lý để không kích hoạt chức năng đó. Đầu vào ”Latch Enable” là đầu vào *tích cực mức cao* (active-high), nghĩa là nó phải được đặt ”cao” (nối vào V<sub>dd</sub>) để kích hoạt chức năng của nó.
