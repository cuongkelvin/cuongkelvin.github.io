# Chương 10: MULTIVIBRATOR (MULTIVIBRATORS)

## 10.1 Logic digital có hồi tiếp

Với các mạch cổng đơn giản và mạch logic tổ hợp, có một trạng thái đầu ra xác định cho bất kỳ trạng thái đầu vào nào. Chẳng hạn, hãy lấy bảng chân trị của một cổng OR:

![](images/p309_1.png)

Với mỗi tổ hợp trong bốn tổ hợp trạng thái đầu vào có thể có (0-0, 0-1, 1-0 và 1-1), có một trạng thái đầu ra duy nhất, xác định, rõ ràng. Dù ta đang làm việc với vô số cổng mắc nối tầng hay một cổng duy nhất, trạng thái đầu ra đó được quyết định bởi (các) bảng chân trị của (các) cổng trong mạch, và không gì khác.

Tuy nhiên, nếu ta sửa mạch cổng này để đưa tín hiệu hồi tiếp từ đầu ra về một trong các đầu vào, những điều lạ bắt đầu xảy ra:

![](images/p310_1.png)

Ta biết rằng nếu A là 1, đầu ra *cũng phải* là 1. Bản chất của cổng OR là vậy: bất kỳ đầu vào ”cao” (1) nào cũng buộc đầu ra ”cao” (1). Tuy nhiên, nếu A ”thấp” (0), ta không thể bảo đảm mức logic hay trạng thái của đầu ra trong bảng chân trị. Vì đầu ra được hồi tiếp về một trong các đầu vào của cổng OR, và ta biết rằng bất kỳ đầu vào 1 nào của cổng OR cũng làm đầu ra bằng 1, mạch này sẽ ”chốt” ở trạng thái đầu ra 1 sau bất kỳ lúc nào A là 1. Khi A là 0, đầu ra có thể là 0 hoặc 1, *tuỳ theo trạng thái trước đó của mạch!* Cách đúng để hoàn thành bảng chân trị trên là điền từ *latch* (chốt) vào chỗ dấu hỏi, cho thấy đầu ra duy trì trạng thái cuối cùng của nó khi A là 0.

Bất kỳ mạch digital nào dùng hồi tiếp đều được gọi là *multivibrator* (mạch đa hài). Ví dụ ta vừa tìm hiểu với cổng OR là một ví dụ rất đơn giản về cái gọi là multivibrator *hai trạng thái bền* (*bistable*). Nó được gọi là ”bistable” vì nó có thể giữ ổn định ở một trong *hai* trạng thái đầu ra có thể có, 0 hoặc 1. Cũng có multivibrator *một trạng thái bền* (*monostable*), chỉ có *một* trạng thái đầu ra ổn định (trạng thái kia chỉ tạm thời), mà ta sẽ tìm hiểu sau; và multivibrator *không trạng thái bền* (*astable*), không có trạng thái ổn định nào (dao động qua lại giữa đầu ra 0 và 1).

Một multivibrator không trạng thái bền (astable) rất đơn giản là một bộ đảo có đầu ra được hồi tiếp trực tiếp về đầu vào:

![](images/p311_1.png)

Khi đầu vào là 0, đầu ra chuyển sang 1. Đầu ra 1 đó được hồi tiếp về đầu vào thành 1. Khi đầu vào là 1, đầu ra chuyển sang 0. Đầu ra 0 đó được hồi tiếp về đầu vào thành 0, và chu kỳ lặp lại. Kết quả là một bộ dao động tần số cao (vài megahertz), nếu được triển khai bằng một cổng đảo bán dẫn (solid-state):

Nếu được triển khai bằng logic relay, bộ dao động thu được sẽ chậm hơn đáng kể, dao động ở tần số nằm hẳn trong dải âm tần. Mạch *buzzer* (còi rung) hay *vibrator* (bộ rung) tạo thành như vậy đã được dùng rộng rãi trong các mạch radio đời đầu, như một cách biến đổi power DC điện áp thấp (low-voltage) ổn định thành power DC dạng xung, sau đó có thể được tăng điện áp qua biến áp để tạo ra điện áp cao cần thiết cho hoạt động của các bộ khuếch đại đèn chân không. Các kỹ sư của Henry Ford cũng dùng mạch còi rung/biến áp để tạo điện áp cao liên tục cho hoạt động của bugi trên động cơ ô tô Model T:

![](images/p311_2.png)

Mượn thuật ngữ từ các mạch còi rung (bộ rung) cơ khí cũ, các kỹ sư mạch bán dẫn (solid-state) gọi bất kỳ mạch nào có hai hay nhiều bộ rung liên kết với nhau là *multivibrator*. Multivibrator không trạng thái bền (astable) đề cập ở trên, chỉ với một ”bộ rung”, thường được triển khai bằng nhiều cổng hơn, như ta sẽ thấy sau.

Các multivibrator thú vị nhất và được dùng rộng rãi nhất thuộc loại hai trạng thái bền (bistable), nên bây giờ ta sẽ tìm hiểu chi tiết về chúng.

## 10.2 Latch S-R

Một multivibrator hai trạng thái bền (bistable) có *hai* trạng thái ổn định, như tiền tố *bi* trong tên của nó cho thấy. Thông thường, một trạng thái được gọi là *set* (đặt) và trạng thái kia là *reset* (đặt lại). Vì vậy, thiết bị hai trạng thái bền đơn giản nhất được gọi là latch *set-reset*, hay latch S-R.

