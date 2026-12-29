# Chương 11: MẠCH TUẦN TỰ (SEQUENTIAL CIRCUITS)

**\*\*\* CHƯA HOÀN THÀNH (INCOMPLETE) \*\*\***

## 11.1 Dãy đếm nhị phân

Nếu ta xem xét một dãy đếm nhị phân bốn bit (four-bit) từ 0000 tới 1111, sẽ thấy rõ một khuôn mẫu xác định trong các ”dao động” của các bit giữa 0 và 1:

![](images/p333_1.png)

Hãy để ý cách bit có trọng số nhỏ nhất (LSB) đảo trạng thái giữa 0 và 1 ở mọi bước trong dãy đếm, trong khi mỗi bit tiếp theo đảo trạng thái ở tần số bằng một nửa (one-half) tần số của bit trước nó. Bit có trọng số lớn nhất (MSB) chỉ đảo trạng thái một lần trong toàn bộ dãy đếm mười sáu bước (sixteen-step): tại lần chuyển giữa 7 (0111) và 8 (1000).

Nếu ta muốn thiết kế một mạch digital để ”đếm” nhị phân bốn bit (four-bit), tất cả những gì ta phải làm là thiết kế một chuỗi mạch chia tần, mỗi mạch chia tần số của một xung sóng vuông (square-wave) cho hệ số 2:

![](images/p333_2.png)

Các flip-flops J-K rất phù hợp cho nhiệm vụ này, vì chúng có khả năng ”đảo” trạng thái đầu ra theo lệnh của xung clock khi cả hai đầu vào J và K được đưa lên ”cao” (1):

![](images/p334_1.png)

Nếu ta coi hai tín hiệu (A và B) trong mạch này biểu diễn hai bit của một số nhị phân, tín hiệu A là LSB và tín hiệu B là MSB, ta thấy dãy đếm bị ngược: từ 11 tới 10 tới 01 tới 00 rồi lại về 11. Dù nó có thể không đếm theo chiều ta đã giả định, ít ra nó cũng đếm!

Các mục sau tìm hiểu các loại mạch bộ đếm khác nhau, tất cả đều được làm bằng các flip-flops J-K, và tất cả đều dựa trên việc tận dụng chế độ hoạt động đảo trạng thái (toggle) của flip-flop đó.

- **ÔN TẬP:**
- Các dãy đếm nhị phân tuân theo khuôn mẫu chia tần theo quãng tám: tần số dao động của mỗi bit, từ LSB tới MSB, tuân theo khuôn mẫu chia đôi (divide-by-two). Nói cách khác, LSB sẽ dao động ở tần số cao nhất, tiếp theo là bit kế tiếp ở tần số bằng một nửa (one-half) tần số của LSB, và bit kế tiếp nữa ở tần số bằng một nửa (one-half) tần số của bit trước nó, v.v.
- Có thể xây dựng các mạch ”đếm” theo dãy nhị phân, dùng các flip-flops J-K đặt ở chế độ ”đảo trạng thái” (”toggle”).

## 11.2 Bộ đếm bất đồng bộ

Ở mục trước, ta đã thấy một mạch dùng một flip-flop J-K đếm ngược theo dãy nhị phân hai bit (two-bit), từ 11 tới 10 tới 01 tới 00. Vì sẽ đáng mong muốn có một mạch có thể đếm *tiến* chứ không chỉ đếm lùi, nên đáng xem lại một dãy đếm tiến và tìm thêm các khuôn mẫu có thể chỉ ra cách xây dựng mạch như vậy.

Vì ta biết rằng các dãy đếm nhị phân tuân theo khuôn mẫu chia tần theo quãng tám (hệ số 2), và các multivibrator flip-flop J-K đặt ở chế độ ”đảo trạng thái” có khả năng thực hiện kiểu chia tần này, ta có thể hình dung một mạch gồm vài flip-flops J-K, mắc nối tầng để tạo ra bốn bit đầu ra. Vấn đề chính đặt ra cho ta là xác định *cách* nối các flip-flops này với nhau để chúng đảo trạng thái đúng lúc nhằm tạo ra dãy nhị phân đúng. Hãy xem xét dãy đếm nhị phân sau, chú ý đến các khuôn mẫu đi trước sự ”đảo trạng thái” của một bit giữa 0 và 1:

![](images/p335_1.png)

Lưu ý rằng mỗi bit trong dãy bốn bit (four-bit) này đảo trạng thái khi bit trước nó (bit có trọng số nhỏ hơn, hay trọng số vị trí (place-weight) nhỏ hơn) đảo trạng thái theo một chiều cụ thể: từ 1 xuống 0. Các mũi tên nhỏ chỉ ra những điểm trong dãy mà một bit đảo trạng thái, đầu mũi tên chỉ vào bit trước đang chuyển từ trạng thái ”cao” (1) xuống trạng thái ”thấp” (0):

![](images/p335_2.png)

Bắt đầu với bốn flip-flops J-K được nối sao cho luôn ở chế độ ”đảo trạng thái”, ta cần xác định cách nối các đầu vào clock sao cho mỗi bit tiếp theo đảo trạng thái khi bit trước nó chuyển từ 1 xuống 0. Đầu ra Q của mỗi flip-flop sẽ đóng vai trò các bit nhị phân tương ứng của số đếm bốn bit (four-bit) cuối cùng:

![](images/p336_1.png)

