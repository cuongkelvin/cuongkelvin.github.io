# Chương 1: BỘ KHUẾCH ĐẠI VÀ LINH KIỆN TÍCH CỰC (AMPLIFIERS AND ACTIVE DEVICES)

## 1.1 Từ điện đến điện tử

Tập thứ ba này của bộ sách *Lessons In Electric Circuits* khác với hai tập trước ở chỗ nó chính thức bước qua ranh giới giữa mạch *điện* và mạch *điện tử*. Mạch điện là những kết nối gồm dây dẫn và các linh kiện khác mà qua đó dòng electron chảy đều đặn. Mạch điện tử thêm một chiều kích mới cho mạch điện ở chỗ dòng electron được *điều khiển* theo một cách nào đó bởi một tín hiệu điện khác, có thể là điện áp hoặc dòng điện.

Tự bản thân nó, việc điều khiển dòng electron chẳng có gì mới mẻ với người học mạch điện. Công tắc (switch) điều khiển dòng electron, chiết áp (potentiometer) cũng vậy, nhất là khi được đấu như resistor biến đổi (rheostat). Đến lúc này trong quá trình học, cả công tắc lẫn chiết áp hẳn đều không còn xa lạ với bạn. Vậy thì ranh giới đánh dấu bước chuyển từ điện sang điện tử được xác định bởi *cách* dòng electron được điều khiển, chứ không phải bởi việc trong mạch có hay không có một hình thức điều khiển nào đó. Công tắc và rheostat điều khiển dòng electron theo vị trí của một cơ cấu cơ khí, được tác động bởi một lực vật lý nào đó từ bên ngoài mạch. Tuy nhiên, trong điện tử, ta làm việc với những linh kiện đặc biệt có khả năng điều khiển dòng electron theo một dòng electron khác, hoặc bằng cách đặt vào một điện áp tĩnh. Nói cách khác, trong mạch điện tử, *điện có thể điều khiển điện*.

Tiền thân lịch sử của kỷ nguyên điện tử hiện đại được Thomas Edison phát minh vào năm 1880 khi ông đang phát triển bóng đèn sợi đốt dùng điện. Edison nhận thấy có một dòng điện nhỏ đi từ sợi đốt bóng đèn đang nóng sang một tấm kim loại gắn bên trong vỏ chân không. (Hình 1.1 (a)) Ngày nay hiện tượng này được gọi là “hiệu ứng Edison”. Lưu ý rằng pin chỉ cần để nung nóng sợi đốt. Electron vẫn sẽ chảy nếu dùng một nguồn nhiệt không dùng điện (non-electrical).

![](images/p011_1.png)

Hình 1.1: (a) Hiệu ứng Edison, (b) van Fleming hay diode chân không, (c) bộ khuếch đại đèn chân không triode audion của DeForest.

Đến năm 1904, John Fleming, cố vấn của công ty Marconi Wireless, nhận thấy một dòng điện đặt từ bên ngoài (pin tấm cực (plate battery)) chỉ đi theo một chiều từ sợi đốt sang tấm cực (Hình 1.1 (b)), mà không đi theo chiều ngược lại (không vẽ). Phát minh này là diode chân không, được dùng để biến đổi dòng điện xoay chiều thành DC. Việc Lee DeForest thêm một điện cực thứ ba (Hình 1.1 (c)) cho phép một tín hiệu nhỏ điều khiển dòng electron lớn hơn đi từ sợi đốt sang tấm cực.

Về mặt lịch sử, kỷ nguyên điện tử bắt đầu với phát minh *Audion tube*, một linh kiện điều khiển dòng electron đi qua chân không bằng cách đặt một điện áp nhỏ giữa hai cấu trúc kim loại bên trong đèn. Phần tóm lược chi tiết hơn về công nghệ cái gọi là (so-called) *electron tube* (đèn điện tử) hay *vacuum tube* (đèn chân không) có ở chương cuối của tập này dành cho những ai quan tâm.

Công nghệ điện tử trải qua một cuộc cách mạng vào năm 1948 với phát minh *transistor*. Linh kiện nhỏ bé này đạt được tác dụng gần giống Audion tube, nhưng trong một không gian nhỏ hơn rất nhiều và tốn ít vật liệu hơn. Transistor điều khiển dòng electron đi qua các chất *semiconductor* rắn thay vì qua chân không, vì thế công nghệ transistor thường được gọi là điện tử bán dẫn (*solid-state*).

## 1.2 Linh kiện tích cực và linh kiện thụ động

Linh kiện *tích cực* (active) là bất kỳ loại linh kiện mạch nào có khả năng điều khiển dòng electron bằng điện (điện điều khiển điện). Để một mạch được gọi đúng nghĩa là mạch *điện tử*, nó phải chứa ít nhất một linh kiện tích cực. Các linh kiện không có khả năng điều khiển dòng điện bằng một tín hiệu điện khác được gọi là linh kiện *thụ động* (passive). Resistor, tụ điện (capacitor), cuộn cảm (inductor), biến áp (transformer), và thậm chí cả diode đều được xem là linh kiện thụ động. Linh kiện tích cực gồm, nhưng không chỉ giới hạn ở, đèn chân không, transistor, chỉnh lưu điều khiển bằng silicon (silicon-controlled rectifier, SCR), và TRIAC. Có thể lập luận rằng cuộn kháng bão hoà (saturable reactor) nên được xếp là linh kiện tích cực, vì nó có thể điều khiển một dòng điện AC bằng một dòng điện DC, nhưng tôi chưa bao giờ nghe ai gọi nó như vậy. Hoạt động của từng linh kiện tích cực này sẽ được khảo sát trong các chương sau của tập này.

Mọi linh kiện tích cực đều điều khiển dòng electron đi qua chúng. Một số linh kiện tích cực cho phép một điện áp điều khiển dòng điện này, trong khi những linh kiện tích cực khác cho phép một dòng điện khác làm việc đó. Các linh kiện dùng một điện áp tĩnh làm tín hiệu điều khiển, không có gì ngạc nhiên, được gọi là linh kiện *voltage-controlled* (điều khiển bằng điện áp). Các linh kiện hoạt động theo nguyên lý một dòng điện điều khiển một dòng điện khác được gọi là linh kiện *current-controlled* (điều khiển bằng dòng điện). Để ghi nhận, đèn chân không là linh kiện voltage-controlled, còn transistor được chế tạo theo cả kiểu voltage-controlled lẫn kiểu điều khiển bằng dòng điện (current controlled). Loại transistor đầu tiên được trình diễn thành công là một linh kiện current-controlled.

## 1.3 Bộ khuếch đại

Lợi ích thực tế của linh kiện tích cực là khả năng *khuếch đại* của chúng. Dù linh kiện đang xét là voltage-controlled hay current-controlled, lượng power mà tín hiệu điều khiển cần thường nhỏ hơn rất nhiều so với lượng power có sẵn trong dòng điện được điều khiển. Nói cách khác, linh kiện tích cực không chỉ cho phép điện điều khiển điện; nó cho phép một lượng điện *nhỏ* điều khiển một lượng điện *lớn*.