Để tạo một latch S-R, ta có thể nối hai cổng NOR sao cho đầu ra của cổng này được hồi tiếp về đầu vào của cổng kia, và ngược lại, như thế này:

![](images/p312_1.png)

Các đầu ra Q và not-Q được cho là ở các trạng thái ngược nhau. Tôi nói ”được cho là” vì đặt cả hai đầu vào S và R bằng 1 sẽ làm cả Q lẫn not-Q bằng 0. Vì lý do này, việc có cả S và R bằng 1 được gọi là trạng thái *không hợp lệ* (*invalid*) hay *bất hợp lệ* (*illegal*) đối với multivibrator S-R. Ngoài trường hợp đó, đặt S=1 và R=0 sẽ ”set” multivibrator sao cho Q=1 và not-Q=0. Ngược lại, đặt R=1 và S=0 sẽ ”reset” multivibrator về trạng thái ngược lại. Khi S và R đều bằng 0, các đầu ra của multivibrator ”chốt” ở trạng thái trước đó. Hãy để ý cách cùng chức năng multivibrator đó có thể được triển khai bằng ladder logic, với cùng kết quả:

![](images/p313_1.png)

Theo định nghĩa, điều kiện Q=1 và not-Q=0 là *set*. Điều kiện Q=0 và not-Q=1 là *reset*. Các thuật ngữ này được dùng phổ biến để mô tả trạng thái đầu ra của bất kỳ mạch multivibrator nào.

Người quan sát tinh ý sẽ để ý rằng điều kiện cấp nguồn (power-up) ban đầu của latch S-R, dù ở dạng cổng hay dạng ladder, là cả hai cổng (cuộn dây) đều bắt đầu ở chế độ mất điện (de-energized). Như vậy, người ta sẽ chờ đợi mạch khởi động ở một điều kiện không hợp lệ, với cả hai đầu ra Q và not-Q ở cùng trạng thái. Thực ra, điều này đúng! Tuy nhiên, điều kiện không hợp lệ là không ổn định khi cả hai đầu vào S và R đều không tích cực, và mạch sẽ nhanh chóng ổn định ở điều kiện set hoặc reset vì một cổng (hay relay) chắc chắn sẽ phản ứng nhanh hơn cổng kia một chút. Nếu cả hai cổng (hay cuộn dây) *giống hệt nhau một cách chính xác*, chúng sẽ dao động giữa cao và thấp như một multivibrator không trạng thái bền (astable) khi cấp nguồn (power-up) mà không bao giờ đạt tới điểm ổn định! May mắn cho những trường hợp như thế này, sự trùng khớp chính xác như vậy giữa các linh kiện là khả năng hiếm hoi.

Cần lưu ý rằng mặc dù điều kiện không trạng thái bền (astable) (dao động liên tục) sẽ cực kỳ hiếm, rất có khả năng sẽ có một hay hai chu kỳ dao động trong mạch trên, và trạng thái cuối cùng của mạch (set hay reset) sau khi cấp nguồn (power-up) sẽ không thể đoán trước. Gốc rễ của vấn đề là *điều kiện chạy đua* (*race condition*) giữa hai relay CR<sub>1</sub> và CR<sub>2</sub>.

Điều kiện chạy đua xảy ra khi hai sự kiện loại trừ lẫn nhau (mutually-exclusive) được khởi phát đồng thời qua các phần tử mạch khác nhau bởi một nguyên nhân duy nhất. Trong trường hợp này, các phần tử mạch là relay CR<sub>1</sub> và CR<sub>2</sub>, và trạng thái mất điện (de-energized) của chúng loại trừ lẫn nhau nhờ các tiếp điểm khoá liên động thường đóng (normally-closed). Nếu một cuộn dây relay mất điện (de-energized), tiếp điểm thường đóng (normally-closed) của nó sẽ giữ cho cuộn dây kia có điện, nhờ đó duy trì mạch ở một trong hai trạng thái (set hay reset). Khoá liên động ngăn *cả hai* relay cùng tự giữ. Tuy nhiên, nếu *cả hai* cuộn dây relay bắt đầu ở trạng thái mất điện (de-energized) (chẳng hạn sau khi toàn bộ mạch bị mất điện (de-energized) rồi được cấp nguồn lại) cả hai relay sẽ ”chạy đua” để được tự giữ khi chúng nhận power (”nguyên nhân duy nhất”) qua tiếp điểm thường đóng (normally-closed) của relay kia. Một trong các relay đó chắc chắn sẽ đạt tới điều kiện đó trước relay kia, do đó mở tiếp điểm khoá liên động thường đóng (normally-closed) của nó và làm mất điện (de-energizing) cuộn dây relay kia. Relay nào ”thắng” cuộc đua này phụ thuộc vào đặc tính vật lý của các relay chứ không phải thiết kế mạch, nên người thiết kế không thể bảo đảm mạch sẽ rơi vào trạng thái nào sau khi cấp nguồn (power-up).

Nên tránh điều kiện chạy đua trong thiết kế mạch chủ yếu vì tính không thể đoán trước mà nó sẽ tạo ra. Một cách tránh điều kiện như vậy là chèn một relay trễ thời gian (time-delay) vào mạch để vô hiệu hoá một trong các relay cạnh tranh trong một thời gian ngắn, cho relay kia một lợi thế rõ ràng. Nói cách khác, bằng cách cố ý làm chậm việc mất điện (de-energization) của một relay, ta bảo đảm rằng relay kia sẽ luôn ”thắng” và kết quả cuộc đua sẽ luôn đoán trước được. Đây là một ví dụ về cách một relay trễ thời gian (time-delay) có thể được áp dụng vào mạch trên để tránh điều kiện chạy đua:

![](images/p314_1.png)

Khi mạch được cấp nguồn, tiếp điểm TD<sub>1</sub> của relay trễ thời gian (time-delay) ở bậc thứ năm từ trên xuống sẽ trễ đóng 1 giây. Việc tiếp điểm đó mở trong 1 giây ngăn relay CR<sub>2</sub> có điện qua tiếp điểm CR<sub>1</sub> ở trạng thái thường đóng (normally-closed) của nó sau khi cấp nguồn (power-up). Do đó, relay CR<sub>1</sub> sẽ được phép có điện trước (với lợi thế xuất phát trước một giây (1-second)), nhờ đó mở tiếp điểm CR<sub>1</sub> thường đóng (normally-closed) ở bậc thứ năm, ngăn CR<sub>2</sub> có điện khi đầu vào S chưa trở nên tích cực. Kết quả cuối cùng là mạch được cấp nguồn gọn gàng và đoán trước được ở trạng thái reset với S=0 và R=0.

Cần nói rằng điều kiện chạy đua không chỉ giới hạn ở mạch relay. Mạch cổng logic bán dẫn (Solid-state) cũng có thể chịu tác hại của điều kiện chạy đua nếu thiết kế không đúng. Ngay cả các chương trình máy tính phức tạp cũng có thể gặp vấn đề chạy đua nếu thiết kế không đúng. Vấn đề chạy đua là một khả năng với bất kỳ hệ thống tuần tự nào, và có thể không được phát hiện cho đến một thời gian sau khi thử nghiệm ban đầu của hệ thống. Chúng có thể là những vấn đề rất khó phát hiện và loại bỏ.

Một ứng dụng thực tế của mạch latch S-R có thể là khởi động và dừng một động cơ, dùng các tiếp điểm switch nút nhấn nhả tay thường hở (normally-open) cho cả switch *start* (khởi động) (S) lẫn switch *stop* (dừng) (R), rồi cấp điện cho một contactor động cơ bằng một tiếp điểm CR<sub>1</sub> hoặc CR<sub>2</sub> (hoặc dùng một contactor thay cho CR<sub>1</sub> hay CR<sub>2</sub>). Thông thường, người ta dùng một mạch ladder logic đơn giản hơn nhiều, như thế này:

![](images/p315_1.png)

Trong mạch khởi động/dừng động cơ ở trên, tiếp điểm CR<sub>1</sub> mắc song song với tiếp điểm switch *start* được gọi là tiếp điểm ”tự giữ” (”seal-in”), vì nó ”giữ” hay chốt relay điều khiển CR<sub>1</sub> ở trạng thái có điện sau khi switch *start* đã được nhả ra. Để phá vỡ ”sự tự giữ”, hay để ”nhả chốt” hoặc ”reset” mạch, nút nhấn *stop* được nhấn, làm mất điện (de-energizes) CR<sub>1</sub> và đưa tiếp điểm tự giữ (seal-in) về trạng thái thường hở của nó. Tuy nhiên, hãy để ý rằng mạch này thực hiện chức năng gần giống latch S-R. Cũng lưu ý rằng mạch này không có vấn đề mất ổn định cố hữu (dù chỉ là khả năng rất nhỏ) như thiết kế latch S-R hai relay (double-relay).

Ở dạng bán dẫn, latch S-R có sẵn dưới dạng các khối đóng gói sẵn nên bạn không phải xây dựng chúng từ các cổng riêng lẻ. Chúng được ký hiệu như sau:

![](images/p315_2.png)

- **ÔN TẬP:**
- Multivibrator *hai trạng thái bền* (*bistable*) là multivibrator có *hai* trạng thái đầu ra ổn định.
- Trong một multivibrator hai trạng thái bền (bistable), điều kiện Q=1 và not-Q=0 được định nghĩa là *set*. Ngược lại, điều kiện Q=0 và not-Q=1 được định nghĩa là *reset*. Nếu Q và not-Q tình cờ bị buộc về cùng trạng thái (cả hai là 0 hoặc cả hai là 1), trạng thái đó được gọi là *không hợp lệ* (*invalid*).
- Trong một latch S-R, kích hoạt đầu vào S sẽ set mạch, còn kích hoạt đầu vào R sẽ reset mạch. Nếu cả hai đầu vào S và R được kích hoạt đồng thời, mạch sẽ ở điều kiện không hợp lệ.
- *Điều kiện chạy đua* (*race condition*) là một trạng thái trong hệ thống tuần tự mà ở đó hai sự kiện loại trừ lẫn nhau (mutually-exclusive) được khởi phát đồng thời bởi một nguyên nhân duy nhất.

## 10.3 Latch S-R có cổng điều khiển

Trong các mạch logic, đôi khi có ích khi có một multivibrator chỉ thay đổi trạng thái khi một số điều kiện nhất định được thoả, bất kể trạng thái các đầu vào S và R của nó. Đầu vào điều kiện này được gọi là *enable* (cho phép), và được ký hiệu bằng chữ E. Hãy nghiên cứu ví dụ sau để thấy nó hoạt động thế nào:

![](images/p316_1.png)

Khi E=0, đầu ra của hai cổng AND bị buộc về 0, bất kể trạng thái của S hay R. Do đó, mạch hoạt động như thể S và R đều bằng 0, chốt các đầu ra Q và not-Q ở trạng thái cuối cùng của chúng. Chỉ khi đầu vào enable được kích hoạt (1) thì latch mới đáp ứng với các đầu vào S và R. Hãy để ý chức năng giống hệt trong ladder logic:

![](images/p316_2.png)

Một ứng dụng thực tế của điều này có thể là chính mạch điều khiển động cơ đó (với hai switch nút nhấn thường hở (normally-open) cho *start* và *stop*), chỉ thêm một đầu vào khoá tổng (E) làm vô hiệu hoá quyền điều khiển động cơ của cả hai nút nhấn khi nó ở mức thấp (0).

Một lần nữa, các mạch multivibrator này có sẵn dưới dạng linh kiện bán dẫn đóng gói sẵn, và được ký hiệu như sau:

![](images/p317_1.png)

Cũng thường thấy đầu vào enable được ký hiệu bằng các chữ ”EN” thay vì chỉ ”E.”

- **ÔN TẬP:**
- Đầu vào *enable* trên một multivibrator phải được kích hoạt thì các đầu vào S hoặc R mới có tác dụng lên trạng thái đầu ra.
- Đầu vào enable này đôi khi được đánh nhãn ”E”, và lúc khác là ”EN”.

## 10.4 Latch D

Vì đầu vào enable trên latch S-R có cổng điều khiển cung cấp một cách chốt các đầu ra Q và not-Q bất kể trạng thái của S hay R, ta có thể loại bỏ một trong các đầu vào đó để tạo ra một mạch latch multivibrator không có trạng thái đầu vào ”bất hợp lệ” nào. Mạch như vậy được gọi là latch D, và logic bên trong của nó trông như thế này:

![](images/p317_2.png)

Lưu ý rằng đầu vào R đã được thay bằng phần bù (phép đảo) của đầu vào S cũ, và đầu vào S đã được đổi tên thành D. Cũng như latch S-R có cổng điều khiển, latch D sẽ không đáp ứng với tín hiệu đầu vào nếu đầu vào enable là 0 – nó đơn giản giữ chốt ở trạng thái cuối cùng. Tuy nhiên, khi đầu vào enable là 1, đầu ra Q đi theo đầu vào D.

Vì đầu vào R của mạch S-R đã bị loại bỏ, latch này không có trạng thái ”không hợp lệ” hay ”bất hợp lệ” nào. Q và not-Q *luôn luôn* ngược nhau. Nếu sơ đồ trên có gây khó hiểu chút nào, sơ đồ tiếp theo sẽ làm khái niệm đơn giản hơn:

![](images/p318_1.png)

Giống như cả latch S-R lẫn latch S-R có cổng điều khiển, mạch latch D có thể có dưới dạng mạch đóng gói sẵn riêng, kèm theo một ký hiệu chuẩn:

![](images/p318_2.png)

Latch D không gì khác hơn là một latch S-R có cổng điều khiển được thêm một bộ đảo để làm R thành phần bù (nghịch đảo) của S. Hãy tìm hiểu ladder logic tương đương của một latch D, được sửa đổi từ sơ đồ ladder cơ bản của latch S-R:

![](images/p318_3.png)

Một ứng dụng của latch D là mạch memory một bit (1-bit). Bạn có thể ”ghi” (lưu) một bit 0 hoặc 1 vào mạch latch này bằng cách đưa đầu vào enable lên cao (1) và đặt D bằng giá trị mà bạn muốn bit được lưu có. Khi đầu vào enable được đưa xuống thấp (0), latch bỏ qua trạng thái của đầu vào D và vui vẻ giữ giá trị bit đã lưu, xuất giá trị đã lưu ở Q, và nghịch đảo của nó ở đầu ra not-Q.

- **ÔN TẬP:**
- Latch D giống như latch S-R chỉ có một đầu vào: đầu vào ”D”. Kích hoạt đầu vào D sẽ set mạch, và thôi kích hoạt (de-activating) đầu vào D sẽ reset mạch. Tất nhiên, điều này chỉ đúng nếu đầu vào enable (E) cũng được kích hoạt. Nếu không, (các) đầu ra sẽ bị chốt, không đáp ứng với trạng thái của đầu vào D.
- Latch D có thể được dùng làm mạch memory một bit (1-bit), lưu trạng thái ”cao” hoặc ”thấp” khi bị vô hiệu hoá, và ”đọc” dữ liệu mới từ đầu vào D khi được cho phép.

## 10.5 Latch kích theo sườn (Edge-triggered): Flip-flop (Flip-Flops)

Đến giờ, ta đã nghiên cứu cả mạch latch S-R lẫn latch D có đầu vào enable. Latch chỉ đáp ứng với các đầu vào dữ liệu (S-R hay D) khi đầu vào enable được kích hoạt. Tuy nhiên, trong nhiều ứng dụng digital, người ta mong muốn giới hạn khả năng đáp ứng của mạch latch trong một khoảng thời gian rất ngắn thay vì toàn bộ khoảng thời gian đầu vào enable được kích hoạt. Một phương pháp cho phép mạch multivibrator được gọi là *kích theo sườn* (*edge triggering*), trong đó các đầu vào dữ liệu của mạch chỉ có quyền điều khiển trong thời gian đầu vào enable đang *chuyển* từ trạng thái này sang trạng thái khác. Hãy so sánh giản đồ thời gian của một latch D bình thường với một latch kích theo sườn (edge-triggered):

![](images/p319_1.png)

![](images/p320_1.png)