Nếu ta dùng các flip-flops kích theo sườn âm (negative-edge) (có ký hiệu bong bóng trên đầu vào clock), ta có thể đơn giản nối đầu vào clock của mỗi flip-flop vào đầu ra Q của flip-flop trước nó, để khi bit trước nó đổi từ 1 xuống 0, ”sườn xuống” của tín hiệu đó sẽ ”clock” flip-flop tiếp theo để đảo trạng thái bit tiếp theo:

![](images/p336_2.png)

Mạch này sẽ cho ra các dạng sóng đầu ra sau, khi được ”clock” bởi một nguồn xung lặp lại từ một bộ dao động:

![](images/p336_3.png)

Flip-flop thứ nhất (flip-flop có đầu ra Q<sub>0</sub>) có đầu vào clock kích theo sườn dương (positive-edge), nên nó đảo trạng thái ở mỗi sườn lên của tín hiệu clock. Hãy để ý cách tín hiệu clock trong ví dụ này có chu kỳ làm việc nhỏ hơn 50%. Tôi trình bày tín hiệu theo cách này nhằm minh hoạ rằng tín hiệu clock không cần đối xứng vẫn có được các bit đầu ra tin cậy, ”sạch” trong dãy nhị phân bốn bit (four-bit) của ta. Trong mạch flip-flop đầu tiên trình bày ở chương này, tôi đã dùng chính tín hiệu clock làm một trong các bit đầu ra. Tuy nhiên, đây là một thực hành tồi trong thiết kế bộ đếm, vì nó bắt buộc phải dùng tín hiệu sóng vuông có chu kỳ làm việc 50% (thời gian ”cao” = thời gian ”thấp”) để có được dãy đếm mà mỗi bước đều dừng trong cùng một khoảng thời gian. Tuy nhiên, dùng một flip-flop J-K cho mỗi bit đầu ra giải phóng ta khỏi yêu cầu phải có tín hiệu clock đối xứng, cho phép dùng gần như bất kỳ loại dạng sóng cao/thấp nào để tăng dãy đếm.

Như tất cả các mũi tên khác trong giản đồ xung cho thấy, mỗi bit đầu ra tiếp theo được đảo trạng thái bởi tác động của bit trước đó chuyển từ ”cao” (1) xuống ”thấp” (0). Đây là khuôn mẫu cần thiết để tạo một dãy đếm ”lên”.

Một giải pháp ít hiển nhiên hơn để tạo dãy ”lên” bằng các flip-flops kích theo sườn dương (positive-edge) là ”clock” mỗi flip-flop bằng đầu ra Q’ của flip-flop trước đó thay vì đầu ra Q. Vì đầu ra Q’ luôn ở trạng thái ngược hẳn với đầu ra Q trên một flip-flop J-K (loại flip-flop này không có trạng thái không hợp lệ), một lần chuyển từ cao xuống thấp (high-to-low) trên đầu ra Q sẽ đi kèm một lần chuyển từ thấp lên cao (low-to-high) trên đầu ra Q’. Nói cách khác, mỗi lần đầu ra Q của một flip-flop chuyển từ 1 xuống 0, đầu ra Q’ của cùng flip-flop đó sẽ chuyển từ 0 lên 1, cung cấp xung clock đi lên (positive-going) mà ta cần để đảo trạng thái một flip-flop kích theo sườn dương (positive-edge) vào đúng lúc:

![](images/p337_1.png)

Một cách ta có thể mở rộng khả năng của một trong hai mạch bộ đếm này là coi các đầu ra Q’ như một bộ bốn bit nhị phân khác. Nếu xem xét giản đồ xung của mạch như vậy, ta thấy các đầu ra Q’ tạo ra một dãy đếm *xuống* (*down*-counting), còn các đầu ra Q tạo ra một dãy đếm *lên* (*up*-counting):

![](images/p338_1.png)

Đáng tiếc là tất cả các mạch bộ đếm trình bày đến giờ đều có chung một vấn đề: hiệu ứng *gợn* (*ripple*). Hiệu ứng này thấy ở một số loại mạch cộng nhị phân và mạch chuyển đổi dữ liệu, và do các độ trễ lan truyền tích luỹ giữa các cổng mắc nối tầng. Khi đầu ra Q của một flip-flop chuyển từ 1 xuống 0, nó ra lệnh cho flip-flop tiếp theo đảo trạng thái. Nếu lần đảo trạng thái của flip-flop tiếp theo là một lần chuyển từ 1 xuống 0, nó cũng sẽ ra lệnh cho flip-flop sau nó đảo trạng thái, và cứ thế. Tuy nhiên, vì luôn có một chút trễ lan truyền giữa lệnh đảo trạng thái (xung clock) và đáp ứng đảo trạng thái thực sự (các đầu ra Q và Q’ đổi trạng thái), mọi flip-flops phía sau cần đảo trạng thái sẽ đảo trạng thái một khoảng thời gian *sau khi* flip-flop đầu tiên đã đảo. Do đó, khi nhiều bit đảo trạng thái trong một dãy đếm nhị phân, chúng sẽ không đảo trạng thái cùng một lúc một cách chính xác:

![](images/p339_1.png)

Như bạn có thể thấy, càng nhiều bit đảo trạng thái theo một xung clock thì thời gian trễ tích luỹ từ LSB tới MSB càng nghiêm trọng. Khi một xung clock xảy ra tại một điểm chuyển như vậy (chẳng hạn, ở lần chuyển từ 0111 sang 1000), các bit đầu ra sẽ ”gợn” lần lượt từ LSB tới MSB, khi mỗi bit tiếp theo đảo trạng thái và ra lệnh cho bit tiếp theo cũng đảo trạng thái, với một chút trễ lan truyền giữa mỗi lần đảo bit. Nếu xem cận cảnh (close-up) hiệu ứng này trong lần chuyển từ 0111 sang 1000, ta có thể thấy sẽ có các số đếm đầu ra *sai* được tạo ra trong khoảng thời gian ngắn mà hiệu ứng ”gợn” diễn ra:

