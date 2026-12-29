# Chương 2: LÝ THUYẾT LINH KIỆN BÁN DẪN (SOLID-STATE DEVICE THEORY)

## 2.1 Giới thiệu

Chương này sẽ trình bày phần vật lý đứng sau hoạt động của các linh kiện semiconductor và cho thấy các nguyên lý đó được áp dụng như thế nào trong một số loại linh kiện semiconductor khác nhau. Các chương tiếp theo sẽ chủ yếu bàn về các khía cạnh thực tế của những linh kiện này trong mạch và lược bỏ lý thuyết nhiều nhất có thể.

## 2.2 Vật lý lượng tử

*“Tôi nghĩ có thể nói chắc rằng không ai hiểu cơ học lượng tử.”*

**Nhà vật lý Richard P. Feynman**

Nói rằng việc phát minh ra các linh kiện semiconductor là một cuộc cách mạng không hề quá lời. Đây không chỉ là một thành tựu công nghệ ấn tượng, mà còn mở đường cho những phát triển làm thay đổi xã hội hiện đại một cách không thể xoá nhoà. Linh kiện semiconductor đã giúp hiện thực hoá điện tử thu nhỏ, gồm máy tính, một số loại thiết bị chẩn đoán và điều trị y khoa, và các thiết bị viễn thông phổ thông, đó là mới kể một vài ứng dụng của công nghệ này.

Nhưng đằng sau cuộc cách mạng công nghệ này là một cuộc cách mạng còn lớn hơn trong khoa học nói chung: lĩnh vực *vật lý lượng tử*. Không có bước nhảy vọt này trong hiểu biết về thế giới tự nhiên, việc phát triển các linh kiện semiconductor (và những linh kiện điện tử tiên tiến hơn vẫn đang được phát triển) sẽ không bao giờ có thể xảy ra. Vật lý lượng tử là một lĩnh vực khoa học phức tạp đến khó tin. Chương này chỉ là một phần tổng quan ngắn gọn. Khi những nhà khoa học tầm cỡ như Feynman nói rằng “không ai hiểu [nó],” bạn có thể chắc chắn rằng đó là một chủ đề phức tạp. Tuy vậy, nếu không có hiểu biết cơ bản về vật lý lượng tử, hay ít nhất là hiểu những khám phá khoa học dẫn tới việc hình thành nó, thì không thể hiểu được các linh kiện điện tử semiconductor hoạt động như thế nào và vì sao. Hầu hết các sách nhập môn điện tử tôi đã đọc đều cố giải thích semiconductor theo vật lý “cổ điển”, kết quả là gây bối rối nhiều hơn là giúp hiểu.

Nhiều người trong chúng ta đã thấy những sơ đồ nguyên tử trông đại loại như Hình 2.1.

![](images/p037_1.png)

Hình 2.1: Nguyên tử Rutherford: các electron âm quay quanh một hạt nhân dương nhỏ.

Những hạt vật chất nhỏ bé gọi là *proton* và *neutron* tạo nên phần trung tâm của nguyên tử; các *electron* quay quanh giống như các hành tinh quay quanh một ngôi sao. Hạt nhân mang điện tích dương nhờ có các proton (neutron hoàn toàn không mang điện tích), còn điện tích âm cân bằng của nguyên tử nằm ở các electron đang quay quanh. Các electron âm bị hút về phía các proton dương giống như các hành tinh bị Mặt Trời hút bằng lực hấp dẫn, nhưng quỹ đạo vẫn ổn định nhờ chuyển động của các electron. Ta có được mô hình nguyên tử phổ biến này nhờ công trình của Ernest Rutherford, người vào khoảng năm 1911 đã xác định bằng thực nghiệm rằng điện tích dương của nguyên tử tập trung trong một lõi nhỏ xíu, đặc, chứ không phân bố đều trên khắp đường kính như một nhà nghiên cứu trước đó, J.J. Thomson, đã đề xuất.

Thí nghiệm tán xạ của Rutherford là bắn phá một lá vàng mỏng bằng các hạt alpha mang điện dương như trong Hình 2.2. Hai nghiên cứu sinh trẻ H. Geiger và E. Marsden đã gặp những kết quả bất ngờ. Một vài hạt Alpha bị lệch đi những góc lớn. Một vài hạt Alpha bị tán xạ ngược (back-scattering), bật lại gần 180<sup>o</sup>. Phần lớn các hạt đi xuyên qua lá vàng mà không bị lệch, cho thấy lá vàng phần lớn là khoảng trống. Việc một vài hạt alpha bị lệch lớn cho thấy sự hiện diện của một hạt nhân mang điện dương cực nhỏ.

![](images/p038_1.png)

Hình 2.2: Tán xạ Rutherford: một chùm hạt alpha bị một lá vàng mỏng làm tán xạ.

Dù mô hình nguyên tử của Rutherford giải thích dữ liệu thực nghiệm tốt hơn mô hình của Thomson, nó vẫn chưa hoàn hảo. Người ta tiếp tục nỗ lực xác định cấu trúc nguyên tử, và những nỗ lực này đã góp phần mở đường cho những khám phá kỳ lạ của vật lý lượng tử. Ngày nay hiểu biết của chúng ta về nguyên tử phức tạp hơn khá nhiều. Tuy nhiên, bất chấp cuộc cách mạng của vật lý lượng tử và đóng góp của nó vào hiểu biết về cấu trúc nguyên tử, hình ảnh nguyên tử như hệ mặt trời (solar-system) của Rutherford đã ăn sâu vào nhận thức phổ thông tới mức nó vẫn tồn tại trong một số lĩnh vực học tập ngay cả khi không còn phù hợp.

Hãy xem đoạn mô tả ngắn này về các electron trong nguyên tử, trích từ một sách giáo khoa điện tử phổ biến:

*Do đó, các electron âm đang quay quanh bị hút về phía hạt nhân dương, điều này dẫn ta tới câu hỏi tại sao các electron không bay vào hạt nhân của nguyên tử. Câu trả lời là các electron đang quay vẫn giữ quỹ đạo ổn định của chúng nhờ hai lực bằng nhau nhưng ngược chiều. Lực ly tâm hướng ra ngoài tác dụng lên các electron do chuyển động quỹ đạo cân bằng với lực hút hướng vào trong (hướng tâm) đang cố kéo các electron về phía hạt nhân do các điện tích trái dấu.*

Theo đúng mô hình Rutherford, tác giả này hình dung các electron như những khối vật chất đặc chuyển động trên các quỹ đạo tròn, lực hút hướng vào hạt nhân mang điện trái dấu được cân bằng bởi chuyển động của chúng. Việc nhắc tới “lực ly tâm” là không đúng về mặt kỹ thuật (kể cả với các hành tinh đang quay), nhưng dễ được bỏ qua vì nó được chấp nhận rộng rãi: trên thực tế, không có thứ lực nào đẩy *bất kỳ* vật thể đang quay nào *ra xa* tâm quỹ đạo của nó. Có vẻ như vậy là vì quán tính của một vật có xu hướng giữ cho nó chuyển động thẳng, và vì quỹ đạo là sự lệch liên tục (gia tốc) khỏi chuyển động thẳng (straight-line), nên luôn có sự chống lại do quán tính đối với bất kỳ lực nào đang hút vật về phía tâm quỹ đạo (hướng tâm), dù đó là lực hấp dẫn, lực hút tĩnh điện, hay thậm chí là lực căng của một liên kết cơ khí.

Tuy nhiên, vấn đề thực sự của cách giải thích này nằm ngay ở ý tưởng các electron chuyển động trên quỹ đạo tròn. Một sự thật có thể kiểm chứng là điện tích chuyển động có gia tốc sẽ phát ra bức xạ điện từ, và sự thật này đã được biết đến ngay từ thời Rutherford. Vì chuyển động quỹ đạo là một dạng gia tốc (vật đang quay luôn có gia tốc lệch khỏi chuyển động thẳng (straight-line) bình thường), các electron ở trạng thái quay quanh lẽ ra phải phát ra bức xạ giống như bùn văng ra từ một chiếc lốp đang quay. Các electron được gia tốc theo đường tròn trong những máy gia tốc hạt gọi là *synchrotron* được biết là có làm như vậy, và kết quả được gọi là *bức xạ synchrotron*. Nếu các electron mất năng lượng theo cách này, quỹ đạo của chúng rốt cuộc sẽ suy giảm, dẫn tới va chạm với hạt nhân mang điện dương. Tuy vậy, điều này thường không xảy ra bên trong nguyên tử. Thật vậy, các “quỹ đạo” electron ổn định đáng kinh ngạc trong một dải điều kiện rộng.

Hơn nữa, các thí nghiệm với nguyên tử bị “kích thích” cho thấy năng lượng điện từ do một nguyên tử phát ra chỉ xuất hiện ở những tần số nhất định, xác định. Các nguyên tử bị “kích thích” bởi tác động bên ngoài như ánh sáng được biết là hấp thụ năng lượng đó và trả lại nó dưới dạng sóng điện từ có những tần số cụ thể, giống như một âm thoa luôn ngân ở một cao độ cố định dù bị gõ theo cách nào. Khi ánh sáng do một nguyên tử bị kích thích phát ra được một lăng kính tách thành các tần số (màu) thành phần, những vạch màu riêng biệt xuất hiện trong quang phổ, và mẫu vạch phổ là duy nhất đối với nguyên tố đó. Hiện tượng này thường được dùng để nhận diện các nguyên tố, và thậm chí đo tỷ lệ của từng nguyên tố trong một hợp chất hoặc hỗn hợp hoá học. Theo mô hình nguyên tử hệ mặt trời (solar-system) của Rutherford (coi electron là những khối vật chất tự do quay ở bất kỳ bán kính nào) và các định luật vật lý cổ điển, nguyên tử bị kích thích lẽ ra phải trả lại năng lượng trên một dải tần số gần như vô hạn chứ không phải chỉ một vài tần số chọn lọc. Nói cách khác, nếu mô hình của Rutherford là đúng, sẽ không có hiệu ứng “âm thoa”, và quang phổ do bất kỳ nguyên tử nào phát ra sẽ hiện ra như một dải màu liên tục chứ không phải vài vạch riêng biệt.

Một nhà nghiên cứu tiên phong tên là Niels Bohr đã cố gắng cải tiến mô hình của Rutherford sau khi học tập vài tháng trong phòng thí nghiệm của Rutherford vào năm 1912. Trong nỗ lực dung hoà các phát hiện của những nhà vật lý khác (đáng chú ý nhất là Max Planck và Albert Einstein), Bohr cho rằng mỗi electron có một lượng năng lượng nhất định, cụ thể, và quỹ đạo của chúng được *lượng tử hoá* sao cho mỗi electron chỉ có thể chiếm một số vị trí nhất định quanh hạt nhân, giống như những viên bi bị giữ trên các rãnh tròn quanh hạt nhân chứ không phải những vệ tinh tự do (free-ranging) như trước đây người ta vẫn hình dung. (Hình 2.3) Để tôn trọng các định luật điện từ học và điện tích có gia tốc, Bohr gọi những “quỹ đạo” này là *trạng thái dừng* (stationary states) để tránh hàm ý rằng chúng đang chuyển động.

Dù nỗ lực đầy tham vọng của Bohr nhằm định hình lại (re-framing) cấu trúc nguyên tử theo cách khớp hơn với kết quả thực nghiệm là một cột mốc trong vật lý, nó vẫn chưa hoàn chỉnh. Phân tích toán học của ông dự đoán các hiện tượng thực nghiệm tốt hơn các phân tích của những mô hình trước, nhưng vẫn còn một số câu hỏi chưa được trả lời về việc *vì sao* electron lại hành xử theo những cách kỳ lạ như vậy. Khẳng định rằng electron tồn tại ở các trạng thái dừng, được lượng tử hoá quanh hạt nhân giải thích dữ liệu thực nghiệm tốt hơn mô hình của Rutherford, nhưng ông không biết điều gì buộc electron phải biểu hiện ở những trạng thái cụ thể đó. Câu trả lời cho câu hỏi đó phải đến từ một nhà vật lý khác, Louis de Broglie, khoảng một thập kỷ sau.

![](images/p040_1.png)

Hình 2.3: Nguyên tử hydro Bohr (quỹ đạo vẽ đúng tỷ lệ) chỉ cho phép electron ở các orbital rời rạc. Electron rơi từ n=3,4,5 hoặc 6 xuống n=2 tạo nên dãy vạch phổ Balmer.

De Broglie đề xuất rằng electron, cũng như photon (hạt ánh sáng), biểu hiện cả tính chất giống hạt (particle-like) lẫn tính chất giống sóng (wave-like). Dựa trên đề xuất này, ông cho rằng phân tích các electron quay quanh hạt nhân từ góc độ sóng thay vì góc độ hạt có thể giải thích hợp lý hơn bản chất lượng tử hoá của chúng. Thật vậy, một bước đột phá khác trong hiểu biết đã đạt được.

![](images/p040_2.png)

Hình 2.4: Dây dao động ở tần số cộng hưởng giữa hai điểm cố định tạo thành **sóng đứng**.

Nguyên tử theo de Broglie gồm các electron tồn tại dưới dạng *sóng đứng*, một hiện tượng mà các nhà vật lý đã biết rõ dưới nhiều dạng. Giống như sợi dây được gảy của một nhạc cụ (Hình 2.4) dao động ở tần số cộng hưởng, với các “nút” và “bụng” ở những vị trí ổn định dọc theo chiều dài của nó. De Broglie hình dung các electron quanh nguyên tử tồn tại như những sóng đứng uốn quanh một vòng tròn như trong Hình 2.5.

Electron chỉ có thể tồn tại ở những “quỹ đạo” nhất định, xác định quanh hạt nhân vì đó là những khoảng cách duy nhất mà hai đầu sóng khớp với nhau. Ở bất kỳ bán kính nào khác, sóng sẽ giao thoa triệt tiêu với chính nó và do đó không còn tồn tại.

![](images/p041_1.png)

Hình 2.5: Electron “quay quanh” dưới dạng sóng đứng quanh hạt nhân, (a) hai chu kỳ mỗi vòng quỹ đạo, (b) ba chu kỳ mỗi vòng quỹ đạo.

Giả thuyết của de Broglie vừa cho chỗ dựa toán học vừa cho một phép tương tự vật lý thuận tiện để giải thích các trạng thái lượng tử hoá của electron trong nguyên tử, nhưng mô hình nguyên tử của ông vẫn chưa hoàn chỉnh. Tuy vậy, chỉ trong vài năm, các nhà vật lý Werner Heisenberg và Erwin Schrodinger, làm việc độc lập với nhau, đã phát triển từ khái niệm lưỡng tính vật chất-sóng (matter-wave) của de Broglie để tạo ra các mô hình chặt chẽ hơn về mặt toán học cho các hạt hạ nguyên tử.

Bước tiến lý thuyết này, từ mô hình sóng đứng sơ khai của de Broglie tới mô hình ma trận của Heisenberg và mô hình phương trình vi phân của Schrodinger, được đặt tên là *cơ học lượng tử*, và nó đưa vào thế giới các hạt hạ nguyên tử một đặc tính khá gây sốc: đặc tính xác suất, hay tính bất định. Theo lý thuyết lượng tử mới, không thể xác định chính xác vị trí *và* chính xác động lượng của một hạt cùng một lúc. Cách giải thích phổ biến của “nguyên lý bất định” này là nó là một sai số đo (tức là khi cố đo chính xác vị trí của một electron, bạn tác động vào động lượng của nó và vì thế không thể biết động lượng trước khi đo vị trí là bao nhiêu, và ngược lại). Hàm ý đáng kinh ngạc của cơ học lượng tử là các hạt thực ra không có vị trí *và* động lượng chính xác, mà cân bằng hai đại lượng này theo cách sao cho độ bất định kết hợp của chúng không bao giờ giảm xuống dưới một giá trị tối thiểu nhất định.

Dạng quan hệ “bất định” này cũng tồn tại ở những lĩnh vực khác ngoài cơ học lượng tử. Như đã bàn trong chương “Mixed-Frequency AC Signals” ở tập II của bộ sách này, có một quan hệ loại trừ lẫn nhau giữa độ chắc chắn của dữ liệu miền thời gian (time-domain) và dữ liệu miền tần số (frequency-domain) của một dạng sóng. Nói đơn giản, ta càng biết chính xác (các) tần số thành phần của nó thì càng kém chính xác về biên độ theo thời gian của nó, và ngược lại. Xin trích lại lời của chính tôi:

*Một dạng sóng có thời lượng vô hạn (số chu kỳ vô hạn) có thể được phân tích với độ chính xác tuyệt đối, nhưng máy tính càng có ít chu kỳ để phân tích thì phân tích càng kém chính xác. . . Sóng lặp lại càng ít chu kỳ thì tần số của nó càng kém chắc chắn. Đẩy khái niệm này tới cực điểm logic của nó, một xung ngắn – một dạng sóng thậm chí không hoàn thành một chu kỳ – thực ra không có tần số, mà đóng vai trò như một dải tần số vô hạn. Nguyên lý này chung cho mọi hiện tượng dựa trên sóng (wave-based), chứ không chỉ điện áp và dòng điện AC.*

Để xác định chính xác biên độ của một tín hiệu biến thiên, ta phải lấy mẫu nó trong một khoảng thời gian rất hẹp. Tuy nhiên, làm vậy sẽ hạn chế tầm nhìn của ta về tần số của sóng. Ngược lại, để xác định tần số của sóng với độ chính xác cao, ta phải lấy mẫu nó qua nhiều chu kỳ, nghĩa là ta mất tầm nhìn về biên độ của nó tại bất kỳ thời điểm cụ thể nào. Vì vậy, ta không thể đồng thời biết biên độ tức thời và tần số tổng thể của bất kỳ sóng nào với độ chính xác vô hạn. Lạ hơn nữa, độ bất định này còn hơn nhiều so với sự thiếu chính xác của người quan sát; nó nằm ngay trong bản chất của sóng. Không phải là với công nghệ phù hợp thì có thể đo chính xác *cả* biên độ tức thời lẫn tần số cùng một lúc. Đúng theo nghĩa đen, một sóng không thể cùng lúc có một biên độ tức thời chính xác và một tần số chính xác.

Độ bất định tối thiểu của vị trí và động lượng của một hạt do Heisenberg và Schrodinger biểu diễn không liên quan gì tới giới hạn của phép đo; mà nó là một tính chất nội tại của bản chất lưỡng tính vật chất-sóng (matter-wave) của hạt. Vì vậy, electron thực ra không tồn tại trong “quỹ đạo” của chúng như những mẩu vật chất được xác định chính xác, hay thậm chí như những dạng sóng được xác định chính xác, mà như những “đám mây” – thuật ngữ kỹ thuật là *wavefunction* (hàm sóng) – của phân bố xác suất, như thể mỗi electron bị “trải” hay “nhoè” ra trên một dải vị trí và động lượng.

Quan điểm triệt để này, coi electron là những đám mây không chính xác, thoạt nhìn dường như mâu thuẫn với nguyên lý ban đầu về các trạng thái electron lượng tử hoá: rằng electron tồn tại trong những “quỹ đạo” rời rạc, xác định quanh hạt nhân nguyên tử. Xét cho cùng, chính khám phá đó đã dẫn tới việc hình thành lý thuyết lượng tử để giải thích nó. Thật kỳ lạ khi một lý thuyết được phát triển để giải thích hành vi rời rạc của electron rốt cuộc lại tuyên bố rằng electron tồn tại như những “đám mây” chứ không phải những mẩu vật chất rời rạc. Tuy nhiên, hành vi lượng tử hoá của electron không phụ thuộc vào việc electron có giá trị vị trí và động lượng xác định, mà phụ thuộc vào những tính chất khác gọi là *số lượng tử*. Về bản chất, cơ học lượng tử gạt bỏ những khái niệm thông thường về vị trí tuyệt đối và động lượng tuyệt đối, và thay chúng bằng những khái niệm tuyệt đối thuộc loại không có gì tương tự trong trải nghiệm thông thường.

Dù electron được biết là tồn tại ở những dạng xác suất phân bố mơ hồ, “giống đám mây” (cloud-like), chứ không phải những mẩu vật chất rời rạc, những “đám mây” đó lại có những đặc điểm khác *là* rời rạc. Bất kỳ electron nào trong nguyên tử cũng có thể được mô tả bằng bốn đại lượng số (các *số lượng tử* đã nhắc ở trên), gọi là số lượng tử **Chính** (Principal), số lượng tử **Mô-men động lượng** (Angular Momentum), số lượng tử **Từ** (Magnetic) và số lượng tử **Spin**. Sau đây là tóm tắt ý nghĩa của từng số:

**Số lượng tử chính (Principal Quantum Number):** Ký hiệu bằng chữ **n**, số này mô tả *lớp vỏ* (shell) mà electron nằm trong đó. Một “lớp vỏ” electron là một vùng không gian quanh hạt nhân nguyên tử mà electron được phép tồn tại trong đó, tương ứng với các mẫu “sóng đứng” ổn định của de Broglie và Bohr. Electron có thể “nhảy” từ lớp vỏ này sang lớp vỏ khác, nhưng không thể tồn tại *giữa* các vùng lớp vỏ.

Số lượng tử chính phải là một số nguyên dương (một số nguyên, lớn hơn hoặc bằng 1). Nói cách khác, số lượng tử chính của một electron không thể là 1/2 hay -3. Các giá trị nguyên này không được chọn tuỳ ý, mà đạt được qua bằng chứng thực nghiệm về quang phổ ánh sáng: các tần số (màu) khác nhau của ánh sáng do nguyên tử hydro bị kích thích phát ra tuân theo một dãy phụ thuộc về mặt toán học vào những giá trị nguyên cụ thể như minh hoạ trong Hình 2.3.

Mỗi lớp vỏ có khả năng chứa nhiều electron. Một phép so sánh cho các lớp vỏ electron là các dãy ghế đồng tâm của một khán đài vòng cung (amphitheater). Giống như một người ngồi trong khán đài phải chọn một dãy để ngồi (không thể ngồi *giữa* các dãy), electron phải “chọn” một lớp vỏ cụ thể để “ngồi”. Cũng như các dãy trong khán đài, các lớp vỏ ngoài cùng chứa nhiều electron hơn các lớp vỏ bên trong. Ngoài ra, electron có xu hướng tìm lớp vỏ thấp nhất còn trống, như người trong khán đài tìm chỗ ngồi gần sân khấu trung tâm nhất. Số lớp vỏ càng cao, năng lượng của các electron trong đó càng lớn.

Số electron tối đa mà một lớp vỏ có thể chứa được mô tả bằng phương trình 2n<sup>2</sup>, trong đó “n” là số lượng tử chính. Như vậy, lớp vỏ thứ nhất (n=1) có thể chứa 2 electron; lớp vỏ thứ hai (n=2) chứa 8 electron, và lớp vỏ thứ ba (n=3) chứa 18 electron. (Hình 2.6)

![](images/p043_1.png)

Hình 2.6: Số lượng tử chính n và số electron tối đa trên mỗi lớp vỏ đều được dự đoán bằng 2(n<sup>2</sup>), và đã được quan sát thấy. Các orbital không vẽ đúng tỷ lệ.

Trước đây, các lớp vỏ electron trong nguyên tử được ký hiệu bằng chữ cái thay vì bằng số. Lớp vỏ thứ nhất (n=1) được gọi là K, lớp vỏ thứ hai (n=2) là L, lớp vỏ thứ ba (n=3) là M, lớp vỏ thứ tư (n=4) là N, lớp vỏ thứ năm (n=5) là O, lớp vỏ thứ sáu (n=6) là P, và lớp vỏ thứ bảy (n=7) là Q.

**Số lượng tử mô-men động lượng (Angular Momentum Quantum Number):** Một lớp vỏ gồm các *phân lớp* (subshell). Có thể ta sẽ có xu hướng nghĩ phân lớp chỉ là những phần chia nhỏ đơn giản của lớp vỏ, như các làn xe chia một con đường. Phân lớp kỳ lạ hơn nhiều. Phân lớp là những vùng không gian mà “đám mây” electron được phép tồn tại, và các phân lớp khác nhau thực sự có *hình dạng* khác nhau. Phân lớp thứ nhất có dạng hình cầu, (Hình 2.7(s) ) điều này hợp lý khi hình dung như một đám mây electron bao quanh hạt nhân nguyên tử theo ba chiều. Tuy nhiên, phân lớp thứ hai giống một quả tạ đôi, gồm hai “thuỳ” nối với nhau tại một điểm gần tâm nguyên tử. (Hình 2.7(p) ) Phân lớp thứ ba thường giống một bộ bốn “thuỳ” tụ quanh hạt nhân nguyên tử. Hình dạng các phân lớp này gợi nhớ tới những hình vẽ biểu diễn cường độ tín hiệu anten vô tuyến, với những vùng hình thuỳ (lobe-shaped) phình ra từ anten theo nhiều hướng. (Hình 2.7(d) )