Nhờ sự chênh lệch giữa power *điều khiển* và power *được điều khiển* này, linh kiện tích cực có thể được dùng để chi phối một lượng power lớn (được điều khiển) bằng cách đặt vào một lượng power nhỏ (điều khiển). Hành vi này được gọi là *sự khuếch đại* (amplification).

Một quy tắc cơ bản của vật lý là năng lượng không tự sinh ra cũng không tự mất đi. Phát biểu chính thức, quy tắc này được gọi là Định luật bảo toàn năng lượng (Law of Conservation of Energy), và cho đến nay chưa phát hiện ngoại lệ nào. Nếu Định luật này đúng – và một khối lượng áp đảo dữ liệu thực nghiệm cho thấy nó đúng – thì không thể chế tạo một thiết bị có khả năng nhận một lượng năng lượng nhỏ rồi biến nó một cách thần kỳ thành một lượng năng lượng lớn. Mọi cỗ máy, kể cả mạch điện và mạch điện tử, đều có giới hạn hiệu suất trên là 100 phần trăm. Trong trường hợp tốt nhất, power ra bằng power vào như trong Hình 1.2.

Thông thường, máy móc thậm chí không đạt tới giới hạn này, vì mất một phần năng lượng đầu vào dưới dạng nhiệt bức xạ ra không gian xung quanh và do đó không thuộc dòng năng lượng đầu ra. (Hình 1.3)

Nhiều người đã cố gắng, nhưng không thành công, thiết kế và chế tạo những cỗ máy cho ra nhiều power hơn lượng chúng nhận vào. Một cỗ máy *chuyển động vĩnh cửu* (perpetual motion) như vậy không chỉ chứng minh rằng Định luật bảo toàn năng lượng rốt cuộc không phải là Định luật, mà còn mở ra một cuộc cách mạng công nghệ chưa từng có trên thế giới, vì nó có thể tự cấp năng lượng cho chính mình theo một vòng khép kín và tạo ra power dư thừa một cách “miễn phí”. (Hình 1.4)

![](images/p013_1.png)

Hình 1.2: Power đầu ra của một cỗ máy có thể tiến gần, nhưng không bao giờ vượt quá, power đầu vào, với hiệu suất 100% là giới hạn trên.

![](images/p013_2.png)

Hình 1.3: Một cỗ máy thực tế thường mất một phần năng lượng đầu vào dưới dạng nhiệt khi biến đổi nó thành dòng năng lượng đầu ra.

![](images/p014_1.png)

Hình 1.4: “Cỗ máy chuyển động vĩnh cửu” giả định tự cấp năng lượng cho chính nó?

Dù đã có rất nhiều nỗ lực và vô số tuyên bố thiếu trung thực về những cỗ máy “năng lượng miễn phí” hay *over-unity* (hiệu suất trên một), chưa có cỗ máy nào vượt qua được phép thử đơn giản là tự cấp năng lượng cho chính nó bằng năng lượng đầu ra của mình mà vẫn còn dư năng lượng.

Tuy nhiên, vẫn tồn tại một loại máy gọi là *bộ khuếch đại* (amplifier), có khả năng nhận vào những tín hiệu power nhỏ (small-power) và cho ra những tín hiệu có power lớn hơn nhiều. Chìa khoá để hiểu vì sao bộ khuếch đại có thể tồn tại mà không vi phạm Định luật bảo toàn năng lượng nằm ở hành vi của linh kiện tích cực.

Vì linh kiện tích cực có khả năng *điều khiển* một lượng power điện lớn bằng một lượng power điện nhỏ, chúng có thể được bố trí trong mạch sao cho lặp lại hình dạng của power tín hiệu đầu vào, lấy từ một lượng power lớn hơn do một nguồn power bên ngoài cung cấp. Kết quả là một thiết bị dường như phóng đại một cách thần kỳ power của một tín hiệu điện nhỏ (thường là một dạng sóng điện áp AC) thành một dạng sóng có hình dạng y hệt (identically-shaped) nhưng biên độ lớn hơn. Định luật bảo toàn năng lượng không bị vi phạm vì power bổ sung được cung cấp bởi một nguồn bên ngoài, thường là pin DC hoặc nguồn tương đương. Bộ khuếch đại không tạo ra cũng không phá huỷ năng lượng, mà chỉ định hình lại nó thành dạng sóng mong muốn như trong Hình 1.5.

Nói cách khác, hành vi điều khiển dòng điện (current-controlling) của linh kiện tích cực được dùng để *định hình* power DC từ nguồn power bên ngoài thành cùng dạng sóng với tín hiệu đầu vào, tạo ra một tín hiệu đầu ra có hình dạng giống nhưng độ lớn power khác (lớn hơn). Transistor hay linh kiện tích cực khác bên trong bộ khuếch đại chỉ đơn thuần tạo ra một *bản sao* lớn hơn của dạng sóng tín hiệu đầu vào từ power DC “thô” do pin hoặc nguồn power khác cung cấp.

Bộ khuếch đại, giống mọi cỗ máy, bị giới hạn hiệu suất ở mức tối đa 100 phần trăm. Thông thường, bộ khuếch đại điện tử kém hiệu quả hơn mức đó rất nhiều, tiêu tán một lượng năng lượng đáng kể dưới dạng nhiệt thải. Vì hiệu suất của một bộ khuếch đại luôn là 100 phần trăm hoặc nhỏ hơn, nên không bao giờ có thể làm cho nó hoạt động như một thiết bị “chuyển động vĩnh cửu”.

![](images/p015_1.png)

Hình 1.5: Dù bộ khuếch đại có thể phóng một tín hiệu đầu vào nhỏ thành đầu ra lớn, nguồn năng lượng của nó là một nguồn cấp bên ngoài.

Yêu cầu phải có một nguồn power bên ngoài là điểm chung của mọi loại bộ khuếch đại, có dùng điện hay không dùng điện (non-electrical). Một ví dụ phổ biến về hệ thống khuếch đại không dùng điện (non-electrical) là hệ thống trợ lực lái trên ô tô, khuếch đại power của cánh tay người lái khi xoay vô-lăng để chuyển hướng bánh trước của xe. Nguồn power cần cho sự khuếch đại đến từ động cơ. Linh kiện tích cực điều khiển “tín hiệu đầu vào” của người lái là một van thuỷ lực, đưa power thuỷ lực từ một bơm gắn với động cơ tới một piston thuỷ lực hỗ trợ chuyển động của bánh xe. Nếu động cơ ngừng chạy, hệ thống khuếch đại không còn khuếch đại power cánh tay của người lái và chiếc xe trở nên rất khó lái.

## 1.4 Độ lợi của bộ khuếch đại

Vì bộ khuếch đại có khả năng làm tăng độ lớn của một tín hiệu đầu vào, sẽ hữu ích nếu đánh giá được khả năng khuếch đại của bộ khuếch đại bằng một tỷ số đầu ra/đầu vào. Thuật ngữ kỹ thuật cho tỷ số độ lớn đầu ra/đầu vào của một bộ khuếch đại là *gain* (độ lợi). Vì là tỷ số giữa các đơn vị giống nhau (power ra / power vào, điện áp ra / điện áp vào, hoặc dòng điện ra / dòng điện vào), độ lợi đương nhiên là một đại lượng không có đơn vị. Về mặt toán học, độ lợi được ký hiệu bằng chữ in hoa “A”.