![](images/p339_2.png)

Thay vì chuyển gọn gàng từ đầu ra ”0111” sang đầu ra ”1000”, mạch bộ đếm sẽ gợn rất nhanh từ 0111 sang 0110 sang 0100 sang 0000 sang 1000, hay từ 7 sang *6* sang *4* sang *0* rồi sang 8. Hành vi này đem lại cho mạch bộ đếm cái tên *bộ đếm gợn* (*ripple counter*), hay *bộ đếm bất đồng bộ* (*asynchronous counter*).

Trong nhiều ứng dụng, hiệu ứng này có thể chấp nhận được, vì sự gợn diễn ra rất, rất nhanh (độ rộng của các độ trễ đã được phóng đại ở đây để giúp hiểu các hiệu ứng). Chẳng hạn, nếu tất cả những gì ta muốn làm là điều khiển một dãy diode phát quang (light-emitting diode, LED) bằng các đầu ra của bộ đếm, sự gợn ngắn ngủi này sẽ hoàn toàn không gây hậu quả gì. Tuy nhiên, nếu ta muốn dùng bộ đếm này để điều khiển các đầu vào ”select” (chọn) của một bộ dồn kênh, đánh chỉ số cho một con trỏ memory trong mạch vi xử lý (máy tính), hay thực hiện một nhiệm vụ nào khác mà đầu ra sai có thể gây lỗi giả, thì nó sẽ không chấp nhận được. Có một cách dùng loại mạch bộ đếm này trong các ứng dụng nhạy với các đầu ra sai do gợn tạo ra (ripple-generated), và nó liên quan đến một nguyên lý gọi là *strobing* (lấy mẫu theo xung chọn).

Hầu hết các mạch giải mã và dồn kênh đều được trang bị ít nhất một đầu vào gọi là ”enable.” (Các) đầu ra của mạch như vậy chỉ tích cực khi đầu vào enable được kích hoạt. Ta có thể dùng đầu vào enable này để *strobe* mạch nhận đầu ra của bộ đếm gợn, sao cho nó bị vô hiệu hoá (và do đó không đáp ứng với đầu ra bộ đếm) trong khoảng thời gian ngắn mà các đầu ra bộ đếm có thể đang gợn, và chỉ được cho phép khi đã trôi qua đủ thời gian kể từ xung clock cuối cùng để mọi sự gợn đã dừng hẳn. Trong hầu hết các trường hợp, tín hiệu strobe có thể chính là xung clock điều khiển mạch bộ đếm:

![](images/p340_1.png)

Với đầu vào Enable tích cực mức thấp (active-low), mạch nhận sẽ đáp ứng với số đếm nhị phân của mạch bộ đếm bốn bit (four-bit) chỉ khi tín hiệu clock ở mức ”thấp.” Ngay khi xung clock lên ”cao,” mạch nhận thôi đáp ứng với đầu ra của mạch bộ đếm. Vì mạch bộ đếm kích theo sườn dương (positive-edge) (do đầu vào clock của flip-flop *thứ nhất* quyết định), mọi hoạt động đếm diễn ra ở lần chuyển từ thấp lên cao (low-to-high) của tín hiệu clock, nghĩa là mạch nhận sẽ bị vô hiệu hoá ngay trước khi có bất kỳ lần đảo trạng thái nào xảy ra trên bốn bit đầu ra của mạch bộ đếm. Mạch nhận sẽ không được cho phép cho đến khi tín hiệu clock trở về trạng thái thấp, lúc đó hẳn đã đủ lâu *sau khi* mọi sự gợn đã dừng để ”an toàn” cho phép số đếm mới tác động lên mạch nhận. Thông số then chốt ở đây là thời gian ”cao” của tín hiệu clock: nó phải dài ít nhất bằng chu kỳ gợn tối đa dự kiến của mạch bộ đếm. Nếu không, tín hiệu clock sẽ cho phép mạch nhận quá sớm, khi vẫn còn đang có gợn.

Một nhược điểm khác của mạch bộ đếm bất đồng bộ, hay bộ đếm gợn, là tốc độ hạn chế. Trong khi mọi mạch cổng đều bị giới hạn về tần số tín hiệu tối đa, thiết kế mạch bộ đếm bất đồng bộ còn làm vấn đề này trầm trọng thêm do khiến các độ trễ lan truyền cộng dồn. Do đó, ngay cả khi dùng strobing ở mạch nhận, một mạch bộ đếm bất đồng bộ không thể được clock ở tần số cao hơn tần số cho phép độ trễ lan truyền tích luỹ lớn nhất có thể trôi qua hẳn trước xung tiếp theo.

Giải pháp cho vấn đề này là một mạch bộ đếm tránh hẳn hiện tượng gợn. Mạch bộ đếm như vậy sẽ loại bỏ nhu cầu thiết kế tính năng ”strobing” vào bất kỳ mạch digital nào dùng đầu ra bộ đếm làm đầu vào, và cũng sẽ có tốc độ hoạt động cao hơn nhiều so với mạch bất đồng bộ tương đương. Thiết kế mạch bộ đếm này là chủ đề của mục tiếp theo.