Các số lượng tử mô-men động lượng hợp lệ là số nguyên dương giống như số lượng tử chính, nhưng còn gồm cả số không. Các số lượng tử này của electron được ký hiệu bằng chữ **l**. Số phân lớp trong một lớp vỏ bằng số lượng tử chính của lớp vỏ đó. Như vậy, lớp vỏ thứ nhất (n=1) có một phân lớp, đánh số 0; lớp vỏ thứ hai (n=2) có hai phân lớp, đánh số 0 và 1; lớp vỏ thứ ba (n=3) có ba phân lớp, đánh số 0, 1 và 2.

Một quy ước cũ hơn để mô tả phân lớp dùng chữ cái thay vì số. Theo cách ký hiệu này, phân lớp thứ nhất (l=0) được ký hiệu là *s*, phân lớp thứ hai (l=1) là *p*, phân lớp thứ ba (l=2) là *d*, và phân lớp thứ tư (l=3) là *f*. Các chữ cái này lấy từ các từ *sharp*, *principal* (đừng nhầm với số lượng tử chính, *n*), *diffuse*, và *fundamental*. Bạn vẫn sẽ thấy quy ước ký hiệu này trong nhiều bảng tuần hoàn, dùng để ký hiệu cấu hình electron của các lớp vỏ ngoài cùng, hay lớp vỏ *hoá trị* (valence), của nguyên tử. (Hình 2.8)

![](images/p044_1.png)

Hình 2.7: Các orbital: (s) Đối xứng theo ba chiều. (p) Vẽ: p<sub>x</sub>, một trong ba hướng có thể có (p<sub>x</sub>, p<sub>y</sub>, p<sub>z</sub> ), quanh các trục tương ứng của chúng. (d) Vẽ: d<sub>x</sub><sup>2</sup>-<sub>y</sub> <sup>2</sup> tương tự d<sub>xy</sub>, d<sub>yz</sub>, d<sub>xz</sub> . Vẽ: d<sub>z</sub><sup>2</sup>. Số hướng có thể có của orbital d (d-orbital): năm.

![](images/p044_2.png)

Hình 2.8: (a) Biểu diễn Bohr của nguyên tử Bạc, (b) Biểu diễn phân lớp của Ag, chia các lớp vỏ thành phân lớp (số lượng tử góc l). Sơ đồ này không hàm ý gì về vị trí thực của electron, mà biểu diễn các mức năng lượng.

**Số lượng tử từ (Magnetic Quantum Number):** Số lượng tử từ của một electron phân loại hướng mà hình dạng phân lớp của nó chỉ tới. Các “thuỳ” của phân lớp chỉ theo nhiều hướng. Các hướng khác nhau này được gọi là *orbital*. Với phân lớp thứ nhất (s; l=0), vốn giống một hình cầu không chỉ theo “hướng” nào, nên chỉ có một orbital. Với phân lớp thứ hai (p; l=1) trong mỗi lớp vỏ, vốn giống những quả tạ đôi chỉ theo ba hướng có thể có. Hãy hình dung ba quả tạ đôi cắt nhau tại gốc toạ độ, mỗi quả nằm dọc theo một trục khác nhau trong không gian toạ độ ba trục (three-axis).

Các giá trị số hợp lệ của số lượng tử này là các số nguyên từ -l tới l, và được ký hiệu là **m**<sub>l</sub> trong vật lý nguyên tử và **l**<sub>z</sub> trong vật lý hạt nhân. Để tính số orbital trong một phân lớp bất kỳ, hãy nhân đôi số phân lớp rồi cộng 1, (2·l + 1). Ví dụ, phân lớp thứ nhất (l=0) trong bất kỳ lớp vỏ nào chứa một orbital duy nhất, đánh số 0; phân lớp thứ hai (l=1) trong bất kỳ lớp vỏ nào chứa ba orbital, đánh số -1, 0 và 1; phân lớp thứ ba (l=2) chứa năm orbital, đánh số -2, -1, 0, 1 và 2; và cứ thế.

Giống số lượng tử chính, số lượng tử từ ra đời trực tiếp từ bằng chứng thực nghiệm: Hiệu ứng Zeeman, tức sự tách vạch phổ khi đặt một chất khí bị ion hoá trong từ trường, do đó có tên số lượng tử “từ”.

**Số lượng tử spin (Spin Quantum Number):** Giống số lượng tử từ, tính chất này của electron nguyên tử được phát hiện qua thực nghiệm. Quan sát kỹ các vạch phổ cho thấy mỗi vạch thực ra là một cặp vạch nằm rất sát nhau (closely-spaced), và người ta đặt giả thuyết rằng cái gọi là (so-called) *cấu trúc tinh tế* (fine structure) này là do mỗi electron “tự quay” (spinning) quanh một trục như một hành tinh. Các electron có “spin” khác nhau sẽ phát ra ánh sáng có tần số hơi khác nhau khi bị kích thích. Tên “spin” được gán cho số lượng tử này. Khái niệm electron tự quay nay đã lỗi thời, vì nó hợp với quan điểm (sai) coi electron là những mẩu vật chất rời rạc hơn là những “đám mây”; nhưng cái tên vẫn còn.

Số lượng tử spin được ký hiệu là **m**<sub>s</sub> trong vật lý nguyên tử và **s**<sub>z</sub> trong vật lý hạt nhân. Với mỗi orbital trong mỗi phân lớp của mỗi lớp vỏ, có thể có hai electron, một có spin +1/2 và một có spin -1/2.

Nhà vật lý Wolfgang Pauli đã xây dựng một nguyên lý giải thích cách sắp xếp electron trong nguyên tử theo các số lượng tử này. Nguyên lý của ông, gọi là *nguyên lý loại trừ Pauli* (Pauli exclusion principle), phát biểu rằng không có hai electron nào trong cùng một nguyên tử có thể chiếm đúng cùng một trạng thái lượng tử. Tức là, mỗi electron trong nguyên tử có một bộ số lượng tử duy nhất. Điều này giới hạn số electron có thể chiếm một orbital, phân lớp và lớp vỏ bất kỳ.

Dưới đây là cách sắp xếp electron của nguyên tử hydro:

![](images/p045_1.png)

Với một proton trong hạt nhân, cần một electron để cân bằng tĩnh điện cho nguyên tử (điện tích dương của proton được cân bằng chính xác bởi điện tích âm của electron). Electron duy nhất này nằm ở lớp vỏ thấp nhất (n=1), phân lớp thứ nhất (l=0), trong orbital duy nhất (hướng không gian) của phân lớp đó (m<sub>l</sub>=0), với giá trị spin 1/2. Một cách thông dụng để mô tả sự sắp xếp này là liệt kê các electron theo lớp vỏ và phân lớp của chúng, theo một quy ước gọi là *ký hiệu quang phổ* (spectroscopic notation). Trong cách ký hiệu này, số lớp vỏ được ghi bằng một số nguyên, phân lớp bằng một chữ cái (s,p,d,f), và tổng số electron trong phân lớp (mọi orbital, mọi spin) bằng một chỉ số trên. Như vậy, hydro, với electron đơn độc nằm ở mức cơ bản, được mô tả là 1s<sup>1</sup>.

Chuyển sang nguyên tử kế tiếp (theo thứ tự số nguyên tử), ta có nguyên tố helium:

![](images/p046_1.png)

Một nguyên tử helium có hai proton trong hạt nhân, và điều này đòi hỏi hai electron để cân bằng điện tích dương gấp đôi (double-positive). Vì hai electron – một có spin=1/2 và một có spin=-1/2 – vừa vào một orbital, cấu hình electron của helium không cần thêm phân lớp hay lớp vỏ nào để chứa electron thứ hai.

Tuy nhiên, một nguyên tử cần từ ba electron trở lên *sẽ* cần thêm phân lớp để chứa hết các electron, vì lớp vỏ thấp nhất (n=1) chỉ vừa hai electron. Hãy xét nguyên tử kế tiếp trong dãy số nguyên tử tăng dần, lithium:

![](images/p046_2.png)

Một nguyên tử lithium dùng một phần dung lượng của lớp vỏ L (n=2). Lớp vỏ này thực ra có tổng dung lượng tám electron (dung lượng lớp vỏ tối đa = 2n<sup>2</sup> electron). Nếu ta xem xét cách sắp xếp của nguyên tử có lớp vỏ L được lấp đầy hoàn toàn, ta sẽ thấy mọi tổ hợp phân lớp, orbital và spin đều có electron chiếm chỗ:

![](images/p047_1.png)

Thông thường, khi ghi ký hiệu quang phổ của một nguyên tử, các lớp vỏ đã được lấp đầy hoàn toàn sẽ được bỏ qua, và chỉ ghi lớp vỏ chưa đầy, hoặc lớp vỏ đầy có mức cao nhất (highest-level). Ví dụ, nguyên tố neon (vẽ trong hình minh hoạ trước), có hai lớp vỏ được lấp đầy hoàn toàn, có thể được mô tả theo ký hiệu quang phổ đơn giản là 2p<sup>6</sup> thay vì 1s<sup>2</sup>2s<sup>2</sup>2p<sup>6</sup>. Lithium, với lớp vỏ K được lấp đầy hoàn toàn và một electron đơn độc ở lớp vỏ L, có thể được mô tả đơn giản là 2s<sup>1</sup> thay vì 1s<sup>2</sup>2s<sup>1</sup>.

Việc bỏ qua các lớp vỏ mức thấp (lower-level) đã được lấp đầy hoàn toàn không chỉ là để ký hiệu cho tiện. Nó còn minh hoạ một nguyên lý cơ bản của hoá học: hành vi hoá học của một nguyên tố chủ yếu được quyết định bởi các lớp vỏ chưa đầy của nó. Cả hydro lẫn lithium đều có một electron duy nhất ở lớp vỏ ngoài cùng (lần lượt là 1s<sup>1</sup> và 2s<sup>1</sup>), khiến hai nguyên tố này có một số tính chất giống nhau. Cả hai đều có tính phản ứng rất mạnh, và phản ứng theo cách gần giống nhau (liên kết với các nguyên tố tương tự theo những cách tương tự). Việc lithium có lớp vỏ K được lấp đầy hoàn toàn nằm bên dưới lớp vỏ L gần như trống (almost-vacant) chẳng quan trọng mấy: lớp vỏ L chưa đầy mới là lớp vỏ quyết định hành vi hoá học của nó.

Các nguyên tố có lớp vỏ ngoài cùng được lấp đầy hoàn toàn được xếp vào nhóm *khí hiếm* (noble), và nổi bật ở chỗ gần như hoàn toàn không phản ứng (non-reactivity) với các nguyên tố khác. Những nguyên tố này từng được xếp là *trơ* (inert), khi người ta nghĩ rằng chúng hoàn toàn không phản ứng, nhưng nay đã biết là chúng tạo hợp chất với các nguyên tố khác trong những điều kiện cụ thể.

Vì các nguyên tố có cấu hình electron giống nhau ở (các) lớp vỏ ngoài cùng biểu hiện những tính chất hoá học tương tự, Dmitri Mendeleev đã sắp xếp các nguyên tố khác nhau vào một bảng theo nguyên tắc đó. Bảng như vậy được gọi là *bảng tuần hoàn các nguyên tố*, và các bảng hiện đại tuân theo dạng tổng quát này trong Hình 2.9.

![](images/p048_1.png)

Hình 2.9: Bảng tuần hoàn các nguyên tố hoá học.

Dmitri Mendeleev, một nhà hoá học người Nga, là người đầu tiên xây dựng bảng tuần hoàn các nguyên tố. Dù Mendeleev sắp xếp bảng của mình theo khối lượng nguyên tử thay vì số nguyên tử, và tạo ra một bảng chưa hữu ích bằng các bảng tuần hoàn hiện đại, công trình của ông vẫn là một ví dụ xuất sắc về chứng minh khoa học. Nhận thấy các mẫu tuần hoàn (tính chất hoá học tương tự theo khối lượng nguyên tử), Mendeleev đặt giả thuyết rằng mọi nguyên tố đều phải khớp vào sơ đồ có trật tự này. Khi phát hiện những ô “trống” trong bảng, ông đã theo logic của trật tự sẵn có và đặt giả thuyết về sự tồn tại của những nguyên tố cho đến lúc đó chưa được phát hiện. Việc những nguyên tố đó sau này được phát hiện đã đem lại tính chính danh khoa học cho giả thuyết của Mendeleev, thúc đẩy những khám phá về sau, và dẫn tới dạng bảng tuần hoàn mà ngày nay ta dùng.

Đây là cách khoa học *nên* vận hành: các giả thuyết được theo đuổi tới kết luận logic của chúng, và được chấp nhận, sửa đổi hoặc bác bỏ tuỳ theo dữ liệu thực nghiệm có khớp với các kết luận đó hay không. Bất kỳ kẻ ngốc nào cũng có thể đưa ra một giả thuyết sau khi sự việc đã rồi (after-the-fact) để giải thích dữ liệu thực nghiệm có sẵn, và nhiều người làm vậy. Điều phân biệt một giả thuyết khoa học với suy đoán *post hoc* là việc dự đoán dữ liệu thực nghiệm tương lai chưa được thu thập, và khả năng bị bác bỏ do kết quả của dữ liệu đó. Mạnh dạn theo đuổi một giả thuyết tới (các) kết luận logic của nó và dám dự đoán kết quả của các thí nghiệm tương lai không phải là một bước nhảy niềm tin giáo điều, mà là một phép thử công khai đối với giả thuyết đó, mở cho bất kỳ ai có thể đưa ra dữ liệu mâu thuẫn thách thức. Nói cách khác, giả thuyết khoa học luôn “mạo hiểm” vì nó tuyên bố dự đoán được kết quả của những thí nghiệm chưa được tiến hành, và do đó có thể bị bác bỏ nếu thí nghiệm không diễn ra như dự đoán. Vì vậy, nếu một giả thuyết dự đoán thành công kết quả của các thí nghiệm được lặp lại, tính sai của nó bị bác bỏ.

Cơ học lượng tử, ban đầu là một giả thuyết và sau đó là một lý thuyết, đã chứng tỏ là cực kỳ thành công trong việc dự đoán kết quả thực nghiệm, vì thế mức độ tin cậy khoa học dành cho nó rất cao. Tuy vậy, nhiều nhà khoa học có lý do để tin rằng nó là một lý thuyết chưa hoàn chỉnh, vì các dự đoán của nó đúng ở thang vật lý vi mô hơn là ở kích thước *vĩ mô* (macroscopic), nhưng dù sao đây vẫn là một lý thuyết vô cùng hữu ích trong việc giải thích và dự đoán tương tác của các hạt và nguyên tử.

Như bạn đã thấy trong chương này, vật lý lượng tử là thiết yếu để mô tả và dự đoán nhiều hiện tượng khác nhau. Trong mục tiếp theo, ta sẽ thấy tầm quan trọng của nó đối với độ dẫn điện của các chất rắn, kể cả semiconductor. Nói đơn giản, không có gì trong hoá học hay vật lý chất rắn (solid-state) hợp lý trong khuôn khổ lý thuyết phổ biến coi electron là những mẩu vật chất rời rạc quay tít quanh hạt nhân nguyên tử như những vệ tinh thu nhỏ. Chỉ khi xem electron là những “hàm sóng” tồn tại ở các trạng thái xác định, rời rạc thì hành vi đều đặn và có tính tuần hoàn của vật chất mới được giải thích.

- **ÔN TẬP:**
- Electron trong nguyên tử tồn tại trong những “đám mây” xác suất phân bố, chứ không phải những mẩu vật chất rời rạc quay quanh hạt nhân như những vệ tinh nhỏ xíu như các hình minh hoạ nguyên tử thông thường vẫn vẽ.
- Từng electron quanh một hạt nhân nguyên tử tìm tới những “trạng thái” duy nhất, được mô tả bằng bốn *số lượng tử*: *Số lượng tử chính*, gọi là *lớp vỏ*; *Số lượng tử mô-men động lượng*, gọi là *phân lớp*; *Số lượng tử từ*, mô tả *orbital* (hướng của phân lớp); và *Số lượng tử spin*, hay gọi tắt là *spin*. Các trạng thái này được lượng tử hoá, nghĩa là electron không có điều kiện “ở giữa” (in-between) nào ngoài các trạng thái khớp với sơ đồ đánh số lượng tử.
- *Số lượng tử chính* (*n*) mô tả mức cơ bản hay lớp vỏ mà electron nằm trong đó. Số này càng lớn, bán kính của đám mây electron tính từ hạt nhân nguyên tử càng lớn, và năng lượng của electron đó càng lớn. Số lượng tử chính là số tự nhiên (số nguyên dương).
- *Số lượng tử mô-men động lượng* (*l*) mô tả hình dạng của đám mây electron trong một lớp vỏ hay mức cụ thể, và thường được gọi là “phân lớp.” Số phân lớp (hình dạng đám mây electron) trong một lớp vỏ bất kỳ bằng số lượng tử chính của lớp vỏ đó. Số lượng tử mô-men động lượng là các số nguyên dương bắt đầu từ không và kết thúc ở giá trị nhỏ hơn số lượng tử chính một đơn vị (n-1).
- *Số lượng tử từ* (*m*<sub>l</sub>) mô tả hướng của một phân lớp (hình dạng đám mây electron). Một phân lớp có thể có số hướng khác nhau bằng 2 lần (2-times) số phân lớp (*l*) cộng 1, (2l+1) (Ví dụ với l=1, ml= -1, 0, 1) và mỗi hướng duy nhất được gọi là một *orbital*. Các số này là số nguyên trải từ giá trị âm của số phân lớp (*l*) qua 0 tới giá trị dương của số phân lớp.
- *Số lượng tử spin* (*m*<sub>s</sub>) mô tả một tính chất khác của electron, và có thể có giá trị +1/2 hoặc -1/2.
- *Nguyên lý loại trừ Pauli* phát biểu rằng không có hai electron nào trong một nguyên tử có thể có chung đúng cùng một bộ số lượng tử. Vì vậy, mỗi orbital chứa không quá hai electron (spin=1/2 và spin=-1/2), mỗi phân lớp có *2l+1* orbital, và mỗi lớp vỏ có *n* phân lớp, không hơn.
- *Ký hiệu quang phổ* là một quy ước để ghi cấu hình electron của một nguyên tử. Lớp vỏ được ghi bằng số tự nhiên, tiếp theo là chữ cái phân lớp (s,p,d,f), với các chỉ số trên cho biết tổng số electron nằm trong từng phân lớp tương ứng.
- Hành vi hoá học của một nguyên tử chỉ được quyết định bởi các electron ở các lớp vỏ chưa đầy. Các lớp vỏ mức thấp (Low-level) đã được lấp đầy hoàn toàn có rất ít hoặc không có ảnh hưởng tới đặc tính liên kết hoá học của các nguyên tố.
- Các nguyên tố có lớp vỏ electron được lấp đầy hoàn toàn gần như hoàn toàn không phản ứng, và được gọi là *khí hiếm* (noble) (trước đây gọi là *trơ*, inert).

## 2.3 Hoá trị và cấu trúc tinh thể

**Hoá trị (Valence):** Các electron ở lớp vỏ ngoài cùng, hay lớp vỏ hoá trị, được gọi là electron *hoá trị* (valence). Các electron hoá trị này quyết định tính chất hoá học của các nguyên tố hoá học. Chính những electron này tham gia phản ứng hoá học với các nguyên tố khác. Một quy tắc hoá học quá đơn giản hoá, áp dụng được cho các phản ứng đơn giản, là các nguyên tử cố gắng tạo một lớp vỏ ngoài cùng đầy đủ 8 electron (hai đối với lớp vỏ L). Nguyên tử có thể cho đi vài electron để lộ ra một lớp vỏ đầy đủ bên dưới. Nguyên tử có thể nhận vài electron để hoàn thiện lớp vỏ. Hai quá trình này tạo ra ion từ nguyên tử. Nguyên tử thậm chí có thể dùng chung electron với nhau nhằm hoàn thiện lớp vỏ ngoài cùng. Quá trình này tạo ra liên kết phân tử. Tức là, các nguyên tử kết hợp lại để tạo thành một phân tử.

Ví dụ, các nguyên tố nhóm I: Li, Na, K, Cu, Ag và Au có một electron hoá trị duy nhất. (Hình 2.10) Các nguyên tố này đều có tính chất hoá học tương tự nhau. Các nguyên tử này dễ dàng cho đi một electron để phản ứng với các nguyên tố khác. Khả năng dễ dàng cho đi một electron khiến các nguyên tố này là những chất dẫn điện tuyệt vời.

![](images/p051_1.png)

Hình 2.10: Các nguyên tố nhóm IA trong bảng tuần hoàn: Li, Na và K, và các nguyên tố nhóm IB: Cu, Ag và Au có một electron ở lớp vỏ ngoài cùng, hay lớp vỏ hoá trị, electron này dễ bị cho đi. Electron ở các lớp vỏ bên trong: Với n= 1, 2, 3, 4; 2n<sup>2</sup> = 2, 8, 18, 32.

Các nguyên tố nhóm VIIA: Fl *(ghi chú: đúng là F)*, Cl, Br và I đều có 7 electron ở lớp vỏ ngoài cùng. Các nguyên tố này dễ dàng nhận một electron để lấp đầy lớp vỏ ngoài cùng với đủ 8 electron. (Hình 2.11) Nếu các nguyên tố này nhận một electron, một ion âm được tạo thành từ nguyên tử trung hoà. Những nguyên tố không cho đi electron này là chất cách điện.

![](images/p051_2.png)

Hình 2.11: Các nguyên tố nhóm VIIA trong bảng tuần hoàn: F, Cl, Br và I với 7 electron hoá trị dễ dàng nhận một electron khi phản ứng với các nguyên tố khác.

Ví dụ, một nguyên tử Cl nhận một electron từ một nguyên tử Na để trở thành ion Cl<sup>−</sup> như trong Hình 2.12. Một *ion* là một hạt mang điện được tạo thành từ một nguyên tử bằng cách cho đi hoặc nhận một electron. Khi nguyên tử Na cho đi một electron, nó trở thành ion Na<sup>+</sup>. Đó là cách các nguyên tử Na và Cl kết hợp để tạo thành NaCl, muối ăn, thực chất là Na<sup>+</sup>Cl<sup>−</sup>, một cặp ion. Na<sup>+</sup> và Cl<sup>−</sup> mang điện tích trái dấu nên hút nhau.

Natri clorua kết tinh theo cấu trúc lập phương như trong Hình 2.16. Mô hình này không vẽ đúng tỷ lệ để thể hiện cấu trúc ba chiều. Các ion Na<sup>+</sup>Cl<sup>−</sup> thực ra được xếp giống như những lớp bi chồng lên nhau. Cấu trúc tinh thể lập phương dễ vẽ này minh hoạ rằng một tinh thể rắn có thể chứa các hạt mang điện.

Các nguyên tố nhóm VIIIA: He, Ne, Ar, Kr, Xe đều có 8 electron ở lớp vỏ hoá trị. (Hình dưới đây) Tức là, lớp vỏ hoá trị đã đầy đủ, nghĩa là các nguyên tố này không cho đi cũng không nhận electron. Chúng cũng không dễ tham gia phản ứng hoá học vì các nguyên tố nhóm VIIIA không dễ kết hợp với các nguyên tố khác. Trong những năm gần đây, các nhà hoá học đã ép Xe và Kr tạo được một vài hợp chất, tuy nhiên điều này không áp dụng cho mục đích thảo luận của chúng ta. Các nguyên tố này là chất cách điện tốt và ở thể khí ở nhiệt độ phòng.

![](images/p052_1.png)

Hình 2.12: Nguyên tử Natri trung hoà cho một electron cho nguyên tử Clo trung hoà, tạo thành các ion Na<sup>+</sup> và Cl<sup>−</sup>.

![](images/p052_2.png)

Hình 2.13: Các nguyên tố nhóm VIIIA: He, Ne, Ar, Kr, Xe phần lớn không phản ứng vì lớp vỏ hoá trị đã đầy đủ.

Các nguyên tố nhóm IVA: C, Si, Ge, có 4 electron ở lớp vỏ hoá trị như trong Hình 2.14, tạo hợp chất bằng cách dùng chung electron với các nguyên tố khác mà không tạo ion. Liên kết bằng electron dùng chung này được gọi là *liên kết cộng hoá trị* (covalent bonding). Lưu ý rằng nguyên tử ở giữa (và mở rộng ra là các nguyên tử khác) đã hoàn thiện lớp vỏ hoá trị của nó bằng cách dùng chung electron. Lưu ý rằng hình vẽ là biểu diễn liên kết hai chiều (2-d), trong khi thực tế là ba chiều (3-d). Chính nhóm IVA này là nhóm ta quan tâm vì tính chất bán dẫn của nó.