Trong giản đồ thời gian thứ nhất, các đầu ra đáp ứng với đầu vào D bất cứ khi nào đầu vào enable (E) ở mức cao, trong suốt thời gian nó còn cao. Khi tín hiệu enable trở về trạng thái thấp, mạch vẫn bị chốt. Trong giản đồ thời gian thứ hai, ta nhận thấy một đáp ứng khác hẳn ở (các) đầu ra của mạch: nó chỉ đáp ứng với đầu vào D trong khoảnh khắc ngắn ngủi khi tín hiệu enable *thay đổi*, hay *chuyển*, từ thấp lên cao. Điều này được gọi là kích theo sườn *dương* (*positive* edge-triggering).

Cũng có kích theo sườn *âm* (*negative* edge triggering), và nó tạo ra đáp ứng sau với cùng các tín hiệu đầu vào:

![](images/p320_2.png)

Bất cứ khi nào ta cho phép một mạch multivibrator tại sườn chuyển tiếp của một tín hiệu enable dạng sóng vuông (square-wave), ta gọi nó là *flip-flop* thay vì *latch*. Do đó, mạch S-R kích theo sườn (edge-triggered) được gọi đúng hơn là flip-flop S-R, và mạch D kích theo sườn (edge-triggered) là flip-flop D. Tín hiệu enable được đổi tên thành tín hiệu *clock* (xung nhịp). Ngoài ra, ta gọi các đầu vào dữ liệu (lần lượt là S, R và D) của các flip-flops này là các đầu vào *đồng bộ* (*synchronous*), vì chúng chỉ có tác dụng tại thời điểm sườn (chuyển tiếp) của xung clock, nhờ đó đồng bộ mọi thay đổi đầu ra với xung clock đó, thay vì tuỳ theo các đầu vào dữ liệu thay đổi lúc nào.

Nhưng làm thế nào ta thực sự thực hiện được việc kích theo sườn (edge-triggering) này? Tạo một latch S-R ”có cổng điều khiển” từ một latch S-R thông thường khá dễ với vài cổng AND, nhưng làm thế nào ta triển khai logic chỉ chú ý đến *sườn lên hoặc sườn xuống* của một tín hiệu digital đang thay đổi? Thứ ta cần là một mạch digital xuất ra một xung ngắn bất cứ khi nào đầu vào được kích hoạt trong một khoảng thời gian bất kỳ, và ta có thể dùng đầu ra của mạch này để cho phép latch trong chốc lát. Ở đây ta đang đi trước một chút, nhưng đây thực ra là một loại multivibrator một trạng thái bền (monostable), mà tạm thời ta sẽ gọi là *bộ phát hiện xung* (*pulse detector*).

![](images/p321_1.png)

Độ rộng của mỗi xung đầu ra được đặt bởi các linh kiện trong chính mạch xung. Trong ladder logic, điều này có thể thực hiện khá dễ dàng bằng cách dùng một relay trễ thời gian (time-delay) với thời gian trễ rất ngắn:

![](images/p321_2.png)

Triển khai chức năng định thời này bằng linh kiện bán dẫn thực ra khá dễ, vì nó tận dụng độ trễ thời gian cố hữu trong mọi cổng logic (gọi là *trễ lan truyền* (*propagation delay*)). Việc ta làm là lấy một tín hiệu đầu vào và tách nó thành hai đường, rồi đặt một cổng hay một chuỗi cổng vào một trong các đường tín hiệu đó chỉ để làm trễ nó một chút, rồi cho cả tín hiệu gốc lẫn bản bị trễ của nó vào một cổng hai đầu vào (two-input), cổng này xuất ra tín hiệu cao trong khoảnh khắc ngắn mà tín hiệu bị trễ chưa kịp bắt theo thay đổi từ thấp lên cao (low-to-high) của tín hiệu không bị trễ (non-delayed). Một mạch ví dụ để tạo một xung clock khi tín hiệu đầu vào chuyển từ thấp lên cao (low-to-high) được trình bày ở đây:

![](images/p322_1.png)

Mạch này có thể được chuyển thành mạch phát hiện xung sườn âm (negative-edge) chỉ bằng cách đổi cổng cuối cùng từ AND sang NOR:

![](images/p322_2.png)

Giờ ta đã biết cách làm một bộ phát hiện xung, ta có thể cho thấy nó được nối vào đầu vào enable của một latch để biến latch thành flip-flop. Trong trường hợp này, mạch là một flip-flop S-R:

![](images/p322_3.png)

Chỉ khi tín hiệu clock (C) đang chuyển từ thấp lên cao thì mạch mới đáp ứng với các đầu vào S và R. Với bất kỳ điều kiện nào khác của tín hiệu clock (”x”), mạch sẽ bị chốt.

Phiên bản ladder logic của flip-flop S-R được trình bày ở đây:

![](images/p323_1.png)

Tiếp điểm relay CR<sub>3</sub> trong sơ đồ ladder thay thế cho tiếp điểm E cũ trong mạch latch S-R, và chỉ đóng trong thời gian ngắn khi cả C đóng lẫn tiếp điểm trễ thời gian (time-delay) TR<sub>1</sub> đóng. Trong cả hai trường hợp (mạch cổng hay mạch ladder), ta thấy các đầu vào S và R không có tác dụng trừ khi C đang chuyển từ trạng thái thấp (0) lên cao (1). Ngoài ra, các đầu ra của flip-flop chốt ở trạng thái trước đó của chúng.