- **ÔN TẬP:**
- Một bộ đếm ”lên” có thể được làm bằng cách nối các đầu vào clock của các flip-flops J-K kích theo sườn dương (positive-edge) vào các đầu ra Q’ của các flip-flops trước đó. Một cách khác là dùng các flip-flops kích theo sườn âm (negative-edge), nối các đầu vào clock vào các đầu ra Q của các flip-flops trước đó. Trong cả hai trường hợp, các đầu vào J và K của tất cả các flip-flops được nối vào V<sub>cc</sub> hoặc V<sub>dd</sub> để luôn ở mức ”cao.”
- Các mạch bộ đếm làm từ các flip-flops J-K mắc nối tầng, trong đó mỗi đầu vào clock nhận xung từ đầu ra của flip-flop trước đó, luôn luôn có *hiệu ứng gợn* (*ripple effect*), khi các số đếm đầu ra sai được tạo ra giữa một số bước của dãy đếm. Các loại mạch bộ đếm này được gọi là *bộ đếm bất đồng bộ* (*asynchronous counters*), hay *bộ đếm gợn* (*ripple counters*).
- *Strobing* là một kỹ thuật áp dụng cho các mạch nhận đầu ra của bộ đếm bất đồng bộ (gợn), để các số đếm sai tạo ra trong thời gian gợn sẽ không gây tác hại. Về cơ bản, đầu vào *enable* của mạch như vậy được nối vào xung clock của bộ đếm sao cho nó chỉ được cho phép khi các đầu ra bộ đếm không thay đổi, và sẽ bị vô hiệu hoá trong những khoảng thời gian các đầu ra bộ đếm thay đổi, khi xảy ra gợn.

## 11.3 Bộ đếm đồng bộ

*Bộ đếm đồng bộ* (*synchronous counter*), trái với *bộ đếm bất đồng bộ* (*asynchronous counter*), là bộ đếm có các bit đầu ra đổi trạng thái đồng thời, không có gợn. Cách duy nhất ta có thể xây dựng mạch bộ đếm như vậy từ các flip-flops J-K là nối tất cả các đầu vào clock với nhau, để mọi flip-flop nhận chính xác cùng một xung clock vào chính xác cùng một thời điểm:

![](images/p342_1.png)

Giờ câu hỏi là, ta làm gì với các đầu vào J và K? Ta biết rằng ta vẫn phải duy trì cùng khuôn mẫu tần số chia đôi (divide-by-two) để đếm theo dãy nhị phân, và khuôn mẫu này đạt được tốt nhất bằng cách dùng chế độ ”đảo trạng thái” của flip-flop, nên rõ ràng các đầu vào J và K phải cùng ở mức ”cao” (vào những lúc nhất định). Tuy nhiên, nếu ta đơn giản nối tất cả các đầu vào J và K vào đường dương của nguồn cấp như đã làm trong mạch bất đồng bộ, rõ ràng điều này sẽ không hoạt động vì tất cả các flip-flops sẽ đảo trạng thái cùng lúc: ở mỗi và mọi xung clock!

![](images/p342_2.png)

Hãy xem xét lại dãy đếm nhị phân bốn bit (four-bit), và xem có khuôn mẫu nào khác dự báo việc đảo trạng thái của một bit không. Thiết kế mạch bộ đếm bất đồng bộ dựa trên thực tế là mỗi lần đảo bit xảy ra cùng lúc bit trước đó đảo từ ”cao” xuống ”thấp” (từ 1 xuống 0). Vì trong mạch bộ đếm đồng bộ ta không thể clock việc đảo trạng thái của một bit dựa trên việc đảo trạng thái của bit trước đó (làm vậy sẽ tạo ra hiệu ứng gợn), ta phải tìm một khuôn mẫu khác trong dãy đếm có thể dùng để kích việc đảo trạng thái một bit:

Xem xét dãy đếm nhị phân bốn bit (four-bit), có thể thấy một khuôn mẫu dự báo khác. Hãy để ý rằng ngay trước khi một bit đảo trạng thái, mọi bit trước nó đều ở mức ”cao:”

![](images/p343_1.png)

Khuôn mẫu này cũng là thứ ta có thể tận dụng khi thiết kế mạch bộ đếm. Nếu ta cho phép mỗi flip-flop J-K đảo trạng thái dựa vào việc tất cả các đầu ra (Q) của các flip-flop trước có ở mức ”cao” hay không, ta có thể có được cùng dãy đếm như mạch bất đồng bộ mà không có hiệu ứng gợn, vì mỗi flip-flop trong mạch này sẽ được clock vào chính xác cùng một thời điểm:

![](images/p343_2.png)

Kết quả là một bộ đếm ”lên” *đồng bộ* bốn bit (four-bit). Các flip-flops bậc cao hơn (higher-order) đều được đặt sẵn sàng đảo trạng thái (cả hai đầu vào J và K ở mức ”cao”) nếu các đầu ra Q của tất cả các flip-flops trước đó đều ở mức ”cao.” Nếu không, các đầu vào J và K của flip-flop đó sẽ đều ở mức ”thấp,” đặt nó vào chế độ ”chốt”, ở đó nó sẽ duy trì trạng thái đầu ra hiện tại ở xung clock tiếp theo. Vì flip-flop thứ nhất (LSB) cần đảo trạng thái ở mỗi xung clock, các đầu vào J và K của nó được nối vào V<sub>cc</sub> hoặc V<sub>dd</sub>, ở đó chúng sẽ luôn ở mức ”cao”. Còn flip-flop kế tiếp chỉ cần ”nhận ra” đầu ra Q của flip-flop thứ nhất ở mức cao là được đặt sẵn sàng đảo trạng thái, nên không cần cổng AND. Tuy nhiên, các flip-flops còn lại chỉ nên được đặt sẵn sàng đảo trạng thái khi *tất cả* các bit đầu ra bậc thấp hơn (lower-order) đều ở mức ”cao,” vì thế cần các cổng AND.