**Cấu trúc tinh thể (Crystal structure):** Hầu hết các chất vô cơ sắp xếp nguyên tử (hoặc ion) của chúng thành một mảng có trật tự gọi là *tinh thể*. Các đám mây electron bên ngoài của các nguyên tử tương tác với nhau một cách có trật tự. Ngay cả kim loại cũng được cấu tạo từ các tinh thể ở mức vi mô. Nếu một mẫu kim loại được đánh bóng quang học, rồi ăn mòn bằng acid, cấu trúc *vi tinh thể* (microcrystalline) vi mô sẽ hiện ra như trong Hình 2.15. Cũng có thể mua, với chi phí đáng kể, các mẫu kim loại đơn tinh thể từ những nhà cung cấp chuyên biệt. Đánh bóng và ăn mòn một mẫu như vậy sẽ không thấy cấu trúc vi tinh thể nào. Hầu như mọi kim loại công nghiệp đều là đa tinh thể. Ngược lại, hầu hết các semiconductor hiện đại là linh kiện đơn tinh thể. Ta chủ yếu quan tâm tới các cấu trúc đơn tinh thể.

Nhiều kim loại mềm và dễ biến dạng bằng các kỹ thuật gia công kim loại khác nhau. Các vi tinh thể bị biến dạng khi gia công kim loại. Ngoài ra, các electron hoá trị tự do di chuyển khắp mạng tinh thể, và từ tinh thể này sang tinh thể khác. Các electron hoá trị không thuộc về một nguyên tử cụ thể nào, mà thuộc về mọi nguyên tử.

![](images/p053_1.png)

Hình 2.14: (a) Các nguyên tố nhóm IVA: C, Si, Ge có 4 electron ở lớp vỏ hoá trị, (b) hoàn thiện lớp vỏ hoá trị bằng cách dùng chung electron với các nguyên tố khác.

![](images/p053_2.png)

Hình 2.15: (a) Mẫu kim loại, (b) đã đánh bóng, (c) đã ăn mòn bằng acid để lộ cấu trúc vi tinh thể.

Cấu trúc tinh thể cứng trong Hình 2.16 gồm một mẫu lặp lại đều đặn của các ion Na dương và các ion Cl âm. Các nguyên tử Na và Cl tạo thành ion Na<sup>+</sup> và Cl<sup>−</sup> bằng cách chuyển một electron từ Na sang Cl, không có electron tự do. Electron không tự do di chuyển khắp mạng tinh thể, đây là điểm khác so với kim loại. Các ion cũng không tự do. Các ion bị giữ cố định tại chỗ trong cấu trúc tinh thể. Tuy vậy, các ion được tự do di chuyển nếu tinh thể NaCl bị hoà tan trong nước. Nhưng khi đó tinh thể không còn tồn tại. Cấu trúc đều đặn, lặp lại đã mất. Khi nước bay hơi, các ion Na<sup>+</sup> và Cl<sup>−</sup> lắng đọng thành những tinh thể mới vì các ion trái dấu hút nhau. Vật liệu ion tạo thành cấu trúc tinh thể do lực hút tĩnh điện mạnh giữa các ion trái dấu.

Các semiconductor ở Nhóm 14 (trước đây thuộc Nhóm IV) tạo thành mẫu liên kết tứ diện, dùng các electron ở orbital s và p quanh nguyên tử, dùng chung các liên kết cặp electron (electron-pair) với bốn nguyên tử lân cận. (Hình 2.18(a) ). Các nguyên tố Nhóm 14 có bốn electron ngoài cùng: hai ở orbital s hình cầu (s-orbital) và hai ở các orbital p (p-orbitals). Một trong các orbital p (p-orbitals) không có electron. Ba orbital p (p-orbitals) lai hoá với orbital s (s-orbital) để tạo thành bốn orbital phân tử sp<sup>3</sup>. Bốn đám mây electron này đẩy nhau tới khoảng cách tứ diện đều quanh nguyên tử Si, đồng thời bị hạt nhân dương hút, như trong Hình 2.17.

Mọi nguyên tử semiconductor, Si, Ge hay C (kim cương), đều liên kết hoá học với bốn nguyên tử khác bằng *liên kết cộng hoá trị*, tức liên kết bằng electron dùng chung. Hai electron có thể dùng chung một orbital nếu chúng có số lượng tử spin ngược nhau. Như vậy, một electron chưa ghép cặp có thể dùng chung một orbital với một electron của nguyên tử khác. Điều này tương ứng với sự chồng lấn, Hình 2.18(a), của các đám mây electron, hay sự liên kết. Hình 2.18 (b) là một phần tư thể tích ô cơ sở cấu trúc tinh thể kim cương vẽ trong Hình 2.19 tại gốc toạ độ. Các liên kết đặc biệt bền trong kim cương, và yếu dần khi đi xuống nhóm IV tới silicon và germanium. Silicon và germanium đều tạo tinh thể có cấu trúc kim cương.

![](images/p054_1.png)

Hình 2.16: Tinh thể NaCl có cấu trúc lập phương.

![](images/p054_2.png)

Hình 2.17: Một electron orbital s (s-orbital) và ba electron orbital p (p-orbital) lai hoá, tạo thành bốn orbital phân tử sp<sup>3</sup>.

![](images/p055_1.png)

Hình 2.18: (a) Liên kết tứ diện của nguyên tử Si. (b) dẫn tới 1/4 ô cơ sở lập phương

*Ô cơ sở* (unit cell) kim cương là khối xây dựng cơ bản của tinh thể. Hình 2.19 cho thấy bốn nguyên tử (màu đậm) liên kết với bốn nguyên tử khác trong thể tích của ô. Điều này tương đương với việc đặt một khối như Hình 2.18(b) tại gốc toạ độ trong Hình 2.19, rồi đặt thêm ba khối nữa trên các mặt kề nhau để lấp đầy cả khối lập phương. Sáu nguyên tử nằm ở giữa mỗi mặt trong sáu mặt của khối lập phương, có hai liên kết. Hai liên kết còn lại tới các khối lập phương kề bên được lược bỏ cho rõ. Trong tám góc khối lập phương, bốn nguyên tử liên kết với một nguyên tử bên trong khối. Bốn nguyên tử còn lại liên kết ở đâu? Bốn nguyên tử kia liên kết với các khối lập phương kề bên của tinh thể. Hãy nhớ rằng dù bốn nguyên tử ở góc không có liên kết nào trong khối lập phương, mọi nguyên tử trong tinh thể đều liên kết thành một phân tử khổng lồ. Một tinh thể semiconductor được xây dựng từ các bản sao của ô cơ sở này.

Tinh thể thực chất là một phân tử. Một nguyên tử liên kết cộng hoá trị với bốn nguyên tử khác, các nguyên tử này lại liên kết với bốn nguyên tử khác nữa, và cứ thế. Mạng tinh thể tương đối cứng, chống lại biến dạng. Rất ít electron tự giải phóng để dẫn điện trong tinh thể. Một tính chất của semiconductor là khi một electron được giải phóng, một khoảng trống mang điện dương hình thành và cũng góp phần dẫn điện.

- **ÔN TẬP**
- Nguyên tử cố gắng tạo lớp vỏ ngoài cùng, hay lớp vỏ hoá trị, đầy đủ 8 electron (8-electrons) (2 electron (2-electrons) đối với lớp vỏ trong cùng). Nguyên tử có thể cho đi vài electron để lộ ra một lớp vỏ 8 electron bên dưới, nhận vài electron để hoàn thiện lớp vỏ, hoặc dùng chung electron để hoàn thiện lớp vỏ.
- Nguyên tử thường tạo thành những mảng ion hoặc nguyên tử có trật tự trong một cấu trúc cứng gọi là tinh thể.
- Một nguyên tử trung hoà có thể tạo thành ion dương bằng cách cho đi một electron.
- Một nguyên tử trung hoà có thể tạo thành ion âm bằng cách nhận một electron
- Các semiconductor nhóm IVA: C, Si, Ge kết tinh theo cấu trúc kim cương. Mỗi nguyên tử trong tinh thể là một phần của một phân tử khổng lồ, liên kết với bốn nguyên tử khác.

![](images/p056_1.png)

Hình 2.19: Si, Ge và C (kim cương) tạo thành cấu trúc lập phương tâm mặt đan xen.

- Hầu hết các linh kiện semiconductor được chế tạo từ đơn tinh thể.

## 2.4 Lý thuyết vùng năng lượng của chất rắn

Vật lý lượng tử mô tả trạng thái của electron trong nguyên tử theo sơ đồ bốn thành phần (four-fold) của các *số lượng tử*. Các số lượng tử mô tả những *trạng thái được phép* mà electron có thể có trong nguyên tử. Dùng phép so sánh với khán đài vòng cung, các số lượng tử mô tả có bao nhiêu dãy và bao nhiêu ghế. Từng electron có thể được mô tả bằng tổ hợp các số lượng tử, giống như một khán giả trong khán đài được xếp vào một dãy và ghế cụ thể.

Giống như khán giả trong khán đài di chuyển giữa các ghế và các dãy, electron có thể thay đổi trạng thái của mình, miễn là có chỗ trống để chúng vào và có năng lượng sẵn có. Vì mức lớp vỏ liên quan chặt chẽ với lượng năng lượng mà electron có, các cú “nhảy” giữa các mức lớp vỏ (và thậm chí phân lớp) đòi hỏi trao đổi năng lượng. Nếu một electron muốn chuyển lên một lớp vỏ bậc cao hơn (higher-order), nó cần được cung cấp thêm năng lượng từ một nguồn bên ngoài. Dùng phép so sánh khán đài, một người cần thêm năng lượng để chuyển lên một dãy ghế cao hơn, vì người đó phải leo lên độ cao lớn hơn chống lại lực hấp dẫn. Ngược lại, một electron “nhảy” xuống lớp vỏ thấp hơn sẽ nhả ra một phần năng lượng của nó, giống như một người nhảy xuống một dãy ghế thấp hơn, năng lượng bị tiêu hao biểu hiện thành nhiệt và âm thanh.

Không phải cú “nhảy” nào cũng như nhau. Nhảy giữa các lớp vỏ khác nhau đòi hỏi trao đổi năng lượng đáng kể, nhưng nhảy giữa các phân lớp hoặc giữa các orbital đòi hỏi trao đổi ít hơn.

Khi các nguyên tử kết hợp tạo thành chất, các lớp vỏ, phân lớp và orbital ngoài cùng hợp nhất lại, tạo ra nhiều mức năng lượng sẵn có hơn cho electron. Khi một số lượng lớn nguyên tử nằm gần nhau, các mức năng lượng sẵn có này tạo thành một *vùng* (band) gần như liên tục mà trong đó electron có thể di chuyển như minh hoạ trong Hình 2.20

![](images/p057_1.png)

Hình 2.20: Sự chồng lấn vùng năng lượng electron trong các nguyên tố kim loại.

Chính độ rộng của các vùng này và khoảng cách của chúng tới các electron hiện có quyết định các electron đó linh động tới mức nào khi đặt trong điện trường. Trong các chất kim loại, các vùng trống chồng lấn với các vùng có chứa electron, nghĩa là electron của một nguyên tử có thể chuyển sang một trạng thái mà bình thường là mức cao hơn (higher-level) mà chỉ cần thêm rất ít hoặc không cần thêm năng lượng. Vì vậy, các electron ngoài cùng được gọi là “tự do,” sẵn sàng di chuyển theo tiếng gọi của điện trường.

Sự chồng lấn vùng không xảy ra ở mọi chất, dù có bao nhiêu nguyên tử nằm gần nhau. Ở một số chất, vẫn còn một khoảng cách đáng kể giữa vùng cao nhất có chứa electron (cái gọi là (so-called) *vùng hoá trị*, valence band) và vùng kế tiếp, vốn trống (cái gọi là (so-called) *vùng dẫn*, conduction band). Xem Hình 2.21. Kết quả là, các electron hoá trị bị “ràng buộc” với nguyên tử của chúng và không thể trở nên linh động trong chất nếu không được cung cấp một lượng năng lượng đáng kể. Những chất này là chất cách điện.

Các vật liệu thuộc loại *semiconductor* có một khoảng cách hẹp giữa vùng hoá trị và vùng dẫn. Vì vậy, lượng năng lượng cần thiết để đẩy một electron hoá trị lên vùng dẫn, nơi nó trở nên linh động, là khá nhỏ. (Hình 2.22)

Ở nhiệt độ thấp, có ít năng lượng nhiệt để đẩy electron hoá trị vượt qua khoảng cách này, và vật liệu bán dẫn hoạt động giống chất cách điện hơn. Tuy nhiên, ở nhiệt độ cao hơn, năng lượng nhiệt của môi trường trở nên đủ để đẩy electron vượt qua khoảng cách, và vật liệu sẽ dẫn điện tốt hơn.

Khó có thể dự đoán tính dẫn điện của một chất bằng cách xem xét cấu hình electron của các nguyên tử cấu thành nó. Dù các kim loại dẫn điện tốt nhất (bạc, đồng và vàng) đều có phân lớp *s* ngoài cùng chứa một electron duy nhất, quan hệ giữa độ dẫn điện và số electron hoá trị không nhất thiết nhất quán:

![](images/p058_1.png)

Hình 2.21: Sự tách vùng năng lượng electron trong các chất cách điện.

![](images/p058_2.png)

Hình 2.22: Sự tách vùng năng lượng electron trong các chất bán dẫn, (a) rất nhiều nguyên tử bán dẫn nằm gần nhau vẫn tạo ra một vùng cấm (band gap) đáng kể, (b) rất nhiều nguyên tử kim loại nằm gần nhau để tham chiếu.

![](images/p059_1.png)

Cấu hình vùng năng lượng electron do hợp chất của các nguyên tố khác nhau tạo ra khó có thể liên hệ đơn giản với cấu hình electron của các nguyên tố cấu thành nó.

- **ÔN TẬP:**
- Cần năng lượng để đưa một electron từ vùng hoá trị lên một vùng cao hơn chưa có electron, tức vùng dẫn. Cần nhiều năng lượng hơn để chuyển giữa các lớp vỏ, ít hơn để chuyển giữa các phân lớp.
- Vì vùng hoá trị và vùng dẫn chồng lấn nhau trong kim loại, chỉ cần ít năng lượng là giải phóng được một electron. Kim loại là chất dẫn điện tuyệt vời.
- Khoảng cách lớn giữa vùng hoá trị và vùng dẫn của chất cách điện đòi hỏi năng lượng cao để giải phóng một electron. Vì vậy, chất cách điện không dẫn điện.
- Semiconductor có một khoảng cách nhỏ, không chồng lấn (non-overlapping), giữa vùng hoá trị và vùng dẫn. Semiconductor tinh khiết không phải chất cách điện tốt cũng không phải chất dẫn điện tốt. Semiconductor là chất bán dẫn (semi-conductive).

## 2.5 Electron và “lỗ trống”

Semiconductor tinh khiết là chất cách điện tương đối tốt so với kim loại, dù kém xa một chất cách điện thực thụ như thuỷ tinh. Để hữu ích trong các ứng dụng semiconductor, *semiconductor thuần* (intrinsic semiconductor, semiconductor tinh khiết không pha tạp) phải có không quá một nguyên tử tạp chất trên 10 tỷ nguyên tử semiconductor. Điều này giống như một hạt muối lẫn trong một toa tàu chở hàng đầy đường. Semiconductor không tinh khiết, hay bẩn, dẫn điện tốt hơn đáng kể, dù không bằng kim loại. Vì sao lại như vậy? Để trả lời câu hỏi đó, ta phải xem cấu trúc electron của những vật liệu như vậy trong Hình 2.23.

Hình 2.23 (a) cho thấy bốn electron ở lớp vỏ hoá trị của một semiconductor tạo liên kết cộng hoá trị với bốn nguyên tử khác. Đây là phiên bản dàn phẳng, dễ vẽ hơn, của Hình 2.19. Mọi electron của một nguyên tử đều bị ràng buộc trong bốn liên kết cộng hoá trị, tức các cặp electron dùng chung. Electron không tự do di chuyển khắp mạng tinh thể. Vì vậy, semiconductor thuần, tinh khiết, là chất cách điện tương đối tốt so với kim loại.

Năng lượng nhiệt đôi khi có thể giải phóng một electron khỏi mạng tinh thể như trong Hình 2.23 (b). Electron này tự do dẫn điện khắp mạng tinh thể. Khi electron được giải phóng, nó để lại một chỗ trống mang điện dương trong mạng tinh thể gọi là *lỗ trống* (hole). Lỗ trống này không gắn cố định vào mạng; mà tự do di chuyển. Electron tự do và lỗ trống đều góp phần dẫn điện khắp mạng tinh thể. Tức là, electron tự do cho tới khi nó rơi vào một lỗ trống. Hiện tượng này gọi là *tái hợp* (recombination). Nếu đặt một điện trường ngoài vào semiconductor, electron và lỗ trống sẽ dẫn điện theo hai chiều ngược nhau. Tăng nhiệt độ sẽ làm tăng số electron và lỗ trống, làm giảm điện trở. Điều này ngược với kim loại, nơi điện trở tăng theo nhiệt độ do electron va chạm với mạng tinh thể nhiều hơn. Số electron và số lỗ trống trong semiconductor thuần bằng nhau. Tuy nhiên, hai loại hạt tải không nhất thiết di chuyển với cùng vận tốc khi đặt một điện trường ngoài. Nói cách khác, *độ linh động* (mobility) của electron và lỗ trống không giống nhau.

![](images/p060_1.png)

Hình 2.23: (a) Semiconductor thuần là chất cách điện có lớp vỏ electron đầy đủ. (b) Tuy nhiên, năng lượng nhiệt có thể tạo ra một vài cặp electron lỗ trống, dẫn tới dẫn điện yếu.

Bản thân semiconductor tinh khiết không hữu ích lắm. Tuy vậy, semiconductor phải được tinh chế tới độ tinh khiết cao làm điểm xuất phát trước khi thêm các tạp chất cụ thể.

Vật liệu semiconductor tinh khiết tới mức 1 phần trên 10 tỷ có thể được thêm các tạp chất cụ thể ở mức khoảng 1 phần trên 10 triệu để tăng số hạt tải. Việc thêm một tạp chất mong muốn vào semiconductor được gọi là *pha tạp* (doping). Pha tạp làm tăng độ dẫn điện của semiconductor, khiến nó gần với kim loại hơn là chất cách điện.

Có thể tăng số hạt tải điện âm trong mạng tinh thể semiconductor bằng cách pha tạp một chất *cho* (donor) electron như Phosphor. Chất cho electron, còn gọi là chất pha tạp *loại N* (N-type), gồm các nguyên tố thuộc nhóm VA của bảng tuần hoàn: nitơ, phosphor, arsenic và antimon. Nitơ và phosphor là chất pha tạp loại N (N-type) cho kim cương. Phosphor, arsenic và antimon được dùng với silicon.

Mạng tinh thể trong Hình 2.24 (b) gồm các nguyên tử có bốn electron ở lớp vỏ ngoài cùng, tạo bốn liên kết cộng hoá trị với các nguyên tử lân cận. Đây là mạng tinh thể như dự kiến. Việc thêm một nguyên tử phosphor có năm electron ở lớp vỏ ngoài cùng đưa thêm một electron vào mạng so với nguyên tử silicon. Tạp chất hoá trị năm tạo bốn liên kết cộng hoá trị với bốn nguyên tử silicon bằng bốn trong năm electron, khớp vào mạng và thừa ra một electron. Lưu ý rằng electron dư này không liên kết chặt với mạng như các electron của nguyên tử Si bình thường. Nó tự do di chuyển khắp mạng tinh thể, không bị ràng buộc với vị trí mạng của Phosphor. Vì ta pha tạp ở mức một phần phosphor trên 10 triệu nguyên tử silicon, số electron tự do được tạo ra là ít so với số nguyên tử silicon rất lớn. Tuy nhiên, số electron được tạo ra là nhiều so với số cặp electron-lỗ trống (electron-hole) ít ỏi trong silicon thuần. Đặt một điện trường ngoài vào sẽ tạo ra sự dẫn điện mạnh trong semiconductor đã pha tạp, ở vùng dẫn (phía trên vùng hoá trị). Mức pha tạp càng đậm thì dẫn điện càng mạnh. Như vậy, một semiconductor thuần dẫn điện kém đã được biến thành một chất dẫn điện tốt.

![](images/p061_1.png)

Hình 2.24: (a) Cấu hình electron lớp vỏ ngoài cùng của Phosphor loại N (N-type) chất cho, Silicon (để tham chiếu), và Boron loại P (P-type) chất nhận. (b) Tạp chất cho loại N (N-type) tạo ra electron tự do (c) Tạp chất nhận loại P (P-type) tạo ra lỗ trống, một hạt tải điện dương.

Cũng có thể đưa vào một tạp chất thiếu một electron so với silicon, có ba electron ở lớp vỏ hoá trị so với bốn của silicon. Trong Hình 2.24 (c), điều này để lại một chỗ trống gọi là *lỗ trống*, một hạt tải điện dương. Nguyên tử boron cố liên kết với bốn nguyên tử silicon, nhưng chỉ có ba electron ở vùng hoá trị. Trong nỗ lực tạo bốn liên kết cộng hoá trị, ba electron di chuyển quanh để cố tạo bốn liên kết. Điều này khiến lỗ trống có vẻ như di chuyển. Hơn nữa, nguyên tử hoá trị ba có thể mượn một electron từ một nguyên tử silicon lân cận (hoặc xa hơn) để tạo bốn liên kết cộng hoá trị. Tuy nhiên, điều này khiến nguyên tử silicon đó thiếu một electron. Nói cách khác, lỗ trống đã di chuyển sang một nguyên tử silicon lân cận (hoặc xa hơn). Lỗ trống nằm ở vùng hoá trị, một mức thấp hơn vùng dẫn. Pha tạp một chất *nhận* (acceptor) electron, tức một nguyên tử có thể nhận một electron, tạo ra sự thiếu hụt electron, cũng chính là dư thừa lỗ trống. Vì lỗ trống là hạt tải điện dương, chất pha tạp nhận electron còn được gọi là chất pha tạp *loại P* (P-type). Chất pha tạp loại P (P-type) khiến semiconductor dư thừa lỗ trống, tức hạt tải điện dương. Các nguyên tố loại P (P-type) thuộc nhóm IIIA của bảng tuần hoàn gồm: boron, nhôm, gallium và indium. Boron được dùng làm chất pha tạp loại P (P-type) cho semiconductor silicon và kim cương, còn indium được dùng với germanium.

Phép so sánh “viên bi trong ống” cho sự dẫn điện bằng electron trong Hình 2.25 liên hệ chuyển động của lỗ trống với chuyển động của electron. Viên bi đại diện cho electron trong một vật dẫn, tức cái ống. Chuyển động của electron từ trái sang phải như trong dây dẫn hoặc semiconductor loại N (N-type) được giải thích bằng việc một electron đi vào ống ở bên trái buộc một electron phải đi ra ở bên phải. Sự dẫn điện của electron loại N (N-type) diễn ra ở vùng dẫn. Hãy so sánh điều đó với chuyển động của một lỗ trống ở vùng hoá trị.

Để một lỗ trống đi vào ở bên trái Hình 2.25 (b), phải lấy đi một electron. Khi di chuyển một lỗ trống từ trái sang phải, electron phải được di chuyển từ phải sang trái. Electron đầu tiên bị đẩy ra khỏi đầu trái của ống để lỗ trống có thể di chuyển sang phải vào trong ống. Electron di chuyển theo chiều ngược với lỗ trống dương. Khi lỗ trống di chuyển xa hơn về bên phải, các electron phải di chuyển sang trái để nhường chỗ cho lỗ trống. Lỗ trống là sự vắng mặt của một electron ở vùng hoá trị do pha tạp loại P (P-type). Nó mang một điện tích dương cục bộ. Để di chuyển lỗ trống theo một chiều nhất định, các electron hoá trị di chuyển theo chiều ngược lại.

Dòng electron trong semiconductor loại N (N-type) tương tự như electron di chuyển trong dây dẫn kim loại.

![](images/p062_1.png)

Hình 2.25: Phép so sánh viên bi trong ống: (a) Electron di chuyển sang phải ở vùng dẫn khi electron đi vào ống. (b) Lỗ trống di chuyển sang phải ở vùng hoá trị khi electron di chuyển sang trái.

Các nguyên tử chất pha tạp loại N (N-type) sẽ cung cấp electron sẵn sàng để dẫn điện. Những electron có được do chất pha tạp này được gọi là *hạt tải đa số* (majority carriers), vì chúng chiếm đa số so với số rất ít lỗ trống sinh ra do nhiệt. Nếu đặt một điện trường dọc thanh semiconductor loại N (N-type) trong Hình 2.26 (a), electron đi vào đầu âm (bên trái) của thanh, đi qua mạng tinh thể, và đi ra ở bên phải tới cực (+) của pin.

![](images/p062_2.png)

Hình 2.26: (a) Semiconductor loại N (N-type) với electron di chuyển từ trái sang phải qua mạng tinh thể. (b) Semiconductor loại P (P-type) với lỗ trống di chuyển từ trái sang phải, tương ứng với electron di chuyển theo chiều ngược lại.