Cần lưu ý rằng trạng thái không hợp lệ của flip-flop S-R chỉ được duy trì trong khoảng thời gian ngắn mà mạch phát hiện xung cho phép latch được kích hoạt. Sau khi khoảng thời gian ngắn đó trôi qua, các đầu ra sẽ chốt vào trạng thái set hoặc reset. Một lần nữa, vấn đề *điều kiện chạy đua* lại xuất hiện. Không có tín hiệu enable, trạng thái đầu ra không hợp lệ không thể được duy trì. Tuy nhiên, các trạng thái ”chốt” hợp lệ của multivibrator – set và reset – loại trừ lẫn nhau. Vì vậy, hai cổng của mạch multivibrator sẽ ”chạy đua” với nhau để giành ưu thế, và cổng nào đạt trạng thái đầu ra cao trước sẽ ”thắng.”

Ký hiệu khối của các flip-flops hơi khác so với ký hiệu của các latch tương ứng:

![](images/p324_1.png)

Ký hiệu tam giác cạnh đầu vào clock cho ta biết đây là các thiết bị kích theo sườn (edge-triggered), và do đó đây là các flip-flops chứ không phải latch. Các ký hiệu trên là kích theo sườn dương (edge-triggered): nghĩa là chúng ”clock” ở sườn lên (chuyển từ thấp lên cao (low-to-high)) của tín hiệu clock. Các thiết bị kích theo sườn âm (edge-triggered) được ký hiệu bằng một bong bóng trên đường đầu vào clock:

![](images/p324_2.png)

Cả hai flip-flops trên sẽ ”clock” ở sườn xuống (chuyển từ cao xuống thấp (high-to-low)) của tín hiệu clock.

- **ÔN TẬP:**
- Một *flip-flop* là một mạch latch có mạch ”phát hiện xung” nối vào đầu vào enable (E), để nó chỉ được cho phép trong một khoảnh khắc ngắn ở sườn lên hoặc sườn xuống của xung clock.
- Mạch phát hiện xung có thể được làm từ relay trễ thời gian (time-delay) cho các ứng dụng ladder logic, hoặc từ các cổng bán dẫn (tận dụng hiện tượng *trễ lan truyền* (*propagation delay*)).

## 10.6 Flip-flop J-K (J-K flip-flop)

Một biến thể khác thuộc chủ đề multivibrator hai trạng thái bền (bistable) là flip-flop J-K. Về cơ bản, đây là một phiên bản sửa đổi của flip-flop S-R không có trạng thái đầu ra ”không hợp lệ” hay ”bất hợp lệ” nào. Hãy xem kỹ sơ đồ sau để thấy điều này được thực hiện thế nào:

![](images/p324_3.png)

Những gì trước đây là đầu vào S và R giờ được gọi lần lượt là đầu vào J và K. Các cổng AND hai đầu vào (two-input) cũ đã được thay bằng cổng AND ba đầu vào (3-input), và đầu vào thứ ba của mỗi cổng nhận hồi tiếp từ các đầu ra Q và not-Q. Điều này giúp ta cho phép đầu vào J chỉ có tác dụng khi mạch đang ở reset, và cho phép đầu vào K chỉ có tác dụng khi mạch đang ở set. Nói cách khác, hai đầu vào được *khoá liên động* (*interlocked*), dùng một thuật ngữ của logic relay, để chúng không thể cùng được kích hoạt đồng thời. Nếu mạch đang ”set”, đầu vào J bị chặn bởi trạng thái 0 của not-Q qua cổng AND dưới; nếu mạch đang ”reset”, đầu vào K bị chặn bởi trạng thái 0 của Q qua cổng AND trên.

Tuy nhiên, khi cả hai đầu vào J và K đều là 1, một điều độc đáo xảy ra. Nhờ tác động chặn có chọn lọc của các cổng AND ba đầu vào (3-input) đó, trạng thái ”set” chặn đầu vào J nên flip-flop hoạt động như thể J=0 trong khi K=1, dù thực tế cả hai đều là 1. Ở xung clock tiếp theo, các đầu ra sẽ chuyển (”đảo trạng thái” (”toggle”)) từ set (Q=1 và not-Q=0) sang reset (Q=0 và not-Q=1). Ngược lại, trạng thái ”reset” chặn đầu vào K nên flip-flop hoạt động như thể J=1 và K=0 dù thực tế cả hai đều là 1. Xung clock tiếp theo lại đảo trạng thái mạch từ reset sang set.

Hãy xem bạn có theo được trình tự logic này với ladder logic tương đương của flip-flop J-K không:

![](images/p325_1.png)

Kết quả cuối cùng là trạng thái ”không hợp lệ” của flip-flop S-R bị loại bỏ (cùng với điều kiện chạy đua mà nó gây ra) và ta có thêm một tính năng hữu ích: khả năng đảo trạng thái giữa hai trạng thái đầu ra (hai trạng thái bền) theo mỗi lần chuyển của tín hiệu đầu vào clock.

Không có thứ gọi là latch J-K, chỉ có các flip-flops J-K. Không có việc kích theo sườn (edge-triggering) của đầu vào clock, mạch sẽ liên tục đảo trạng thái giữa hai trạng thái đầu ra khi cả J và K được giữ ở mức cao (1), biến nó thành một thiết bị không trạng thái bền (astable) thay vì hai trạng thái bền (bistable) trong tình huống đó. Nếu ta muốn giữ hoạt động hai trạng thái bền cho mọi tổ hợp trạng thái đầu vào, ta *phải* dùng kích theo sườn (edge-triggering) để nó chỉ đảo trạng thái khi ta bảo nó, từng bước (xung clock) một.

Ký hiệu khối của flip-flop J-K bớt đáng sợ hơn rất nhiều so với mạch bên trong của nó, và giống như các flip-flops S-R và D, các flip-flops J-K có hai loại theo clock (kích theo sườn âm và sườn dương (edge-triggered)):