Để làm một bộ đếm ”xuống” đồng bộ, ta cần xây dựng mạch để nhận ra các khuôn mẫu bit thích hợp dự báo mỗi trạng thái đảo trong khi đếm xuống. Chẳng có gì ngạc nhiên, khi xem xét dãy đếm nhị phân bốn bit (four-bit), ta thấy mọi bit trước đó đều ở mức ”thấp” trước một lần đảo trạng thái (đi theo dãy từ dưới lên trên):

![](images/p344_1.png)

Vì mỗi flip-flop J-K được trang bị đầu ra Q’ cũng như đầu ra Q, ta có thể dùng các đầu ra Q’ để cho phép chế độ đảo trạng thái trên mỗi flip-flop tiếp theo, vì mỗi Q’ sẽ ở mức ”cao” mỗi khi Q tương ứng ở mức ”thấp:”

![](images/p345_1.png)

Đẩy ý tưởng này đi thêm một bước, ta có thể xây dựng một mạch bộ đếm có thể chọn giữa chế độ đếm ”lên” và ”xuống” bằng cách có hai hàng cổng AND lần lượt phát hiện các điều kiện bit thích hợp cho dãy đếm ”lên” và dãy đếm ”xuống”, rồi dùng các cổng OR để kết hợp đầu ra các cổng AND đưa tới các đầu vào J và K của mỗi flip-flop tiếp theo:

![](images/p345_2.png)

Mạch này không phức tạp như thoạt trông. Đường đầu vào điều khiển Up/Down (Lên/Xuống) đơn giản cho phép chuỗi cổng AND phía trên hoặc phía dưới chuyển các đầu ra Q/Q’ tới các tầng flip-flops tiếp theo. Nếu đường điều khiển Up/Down ở mức ”cao,” các cổng AND phía trên được cho phép, và mạch hoạt động giống hệt mạch bộ đếm đồng bộ (”lên”) thứ nhất trình bày ở mục này. Nếu đường điều khiển Up/Down được đưa xuống ”thấp,” các cổng AND phía dưới được cho phép, và mạch hoạt động giống hệt mạch thứ hai (bộ đếm ”xuống”) trình bày ở mục này.

Để minh hoạ, đây là một sơ đồ cho thấy mạch ở chế độ đếm ”lên” (mọi phần mạch bị vô hiệu hoá được vẽ màu xám thay vì đen):

![](images/p346_1.png)

Đây là mạch ở chế độ đếm ”xuống”, với cùng màu xám biểu thị phần mạch bị vô hiệu hoá:

![](images/p346_2.png)

Mạch bộ đếm lên/xuống là những thiết bị rất hữu ích. Một ứng dụng phổ biến là trong điều khiển chuyển động máy, nơi các thiết bị gọi là *bộ mã hoá trục quay* (*rotary shaft encoders*) biến chuyển động quay cơ học thành một chuỗi xung điện, các xung này ”clock” một mạch bộ đếm để theo dõi tổng chuyển động:

![](images/p346_3.png)

Khi máy chuyển động, nó quay trục bộ mã hoá, làm thông và chắn chùm sáng giữa LED và phototransistor, nhờ đó tạo ra các xung clock để tăng mạch bộ đếm. Như vậy, bộ đếm tích phân, hay tích luỹ, tổng chuyển động của trục, đóng vai trò một chỉ báo điện tử về quãng đường máy đã di chuyển. Nếu tất cả những gì ta quan tâm là theo dõi tổng chuyển động, và không quan tâm đến các thay đổi về *chiều* chuyển động, cách bố trí này là đủ. Tuy nhiên, nếu ta muốn bộ đếm *tăng* theo một chiều chuyển động và *giảm* theo chiều chuyển động ngược lại, ta phải dùng một bộ đếm lên/xuống, và một mạch mã hoá/giải mã có khả năng phân biệt các chiều khác nhau.

Nếu ta thiết kế lại (re-design) bộ mã hoá để có hai bộ cặp LED/phototransistor, các cặp này được căn chỉnh sao cho tín hiệu đầu ra sóng vuông (square-wave) của chúng lệch pha nhau 90<sup>o</sup>, ta có cái gọi là bộ mã hoá *đầu ra vuông pha* (*quadrature output*) (từ ”quadrature” đơn giản chỉ sự cách nhau một góc 90<sup>o</sup>). Có thể làm một mạch phát hiện pha từ một flip-flop loại D (D-type), để phân biệt dãy xung theo chiều kim đồng hồ với dãy xung ngược chiều kim đồng hồ (counter-clockwise):

![](images/p347_1.png)

Khi bộ mã hoá quay theo chiều kim đồng hồ, sóng vuông (square-wave) của tín hiệu đầu vào ”D” sẽ sớm pha hơn sóng vuông (square-wave) đầu vào ”C”, nghĩa là đầu vào ”D” sẽ đã ở mức ”cao” khi ”C” chuyển từ ”thấp” lên ”cao,” do đó *set* flip-flop loại D (D-type) (đưa đầu ra Q lên ”cao”) ở mỗi xung clock. Đầu ra Q ”cao” đặt bộ đếm vào chế độ đếm ”Up” (Lên), và mọi xung clock mà clock nhận từ bộ mã hoá (từ một trong hai LED) sẽ làm tăng nó. Ngược lại, khi bộ mã hoá đổi chiều quay, đầu vào ”D” sẽ trễ pha sau dạng sóng đầu vào ”C”, nghĩa là nó sẽ ở mức ”thấp” khi dạng sóng ”C” chuyển từ ”thấp” lên ”cao,” buộc flip-flop loại D (D-type) vào trạng thái *reset* (đưa đầu ra Q xuống ”thấp”) ở mỗi xung clock. Tín hiệu ”thấp” này ra lệnh cho mạch bộ đếm giảm ở mỗi xung clock từ bộ mã hoá.