Dòng điện trong semiconductor loại P (P-type) khó giải thích hơn một chút. Chất pha tạp loại P (P-type), một chất nhận electron, tạo ra những vùng điện tích dương cục bộ gọi là lỗ trống. Hạt tải đa số trong semiconductor loại P (P-type) là lỗ trống. Dù lỗ trống hình thành tại vị trí các nguyên tử chất pha tạp hoá trị ba, chúng có thể di chuyển khắp thanh semiconductor. Lưu ý rằng pin trong Hình 2.26 (b) được đảo chiều so với (a). Cực dương của pin được nối với đầu trái của thanh loại P (P-type). Dòng electron đi ra từ cực âm của pin, qua thanh loại P (P-type), trở về cực dương của pin. Một electron rời đầu dương (bên trái) của thanh semiconductor để tới cực dương của pin sẽ để lại một lỗ trống trong semiconductor, lỗ trống này có thể di chuyển sang phải. Lỗ trống đi qua mạng tinh thể từ trái sang phải. Ở đầu âm của thanh, một electron từ pin kết hợp với một lỗ trống, trung hoà nó. Điều này tạo chỗ cho một lỗ trống khác đi vào ở đầu dương của thanh và di chuyển sang phải. Hãy nhớ rằng khi lỗ trống di chuyển từ trái sang phải, thực ra chính electron di chuyển theo chiều ngược lại mới tạo ra chuyển động biểu kiến của lỗ trống.

Các nguyên tố dùng để chế tạo semiconductor được tóm tắt trong Hình 2.27. Vật liệu semiconductor khối (bulk) nhóm IVA lâu đời nhất là germanium, ngày nay chỉ còn được dùng ở mức hạn chế. Semiconductor dựa trên silicon chiếm khoảng 90% sản lượng thương mại của mọi semiconductor. Semiconductor dựa trên kim cương hiện là một hoạt động nghiên cứu và phát triển có tiềm năng đáng kể. Các semiconductor hợp chất không có trong danh sách gồm silicon germanium (lớp mỏng trên wafer Si), silicon carbide và các hợp chất III-V như gallium arsenide. Các semiconductor hợp chất III-V gồm: AlN, GaN, InN, AlP, AlAs, AlSb, GaP, GaAs, GaSb, InP, InAs, InSb, Al<sub>x</sub>Ga<sub>1−x</sub>As và In<sub>x</sub>Ga<sub>1−x</sub>As. Các cột II và VI của bảng tuần hoàn, không vẽ trong hình, cũng tạo thành semiconductor hợp chất.

![](images/p063_1.png)

Hình 2.27: Chất pha tạp loại P (P-type) nhóm IIIA, vật liệu semiconductor cơ bản nhóm IV, và chất pha tạp loại N (N-type) nhóm VA.

Lý do chính để đưa nhóm IIIA và VA vào Hình 2.27 là để cho thấy các chất pha tạp dùng với semiconductor nhóm IVA. Các nguyên tố nhóm IIIA là chất nhận, chất pha tạp loại P (P-type), chúng nhận electron và để lại một lỗ trống trong mạng tinh thể, tức một hạt tải dương. Boron là chất pha tạp loại P (P-type) cho kim cương, và là chất pha tạp phổ biến nhất cho semiconductor silicon. Indium là chất pha tạp loại P (P-type) cho germanium.

Các nguyên tố nhóm VA là chất cho, chất pha tạp loại N (N-type), tạo ra một electron tự do. Nitơ và Phosphor là chất pha tạp loại N (N-type) phù hợp cho kim cương. Phosphor và arsenic là chất pha tạp loại N (N-type) được dùng phổ biến nhất cho silicon; tuy vậy, cũng có thể dùng antimon.

- **ÔN TẬP:**
- Vật liệu semiconductor thuần, tinh khiết tới mức 1 phần trên 10 tỷ, là chất dẫn điện kém.
- Semiconductor loại N (N-type) được pha tạp một tạp chất hoá trị năm để tạo ra electron tự do. Vật liệu như vậy dẫn điện. Electron là hạt tải đa số.
- Semiconductor loại P (P-type), được pha tạp một tạp chất hoá trị ba, có rất nhiều lỗ trống tự do. Đây là các hạt tải điện dương. Vật liệu loại P (P-type) dẫn điện. Lỗ trống là hạt tải đa số.
- Hầu hết semiconductor dựa trên các nguyên tố thuộc nhóm IVA của bảng tuần hoàn, trong đó silicon phổ biến nhất. Germanium gần như đã lỗi thời. Carbon (kim cương) đang được phát triển.
- Các semiconductor hợp chất như silicon carbide (nhóm IVA) và gallium arsenide (nhóm III-V) được dùng rộng rãi.

## 2.6 Tiếp giáp P-N (P-N junction)

Nếu đặt một khối semiconductor loại P (P-type) tiếp xúc với một khối semiconductor loại N (N-type) như trong Hình 2.28(a), kết quả chẳng có giá trị gì. Ta có hai khối dẫn điện tiếp xúc với nhau, không thể hiện tính chất đặc biệt nào. Vấn đề là có hai khối tinh thể riêng biệt. Trong cả hai khối, số electron được cân bằng bởi số proton. Vì vậy, không khối nào có điện tích ròng.

Tuy nhiên, một đơn tinh thể semiconductor được chế tạo với vật liệu loại P (P-type) ở một đầu và vật liệu loại N (N-type) ở đầu kia như trong Hình 2.28 (b) lại có một số tính chất đặc biệt. Vật liệu loại P (P-type) có hạt tải đa số mang điện dương, tức lỗ trống, tự do di chuyển khắp mạng tinh thể. Vật liệu loại N (N-type) có hạt tải đa số mang điện âm linh động, tức electron. Gần tiếp giáp, electron của vật liệu loại N (N-type) khuếch tán qua tiếp giáp, kết hợp với lỗ trống trong vật liệu loại P (P-type). Vùng vật liệu loại P (P-type) gần tiếp giáp mang điện tích ròng âm do các electron bị hút sang. Vì electron đã rời vùng loại N (N-type), vùng này mang điện tích dương cục bộ. Lớp mỏng của mạng tinh thể nằm giữa các điện tích này đã bị làm nghèo hạt tải đa số, vì vậy được gọi là *vùng nghèo* (depletion region). Nó trở thành vật liệu semiconductor thuần không dẫn điện. Thực tế, ta có gần như một chất cách điện ngăn cách hai vùng pha tạp P và N dẫn điện.

![](images/p064_1.png)

Hình 2.28: (a) Các khối semiconductor P và N tiếp xúc nhau không có tính chất nào khai thác được. (b) Đơn tinh thể pha tạp tạp chất loại P và N tạo ra một hàng rào thế.

Sự phân tách điện tích này tại tiếp giáp PN tạo nên một hàng rào thế. Hàng rào thế này phải được một nguồn điện áp bên ngoài vượt qua để tiếp giáp dẫn điện. Sự hình thành tiếp giáp và hàng rào thế diễn ra trong quá trình chế tạo. Độ lớn của hàng rào thế phụ thuộc vào vật liệu dùng để chế tạo. Tiếp giáp PN silicon có hàng rào thế cao hơn tiếp giáp germanium.

Trong Hình 2.29(a), pin được bố trí sao cho cực âm cung cấp electron cho vật liệu loại N (N-type). Các electron này khuếch tán về phía tiếp giáp. Cực dương lấy electron khỏi semiconductor loại P (P-type), tạo ra lỗ trống khuếch tán về phía tiếp giáp. Nếu điện áp pin đủ lớn để vượt qua thế tiếp giáp (0.6V trong Si), electron loại N (N-type) và lỗ trống P (P-holes) kết hợp, triệt tiêu lẫn nhau. Điều này giải phóng chỗ trong mạng tinh thể để có thêm hạt tải chạy về phía tiếp giáp. Vì vậy, các dòng hạt tải đa số loại N (N-type) và loại P (P-type) chạy về phía tiếp giáp. Sự tái hợp tại tiếp giáp cho phép một dòng điện của pin chạy qua diode tiếp giáp PN. Tiếp giáp như vậy được gọi là *phân cực thuận* (forward biased).

![](images/p065_1.png)

Hình 2.29: (a) Phân cực thuận bằng pin đẩy hạt tải về phía tiếp giáp, nơi sự tái hợp tạo ra dòng điện của pin. (b) Phân cực ngược bằng pin hút hạt tải về phía các cực của pin, ra xa tiếp giáp. Độ dày vùng nghèo tăng lên. Không có dòng điện pin duy trì nào chạy qua.

Nếu đảo cực tính pin như trong Hình 2.29(b), hạt tải đa số bị hút ra xa tiếp giáp về phía các cực của pin. Cực dương của pin hút hạt tải đa số loại N (N-type), tức electron, ra xa tiếp giáp. Cực âm hút hạt tải đa số loại P (P-type), tức lỗ trống, ra xa tiếp giáp. Điều này làm tăng độ dày của vùng nghèo không dẫn điện. Không có sự tái hợp hạt tải đa số; do đó, không dẫn điện. Cách bố trí cực tính pin này được gọi là *phân cực ngược* (reverse bias).

Ký hiệu sơ đồ của diode được minh hoạ trong Hình 2.30(b), tương ứng với thanh semiconductor pha tạp ở (a). Diode là một linh kiện *một chiều* (unidirectional). Dòng electron chỉ chạy theo một chiều, ngược với mũi tên, tương ứng với phân cực thuận. Cathode, tức vạch ngang, của ký hiệu diode tương ứng với semiconductor loại N (N-type). Anode, tức mũi tên, tương ứng với semiconductor loại P (P-type). Để nhớ mối quan hệ này, phần **N**ot-pointing (không chỉ hướng, tức vạch ngang) trên ký hiệu tương ứng với semiconductor loại **N** (**N**-type). Phần **P**ointing (chỉ hướng, tức mũi tên) tương ứng với loại **P** (**P**-type).

Nếu một diode được phân cực thuận như trong Hình 2.30(a), dòng điện sẽ tăng nhẹ khi điện áp tăng từ 0 V. Với diode silicon, một dòng điện đo được bắt đầu chạy khi điện áp tiến tới 0.6 V như trong Hình 2.30(c). Khi điện áp tăng quá 0.6 V, dòng điện tăng đáng kể sau điểm gãy (knee). Tăng điện áp vượt xa 0.7 V có thể gây ra dòng điện đủ lớn để phá huỷ diode. Điện áp thuận, V<sub>F</sub> , là một đặc tính của semiconductor: 0.6 tới 0.7 V với silicon, 0.2 V với germanium, vài volt với Diode phát quang (Light Emitting Diodes, LED). Dòng điện thuận trải từ vài mA với diode tiếp điểm, tới 100 mA với diode tín hiệu nhỏ, tới hàng chục hay hàng nghìn ampere với diode power.

Nếu diode được phân cực ngược, chỉ có dòng điện rò của semiconductor thuần chạy qua. Dòng này được vẽ ở bên trái gốc toạ độ trong Hình 2.30(c). Dòng điện này chỉ cao tới 1 µA trong những điều kiện khắc nghiệt nhất với diode tín hiệu nhỏ silicon. Dòng điện này không tăng đáng kể khi tăng điện áp phân cực ngược cho tới khi diode bị đánh thủng. Khi đánh thủng, dòng điện tăng mạnh tới mức diode sẽ bị phá huỷ trừ khi có một điện trở nối tiếp lớn hạn chế dòng điện. Thông thường ta chọn diode có định mức điện áp ngược cao hơn mọi điện áp đặt vào để tránh điều này. Diode silicon thường có các định mức đánh thủng ngược 50, 100, 200, 400, 800 V và cao hơn. Có thể chế tạo diode có định mức thấp hơn, vài volt, để dùng làm chuẩn điện áp.

![](images/p066_1.png)

Hình 2.30: (a) Tiếp giáp PN phân cực thuận, (b) Ký hiệu sơ đồ diode tương ứng (c) Đường đặc tính I theo V của diode silicon.

Trước đây ta đã nói rằng dòng điện rò ngược dưới một µA của diode silicon là do sự dẫn điện của semiconductor thuần. Đây là dòng rò có thể giải thích bằng lý thuyết. Năng lượng nhiệt tạo ra một vài cặp electron lỗ trống, chúng dẫn dòng điện rò cho tới khi tái hợp. Trong thực tế, dòng điện dự đoán được này chỉ là một phần của dòng điện rò. Phần lớn dòng điện rò là do dẫn điện bề mặt, liên quan tới việc bề mặt semiconductor không sạch. Cả hai dòng điện rò đều tăng khi nhiệt độ tăng, tiến tới một µA với diode silicon nhỏ.

Với germanium, dòng điện rò cao hơn nhiều bậc độ lớn. Vì ngày nay semiconductor germanium hiếm khi được dùng, đây không phải là vấn đề trong thực tế.

- **ÔN TẬP:**
- Tiếp giáp PN được chế tạo từ một khối semiconductor đơn tinh thể có cả vùng loại P (P-type) và vùng loại N (N-type) nằm sát nhau tại một tiếp giáp.
- Việc electron chuyển từ phía N của tiếp giáp sang triệt tiêu với lỗ trống ở phía P của tiếp giáp tạo ra một điện áp hàng rào. Điện áp này là 0.6 tới 0.7 V trong silicon, và thay đổi với các semiconductor khác.
- Tiếp giáp PN phân cực thuận dẫn dòng điện khi điện áp hàng rào được vượt qua. Điện thế đặt từ bên ngoài đẩy hạt tải đa số về phía tiếp giáp, nơi diễn ra tái hợp, cho phép dòng điện chạy qua.
- Tiếp giáp PN phân cực ngược hầu như không dẫn dòng điện. Điện áp phân cực ngược đặt vào hút hạt tải đa số ra xa tiếp giáp. Điều này làm tăng độ dày của vùng nghèo không dẫn điện.
- Tiếp giáp PN phân cực ngược có dòng điện rò ngược phụ thuộc nhiệt độ. Dòng này nhỏ hơn một µA ở các diode silicon nhỏ.

## 2.7 Diode tiếp giáp

Trong lịch sử đã có một số bộ chỉnh lưu semiconductor thô sơ nhưng dùng được trước khi có vật liệu độ tinh khiết cao. Ferdinand Braun đã phát minh bộ chỉnh lưu tiếp điểm dựa trên chì sulfide, PbS, vào năm 1874. Bộ chỉnh lưu đồng(I) oxide được dùng làm bộ chỉnh lưu power vào năm 1924. Sụt áp thuận của nó là 0.2 V. Có lẽ đường đặc tính tuyến tính là lý do Cu<sub>2</sub>O được dùng làm bộ chỉnh lưu cho thang AC trên các multimeter dựa trên cơ cấu D’Arsonval. Diode này cũng nhạy sáng.

Bộ chỉnh lưu selen oxide được dùng trước khi có các bộ chỉnh lưu diode power hiện đại. Các bộ chỉnh lưu này và bộ chỉnh lưu Cu<sub>2</sub>O là linh kiện đa tinh thể. Tế bào quang điện từng được làm từ Selen.

Trước kỷ nguyên semiconductor hiện đại, một ứng dụng sớm của diode là làm *bộ tách sóng* (detector) tần số vô tuyến, giúp khôi phục âm thanh từ tín hiệu vô tuyến. “Semiconductor” khi đó là một mẩu đa tinh thể của khoáng vật galena, tức chì sulfide, PbS. Một sợi dây kim loại nhọn gọi là *râu mèo* (cat whisker) được đưa chạm vào một điểm trên một tinh thể trong khối khoáng vật đa tinh thể. (Hình 2.31) Người vận hành phải mất công dò tìm một điểm “nhạy” trên galena bằng cách di chuyển râu mèo. Có lẽ có những điểm loại P và loại N (N-type) phân bố ngẫu nhiên khắp tinh thể do sự biến động của các tạp chất không được kiểm soát. Ít phổ biến hơn là khoáng vật pyrite sắt, vàng của kẻ ngốc (fools gold), được dùng, cũng như khoáng vật carborundum, tức silicon carbide, SiC; một bộ tách sóng khác, thuộc một chiếc *radio hố cá nhân* (foxhole radio), gồm một ruột bút chì vót nhọn buộc vào một chiếc kim băng uốn cong, chạm vào một lưỡi dao cạo dùng một lần lưỡi xanh (blue-blade) đã gỉ. Tất cả những thứ này đều đòi hỏi dò tìm một điểm nhạy, vốn dễ bị mất do rung động.

Thay khoáng vật bằng một semiconductor pha tạp N (N-doped) (Hình 2.32(a) ) làm cho toàn bộ bề mặt đều nhạy, nên không còn cần dò tìm điểm nhạy nữa. Linh kiện này được G.W.Pickard hoàn thiện vào năm 1906. Tiếp điểm kim loại nhọn tạo ra một vùng loại P (P-type) cục bộ trong semiconductor. Đầu kim loại được giữ cố định, và toàn bộ *diode tiếp điểm* (point contact diode) được bọc trong một thân hình trụ để ổn định về cơ và điện. (Hình 2.32(d) ) Lưu ý rằng vạch cathode trên sơ đồ tương ứng với vạch trên vỏ linh kiện thực.

Diode tiếp điểm silicon đã có đóng góp quan trọng cho radar trong Thế chiến II, tách các tín hiệu dội tần số vô tuyến cỡ giga-hertz trong máy thu radar. Điều cần làm rõ là diode tiếp điểm đã có trước diode tiếp giáp và semiconductor hiện đại vài thập kỷ. Thậm chí cho tới ngày nay, diode tiếp điểm vẫn là một phương tiện thực tế để tách sóng tần số vi ba nhờ điện dung thấp của nó. Diode tiếp điểm germanium từng dễ kiếm hơn bây giờ, và được ưa chuộng nhờ điện áp thuận thấp 0.2 V trong một số ứng dụng như radio tinh thể tự cấp nguồn (self-powered). Diode tiếp điểm, dù nhạy trong một băng thông rộng, có khả năng chịu dòng điện thấp so với diode tiếp giáp.

Hầu hết diode ngày nay là diode tiếp giáp silicon. Mặt cắt (cross-section) trong Hình 2.32(b) trông phức tạp hơn một chút so với một tiếp giáp PN đơn giản; tuy vậy, nó vẫn là một tiếp giáp PN. Bắt đầu từ chỗ nối cathode, N<sup>+</sup> cho biết vùng này được pha tạp đậm, không liên quan gì tới cực tính. Điều này làm giảm điện trở nối tiếp của diode. Vùng N<sup>−</sup> được pha tạp nhẹ như dấu (-) cho biết. Pha tạp nhẹ tạo ra diode có điện áp đánh thủng ngược cao hơn, điều quan trọng đối với diode chỉnh lưu power điện áp cao. Các diode điện áp thấp hơn, kể cả bộ chỉnh lưu power điện áp thấp, sẽ có tổn hao thuận thấp hơn khi pha tạp đậm hơn. Mức pha tạp đậm nhất tạo ra diode zener được thiết kế cho điện áp đánh thủng ngược thấp. Tuy nhiên, pha tạp đậm làm tăng dòng điện rò ngược. Vùng P<sup>+</sup> ở tiếp điểm anode là semiconductor loại P (P-type) pha tạp đậm, một chiến lược tiếp xúc tốt. Diode tiếp giáp tín hiệu nhỏ bọc thuỷ tinh có thể chịu dòng điện hàng chục tới hàng trăm mA. Diode chỉnh lưu power bọc nhựa hoặc gốm chịu được dòng điện tới hàng nghìn ampere.

![](images/p068_1.png)

Hình 2.31: Bộ tách sóng tinh thể

![](images/p068_2.png)

Hình 2.32: Mặt cắt (cross-section) diode silicon: (a) diode tiếp điểm, (b) diode tiếp giáp, (c) ký hiệu sơ đồ, (d) vỏ diode tín hiệu nhỏ.

- **ÔN TẬP:**
- Diode tiếp điểm có đặc tính tần số cao tuyệt vời, dùng được tới tận các tần số vi ba.
- Diode tiếp giáp có kích cỡ từ diode tín hiệu nhỏ tới bộ chỉnh lưu power chịu được hàng nghìn ampere.
- Mức pha tạp gần tiếp giáp quyết định điện áp đánh thủng ngược. Pha tạp nhẹ tạo ra diode điện áp cao. Pha tạp đậm tạo ra điện áp đánh thủng thấp hơn, và làm tăng dòng điện rò ngược. Diode zener có điện áp đánh thủng thấp hơn do được pha tạp đậm.

## 2.8 Transistor lưỡng cực tiếp giáp (Bipolar junction transistor)

*Transistor lưỡng cực tiếp giáp* (bipolar junction transistor, BJT) được đặt tên như vậy vì hoạt động của nó liên quan tới sự dẫn điện bằng hai loại hạt tải: electron và lỗ trống trong cùng một tinh thể. Transistor lưỡng cực đầu tiên được William Shockley, Walter Brattain và John Bardeen phát minh tại Bell Labs vào cuối năm 1947, muộn tới mức mãi tới năm 1948 mới được công bố. Vì vậy, nhiều tài liệu ghi ngày phát minh khác nhau. Brattain đã chế tạo một *transistor tiếp điểm* (point contact transistor) germanium, có phần giống diode tiếp điểm. Trong vòng một tháng, Shockley đã có một *transistor tiếp giáp* (junction transistor) thực tế hơn, mà ta sẽ mô tả trong các đoạn tiếp theo. Họ được trao giải Nobel Vật lý năm 1956 cho transistor.

Transistor lưỡng cực tiếp giáp trong Hình 2.33(a) là một khối semiconductor ba lớp NPN kẹp nhau, với *emitter* và *collector* ở hai đầu, và *base* ở giữa. Như thể một lớp thứ ba được thêm vào một diode hai lớp. Nếu đây là yêu cầu duy nhất, ta sẽ chỉ có một cặp diode mắc ngược đầu nhau (back-to-back). Thực ra, chế tạo một cặp diode mắc ngược đầu nhau (back-to-back) dễ hơn nhiều. Bí quyết chế tạo transistor lưỡng cực tiếp giáp là làm lớp giữa, tức base, mỏng nhất có thể mà không làm chập hai lớp ngoài, tức emitter và collector. Không thể nhấn mạnh quá mức tầm quan trọng của vùng base mỏng.

Linh kiện trong Hình 2.33(a) có một cặp tiếp giáp, emitter với base và base với collector, và hai vùng nghèo.

Theo thông lệ, tiếp giáp base-collector của transistor lưỡng cực tiếp giáp được phân cực ngược như trong (Hình 2.33(b). Lưu ý rằng điều này làm tăng độ rộng vùng nghèo. Điện áp phân cực ngược có thể từ vài volt tới hàng chục volt với hầu hết transistor. Không có dòng điện chạy trong mạch collector, ngoại trừ dòng điện rò.

Trong Hình 2.34(a), một nguồn điện áp đã được thêm vào mạch emitter base. Thông thường ta phân cực thuận tiếp giáp emitter-base, vượt qua hàng rào thế 0.6 V. Điều này tương tự như phân cực thuận một diode tiếp giáp. Nguồn điện áp này cần vượt quá 0.6 V để hạt tải đa số (electron đối với NPN) chạy từ emitter vào base và trở thành hạt tải thiểu số trong semiconductor loại P (P-type).

![](images/p070_1.png)

Hình 2.33: (a) Transistor lưỡng cực tiếp giáp NPN. (b) Đặt phân cực ngược vào tiếp giáp collector base.

Nếu vùng base dày, như trong một cặp diode mắc ngược đầu nhau (back-to-back), toàn bộ dòng điện đi vào base sẽ chạy ra ngoài qua chân base. Trong ví dụ transistor NPN của ta, electron rời emitter sang base sẽ kết hợp với lỗ trống trong base, tạo chỗ cho nhiều lỗ trống hơn được tạo ra tại cực (+) của pin nối với base khi electron đi ra.

Tuy nhiên, base được chế tạo mỏng. Chỉ một ít hạt tải đa số trong emitter, được tiêm vào base dưới dạng hạt tải thiểu số, thực sự tái hợp. Xem Hình 2.34(b). Rất ít electron do emitter tiêm vào base của transistor NPN rơi vào lỗ trống. Ngoài ra, rất ít electron đi vào base chạy thẳng qua base tới cực dương của pin. Phần lớn dòng electron của emitter khuếch tán qua lớp base mỏng vào collector. Hơn nữa, điều biến dòng điện base nhỏ tạo ra thay đổi lớn hơn ở dòng điện collector. Nếu điện áp base giảm xuống dưới khoảng 0.6 V đối với transistor silicon, dòng điện emitter-collector lớn sẽ ngừng chạy.

Trong Hình 2.35, ta xem kỹ hơn cơ chế khuếch đại dòng điện. Ta có hình phóng to của một transistor tiếp giáp NPN, nhấn mạnh vùng base mỏng. Dù không vẽ, ta giả sử các nguồn điện áp bên ngoài 1) phân cực thuận tiếp giáp emitter-base, 2) phân cực ngược tiếp giáp base-collector. Electron, tức hạt tải đa số, đi vào emitter từ cực (-) của pin. Dòng điện base tương ứng với electron rời cực base để tới cực (+) của pin. Đây chỉ là một dòng điện nhỏ so với dòng điện emitter.