![](images/p326_1.png)

- **ÔN TẬP:**
- Một flip-flop J-K không gì khác hơn là một flip-flop S-R được thêm một lớp hồi tiếp. Hồi tiếp này cho phép có chọn lọc một trong hai đầu vào set/reset để chúng không thể cùng mang tín hiệu tích cực tới mạch multivibrator, nhờ đó loại bỏ điều kiện không hợp lệ.
- Khi cả hai đầu vào J và K được kích hoạt, và đầu vào clock nhận một xung, các đầu ra (Q và not-Q) sẽ hoán đổi trạng thái. Nghĩa là, mạch sẽ *đảo trạng thái* (*toggle*) từ trạng thái set sang trạng thái reset, hoặc ngược lại.

## 10.7 Đầu vào bất đồng bộ của flip-flop

Các đầu vào dữ liệu bình thường của một flip flop (D, S và R, hay J và K) được gọi là các đầu vào *đồng bộ* (*synchronous*) vì chúng chỉ có tác dụng lên các đầu ra (Q và not-Q) theo nhịp, hay đồng bộ, với các lần chuyển của tín hiệu clock. Các đầu vào bổ sung mà bây giờ tôi muốn bạn chú ý được gọi là *bất đồng bộ* (*asynchronous*) vì chúng có thể set hoặc reset flip-flop bất kể trạng thái của tín hiệu clock. Thông thường, chúng được gọi là *preset* (đặt trước) và *clear* (xoá):

![](images/p326_2.png)

Khi đầu vào preset được kích hoạt, flip-flop sẽ được set (Q=1, not-Q=0) bất kể bất kỳ đầu vào đồng bộ nào hay clock. Khi đầu vào clear được kích hoạt, flip-flop sẽ được reset (Q=0, not-Q=1), bất kể bất kỳ đầu vào đồng bộ nào hay clock. Vậy điều gì xảy ra nếu cả hai đầu vào preset và clear được kích hoạt? Bất ngờ chưa: ta có một trạng thái không hợp lệ ở đầu ra, khi Q và not-Q về cùng một trạng thái, giống như người bạn cũ của ta, latch S-R! Đầu vào preset và clear được dùng khi nhiều flip-flops được ghép lại với nhau để thực hiện một chức năng trên một word nhị phân nhiều bit (multi-bit), và cần một đường duy nhất để set hoặc reset tất cả chúng cùng lúc.

Các đầu vào bất đồng bộ, cũng như đầu vào đồng bộ, có thể được thiết kế để tích cực mức cao (active-high) hoặc tích cực mức thấp (active-low). Nếu chúng tích cực mức thấp (active-low), sẽ có một bong bóng đảo ở chân đầu vào đó trên ký hiệu khối, giống như các đầu vào clock kích theo sườn âm (edge-trigger).

![](images/p327_1.png)

Đôi khi các ký hiệu ”PRE” và ”CLR” sẽ được trình bày với các vạch đảo phía trên, để biểu thị thêm logic âm của các đầu vào này:

![](images/p327_2.png)

- **ÔN TẬP:**
- Các đầu vào *bất đồng bộ* (*asynchronous*) trên một flip-flop có quyền điều khiển các đầu ra (Q và not-Q) bất kể trạng thái đầu vào clock.
- Các đầu vào này được gọi là *preset* (PRE) và *clear* (CLR). Đầu vào preset đưa flip-flop về trạng thái set, còn đầu vào clear đưa nó về trạng thái reset.
- Có thể đưa các đầu ra của flip-flop J-K về điều kiện không hợp lệ bằng các đầu vào bất đồng bộ, vì mọi hồi tiếp bên trong mạch multivibrator đều bị lấn át.

## 10.8 Multivibrator một trạng thái bền (monostable)

Ta đã thấy một ví dụ về multivibrator một trạng thái bền (monostable) được sử dụng: bộ phát hiện xung dùng trong mạch của các flip-flops, để cho phép phần latch trong một thời gian ngắn khi tín hiệu đầu vào clock chuyển từ thấp lên cao hoặc từ cao xuống thấp. Bộ phát hiện xung được xếp vào loại multivibrator một trạng thái bền vì nó chỉ có *một* trạng thái ổn định. Khi nói *ổn định*, tôi muốn nói đến một trạng thái đầu ra mà thiết bị có thể chốt hay giữ mãi mãi, không cần tác động từ bên ngoài. Một latch hay flip-flop, là thiết bị hai trạng thái bền, có thể giữ ở trạng thái ”set” hoặc ”reset” trong một khoảng thời gian không xác định. Một khi đã được set hay reset, nó sẽ tiếp tục chốt ở trạng thái đó trừ khi được một đầu vào bên ngoài yêu cầu thay đổi. Ngược lại, một thiết bị một trạng thái bền chỉ có thể giữ vô thời hạn ở một trạng thái cụ thể. Trạng thái kia của nó chỉ có thể được giữ tạm thời khi được kích bởi một đầu vào bên ngoài.

Một hình ảnh tương tự cơ khí của thiết bị một trạng thái bền là switch nút nhấn tiếp điểm nhả tay, có lò xo đưa trở về (spring-returns) vị trí bình thường (ổn định) khi thôi ấn lên bộ phận tác động của nút. Tương tự, một switch tường tiêu chuẩn (switch gạt), như loại dùng để bật tắt đèn trong nhà, là một thiết bị hai trạng thái bền. Nó có thể chốt ở một trong hai chế độ: bật hoặc tắt.