Mạch này, hay thứ gì đó rất giống nó, là trái tim của mọi mạch đo vị trí (position-measuring) dựa trên cảm biến mã hoá xung. Các ứng dụng như vậy rất phổ biến trong robot, điều khiển máy công cụ CNC, và các ứng dụng khác liên quan đến việc đo chuyển động cơ học thuận nghịch.

## 11.4 Modulus của bộ đếm

CHƯA HOÀN THÀNH

## 11.5 Máy trạng thái hữu hạn

Cho đến nay, mọi mạch được trình bày đều là mạch *tổ hợp* (*combinatorial*). Điều đó có nghĩa là đầu ra của nó chỉ phụ thuộc vào các đầu vào hiện tại. Các đầu vào trước đó của loại mạch này không có tác dụng gì lên đầu ra.

Tuy nhiên, có nhiều ứng dụng mà mạch của ta cần có ”memory”; cần nhớ các đầu vào trước đó và tính toán đầu ra theo chúng. Một mạch có đầu ra phụ thuộc không chỉ vào đầu vào hiện tại mà còn vào lịch sử của đầu vào được gọi là *mạch tuần tự* (*sequential circuit*).

Trong mục này ta sẽ học cách thiết kế và xây dựng các mạch tuần tự như vậy. Để thấy quy trình này hoạt động thế nào, ta sẽ dùng một ví dụ, dựa vào đó ta sẽ nghiên cứu chủ đề của mình.

Vậy giả sử ta có một trò chơi đố vui digital chạy theo clock và đọc đầu vào từ một nút nhấn tay. Tuy nhiên, ta muốn switch chỉ truyền một xung HIGH (CAO) duy nhất tới mạch. Nếu ta nối nút trực tiếp vào mạch trò chơi, nó sẽ truyền HIGH trong số chu kỳ clock ít nhất mà ngón tay ta làm được. Ở một tần số clock thông thường, ngón tay ta không bao giờ đủ nhanh.

Quy trình thiết kế có các bước cụ thể phải tuân theo để hoàn thành công việc:

**Bước 1**

Bước đầu tiên của quy trình thiết kế là định nghĩa bằng lời đơn giản nhưng rõ ràng điều ta muốn mạch làm:

*”Nhiệm vụ của ta là thiết kế một mạch phụ sẽ truyền một xung HIGH có độ rộng chỉ một chu kỳ khi nút nhấn tay được nhấn, và sẽ không truyền xung khác cho đến khi nút được nhả ra rồi nhấn lại.”*

**Bước 2**

Bước tiếp theo là thiết kế một Sơ đồ trạng thái (State Diagram). Đây là một sơ đồ được làm từ các vòng tròn và mũi tên, mô tả trực quan hoạt động của mạch. Theo thuật ngữ toán học, sơ đồ mô tả hoạt động của mạch tuần tự này là một Máy trạng thái hữu hạn (Finite State Machine).

Lưu ý rằng đây là một Máy trạng thái hữu hạn Moore. Đầu ra của nó chỉ là hàm của trạng thái hiện tại, không phải của đầu vào. Điều đó trái với Máy trạng thái hữu hạn Mealy, trong đó đầu vào ảnh hưởng đến đầu ra. Trong bài hướng dẫn này, chỉ Máy trạng thái hữu hạn Moore được xem xét.

Sơ đồ trạng thái của mạch như sau: (Hình 11.1)

![](images/p348_1.png)

Hình 11.1: Một Sơ đồ trạng thái

Mỗi vòng tròn biểu diễn một ”trạng thái”, một điều kiện được xác định rõ (well-defined) mà máy của ta có thể ở đó.

Ở nửa trên của vòng tròn, ta mô tả điều kiện đó. Phần mô tả giúp ta nhớ mạch phải làm gì ở điều kiện đó.

- Vòng tròn thứ nhất là điều kiện ”chờ” (”stand-by”). Đây là nơi mạch bắt đầu và nơi nó chờ một lần nhấn nút khác.
- Vòng tròn thứ hai là điều kiện khi nút vừa được nhấn và mạch cần truyền một xung HIGH.
- Vòng tròn thứ ba là điều kiện khi mạch chờ nút được nhả ra trước khi trở về điều kiện ”chờ” (”stand-by”).

Ở phần dưới của vòng tròn là đầu ra của mạch. Nếu ta muốn mạch truyền HIGH ở một trạng thái cụ thể, ta đặt số 1 vào trạng thái đó. Nếu không, ta đặt số 0.

Mỗi mũi tên biểu diễn một ”chuyển trạng thái” (”transition”) từ trạng thái này sang trạng thái khác. Một chuyển trạng thái xảy ra một lần mỗi chu kỳ clock. Tuỳ vào Đầu vào hiện tại, mỗi lần ta có thể đi tới một trạng thái khác. Hãy để ý con số ở giữa mỗi mũi tên. Đó là Đầu vào hiện tại.