Hạt tải đa số trong emitter loại N (N-type) là electron, chúng trở thành hạt tải thiểu số khi đi vào base loại P (P-type). Những electron này đối mặt với bốn số phận có thể xảy ra khi đi vào base loại P (P-type) mỏng. Một ít electron ở Hình 2.35(a) rơi vào lỗ trống trong base, góp phần vào dòng điện base chạy tới cực (+) của pin. Không vẽ trong hình, lỗ trống trong base có thể khuếch tán vào emitter và kết hợp với electron, góp phần vào dòng điện ở cực base. Một ít electron ở (b) chạy tiếp qua base tới cực (+) của pin như thể base là một resistor. Cả (a) và (b) đều góp phần vào dòng điện base rất nhỏ. Dòng điện base thường bằng 1% dòng điện emitter hoặc collector đối với transistor tín hiệu nhỏ. Phần lớn electron của emitter khuếch tán thẳng qua lớp base mỏng (c) vào vùng nghèo base-collector. Lưu ý cực tính của vùng nghèo bao quanh electron ở (d). Điện trường mạnh quét electron nhanh chóng vào collector. Cường độ của điện trường tỷ lệ với điện áp pin collector. Vì vậy 99% dòng điện emitter chạy vào collector. Nó được điều khiển bởi dòng điện base, bằng 1% dòng điện emitter. Đây là độ lợi dòng điện tiềm năng bằng 99, tức tỷ số I<sub>C</sub>/I<sub>B</sub> , còn gọi là beta, β .

![](images/p071_1.png)

Hình 2.34: Transistor lưỡng cực tiếp giáp NPN với collector-base phân cực ngược: (a) Thêm phân cực thuận vào tiếp giáp base-emitter, dẫn tới (b) một dòng điện base nhỏ và các dòng điện emitter và collector lớn.

![](images/p071_2.png)

Hình 2.35: Số phận của electron đi vào base: (a) Mất đi do tái hợp với lỗ trống trong base. (b) Chạy ra ngoài qua chân base. (c) Phần lớn khuếch tán từ emitter qua lớp base mỏng vào vùng nghèo base-collector, và (d) bị điện trường mạnh của vùng nghèo quét nhanh vào collector.

Điều kỳ diệu này, việc 99% hạt tải của emitter khuếch tán qua base, chỉ có thể xảy ra nếu base rất mỏng. Số phận của hạt tải thiểu số trong base sẽ ra sao nếu base dày hơn 100 lần? Ta sẽ chờ đợi tốc độ tái hợp, tức electron rơi vào lỗ trống, cao hơn nhiều. Có lẽ 99%, thay vì 1%, sẽ rơi vào lỗ trống, không bao giờ tới được collector. Điểm thứ hai cần nói là dòng điện base chỉ có thể điều khiển 99% dòng điện emitter nếu 99% dòng điện emitter khuếch tán vào collector. Nếu toàn bộ chạy ra ngoài qua base thì không thể điều khiển được.

Một đặc điểm khác giúp 99% electron đi từ emitter sang collector là transistor lưỡng cực tiếp giáp thực tế dùng một emitter nhỏ được pha tạp đậm. Nồng độ electron cao của emitter buộc nhiều electron khuếch tán vào base. Nồng độ pha tạp thấp hơn trong base nghĩa là ít lỗ trống khuếch tán vào emitter hơn, vốn sẽ làm tăng dòng điện base. Sự khuếch tán hạt tải từ emitter sang base được ưu tiên mạnh.

Base mỏng và emitter pha tạp đậm giúp giữ *hiệu suất emitter* (emitter efficiency) ở mức cao, ví dụ 99%. Điều này tương ứng với 100% dòng điện emitter chia ra cho base 1% và collector 99%. Hiệu suất emitter được biết đến là α = I<sub>C</sub> /I<sub>E</sub>.

Transistor lưỡng cực tiếp giáp có cả loại PNP lẫn loại NPN. Ta so sánh hai loại này trong Hình 2.36. Điểm khác nhau là cực tính của tiếp giáp diode base emitter, được thể hiện bằng chiều của mũi tên emitter trên ký hiệu sơ đồ. Nó chỉ cùng chiều với mũi tên anode của diode tiếp giáp, ngược chiều dòng electron. Xem tiếp giáp diode, Hình 2.30. Đầu mũi tên và vạch ngang lần lượt tương ứng với semiconductor loại P (P-type) và loại N (N-type). Với emitter NPN và PNP, mũi tên lần lượt chỉ ra xa và chỉ về phía base. Không có mũi tên nào trên collector trong ký hiệu sơ đồ. Tuy nhiên, khi so với một diode, tiếp giáp base-collector có cùng cực tính với tiếp giáp base-emitter. Lưu ý, ta nói về cực tính diode, không phải cực tính nguồn cấp điện.

![](images/p072_1.png)

Hình 2.36: So sánh transistor NPN ở (a) với transistor PNP ở (b). Lưu ý chiều mũi tên emitter và cực tính nguồn cấp.

Các nguồn điện áp cho transistor PNP được đảo chiều so với transistor NPN như trong Hình 2.36. Trong cả hai trường hợp, tiếp giáp base-emitter phải được phân cực thuận. Base của transistor PNP được phân cực âm (b), so với dương (a) đối với NPN. Trong cả hai trường hợp, tiếp giáp base-collector được phân cực ngược. Nguồn cấp collector của PNP là âm, so với dương đối với transistor NPN.

![](images/p073_1.png)

Hình 2.37: Transistor lưỡng cực tiếp giáp: (a) mặt cắt (cross-section) linh kiện rời, (b) ký hiệu sơ đồ, (c) mặt cắt (cross-section) mạch tích hợp.

Lưu ý rằng BJT trong Hình 2.37(a) được pha tạp đậm ở emitter như ký hiệu N<sup>+</sup> cho biết. Base có mức pha tạp P (P-dopant) bình thường. Base mỏng hơn nhiều so với hình mặt cắt (cross-section) không đúng tỷ lệ (not-to-scale) thể hiện. Collector được pha tạp nhẹ như ký hiệu N<sup>−</sup> cho biết. Collector cần được pha tạp nhẹ để tiếp giáp collector-base có điện áp đánh thủng cao. Điều này đồng nghĩa với điện áp nguồn cấp collector cho phép cao. Transistor silicon tín hiệu nhỏ có điện áp đánh thủng 60-80 V. Tuy vậy, với transistor điện áp cao, điện áp này có thể tới hàng trăm volt. Collector cũng cần được pha tạp đậm để giảm thiểu tổn hao ohm nếu transistor phải chịu dòng điện lớn. Các yêu cầu mâu thuẫn này được đáp ứng bằng cách pha tạp collector đậm hơn ở vùng tiếp xúc kim loại. Phần collector gần base được pha tạp nhẹ so với emitter. Việc pha tạp đậm ở emitter làm cho tiếp giáp emitter-base có điện áp đánh thủng thấp, khoảng 7 V, ở transistor tín hiệu nhỏ. Emitter pha tạp đậm làm cho tiếp giáp emitter-base có đặc tính giống diode zener khi phân cực ngược.

*Die* của BJT, tức một mẩu của wafer semiconductor đã được cắt lát và cắt nhỏ, được gắn với mặt collector úp xuống một vỏ kim loại đối với transistor power. Tức là, vỏ kim loại được nối điện với collector. Một die tín hiệu nhỏ có thể được bọc trong epoxy. Ở transistor power, các dây hàn (bonding wire) nhôm nối base và emitter tới các chân của vỏ. Die của transistor tín hiệu nhỏ có thể được gắn trực tiếp lên dây chân. Nhiều transistor có thể được chế tạo trên một die duy nhất gọi là *mạch tích hợp* (integrated circuit). Thậm chí collector cũng có thể được nối dây ra một chân thay vì ra vỏ. Mạch tích hợp có thể chứa dây nối bên trong giữa các transistor và các linh kiện tích hợp khác. BJT tích hợp trong Hình 2.37(c) mỏng hơn nhiều so với hình vẽ “không đúng tỷ lệ”. Vùng P<sup>+</sup> cách ly nhiều transistor trong một die. Một lớp kim loại hoá nhôm (không vẽ) kết nối nhiều transistor và các linh kiện khác. Vùng emitter được pha tạp đậm, N<sup>+</sup>, so với base và collector để cải thiện hiệu suất emitter.

Transistor PNP rời có chất lượng gần cao bằng loại NPN tương ứng. Tuy nhiên, transistor PNP tích hợp kém xa loại NPN trong cùng một die mạch tích hợp. Vì vậy, mạch tích hợp dùng loại NPN nhiều nhất có thể.

- **ÔN TẬP:**
- Transistor lưỡng cực dẫn dòng điện bằng cả electron lẫn lỗ trống trong cùng một linh kiện.
- Để transistor lưỡng cực hoạt động như một bộ khuếch đại dòng điện, tiếp giáp collector-base phải được phân cực ngược và tiếp giáp emitter-base phải được phân cực thuận.
- Transistor khác một cặp diode mắc ngược đầu nhau ở chỗ base, tức lớp giữa, rất mỏng. Điều này cho phép hạt tải đa số từ emitter khuếch tán dưới dạng hạt tải thiểu số qua base vào vùng nghèo của tiếp giáp base-collector, nơi điện trường mạnh thu gom chúng.
- Hiệu suất emitter được cải thiện nhờ pha tạp đậm hơn so với collector. Hiệu suất emitter: α = I<sub>C</sub>/I<sub>E</sub>, 0.99 với linh kiện tín hiệu nhỏ
- Độ lợi dòng điện là β=I<sub>C</sub>/I<sub>B</sub>, 100 tới 300 với transistor tín hiệu nhỏ.

## 2.9 Transistor hiệu ứng trường tiếp giáp (Junction field-effect transistor)

Transistor hiệu ứng trường được Julius Lilienfeld đề xuất trong các bằng sáng chế Hoa Kỳ năm 1926 và 1933 (1,900,018). Hơn nữa, Shockley, Brattain và Bardeen đã nghiên cứu transistor hiệu ứng trường vào năm 1947. Tuy vậy, những khó khăn cực lớn đã khiến họ rẽ hướng sang phát minh transistor lưỡng cực. Lý thuyết transistor hiệu ứng trường của Shockley được công bố năm 1952. Tuy nhiên, công nghệ xử lý vật liệu chưa đủ chín muồi cho tới năm 1960, khi John Atalla chế tạo được một linh kiện hoạt động.

*Transistor hiệu ứng trường* (field effect transistor, FET) là một linh kiện *đơn cực* (unipolar), dẫn dòng điện chỉ bằng một loại hạt tải điện. Nếu dựa trên một tấm semiconductor loại N (N-type), hạt tải là electron. Ngược lại, linh kiện dựa trên loại P (P-type) chỉ dùng lỗ trống.

Ở mức mạch, hoạt động của transistor hiệu ứng trường rất đơn giản. Một điện áp đặt vào *gate*, phần tử đầu vào, điều khiển điện trở của *kênh* (channel), tức vùng đơn cực giữa các vùng gate. (Hình 2.38) Ở linh kiện kênh N (N-channel), đây là một tấm silicon loại N (N-type) pha tạp nhẹ có các cực ở hai đầu. Các cực *source* và *drain* lần lượt tương tự emitter và collector của BJT. Ở linh kiện kênh N (N-channel), một vùng loại P (P-type) pha tạp đậm ở hai bên phần giữa tấm đóng vai trò điện cực điều khiển, tức gate. Gate tương tự base của BJT.

Câu “Sạch sẽ là gần với thánh thiện” đúng với việc chế tạo transistor hiệu ứng trường. Dù có thể chế tạo transistor lưỡng cực bên ngoài *phòng sạch* (clean room), đây lại là điều bắt buộc đối với transistor hiệu ứng trường. Ngay cả trong môi trường như vậy, việc chế tạo vẫn khó khăn do các vấn đề kiểm soát nhiễm bẩn. Transistor hiệu ứng trường đơn cực đơn giản về khái niệm, nhưng khó chế tạo. Hầu hết transistor ngày nay là loại kim loại oxide semiconductor (mục sau) của transistor hiệu ứng trường nằm trong các mạch tích hợp. Tuy nhiên, vẫn có linh kiện JFET rời.

Hình 2.38 cho thấy một transistor hiệu ứng trường tiếp giáp (JFET) kênh N (N-channel) được phân cực đúng. Gate tạo thành một tiếp giáp diode với tấm semiconductor source tới drain. Gate được phân cực ngược. Nếu đặt một điện áp (hoặc một ohmmeter) giữa source và drain, thanh loại N (N-type) sẽ dẫn điện theo cả hai chiều nhờ được pha tạp. Không cần gate hay phân cực gate để dẫn điện. Nếu một tiếp giáp gate được tạo ra như trong hình, sự dẫn điện có thể được điều khiển bằng mức phân cực ngược.

![](images/p075_1.png)

Hình 2.38: Mặt cắt (cross-section) transistor hiệu ứng trường tiếp giáp.

Hình 2.39(a) cho thấy vùng nghèo tại tiếp giáp gate. Vùng này hình thành do lỗ trống khuếch tán từ vùng gate loại P (P-type) vào kênh loại N (N-type), tạo ra sự phân tách điện tích quanh tiếp giáp, với một vùng nghèo không dẫn điện (non-conductive) tại tiếp giáp. Vùng nghèo lấn sâu hơn về phía kênh do gate được pha tạp đậm và kênh được pha tạp nhẹ.

![](images/p075_2.png)

Hình 2.39: JFET kênh N (N-channel): (a) Vùng nghèo tại diode gate. (b) Diode gate phân cực ngược làm tăng vùng nghèo. (c) Tăng phân cực ngược làm mở rộng vùng nghèo. (d) Tăng phân cực ngược làm thắt (pinches-off) kênh S-D.

Độ dày vùng nghèo có thể được tăng lên, Hình 2.39(b), bằng cách đặt một phân cực ngược vừa phải. Điều này làm tăng điện trở của kênh source tới drain do kênh bị thu hẹp. Tăng phân cực ngược ở (c) làm tăng vùng nghèo, giảm độ rộng kênh và tăng điện trở kênh. Tăng phân cực ngược V<sub>GS</sub> ở (d) sẽ *thắt* (pinch-off) dòng điện kênh. Điện trở kênh sẽ rất cao. Giá trị V<sub>GS</sub> mà tại đó xảy ra hiện tượng thắt kênh (pinch-off) là V<sub>P</sub> , điện áp thắt kênh (pinch-off). Nó thường là vài volt. Tóm lại, điện trở kênh có thể được điều khiển bằng mức phân cực ngược trên gate.

Source và drain có thể hoán đổi cho nhau, và dòng điện source tới drain có thể chạy theo cả hai chiều với điện áp pin drain mức thấp (¡ 0.6 V) *(ghi chú: đúng là < 0.6 V)*. Tức là, pin drain có thể được thay bằng một nguồn AC điện áp thấp. Với điện áp nguồn cấp drain cao, tới hàng chục volt đối với linh kiện tín hiệu nhỏ, cực tính phải như chỉ ra trong Hình 2.40(a). Nguồn cấp drain này, không vẽ trong các hình trước, làm biến dạng vùng nghèo, mở rộng nó ở phía drain của gate. Đây là cách biểu diễn đúng hơn đối với các điện áp nguồn cấp drain DC thông thường, từ vài volt tới hàng chục volt. Khi điện áp drain V<sub>DS</sub> tăng, vùng nghèo của gate mở rộng về phía drain. Điều này làm tăng chiều dài của kênh hẹp, làm tăng điện trở của nó một chút. Ta nói ”một chút” vì những thay đổi điện trở lớn là do thay đổi phân cực gate. Hình 2.40(b) cho thấy ký hiệu sơ đồ của transistor hiệu ứng trường kênh N (N-channel), so với mặt cắt (cross-section) silicon ở (a). Mũi tên gate chỉ cùng chiều với diode tiếp giáp. Mũi tên “chỉ hướng” và vạch “không chỉ hướng” (non-pointing) lần lượt tương ứng với semiconductor loại P và loại N (N-type).

![](images/p076_1.png)

Hình 2.40: Dòng electron của JFET kênh N (N-channel) chạy từ source tới drain trong (a) mặt cắt (cross-section), (b) ký hiệu sơ đồ.

Hình 2.40 cho thấy một dòng electron lớn chạy từ cực (-) của pin, tới source của FET, ra khỏi drain, trở về cực (+) của pin. Dòng này có thể được điều khiển bằng cách thay đổi điện áp gate. Một tải mắc nối tiếp với pin sẽ nhận được một phiên bản được khuếch đại của điện áp gate đang thay đổi.

Cũng có transistor hiệu ứng trường kênh P (P-channel). Kênh được làm bằng vật liệu loại P (P-type). Gate là một vùng loại N (N-type) pha tạp đậm. Mọi nguồn điện áp đều được đảo chiều trong mạch kênh P (P-channel) (Hình 2.41) so với linh kiện kênh N (N-channel) phổ biến hơn. Cũng lưu ý, mũi tên chỉ ra khỏi gate trong ký hiệu sơ đồ (b) của transistor hiệu ứng trường kênh P (P-channel).

Khi điện áp phân cực gate dương tăng lên, điện trở của kênh P (P-channel) tăng lên, làm giảm dòng điện trong mạch drain.

Linh kiện rời được chế tạo với mặt cắt (cross-section) như trong Hình 2.42. Mặt cắt (cross-section), được đặt theo hướng tương ứng với ký hiệu sơ đồ, bị lộn ngược so với wafer semiconductor. Tức là, các chỗ nối gate nằm ở mặt trên của wafer. Gate được pha tạp đậm, P<sup>+</sup>, để khuếch tán lỗ trống sâu vào kênh, tạo vùng nghèo lớn. Các chỗ nối source và drain trong linh kiện kênh N (N-channel) này được pha tạp đậm, N<sup>+</sup>, để giảm điện trở tiếp xúc. Tuy nhiên, phần kênh bao quanh gate được pha tạp nhẹ để lỗ trống từ gate có thể khuếch tán sâu vào kênh. Đó là vùng N<sup>−</sup>.

![](images/p077_1.png)

Hình 2.41: JFET kênh P (P-channel): (a) Gate loại N (N-type), kênh loại P (P-type), các nguồn điện áp đảo chiều so với linh kiện kênh N (N-channel). (b) Lưu ý mũi tên gate và các nguồn điện áp đảo chiều trên sơ đồ.

![](images/p077_2.png)

Hình 2.42: Transistor hiệu ứng trường tiếp giáp: (a) Mặt cắt (cross-section) linh kiện rời, (b) ký hiệu sơ đồ, (c) mặt cắt (cross-section) linh kiện mạch tích hợp.

Trong phiên bản mạch tích hợp, cả ba cực của FET đều nằm ở mặt trên của die để một lớp kim loại hoá (không vẽ) có thể kết nối nhiều linh kiện. (Hình 2.42(c) ) FET mạch tích hợp được dùng trong mạch analog nhờ điện trở vào của gate cao. Vùng kênh N (N-channel) dưới gate phải rất mỏng để vùng thuần quanh gate có thể điều khiển và thắt (pinch-off) kênh. Vì vậy, không cần vùng gate ở cả hai bên kênh.

Transistor hiệu ứng trường cảm ứng tĩnh (static induction field effect transistor, SIT) là một linh kiện kênh ngắn có gate chôn. (Hình 2.43) Đây là linh kiện power, trái với linh kiện tín hiệu nhỏ. Điện trở gate thấp và điện dung gate tới source thấp làm cho nó trở thành linh kiện chuyển mạch nhanh. SIT có thể chịu hàng trăm ampere và hàng nghìn volt. Và, được cho là có thể hoạt động ở tần số đáng kinh ngạc 10 gHz.[25]

*Transistor hiệu ứng trường kim loại semiconductor (Metal semiconductor field effect transistor, MESFET)* tương tự JFET, chỉ khác là gate là một diode schottky thay vì một diode tiếp giáp. *Diode schottky* là một tiếp xúc chỉnh lưu kim loại với semiconductor, khác với tiếp xúc ohm thông dụng hơn. Trong Hình 2.44, source và drain được pha tạp đậm (N<sup>+</sup>). Kênh được pha tạp nhẹ (N<sup>−</sup>). MESFET có tốc độ cao hơn JFET. MESFET là linh kiện chế độ nghèo (depletion mode), bình thường ở trạng thái dẫn, giống JFET. Chúng được dùng làm bộ khuếch đại power vi ba tới 30 gHz. MESFET có thể được chế tạo từ silicon, gallium arsenide, indium phosphide, silicon carbide, và dạng thù hình kim cương của carbon.

![](images/p078_1.png)

Hình 2.43: Transistor hiệu ứng trường tiếp giáp (loại cảm ứng tĩnh): (a) Mặt cắt (Cross-section), (b) ký hiệu sơ đồ.

![](images/p078_2.png)

Hình 2.44: Transistor hiệu ứng trường kim loại semiconductor (MESFET): (a) ký hiệu sơ đồ, (b) mặt cắt (cross-section).

- **ÔN TẬP:**
- Transistor hiệu ứng trường tiếp giáp đơn cực (FET hoặc JFET) được gọi như vậy vì sự dẫn điện trong kênh là do một loại hạt tải
- Source, gate và drain của JFET lần lượt tương ứng với emitter, base và collector của BJT.
- Đặt phân cực ngược vào gate làm thay đổi điện trở kênh bằng cách mở rộng vùng nghèo của diode gate.

## 2.10 Transistor hiệu ứng trường cổng cách điện (Insulated-gate field-effect transistors, MOSFET)

*Transistor hiệu ứng trường cổng cách điện* (insulated-gate field-effect transistor, IGFET), còn gọi là *transistor hiệu ứng trường kim loại oxide* (metal oxide field effect transistor, MOSFET), là một dạng phát triển từ transistor hiệu ứng trường (FET). Ngày nay, hầu hết transistor thuộc loại MOSFET, là thành phần của các mạch tích hợp số. Dù vậy, BJT rời nhiều hơn MOSFET rời. Số transistor MOSFET trong một mạch tích hợp có thể tới hàng trăm triệu. Kích thước của từng linh kiện MOSFET dưới một micron, và giảm dần sau mỗi 18 tháng. Những MOSFET lớn hơn nhiều có thể chuyển mạch dòng điện gần 100 ampere ở điện áp thấp; một số chịu được gần 1000 V ở dòng điện thấp hơn. Những linh kiện này chiếm một phần đáng kể của một centimet vuông silicon. MOSFET được ứng dụng rộng rãi hơn nhiều so với JFET. Tuy nhiên, hiện nay linh kiện power MOSFET chưa được dùng rộng rãi bằng transistor lưỡng cực tiếp giáp.

MOSFET có các cực source, gate và drain giống FET. Tuy nhiên, chân gate không nối trực tiếp với silicon như trường hợp của FET. Gate của MOSFET là một lớp kim loại hoặc polysilicon nằm trên một lớp cách điện silicon dioxide. Gate có phần giống một tụ điện *kim loại oxide semiconductor* (metal oxide semiconductor, MOS) như trong Hình 2.45. Khi được nạp điện, các bản của tụ điện mang cực tính điện tích của các cực pin tương ứng. Bản dưới là silicon loại P (P-type), electron trong đó bị cực âm (-) của pin đẩy về phía lớp oxide, và bị bản trên dương (+) hút. Lượng electron dư thừa gần lớp oxide này tạo ra một kênh đảo (dư thừa electron) bên dưới lớp oxide. Kênh này cũng đi kèm một vùng nghèo cách ly kênh với đế silicon khối.

Trong Hình 2.46 (a), tụ điện MOS được đặt giữa một cặp vùng khuếch tán loại N (N-type) trong một đế loại P (P-type). Khi tụ điện không tích điện, tức gate không được phân cực, các vùng khuếch tán loại N (N-type), tức source và drain, vẫn cách ly về điện.

Một phân cực dương đặt vào gate sẽ nạp điện cho tụ điện (gate). Gate nằm trên lớp oxide mang điện tích dương từ pin phân cực gate. Đế loại P (P-type) bên dưới gate mang điện tích âm. Một vùng đảo với lượng electron dư thừa hình thành bên dưới lớp oxide gate. Vùng này giờ nối các vùng loại N (N-type) của source và drain, tạo thành một vùng N (N-region) liên tục từ source tới drain. Như vậy, MOSFET, giống FET, là một linh kiện đơn cực. Một loại hạt tải điện chịu trách nhiệm dẫn điện. Ví dụ này là một MOSFET kênh N (N-channel). Có thể dẫn một dòng điện lớn từ source tới drain khi đặt một điện áp giữa hai chỗ nối này. Một mạch thực tế sẽ có một tải mắc nối tiếp với pin drain trong Hình 2.46 (b).

![](images/p080_1.png)

Hình 2.45: Tụ điện MOS kênh N (N-channel): (a) không tích điện, (b) đã tích điện.

![](images/p080_2.png)

Hình 2.46: MOSFET kênh N (N-channel) (loại tăng cường): (a) phân cực gate 0 V, (b) phân cực gate dương.