Ví dụ, nếu một bộ khuếch đại nhận vào một tín hiệu điện áp AC đo được 2 volt RMS và cho ra một điện áp AC 30 volt RMS, nó có độ lợi điện áp AC bằng 30 chia cho 2, tức 15:

![](images/p015_2.png)

Tương tự, nếu ta biết độ lợi của một bộ khuếch đại và độ lớn của tín hiệu đầu vào, ta có thể tính được độ lớn của đầu ra. Ví dụ, nếu một bộ khuếch đại có độ lợi dòng điện AC là 3.5 nhận một tín hiệu đầu vào AC 28 mA RMS, đầu ra sẽ bằng 3.5 lần 28 mA, tức 98 mA:

![](images/p016_1.png)

Trong hai ví dụ vừa rồi, tôi đã ghi rõ độ lợi và độ lớn tín hiệu là “AC.” Điều này có chủ ý, và minh hoạ một khái niệm quan trọng: bộ khuếch đại điện tử thường đáp ứng khác nhau với tín hiệu đầu vào AC và DC, và có thể khuếch đại chúng ở các mức khác nhau. Nói cách khác, bộ khuếch đại thường khuếch đại các *thay đổi* hay *biến thiên* của độ lớn tín hiệu đầu vào (AC) theo một tỷ số khác với độ lớn tín hiệu đầu vào *ổn định* (DC). Lý do cụ thể quá phức tạp để giải thích lúc này, nhưng thực tế này đáng được nhắc tới. Nếu cần tính độ lợi, trước hết phải hiểu ta đang làm việc với loại tín hiệu và độ lợi nào, AC hay DC.

Độ lợi của bộ khuếch đại điện có thể được biểu diễn theo điện áp, dòng điện, và/hoặc power, ở cả AC lẫn DC. Tóm tắt các định nghĩa độ lợi như sau. Ký hiệu “delta” hình tam giác (triangle-shaped) (∆) biểu thị *sự thay đổi* trong toán học, nên “∆V<sub>output</sub> / ∆V<sub>input</sub> ” có nghĩa là “thay đổi của điện áp đầu ra chia cho thay đổi của điện áp đầu vào,” hay đơn giản hơn, “điện áp đầu ra AC chia cho điện áp đầu vào AC”:

![](images/p016_2.png)

Nếu ghép nhiều bộ khuếch đại thành các tầng, độ lợi của từng bộ tạo thành một độ lợi tổng bằng tích (phép nhân) các độ lợi riêng lẻ. (Hình 1.6) Nếu đặt một tín hiệu 1 V vào đầu vào của bộ khuếch đại có độ lợi 3 trong Hình 1.6, tín hiệu 3 V ra khỏi bộ khuếch đại thứ nhất sẽ được khuếch đại tiếp với độ lợi 5 ở tầng thứ hai, cho ra 15 V ở đầu ra cuối cùng.

![](images/p017_1.png)

Hình 1.6: Độ lợi của một chuỗi bộ khuếch đại ghép tầng là tích các độ lợi riêng lẻ.

## 1.5 Decibel

Ở dạng đơn giản nhất, *độ lợi* của một bộ khuếch đại là tỷ số giữa đầu ra và đầu vào. Như mọi tỷ số, dạng độ lợi này không có đơn vị. Tuy vậy, có một đơn vị thực sự dùng để biểu diễn độ lợi, gọi là *bel*.

Là một đơn vị, bel thực ra được nghĩ ra như một cách thuận tiện để biểu diễn *suy hao* power trong dây dẫn của hệ thống điện thoại chứ không phải *độ lợi* của bộ khuếch đại. Tên của đơn vị này lấy từ Alexander Graham Bell, nhà phát minh nổi tiếng người Scotland, người có công lớn trong việc phát triển hệ thống điện thoại. Ban đầu, bel biểu thị lượng power tín hiệu bị suy hao do điện trở trên một chiều dài cáp điện tiêu chuẩn. Ngày nay, nó được định nghĩa theo logarithm thập phân (cơ số 10) của một tỷ số power (power đầu ra chia cho power đầu vào):

![](images/p017_2.png)

Vì bel là một đơn vị logarithm, nó phi tuyến. Để bạn hình dung cách nó hoạt động, hãy xem bảng số liệu sau, so sánh suy hao và độ lợi power tính bằng bel với tỷ số đơn thuần:

![](images/p017_3.png)

Về sau người ta thấy bel là đơn vị quá lớn để dùng trực tiếp, nên thường gắn thêm tiền tố hệ mét *deci* (nghĩa là 1/10), thành *deci*bel, hay dB. Ngày nay, cách viết “dB” phổ biến đến mức nhiều người không nhận ra nó là sự kết hợp của “deci-” và “-bel,” hay thậm chí không biết có một đơn vị tên là “bel.” Để dễ hình dung, đây là một bảng khác đối chiếu tỷ số độ lợi/suy hao power với decibel:

![](images/p018_1.png)

Là một đơn vị logarithm, cách biểu diễn độ lợi power này bao quát một dải tỷ số rộng với một khoảng con số tối thiểu. Hoàn toàn hợp lý khi hỏi: “tại sao lại có người thấy cần phát minh một đơn vị *logarithm* cho suy hao power tín hiệu điện trong hệ thống điện thoại?” Câu trả lời liên quan đến đặc tính động của thính giác con người, vốn có cường độ cảm nhận mang bản chất logarithm.

Thính giác con người phi tuyến rất mạnh: để cường độ cảm nhận của một âm thanh tăng gấp đôi, power âm thanh thực tế phải được nhân lên mười lần. Biểu diễn suy hao power tín hiệu điện thoại theo thang “bel” logarithm là hoàn toàn hợp lý trong bối cảnh này: suy hao power 1 bel tương ứng với âm thanh cảm nhận giảm 50 phần trăm, tức 1/2. Độ lợi power 1 bel tương ứng với cường độ cảm nhận của âm thanh tăng gấp đôi.

Một phép so sánh gần như hoàn hảo với thang bel là thang Richter dùng để mô tả cường độ động đất: một trận động đất 6.0 độ Richter mạnh gấp 10 lần một trận 5.0 độ Richter; một trận động đất 7.0 độ Richter mạnh gấp 100 lần một trận 5.0 độ Richter; một trận động đất 4.0 độ Richter chỉ mạnh bằng 1/10 một trận 5.0 độ Richter, và cứ thế. Thang đo pH hoá học cũng là logarithm, chênh lệch 1 trên thang tương đương với chênh lệch mười lần về nồng độ ion hydro của một dung dịch hoá học. Một ưu điểm của thang đo logarithm là dải biểu diễn cực rộng chỉ với một khoảng giá trị số tương đối nhỏ, và chính ưu điểm này khiến số Richter được dùng cho động đất và pH được dùng cho hoạt độ ion hydro.