Ví dụ, khi ta đang ở trạng thái ”Initial-Stand by” (Ban đầu - Chờ) và ta ”đọc” được 1, sơ đồ cho ta biết ta phải đi tới trạng thái ”Activate Pulse” (Kích hoạt xung). Nếu ta đọc được 0, ta phải ở lại trạng thái ”Initial-Stand by”.

Vậy chính xác thì ”Máy” của ta làm gì? Nó bắt đầu từ trạng thái ”Initial - Stand by” và chờ cho đến khi đọc được 1 ở Đầu vào. Sau đó nó đi tới trạng thái ”Activate Pulse” và truyền một xung HIGH ở đầu ra. Nếu nút tiếp tục được nhấn, mạch đi tới trạng thái thứ ba, ”Wait Loop” (Vòng chờ). Ở đó nó chờ cho đến khi nút được nhả ra (Đầu vào về 0) trong khi truyền LOW (THẤP) ở đầu ra. Rồi mọi thứ lại bắt đầu lại!

Đây có lẽ là phần khó nhất của quy trình thiết kế, vì nó không thể được mô tả bằng các bước đơn giản. Cần kinh nghiệm và một chút suy nghĩ sắc bén để lập một Sơ đồ trạng thái, nhưng phần còn lại chỉ là một tập các bước định sẵn.

**Bước 3**

Tiếp theo, ta thay các từ mô tả các trạng thái khác nhau của sơ đồ bằng các số **nhị phân**. Ta bắt đầu đánh số từ 0, gán cho trạng thái ban đầu. Sau đó ta tiếp tục đánh số với bất kỳ trạng thái nào ta thích, cho đến khi mọi trạng thái đều có số của chúng.

Kết quả trông giống như thế này: (Hình 11.2)

![](images/p349_1.png)

Hình 11.2: Một Sơ đồ trạng thái với các Trạng thái đã mã hoá

**Bước 4**

Sau đó, ta điền *Bảng trạng thái* (*State Table*). Bảng này có dạng rất cụ thể. Tôi sẽ đưa ra bảng của ví dụ và dùng nó để giải thích cách điền. (Hình 11.3)

![](images/p350_1.png)

Hình 11.3: Một Bảng trạng thái

Các cột đầu tiên có số lượng bằng số bit của con số lớn nhất mà ta đã gán trong Sơ đồ trạng thái. Nếu ta có 5 trạng thái, ta sẽ dùng tới số 100, nghĩa là ta sẽ dùng 3 cột. Với ví dụ của ta, ta dùng tới số 10, nên chỉ cần 2 cột. Các cột này mô tả *Trạng thái hiện tại* (*Current State*) của mạch.

Bên phải các cột Trạng thái hiện tại, ta viết các *Cột đầu vào* (*Input Columns*). Các cột này có số lượng bằng số biến Đầu vào. Ví dụ của ta chỉ có một Đầu vào.

Tiếp theo, ta viết các *Cột trạng thái kế tiếp* (*Next State Columns*). Các cột này có số lượng bằng số cột Trạng thái hiện tại.

Cuối cùng, ta viết các *Cột đầu ra* (*Outputs Columns*). Các cột này có số lượng bằng số đầu ra. Ví dụ của ta chỉ có một đầu ra. Vì ta đã xây dựng một Máy trạng thái hữu hạn Moore, đầu ra chỉ phụ thuộc vào các trạng thái đầu vào hiện tại. Đây là lý do cột đầu ra có hai số 1: để cho ra một hàm Boole đầu ra không phụ thuộc vào đầu vào I. Hãy đọc tiếp để biết thêm chi tiết.

Các cột Trạng thái hiện tại và Đầu vào là các Đầu vào của bảng. Ta điền chúng bằng tất cả các số nhị phân từ 0 tới

![](images/p350_2.png)

May mắn là việc này đơn giản hơn nghe có vẻ. Thường sẽ có nhiều hàng hơn số Trạng thái thực tế mà ta đã tạo trong Sơ đồ trạng thái, nhưng điều đó không sao.

Mỗi hàng của các cột Trạng thái kế tiếp được điền như sau: Ta điền vào đó trạng thái mà ta đạt tới khi, trong Sơ đồ trạng thái, từ Trạng thái hiện tại của cùng hàng, ta đi theo Đầu vào của cùng hàng. Nếu phải điền một hàng có số Trạng thái hiện tại không tương ứng với Trạng thái thực tế nào trong Sơ đồ trạng thái, ta điền nó bằng các số hạng Tuỳ định (Don’t Care) (X). Suy cho cùng, ta không quan tâm ta có thể đi đâu từ một Trạng thái không tồn tại. Ngay từ đầu ta đã không thể ở đó! Một lần nữa, việc này đơn giản hơn nghe có vẻ.

Cột đầu ra được điền bằng đầu ra của Trạng thái hiện tại tương ứng trong Sơ đồ trạng thái.

Bảng trạng thái đã hoàn thành! Nó mô tả hành vi của mạch đầy đủ như Sơ đồ trạng thái.

**Bước 5a**

Bước tiếp theo là lấy ”Máy” lý thuyết đó và triển khai nó thành mạch. Thường thì việc triển khai này dùng Flip Flop. Hướng dẫn này dành cho kiểu triển khai đó và sẽ mô tả quy trình cho cả D - Flip Flop lẫn JK - Flip Flop. T - Flip Flop sẽ không được đưa vào vì chúng quá giống hai trường hợp trước.

Việc chọn loại Flip Flop để dùng là tuỳ ý và thường được quyết định bởi yếu tố chi phí. Lựa chọn tốt nhất là thực hiện cả hai phép phân tích và quyết định loại Flip Flop nào cho số cổng logic tối thiểu và chi phí thấp hơn.