MOSFET mô tả ở trên trong Hình 2.46 được gọi là MOSFET *chế độ tăng cường* (enhancement mode). Kênh không dẫn điện (non-conducting), tức tắt, được bật lên bằng cách tăng cường kênh bên dưới gate nhờ đặt một phân cực. Đây là loại linh kiện phổ biến nhất. Loại MOSFET còn lại sẽ không được mô tả ở đây. Xem chương Insulated-gate field-effect transistor về linh kiện *chế độ nghèo* (depletion mode).

MOSFET, giống FET, là linh kiện điều khiển bằng điện áp. Một điện áp đưa vào gate điều khiển dòng điện chạy từ source tới drain. Gate không tiêu thụ dòng điện liên tục. Tuy vậy, gate tiêu thụ một xung dòng điện để nạp điện dung gate.

Mặt cắt (cross-section) của một MOSFET rời kênh N (N-channel) được vẽ trong Hình 2.47 (a). Linh kiện rời thường được tối ưu cho chuyển mạch power cao. N<sup>+</sup> cho biết source và drain được pha tạp loại N (N-type) đậm. Điều này giảm thiểu tổn hao điện trở trên đường dòng điện lớn từ source tới drain. N<sup>−</sup> cho biết pha tạp nhẹ. Vùng P (P-region) dưới gate, giữa source và drain, có thể bị đảo bằng cách đặt một điện áp phân cực dương. Phân bố pha tạp (doping profile) này là một mặt cắt (cross-section), có thể được bố trí theo dạng hình rắn lượn trên die silicon. Điều này làm tăng đáng kể diện tích, và do đó, khả năng chịu dòng điện.

Ký hiệu sơ đồ MOSFET trong Hình 2.47 (b) cho thấy một gate “thả nổi”, biểu thị không có kết nối trực tiếp với đế silicon. Đường đứt nét từ source tới drain cho biết linh kiện này tắt, không dẫn điện, khi phân cực gate bằng không. Một MOSFET bình thường “tắt” là một linh kiện chế độ tăng cường. Kênh phải được tăng cường bằng cách đặt một phân cực vào gate thì mới dẫn điện. Đầu “chỉ hướng” của mũi tên đế tương ứng với vật liệu loại P (P-type), chỉ về phía kênh loại N (N-type), tức đầu “không chỉ hướng” (non-pointing). Đây là ký hiệu của MOSFET kênh N (N-channel). Mũi tên chỉ theo chiều ngược lại đối với linh kiện kênh P (P-channel) (không vẽ). MOSFET là linh kiện bốn cực: source, gate, drain và đế (substrate). Đế được nối với source trong các MOSFET rời, khiến linh kiện đóng vỏ trở thành linh kiện ba cực. Các MOSFET là một phần của mạch tích hợp có đế chung cho mọi linh kiện, trừ khi được cố ý cách ly. Chỗ nối chung này có thể được nối dây ra khỏi die để nối tới đất hoặc điện áp phân cực của nguồn cấp.

![](images/p081_1.png)

Hình 2.47: MOSFET kênh N (N-channel) (loại tăng cường): (a) Mặt cắt (Cross-section), (b) ký hiệu sơ đồ.

![](images/p081_2.png)

Hình 2.48: Transistor “V-MOS” kênh N (N-channel): (a) Mặt cắt (Cross-section), (b) ký hiệu sơ đồ.

Linh kiện *V-MOS* trong (Hình 2.48) là một power MOSFET cải tiến, với phân bố pha tạp được bố trí để có điện trở source tới drain ở trạng thái dẫn (on-state) thấp hơn. VMOS được đặt tên theo vùng gate hình chữ V (V-shaped), làm tăng diện tích mặt cắt ngang (cross-sectional) của đường source-drain. Điều này giảm thiểu tổn hao và cho phép chuyển mạch các mức power cao hơn. UMOS, một biến thể dùng rãnh hình chữ U (U-shaped), dễ tái lập hơn khi sản xuất.

- **ÔN TẬP:**
- MOSFET là linh kiện dẫn điện đơn cực, dẫn điện bằng một loại hạt tải điện, giống FET, nhưng khác BJT.
- MOSFET là linh kiện điều khiển bằng điện áp giống FET. Điện áp đưa vào gate điều khiển dòng điện source tới drain.
- Gate của MOSFET không tiêu thụ dòng điện liên tục, ngoại trừ dòng rò. Tuy nhiên, cần một xung dòng điện ban đầu đáng kể để nạp điện dung gate.

## 2.11 Thyristor

*Thyristor* là một nhóm rộng các linh kiện semiconductor dẫn điện lưỡng cực (bipolar-conducting) có bốn (hoặc nhiều hơn) lớp N-P-N-P xen kẽ. Thyristor gồm: chỉnh lưu điều khiển bằng silicon (silicon controlled rectifier, SCR), TRIAC, công tắc tắt bằng gate (gate turn off switch, GTO), công tắc điều khiển bằng silicon (silicon controlled switch, SCS), diode AC (DIAC), transistor đơn tiếp giáp (unijunction transistor, UJT), transistor đơn tiếp giáp lập trình được (programmable unijunction transistor, PUT). Mục này chỉ xem xét SCR; dù có nhắc tới GTO.

Shockley đề xuất thyristor diode bốn lớp vào năm 1950. Mãi nhiều năm sau nó mới được hiện thực tại General Electric. Ngày nay có SCR chịu được các mức power từ vài watt tới hàng megawatt. Những linh kiện nhỏ nhất, đóng vỏ như transistor tín hiệu nhỏ (small-signal), chuyển mạch hàng trăm milliampere ở gần 100 VAC. Những linh kiện đóng vỏ lớn nhất có đường kính 172 mm, chuyển mạch 5600 Ampere ở 10,000 VAC. Các SCR power cao nhất có thể gồm cả một wafer semiconductor đường kính vài inch (hàng trăm mm).

![](images/p082_1.png)

Hình 2.49: Chỉnh lưu điều khiển bằng silicon (SCR): (a) phân bố pha tạp, (b) mạch tương đương BJT.

Chỉnh lưu điều khiển bằng silicon là một diode bốn lớp có chỗ nối gate như trong Hình 2.49 (a). Khi được bật, nó dẫn điện như một diode, theo một cực tính của dòng điện. Nếu không được kích bật, nó không dẫn điện. Hoạt động của nó được giải thích bằng mạch tương đương gồm các transistor nối ghép trong Hình 2.49 (b). Một tín hiệu kích dương được đặt giữa cực gate và cực cathode. Điều này làm transistor tương đương NPN dẫn điện. Collector của transistor NPN đang dẫn bị kéo xuống thấp, đưa base của PNP về phía điện áp collector của nó, khiến PNP dẫn điện. Collector của PNP đang dẫn bị kéo lên cao, đưa base của NPN theo hướng collector của nó. Hồi tiếp dương (tái sinh) này củng cố trạng thái đang dẫn của NPN. Hơn nữa, giờ đây NPN sẽ dẫn điện ngay cả khi không có tín hiệu gate. Một khi SCR dẫn điện, nó tiếp tục dẫn chừng nào còn điện áp anode dương. Với pin DC như trong hình, điều này là mãi mãi. Tuy nhiên, SCR thường được dùng với nguồn cấp dòng điện xoay chiều hoặc DC xung. Sự dẫn điện chấm dứt khi nửa chu kỳ dương của sóng sin tại anode kết thúc. Hơn nữa, hầu hết các mạch SCR thực tế dựa vào việc chu kỳ AC về không để ngắt hay *chuyển mạch tắt* (commutate) SCR.

Hình 2.50 (a) cho thấy phân bố pha tạp của một SCR. Lưu ý rằng cathode, tương ứng với emitter tương đương của một transistor NPN, được pha tạp đậm như N<sup>+</sup> cho biết. Anode cũng được pha tạp đậm (P<sup>+</sup>). Nó là emitter tương đương của một transistor PNP. Hai lớp giữa, tương ứng với vùng base và collector của các transistor tương đương, được pha tạp ít đậm hơn: N<sup>−</sup> và P. Phân bố pha tạp này ở các SCR power cao có thể trải trên cả một wafer semiconductor có đường kính đáng kể.

![](images/p083_1.png)

Hình 2.50: Thyristor: (a) Mặt cắt (Cross-section), (b) ký hiệu chỉnh lưu điều khiển bằng silicon (SCR), (c) ký hiệu thyristor tắt bằng gate (gate turn-off thyristor, GTO).

Ký hiệu sơ đồ của SCR và GTO được vẽ trong Hình 2.50 (b & c). Ký hiệu diode cơ bản cho biết sự dẫn điện từ cathode tới anode là một chiều giống như diode. Việc thêm chân gate biểu thị sự điều khiển việc dẫn điện của diode. Công tắc tắt bằng gate (GTO) có các mũi tên hai chiều quanh chân gate, cho biết sự dẫn điện có thể bị ngắt bằng một xung âm, cũng như được khởi phát bằng một xung dương.

Ngoài các SCR dựa trên silicon có mặt khắp nơi, người ta đã chế tạo các linh kiện silicon carbide thử nghiệm. Silicon carbide (SiC) hoạt động ở nhiệt độ cao hơn, và dẫn nhiệt tốt hơn mọi kim loại, chỉ sau kim cương. Điều này cho phép tạo ra các linh kiện nhỏ hơn về kích thước vật lý hoặc chịu được power cao hơn.

- **ÔN TẬP:**
- SCR là thành viên phổ biến nhất trong họ diode bốn lớp thyristor.
- Một xung dương đặt vào gate của SCR sẽ kích nó dẫn điện. Sự dẫn điện vẫn tiếp tục ngay cả khi bỏ xung gate. Sự dẫn điện chỉ chấm dứt khi điện áp anode tới cathode giảm về không.
- SCR thường được dùng với nguồn cấp AC (hoặc DC xung) vì sự dẫn điện liên tục của nó.
- Công tắc tắt bằng gate (GTO) có thể được tắt bằng cách đặt một xung âm vào gate.
- SCR chuyển mạch power cỡ megawatt, tới 5600 A và 10,000 V.

## 2.12 Các kỹ thuật chế tạo semiconductor

Mục này chỉ mô tả việc chế tạo semiconductor dựa trên silicon; hầu hết semiconductor là silicon. Silicon đặc biệt phù hợp cho mạch tích hợp vì nó dễ tạo lớp phủ oxide, hữu ích cho việc tạo mẫu các linh kiện tích hợp như transistor.

Silicon là nguyên tố phổ biến thứ hai trong vỏ Trái Đất, ở dạng silicon dioxide, SiO<sub>2</sub>, còn gọi là cát silica. Silicon được tách khỏi silicon dioxide bằng cách khử với carbon trong lò hồ quang điện

SiO<sub>2</sub> + C = CO<sub>2</sub>+ Si

Silicon cấp luyện kim như vậy phù hợp để dùng trong các lá thép silicon của biến áp, nhưng chưa đủ tinh khiết cho các ứng dụng semiconductor. Chuyển nó thành dạng chloride SiCl<sub>4</sub> (hoặc SiHCl<sub>3</sub>) cho phép tinh chế bằng chưng cất phân đoạn. Khử bằng kẽm hoặc magnesium siêu tinh khiết tạo ra silicon xốp, cần tinh chế thêm. Hoặc, phân huỷ nhiệt bằng hydro trên một thanh gia nhiệt silicon đa tinh thể nóng tạo ra silicon siêu tinh khiết.

Si + 3HCl = SiHCl<sub>3</sub> + H<sub>2</sub>

SiHCl<sub>3</sub> + H<sub>2</sub> = Si + 3HCl<sub>2</sub> *(ghi chú: đúng là 3HCl)*

Silicon đa tinh thể được nung chảy trong một nồi nấu bằng silica nóng chảy, được gia nhiệt bởi một bộ hấp thụ (susceptor) graphite gia nhiệt cảm ứng. Cách khác, bộ gia nhiệt graphite có thể được cấp trực tiếp bằng điện áp thấp ở dòng điện cao. Trong *quy trình Czochralski* (Czochralski process), khối silicon nóng chảy được hoá rắn lên một thanh silicon đơn tinh thể cỡ chiếc bút chì có hướng mạng tinh thể mong muốn. (Hình 2.51) Thanh được xoay và kéo lên với tốc độ sao cho đường kính nở ra tới vài inch. Khi đạt đường kính này, *thỏi* (boule) được kéo tự động với tốc độ giữ đường kính không đổi tới chiều dài vài feet. Có thể thêm chất pha tạp vào khối nóng chảy trong nồi để tạo ra, ví dụ, semiconductor loại P (P-type). Thiết bị nuôi tinh thể được đặt kín trong một môi trường khí trơ.

Thỏi đã hoàn thành được mài tới đường kính cuối cùng chính xác, và cắt bỏ hai đầu. Thỏi được cắt thành các wafer bằng cưa kim cương đường kính trong. Các wafer được mài phẳng và đánh bóng. Wafer có thể được nuôi thêm một lớp *epitaxy* (epitaxial) loại N (N-type) trên bề mặt bằng lắng đọng nhiệt để có chất lượng cao hơn. Ở giai đoạn sản xuất này, wafer được nhà sản xuất wafer silicon giao cho nhà sản xuất semiconductor.

Quá trình xử lý semiconductor có dùng quang khắc, một quy trình chế tạo bản in khắc kim loại bằng ăn mòn acid. Phiên bản trong ngành điện tử của nó là quá trình chế tạo bảng mạch in đồng. Quá trình này được ôn lại trong Hình 2.53 như một phần giới thiệu dễ hiểu về quang khắc dùng trong xử lý semiconductor.

![](images/p085_1.png)

Hình 2.51: Nuôi silicon đơn tinh thể theo phương pháp Czochralski.

![](images/p085_2.png)

Hình 2.52: Thỏi silicon được cưa kim cương thành các wafer.

![](images/p086_1.png)

Hình 2.53: Quá trình chế tạo bảng mạch in đồng tương tự các bước quang khắc của quá trình xử lý semiconductor.

Ta bắt đầu với một lá đồng được ép lên một tấm sợi thuỷ tinh epoxy như trong Hình 2.53 (a). Ta cũng cần bản vẽ dương bản với các đường màu đen tương ứng với các đường dây đồng và pad sẽ được giữ lại trên bảng mạch hoàn chỉnh. Cần bản vẽ dương bản vì dùng chất cản quang tác dụng dương. Tuy vậy, cũng có chất cản quang âm cho cả bảng mạch lẫn xử lý semiconductor. Ở (b), chất cản quang dương dạng lỏng được phủ lên mặt đồng của bảng mạch in (printed circuit board, PCB). Để nó khô và có thể sấy trong lò. Bản vẽ có thể là một bản sao dương bản trên phim nhựa của bản vẽ gốc, được thu phóng tới kích thước cần thiết. Bản vẽ được đặt áp sát bảng mạch dưới một tấm kính ở (c). Bảng mạch được chiếu tia cực tím (d) để tạo thành một ảnh *ẩn* (latent) của chất cản quang đã bị làm mềm. Bản vẽ được lấy ra (e) và chất cản quang đã mềm được rửa trôi bằng dung dịch kiềm (f). Bảng mạch đã rửa và làm khô (sấy) có một ảnh chất cản quang đã cứng nằm trên các đường dây đồng và pad sẽ được giữ lại sau khi ăn mòn. Bảng mạch được nhúng vào dung dịch ăn mòn (g) để loại bỏ phần đồng không được chất cản quang cứng bảo vệ. Bảng mạch đã ăn mòn được rửa sạch và chất cản quang được loại bỏ bằng dung môi.

Điểm khác biệt chính trong việc tạo mẫu semiconductor là một lớp silicon dioxide trên wafer thay thế chất cản quang trong các bước xử lý nhiệt độ cao. Tuy vậy, chất cản quang vẫn cần cho bước xử lý ướt ở nhiệt độ thấp để tạo mẫu cho lớp silicon dioxide.