Một lý do khác để chọn bel làm đơn vị độ lợi là để biểu diễn đơn giản độ lợi và suy hao của hệ thống. Hãy xét ví dụ hệ thống vừa rồi (Hình 1.6), trong đó hai bộ khuếch đại được nối tiếp nhau để khuếch đại một tín hiệu. Độ lợi của mỗi bộ khuếch đại được biểu diễn bằng một tỷ số, và độ lợi tổng của hệ thống là tích (phép nhân) của hai tỷ số đó:

```
Overall gain = (3)(5) = 15
```

Nếu các con số này biểu thị độ lợi *power*, ta có thể dùng trực tiếp đơn vị bel để biểu diễn độ lợi của mỗi bộ khuếch đại, và của cả hệ thống. (Hình 1.7)

![](images/p019_1.png)

Hình 1.7: Độ lợi power tính bằng bel thì cộng được: 0.477 B + 0.699 B = 1.176 B.

Xem kỹ các con số độ lợi tính bằng đơn vị “bel” này sẽ thấy một điều: chúng cộng được với nhau. Độ lợi dạng tỷ số thì nhân với nhau khi ghép tầng bộ khuếch đại, còn độ lợi biểu diễn bằng bel thì *cộng* chứ không *nhân* để ra độ lợi tổng của hệ thống. Bộ khuếch đại thứ nhất với độ lợi power 0.477 B cộng với độ lợi power 0.699 B của bộ khuếch đại thứ hai tạo thành một hệ thống có độ lợi power tổng 1.176 B.

Tính lại bằng decibel thay vì bel, ta cũng thấy hiện tượng tương tự. (Hình 1.8)

![](images/p019_2.png)

Hình 1.8: Độ lợi của các tầng khuếch đại tính bằng decibel thì cộng được: 4.77 dB + 6.99 dB = 11.76 dB.

Với những ai đã quen các tính chất số học của logarithm, điều này chẳng có gì lạ. Một quy tắc sơ cấp của đại số là antilogarithm của tổng logarithm của hai số bằng tích của hai số ban đầu. Nói cách khác, nếu ta lấy hai số và tìm logarithm của mỗi số, rồi cộng hai giá trị logarithm đó với nhau, rồi tìm “antilogarithm” của tổng đó (nâng cơ số của logarithm – trong trường hợp này là 10 – lên luỹ thừa bằng tổng đó), kết quả sẽ giống như khi ta chỉ đơn giản nhân hai số ban đầu với nhau. Quy tắc đại số này là cốt lõi của một dụng cụ gọi là *thước loga* (slide rule), một máy tính analog có thể, cùng với nhiều việc khác, tìm tích và thương của các số bằng phép cộng (cộng các chiều dài vật lý được đánh dấu trên các thang trượt bằng gỗ, kim loại hoặc nhựa). Với một bảng giá trị logarithm, cùng thủ thuật toán học đó có thể được dùng để thực hiện những phép nhân và phép chia vốn phức tạp chỉ bằng cách làm phép cộng và phép trừ, theo thứ tự tương ứng. Với sự ra đời của máy tính số cầm tay tốc độ cao (high-speed), kỹ thuật tính toán tinh tế này gần như biến mất khỏi việc sử dụng phổ biến. Tuy vậy, vẫn cần hiểu nó khi làm việc với các thang đo mang bản chất logarithm, chẳng hạn bel (decibel) và thang Richter.

Khi đổi một độ lợi power từ đơn vị bel hoặc decibel sang tỷ số không đơn vị, ta dùng hàm ngược của logarithm thập phân: luỹ thừa của 10, hay *antilog*.

![](images/p020_1.png)

Đổi decibel sang tỷ số không đơn vị cho độ lợi power cũng gần như vậy, chỉ thêm hệ số chia 10 vào số mũ:

![](images/p020_2.png)

**Ví dụ:** Power đưa vào một bộ khuếch đại là 1 Watt, power ra là 10 Watt. Tìm độ lợi power tính bằng dB.

A<sub>P(dB)</sub> = 10 log<sub>10</sub>(P<sub>O</sub> / P<sub>I</sub> ) = 10 log<sub>10</sub> (10 /1) = 10 log<sub>10</sub> (10) = 10 (1) = 10 dB

**Ví dụ:** Tìm tỷ số độ lợi power A<sub>P(ratio)</sub> = (P<sub>O</sub> / P<sub>I</sub> ) ứng với độ lợi power 20 dB.

A<sub>P(dB)</sub> = 20 = 10 log<sub>10</sub> A<sub>P(ratio)</sub>

20/10 = log<sub>10</sub> A<sub>P (ratio)</sub>

10<sup>20/10</sup> = 10<sup>log<sub>10</sub>(A<sub>P(ratio)</sub>)</sup>

100 = A<sub>P(ratio)</sub> = (P<sub>O</sub> / P<sub>I</sub> )

Vì về cơ bản bel là đơn vị của độ lợi hoặc suy hao *power* trong một hệ thống, độ lợi và suy hao điện áp hay dòng điện không đổi sang bel hoặc dB theo đúng cùng một cách. Khi dùng bel hoặc decibel để biểu diễn một độ lợi không phải power, dù là điện áp hay dòng điện, ta phải tính xem với mức độ lợi điện áp hay dòng điện đó thì sẽ có bao nhiêu độ lợi power. Với trở kháng tải không đổi, độ lợi điện áp hoặc dòng điện bằng 2 tương đương với độ lợi power bằng 4 (2<sup>2</sup>); độ lợi điện áp hoặc dòng điện bằng 3 tương đương với độ lợi power bằng 9 (3<sup>2</sup>). Nếu ta nhân điện áp hoặc dòng điện với một hệ số nào đó, thì độ lợi power do phép nhân đó gây ra sẽ bằng bình phương của hệ số đó. Điều này liên hệ trở lại với các dạng của Định luật Joule, trong đó power được tính từ điện áp hoặc dòng điện, và điện trở:

![](images/p021_1.png)

Vì vậy, khi chuyển một *tỷ số* độ lợi điện áp hoặc dòng điện thành độ lợi tương ứng theo đơn vị bel, ta phải đưa số mũ này vào (các) phương trình:

![](images/p021_2.png)

Yêu cầu về số mũ cũng đúng như vậy khi biểu diễn độ lợi điện áp hoặc dòng điện bằng decibel:

![](images/p021_3.png)

Tuy nhiên, nhờ một tính chất thú vị khác của logarithm, ta có thể đơn giản các phương trình này để loại bỏ số mũ bằng cách đưa “2” vào làm *hệ số nhân* cho hàm logarithm. Nói cách khác, thay vì lấy logarithm của *bình phương* độ lợi điện áp hoặc dòng điện, ta chỉ cần nhân giá trị logarithm của độ lợi điện áp hoặc dòng điện với 2 và kết quả cuối cùng tính bằng bel hoặc decibel sẽ như nhau:

![](images/p021_4.png)

Quá trình đổi độ lợi điện áp hoặc dòng điện từ bel hoặc decibel sang tỷ số không đơn vị cũng gần giống như với độ lợi power:

![](images/p022_1.png)

Đây là các phương trình dùng để đổi độ lợi điện áp hoặc dòng điện tính bằng decibel sang tỷ số không đơn vị:

![](images/p022_2.png)

Trong khi bel là đơn vị vốn được định thang cho power, người ta đã phát minh một đơn vị logarithm khác để biểu diễn trực tiếp độ lợi/suy hao điện áp hoặc dòng điện, và nó dựa trên logarithm *tự nhiên* chứ không phải logarithm *thập phân* như bel và decibel. Đơn vị này gọi là *neper*, ký hiệu là “N<sub>p</sub>; tuy vậy, cũng có thể gặp chữ “n” viết thường (lower-case).

![](images/p022_3.png)

Dù tốt hay xấu, cả neper lẫn người anh em nhỏ hơn của nó, *decineper*, đều không được dùng phổ biến làm đơn vị trong các ứng dụng kỹ thuật ở Mỹ.

**Ví dụ:** Điện áp đưa vào một bộ khuếch đại đường dây âm thanh 600 Ω là 10 mV, điện áp trên một tải 600 Ω là 1 V. Tìm độ lợi power tính bằng dB.

A<sub>(dB)</sub> = 20 log<sub>10</sub>(V<sub>O</sub> / V<sub>I</sub>) = 20 log<sub>10</sub> (1 /0.01) = 20 log<sub>10</sub> (100) = 20 (2) = 40 dB

**Ví dụ:** Tìm tỷ số độ lợi điện áp A<sub>V (ratio)</sub> = (V<sub>O</sub> / V<sub>I</sub> ) của một bộ khuếch đại có độ lợi 20 dB, trở kháng vào và ra 50 Ω.

A<sub>V (dB)</sub> = 20 log<sub>10</sub> A<sub>V (ratio)</sub>

20 = 20 log<sub>10</sub> A<sub>V (ratio)</sub>

20/20 = log<sub>10</sub> A<sub>P (ratio)</sub> *(ghi chú: đúng là A<sub>V (ratio)</sub>)*

10<sup>20/20</sup> = 10<sup>log<sub>10</sub>(A<sub>V (ratio)</sub>)</sup>

10 = A<sub>V (ratio)</sub> = (V<sub>O</sub> / V<sub>I</sub> )

- **ÔN TẬP:**
- Độ lợi và suy hao có thể được biểu diễn bằng một tỷ số không đơn vị, hoặc bằng đơn vị bel (B) hay decibel (dB). Một decibel đúng nghĩa đen là một *deci*-bel: một phần mười (one-tenth) bel.
- Về cơ bản bel là đơn vị để biểu diễn độ lợi hoặc suy hao *power*. Để đổi một tỷ số power sang bel hoặc decibel, dùng một trong các phương trình sau:
- ![](images/p023_1.png)
- Khi dùng đơn vị bel hoặc decibel để biểu diễn một tỷ số *điện áp* hoặc *dòng điện*, phải quy nó về một tỷ số *power* tương đương. Trên thực tế, điều này có nghĩa là dùng các phương trình khác, với hệ số nhân 2 cho giá trị logarithm, tương ứng với số mũ 2 của tỷ số độ lợi điện áp hoặc dòng điện:
- ![](images/p023_2.png)
- Để đổi một độ lợi tính bằng decibel sang độ lợi dạng tỷ số không đơn vị, dùng một trong các phương trình sau:
- ![](images/p023_3.png)
- Độ lợi (khuếch đại) được biểu diễn bằng một giá trị bel hoặc decibel dương. Suy hao (làm suy giảm) được biểu diễn bằng một giá trị bel hoặc decibel âm. Độ lợi đơn vị (không có độ lợi hay suy hao; tỷ số = 1) được biểu diễn bằng không bel hoặc không decibel.
- Khi tính độ lợi tổng của một hệ thống khuếch đại gồm nhiều tầng khuếch đại, các tỷ số độ lợi riêng lẻ được *nhân* với nhau để tìm tỷ số độ lợi tổng. Ngược lại, các giá trị bel hoặc decibel của từng tầng khuếch đại được *cộng* với nhau để xác định độ lợi tổng.

## 1.6 Thang dB tuyệt đối

Ngoài việc dùng làm cách biểu diễn độ lợi hoặc suy hao power, decibel còn có thể được dùng làm đơn vị của power tuyệt đối. Một ví dụ phổ biến là dùng decibel để đo cường độ áp suất âm thanh. Trong những trường hợp như vậy, phép đo được thực hiện so với một mức power chuẩn hoá được định nghĩa là 0 dB. Với phép đo áp suất âm thanh, 0 dB được định nghĩa một cách tương đối là ngưỡng dưới của thính giác con người, được định lượng khách quan là 1 picowatt power âm thanh trên mỗi mét vuông diện tích.

Một âm thanh đo được 40 dB trên thang âm thanh decibel sẽ lớn gấp 10<sup>4</sup> lần ngưỡng nghe. Một âm thanh 100 dB sẽ lớn gấp 10<sup>10</sup> (mười tỷ) lần ngưỡng nghe.

Vì tai người không nhạy như nhau với mọi tần số âm thanh, người ta đã xây dựng các biến thể của thang power âm thanh (sound-power) decibel để biểu diễn những cường độ âm thanh tương đương về mặt sinh lý ở các tần số khác nhau. Một số dụng cụ đo cường độ âm thanh được trang bị mạng lọc để cho chỉ số không cân xứng trên thang tần số, nhằm thể hiện tốt hơn tác động của âm thanh lên cơ thể con người. Ba thang có lọc trở nên phổ biến với tên gọi thang trọng số “A,” “B,” và “C”. Chỉ số cường độ âm thanh decibel đo qua các mạng lọc tương ứng này được tính bằng đơn vị dBA, dBB và dBC. Ngày nay, “thang trọng số A (A-weighted scale)” được dùng phổ biến nhất để biểu diễn tác động sinh lý tương đương lên cơ thể con người, và đặc biệt hữu ích để đánh giá các nguồn tiếng ồn lớn nguy hiểm.

Một hệ thống đo power khác theo đơn vị decibel có tham chiếu chuẩn (standard-referenced) đã được thiết lập để dùng trong các hệ thống viễn thông. Nó được gọi là thang *dBm*. (Hình 1.9) Điểm tham chiếu, 0 dBm, được định nghĩa là 1 milliwatt power điện tiêu tán trên một tải 600 Ω. Theo thang này, 10 dBm bằng 10 lần power tham chiếu, tức 10 milliwatt; 20 dBm bằng 100 lần power tham chiếu, tức 100 milliwatt. Một số voltmeter AC được trang bị một dải đo hoặc thang dBm (đôi khi ghi là “DB”) để đo power tín hiệu AC trên một tải 600 Ω. Dĩ nhiên, 0 dBm trên thang này nằm cao hơn số không vì nó biểu thị một giá trị lớn hơn 0 (thực ra, nó biểu thị 0.7746 volt trên một tải 600 Ω, vì điện áp bằng căn bậc hai của power nhân điện trở; căn bậc hai của 0.001 nhân 600). Khi nhìn trên mặt của một meter movement analog, thang dBm này trông bị nén ở bên trái và giãn ra ở bên phải, theo cách không khác mấy so với thang điện trở, do bản chất logarithm của nó.