Mọi multivibrator một trạng thái bền đều là thiết bị *định thời*. Nghĩa là, trạng thái đầu ra không ổn định của chúng sẽ chỉ giữ trong một khoảng thời gian tối thiểu nhất định trước khi trở về trạng thái ổn định. Với các mạch một trạng thái bền bán dẫn, chức năng định thời này thường được thực hiện bằng resistor và tụ điện, tận dụng tốc độ nạp theo hàm mũ của mạch RC. Một bộ so sánh (comparator) thường được dùng để so sánh điện áp trên tụ đang nạp (hay xả) với một điện áp tham chiếu ổn định, và đầu ra bật/tắt của bộ so sánh được dùng làm tín hiệu logic. Với ladder logic, độ trễ thời gian được thực hiện bằng relay trễ thời gian (time-delay), có thể được chế tạo bằng mạch bán dẫn/RC như vừa đề cập, hoặc bằng các cơ cấu trễ cơ khí cản trở chuyển động tức thời của phần ứng relay. Hãy để ý thiết kế và hoạt động của mạch phát hiện xung trong ladder logic:

![](images/p328_1.png)

Bất kể tín hiệu đầu vào ở mức cao (1) bao lâu, đầu ra chỉ ở mức cao trong đúng 1 giây, rồi trở về trạng thái thấp bình thường (ổn định).

Với một số ứng dụng, cần có một thiết bị một trạng thái bền xuất ra xung dài hơn xung đầu vào kích nó. Hãy xét mạch ladder logic sau:

![](images/p329_1.png)

Khi tiếp điểm đầu vào đóng, tiếp điểm TD<sub>1</sub> đóng ngay lập tức, và giữ đóng trong 10 giây sau khi tiếp điểm đầu vào mở. Bất kể xung đầu vào ngắn đến đâu, đầu ra vẫn ở mức cao (1) đúng 10 giây sau khi đầu vào xuống thấp trở lại. Loại multivibrator một trạng thái bền này được gọi là *one-shot* (mạch một xung). Cụ thể hơn, đó là one-shot *có thể kích lại* (*retriggerable*), vì việc định thời bắt đầu sau khi đầu vào xuống trạng thái thấp, nghĩa là nhiều xung đầu vào cách nhau dưới 10 giây sẽ duy trì một đầu ra cao liên tục:

![](images/p329_2.png)

Một ứng dụng của one-shot có thể kích lại là làm bộ chống nảy cho một tiếp điểm cơ khí đơn. Như bạn có thể thấy từ giản đồ thời gian trên, đầu ra sẽ vẫn cao bất chấp sự ”nảy” của tín hiệu đầu vào từ một switch cơ khí. Tất nhiên, trong một mạch chống nảy switch thực tế (real-life), có lẽ bạn sẽ muốn dùng độ trễ thời gian ngắn hơn nhiều so với 10 giây, vì bạn chỉ cần ”chống nảy” các xung trong dải mili giây.

![](images/p330_1.png)

Nếu ta chỉ muốn một xung định thời 10 giây ở đầu ra của một mạch logic relay, *bất kể* ta nhận được bao nhiêu xung đầu vào hay chúng kéo dài (long-lived) bao lâu thì sao? Trong trường hợp đó, ta sẽ phải ghép một mạch phát hiện xung (pulse-detector) với mạch trễ thời gian one-shot có thể kích lại, như thế này:

![](images/p330_2.png)

Relay trễ thời gian TD<sub>1</sub> cung cấp một xung ”bật” cho cuộn dây relay trễ thời gian TD<sub>2</sub> trong một khoảnh khắc ngắn tuỳ ý (trong mạch này, ít nhất 0.5 giây mỗi lần tiếp điểm đầu vào được tác động). Ngay khi TD<sub>2</sub> có điện, tiếp điểm TD<sub>2</sub> thường đóng (normally-closed), đóng có định thời (timed-closed) mắc nối tiếp với nó ngăn cuộn dây TD<sub>2</sub> có điện lại (re-energized) chừng nào nó còn đang định thời (10 giây). Điều này thực chất làm nó không đáp ứng với bất kỳ lần tác động nào nữa của switch đầu vào trong khoảng thời gian 10 giây đó.

Chỉ sau khi TD<sub>2</sub> hết thời gian định thời thì tiếp điểm TD<sub>2</sub> thường đóng (normally-closed), đóng có định thời (timed-closed) mắc nối tiếp với nó mới cho phép cuộn dây TD<sub>2</sub> có điện trở lại. Loại one-shot này được gọi là one-shot *không thể kích lại* (*nonretriggerable*).

Multivibrator One-shot, cả loại có thể kích lại lẫn không thể kích lại, được ứng dụng rộng rãi trong công nghiệp để kích hoạt còi báo và điều khiển trình tự máy, nơi một tín hiệu đầu vào ngắt quãng tạo ra một tín hiệu đầu ra có thời gian định sẵn.

- **ÔN TẬP:**
- Multivibrator *một trạng thái bền* (*monostable*) chỉ có một trạng thái đầu ra ổn định. Trạng thái đầu ra kia chỉ có thể được duy trì tạm thời.
- Multivibrator một trạng thái bền, đôi khi được gọi là *one-shots*, có hai loại cơ bản: *có thể kích lại* (*retriggerable*) và *không thể kích lại* (*nonretriggerable*).
- Mạch One-shot có thời gian cài đặt rất ngắn có thể được dùng để *chống nảy* (*debounce*) các tín hiệu ”bẩn” do tiếp điểm switch cơ khí tạo ra.