Một wafer silicon pha tạp loại N (N-type) trong Hình 2.54 (a) là vật liệu ban đầu để chế tạo các tiếp giáp semiconductor. Một lớp silicon dioxide (b) được nuôi trên wafer khi có oxy hoặc hơi nước ở nhiệt độ cao (trên 1000<sup>o</sup> C trong một lò khuếch tán. Một vũng chất cản quang được nhỏ vào giữa wafer đã nguội, rồi quay trên một mâm hút chân không để trải đều chất cản quang. Lên lớp chất cản quang đã sấy (c), một mặt nạ chrome trên kính được đặt áp vào wafer ở (d). Mặt nạ này chứa một mẫu các cửa sổ, được chiếu tia cực tím (e).

Sau khi lấy mặt nạ ra trong Hình 2.54 (f), chất cản quang dương có thể được hiện hình (g) trong dung dịch kiềm, mở ra các cửa sổ trong chất cản quang đã bị UV làm mềm. Mục đích của chất cản quang là bảo vệ lớp silicon dioxide khỏi bước ăn mòn bằng acid hydrofluoric (h), chỉ để lại các cửa sổ mở tương ứng với các lỗ mở của mặt nạ. Phần chất cản quang còn lại (i) được bóc khỏi wafer trước khi đưa trở lại lò khuếch tán. Wafer được tiếp xúc với một chất pha tạp loại P (P-type) dạng khí ở nhiệt độ cao trong lò khuếch tán (j). Chất pha tạp chỉ khuếch tán vào silicon qua các lỗ mở trong lớp silicon dioxide. Mỗi vùng khuếch tán P (P-diffusion) qua một lỗ mở tạo ra một tiếp giáp PN. Nếu sản phẩm mong muốn là diode, wafer sẽ được vạch bằng kim cương và bẻ thành từng chip diode. Tuy nhiên, cả wafer có thể được xử lý tiếp để thành transistor lưỡng cực tiếp giáp.

![](images/p087_1.png)

Hình 2.54: Chế tạo một tiếp giáp diode silicon.

Để biến các diode thành transistor, cần một vùng khuếch tán loại N (N-type) nhỏ ở giữa vùng P (P-region) có sẵn. Lặp lại các bước trước với một mặt nạ có lỗ mở nhỏ hơn sẽ làm được điều này. Dù không vẽ trong Hình 2.54 (j), có lẽ một lớp oxide đã hình thành ở bước đó trong lúc khuếch tán P (P-diffusion). Lớp oxide trên vùng khuếch tán P (P-diffusion) được vẽ trong Hình 2.55 (k). Chất cản quang dương được phủ và làm khô (l). Mặt nạ emitter chrome trên kính được đặt áp vào (m), và chiếu UV (n). Mặt nạ được lấy ra (o). Chất cản quang đã bị UV làm mềm ở lỗ mở emitter được loại bỏ bằng dung dịch kiềm (p). Lớp silicon dioxide lộ ra được ăn mòn bằng acid hydrofluoric (HF) ở (q)

Sau khi chất cản quang không bị chiếu sáng được bóc khỏi wafer (r), wafer được đặt vào một lò khuếch tán (Hình 2.55 (s) để xử lý nhiệt độ cao. Một chất pha tạp loại N (N-type) dạng khí, chẳng hạn phosphorus oxychloride (POCl), khuếch tán qua cửa sổ emitter nhỏ trong lớp oxide (s). Điều này tạo ra các lớp NPN tương ứng với emitter, base và collector của một BJT. Điều quan trọng là emitter loại N (N-type) không được đẩy xuyên hết qua base loại P (P-type), làm chập emitter và collector. Vùng base giữa emitter và collector cũng cần mỏng để transistor có β hữu dụng. Nếu không, một vùng base dày có thể tạo thành một cặp diode thay vì một transistor. Ở (t), lớp kim loại hoá được vẽ tiếp xúc với các vùng của transistor. Việc này đòi hỏi lặp lại các bước trước (không vẽ ở đây) với một mặt nạ cho các lỗ tiếp xúc xuyên qua lớp oxide. Một lần lặp nữa với một mặt nạ khác xác định mẫu kim loại hoá nằm trên lớp oxide và tiếp xúc với các vùng transistor qua các lỗ mở.

Lớp kim loại hoá có thể nối nhiều transistor và các linh kiện khác thành một *mạch tích hợp* (integrated circuit). Tuy vậy, ở đây chỉ vẽ một transistor. Wafer hoàn chỉnh được vạch bằng kim cương và bẻ thành từng die riêng để đóng vỏ. Dây nhôm cỡ nhỏ nối các tiếp điểm đã kim loại hoá trên die tới một *khung chân* (lead frame), khung này đưa các tiếp điểm ra ngoài vỏ hoàn chỉnh.

![](images/p088_1.png)

Hình 2.55: Chế tạo một transistor lưỡng cực tiếp giáp, phần tiếp theo của Chế tạo một tiếp giáp diode silicon.

- **ÔN TẬP:**
- Hầu hết semiconductor dựa trên silicon siêu tinh khiết vì nó tạo thành một lớp oxide dạng thuỷ tinh trên wafer. Lớp oxide này có thể được tạo mẫu bằng quang khắc, giúp chế tạo được các mạch tích hợp phức tạp.
- Các đơn tinh thể silicon hình xúc xích được nuôi bằng quy trình Czochralski. Chúng được cưa kim cương thành các wafer.
- Việc tạo mẫu wafer silicon bằng quang khắc tương tự việc tạo mẫu bảng mạch in đồng. Chất cản quang được phủ lên wafer, rồi wafer được chiếu tia UV qua một mặt nạ. Chất cản quang được hiện hình, sau đó wafer được ăn mòn.
- Ăn mòn bằng acid hydrofluoric mở ra các cửa sổ trong lớp silicon dioxide bảo vệ trên wafer.
- Tiếp xúc với chất pha tạp dạng khí ở nhiệt độ cao tạo ra các tiếp giáp semiconductor theo đúng các lỗ mở trong lớp silicon dioxide.
- Quang khắc được lặp lại cho các bước khuếch tán, tiếp xúc và kim loại hoá tiếp theo.
- Lớp kim loại hoá có thể kết nối nhiều linh kiện thành một mạch tích hợp.

## 2.13 Linh kiện siêu dẫn

Linh kiện siêu dẫn, dù không được dùng rộng rãi, có một số đặc tính độc đáo mà linh kiện semiconductor thông thường không có. Độ nhạy cao trong việc khuếch đại tín hiệu điện, phát hiện từ trường và phát hiện ánh sáng là những ứng dụng được đánh giá cao. Chuyển mạch tốc độ cao cũng khả thi, dù hiện nay chưa được áp dụng cho máy tính. Linh kiện siêu dẫn thông thường phải được làm lạnh tới chỉ cách 0 Kelvin (-273 <sup>o</sup> C) vài độ. Tuy vậy, hiện nay người ta đang nghiên cứu các linh kiện dựa trên *chất siêu dẫn nhiệt độ cao*, dùng được ở 90 K trở xuống. Điều này có ý nghĩa vì có thể dùng nitơ lỏng rẻ tiền để làm lạnh.

**Siêu dẫn (Superconductivity):** Heike Onnes phát hiện hiện tượng *siêu dẫn* ở thuỷ ngân (Hg) vào năm 1911, nhờ đó ông giành giải Nobel. Hầu hết kim loại giảm điện trở khi nhiệt độ giảm. Tuy vậy, hầu hết không giảm tới điện trở bằng không khi tiến tới 0 Kelvin. Thuỷ ngân đặc biệt ở chỗ điện trở của nó đột ngột giảm về không Ω ở 4.2 K. Chất siêu dẫn mất toàn bộ điện trở một cách đột ngột khi được làm lạnh xuống dưới *nhiệt độ tới hạn, T*<sub>c</sub> Một tính chất của siêu dẫn là không có tổn hao power trong vật dẫn. Dòng điện có thể chạy trong một vòng dây siêu dẫn suốt hàng nghìn năm. Các chất siêu dẫn gồm chì (Pb), nhôm, (Al), thiếc (Sn) và niobium (Nb).

**Cặp Cooper (Cooper pair):** Sự dẫn điện không tổn hao trong chất siêu dẫn không phải bằng dòng electron thông thường. Dòng electron trong vật dẫn bình thường gặp sự cản trở dưới dạng va chạm với mạng tinh thể kim loại ion cứng. Dao động của mạng tinh thể giảm khi nhiệt độ giảm giải thích việc điện trở giảm – tới một mức nào đó. Dao động mạng ngừng ở độ không tuyệt đối, nhưng các va chạm tiêu tán năng lượng của electron với mạng thì không. Vì vậy, vật dẫn bình thường không mất toàn bộ điện trở ở độ không tuyệt đối.

Electron trong chất siêu dẫn tạo thành một cặp electron gọi là *cặp cooper* (cooper pair) khi nhiệt độ giảm xuống dưới nhiệt độ tới hạn, nơi bắt đầu hiện tượng siêu dẫn. Cặp cooper tồn tại vì nó ở mức năng lượng thấp hơn các electron không ghép cặp. Các electron hút nhau nhờ trao đổi *phonon*, những hạt năng lượng rất thấp liên quan tới dao động. Cặp cooper này, một thực thể cơ học lượng tử (hạt hoặc sóng), không chịu các định luật vật lý thông thường. Thực thể này lan truyền qua mạng tinh thể mà không va chạm với các ion kim loại tạo nên mạng cố định. Vì vậy, nó không tiêu tán năng lượng. Bản chất cơ học lượng tử của cặp cooper chỉ cho phép nó trao đổi những lượng năng lượng rời rạc, không phải những lượng biến thiên liên tục. Cặp cooper chỉ nhận một lượng tử năng lượng tối thiểu tuyệt đối. Nếu năng lượng dao động của mạng tinh thể nhỏ hơn (do nhiệt độ thấp), cặp cooper không thể nhận nó, không thể bị mạng làm tán xạ. Vì vậy, dưới nhiệt độ tới hạn, các cặp cooper chạy qua mạng mà không bị cản trở.

**Tiếp giáp Josephson (Josephson junctions):** Brian Josephson giành giải Nobel cho dự đoán năm 1962 của ông về *tiếp giáp Josephson*. Tiếp giáp Josephson là một cặp chất siêu dẫn được nối bằng một lớp cách điện mỏng, như trong Hình 2.56 (a), mà electron có thể xuyên hầm qua. Các tiếp giáp Josephson đầu tiên là chất siêu dẫn chì được nối bằng một lớp cách điện. Ngày nay, người ta ưa chuộng cấu trúc ba lớp (tri-layer) nhôm và niobium. Electron có thể xuyên hầm qua lớp cách điện ngay cả khi điện áp đặt lên hai chất siêu dẫn bằng không.

Nếu đặt một điện áp lên tiếp giáp, dòng điện giảm và dao động ở một tần số cao tỷ lệ với điện áp. Quan hệ giữa điện áp đặt vào và tần số chính xác tới mức volt chuẩn hiện nay được định nghĩa theo tần số dao động của tiếp giáp Josephson. Tiếp giáp Josephson cũng có thể dùng làm bộ dò siêu nhạy (hyper-sensitive) cho từ trường mức thấp. Nó cũng rất nhạy với bức xạ điện từ từ vi ba tới tia gamma.

![](images/p090_1.png)

Hình 2.56: (a) Tiếp giáp Josephson, (b) transistor Josephson.

**Transistor Josephson (Josephson transistor):** Một điện cực đặt gần lớp oxide của tiếp giáp Josephson có thể tác động lên tiếp giáp nhờ ghép điện dung. Một cụm như vậy trong Hình 2.56 (b) là một transistor Josephson. Một đặc điểm chính của transistor Josephson là tiêu tán power thấp, áp dụng được cho mạch mật độ cao, ví dụ máy tính. Transistor này thường là một phần của một linh kiện siêu dẫn phức tạp hơn như SQUID hoặc RSFQ.

**SQUID:** *Thiết bị giao thoa lượng tử siêu dẫn* (Superconducting quantum interference device) hay *SQUID* là một cụm các tiếp giáp Josephson nằm trong một vòng siêu dẫn. Bài này chỉ xét SQUID DC. Linh kiện này rất nhạy với từ trường mức thấp.

Một dòng điện phân cực không đổi được ép qua vòng, song song với cả hai tiếp giáp Josephson như trong Hình 2.57. Khi không có từ trường đặt vào, dòng điện chia đều cho hai tiếp giáp và không có điện áp nào xuất hiện trên vòng. [4] Dù có thể đặt bất kỳ giá trị từ thông (Φ) nào vào SQUID, chỉ một giá trị được lượng tử hoá (bội số của lượng tử từ thông) mới có thể đi qua lỗ của vòng siêu dẫn.[2] Nếu từ thông đặt vào không phải là bội số chính xác của lượng tử từ thông, phần từ thông dư sẽ bị triệt tiêu bởi một dòng điện vòng chạy quanh vòng, tạo ra một phần lẻ của lượng tử từ thông. Dòng điện vòng sẽ chạy theo chiều triệt tiêu mọi phần từ thông dư vượt quá một bội số của lượng tử từ thông. Nó có thể cộng thêm vào hoặc trừ bớt từ thông đặt vào, tới ±(1/2) lượng tử từ thông. Nếu dòng điện vòng chạy theo chiều kim đồng hồ, dòng điện này cộng vào tiếp giáp Josephson phía trên và trừ khỏi tiếp giáp phía dưới. Thay đổi từ thông đặt vào một cách tuyến tính làm dòng điện vòng biến thiên theo dạng sin.[3] Điều này có thể đo được dưới dạng điện áp trên SQUID. Khi từ trường đặt vào tăng lên, có thể đếm được một xung điện áp cho mỗi lần tăng một lượng tử từ thông.[19]

SQUID được cho là nhạy tới 10<sup>−14</sup> Tesla. Nó có thể phát hiện từ trường của các dòng điện thần kinh trong não ở mức 10<sup>−13</sup> Tesla. Hãy so sánh với cường độ 30 x 10<sup>−6</sup> Tesla của từ trường Trái Đất.

**Lượng tử từ thông đơn nhanh (Rapid single flux quantum, RSFQ):** Thay vì bắt chước mạch semiconductor silicon, mạch RSFQ dựa trên những khái niệm mới: sự lượng tử hoá từ thông trong chất siêu dẫn, và chuyển động của lượng tử từ thông tạo ra một xung điện áp lượng tử hoá cỡ picosecond. Từ thông chỉ có thể tồn tại trong một đoạn chất siêu dẫn ở dạng lượng tử hoá theo các bội số rời rạc. Người ta dùng lượng tử từ thông nhỏ nhất được phép. Các xung được chuyển mạch bằng tiếp giáp Josephson thay vì transistor thông thường. Các chất siêu dẫn dựa trên cấu trúc ba lớp nhôm và niobium có nhiệt độ tới hạn 9.5 K, được làm lạnh tới 5 K.

![](images/p091_1.png)

Hình 2.57: Thiết bị giao thoa lượng tử siêu dẫn (SQUID): Cặp tiếp giáp Josephson nằm trong một vòng siêu dẫn. Thay đổi từ thông tạo ra biến thiên điện áp trên cặp JJ.

RSFQ hoạt động ở trên 100 gHz với mức tiêu tán power rất thấp. Việc chế tạo đơn giản với các kỹ thuật quang khắc hiện có. Tuy vậy, hoạt động đòi hỏi làm lạnh xuống tới 5 K . Các ứng dụng thương mại thực tế gồm bộ chuyển đổi tương tự-số (analog-to-digital) và số-tương tự, flip-flop toggle (toggle flip-flops), thanh ghi dịch, bộ nhớ, bộ cộng và bộ nhân.[5]

**Chất siêu dẫn nhiệt độ cao (High temperature superconductors):** *Chất siêu dẫn nhiệt độ cao* là các hợp chất thể hiện tính siêu dẫn ở trên điểm sôi của nitơ lỏng, 77 K. Điều này có ý nghĩa vì nitơ lỏng dễ kiếm và rẻ. Hầu hết chất siêu dẫn thông thường là kim loại; các chất siêu dẫn nhiệt độ cao được dùng rộng rãi là *cuprate*, các oxide hỗn hợp của đồng (Cu), ví dụ YBa<sub>2</sub>Cu<sub>3</sub>O<sub>7−x</sub>, nhiệt độ tới hạn, T<sub>c</sub> = 90 K . Có một danh sách các chất khác.[23] Hầu hết linh kiện mô tả trong mục này đang được phát triển ở phiên bản chất siêu dẫn nhiệt độ cao cho những ứng dụng ít khắt khe hơn. Dù không đạt hiệu năng của các linh kiện siêu dẫn kim loại thông thường, việc làm lạnh bằng nitơ lỏng dễ có hơn.

- **ÔN TẬP:**
- Hầu hết kim loại giảm điện trở khi tiến tới 0 tuyệt đối; tuy vậy, điện trở không giảm về 0. Chất siêu dẫn khi được làm lạnh sẽ giảm nhanh về điện trở bằng không tại nhiệt độ tới hạn của chúng. Thông thường T<sub>c</sub> nằm trong khoảng 10 K tính từ độ không tuyệt đối.
- Cặp Cooper, tức cặp electron, một thực thể cơ học lượng tử, di chuyển không bị cản trở qua mạng tinh thể kim loại.
- Electron có thể xuyên hầm qua tiếp giáp Josephson, tức một khe cách điện giữa một cặp chất siêu dẫn.
- Thêm một điện cực thứ ba, hay gate, gần tiếp giáp tạo thành một transistor Josephson.
- SQUID, Thiết bị giao thoa lượng tử siêu dẫn (Superconduction quantum interference device), là một bộ dò từ trường rất nhạy. Nó đếm các đơn vị lượng tử của từ trường bên trong một vòng siêu dẫn.
- RSFQ, Lượng tử từ thông đơn nhanh (Rapid single flux quantum), là một linh kiện chuyển mạch tốc độ cao dựa trên việc chuyển mạch các lượng tử từ tồn tại bên trong một vòng siêu dẫn.
- Chất siêu dẫn nhiệt độ cao, có T<sub>c</sub> trên điểm sôi của nitơ lỏng, cũng có thể được dùng để chế tạo các linh kiện siêu dẫn trong mục này.

## 2.14 Linh kiện lượng tử

Hầu hết mạch tích hợp là mạch số, dựa trên transistor MOS (CMOS). Cứ vài năm một lần kể từ cuối thập niên 1960, kích thước hình học lại được thu nhỏ, làm tăng mật độ mạch – nhiều mạch hơn với chi phí thấp hơn trong cùng một không gian. Vào thời điểm viết bài này (2006), chiều dài gate của transistor MOS là 65-nm đối với sản xuất tiên tiến nhất, và 45-nm được dự kiến trong vòng một năm. Ở 65-nm, dòng điện rò bắt đầu lộ rõ. Ở 45-nm, cần những đổi mới phi thường để giảm thiểu dòng rò này. Giới hạn thu nhỏ của transistor MOS được dự kiến ở 20- tới 30-nm. Dù vậy, một số người cho rằng giới hạn là 1- tới 2-nm. Quang khắc, hoặc các kỹ thuật in khắc khác, sẽ tiếp tục được cải tiến, cho kích thước hình học ngày càng nhỏ hơn. Tuy nhiên, transistor MOS thông thường không được kỳ vọng là dùng được ở những kích thước nhỏ hơn này, dưới 20- tới 30-nm.

Quang khắc cải tiến sẽ phải được áp dụng cho những thứ khác ngoài transistor thông thường, ở kích thước (dưới 20- tới 30-nm). Các dòng điện rò MOS gây khó chịu là do hiệu ứng cơ học lượng tử – electron xuyên hầm qua lớp oxide gate, và kênh hẹp. Tóm lại, hiệu ứng cơ học lượng tử là trở ngại đối với transistor MOS thông thường ngày càng nhỏ hơn. Con đường tới các linh kiện có kích thước hình học ngày càng nhỏ đòi hỏi những linh kiện tích cực độc đáo, tận dụng một cách thực tế các nguyên lý cơ học lượng tử. Khi kích thước vật lý trở nên rất nhỏ, electron có thể được coi là thứ tương đương về cơ học lượng tử của nó: một sóng. Các linh kiện tận dụng nguyên lý cơ học lượng tử gồm: diode xuyên hầm cộng hưởng, transistor xuyên hầm lượng tử, diode kim loại cách điện kim loại, và transistor chấm lượng tử.

**Xuyên hầm lượng tử (Quantum tunneling):** là việc electron đi qua một hàng rào cách điện mỏng so với bước sóng electron de Broglie (trang 31). Nếu “sóng electron” lớn so với hàng rào, có khả năng sóng xuất hiện ở cả hai phía của hàng rào.

![](images/p092_1.png)

Hình 2.58: Quan điểm cổ điển về một electron vượt qua một hàng rào, hoặc không. Quan điểm cơ học lượng tử cho phép electron xuyên hầm qua hàng rào. Xác suất (màu xanh lá) liên quan tới độ dày hàng rào. Theo Hình 1 [22]

Trong vật lý cổ điển, electron phải có đủ năng lượng để vượt qua hàng rào. Nếu không, nó bị bật lại khỏi hàng rào. (Hình 2.58) Cơ học lượng tử cho phép có một xác suất electron nằm ở phía bên kia hàng rào. Nếu được coi là một sóng, electron có thể trông khá lớn so với độ dày của hàng rào. Ngay cả khi được coi là sóng, cũng chỉ có một xác suất nhỏ là nó sẽ được tìm thấy ở phía bên kia của một hàng rào dày. Xem phần màu xanh lá của đường cong, Hình 2.58. Làm mỏng hàng rào sẽ làm tăng xác suất electron được tìm thấy ở phía bên kia hàng rào. [22]

**Diode xuyên hầm (Tunnel diode):** Thuật ngữ *diode xuyên hầm* (tunnel diode) không kèm định ngữ là chỉ *diode xuyên hầm esaki* (esaki tunnel diode), một linh kiện lượng tử ra đời sớm. Một diode phân cực ngược tạo thành một vùng nghèo, tức một vùng cách điện, giữa anode và cathode dẫn điện. Vùng nghèo này chỉ mỏng so với bước sóng electron khi được pha tạp đậm – gấp 1000 lần mức pha tạp của diode chỉnh lưu. Với phân cực phù hợp, hiện tượng xuyên hầm lượng tử có thể xảy ra. Xem (trang 144) để biết chi tiết.

**RTD, diode xuyên hầm cộng hưởng (resonant tunneling diode):** Đây là một linh kiện lượng tử, không được nhầm với diode xuyên hầm Esaki, (trang 144) , vốn là một semiconductor lưỡng cực pha tạp đậm thông thường. Trong *diode xuyên hầm cộng hưởng*, electron *xuyên hầm* (tunnel) qua hai hàng rào ngăn cách bởi một giếng khi chạy từ source tới drain. Xuyên hầm còn được gọi là xuyên hầm cơ học lượng tử. Dòng electron được điều khiển bằng phân cực diode. Phân cực làm khớp mức năng lượng của electron ở source với mức lượng tử hoá trong giếng để electron có thể xuyên hầm qua các hàng rào. Mức năng lượng trong giếng được lượng tử hoá vì giếng nhỏ. Khi các mức năng lượng bằng nhau, hiện tượng *cộng hưởng* xảy ra, cho phép electron chạy qua các hàng rào như trong Hình 2.59 (b). Không phân cực hoặc phân cực quá mức, lần lượt trong Hình 2.59 (a) và (c), tạo ra sự lệch năng lượng giữa source và giếng, và không dẫn điện.

![](images/p093_1.png)

Hình 2.59: Diode xuyên hầm cộng hưởng (RTD): (a) Không phân cực, mức năng lượng của source và giếng không khớp, không dẫn điện. (b) Phân cực nhỏ làm các mức năng lượng khớp nhau (cộng hưởng); kết quả là dẫn điện. (c) Phân cực thêm làm lệch các mức năng lượng, giảm dẫn điện.

Khi tăng phân cực trên RTD từ không, dòng điện tăng rồi giảm, tương ứng với các trạng thái tắt, bật và tắt. Điều này cho phép đơn giản hoá các mạch transistor thông thường bằng cách thay hai transistor bằng một cặp RTD. Ví dụ, hai RTD mắc ngược đầu nhau (back-to-back) và một transistor tạo thành một ô nhớ, dùng ít linh kiện hơn, ít diện tích và power hơn so với mạch thông thường. Ứng dụng tiềm năng của RTD là giảm số linh kiện, diện tích và tiêu tán power của các mạch transistor thông thường bằng cách thay thế một số, dù không phải tất cả, transistor. [11] RTD đã được chứng minh là dao động được tới 712 gHz. [8]

**Transistor xuyên hầm hai lớp (Double-layer tunneling transistor):** *Deltt*, còn gọi là *transistor xuyên hầm hai lớp* (Double-layer tunneling transistor), được cấu tạo từ một cặp giếng dẫn điện ngăn cách bởi một lớp cách điện hoặc một semiconductor có vùng cấm rộng. (Hình 2.60) Các giếng mỏng tới mức electron bị giam trong hai chiều. Chúng được gọi là *giếng lượng tử* (quantum wells). Một cặp giếng lượng tử như vậy được cách ly bằng một lớp GaAlAs mỏng, có vùng cấm rộng (không dễ dẫn điện). Electron có thể *xuyên hầm* qua lớp cách điện nếu electron ở hai giếng lượng tử có cùng động lượng và năng lượng. Các giếng mỏng tới mức electron có thể được coi là một sóng – lưỡng tính hạt và sóng theo cơ học lượng tử. Gate điều khiển phía trên và gate điều khiển phía dưới tuỳ chọn có thể được điều chỉnh để cân bằng mức năng lượng (cộng hưởng) của electron, cho phép dẫn điện từ source tới drain. Trong Hình 2.60, các vạch đỏ trên giản đồ hàng rào cho thấy mức năng lượng trong hai giếng không bằng nhau, tức điều kiện “trạng thái tắt” (off-state). Phân cực các gate đúng cách sẽ cân bằng mức năng lượng của electron trong các giếng, tức điều kiện “trạng thái bật” (on-state). Khi đó các vạch sẽ nằm cùng mức trên giản đồ mức năng lượng.

![](images/p094_1.png)

Hình 2.60: Transistor xuyên hầm hai lớp (Double-layer tunneling transistor, Deltt) gồm hai giếng chứa electron ngăn cách bởi một hàng rào không dẫn điện. Các điện áp gate có thể được điều chỉnh sao cho năng lượng và động lượng của electron trong các giếng bằng nhau, cho phép electron xuyên hầm qua hàng rào không dẫn điện. (Trên giản đồ hàng rào, các mức năng lượng được vẽ không bằng nhau.)

Nếu tăng phân cực gate vượt quá mức cần cho xuyên hầm, các mức năng lượng trong các giếng lượng tử không còn khớp nhau, xuyên hầm bị ngăn lại, dòng điện source tới drain giảm. Tóm lại, tăng phân cực gate từ không dẫn tới các điều kiện bật, tắt, bật. Điều này cho phép xếp chồng một cặp Deltt theo kiểu cặp bù CMOS; tuy vậy, không cần các transistor loại p và loại n (n-type) khác nhau. Điện áp nguồn cấp khoảng 100 mV. Các Deltt thử nghiệm đã được chế tạo, hoạt động ở gần 4.2 K, 77 K và 0<sup>o</sup> C. Các phiên bản ở nhiệt độ phòng đang được kỳ vọng.[11] [13] [20]

**Diode MIIM (MIIM diode):** Diode *kim loại-cách điện-cách điện-kim loại* (metal-insulator-insulator-metal, MIIM) là một linh kiện xuyên hầm lượng tử, không dựa trên semiconductor. Xem Hình 2.61 “MIIM diode section”. Các lớp cách điện phải mỏng so với bước sóng electron de Broglie (trang 31) thì xuyên hầm lượng tử mới có thể xảy ra. Để có tác dụng diode, phải có một chiều xuyên hầm được ưu tiên, tạo ra một chỗ gãy gắt trên đường đặc tính thuận của diode. Diode MIIM có đường đặc tính thuận gắt hơn diode kim loại cách điện kim loại (MIM), loại không xét ở đây.

Mức năng lượng của M1 và M2 bằng nhau ở Hình 2.61 “no bias”. Tuy nhiên, electron (nhiệt) không thể chạy qua do các hàng rào I1 và I2 cao. Electron trong kim loại M2 có mức năng lượng cao hơn ở Hình 2.61 “reverse bias”, nhưng vẫn không thể vượt qua hàng rào cách điện. Khi tăng phân cực ở Hình 2.61 “forward bias”, một *giếng lượng tử* (quantum well), tức một vùng mà electron có thể tồn tại, hình thành giữa các lớp cách điện. Electron có thể đi qua lớp cách điện I1 nếu M1 được phân cực ở cùng mức năng lượng với giếng lượng tử. Một giải thích đơn giản là khoảng cách xuyên qua các lớp cách điện ngắn hơn. Một giải thích dài hơn là khi phân cực tăng, xác suất sóng electron chồng lấn từ M1 sang giếng lượng tử tăng lên. Để có giải thích chi tiết hơn, xem Phiar Corp. [21]

![](images/p095_1.png)

Hình 2.61: Diode kim loại cách điện cách điện kim loại (MIIM): Mặt cắt của diode. Mức năng lượng khi không phân cực, phân cực thuận và phân cực ngược. Theo Hình 1 [21].

Linh kiện MIIM hoạt động ở tần số cao hơn (3.7 THz) so với transistor vi ba. [16] Thêm một điện cực thứ ba vào diode MIIM sẽ tạo ra một transistor.

**Transistor chấm lượng tử (Quantum dot transistor):** Một vật dẫn cô lập có thể tích điện, được đo bằng coulomb đối với các vật lớn. Với một vật dẫn cô lập kích thước nano (nano-scale) gọi là *chấm lượng tử* (quantum dot), điện tích được đo bằng số electron. Một chấm lượng tử cỡ 1- tới 3-nm có thể nhận thêm điện tích từng nấc bằng một electron. Đây là cơ sở của *transistor chấm lượng tử*, còn gọi là *transistor đơn electron* (single electron transistor).

Một chấm lượng tử đặt trên một lớp cách điện mỏng phía trên một source giàu electron được gọi là *hộp đơn electron* (single electron box). (Hình 2.62 (a)) Năng lượng cần để chuyển một electron liên quan tới kích thước của chấm và số electron đã có trên chấm.

Một điện cực gate phía trên chấm lượng tử có thể điều chỉnh mức năng lượng của chấm để electron (dưới dạng sóng) có thể xuyên hầm cơ học lượng tử từ source qua lớp cách điện. (Hình 2.62 (b)) Như vậy, một electron đơn lẻ có thể xuyên hầm tới chấm.

![](images/p095_2.png)

Hình 2.62: (a) Hộp đơn electron, một chấm lượng tử cô lập ngăn cách với nguồn electron bởi một lớp cách điện. (b) Điện tích dương trên gate phân cực chấm lượng tử, làm một electron xuyên hầm từ source tới chấm. (c) Transistor lượng tử: kênh được thay bằng chấm lượng tử bao quanh bởi hàng rào xuyên hầm.

Nếu chấm lượng tử được bao quanh bởi một hàng rào xuyên hầm và được nhúng giữa source và drain của một FET thông thường, như trong Hình 2.62 (c) , điện tích trên chấm có thể điều biến dòng electron từ source tới drain. Khi điện áp gate tăng, dòng điện source tới drain tăng, tới một mức nào đó. Tăng điện áp gate thêm nữa sẽ làm giảm dòng điện drain. Điều này tương tự hành vi của các linh kiện cộng hưởng RTD và Deltt. Chỉ cần một loại transistor để xây dựng một cổng logic bù.[11]

**Transistor đơn electron (Single electron transistor):** Nếu một cặp vật dẫn, chất siêu dẫn hoặc semiconductor được ngăn cách bởi một cặp hàng rào xuyên hầm (lớp cách điện) bao quanh một đảo dẫn điện nhỏ xíu, như một chấm lượng tử, thì dòng của một điện tích đơn lẻ (một cặp Cooper đối với chất siêu dẫn) có thể được điều khiển bằng một gate. Đây là một *transistor đơn electron* tương tự Hình 2.62 (c). Tăng điện tích dương trên gate cho phép một electron xuyên hầm tới đảo. Nếu đảo đủ nhỏ, điện dung thấp sẽ làm thế của chấm tăng đáng kể chỉ do một electron. Không thể có thêm electron nào xuyên hầm tới đảo do điện tích của electron đó. Hiện tượng này được gọi là *phong toả coulomb* (coulomb blockade). Electron đã xuyên hầm tới đảo có thể xuyên hầm tới drain.

Transistor đơn electron hoạt động ở gần độ không tuyệt đối. Ngoại lệ là transistor đơn electron graphene, có một đảo graphene. Tất cả đều là linh kiện thử nghiệm.

**Transistor graphene (Graphene transistor):** Graphite, một dạng thù hình của carbon, không có cấu trúc tinh thể đan khoá cứng như kim cương. Dù vậy, nó có một cấu trúc tinh thể – dày một nguyên tử, cái gọi là cấu trúc hai chiều (two-dimensional). Graphite là một tinh thể ba chiều (three-dimensional). Tuy nhiên, nó tách thành các tấm mỏng. Các nhà thực nghiệm, đẩy việc này tới cực điểm, đã tạo ra những mảnh cỡ micron mỏng chỉ một nguyên tử gọi là *graphene*. (Hình 2.63 (a)) Những màng này có tính chất điện tử độc đáo. Chúng dẫn điện rất tốt, dẫn điện bằng electron hoặc lỗ trống, mà không cần pha tạp gì. [12]

Các tấm graphene có thể được cắt thành cấu trúc transistor bằng kỹ thuật in khắc. Các transistor này có phần giống MOSFET. Một gate ghép điện dung với một kênh graphene điều khiển sự dẫn điện.

Khi transistor silicon thu nhỏ kích thước, dòng rò tăng lên cùng với tiêu tán power. Và chúng lại nhỏ đi sau mỗi vài năm. Transistor graphene tiêu tán rất ít power. Và, chúng chuyển mạch ở tốc độ cao. Một ngày nào đó graphene có thể thay thế silicon.

Graphene có thể được tạo thành linh kiện nhỏ tới mức rộng sáu mươi nguyên tử. Chấm lượng tử graphene trong một transistor nhỏ như vậy đóng vai trò *transistor đơn electron*. Các transistor đơn electron trước đây làm từ chất siêu dẫn hoặc semiconductor thông thường đều hoạt động ở gần độ không tuyệt đối. Chỉ riêng transistor đơn electron graphene hoạt động được ở nhiệt độ phòng.[24]

Hiện nay transistor graphene vẫn là những vật thể hiếu kỳ trong phòng thí nghiệm. Nếu chúng được đưa vào sản xuất hai thập kỷ nữa, phải sản xuất được wafer graphene. Bước đầu tiên, sản xuất graphene bằng lắng đọng hơi hoá học (chemical vapor deposition, CVD), đã thực hiện được ở quy mô thử nghiệm. Tuy vậy, cho tới nay vẫn chưa có wafer nào.

**Transistor ống nano carbon (Carbon nanotube transistor):** Nếu cuộn một tấm graphene 2-D lại, cấu trúc 1-D thu được gọi là *ống nano carbon* (carbon nanotube). (Hình 2.63 (b)) Lý do coi nó là một chiều (1-dimensional) là vì nó dẫn điện rất tốt. Electron đi qua ống nano carbon mà không bị mạng tinh thể làm tán xạ. Điện trở trong kim loại bình thường là do electron bị mạng tinh thể kim loại làm tán xạ. Nếu electron tránh được sự tán xạ này, sự dẫn điện được gọi là *truyền đạn đạo* (ballistic transport). Người ta đã chế tạo được cả ống nano carbon (hoạt động như) kim loại lẫn ống nano carbon bán dẫn. [6]

Transistor hiệu ứng trường có thể được tạo từ ống nano carbon bằng cách lắng đọng các tiếp điểm source và drain ở hai đầu, và ghép điện dung một gate với ống nano giữa hai tiếp điểm. Người ta đã chế tạo được cả transistor loại p lẫn loại n (n-type). Tại sao lại quan tâm tới transistor ống nano carbon? Semiconductor ống nano nhỏ hơn, nhanh hơn, ít tốn power hơn so với transistor silicon. [7]

![](images/p097_1.png)

Hình 2.63: (a) Graphene: Một tấm đơn của dạng thù hình graphite của carbon. Các nguyên tử được sắp xếp theo mẫu lục giác với một nguyên tử carbon ở mỗi giao điểm. (b) Ống nano carbon: Một tấm graphene được cuộn lại (rolled-up).

**Spintronics:** Semiconductor thông thường điều khiển dòng điện tích electron, tức dòng điện. Các trạng thái số được biểu diễn bằng việc dòng điện “bật” hay “tắt”. Khi semiconductor ngày càng dày đặc hơn do chuyển sang kích thước hình học nhỏ hơn, lượng power phải tiêu tán dưới dạng nhiệt tăng tới mức khó tản đi. Electron có những tính chất khác ngoài điện tích, chẳng hạn spin. Một cách giải thích tạm thời về *spin electron* là sự quay của điện tích electron phân bố quanh trục spin, tương tự sự tự quay hằng ngày của Trái Đất. Các vòng dòng điện do chuyển động của điện tích tạo ra sinh ra một từ trường. Tuy nhiên, electron giống một điện tích điểm hơn là một điện tích phân bố. Vì vậy, phép so sánh điện tích phân bố đang quay không phải là cách giải thích đúng về spin. Spin electron có thể có một trong hai trạng thái: lên hoặc xuống, có thể biểu diễn các trạng thái số. Chính xác hơn, số lượng tử spin (m<sub>s</sub>) có thể bằng ±1/2 số lượng tử mô-men động lượng (l). [1]

Điều khiển spin electron thay vì dòng điện tích làm giảm đáng kể tiêu tán power và tăng tốc độ chuyển mạch. *Spintronics*, viết tắt của *SPIN TRansport electrONICS,* chưa được áp dụng rộng rãi vì khó tạo ra, điều khiển và cảm nhận spin electron. Tuy nhiên, bộ nhớ spin từ tính mật độ cao, không mất dữ liệu (non-volatile), đang được sản xuất bằng các quy trình semiconductor đã sửa đổi. Điều này liên quan tới đầu đọc từ *van spin* (spin valve) dùng trong ổ đĩa cứng máy tính, không bàn thêm ở đây.

Hình 2.64 (a) cho thấy một *tiếp giáp xuyên hầm từ* (magnetic tunnel junction, MTJ) đơn giản, gồm một cặp lớp *sắt từ* (ferromagnetic), tức có tính chất từ mạnh như sắt (Fe), ngăn cách bởi một lớp cách điện mỏng. Electron có thể xuyên hầm qua một lớp cách điện đủ mỏng nhờ tính chất cơ học lượng tử của electron – bản chất sóng của electron. Dòng điện qua MTJ phụ thuộc vào độ từ hoá, tức cực tính spin, của các lớp sắt từ. Điện trở của MTJ thấp nếu spin từ của lớp trên cùng chiều (cực tính) với lớp dưới. Nếu spin từ của hai lớp ngược nhau, điện trở cao hơn. [9]

Sự thay đổi điện trở có thể được tăng cường bằng cách thêm một lớp *phản sắt từ* (antiferromagnet), tức vật liệu có các spin thẳng hàng nhưng ngược chiều nhau, bên dưới lớp dưới cùng như trong Hình 2.64 (b). Nam châm phân cực này *ghim* (pins) spin của lớp sắt từ dưới vào một cực tính duy nhất không đổi. Độ từ hoá (spin) của lớp trên có thể được lật để biểu diễn dữ liệu bằng cách đặt một từ trường bên ngoài không vẽ trong hình. Lớp bị ghim không bị ảnh hưởng bởi từ trường bên ngoài. Một lần nữa, điện trở MTJ thấp nhất khi spin của lớp sắt từ trên cùng chiều với lớp sắt từ dưới bị ghim. [9]

![](images/p098_1.png)

Hình 2.64: (a) Tiếp giáp xuyên hầm từ (MTJ): Cặp lớp sắt từ ngăn cách bởi một lớp cách điện mỏng. Điện trở thay đổi theo cực tính từ hoá của lớp trên (b) Nam châm phân cực phản sắt từ và lớp sắt từ dưới bị ghim làm tăng độ nhạy của điện trở với thay đổi cực tính của lớp sắt từ trên. Phỏng theo [9] Hình 3.

MTJ có thể được cải tiến thêm bằng cách tách lớp sắt từ bị ghim thành hai lớp ngăn cách bởi một lớp đệm như trong Hình 2.65 (a). Điều này cách ly lớp trên. Lớp sắt từ dưới cùng bị lớp phản sắt từ ghim như trong hình trước. Lớp sắt từ nằm trên lớp đệm bị lớp sắt từ dưới cùng hút. Trái dấu thì hút nhau. Vì vậy, do lực hút, cực tính spin của lớp bổ sung ngược với cực tính spin của lớp dưới cùng. Lớp sắt từ dưới cùng và lớp giữa giữ cố định. Lớp sắt từ trên cùng có thể được đặt theo một trong hai cực tính spin bằng dòng điện lớn trong các dây dẫn ở gần (không vẽ). Đây là cách lưu trữ dữ liệu. Dữ liệu được đọc ra dựa trên sự khác biệt của dòng điện qua tiếp giáp xuyên hầm. Điện trở thấp nhất nếu các lớp ở hai bên lớp cách điện có cùng spin. [9]

Một mảng các tiếp giáp xuyên hầm từ có thể được nhúng trong một wafer silicon, với các dây dẫn nối cực trên và cực dưới để đọc các bit dữ liệu từ các MTJ bằng mạch CMOS thông thường. Hình 2.65 (b) vẽ một MTJ như vậy cùng với các dây dẫn đọc. Không vẽ trong hình, một mảng dây dẫn khác bắt chéo mang các dòng điện ghi lớn sẽ chuyển trạng thái spin từ của lớp sắt từ trên cùng để lưu dữ liệu. Một dòng điện được đặt vào một trong nhiều dây dẫn “X” và một dây dẫn “Y”. Một MTJ trong mảng bị từ hoá tại chỗ giao chéo (cross-over) của các dây dẫn. Dữ liệu được đọc ra bằng cách cảm nhận dòng điện MTJ bằng mạch semiconductor silicon thông thường. [10]

Lý do chính khiến người ta quan tâm tới bộ nhớ tiếp giáp xuyên hầm từ là nó *không mất dữ liệu* (nonvolatile). Nó không mất dữ liệu khi bị tắt nguồn. Các loại bộ nhớ không mất dữ liệu khác chỉ chịu được một số chu kỳ lưu trữ hạn chế. Bộ nhớ MTJ cũng có tốc độ cao hơn hầu hết các loại bộ nhớ semiconductor. Hiện nay (2006) nó đã là sản phẩm thương mại. [18]

Không phải là sản phẩm thương mại, thậm chí cũng chưa phải linh kiện trong phòng thí nghiệm, là transistor spin trên lý thuyết, thứ một ngày nào đó có thể giúp hiện thực hoá các cổng logic spin. Transistor spin là một dạng phát triển từ diode spin trên lý thuyết.

![](images/p099_1.png)

Hình 2.65: (a) Tách lớp sắt từ bị ghim của (b) bằng một lớp đệm giúp cải thiện độ ổn định và cách ly lớp sắt từ trên cùng không bị ghim. Dữ liệu được lưu trong lớp sắt từ trên cùng dựa trên cực tính spin (b) Ô MTJ nhúng trong các đường đọc của một die semiconductor – một trong nhiều MTJ. Phỏng theo [10]

Từ lâu người ta đã biết rằng electron chạy qua một chất sắt từ cobalt-sắt (cobalt-iron) sẽ bị phân cực spin. Chất sắt từ đóng vai trò một bộ lọc, ưu tiên cho electron có một chiều spin đi qua. Những electron này có thể chạy vào một vật dẫn (hoặc semiconductor) không từ tính kề bên và giữ được sự phân cực spin trong một thời gian ngắn, cỡ nano giây (nano-seconds). Tuy vậy, electron phân cực spin có thể lan truyền một khoảng cách đáng kể so với kích thước semiconductor. Electron phân cực spin có thể được phát hiện bằng một lớp sắt từ niken-sắt (nickel-iron) kề bên semiconductor. [1] [15]

Người ta cũng đã chứng minh rằng sự phân cực spin electron xảy ra khi ánh sáng phân cực tròn chiếu vào một số vật liệu semiconductor. Vì vậy, có thể tiêm electron phân cực spin vào một diode hoặc transistor semiconductor. Sự quan tâm tới transistor và cổng dựa trên spin là vì bản chất không tiêu tán (non-dissipative) của sự lan truyền spin, so với dòng điện tích có tiêu tán. Khi semiconductor thông thường được thu nhỏ kích thước, tiêu tán power tăng lên. Tới một lúc nào đó, việc thu nhỏ sẽ không còn thực tế nữa. Các nhà nghiên cứu đang tìm kiếm một thứ thay thế cho transistor thông thường dựa trên dòng điện tích. Linh kiện đó có thể dựa trên spintronics. [14]

- **ÔN TẬP:**
- Khi lớp oxide gate MOS mỏng dần theo mỗi thế hệ transistor nhỏ hơn, dòng rò gate quá mức gây ra tiêu tán power và phát nhiệt không chấp nhận được. Giới hạn của việc thu nhỏ kích thước hình học semiconductor thông thường đã ở trong tầm mắt.
- Diode xuyên hầm cộng hưởng (RTD): Hiệu ứng cơ học lượng tử, vốn làm suy giảm semiconductor thông thường, được tận dụng trong RTD. Dòng electron qua một lớp cách điện đủ mỏng là nhờ bản chất sóng của electron – lưỡng tính sóng hạt. RTD hoạt động như một bộ khuếch đại.
- Transistor xuyên hầm hai lớp (Deltt): Deltt là phiên bản transistor của RTD. Phân cực gate điều khiển khả năng electron xuyên hầm qua một lớp cách điện mỏng từ giếng lượng tử này sang giếng lượng tử khác (source tới drain).
- Transistor chấm lượng tử: Một chấm lượng tử, có khả năng giữ điện tích, được bao quanh bởi một hàng rào xuyên hầm mỏng, thay cho gate của một FET thông thường. Điện tích trên chấm lượng tử điều khiển dòng điện từ source tới drain.
- Spintronics: Electron có hai tính chất cơ bản: điện tích và spin. Linh kiện điện tử thông thường điều khiển dòng điện tích, gây tiêu tán năng lượng. Linh kiện spintronics thao tác spin electron, một quá trình lan truyền, không tiêu tán (non-dissipative).

## 2.15 Linh kiện semiconductor trong SPICE

Chương trình mô phỏng điện tử SPICE (**s**imulation **p**rogram, **i**ntegrated **c**ircuit **e**mphesis) cung cấp các phần tử mạch và model cho semiconductor. Các tên phần tử SPICE bắt đầu bằng d, q, j hoặc m lần lượt tương ứng với các phần tử diode, BJT, JFET và MOSFET. Các phần tử này đi kèm các “model” tương ứng. Các model này có danh sách tham số rất dài mô tả linh kiện. Tuy vậy, ta không liệt kê chúng ở đây. Trong mục này, ta đưa ra một danh sách rất ngắn gọn các model spice đơn giản cho semiconductor, vừa đủ để bắt đầu. Để biết thêm chi tiết về model và danh sách dài các tham số model, xem Kuphaldt. [17] Tài liệu tham khảo này cũng hướng dẫn cách dùng SPICE.

**Diode:** Câu lệnh diode bắt đầu bằng tên phần tử diode, tên này phải bắt đầu bằng “d” cộng thêm các ký tự tuỳ chọn. Một số ví dụ tên phần tử diode gồm: d1, d2, dtest, da, db, d101, v.v. Hai số node lần lượt chỉ định chỗ nối của anode và cathode với các linh kiện khác. Sau các số node là tên model, tham chiếu tới một câu lệnh “.model”.

Dòng câu lệnh model bắt đầu bằng “.model”, tiếp theo là tên model khớp với một hoặc nhiều câu lệnh diode. Tiếp theo là “d”, cho biết đang mô hình hoá một diode. Phần còn lại của câu lệnh model là danh sách các tham số diode tuỳ chọn có dạng ParameterName=ParameterValue. Ví dụ dưới đây không có tham số nào. Để xem danh sách, xem tài liệu tham khảo, “diodes”. [17]

```
General form:  d[name] [anode] [cathode] [model]
               .model  [modelname] d ( [parmtr1=x] [parmtr2=y] . . .)

Example:       d1 1 2 mod1
                .model mod1 d
```

Model cho các mã linh kiện diode cụ thể thường do nhà sản xuất diode semiconductor cung cấp. Các model này có kèm tham số. Nếu không, các tham số nhận cái gọi là “giá trị mặc định”, như trong ví dụ.

**BJT, transistor lưỡng cực tiếp giáp:** Câu lệnh phần tử BJT bắt đầu bằng tên phần tử, tên này phải bắt đầu bằng “q” kèm các ký tự định danh ký hiệu mạch, ví dụ: q1, q2, qa, qgood. Các số node (chỗ nối) của BJT lần lượt xác định cách nối của collector, base, emitter. Tên model theo sau các số node được liên kết với một câu lệnh model.

```
General form:  q[name] [collector] [base] [emitter] [model]
               .model [modelname] [npn or pnp] ([parmtr1=x] . . .)

Example:       q1 2 3 0 mod1
              .model mod1 pnp
Example:       q2 7 8 9 q2n090
              .model q2n090  npn ( bf=75 )
```

Câu lệnh model bắt đầu bằng “.model”, tiếp theo là tên model, tiếp theo là “npn” hoặc “pnp”. Danh sách tham số tuỳ chọn theo sau, và có thể kéo dài vài dòng, mỗi dòng bắt đầu bằng ký hiệu nối dòng “+”, dấu cộng. Ở trên là ví dụ đặt tham số β thuận bằng 75 cho model giả định q2n090. Các model transistor chi tiết thường có sẵn từ các nhà sản xuất semiconductor.

**FET, transistor hiệu ứng trường** Câu lệnh phần tử transistor hiệu ứng trường bắt đầu bằng tên phần tử bắt đầu bằng “j” đối với JFET, kèm một số ký tự duy nhất, ví dụ: j101, j2b, jalpha, v.v. Tiếp theo là các số node lần lượt cho các cực drain, gate và source. Các số node xác định cách nối với các linh kiện khác trong mạch. Cuối cùng, tên model cho biết model JFET cần dùng.

```
General form:  j[name] [drain] [gate] [source] [model]
               .model [modelname] [njf or pjf] ( [parmtr1=x] . . .)

Example:       j1 2 3 0 mod1
               .model mod1 pjf
               j3 4 5 0 mod2
               .model mod2 njf ( vto=-4.0 )
```

Trong câu lệnh model JFET, “.model” được theo sau bởi tên model để câu lệnh phần tử JFET dùng nó nhận ra model này. Sau tên model là pjf hoặc njf, lần lượt cho JFET kênh p (p-channel) hoặc kênh n (n-channel). Một danh sách dài các tham số JFET có thể theo sau. Ta chỉ cho thấy cách đặt V<sub>p</sub>, điện áp thắt kênh, bằng -4.0 V cho một model JFET kênh n (n-channel). Nếu không, tham số vto này mặc định là -2.5 V hoặc 2.5V lần lượt cho linh kiện kênh n (n-channel) hoặc kênh p (p-channel).

**MOSFET, transistor hiệu ứng trường kim loại oxide** Tên phần tử MOSFET phải bắt đầu bằng “m”, và là từ đầu tiên trong câu lệnh phần tử. Tiếp theo là bốn số node lần lượt cho drain, gate, source và đế. Tiếp theo là tên model. Lưu ý rằng trong ví dụ, source và đế đều được nối vào cùng node “0”. MOSFET rời được đóng vỏ như linh kiện ba cực, source và đế là cùng một cực vật lý. MOSFET tích hợp là linh kiện bốn cực; đế là cực thứ tư. MOSFET tích hợp có thể có nhiều linh kiện dùng chung một đế, tách biệt với các source. Tuy vậy, các source vẫn có thể được nối vào đế chung.

```
General form:  m[name] [drain] [gate] [source] [substrate] [model]
               .model [modelname] [nmos or pmos] ( [parmtr1=x] . . . )
Example:       m1 2 3 0 0 mod1
               m5 5 6 0 0 mod4
               .model mod1 pmos
               .model mod4 nmos ( vto=1 )
```

Câu lệnh model MOSFET bắt đầu bằng “.model”, tiếp theo là tên model, tiếp theo là “pmos” hoặc “nmos”. Các tham số model MOSFET tuỳ chọn theo sau. Danh sách các tham số có thể dùng rất dài. Xem Tập 5, “MOSFET” để biết chi tiết. [17] Nhà sản xuất MOSFET cung cấp các model chi tiết. Nếu không, các giá trị mặc định có hiệu lực.

Mục này cung cấp lượng thông tin SPICE tối thiểu về semiconductor. Các model trình bày ở đây cho phép mô phỏng các mạch cơ bản. Đặc biệt, các model này không tính tới hoạt động tốc độ cao hay tần số cao. Các mô phỏng được trình bày trong Tập 5 Chương 7, “Using SPICE ...”.

- **ÔN TẬP:**
- Semiconductor có thể được mô phỏng trên máy tính bằng SPICE.
- SPICE cung cấp các câu lệnh phần tử và model cho diode, BJT, JFET và MOSFET.

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Maciej Noszczyski** (tháng 12 năm 2003): Sửa cách viết tên Niels Bohr.

**Bill Heath** (tháng 9 năm 2002): Chỉ ra lỗi trong hình minh hoạ nguyên tử carbon – hạt nhân được vẽ với bảy proton thay vì sáu.

## Tài liệu tham khảo

[1] David D. Awschalom, Michael E. Flatte, Nitin Samarth, “Spintronics”, Scientific American, June 2002 at `http://www.sciam.com`

[2] John Bland, “The Fluxoid” in “A Mossbauer Spectroscopy and Magnetometry Study of Magnetic Multilayers and Oxides”, Oliver Lodge Laboratory, Department of Physics, University of Liverpool, 2002, at `http://www.cmp.liv.ac.uk/frink/thesis/thesis/node45.html`

[3] John Bland, “Superconducting Quantum Interference Device (SQUID)” in “A Mossbauer Spectroscopy and Magnetometry Study of Magnetic Multilayers and Oxides”, Oliver Lodge Laboratory, Department of Physics, University of Liverpool, 2002, at `http://www.cmp.liv.ac.uk/frink/thesis/thesis/node48.html`

[4] John Bland, “SQUID Magnetometer” in “A Mossbauer Spectroscopy and Magnetometry Study of Magnetic Multilayers and Oxides”, Oliver Lodge Laboratory, Department of Physics, University of Liverpool, 2002, at `http://www.cmp.liv.ac.uk/frink/thesis/thesis/node48.html`

[5] Darren K. Brock, “RSFQ Technology: Circuits and Systems”, Hypres, Inc., NY, at `http://www.hypres.com/papers/Brock-RSFQ-CirSys-Rev01.pdf`

[6] Matthew Broersma , “Nanotubes break semiconducting record”, Cnet News, December 19, 2003, at `http://news.com.com/2100-1006-5129761.html`

[7] “Carbon Nanotube Transistor”, Physics News Graphics, May 13, 1998, at `http://www.aip.org/mgr/png/html/tubefet.htm`

[8] E. R. Brown, C. D. Parker, “Resonant Tunnel Diodes as Submillimetre-Wave Sources”, Philosophical Transactions: Mathematical, Physical and Engineering Sciences, Vol. 354, No. 1717, The Current Status of Semiconductor Tunnelling Devices (Oct. 15, 1996), pp. 2365-2381 at `http://links.jstor.org/sici?sici=1364-503X(19961015)354%3A1717%3C2365%3ARTDASS%3E2.0.CO%3B2-Q`

[9] W. J. Gallagher, S. S. P. Parkin, “Development of the magnetic tunnel junction MRAM at IBM: From first junctions to a 16-Mb MRAM demonstrator chip”, IBM Research and Development, Spintronics, Volume 50, Number 1, 2006, at `http://www.research.ibm.com/journal/rd/501/gallagher.html`

[10] “IBM, Infineon Develop Most Advanced MRAM Technology to Date”, IBM Research, at `http://domino.research.ibm.com/comm/pr.nsf/pages/news.20030610_mram.html`

[11] Linda Geppert “Quantum Transistors: toward nanoectronic”, IEEE Spectrum, September 2000, at `http://www.ece.osu.edu/˜berger/press/quan0900.pdf`

[12] A. K. Geim1 and K. S. Novoselov1 , “The rise of graphene”, Nature Materials, 6, 2007, at `http://www.nature.com/nmat/journal/v6/n3/full/nmat1849.html`

[13] Ilan Greenberg, “Transistor Technology Takes a Quantum Leap”, Wired News, December 8, 1997, at `http://www.wired.com/news/technology/0,1282,8994,00.html`

[14] R. Colin Johnson, “Spintronics approach advances toward live chips,” EE Times, 11/06/2006, at `http://www.eetimes.com/showArticle.jhtml?articleID=193500309`

[15] R. Colin Johnson “ U. of Delaware researchers edge closer to spintronics,” EE Times, 07/26/2007, at `http://www.eetimes.com/news/design/showArticle.jhtml?articleID=201201400`

[16] R. Colin Johnson, “Can metal-insulator electronics do it better, sans semiconductors?” `http://www.eetimes.com/showArticle.jhtml?articleID=201200024`

[17] Tony R. Kuphaldt, “Lessons in Electricity”, Reference, Vol. 5, Ch 7, 2007 at `http://www.ibiblio.org/obp/electricCircuits/Ref/spice.html`

[18] Tom Lee, “Is nonvolatile MRAM right for your consumer embedded device application? ”, Freescale Semiconductor at `http://www.acumeninfo.com/subscriber/article/getArticle.jhtml?articleId=197006965`

[19] HyperPhysics, “SQUID Magnetometer”, HyperPhysics at `http://hyperphysics.phy-astr.gsu.edu/hbase/solids/squid.html`

[20] Phillip F. Schewe, Ben Stein, “A Quantum Tunneling Transistor”, Physics Nessw Update, Number 357, February 4, 1998, at `http://www.aip.org/pnu/1998/physnews.357.htm`

[21] “Why MIIM?”, Phiar Corporation, at `http://www.phiar.com/whyMIIM.php4`

[22] “What is Quantum Tunneling?”, Phiar Corporation, at `http://www.phiar.com/whatQuantum.php4`

[23] Oxford University, “Theory, Superconductor Synthesis”, Oxford University, 1996, at `http://www.chem.ox.ac.uk/vrchemistry/super/theory.htm`

[24] John Walko, “Graphene transistor to rival silicon, say researchers”, EE Times Europe, 03/02/2007, at `http://www.eetimes.com/news/design/showArticle.jhtml?articleID=197700700`

[25] Ying-Yu Tzou,“Power Electronics: An Introduction”, Institute of Control Engineering, National Chiao Tung University, at `http://pemclab.cn.nctu.edu.tw/peclub/w3cnotes`