Phép đo power tần số vô tuyến cho các tín hiệu mức thấp gặp trong máy thu vô tuyến dùng giá trị dBm tham chiếu theo tải 50 Ω. Máy phát tín hiệu dùng để đánh giá máy thu vô tuyến có thể cho ra một tín hiệu có định mức dBm điều chỉnh được. Mức tín hiệu được chọn bằng một linh kiện gọi là attenuator (bộ suy giảm), mô tả trong mục tiếp theo.

![](images/p024_1.png)

Hình 1.9: Mức power tuyệt đối tính bằng dBm (decibel tham chiếu theo 1 milliwatt).

Một biến thể của thang dBm cho cường độ tín hiệu âm thanh được dùng trong ngành thu âm phòng thu và kỹ thuật phát thanh truyền hình để chuẩn hoá mức âm lượng, gọi là thang *VU*. Meter VU thường thấy trên các thiết bị thu âm điện tử để cho biết tín hiệu được ghi có vượt quá giới hạn mức tín hiệu tối đa của thiết bị hay không, vượt quá thì sẽ xảy ra méo đáng kể. Thang “chỉ báo âm lượng” này được hiệu chuẩn theo thang dBm, nhưng không chỉ trực tiếp dBm cho bất kỳ tín hiệu nào ngoài các âm hình sin (sine-wave) ổn định. Đơn vị đo đúng của meter VU là *volume unit* (đơn vị âm lượng).

Khi làm việc với các tín hiệu tương đối lớn, và một thang dB tuyệt đối sẽ hữu ích để biểu diễn mức tín hiệu, đôi khi người ta dùng các thang decibel chuyên biệt có điểm tham chiếu lớn hơn mức 1 mW dùng trong dBm. Đó là trường hợp của thang *dBW*, với điểm tham chiếu 0 dBW đặt tại 1 Watt. Một thước đo power tuyệt đối khác gọi là thang *dBk* lấy 0 dBk tại 1 kW, tức 1000 Watt.

- **ÔN TẬP:**
- Đơn vị bel hoặc decibel cũng có thể được dùng để biểu diễn một phép đo power tuyệt đối chứ không chỉ một độ lợi hay suy hao tương đối. Với phép đo power âm thanh, 0 dB được định nghĩa là một điểm tham chiếu chuẩn của power bằng 1 picowatt trên mỗi mét vuông. Một thang dB khác phù hợp cho phép đo cường độ âm thanh được chuẩn hoá theo cùng tác động sinh lý như một âm 1000 Hz, và được gọi là thang *dBA*. Trong hệ này, 0 dBA được định nghĩa là âm thanh ở bất kỳ tần số nào có cùng mức tương đương sinh lý với một âm 1 picowatt trên mét vuông (picowatt-per-square-meter) ở 1000 Hz.
- Một thang dB điện có điểm tham chiếu tuyệt đối đã được xây dựng để dùng trong các hệ thống viễn thông. Gọi là thang *dBm*, điểm tham chiếu 0 dBm của nó được định nghĩa là 1 milliwatt power tín hiệu AC tiêu tán trên một tải 600 Ω.
- Meter *VU* đọc mức tín hiệu âm thanh theo dBm đối với tín hiệu hình sin (sine-wave). Vì đáp ứng của nó với các tín hiệu không phải sóng sin ổn định không giống dBm thực, đơn vị đo của nó là *volume unit* (đơn vị âm lượng).
- Các thang dB có điểm tham chiếu tuyệt đối lớn hơn thang dBm đã được phát minh cho các tín hiệu công suất cao (high-power). Thang *dBW* có điểm tham chiếu 0 dBW được định nghĩa là 1 Watt power. Thang *dBk* lấy 1 kW (1000 Watt) làm điểm tham chiếu không (zero-point).

## 1.7 Attenuator (bộ suy giảm)

Attenuator là linh kiện thụ động. Bàn về chúng cùng với decibel là thuận tiện. Attenuator làm yếu đi hay *làm suy giảm* (attenuate) đầu ra mức cao của một máy phát tín hiệu chẳng hạn, để cung cấp một tín hiệu mức thấp hơn cho những thứ như đầu vào anten (antenna) của một máy thu vô tuyến nhạy. (Hình 1.10) Attenuator có thể được tích hợp sẵn trong máy phát tín hiệu, hoặc là một thiết bị độc lập (stand-alone). Nó có thể cho một mức suy giảm cố định hoặc điều chỉnh được. Một khâu attenuator cũng có thể cách ly giữa nguồn và một tải gây rắc rối.

Với attenuator độc lập (stand-alone), nó phải được đặt nối tiếp giữa nguồn tín hiệu và tải bằng cách cắt hở đường tín hiệu như trong Hình 1.10. Ngoài ra, nó phải phối hợp với cả trở kháng nguồn **Z**<sub>I</sub> lẫn trở kháng tải **Z**<sub>O</sub>, đồng thời cho một mức suy giảm xác định. Trong mục này ta sẽ chỉ xét trường hợp đặc biệt, và phổ biến nhất, trong đó trở kháng nguồn và tải bằng nhau. Mục này không xét trường hợp trở kháng nguồn và tải không bằng nhau, vốn vẫn có thể được phối hợp bằng một khâu attenuator. Tuy nhiên, cách lập công thức phức tạp hơn.

![](images/p026_1.png)

Hình 1.10: Attenuator trở kháng không đổi được phối hợp với trở kháng nguồn Z<sub>I</sub> và trở kháng tải Z<sub>O</sub> . Với thiết bị tần số vô tuyến, Z là 50 Ω.

![](images/p026_2.png)

Hình 1.11: Attenuator khâu T và khâu Π là các dạng phổ biến.

Các cấu hình phổ biến là mạng **T** và mạng Π như trong Hình 1.11. Có thể ghép tầng nhiều khâu attenuator khi cần tín hiệu yếu hơn nữa, như trong Hình 1.19.

### 1.7.1 Decibel

Tỷ số điện áp, như được dùng trong thiết kế attenuator, thường được biểu diễn bằng decibel. Tỷ số điện áp (K dưới đây) phải được suy ra từ mức suy giảm tính bằng decibel. Tỷ số power biểu diễn bằng decibel thì cộng được. Ví dụ, một attenuator 10 dB nối tiếp sau là một attenuator 6 dB cho tổng mức suy giảm 16dB.

10 dB + 6 db = 16 dB

Sự thay đổi mức âm thanh được cảm nhận gần như tỷ lệ với logarithm của tỷ số power (P<sub>I</sub> / P<sub>O</sub>).

mức âm thanh = log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub>)

Thay đổi 1 dB về mức âm thanh người nghe hầu như không nhận ra, trong khi 2 db thì dễ nhận ra. Mức suy giảm 3 dB tương ứng với việc cắt power đi một nửa, còn độ lợi 3 db tương ứng với việc tăng gấp đôi mức power. Độ lợi -3 dB cũng giống như mức suy giảm +3 dB, tương ứng với một nửa mức power ban đầu.

Thay đổi power tính bằng decibel theo tỷ số power là:

dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub> )