Trước hết ta sẽ xem xét cách triển khai ”Máy” của ta bằng D-Flip Flop.

Ta sẽ cần số D - Flip Flop bằng số cột Trạng thái, 2 trong ví dụ của ta. Với mỗi Flip Flop, ta sẽ thêm một cột nữa vào Bảng trạng thái (Hình 11.4) mang tên đầu vào của Flip Flop, ”D” trong trường hợp này. Cột tương ứng với mỗi Flip Flop mô tả **đầu vào nào ta phải đưa cho Flip Flop để đi từ Trạng thái hiện tại tới Trạng thái kế tiếp**. Với D - Flip Flop điều này dễ: Đầu vào cần thiết bằng Trạng thái kế tiếp. Ở các hàng chứa X, ta cũng điền X vào cột này.

![](images/p351_1.png)

Hình 11.4: Một Bảng trạng thái với các giá trị kích của D - Flip Flop

**Bước 5b**

Ta có thể làm các bước tương tự với JK - Flip Flop. Tuy nhiên, có vài khác biệt. Một JK -Flip Flop có hai đầu vào, do đó ta cần thêm hai cột cho mỗi Flip Flop. Nội dung của mỗi ô được quy định bởi bảng kích (excitation table) của JK: (Hình 11.5)

Bảng kích của JK - Flip Flop

![](images/p351_2.png)

Bảng này cho biết nếu ta muốn đi từ Trạng thái Q tới Trạng thái Q<sub>next</sub>, ta cần dùng đầu vào cụ thể cho mỗi chân. Ví dụ, để đi từ 0 lên 1, ta cần đưa 1 vào J và ta **không quan tâm** đưa đầu vào nào vào chân K.

![](images/p351_3.png)

Hình 11.5: Một Bảng trạng thái với các giá trị kích của JK - Flip Flop

**Bước 6**

Ta đang ở giai đoạn cuối của quy trình. Việc còn lại là xác định các hàm Boole tạo ra các đầu vào của các Flip Flop và Đầu ra. Ta sẽ rút ra một hàm Boole cho mỗi đầu vào Flip Flop mà ta có. Việc này có thể làm bằng bìa Karnaugh. Các biến đầu vào của bìa này là các biến Trạng thái hiện tại **cùng với** các Đầu vào.

Như vậy, các hàm đầu vào cho các D - Flip Flop như sau: (Hình 11.6)

![](images/p352_1.png)

Hình 11.6: Bìa Karnaugh cho các đầu vào D - Flip Flop

![](images/p352_2.png)

Nếu ta chọn dùng JK - Flip Flop, các hàm của ta sẽ như sau: (Hình 11.7)

![](images/p352_3.png)

Hình 11.7: Bìa Karnaugh cho đầu vào JK - Flip Flop

![](images/p352_4.png)

Bìa Karnaugh cũng sẽ được dùng để xác định hàm của Đầu ra: (Hình 11.8)

![](images/p352_5.png)

Hình 11.8: Bìa Karnaugh cho biến đầu ra Y

![](images/p352_6.png)

**Bước 7**

Ta thiết kế mạch. Ta đặt các Flip Flop và dùng các cổng logic để tạo các hàm Boole mà ta đã tính. Các cổng nhận đầu vào từ đầu ra của các Flip Flop và Đầu vào của mạch. Đừng quên nối clock tới các Flip Flop!

Phiên bản D - Flip Flop: (Hình 11.9)

Phiên bản JK - Flip Flop: (Hình 11.10)

![](images/p353_1.png)

Hình 11.9: Mạch tuần tự D - Flip Flop hoàn chỉnh

![](images/p353_2.png)

Hình 11.10: Mạch tuần tự JK - Flip Flop hoàn chỉnh

Vậy là xong! Ta đã thiết kế và xây dựng thành công một Mạch tuần tự. Thoạt đầu, có thể đây là một nhiệm vụ đáng ngại, nhưng sau khi thực hành và lặp lại, quy trình sẽ trở nên đơn giản. Mạch tuần tự có thể hữu dụng làm phần điều khiển của các mạch lớn hơn và có thể thực hiện bất kỳ nhiệm vụ logic tuần tự nào mà ta nghĩ ra. Bầu trời là giới hạn! (hoặc ít nhất là bảng mạch)

- **ÔN TẬP:**
- Một hàm Logic tuần tự có tính năng ”memory” và xét đến các đầu vào trong quá khứ để quyết định đầu ra.
- Máy trạng thái hữu hạn là một mô hình toán học trừu tượng của một hàm logic tuần tự. Nó có số đầu vào, đầu ra và số trạng thái hữu hạn.
- Các FSM được triển khai trong mạch thực tế (real-life) bằng cách dùng Flip Flop
- Quy trình triển khai cần một trình tự bước cụ thể (thuật toán) để thực hiện.

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**George Zogopoulos Papaliakos** (tháng 11, 2010): Tác giả mục Máy trạng thái hữu hạn (Finite State Machines).

## Tài liệu tham khảo

[1] C. L. Liu, Elements of Discrete Mathematics, 2nd Edition

[2] M. Morris Mano, Digital Design, 3rd Edition

[3] “Sequential logic” tại `http://en.wikipedia.org/wiki/Sequential%5Fcircuit`

[4] “JK flip-flop”, Flip-flop (electronics) tại `http://en.wikipedia.org/wiki/JK%5Fflip%5Fflop%23JK%5Fflip-flop`