Giả sử tải R<sub>I</sub> ở P<sub>I</sub> giống với resistor tải R<sub>O</sub> ở P<sub>O</sub> (R<sub>I</sub> = R<sub>O</sub>), số decibel có thể được suy ra từ tỷ số điện áp (V<sub>I</sub> / V<sub>O</sub>) hoặc tỷ số dòng điện (I<sub>I</sub> / I<sub>O</sub>):

P<sub>O</sub> = V <sub>O</sub> I<sub>O</sub> = V<sub>O</sub><sup>2</sup> / R = I<sub>O</sub> <sup>2</sup> R

P<sub>I</sub> = V<sub>I</sub> I<sub>I</sub> = V<sub>I</sub> <sup>2</sup> / R = I<sub>I</sub> <sup>2</sup> R

dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub> ) = 10 log<sub>10</sub>(V<sub>I</sub> <sup>2</sup> / V<sub>O</sub><sup>2</sup>) = 20 log<sub>10</sub>(V<sub>I</sub> /V<sub>O</sub> )

dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub> ) = 10 log<sub>10</sub>(I<sub>I</sub><sup>2</sup> / I<sub>O</sub><sup>2</sup>) = 20 log<sub>10</sub>(I<sub>I</sub>/I<sub>O</sub>)

Hai dạng phương trình decibel hay dùng nhất là:

dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub> ) hoặc dB = 20 log<sub>10</sub>(V<sub>I</sub> / V<sub>O</sub>)

Ta sẽ dùng dạng sau, vì ta cần tỷ số điện áp. Xin nhắc lại, dạng phương trình theo tỷ số điện áp chỉ áp dụng được khi hai resistor tương ứng bằng nhau. Tức là, điện trở nguồn và điện trở tải cần bằng nhau.

**Ví dụ:** Power đưa vào một attenuator là 10 Watt, power ra là 1 Watt. Tìm mức suy giảm tính bằng dB.

dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub> ) = 10 log<sub>10</sub> (10 /1) = 10 log<sub>10</sub> (10) = 10 (1) = 10 dB

**Ví dụ:** Tìm tỷ số suy giảm điện áp (K= (V<sub>I</sub> / V<sub>O</sub>)) của một attenuator 10 dB.

dB = 10= 20 log<sub>10</sub>(V<sub>I</sub> / V<sub>O</sub>)

10/20 = log<sub>10</sub>(V<sub>I</sub> / V<sub>O</sub>)

10<sup>10/20</sup> = 10<sup>log<sub>10</sub>(V<sub>I</sub>/V<sub>O</sub>)</sup>

3.16 = (V<sub>I</sub> / V<sub>O</sub>) = A<sub>P (ratio)</sub> *(ghi chú: đúng là K, tỷ số suy giảm điện áp)*

**Ví dụ:** Power đưa vào một attenuator là 100 milliwatt, power ra là 1 milliwatt. Tìm mức suy giảm tính bằng dB.

dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub> ) = 10 log<sub>10</sub> (100 /1) = 10 log<sub>10</sub> (100) = 10 (2) = 20 dB

**Ví dụ:** Tìm tỷ số suy giảm điện áp (K= (V<sub>I</sub> / V<sub>O</sub>)) của một attenuator 20 dB.

dB = 20= 20 log<sub>10</sub>(V<sub>I</sub> / V<sub>O</sub> )

10<sup>20/20</sup> = 10<sup>log<sub>10</sub>(V<sub>I</sub>/V<sub>O</sub>)</sup>

10 = (V<sub>I</sub> / V<sub>O</sub> ) = K

### 1.7.2 Attenuator khâu T (T-section)

Attenuator T và Π phải được nối với trở kháng nguồn **Z** và trở kháng tải **Z**. Các mũi tên **Z**-(arrows) hướng ra xa attenuator trong hình dưới đây thể hiện điều này. Các mũi tên **Z**-(arrows) hướng vào attenuator cho biết trở kháng nhìn vào attenuator, khi đầu bên kia có tải Z, là Z, trong trường hợp của ta Z=50 Ω. Trở kháng này là một hằng số (50 Ω) đối với mức suy giảm – trở kháng không đổi khi thay đổi mức suy giảm.

Bảng trong Hình 1.12 liệt kê giá trị resistor cho attenuator **T** và Π để phối hợp với nguồn/tải 50 Ω, như yêu cầu thông thường trong công việc tần số vô tuyến.

Ngành điện thoại và các công việc âm thanh khác thường yêu cầu phối hợp với 600 Ω. Hãy nhân mọi giá trị **R** với tỷ số (600/50) để hiệu chỉnh cho việc phối hợp 600 Ω. Nhân với 75/50 sẽ đổi các giá trị trong bảng để phối hợp với nguồn và tải 75 Ω.

![](images/p028_1.png)

Hình 1.12: Công thức tính các resistor của attenuator khâu T (T-section), cho trước K, tỷ số suy giảm điện áp, và Z<sub>I</sub> = Z<sub>O</sub> = 50 Ω.

Theo thông lệ, mức suy giảm được ghi bằng dB (decibel). Tuy vậy, ta cần tỷ số điện áp (hoặc dòng điện) **K** để tìm giá trị resistor từ các phương trình. Xem số hạng **dB/20** ở số mũ của **10** để tính tỷ số điện áp **K** từ dB, ở trên.

Cấu hình **T** (và Π ở dưới) được dùng phổ biến nhất vì chúng phối hợp được theo cả hai chiều. Tức là, đầu vào và đầu ra của attenuator có thể đổi đầu cho nhau mà vẫn phối hợp với trở kháng nguồn và tải, đồng thời cho cùng mức suy giảm.

Ngắt nguồn ra và nhìn sang phải tại **V**<sub>I</sub> , ta cần thấy tổ hợp nối tiếp song song của **R**<sub>1</sub>, **R**<sub>2</sub>, **R**<sub>1</sub> và **Z** trông như một điện trở tương đương **Z**<sub>IN</sub> , bằng với trở kháng nguồn/tải Z: (đầu ra được nối với một tải Z.)

Z<sub>IN</sub> = R<sub>1</sub> + (R<sub>2</sub> ||(R<sub>1</sub> + Z))

Ví dụ, thay các giá trị 10 dB từ bảng attenuator 50 Ω vào **R**<sub>1</sub> và **R**<sub>2</sub> như trong Hình 1.13.

Z<sub>IN</sub> = 25.97 + (35.14 ||(25.97 + 50))

Z<sub>IN</sub> = 25.97 + (35.14 || 75.97 )

Z<sub>IN</sub> = 25.97 + 24.03 = 50

Điều này cho thấy khi nhìn sang phải vào attenuator ví dụ (Hình 1.13) có tải 50 Ω, ta thấy 50 Ω.

Đặt lại máy phát nguồn, ngắt tải **Z** tại **V**<sub>O</sub>, và nhìn sang trái, do tính đối xứng, ta sẽ được cùng phương trình như trên cho trở kháng tại **V**<sub>O</sub>. Hơn nữa, ba resistor phải có giá trị sao cho tạo ra mức suy giảm yêu cầu từ đầu vào tới đầu ra. Điều này đạt được nhờ các phương trình cho **R**<sub>1</sub> và **R**<sub>2</sub> ở trên, áp dụng cho attenuator **T** (**T**-attenuator) dưới đây.

![](images/p029_1.png)

Hình 1.13: Attenuator khâu T (T-section) 10 dB để chèn giữa nguồn và tải 50 Ω.

### 1.7.3 Attenuator khâu PI (PI-section)

Bảng trong Hình 1.14 liệt kê giá trị resistor cho attenuator Π phối hợp với nguồn/tải 50 Ω ở một số mức suy giảm thông dụng. Các resistor ứng với những mức suy giảm khác có thể được tính từ các phương trình.

![](images/p029_2.png)

Hình 1.14: Công thức tính các resistor của attenuator khâu Π (Π-section), cho trước K, tỷ số suy giảm điện áp, và Z<sub>I</sub> = Z<sub>O</sub> = 50 Ω.

Các công thức trên áp dụng cho attenuator π (π-attenuator) dưới đây.

![](images/p030_1.png)

Hình 1.15: Ví dụ attenuator khâu Π (Π-section) 10 dB để phối hợp với nguồn và tải 50 Ω.

Cần những giá trị resistor nào cho cả hai attenuator Π để có mức suy giảm 10 dB khi phối hợp với nguồn và tải 50 Ω?

Mức **10 dB** tương ứng với tỷ số suy giảm điện áp **K=3.16** ở dòng áp chót của bảng trên. Hãy chuyển các giá trị resistor ở dòng đó sang các resistor trên sơ đồ mạch trong Hình 1.15.

### 1.7.4 Attenuator khâu L (L-section)

Bảng trong Hình 1.16 liệt kê giá trị resistor cho attenuator **L** để phối hợp với nguồn/tải 50 Ω. Bảng trong Hình 1.17 liệt kê giá trị resistor cho một dạng thay thế. Lưu ý rằng các giá trị resistor không giống nhau.

![](images/p030_2.png)

Hình 1.16: Bảng attenuator khâu L (L-section) cho trở kháng nguồn và tải 50 Ω.

Các công thức trên áp dụng cho attenuator **L** dưới đây.

### 1.7.5 Attenuator T bắc cầu (bridged T)

Bảng trong Hình 1.18 liệt kê giá trị resistor cho attenuator **T** bắc cầu để phối hợp với nguồn và tải 50 Ω. Attenuator T bắc cầu (bridged-T) không được dùng nhiều. Tại sao vậy?

![](images/p031_1.png)

Hình 1.17: Bảng attenuator khâu L (L-section) dạng thay thế cho trở kháng nguồn và tải 50 Ω.

![](images/p031_2.png)

Hình 1.18: Công thức và bảng rút gọn cho khâu attenuator T bắc cầu (bridged-T), Z = 50 Ω.

### 1.7.6 Ghép tầng các khâu

Có thể ghép tầng các khâu attenuator như trong Hình 1.19 để có mức suy giảm lớn hơn mức một khâu đơn lẻ có thể cho. Ví dụ, hai attenuator 10 db có thể được ghép tầng để cho mức suy giảm 20 dB, vì các giá trị dB cộng được với nhau. Tỷ số suy giảm điện áp **K** hay **V**<sub>I</sub> **/V**<sub>O</sub> của một khâu attenuator 10 dB là 3.16. Tỷ số suy giảm điện áp của hai khâu ghép tầng là tích của hai giá trị **K**, tức 3.16x3.16=10 cho hai khâu ghép tầng.

![](images/p032_1.png)

Hình 1.19: Các khâu attenuator ghép tầng: mức suy giảm dB cộng được với nhau.

Có thể tạo mức suy giảm biến đổi theo từng bước rời rạc bằng một attenuator chuyển mạch. Ví dụ trong Hình 1.20, vẽ ở vị trí 0 dB, có thể cho mức suy giảm từ 0 đến 7 dB bằng cách bật cộng thêm không khâu nào, một hoặc nhiều khâu.

![](images/p032_2.png)

Hình 1.20: Attenuator chuyển mạch: mức suy giảm thay đổi theo từng bước rời rạc.

Attenuator nhiều khâu thông thường có nhiều khâu hơn so với hình trên. Thêm một khâu 3 hoặc 8 dB vào hình trên cho phép thiết bị bao quát tới 10 dB và hơn nữa. Các mức tín hiệu thấp hơn đạt được bằng cách thêm các khâu 10 dB và 20 dB, hoặc một khâu 16 dB theo bội số nhị phân.

### 1.7.7 Attenuator RF

Với công việc tần số vô tuyến (RF) (<1000 Mhz), từng khâu phải được lắp trong các ngăn có che chắn để ngăn ghép điện dung nếu muốn đạt các mức tín hiệu thấp hơn ở những tần số cao nhất. Từng khâu của các attenuator chuyển mạch ở mục trước được lắp trong các ngăn có che chắn. Có thể áp dụng thêm các biện pháp khác để mở rộng dải tần lên quá 1000 Mhz. Việc này đòi hỏi chế tạo từ các phần tử điện trở không chân (lead-less) có hình dạng đặc biệt.

Hình 1.21 cho thấy một attenuator khâu T (T-section) đồng trục gồm các thanh điện trở và một đĩa điện trở. Kết cấu này dùng được tới vài gigahertz. Phiên bản Π đồng trục sẽ có một thanh điện trở nằm giữa hai đĩa điện trở trong đường dây đồng trục như trong Hình 1.22.

![](images/p033_1.png)

Hình 1.21: Attenuator T đồng trục (T-attenuator) cho công việc tần số vô tuyến.

![](images/p033_2.png)

Hình 1.22: Attenuator Π đồng trục (Π-attenuator) cho công việc tần số vô tuyến.

Các đầu nối RF, không vẽ, được gắn vào hai đầu của các attenuator T và Π ở trên. Các đầu nối này cho phép ghép tầng từng attenuator, ngoài việc nối giữa nguồn và tải. Ví dụ, có thể đặt một attenuator 10 dB giữa một nguồn tín hiệu gây rắc rối và đầu vào của một máy phân tích phổ đắt tiền. Dù có thể ta không cần đến mức suy giảm đó, thiết bị đo đắt tiền vẫn được bảo vệ khỏi nguồn nhờ mọi quá áp đều bị làm suy giảm.

**Tóm tắt: Attenuator**

- Một *attenuator* làm giảm một tín hiệu đầu vào xuống mức thấp hơn.
- Mức suy giảm được ghi bằng *decibel* (dB). Các giá trị decibel cộng được với nhau đối với các khâu attenuator ghép tầng.
- dB theo tỷ số power: dB = 10 log<sub>10</sub>(P<sub>I</sub> / P<sub>O</sub>)
- dB theo tỷ số điện áp: dB = 20 log<sub>10</sub>(V<sub>I</sub> / V<sub>O</sub>)
- Attenuator khâu *T* và khâu Π là các cấu hình mạch phổ biến nhất.

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Colin Barnard** (tháng 11 năm 2003): Sửa thông tin về quê hương của Alexander Graham Bell (Scotland, không phải Hoa Kỳ).
