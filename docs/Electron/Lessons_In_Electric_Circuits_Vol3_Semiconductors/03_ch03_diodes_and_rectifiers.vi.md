# Chương 3: DIODE VÀ BỘ CHỈNH LƯU (DIODES AND RECTIFIERS)

## 3.1 Giới thiệu

*Diode* là một linh kiện điện cho phép dòng điện đi qua nó theo một chiều dễ dàng hơn nhiều so với chiều kia. Loại diode phổ biến nhất trong thiết kế mạch hiện đại là diode *semiconductor*, dù vẫn có những công nghệ diode khác. Diode semiconductor được ký hiệu trong sơ đồ mạch như Hình 3.1. Theo thông lệ, thuật ngữ “diode” được dành cho các linh kiện tín hiệu nhỏ, I ≤ 1 A. Thuật ngữ *bộ chỉnh lưu* (rectifier) được dùng cho các linh kiện power, I > 1 A.

![](images/p107_1.png)

Hình 3.1: Ký hiệu sơ đồ của diode semiconductor: Các mũi tên cho biết chiều của dòng electron.

Khi được đặt trong một mạch pin-bóng đèn (battery-lamp) đơn giản, diode sẽ hoặc cho phép hoặc ngăn dòng điện qua bóng đèn, tuỳ theo cực tính của điện áp đặt vào. (Hình 3.2)

![](images/p107_2.png)

Hình 3.2: Hoạt động của diode: (a) Dòng điện được phép chạy; diode được phân cực thuận. (b) Dòng điện bị ngăn; diode bị phân cực ngược.

Khi cực tính của pin sao cho electron được phép chạy qua diode, diode được gọi là *phân cực thuận* (forward-biased). Ngược lại, khi pin bị lắp “ngược” và diode chặn dòng điện, diode được gọi là *phân cực ngược* (reverse-biased). Có thể coi diode như một công tắc: “đóng” khi phân cực thuận (forward-biased) và “mở” khi phân cực ngược (reverse-biased).

Điều khá lạ là “đầu mũi tên” của ký hiệu diode lại chỉ *ngược* chiều dòng electron. Đó là vì ký hiệu diode do các kỹ sư phát minh, mà họ chủ yếu dùng ký hiệu *dòng quy ước* (conventional flow) trong sơ đồ của mình, biểu diễn dòng điện như dòng điện tích đi từ phía dương (+) của nguồn điện áp sang phía âm (-). Quy ước này đúng cho mọi ký hiệu semiconductor có “đầu mũi tên”: mũi tên chỉ theo chiều được phép của dòng quy ước, và ngược với chiều được phép của dòng electron.

Hành vi của diode tương tự hành vi của một thiết bị thuỷ lực gọi là *van một chiều* (check valve). Van một chiều chỉ cho chất lưu chạy qua nó theo một chiều như trong Hình 3.3.

![](images/p108_1.png)

Hình 3.3: Phép so sánh với van một chiều thuỷ lực: (a) Dòng electron được phép chạy. (b) Dòng điện bị ngăn.

Về cơ bản, van một chiều là thiết bị vận hành bằng áp suất (pressure-operated): chúng mở ra và cho chất lưu chạy qua nếu áp suất trên chúng có đúng “cực tính” để mở cửa van (trong phép so sánh ở hình, áp suất chất lưu bên phải lớn hơn bên trái). Nếu áp suất có “cực tính” ngược lại, chênh lệch áp suất trên van một chiều sẽ đóng và giữ cửa van để không có dòng chảy.

Giống như van một chiều, về cơ bản diode là linh kiện vận hành bằng “áp suất” (“pressure-” operated, tức vận hành bằng điện áp, voltage-operated). Điểm khác biệt cốt yếu giữa phân cực thuận (forward-bias) và phân cực ngược (reverse-bias) là cực tính của điện áp rơi trên diode. Hãy xem kỹ hơn mạch pin-diode-bóng đèn (battery-diode-lamp) đơn giản đã trình bày trước đó, lần này khảo sát điện áp rơi trên các linh kiện khác nhau trong Hình 3.4.

![](images/p108_2.png)

Hình 3.4: Đo điện áp trong mạch diode: (a) Phân cực thuận. (b) Phân cực ngược.

Một diode phân cực thuận (forward-biased) dẫn dòng điện và có một điện áp nhỏ rơi trên nó, để phần lớn điện áp pin rơi trên bóng đèn. Nếu đảo cực tính pin, diode trở thành phân cực ngược (reverse-biased), và chịu *toàn bộ* điện áp của pin, không để lại gì cho bóng đèn. Nếu ta coi diode là một công tắc tự tác động (self-actuating) (đóng ở chế độ phân cực thuận (forward-bias) và mở ở chế độ phân cực ngược (reverse-bias)), hành vi này là hợp lý. Khác biệt đáng kể nhất là diode có điện áp rơi khi dẫn lớn hơn nhiều so với một công tắc cơ khí thông thường (0.7 volt so với hàng chục millivolt).

Sụt áp phân cực thuận (forward-bias) này của diode là do tác động của vùng nghèo hình thành bởi tiếp giáp P-N dưới ảnh hưởng của một điện áp đặt vào. Nếu không có điện áp nào đặt lên diode semiconductor, một vùng nghèo mỏng tồn tại quanh vùng tiếp giáp P-N, ngăn dòng điện chạy qua. (Hình 3.5 (a)) Vùng nghèo hầu như không có hạt tải điện sẵn có, và hoạt động như một chất cách điện:

![](images/p109_1.png)

Hình 3.5: Các cách biểu diễn diode: model tiếp giáp PN (PN-junction), ký hiệu sơ đồ, linh kiện thực.

Ký hiệu sơ đồ của diode được vẽ trong Hình 3.5 (b) sao cho anode (đầu chỉ hướng) tương ứng với semiconductor loại P (P-type) ở (a). Vạch cathode, đầu không chỉ hướng (non-pointing), ở (b) tương ứng với vật liệu loại N (N-type) ở (a). Cũng lưu ý rằng vạch cathode trên linh kiện thực (c) tương ứng với cathode trên ký hiệu.

Nếu đặt một điện áp phân cực ngược (reverse-biasing) lên tiếp giáp P-N, vùng nghèo này mở rộng ra, cản trở thêm bất kỳ dòng điện nào qua nó. (Hình 3.6)

![](images/p109_2.png)

Hình 3.6: Vùng nghèo mở rộng khi phân cực ngược.

Ngược lại, nếu đặt một điện áp phân cực thuận (forward-biasing) lên tiếp giáp P-N, vùng nghèo co lại, trở nên mỏng hơn. Diode cản trở dòng điện qua nó ít hơn. Tuy vậy, để có một dòng điện duy trì qua diode, vùng nghèo phải bị điện áp đặt vào làm co lại hoàn toàn. Việc này cần một điện áp tối thiểu nhất định, gọi là *điện áp thuận* (forward voltage), như minh hoạ trong Hình 3.7.

![](images/p110_1.png)

Hình 3.7: Tăng phân cực thuận từ (a) tới (b) làm giảm độ dày vùng nghèo.

Với diode silicon, điện áp thuận điển hình là 0.7 volt, danh định. Với diode germanium, điện áp thuận chỉ là 0.3 volt. Thành phần hoá học của tiếp giáp P-N cấu thành diode quyết định giá trị điện áp thuận danh định của nó, đó là lý do diode silicon và diode germanium có điện áp thuận khác nhau như vậy. Sụt áp thuận giữ gần như không đổi trong một dải dòng điện diode rộng, nghĩa là sụt áp diode không giống sụt áp của một resistor hay thậm chí của một công tắc bình thường (đang đóng). Trong hầu hết các phép phân tích mạch đơn giản hoá, sụt áp trên một diode đang dẫn có thể được coi là không đổi ở giá trị danh định và không liên quan tới cường độ dòng điện.

Thực ra, sụt áp thuận phức tạp hơn. Có một phương trình mô tả chính xác dòng điện qua diode, cho trước điện áp rơi trên tiếp giáp, nhiệt độ của tiếp giáp và một số hằng số vật lý. Nó thường được gọi là *phương trình diode* (diode equation):

![](images/p110_2.png)

Số hạng kT/q mô tả điện áp sinh ra bên trong tiếp giáp P-N do tác động của nhiệt độ, và được gọi là *điện áp nhiệt* (thermal voltage), hay V<sub>t</sub> của tiếp giáp. Ở nhiệt độ phòng, giá trị này khoảng 26 millivolt. Biết điều này, và giả sử hệ số “không lý tưởng” (nonideality) bằng 1, ta có thể đơn giản hoá phương trình diode và viết lại (re-write) như sau:

![](images/p111_1.png)

Bạn không cần biết “phương trình diode” để phân tích các mạch diode đơn giản. Chỉ cần hiểu rằng điện áp rơi trên một diode đang dẫn dòng điện (current-conducting) *có* thay đổi theo cường độ dòng điện qua nó, nhưng sự thay đổi này khá nhỏ trong một dải dòng điện rộng. Đây là lý do nhiều sách giáo khoa chỉ nói rằng sụt áp trên một diode semiconductor đang dẫn giữ không đổi ở 0.7 volt với silicon và 0.3 volt với germanium. Tuy nhiên, một số mạch cố ý tận dụng quan hệ dòng điện/điện áp dạng mũ vốn có của tiếp giáp P-N, và vì thế chỉ có thể hiểu được trong bối cảnh của phương trình này. Ngoài ra, vì nhiệt độ là một yếu tố trong phương trình diode, một tiếp giáp P-N phân cực thuận (forward-biased) cũng có thể được dùng làm thiết bị cảm biến nhiệt độ (temperature-sensing), và vì thế chỉ có thể hiểu được nếu ta nắm được về mặt khái niệm quan hệ toán học này.

Một diode phân cực ngược (reverse-biased) ngăn dòng điện đi qua nó, do vùng nghèo đã mở rộng. Trên thực tế, một lượng dòng điện rất nhỏ có thể và thực sự đi qua một diode phân cực ngược (reverse-biased), gọi là *dòng điện rò* (leakage current), nhưng có thể bỏ qua nó trong hầu hết các trường hợp. Khả năng chịu điện áp phân cực ngược (reverse-bias) của diode là có giới hạn, như với mọi chất cách điện. Nếu điện áp phân cực ngược (reverse-bias) đặt vào quá lớn, diode sẽ rơi vào tình trạng gọi là *đánh thủng* (breakdown) (Hình 3.8), thường mang tính phá huỷ. Định mức điện áp phân cực ngược (reverse-bias) tối đa của diode được gọi là *Điện áp ngược đỉnh* (Peak Inverse Voltage), hay *PIV*, và có thể lấy từ nhà sản xuất. Giống điện áp thuận, định mức PIV của diode thay đổi theo nhiệt độ, chỉ khác là PIV *tăng* khi nhiệt độ tăng và *giảm* khi diode nguội đi – hoàn toàn ngược với điện áp thuận.

Thông thường, định mức PIV của một diode “chỉnh lưu” thông dụng ít nhất là 50 volt ở nhiệt độ phòng. Có những diode với định mức PIV tới hàng nghìn volt, giá phải chăng.

- **ÔN TẬP:**
- *Diode* là một linh kiện điện hoạt động như một van một chiều (one-way) đối với dòng điện.
- Khi đặt điện áp lên diode theo cách mà diode cho dòng điện đi qua, diode được gọi là *phân cực thuận* (forward-biased).
- Khi đặt điện áp lên diode theo cách mà diode ngăn dòng điện, diode được gọi là *phân cực ngược* (reverse-biased).
- Điện áp rơi trên một diode đang dẫn, phân cực thuận (forward-biased), được gọi là *điện áp thuận* (forward voltage). Điện áp thuận của diode chỉ thay đổi rất ít khi dòng điện thuận và nhiệt độ thay đổi, và được quyết định bởi thành phần hoá học của tiếp giáp P-N.

![](images/p112_1.png)

Hình 3.8: Đường đặc tính diode: cho thấy điểm gãy (knee) ở phân cực thuận 0.7 V với Si, và đánh thủng ngược.

- Diode silicon có điện áp thuận khoảng 0.7 volt.
- Diode germanium có điện áp thuận khoảng 0.3 volt.
- Điện áp phân cực ngược (reverse-bias) tối đa mà diode chịu được mà không bị “đánh thủng” được gọi là định mức *Điện áp ngược đỉnh* (Peak Inverse Voltage), hay *PIV*.

## 3.2 Kiểm tra diode bằng meter

Xác định được cực tính (cathode hay anode) và chức năng cơ bản của một diode là một kỹ năng rất quan trọng đối với người chơi điện tử hoặc kỹ thuật viên. Vì ta biết rằng về cơ bản diode chẳng qua là một van một chiều (one-way) đối với dòng điện, nên hợp lý là ta có thể kiểm chứng bản chất một chiều (one-way) của nó bằng một ohmmeter DC (chạy bằng pin, battery-powered) như trong Hình 3.9. Khi nối theo một chiều qua diode, meter sẽ chỉ một điện trở rất thấp như ở (a). Khi nối theo chiều kia qua diode, nó sẽ chỉ một điện trở rất cao như ở (b) (“OL” trên một số loại meter số).

Dĩ nhiên, để xác định đầu nào của diode là cathode và đầu nào là anode, bạn phải biết chắc chắn que đo nào của meter là dương (+) và que nào là âm (-) khi đặt ở chức năng “điện trở” hay “Ω”. Với hầu hết các multimeter số tôi từng thấy, que đỏ trở thành dương và que đen là âm khi đặt ở chế độ đo điện trở, theo đúng quy ước mã màu (color-code) điện tử tiêu chuẩn. Tuy nhiên, điều này không được đảm bảo với mọi meter. Ví dụ, nhiều multimeter analog thực ra lại làm que đen thành dương (+) và que đỏ thành âm (-) khi chuyển sang chức năng “điện trở”, vì chế tạo theo cách đó dễ hơn!

![](images/p113_1.png)

Hình 3.9: Xác định cực tính diode: (a) Điện trở thấp cho biết phân cực thuận, que đen là cathode và que đỏ là anode (với hầu hết meter) (b) Đảo que đo cho thấy điện trở cao, cho biết phân cực ngược.

Một vấn đề khi dùng ohmmeter để kiểm tra diode là các số đọc thu được chỉ có giá trị định tính, không có giá trị định lượng. Nói cách khác, ohmmeter chỉ cho bạn biết diode dẫn theo chiều nào; chỉ số điện trở thấp (low-value) thu được khi dẫn là vô dụng. Nếu một ohmmeter chỉ giá trị “1.73 ohm” khi phân cực thuận (forward-biasing) một diode, con số 1.73 Ω đó không biểu thị bất kỳ đại lượng thực tế (real-world) nào hữu ích với chúng ta với tư cách kỹ thuật viên hay người thiết kế mạch. Nó không biểu thị sụt áp thuận cũng không biểu thị điện trở “khối” nào trong vật liệu semiconductor của bản thân diode, mà là một con số phụ thuộc vào cả hai đại lượng và sẽ thay đổi đáng kể tuỳ theo ohmmeter cụ thể được dùng để đo.

Vì lý do này, một số nhà sản xuất multimeter số trang bị cho meter của họ một chức năng “kiểm tra diode” (diode check) đặc biệt, hiển thị sụt áp thuận thực tế của diode tính bằng volt, thay vì một con số “điện trở” tính bằng ohm. Các meter này hoạt động bằng cách ép một dòng điện nhỏ qua diode và đo điện áp rơi giữa hai que đo. (Hình 3.10)

Số đọc điện áp thuận thu được bằng một meter như vậy thường thấp hơn mức sụt áp “bình thường” 0.7 volt với silicon và 0.3 volt với germanium, vì dòng điện do meter cung cấp rất nhỏ. Nếu không có multimeter có chức năng kiểm tra diode (diode-check), hoặc bạn muốn đo sụt áp thuận của diode ở một dòng điện không quá nhỏ (non-trivial), có thể lắp mạch trong Hình 3.11 dùng một pin, một resistor và một voltmeter

Nối ngược diode vào mạch kiểm tra này sẽ chỉ làm voltmeter chỉ toàn bộ điện áp của pin.

Nếu mạch này được thiết kế để cung cấp một dòng điện không đổi hoặc gần như không đổi qua diode bất kể sụt áp thuận thay đổi, nó có thể được dùng làm cơ sở cho một thiết bị đo nhiệt độ (temperature-measurement), điện áp đo được trên diode tỷ lệ nghịch với nhiệt độ tiếp giáp diode. Dĩ nhiên, dòng điện diode nên được giữ ở mức tối thiểu để tránh tự phát nóng (self-heating) (diode tiêu tán một lượng nhiệt năng đáng kể), vốn sẽ gây nhiễu cho phép đo nhiệt độ.

Hãy lưu ý rằng một số multimeter số có chức năng “kiểm tra diode” có thể xuất ra một điện áp thử rất thấp (dưới 0.3 volt) khi đặt ở chức năng “điện trở” (Ω) thông thường: quá thấp để làm co lại hoàn toàn vùng nghèo của một tiếp giáp PN. Ý tưởng ở đây là chức năng “kiểm tra diode” dùng để kiểm tra các linh kiện semiconductor, còn chức năng “điện trở” dùng cho mọi thứ khác. Bằng cách dùng một điện áp thử rất thấp để đo điện trở, kỹ thuật viên dễ đo điện trở của các linh kiện không phải semiconductor (non-semiconductor) được nối với linh kiện semiconductor hơn, vì các tiếp giáp của linh kiện semiconductor sẽ không bị phân cực thuận (forward-biased) với điện áp thấp như vậy.

![](images/p114_1.png)

Hình 3.10: Meter có chức năng “Kiểm tra diode” (Diode check) hiển thị sụt áp thuận 0.548 volt thay vì một điện trở thấp.

![](images/p114_2.png)

Hình 3.11: Đo điện áp thuận của diode khi meter không có chức năng “kiểm tra diode”: (a) Sơ đồ mạch. (b) Sơ đồ hình ảnh.

Hãy xét ví dụ một resistor và một diode mắc song song, được hàn cố định trên một bảng mạch in (printed circuit board, PCB). Bình thường, ta sẽ phải tháo hàn resistor khỏi mạch (ngắt nó khỏi mọi linh kiện khác) trước khi đo điện trở của nó, nếu không mọi linh kiện mắc song song (parallel-connected) sẽ ảnh hưởng tới số đọc thu được. Khi dùng một multimeter xuất ra điện áp thử rất thấp tới các que đo ở chế độ chức năng “điện trở”, tiếp giáp PN của diode sẽ không có đủ điện áp đặt lên để trở nên phân cực thuận (forward-biased), và sẽ chỉ cho một dòng điện không đáng kể đi qua. Kết quả là meter “thấy” diode như một mạch hở (không thông mạch), và chỉ ghi nhận điện trở của resistor. (Hình 3.12)

![](images/p115_1.png)

Hình 3.12: Ohmmeter có điện áp thử thấp (<0.7 V) không thấy diode, nhờ đó đo được các resistor mắc song song.

Nếu dùng một ohmmeter như vậy để kiểm tra một diode, nó sẽ chỉ một điện trở rất cao (nhiều mega-ohms) ngay cả khi được nối với diode theo chiều “đúng” (phân cực thuận, forward-biased). (Hình 3.13)

Khả năng chịu điện áp ngược của diode không dễ kiểm tra như vậy, vì vượt quá PIV của một diode bình thường thường dẫn tới phá huỷ diode. Tuy vậy, các loại diode đặc biệt được thiết kế để “đánh thủng” ở chế độ phân cực ngược (reverse-bias) mà không bị hư hại (gọi là *diode zener*) được kiểm tra bằng chính mạch nguồn điện áp / resistor / voltmeter đó, miễn là nguồn điện áp có giá trị đủ cao để ép diode vào vùng đánh thủng. Chủ đề này sẽ được bàn thêm trong một mục sau của chương này.

- **ÔN TẬP:**
- Có thể dùng ohmmeter để kiểm tra định tính chức năng của diode. Phải đo được điện trở thấp theo một chiều và điện trở rất cao theo chiều kia. Khi dùng ohmmeter cho mục đích này, hãy chắc chắn bạn biết que đo nào là dương và que nào là âm! Cực tính thực tế có thể không theo màu que đo như bạn nghĩ, tuỳ theo thiết kế cụ thể của meter.

![](images/p116_1.png)

Hình 3.13: Ohmmeter có điện áp thử thấp, quá thấp để phân cực thuận diode, không thấy diode.

- Một số multimeter có chức năng “kiểm tra diode” hiển thị điện áp thuận thực tế của diode khi nó đang dẫn dòng điện. Các meter như vậy thường chỉ điện áp thuận hơi thấp hơn mức “danh định” của diode, do lượng dòng điện dùng trong lúc kiểm tra rất nhỏ.

## 3.3 Các thông số định mức của diode

Ngoài sụt áp thuận (V<sub>f</sub> ) và điện áp ngược đỉnh (PIV), diode còn có nhiều thông số định mức khác quan trọng đối với thiết kế mạch và lựa chọn linh kiện. Các nhà sản xuất semiconductor cung cấp đặc tả chi tiết về sản phẩm của họ – kể cả diode – trong các tài liệu gọi là *datasheet*. Datasheet cho rất nhiều loại linh kiện semiconductor có thể tìm thấy trong sách tra cứu và trên internet. Tôi thích dùng internet làm nguồn đặc tả linh kiện vì mọi dữ liệu lấy từ website của nhà sản xuất đều được cập nhật (up-to-date).

Một datasheet diode điển hình sẽ có số liệu cho các tham số sau:

Điện áp ngược lặp lại tối đa = V<sub>RRM</sub> , lượng điện áp tối đa mà diode chịu được ở chế độ phân cực ngược (reverse-bias), dưới dạng các xung lặp lại. Lý tưởng thì con số này là vô hạn.

Điện áp ngược DC tối đa = V<sub>R</sub> hoặc V<sub>DC</sub>, lượng điện áp tối đa mà diode chịu được liên tục ở chế độ phân cực ngược (reverse-bias). Lý tưởng thì con số này là vô hạn.

Điện áp thuận tối đa = V<sub>F</sub> , thường được ghi ở dòng điện thuận định mức của diode. Lý tưởng thì con số này bằng không: diode hoàn toàn không cản trở dòng điện thuận. Trên thực tế, điện áp thuận được mô tả bằng “phương trình diode”.

Dòng điện thuận (trung bình) tối đa = I<sub>F(AV )</sub>, lượng dòng điện trung bình tối đa mà diode có thể dẫn ở chế độ phân cực thuận. Về cơ bản đây là một giới hạn nhiệt: tiếp giáp PN chịu được bao nhiêu nhiệt, biết rằng power tiêu tán bằng dòng điện (I) nhân điện áp (V hoặc E) và điện áp thuận phụ thuộc vào cả dòng điện lẫn nhiệt độ tiếp giáp. Lý tưởng thì con số này là vô hạn.

Dòng điện thuận (đỉnh hoặc xung) tối đa = I<sub>F SM</sub> hoặc i<sub>f(surge)</sub>, lượng dòng điện đỉnh tối đa mà diode có thể dẫn ở chế độ phân cực thuận. Một lần nữa, định mức này bị giới hạn bởi nhiệt dung của tiếp giáp diode, và thường cao hơn nhiều so với định mức dòng điện trung bình do quán tính nhiệt (việc diode cần một khoảng thời gian hữu hạn để đạt nhiệt độ tối đa ứng với một dòng điện nhất định). Lý tưởng thì con số này là vô hạn.

Tổng tiêu tán tối đa = P<sub>D</sub>, lượng power (tính bằng watt) mà diode được phép tiêu tán, gồm tiêu tán (P=IE) bằng dòng điện diode nhân sụt áp diode, và cả tiêu tán (P=I<sup>2</sup>R) bằng bình phương dòng điện diode nhân điện trở khối. Về cơ bản bị giới hạn bởi nhiệt dung của diode (khả năng chịu nhiệt độ cao).

Nhiệt độ tiếp giáp làm việc = T<sub>J</sub>, nhiệt độ tối đa cho phép đối với tiếp giáp PN của diode, thường ghi bằng độ C (<sup>o</sup>C). Nhiệt là “gót chân Achilles” của linh kiện semiconductor: chúng *phải* được giữ mát để hoạt động đúng và có tuổi thọ dài.

Dải nhiệt độ bảo quản = T<sub>ST G</sub>, dải nhiệt độ cho phép để bảo quản một diode (không cấp điện). Đôi khi được ghi cùng với nhiệt độ tiếp giáp làm việc (T<sub>J</sub>), vì định mức nhiệt độ bảo quản tối đa và định mức nhiệt độ làm việc tối đa thường giống nhau. Tuy vậy, nếu có khác, định mức nhiệt độ bảo quản tối đa sẽ lớn hơn định mức nhiệt độ làm việc tối đa.

Nhiệt trở = R(Θ), chênh lệch nhiệt độ giữa tiếp giáp và không khí bên ngoài (R(Θ)<sub>JA</sub>) hoặc giữa tiếp giáp và các chân (R(Θ)<sub>JL</sub>) ứng với một mức tiêu tán power nhất định. Tính bằng đơn vị độ C trên watt (<sup>o</sup>C/W). Lý tưởng thì con số này bằng không, nghĩa là vỏ diode là một vật dẫn và tản nhiệt hoàn hảo, có thể truyền toàn bộ nhiệt năng từ tiếp giáp ra không khí bên ngoài (hoặc ra các chân) mà không có chênh lệch nhiệt độ nào qua bề dày vỏ diode. Nhiệt trở cao nghĩa là diode sẽ tích tụ nhiệt độ quá mức tại tiếp giáp (nơi quan trọng nhất) dù đã cố gắng hết sức làm mát bên ngoài diode, và do đó sẽ giới hạn mức tiêu tán power tối đa của nó.

Dòng điện ngược tối đa = I<sub>R</sub>, lượng dòng điện qua diode khi hoạt động ở chế độ *phân cực ngược* (reverse-bias), với điện áp ngược định mức tối đa đặt vào (V<sub>DC</sub> ). Đôi khi được gọi là *dòng điện rò* (leakage current). Lý tưởng thì con số này bằng không, vì một diode hoàn hảo sẽ chặn toàn bộ dòng điện khi bị phân cực ngược (reverse-biased). Trên thực tế, nó rất nhỏ so với dòng điện thuận tối đa.

Điện dung tiếp giáp điển hình = C<sub>J</sub>, lượng điện dung điển hình vốn có của tiếp giáp, do vùng nghèo đóng vai trò chất điện môi ngăn cách chỗ nối anode và cathode. Đây thường là một con số rất nhỏ, đo trong khoảng picofarad (pF).

Thời gian phục hồi ngược = t<sub>rr</sub> , khoảng thời gian cần để diode “tắt” khi điện áp trên nó đổi từ cực tính phân cực thuận (forward-bias) sang phân cực ngược (reverse-bias). Lý tưởng thì con số này bằng không: diode ngừng dẫn điện *ngay lập tức* khi đảo cực tính. Với một diode chỉnh lưu điển hình, thời gian phục hồi ngược nằm trong khoảng hàng chục micro giây; với một diode “chuyển mạch nhanh”, nó có thể chỉ vài nano giây.

Hầu hết các tham số này thay đổi theo nhiệt độ hoặc các điều kiện làm việc khác, nên một con số duy nhất không mô tả đầy đủ bất kỳ định mức nào. Vì vậy, nhà sản xuất cung cấp đồ thị các định mức của linh kiện theo các biến khác (như nhiệt độ), để người thiết kế mạch hiểu rõ hơn linh kiện có khả năng tới đâu.

## 3.4 Mạch chỉnh lưu

Giờ ta tới ứng dụng phổ biến nhất của diode: *chỉnh lưu* (rectification). Định nghĩa đơn giản, chỉnh lưu là việc biến đổi dòng điện xoay chiều (AC) thành dòng điện một chiều (DC). Việc này cần một linh kiện chỉ cho electron chạy theo một chiều (one-way). Như ta đã thấy, đây chính xác là điều diode semiconductor làm. Loại mạch chỉnh lưu đơn giản nhất là bộ chỉnh lưu *nửa sóng* (half-wave). Nó chỉ cho một nửa dạng sóng AC đi qua tới tải. (Hình 3.14)

![](images/p118_1.png)

Hình 3.14: Mạch chỉnh lưu nửa sóng (Half-wave).

Với hầu hết các ứng dụng power, chỉnh lưu nửa sóng (half-wave) không đáp ứng được yêu cầu. Thành phần hài trong dạng sóng đầu ra của bộ chỉnh lưu rất lớn và do đó khó lọc. Hơn nữa, nguồn power AC chỉ cấp power cho tải trong một nửa của mỗi chu kỳ đầy đủ, nghĩa là một nửa khả năng của nó không được dùng. Tuy nhiên, chỉnh lưu nửa sóng (Half-wave) là một cách rất đơn giản để giảm power cấp cho một tải điện trở. Một số công tắc làm mờ đèn hai vị trí (two-position) cấp toàn bộ power AC cho dây tóc bóng đèn để có độ sáng “tối đa”, rồi chỉnh lưu nửa sóng (half-wave) để có ánh sáng yếu hơn. (Hình 3.15)

![](images/p118_2.png)

Hình 3.15: Ứng dụng chỉnh lưu nửa sóng (Half-wave): Bộ làm mờ đèn hai mức.

Ở vị trí công tắc “Dim” (mờ), bóng đèn sợi đốt nhận khoảng một nửa (one-half) power so với khi hoạt động bình thường với AC toàn sóng (full-wave). Vì power chỉnh lưu nửa sóng (half-wave) đập xung nhanh hơn nhiều so với thời gian dây tóc kịp nóng lên và nguội đi, bóng đèn không nhấp nháy. Thay vào đó, dây tóc của nó chỉ hoạt động ở nhiệt độ thấp hơn bình thường, cho ánh sáng yếu hơn. Nguyên lý cấp power theo “xung” nhanh cho một thiết bị tải đáp ứng chậm (slow-responding) để điều khiển power điện cấp cho nó rất phổ biến trong lĩnh vực điện tử công nghiệp. Vì thiết bị điều khiển (trong trường hợp này là diode) tại bất kỳ thời điểm nào cũng hoặc dẫn hoàn toàn hoặc không dẫn hoàn toàn, nó tiêu tán rất ít nhiệt năng trong khi điều khiển power tải, khiến phương pháp điều khiển power này rất tiết kiệm năng lượng (energy-efficient). Mạch này có lẽ là phương pháp thô sơ nhất có thể để cấp power theo xung cho tải, nhưng nó đủ làm một ứng dụng chứng minh khái niệm (proof-of-concept).

Nếu ta cần chỉnh lưu power AC để tận dụng đầy đủ *cả hai* nửa chu kỳ (half-cycles) của sóng sin, phải dùng một cấu hình mạch chỉnh lưu khác. Mạch như vậy được gọi là bộ chỉnh lưu *toàn sóng* (full-wave). Một loại bộ chỉnh lưu toàn sóng (full-wave), gọi là thiết kế *có điểm giữa* (center-tap), dùng một biến áp có cuộn thứ cấp có điểm giữa (center-tapped) và hai diode, như trong Hình 3.16.

Hoạt động của mạch này dễ hiểu khi xét từng nửa chu kỳ (half-cycle) một. Hãy xét nửa chu kỳ đầu tiên, khi cực tính điện áp nguồn là dương (+) ở trên và âm (-) ở dưới. Lúc này, chỉ diode phía trên dẫn điện; diode phía dưới chặn dòng điện, và tải “thấy” nửa đầu của sóng sin, dương ở trên và âm ở dưới. Chỉ nửa trên của cuộn thứ cấp biến áp mang dòng điện trong nửa chu kỳ (half-cycle) này như trong Hình 3.17.

![](images/p119_1.png)

Hình 3.16: Bộ chỉnh lưu toàn sóng (Full-wave), thiết kế có điểm giữa (center-tapped).

![](images/p119_2.png)

Hình 3.17: Bộ chỉnh lưu toàn sóng có điểm giữa (Full-wave center-tap): Nửa trên của cuộn thứ cấp dẫn điện trong nửa chu kỳ (half-cycle) dương của đầu vào, đưa nửa chu kỳ (half-cycle) dương tới tải.

Trong nửa chu kỳ (half-cycle) tiếp theo, cực tính AC đảo lại. Giờ diode kia và nửa kia của cuộn thứ cấp biến áp mang dòng điện, trong khi các phần của mạch đã mang dòng điện ở nửa chu kỳ (half-cycle) trước nằm không. Tải vẫn “thấy” một nửa sóng sin, cùng cực tính như trước: dương ở trên và âm ở dưới. (Hình 3.18)

![](images/p119_3.png)

Hình 3.18: Bộ chỉnh lưu toàn sóng có điểm giữa (Full-wave center-tap): Trong nửa chu kỳ (half-cycle) âm của đầu vào, nửa dưới của cuộn thứ cấp dẫn điện, đưa một nửa chu kỳ (half-cycle) dương tới tải.

Một nhược điểm của thiết kế chỉnh lưu toàn sóng (full-wave) này là cần một biến áp có cuộn thứ cấp có điểm giữa (center-tapped). Nếu mạch đang xét là mạch power cao, kích thước và chi phí của một biến áp phù hợp là đáng kể. Vì vậy, thiết kế chỉnh lưu có điểm giữa (center-tap) chỉ thấy trong các ứng dụng power thấp (low-power).

Cực tính tại tải của bộ chỉnh lưu toàn sóng có điểm giữa (full-wave center-tapped) có thể được đảo bằng cách đổi chiều các diode. Hơn nữa, các diode đảo chiều có thể được mắc song song với một bộ chỉnh lưu đầu ra dương (positive-output) có sẵn. Kết quả là bộ chỉnh lưu toàn sóng có điểm giữa (full-wave center-tapped) hai cực tính (dual-polarity) trong Hình 3.19. Lưu ý rằng cách nối của chính các diode có cùng cấu hình với một cầu.

![](images/p120_1.png)

Hình 3.19: Bộ chỉnh lưu toàn sóng (full-wave) có điểm giữa hai cực tính

Có một thiết kế chỉnh lưu toàn sóng (full-wave) khác, phổ biến hơn, được xây dựng quanh một cấu hình cầu bốn diode (four-diode). Vì lý do hiển nhiên, thiết kế này được gọi là *cầu toàn sóng* (full-wave bridge). (Hình 3.20)

![](images/p120_2.png)

Hình 3.20: Bộ chỉnh lưu cầu toàn sóng (Full-wave).

Chiều dòng điện trong mạch chỉnh lưu cầu toàn sóng (full-wave) như trong Hình 3.21 đối với nửa chu kỳ (half-cycle) dương và Hình 3.22 đối với các nửa chu kỳ (half-cycles) âm của dạng sóng nguồn AC. Lưu ý rằng bất kể cực tính đầu vào thế nào, dòng điện luôn chạy cùng chiều qua tải. Tức là, nửa chu kỳ (half-cycle) âm của nguồn là nửa chu kỳ (half-cycle) dương tại tải. Ở cả hai cực tính, dòng điện chạy qua hai diode mắc nối tiếp. Vì vậy, điện áp nguồn bị mất hai lần sụt áp diode (0.7·2=1.4 V với Si) trên các diode. Đây là một nhược điểm so với thiết kế toàn sóng có điểm giữa (full-wave center-tap). Nhược điểm này chỉ là vấn đề ở các nguồn cấp điện áp rất thấp.

Nhớ đúng cách bố trí các diode trong mạch chỉnh lưu cầu toàn sóng (full-wave) thường gây khó khăn cho người mới học điện tử. Tôi thấy rằng một cách biểu diễn khác của mạch này dễ nhớ và dễ hiểu hơn. Đó chính xác là cùng một mạch, chỉ khác là mọi diode được vẽ nằm ngang, tất cả đều “chỉ” cùng một hướng. (Hình 3.23)

![](images/p121_1.png)

Hình 3.21: Bộ chỉnh lưu cầu toàn sóng (Full-wave): Dòng electron trong các nửa chu kỳ (half-cycles) dương.

![](images/p121_2.png)

Hình 3.22: Bộ chỉnh lưu cầu toàn sóng (Full-wave): Dòng electron trong các nửa chu kỳ âm.

![](images/p121_3.png)

Hình 3.23: Kiểu bố trí khác cho bộ chỉnh lưu cầu toàn sóng (Full-wave).

Một lợi ích của việc nhớ cách bố trí này cho mạch chỉnh lưu cầu là nó dễ dàng mở rộng thành phiên bản nhiều pha như trong Hình 3.24.

![](images/p122_1.png)

Hình 3.24: Mạch chỉnh lưu cầu toàn sóng ba pha (Three-phase full-wave).

Mỗi dây ba pha (three-phase) nối vào giữa một cặp diode: một diode dẫn power tới phía dương (+) của tải, và diode kia dẫn power tới phía âm (-) của tải. Các hệ nhiều pha có hơn ba pha dễ dàng được đưa vào sơ đồ chỉnh lưu cầu. Ví dụ, hãy xét mạch chỉnh lưu cầu sáu pha (six-phase) trong Hình 3.25.

![](images/p122_2.png)

Hình 3.25: Mạch chỉnh lưu cầu toàn sóng sáu pha (Six-phase full-wave).

Khi chỉnh lưu AC nhiều pha, các xung lệch pha (phase-shifted) chồng lên nhau, tạo ra đầu ra DC “phẳng” hơn nhiều (có ít thành phần AC hơn) so với đầu ra do chỉnh lưu AC một pha (single-phase). Đây là một lợi thế rõ rệt trong các mạch chỉnh lưu công suất cao (high-power), nơi kích thước vật lý đơn thuần của các linh kiện lọc sẽ quá lớn nhưng vẫn phải có power DC ít nhiễu (low-noise). Sơ đồ trong Hình 3.26 cho thấy chỉnh lưu toàn sóng (full-wave) của AC ba pha (three-phase).

Trong mọi trường hợp chỉnh lưu – một pha (single-phase) hay nhiều pha – lượng điện áp AC lẫn trong đầu ra DC của bộ chỉnh lưu được gọi là *điện áp gợn* (ripple voltage). Trong hầu hết các trường hợp, vì DC “tinh khiết” là mục tiêu mong muốn, điện áp gợn là không mong muốn. Nếu mức power không quá lớn, có thể dùng các mạch lọc để giảm lượng gợn trong điện áp đầu ra.

![](images/p123_1.png)

Hình 3.26: AC ba pha (Three-phase) và đầu ra bộ chỉnh lưu toàn sóng 3 pha (3-phase full-wave).

Đôi khi phương pháp chỉnh lưu được gọi tên bằng cách đếm số “xung” DC đầu ra trên mỗi 360<sup>o</sup> “quay” điện. Vậy một mạch chỉnh lưu nửa sóng (half-wave) một pha (single-phase) sẽ được gọi là bộ chỉnh lưu *1 xung* (1-pulse), vì nó tạo ra một xung duy nhất trong thời gian một chu kỳ đầy đủ (360<sup>o</sup>) của dạng sóng AC. Một bộ chỉnh lưu toàn sóng (full-wave) một pha (single-phase) (bất kể thiết kế, có điểm giữa (center-tap) hay cầu) sẽ được gọi là bộ chỉnh lưu *2 xung* (2-pulse), vì nó xuất ra hai xung DC trong khoảng thời gian một chu kỳ AC. Một bộ chỉnh lưu toàn sóng ba pha (three-phase full-wave) sẽ được gọi là bộ *6 xung* (6-pulse).

Quy ước kỹ thuật điện hiện đại còn mô tả chức năng của một mạch chỉnh lưu bằng cách ký hiệu ba trường (three-field): số *pha* (phases), số *chiều* (ways) và số *xung* (pulses). Một mạch chỉnh lưu nửa sóng (half-wave) một pha (single-phase) được gán ký hiệu hơi khó hiểu là 1Ph1W1P (1 pha, 1 chiều, 1 xung), nghĩa là điện áp nguồn AC là một pha (single-phase), dòng điện trên mỗi pha của đường dây nguồn AC chỉ chạy theo một hướng (chiều), và có một xung DC duy nhất được tạo ra trên mỗi 360<sup>o</sup> quay điện. Một mạch chỉnh lưu toàn sóng (full-wave), có điểm giữa (center-tap), một pha (single-phase) sẽ được ký hiệu là 1Ph1W2P trong hệ ký hiệu này: 1 pha, 1 chiều hay hướng dòng điện trong mỗi nửa cuộn dây, và 2 xung điện áp đầu ra mỗi chu kỳ. Một bộ chỉnh lưu cầu toàn sóng (full-wave) một pha (single-phase) sẽ được ký hiệu là 1Ph2W2P: giống thiết kế có điểm giữa (center-tap), chỉ khác là dòng điện có thể chạy *cả hai* chiều qua các đường dây AC thay vì chỉ một chiều. Mạch chỉnh lưu cầu ba pha (three-phase) đã trình bày trước đó sẽ được gọi là bộ chỉnh lưu 3Ph2W6P.

Có thể có được nhiều xung hơn gấp đôi số pha trong một mạch chỉnh lưu không? Câu trả lời là có: đặc biệt là trong các mạch nhiều pha. Nhờ sử dụng biến áp một cách sáng tạo, các bộ chỉnh lưu toàn sóng (full-wave) có thể được mắc song song sao cho tạo ra hơn sáu xung DC từ ba pha AC. Một độ lệch pha 30<sup>o</sup> xuất hiện từ sơ cấp tới thứ cấp của một biến áp ba pha (three-phase) khi các cấu hình cuộn dây không cùng loại. Nói cách khác, một biến áp nối Y-∆ hoặc ∆-Y sẽ có độ lệch pha 30<sup>o</sup> này, còn một biến áp nối Y-Y hoặc ∆-∆ thì không. Hiện tượng này có thể được khai thác bằng cách cho một biến áp nối Y-Y cấp cho một bộ chỉnh lưu cầu, và một biến áp khác nối Y-∆ cấp cho bộ chỉnh lưu cầu thứ hai, rồi mắc song song các đầu ra DC của cả hai bộ chỉnh lưu. (Hình 3.27) Vì dạng sóng điện áp gợn ở đầu ra của hai bộ chỉnh lưu lệch pha (phase-shifted) 30<sup>o</sup> so với nhau, sự chồng chập của chúng cho gợn nhỏ hơn đầu ra của từng bộ chỉnh lưu xét riêng: 12 xung trên mỗi 360<sup>o</sup> thay vì chỉ sáu:

![](images/p124_1.png)

Hình 3.27: Mạch chỉnh lưu nhiều pha: 3 pha 2 chiều 12 xung (3-phase 2-way 12-pulse) (3Ph2W12P)

- **ÔN TẬP:**
- *Chỉnh lưu* (rectification) là việc biến đổi dòng điện xoay chiều (AC) thành dòng điện một chiều (DC).
- Bộ chỉnh lưu *nửa sóng* (half-wave) là mạch chỉ cho một nửa chu kỳ (half-cycle) của dạng sóng điện áp AC đặt lên tải, tạo ra trên tải một cực tính không đổi chiều (non-alternating). DC thu được cấp cho tải “đập xung” đáng kể.
- Bộ chỉnh lưu *toàn sóng* (full-wave) là mạch biến đổi cả hai nửa chu kỳ (half-cycles) của dạng sóng điện áp AC thành một chuỗi liên tục các xung điện áp cùng cực tính. DC thu được cấp cho tải không “đập xung” nhiều như vậy.
- Dòng điện xoay chiều nhiều pha, khi được chỉnh lưu, cho dạng sóng DC “phẳng” hơn nhiều (điện áp *gợn* nhỏ hơn) so với AC một pha (single-phase) được chỉnh lưu.

## 3.5 Mạch tách đỉnh (Peak detector)

*Mạch tách đỉnh* (peak detector) là một diode và một tụ điện mắc nối tiếp, xuất ra một điện áp DC bằng giá trị đỉnh của tín hiệu AC đặt vào. Mạch được vẽ trong Hình 3.28 cùng với net list SPICE tương ứng. Một nguồn điện áp AC đặt vào mạch tách đỉnh sẽ nạp tụ điện tới đỉnh của đầu vào. Diode dẫn các “nửa chu kỳ” dương, nạp tụ điện tới đỉnh dạng sóng. Khi dạng sóng đầu vào giảm xuống dưới mức “đỉnh” DC lưu trên tụ điện, diode bị phân cực ngược, chặn dòng điện chạy từ tụ điện ngược về nguồn. Vì vậy, tụ điện giữ được giá trị đỉnh ngay cả khi dạng sóng giảm về không. Một cách nhìn khác về mạch tách đỉnh là nó giống một bộ chỉnh lưu nửa sóng (half-wave) có thêm tụ lọc ở đầu ra.

Cần vài chu kỳ để tụ điện nạp tới đỉnh như trong Hình 3.29 do điện trở nối tiếp (“hằng số thời gian” RC). Tại sao tụ điện không nạp tới hết 5 V?

![](images/p125_1.png)

```
*SPICE 03441.eps
C1 2 0 0.1u
R1 1 3 1.0k
V1 1 0 SIN(0 5 1k)
D1 3 2 diode
.model diode d
.tran 0.01m 50mm
.end
```

Hình 3.28: Mạch tách đỉnh: Diode dẫn trong các nửa chu kỳ dương, nạp tụ điện tới điện áp đỉnh (trừ đi sụt áp thuận của diode).

Nó sẽ nạp tới 5 V nếu có được một “diode lý tưởng”. Tuy nhiên, diode silicon có sụt áp thuận 0.7 V, bị trừ khỏi đỉnh 5 V của đầu vào.

![](images/p125_2.png)

Hình 3.29: Mạch tách đỉnh: Tụ điện nạp tới đỉnh trong vài chu kỳ.

Mạch trong Hình 3.28 có thể đại diện cho một nguồn cấp DC dựa trên bộ chỉnh lưu nửa sóng (half-wave). Điện trở sẽ là vài Ohm thay vì 1 kΩ, do cuộn thứ cấp biến áp thay cho nguồn điện áp và resistor. Một tụ “lọc” lớn hơn sẽ được dùng. Một nguồn cấp dựa trên nguồn 60 Hz với bộ lọc vài trăm µF có thể cấp tới 100 mA. Nguồn cấp nửa sóng (Half-wave) hiếm khi cấp nhiều hơn do khó lọc dạng nửa sóng (half-wave).

Mạch tách đỉnh có thể được kết hợp với các linh kiện khác để làm một radio tinh thể ( trang 435).

## 3.6 Mạch xén (Clipper circuits)

Mạch loại bỏ phần đỉnh của dạng sóng được gọi là *mạch xén* (clipper). Hình 3.30 vẽ một mạch xén âm. Sơ đồ mạch này được tạo bằng chương trình vẽ sơ đồ Xcircuit. Xcircuit đã tạo ra net list SPICE trong Hình 3.30, trừ cặp dòng thứ hai và cặp dòng áp chót, được chèn vào bằng trình soạn thảo văn bản.

![](images/p126_1.png)

```
*SPICE 03437.eps
*  A K ModelName
D1 0 2 diode
R1 2 1 1.0k
V1 1 0 SIN(0 5 1k)
.model diode d
.tran .05m 3m
.end
```

Hình 3.30: Mạch xén: xén đỉnh âm ở -0.7 V.

Trong nửa chu kỳ dương của đầu vào đỉnh 5 V, diode bị phân cực ngược. Diode không dẫn. Cứ như thể diode không có ở đó. Nửa chu kỳ dương không bị thay đổi ở đầu ra V(2) trong Hình 3.31. Vì các đỉnh dương ở đầu ra thực ra chồng khít lên sóng sin đầu vào V(1), đầu vào đã được dịch lên trên trong đồ thị cho rõ. Trong Nutmeg, mô-đun hiển thị của SPICE, lệnh “plot v(1)+1)” làm việc này.

![](images/p126_2.png)

Hình 3.31: V(1)+1 thực ra là V(1), một sóng sin 10 Vptp, được dịch đi 1 V cho dễ nhìn. Đầu ra V(2) bị diode D1 xén ở -0.7 V.

Trong nửa chu kỳ âm của sóng sin đầu vào trong Hình 3.31, diode được phân cực thuận, tức là đang dẫn. Nửa chu kỳ âm của sóng sin bị ngắn mạch. Với một diode lý tưởng, nửa chu kỳ âm của V(2) sẽ bị xén ở 0 V. Dạng sóng bị xén ở -0.7 V do sụt áp thuận của diode silicon. Model spice mặc định là 0.7 V trừ khi các tham số trong câu lệnh model chỉ định khác. Diode germanium hoặc Schottky xén ở điện áp thấp hơn.

Xem kỹ hơn đỉnh âm bị xén (Hình 3.31) sẽ thấy nó đi theo đầu vào trong một khoảng thời gian ngắn khi sóng sin đang tiến về -0.7 V. Tác động xén chỉ có hiệu lực sau khi sóng sin đầu vào vượt quá -0.7 V. Diode không dẫn trong toàn bộ nửa chu kỳ, nhưng dẫn trong phần lớn nửa chu kỳ đó.

Thêm một diode mắc song song ngược (anti-parallel) với diode có sẵn trong Hình 3.30 sẽ cho mạch xén đối xứng trong Hình 3.32.

![](images/p127_1.png)

```
*SPICE 03438.eps
D1 0 2 diode
D2 2 0 diode
R1 2 1 1.0k
V1 1 0 SIN(0 5 1k)
.model diode d
.tran 0.05m 3m
.end
```

Hình 3.32: Mạch xén đối xứng: Các diode mắc song song ngược (Anti-parallel) xén cả đỉnh dương lẫn đỉnh âm, để lại đầu ra ± 0.7 V.

Diode D1 xén đỉnh âm ở -0.7 V như trước. Diode bổ sung D2 dẫn trong các nửa chu kỳ dương của sóng sin khi nó vượt quá 0.7 V, tức sụt áp thuận của diode. Phần điện áp còn lại rơi trên resistor nối tiếp. Như vậy, cả hai đỉnh của sóng sin đầu vào đều bị xén trong Hình 3.33. Net list nằm trong Hình 3.32

Dạng tổng quát nhất của mạch xén diode được vẽ trong Hình 3.34. Với một diode lý tưởng, việc xén xảy ra ở mức điện áp xén, V1 và V2. Tuy nhiên, các nguồn điện áp đã được điều chỉnh để tính tới sụt áp thuận 0.7 V của các diode silicon thực. D1 xén ở 1.3V +0.7V=2.0V khi diode bắt đầu dẫn. D2 xén ở -2.3V -0.7V=-3.0V khi D2 dẫn.

Mạch xén trong Hình 3.34 không nhất thiết phải xén cả hai mức. Để xén ở một mức với một diode và một nguồn điện áp, hãy bỏ diode và nguồn kia đi.

Net list nằm trong Hình 3.34. Các dạng sóng trong Hình 3.35 cho thấy việc xén v(1) ở đầu ra v(2).

Cũng có một mạch xén dùng diode zener trong mục “Zener diode”. Một diode zener thay cho cả diode lẫn nguồn điện áp DC.

Một ứng dụng thực tế của mạch xén là ngăn tín hiệu tiếng nói đã khuếch đại làm quá tải một máy phát vô tuyến như trong Hình 3.36. Làm quá tải máy phát sẽ tạo ra các tín hiệu vô tuyến giả, gây nhiễu cho các đài khác. Mạch xén là một biện pháp bảo vệ.

Có thể biến sóng sin thành dạng gần vuông bằng cách đưa quá mức vào một mạch xén. Một ứng dụng khác của mạch xén là bảo vệ các đầu vào lộ ra ngoài của mạch tích hợp. Đầu vào của IC được nối vào một cặp diode như tại node “2” trong Hình 3.34. Các nguồn điện áp được thay bằng các đường nguồn cấp (power supply rails) của IC. Ví dụ, IC CMOS dùng 0V và +5 V. Bộ khuếch đại analog có thể dùng ±12V cho các nguồn V1 và V2.

![](images/p128_1.png)

Hình 3.33: Diode D1 xén ở -0.7 V khi nó dẫn trong các đỉnh âm. D2 dẫn trong các đỉnh dương, xén ở 0.7V.

![](images/p128_2.png)

```
*SPICE 03439.eps
V1 3 0 1.3
V2 4 0 -2.3
D1 2 3 diode
D2 4 2 diode
R1 2 1 1.0k
V3 1 0 SIN(0 5 1k)
.model diode d
.tran 0.05m 3m
.end
```

Hình 3.34: D1 xén sóng sin đầu vào ở 2V. D2 xén ở -3V.

![](images/p129_1.png)

Hình 3.35: D1 xén sóng sin ở 2V. D2 xén ở -3V.

![](images/p129_2.png)

Hình 3.36: Mạch xén ngăn các đỉnh tiếng nói làm quá tải máy phát vô tuyến.

- **ÔN TẬP**
- Một resistor và một diode được cấp bởi một nguồn điện áp AC sẽ xén tín hiệu quan sát được trên diode.
- Một cặp diode Si mắc song song ngược (anti-parallel) xén đối xứng ở ±0.7V
- Đầu nối đất của (các) diode xén có thể được tháo ra và nối tới một điện áp DC để xén ở một mức tuỳ ý.
- Mạch xén có thể dùng làm biện pháp bảo vệ, ngăn tín hiệu vượt quá các giới hạn xén.

## 3.7 Mạch ghim (Clamper circuits)

Các mạch trong Hình 3.37 được gọi là *mạch ghim* (clamper) hay *mạch khôi phục DC* (DC restorer). Netlist tương ứng nằm trong Hình 3.38. Các mạch này ghim một đỉnh của dạng sóng vào một mức DC cụ thể, khác với một tín hiệu ghép điện dung vốn dao động quanh mức DC trung bình của nó (thường là 0V). Nếu bỏ diode khỏi mạch ghim, nó trở về một tụ ghép đơn giản – không ghim.

Điện áp ghim là bao nhiêu? Và, đỉnh nào bị ghim? Trong Hình 3.37 (a), điện áp ghim là 0 V nếu bỏ qua sụt áp diode, (chính xác hơn là 0.7 V khi tính sụt áp diode Si). Trong Hình 3.38, đỉnh dương của V(1) bị ghim vào mức ghim 0 V (0.7 V). Tại sao vậy? Ở nửa chu kỳ dương đầu tiên, diode dẫn, nạp đầu trái của tụ điện tới +5 V (4.3 V). Đầu phải là -5 V (-4.3 V) tại V(1,4). Lưu ý cực tính được đánh dấu trên tụ điện trong Hình 3.37 (a). Đầu phải của tụ điện là -5 V DC (-4.3 V) so với đất. Nó cũng có một sóng sin AC đỉnh 5 V được ghép qua nó từ nguồn V(4) tới node 1. Tổng của hai thành phần là một sóng sin đỉnh 5 V nằm trên mức - 5 V DC (-4.3 V). Diode chỉ dẫn ở những lần dao động dương tiếp theo của nguồn V(4) nếu đỉnh V(4) vượt quá điện tích trên tụ điện. Điều này chỉ xảy ra nếu điện tích trên tụ điện bị xả bớt do một tải, không vẽ. Điện tích trên tụ điện bằng đỉnh dương của V(4) (trừ đi sụt áp diode 0.7). Thành phần AC nằm trên đầu âm, tức đầu phải, bị dịch xuống. Đỉnh dương của dạng sóng bị ghim vào 0 V (0.7 V) vì diode dẫn ở đỉnh dương.

![](images/p130_1.png)

Hình 3.37: Mạch ghim: (a) Đỉnh dương bị ghim vào 0 V. (b) Đỉnh âm bị ghim vào 0 V. (c) Đỉnh âm bị ghim vào 5 V.

![](images/p131_1.png)

```
*SPICE 03443.eps
V1 6 0 5
D1 6 3 diode
C1 4 3 1000p
D2 0 2 diode
C2 4 2 1000p
C3 4 1 1000p
D3 1 0 diode
V2 4 0 SIN(0 5 1k)
.model diode d
.tran 0.01m 5m
.end
```

Hình 3.38: Điện áp nguồn V(4) đỉnh 5 V dùng trong mọi mạch ghim. V(1) là đầu ra mạch ghim của Hình 3.37 (a). V(1,4) là điện áp DC trên tụ điện trong Hình (a). V(2) là đầu ra mạch ghim của Hình (b). V(3) là đầu ra mạch ghim của Hình (c).

Giả sử cực tính của diode được đảo lại như trong Hình 3.37 (b)? Diode dẫn ở đỉnh âm của nguồn V(4). Đỉnh âm bị ghim vào 0 V (-0.7 V). Xem V(2) trong Hình 3.38.

Dạng hiện thực tổng quát nhất của mạch ghim được vẽ trong Hình 3.37 (c), với diode được nối tới một điện áp tham chiếu DC. Tụ điện vẫn nạp trong đỉnh âm của nguồn. Lưu ý rằng cực tính của nguồn AC và điện áp tham chiếu DC là nối tiếp cùng chiều (series aiding). Vì vậy, tụ điện nạp tới tổng của hai điện áp, 10 V DC (9.3 V). Ghép sóng sin đỉnh 5 V qua tụ điện cho ra V(3) trong Hình 3.38, tức tổng của điện tích trên tụ điện và sóng sin. Đỉnh âm có vẻ bị ghim vào 5 V DC (4.3V), giá trị của điện áp tham chiếu ghim DC (trừ đi sụt áp diode).

Hãy mô tả dạng sóng nếu điện áp tham chiếu ghim DC được đổi từ 5 V thành 10 V. Dạng sóng bị ghim sẽ dịch lên. Đỉnh âm sẽ bị ghim vào 10 V (9.3). Giả sử biên độ của nguồn sóng sin được tăng từ 5 V lên 7 V? Mức ghim đỉnh âm sẽ giữ nguyên. Tuy vậy, biên độ của sóng sin đầu ra sẽ tăng.

Một ứng dụng của mạch ghim là làm “mạch khôi phục DC” trong mạch “video tổng hợp” (composite video) ở cả máy phát lẫn máy thu truyền hình. Mức “trắng” (white level) của tín hiệu video NTSC (chuẩn video Hoa Kỳ) tương ứng với power phát tối thiểu (12.5%). Mức “đen” (black level) của video tương ứng với một mức cao (75% power máy phát. Có một mức “đen hơn đen” tương ứng với 100% power phát, dành cho các tín hiệu đồng bộ. Tín hiệu NTSC chứa cả xung video lẫn xung đồng bộ. Vấn đề với video tổng hợp là mức DC trung bình của nó thay đổi theo cảnh, tối hay sáng. Bản thân video vốn phải thay đổi. Tuy nhiên, xung đồng bộ phải luôn đạt đỉnh ở 100%. Để ngăn các tín hiệu đồng bộ trôi theo các cảnh thay đổi, một “mạch khôi phục DC” ghim đỉnh của các xung đồng bộ vào một điện áp tương ứng với 100% mức điều chế máy phát. [2]

- ÔN TẬP:
- Một tín hiệu ghép điện dung dao động quanh mức DC trung bình của nó (0 V).
- Tín hiệu ra khỏi mạch ghim có vẻ có một đỉnh bị ghim vào một điện áp DC. Ví dụ: Đỉnh âm bị ghim vào 0 VDC, dạng sóng có vẻ bị dịch lên trên. Cực tính của diode quyết định đỉnh nào bị ghim.
- Một ứng dụng của mạch ghim, hay mạch khôi phục DC, là ghim các xung đồng bộ của video tổng hợp vào một điện áp tương ứng với 100% power máy phát.

## 3.8 Mạch nhân điện áp (Voltage multipliers)

*Mạch nhân điện áp* (voltage multiplier) là một mạch chỉnh lưu chuyên dụng tạo ra đầu ra về lý thuyết bằng một số nguyên lần đỉnh AC đầu vào, ví dụ 2, 3 hoặc 4 lần đỉnh AC đầu vào. Như vậy, có thể có 200 VDC từ một nguồn AC 100 V<sub>peak</sub> bằng mạch nhân đôi, 400 VDC bằng mạch nhân bốn. Bất kỳ tải nào trong một mạch thực tế cũng sẽ làm giảm các điện áp này.

Một ứng dụng của mạch nhân đôi điện áp là một nguồn cấp DC có thể dùng nguồn 240 VAC hoặc 120 VAC. Nguồn cấp dùng một cầu toàn sóng (full-wave) được chọn bằng công tắc để tạo ra khoảng 300 VDC từ nguồn 240 VAC. Vị trí 120 V của công tắc nối lại cầu thành mạch nhân đôi, tạo ra khoảng 300 VDC từ 120 VAC. Trong cả hai trường hợp, đều tạo ra 300 VDC. Đây là đầu vào của một bộ ổn áp chuyển mạch tạo ra các điện áp thấp hơn để cấp nguồn cho, chẳng hạn, một máy tính cá nhân.

Mạch nhân đôi điện áp nửa sóng (half-wave) trong Hình 3.39 (a) gồm hai mạch: một mạch ghim ở (b) và một mạch tách đỉnh (bộ chỉnh lưu nửa sóng, half-wave) như trong Hình 3.28, được vẽ ở dạng sửa đổi trong Hình 3.39 (c). C2 đã được thêm vào một mạch tách đỉnh (bộ chỉnh lưu nửa sóng, half-wave).

![](images/p132_1.png)

Hình 3.39: Mạch nhân đôi điện áp nửa sóng (Half-wave) (a) gồm (b) một mạch ghim và (c) một bộ chỉnh lưu nửa sóng (half-wave).

Xét Hình 3.39 (b), C2 nạp tới 5 V (4.3 V khi tính sụt áp diode) trong nửa chu kỳ âm của đầu vào AC. Đầu phải được nối đất qua D2 đang dẫn. Đầu trái được nạp ở đỉnh âm của đầu vào AC. Đây là hoạt động của mạch ghim.

Trong nửa chu kỳ dương, bộ chỉnh lưu nửa sóng (half-wave) bắt đầu hoạt động như ở Hình 3.39 (c). Diode D2 ra khỏi mạch vì nó bị phân cực ngược. Giờ C2 nối tiếp với nguồn điện áp. Lưu ý cực tính của máy phát và C2, nối tiếp cùng chiều. Vì vậy, bộ chỉnh lưu D1 thấy tổng cộng 10 V ở đỉnh sóng sin, 5 V từ máy phát và 5 V từ C2. D1 dẫn dạng sóng v(1) (Hình 3.40), nạp C1 tới đỉnh của sóng sin nằm trên mức 5 V DC (Hình 3.40 v(2)). Dạng sóng v(2) là đầu ra của mạch nhân đôi, ổn định ở 10 V (8.6 V khi tính sụt áp diode) sau vài chu kỳ sóng sin đầu vào.

![](images/p133_1.png)

```
*SPICE 03255.eps
C1 2 0 1000p
D1 1 2 diode
C2 4 1 1000p
D2 0 1 diode
V1 4 0 SIN(0 5 1k)
.model diode d
.tran 0.01m 5m
.end
```

Hình 3.40: Mạch nhân đôi điện áp: v(4) là đầu vào. v(1) là tầng ghim. v(2) là tầng chỉnh lưu nửa sóng (half-wave), cũng là đầu ra của mạch nhân đôi.

*Mạch nhân đôi điện áp toàn sóng* (full-wave voltage doubler) gồm một cặp bộ chỉnh lưu nửa sóng (half-wave) xếp chồng nối tiếp. (Hình 3.41) Netlist tương ứng nằm trong Hình 3.41. Bộ chỉnh lưu phía dưới nạp C1 trong nửa chu kỳ âm của đầu vào. Bộ chỉnh lưu phía trên nạp C2 trong nửa chu kỳ dương. Mỗi tụ điện nạp điện tích 5 V (4.3 V khi tính sụt áp diode). Đầu ra tại node 5 là tổng nối tiếp C1 + C2, tức 10 V (8.6 V khi tính sụt áp diode).

![](images/p133_2.png)

```
*SPICE 03273.eps
*R1 3 0 100k
*R2 5 3 100k
D1 0 2 diode
D2 2 5 diode
C1 3 0 1000p
C2 5 3 1000p
V1 2 3 SIN(0 5 1k)
.model diode d
.tran 0.01m 5m
.end
```

Hình 3.41: Mạch nhân đôi điện áp toàn sóng (Full-wave) gồm hai bộ chỉnh lưu nửa sóng (half-wave) hoạt động ở các cực tính luân phiên.

Lưu ý rằng đầu ra v(5) trong Hình 3.42 đạt giá trị đầy đủ trong vòng một chu kỳ dao động của đầu vào v(2).

![](images/p134_1.png)

Hình 3.42: Mạch nhân đôi điện áp toàn sóng (Full-wave): v(2) là đầu vào, v(3) là điện áp tại điểm giữa, v(5) là điện áp tại đầu ra

Hình 3.43 minh hoạ cách suy ra mạch nhân đôi toàn sóng (full-wave) từ một cặp bộ chỉnh lưu nửa sóng (half-wave) ngược cực tính (a). Bộ chỉnh lưu âm của cặp được vẽ lại cho rõ (b). Cả hai được kết hợp ở (c), dùng chung một đất. Ở (d), bộ chỉnh lưu âm được nối lại (re-wired) để dùng chung một nguồn điện áp với bộ chỉnh lưu dương. Điều này cho ra một nguồn cấp ±5 V (4.3 V khi tính sụt áp diode); tuy vậy, đo được 10 V giữa hai đầu ra. Điểm tham chiếu đất được dời đi để có +10 V so với đất.

![](images/p134_2.png)

Hình 3.43: Mạch nhân đôi toàn sóng (Full-wave): (a) Cặp mạch nhân đôi, (b) vẽ lại, (c) dùng chung đất, (d) dùng chung nguồn điện áp. (e) dời điểm đất.

*Mạch nhân ba điện áp* (voltage tripler) (Hình 3.44) được tạo từ sự kết hợp của một mạch nhân đôi và một bộ chỉnh lưu nửa sóng (C3, D3). Bộ chỉnh lưu nửa sóng (half-wave) tạo ra 5 V (4.3 V) tại node 3. Mạch nhân đôi cung cấp thêm 10 V (8.4 V) *(ghi chú: đúng là 8.6 V)* giữa node 2 và node 3, tổng cộng là 15 V (12.9 V) tại node đầu ra 2 so với đất. Netlist nằm trong Hình 3.45.

![](images/p135_1.png)

Hình 3.44: Mạch nhân ba điện áp gồm một mạch nhân đôi xếp chồng lên trên một bộ chỉnh lưu một tầng.

Lưu ý rằng V(3) trong Hình 3.45 tăng lên 5 V (4.3 V) ở nửa chu kỳ âm đầu tiên. Đầu vào v(4) bị dịch lên 5 V (4.3 V) do 5 V từ bộ chỉnh lưu nửa sóng (half-wave). Và thêm 5 V nữa tại v(1) do mạch ghim (C2, D2). D1 nạp C1 (dạng sóng v(2)) tới giá trị đỉnh của v(1).

![](images/p135_2.png)

```
*SPICE 03283.eps
C3 3 0 1000p
D3 0 4 diode
C1 2 3 1000p
D1 1 2 diode
C2 4 1 1000p
D2 3 1 diode
V1 4 3 SIN(0 5 1k)
.model diode d
.tran 0.01m 5m
.end
```

Hình 3.45: Mạch nhân ba điện áp: v(3) là bộ chỉnh lưu nửa sóng (half-wave), v(4) là đầu vào + 5 V, v(1) là mạch ghim, v(2) là đầu ra cuối cùng.

*Mạch nhân bốn điện áp* (voltage quadrupler) là sự kết hợp xếp chồng của hai mạch nhân đôi như trong Hình 3.46. Mỗi mạch nhân đôi cung cấp 10 V (8.6 V), tổng nối tiếp tại node 2 so với đất là 20 V (17.2 V). Netlist nằm trong Hình 3.47.

![](images/p136_1.png)

Hình 3.46: Mạch nhân bốn điện áp, gồm hai mạch nhân đôi xếp chồng nối tiếp, đầu ra tại node 2.

Các dạng sóng của mạch nhân bốn được vẽ trong Hình 3.47. Có hai đầu ra DC: v(3), đầu ra của mạch nhân đôi, và v(2), đầu ra của mạch nhân bốn. Một số điện áp trung gian tại các mạch ghim minh hoạ rằng sóng sin đầu vào (không vẽ), vốn dao động ¡plusminus)¿5 V *(ghi chú: đúng là ±5 V)*, lần lượt bị ghim ở các mức cao dần: tại v(5), v(4) và v(1). Nói cho chặt chẽ, v(4) không phải là đầu ra của mạch ghim. Nó chỉ là nguồn điện áp AC nối tiếp với v(3), đầu ra của mạch nhân đôi. Dù vậy, v(1) là một phiên bản bị ghim của v(4)

![](images/p136_2.png)

```
*SPICE 03441.eps
*SPICE 03286.eps
C22 4 5 1000p
C11 3 0 1000p
D11 0 5 diode
D22  5 3 diode
C1 2 3 1000p
D1  1 2 diode
C2 4 1 1000p
D2  3 1 diode
V1 4 3 SIN(0 5 1k)
.model diode d
.tran 0.01m 5m
.end
```

Hình 3.47: Mạch nhân bốn điện áp: Điện áp DC có tại v(3) và v(2). Các dạng sóng trung gian: Các mạch ghim: v(5), v(4), v(1).

Tới đây cần có vài lưu ý về mạch nhân điện áp. Các tham số mạch dùng trong các ví dụ (V= 5 V 1 kHz, C=1000 pf) không cung cấp được nhiều dòng điện, chỉ cỡ microampere. Hơn nữa, các resistor tải đã được lược bỏ. Việc mang tải làm giảm các điện áp so với các giá trị đã trình bày. Nếu các mạch được cấp bởi một nguồn cỡ kHz ở điện áp thấp, như trong các ví dụ, các tụ điện thường là 0.1 tới 1.0 µF để có dòng điện cỡ milliampere ở đầu ra. Nếu các mạch nhân được cấp từ 50/60 Hz, các tụ điện là vài trăm tới vài nghìn microfarad để cung cấp dòng điện đầu ra hàng trăm milliampere. Nếu được cấp từ điện áp lưới, hãy chú ý tới cực tính và định mức điện áp của các tụ điện.

Cuối cùng, mọi nguồn cấp được cấp trực tiếp từ lưới điện (không có biến áp) đều nguy hiểm cho người làm thí nghiệm và cho thiết bị đo chạy bằng điện lưới. Các nguồn cấp trực tiếp thương mại an toàn vì phần mạch nguy hiểm được đặt trong vỏ để bảo vệ người dùng. Khi lắp thử các mạch này trên breadboard với tụ điện hoá ở bất kỳ điện áp nào, tụ điện sẽ phát nổ nếu bị đảo cực tính. Các mạch như vậy nên được cấp điện sau một tấm chắn an toàn.

Một mạch nhân điện áp gồm các mạch nhân đôi nửa sóng (half-wave) ghép tầng với độ dài tuỳ ý được gọi là mạch nhân *Cockcroft-Walton* như trong Hình 3.48. Mạch nhân này được dùng khi cần điện áp cao ở dòng điện thấp. Ưu điểm so với một nguồn cấp thông thường là không cần một biến áp điện áp cao đắt tiền – ít nhất là không cao bằng đầu ra.

![](images/p137_1.png)

Hình 3.48: Mạch nhân điện áp Cockcroft-Walton x8; đầu ra tại v(8).

Cặp diode và tụ điện ở bên trái node 1 và node 2 trong Hình 3.48 tạo thành một mạch nhân đôi nửa sóng (half-wave). Xoay các diode 45<sup>o</sup> ngược chiều kim đồng hồ, và xoay tụ điện phía dưới 90<sup>o</sup> sẽ làm nó trông giống Hình 3.39 (a). Bốn khâu nhân đôi được ghép tầng về bên phải để có hệ số nhân lý thuyết x8. Node 1 có dạng sóng của mạch ghim (không vẽ), một sóng sin bị dịch lên 1x (5 V). Các node đánh số lẻ khác là các sóng sin bị ghim ở các điện áp cao dần. Node 2, đầu ra của mạch nhân đôi đầu tiên, là điện áp DC 2x, v(2) trong Hình 3.49. Các node đánh số chẵn kế tiếp nạp tới các điện áp cao dần: v(4), v(6), v(8)

Không tính sụt áp diode, mỗi mạch nhân đôi cho 2Vin, tức 10 V; tính hai lần sụt áp diode thì (10-1.4)=8.6 V là thực tế. Với tổng cộng 4 mạch nhân đôi, ta kỳ vọng 4·8.6=34.4 V trên 40 V. Xem Hình 3.49, v(2) khoảng đúng; tuy nhiên, v(8) <30 V thay vì 34.4 V như dự kiến. Điểm yếu của mạch nhân Cockcroft-Walton là mỗi tầng thêm vào cộng được ít hơn tầng trước. Vì vậy, có một giới hạn thực tế cho số tầng. Có thể khắc phục giới hạn này bằng một sửa đổi đối với mạch cơ bản. [3] Cũng lưu ý thang thời gian 40 msec so với 5 ms ở các mạch trước. Mạch này cần 40 msec để các điện áp tăng tới giá trị cuối. Netlist trong Hình 3.49 có lệnh “.tran 0.010m 50m” để kéo dài thời gian mô phỏng tới 50 msec; tuy vậy, chỉ 40 msec được vẽ.

Mạch nhân Cockcroft-Walton đóng vai trò một nguồn điện áp cao hiệu quả hơn cho các đèn nhân quang (photomultiplier tube) cần tới 2000 V. [3] Hơn nữa, đèn có nhiều *dynode*, tức các cực cần nối tới các node “đánh số chẵn” có điện áp thấp hơn. Chuỗi nối tiếp các điểm rút của mạch nhân thay thế cho mạch chia áp bằng điện trở sinh nhiệt trong các thiết kế trước đây.

![](images/p138_1.png)

```
D1 7 8 diode
C1 8 6 1000p
D2 6 7 diode
C2 5 7 1000p
D3 5 6 diode
C3 4 6 1000p
D4 4 5 diode
C4 3 5 1000p
D5 3 4 diode
C5 2 4 1000p
D6 2 3 diode
D7 1 2 diode
C6 1 3 1000p
C7 2 0 1000p
C8 99 1 1000p
D8 0 1 diode
V1 99 0 SIN(0 5
1k)
.model diode d
.tran 0.01m 50m
.end
```

Hình 3.49: Các dạng sóng của mạch Cockcroft-Walton (x8). Đầu ra là v(8).

Mạch nhân Cockcroft-Walton chạy bằng điện lưới AC cung cấp điện áp cao cho các “máy tạo ion” dùng để trung hoà điện tích tĩnh điện và cho máy lọc không khí.

- **ÔN TẬP:**
- Mạch nhân điện áp tạo ra một bội số DC (2,3,4, v.v.) của điện áp đỉnh AC đầu vào.
- Mạch nhân cơ bản nhất là mạch nhân đôi nửa sóng (half-wave).
- Mạch nhân đôi toàn sóng (full-wave) là mạch nhân đôi ưu việt hơn.
- Mạch nhân ba là một mạch nhân đôi nửa sóng (half-wave) cộng một tầng chỉnh lưu thông thường (mạch tách đỉnh).
- Mạch nhân bốn là một cặp mạch nhân đôi nửa sóng (half-wave)
- Một chuỗi dài các mạch nhân đôi nửa sóng (half-wave) được gọi là mạch nhân Cockcroft-Walton.

## 3.9 Mạch chuyển mạch cuộn cảm (Inductor commutating circuits)

Một ứng dụng phổ biến của diode là giảm thiểu “cú giật ngược” (kickback) do cảm ứng: các xung điện áp cao sinh ra khi dòng điện một chiều qua một cuộn cảm bị ngắt. Lấy ví dụ mạch đơn giản này trong Hình 3.50, không có bảo vệ chống cú giật ngược do cảm ứng.

![](images/p139_1.png)

Hình 3.50: Cú giật ngược do cảm ứng: (a) Công tắc mở. (b) Công tắc đóng, dòng electron chạy từ pin qua cuộn dây, cuộn dây có cực tính trùng với pin. Từ trường tích trữ năng lượng. (c) Công tắc mở, dòng điện vẫn chạy trong cuộn dây do từ trường đang suy sụp. Lưu ý sự đổi cực tính trên cuộn dây. (d) Điện áp cuộn dây theo thời gian.

Khi nút nhấn được tác động, dòng điện đi qua cuộn cảm, tạo ra một từ trường quanh nó. Khi thôi tác động (de-actuated), các tiếp điểm của nó mở ra, ngắt dòng điện qua cuộn cảm, và làm từ trường suy sụp nhanh chóng. Vì điện áp cảm ứng trong một cuộn dây tỷ lệ thuận với *tốc độ biến thiên* theo thời gian của từ thông (Định luật Faraday: e = NdΦ/dt), sự suy sụp nhanh của từ trường quanh cuộn dây này tạo ra một “xung nhọn” (spike) điện áp cao.

Nếu cuộn cảm đang xét là cuộn dây nam châm điện, như trong solenoid hoặc relay (được chế tạo để tạo ra một lực vật lý qua từ trường của nó khi được cấp điện), hiệu ứng “giật ngược” do cảm ứng hoàn toàn không có ích lợi gì. Thực ra, nó khá có hại cho công tắc, vì nó gây ra hồ quang quá mức tại các tiếp điểm, làm giảm đáng kể tuổi thọ của chúng. Trong các phương pháp thực tế để giảm thiểu xung quá độ điện áp cao sinh ra khi mở công tắc, không cách nào đơn giản bằng cái gọi là (so-called) *diode chuyển mạch* (commutating diode) trong Hình 3.51.

![](images/p140_1.png)

Hình 3.51: Cú giật ngược do cảm ứng có bảo vệ: (a) Công tắc mở. (b) Công tắc đóng, tích trữ năng lượng trong từ trường. (c) Công tắc mở, cú giật ngược do cảm ứng bị diode ngắn mạch.

Trong mạch này, diode được đặt song song với cuộn dây sao cho nó bị phân cực ngược (reverse-biased) khi điện áp DC được đặt lên cuộn dây qua công tắc. Vì vậy, khi cuộn dây được cấp điện, diode không dẫn dòng điện nào, như trong Hình 3.51 (b).

Tuy nhiên, khi công tắc mở, điện cảm của cuộn dây phản ứng với sự giảm dòng điện bằng cách cảm ứng ra một điện áp có cực tính ngược, nhằm duy trì dòng điện ở cùng độ lớn và cùng chiều. Sự đảo cực tính điện áp đột ngột này trên cuộn dây phân cực thuận (forward-biases) diode, và diode tạo ra một đường đi cho dòng điện của cuộn cảm, nhờ đó năng lượng tích trữ của nó được tiêu tán từ từ thay vì đột ngột, như trong Hình 3.51 (c).

Kết quả là điện áp cảm ứng trong cuộn dây do từ trường đang suy sụp gây ra khá thấp: chỉ bằng sụt áp thuận của diode, thay vì hàng trăm volt như trước. Vì vậy, trong thời gian xả này, các tiếp điểm công tắc chịu một điện áp bằng điện áp pin cộng khoảng 0.7 volt (nếu diode là silicon).

Trong cách nói của ngành điện tử, *chuyển mạch* (commutation) chỉ sự đảo cực tính điện áp hoặc đảo chiều dòng điện. Vì vậy, mục đích của *diode chuyển mạch* (commutating diode) là tác động mỗi khi điện áp đảo cực tính, ví dụ trên một cuộn cảm khi dòng điện qua nó bị ngắt. Một tên gọi ít trang trọng hơn cho diode chuyển mạch là *snubber* (mạch dập), vì nó “dập” hay “bóp nghẹt” cú giật ngược do cảm ứng.

Một nhược điểm đáng chú ý của phương pháp này là nó kéo dài thời gian xả của cuộn dây. Vì điện áp cảm ứng bị ghim ở một giá trị rất thấp, tốc độ biến thiên từ thông theo thời gian của nó tương đối chậm. Hãy nhớ rằng Định luật Faraday mô tả tốc độ biến thiên (rate-of-change) từ thông (dΦ/dt) là tỷ lệ với điện áp tức thời cảm ứng (*e* hoặc *v*). Nếu điện áp tức thời bị giới hạn ở một giá trị thấp, thì tốc độ biến thiên từ thông theo thời gian cũng sẽ bị giới hạn ở một giá trị thấp (chậm).

Nếu một cuộn dây nam châm điện được “dập” bằng diode chuyển mạch, từ trường sẽ tiêu tán với tốc độ tương đối chậm so với tình huống ban đầu (không có diode), nơi từ trường biến mất gần như tức thì khi nhả công tắc. Khoảng thời gian nói tới nhiều khả năng sẽ dưới một giây, nhưng sẽ chậm hơn một cách đo được so với khi không có diode chuyển mạch. Đây có thể là hệ quả không chấp nhận được nếu cuộn dây được dùng để tác động một relay điện cơ, vì relay sẽ có một “độ trễ thời gian” tự nhiên khi cuộn dây bị ngắt điện (de-energization), và một độ trễ không mong muốn dù chỉ là một phần giây cũng có thể tàn phá một số mạch.

Đáng tiếc là không thể vừa loại bỏ xung quá độ điện áp cao (high-voltage) của cú giật ngược do cảm ứng *vừa* duy trì việc khử từ (de-magnetization) nhanh của cuộn dây: Định luật Faraday sẽ không bị vi phạm. Tuy nhiên, nếu khử từ (de-magnetization) chậm là không chấp nhận được, có thể dung hoà giữa điện áp quá độ và thời gian bằng cách cho phép điện áp cuộn dây tăng tới một mức cao hơn (nhưng không cao như khi không có diode chuyển mạch). Sơ đồ trong Hình 3.52 cho thấy cách làm việc này.

![](images/p141_1.png)

Hình 3.52: (a) Diode chuyển mạch với resistor nối tiếp. (b) Dạng sóng điện áp. (c) Mức khi không có diode. (d) Mức khi có diode, không có resistor. (e) Mức dung hoà khi có diode và resistor.

Một resistor đặt nối tiếp với diode chuyển mạch cho phép điện áp cảm ứng của cuộn dây tăng tới một mức lớn hơn sụt áp thuận của diode, nhờ đó đẩy nhanh quá trình khử từ (de-magnetization). Dĩ nhiên, điều này sẽ đặt các tiếp điểm công tắc vào áp lực lớn hơn, nên resistor phải được chọn giá trị sao cho giới hạn điện áp quá độ đó ở một mức tối đa chấp nhận được.

## 3.10 Mạch chuyển mạch dùng diode

Diode có thể thực hiện các thao tác chuyển mạch và logic số. Phân cực thuận và phân cực ngược lần lượt chuyển diode giữa trạng thái trở kháng thấp và trở kháng cao. Vì vậy, nó đóng vai trò một công tắc.

### 3.10.1 Logic

Diode có thể thực hiện các hàm logic số: AND và OR. Logic diode từng được dùng trong các máy tính số thời kỳ đầu. Ngày nay nó chỉ được ứng dụng hạn chế. Đôi khi việc tạo một cổng logic đơn lẻ từ vài diode lại tiện lợi.

![](images/p141_2.png)

Hình 3.53: Cổng AND dùng diode

Hình 3.53 vẽ một cổng AND. Cổng logic có các đầu vào và một đầu ra (Y) là hàm của các đầu vào. Các đầu vào của cổng ở mức cao (logic 1), chẳng hạn 10 V, hoặc mức thấp, 0 V (logic 0). Trong hình, các mức logic được tạo ra bằng công tắc. Nếu công tắc gạt lên, đầu vào thực chất ở mức cao (1). Nếu công tắc gạt xuống, nó nối cathode của một diode xuống đất, tức mức thấp (0). Đầu ra phụ thuộc vào tổ hợp các đầu vào tại A và B. Theo thông lệ, các đầu vào và đầu ra được ghi trong một “bảng chân trị” (truth table) ở (c) để mô tả logic của một cổng. Ở (a), mọi đầu vào đều ở mức cao (1). Điều này được ghi ở dòng cuối của bảng chân trị ở (c). Đầu ra Y ở mức cao (1) do V<sup>+</sup> ở đầu trên của resistor. Nó không bị ảnh hưởng bởi các công tắc đang mở. Ở (b), công tắc A kéo cathode của diode nối với nó xuống thấp, kéo đầu ra Y xuống thấp (0.7 V). Điều này được ghi ở dòng thứ ba của bảng chân trị. Dòng thứ hai của bảng chân trị mô tả đầu ra khi các công tắc ở vị trí ngược với (b). Công tắc B kéo diode và đầu ra xuống thấp. Dòng đầu tiên của bảng chân trị ghi Output=0 khi cả hai đầu vào ở mức thấp (0). Bảng chân trị mô tả một hàm logic AND. Tóm lại: cả hai đầu vào A và B ở mức cao cho đầu ra mức cao (1).

Hình 3.54 vẽ một cổng OR hai đầu vào gồm một cặp diode. Nếu cả hai đầu vào ở mức logic thấp như ở (a), được mô phỏng bằng việc cả hai công tắc gạt “xuống”, đầu ra Y bị resistor kéo xuống thấp. Mức logic không này được ghi ở dòng đầu tiên của bảng chân trị ở (c). Nếu một trong các đầu vào ở mức cao như ở (b), hoặc đầu vào kia ở mức cao, hoặc cả hai đầu vào ở mức cao, (các) diode dẫn, kéo đầu ra Y lên cao. Các kết quả này được ghi ở các dòng thứ hai tới thứ tư của bảng chân trị. Tóm lại: bất kỳ đầu vào nào ở mức “cao” cũng cho đầu ra mức cao tại Y.

![](images/p142_1.png)

Hình 3.54: Cổng OR: (a) Dòng đầu tiên, bảng chân trị (truth table, TT). (b) Dòng thứ ba TT. (d) OR logic giữa nguồn điện lưới và pin dự phòng (back-up).

Một pin dự phòng có thể được nối theo kiểu OR (OR-wired) với một nguồn cấp DC chạy bằng điện lưới như trong Hình 3.54 (d) để cấp nguồn cho tải, kể cả khi mất điện. Khi có điện AC, nguồn lưới cấp cho tải, giả sử điện áp của nó cao hơn pin. Khi mất điện, điện áp nguồn lưới giảm về 0 V; pin cấp nguồn cho tải. Các diode phải được mắc nối tiếp với các nguồn để ngăn nguồn lưới hỏng làm cạn pin, và để ngăn nó sạc quá mức cho pin khi có điện lưới. Máy tính PC của bạn có giữ được thiết lập BIOS khi tắt nguồn không? Đầu VCR (đầu ghi băng video) của bạn có giữ được thiết lập đồng hồ sau khi mất điện không? (PC có, VCR cũ không, VCR mới có.)

### 3.10.2 Công tắc analog

Diode có thể chuyển mạch tín hiệu analog. Diode phân cực ngược trông như một mạch hở. Diode phân cực thuận là một vật dẫn điện trở thấp. Vấn đề duy nhất là cách ly tín hiệu AC đang được chuyển mạch khỏi tín hiệu điều khiển DC. Mạch trong Hình 3.55 là một mạch cộng hưởng song song: cuộn cảm điều hưởng cộng hưởng mắc song song với một (hoặc nhiều) tụ cộng hưởng được chuyển mạch. Mạch cộng hưởng LC song song này có thể là bộ lọc chọn trước (preselector) cho một máy thu vô tuyến. Nó có thể là mạch quyết định tần số của một bộ dao động (không vẽ). Các đường điều khiển số có thể được điều khiển bởi một giao diện vi xử lý.

![](images/p143_1.png)

Hình 3.55: Công tắc diode: Một tín hiệu điều khiển số (mức thấp) chọn một tụ cộng hưởng bằng cách phân cực thuận diode chuyển mạch.

Tụ chặn DC giá trị lớn nối cuộn cảm điều hưởng cộng hưởng xuống đất đối với AC trong khi chặn DC. Nó có điện kháng thấp so với các điện kháng LC song song. Điều này ngăn điện áp DC ở anode bị cuộn cảm điều hưởng cộng hưởng nối tắt xuống đất. Một tụ cộng hưởng được chuyển mạch được chọn bằng cách kéo đường điều khiển số tương ứng xuống thấp. Việc này phân cực thuận diode chuyển mạch. Đường dòng điện DC đi từ +5 V qua một cuộn chặn RF (RF choke, RFC), một diode chuyển mạch, và một RFC xuống đất qua đường điều khiển số. Mục đích của RFC ở +5 V là giữ AC ra khỏi nguồn cấp +5 V. RFC nối tiếp với đường điều khiển số là để giữ AC ra khỏi đường điều khiển bên ngoài. Tụ tách ghép (decoupling) nối tắt phần AC nhỏ rò qua RFC xuống đất, đi vòng qua đường điều khiển số bên ngoài.

Khi cả ba đường điều khiển số ở mức cao (≥+5 V), không tụ cộng hưởng nào được chọn do các diode bị phân cực ngược. Kéo một hoặc nhiều đường xuống thấp sẽ lần lượt chọn một hoặc nhiều tụ cộng hưởng tương ứng. Càng nhiều tụ được chuyển mạch song song với cuộn cảm điều hưởng cộng hưởng, tần số cộng hưởng càng giảm.

Điện dung của diode phân cực ngược có thể đáng kể đối với các mạch tần số rất cao hoặc tần số siêu cao. Có thể dùng diode PIN làm công tắc để có điện dung thấp hơn.

## 3.11 Diode zener

Nếu ta mắc một diode và một resistor nối tiếp với một nguồn điện áp DC sao cho diode được phân cực thuận (forward-biased), sụt áp trên diode sẽ giữ khá ổn định trong một dải điện áp nguồn cấp rộng như trong Hình 3.56 (a).

Theo “phương trình diode” (trang 101), dòng điện qua một tiếp giáp PN phân cực thuận (forward-biased) tỷ lệ với *e* mũ sụt áp thuận. Vì đây là một hàm mũ, dòng điện tăng khá nhanh khi sụt áp tăng vừa phải. Một cách khác để xem xét điều này là nói rằng điện áp rơi trên một diode phân cực thuận (forward-biased) thay đổi rất ít khi dòng điện diode biến động lớn. Trong mạch ở Hình 3.56 (a), dòng điện diode bị giới hạn bởi điện áp nguồn cấp, resistor nối tiếp và sụt áp của diode, mà như ta biết không khác 0.7 volt là mấy. Nếu điện áp nguồn cấp tăng lên, sụt áp trên resistor sẽ tăng gần như cùng lượng đó, còn sụt áp trên diode chỉ tăng một chút. Ngược lại, điện áp nguồn cấp giảm sẽ làm sụt áp trên resistor giảm gần như bằng lượng đó, còn sụt áp trên diode chỉ giảm một chút. Nói gọn lại, ta có thể tóm tắt hành vi này bằng cách nói rằng diode đang *ổn định* (regulating) sụt áp ở khoảng 0.7 volt.

Ổn định điện áp là một tính chất hữu ích của diode cần khai thác. Giả sử ta đang lắp một mạch nào đó không chịu được biến động điện áp nguồn cấp, nhưng lại cần được cấp nguồn bằng pin hoá học, mà điện áp của pin thay đổi trong suốt tuổi thọ của nó. Ta có thể lắp một mạch như hình và nối mạch cần điện áp ổn định lên hai đầu diode, nơi nó sẽ nhận được 0.7 volt không đổi.

Cách này chắc chắn có tác dụng, nhưng hầu hết các mạch thực tế thuộc bất kỳ loại nào cũng cần điện áp nguồn cấp lớn hơn 0.7 volt để hoạt động đúng. Một cách để tăng điểm ổn định điện áp là mắc nhiều diode nối tiếp, để các sụt áp thuận 0.7 volt của từng diode cộng lại thành một tổng lớn hơn. Ví dụ, nếu ta có mười diode nối tiếp, điện áp ổn định sẽ là mười lần 0.7, tức 7 volt như trong Hình 3.56 (b).

![](images/p144_1.png)

Hình 3.56: Điện áp chuẩn dùng Si phân cực thuận: (a) một diode, 0.7V, (b) 10 diode (10-diodes) nối tiếp 7.0V.

Chừng nào điện áp pin không bao giờ tụt xuống dưới 7 volt, sẽ luôn có khoảng 7 volt rơi trên “chồng” mười diode (ten-diode).

Nếu cần điện áp ổn định lớn hơn, ta có thể hoặc dùng thêm diode nối tiếp (một lựa chọn kém thanh nhã, theo ý tôi), hoặc thử một cách tiếp cận khác hẳn về cơ bản. Ta biết rằng điện áp thuận của diode là một con số khá ổn định trong một dải điều kiện rộng, nhưng *điện áp đánh thủng ngược* (reverse breakdown voltage) cũng vậy, và điện áp đánh thủng thường lớn hơn điện áp thuận rất, rất nhiều. Nếu ta đảo cực tính của diode trong mạch ổn áp một diode (single-diode) và tăng điện áp nguồn cấp tới mức diode bị “đánh thủng” (không còn chịu được điện áp phân cực ngược (reverse-bias) đặt lên nó), diode sẽ ổn định điện áp tương tự tại điểm đánh thủng đó, không cho nó tăng thêm, như trong Hình 3.57 (a).

Đáng tiếc là khi các diode chỉnh lưu bình thường bị “đánh thủng”, chúng thường bị phá huỷ. Tuy nhiên, có thể chế tạo một loại diode đặc biệt chịu được đánh thủng mà không hỏng hoàn toàn. Loại diode này được gọi là *diode zener*, và ký hiệu của nó trông như Hình 3.57 (b).

Khi được phân cực thuận (forward-biased), diode zener hoạt động gần giống diode chỉnh lưu tiêu chuẩn: chúng có sụt áp thuận tuân theo “phương trình diode” và khoảng 0.7 volt.

![](images/p145_1.png)

Hình 3.57: (a) Diode Si tín hiệu nhỏ (small-signal) phân cực ngược bị đánh thủng ở khoảng 100V. (b) Ký hiệu diode Zener.

Ở chế độ phân cực ngược (reverse-bias), chúng không dẫn điện cho tới khi điện áp đặt vào đạt hoặc vượt quá cái gọi là (so-called) *điện áp zener* (zener voltage); tại điểm đó diode có thể dẫn dòng điện đáng kể, và khi làm vậy sẽ cố giới hạn điện áp rơi trên nó ở mức điện áp zener đó. Chừng nào power tiêu tán do dòng điện ngược này không vượt quá giới hạn nhiệt của diode, diode sẽ không bị hư hại.

Diode zener được chế tạo với điện áp zener trải từ vài volt tới hàng trăm volt. Điện áp zener này thay đổi chút ít theo nhiệt độ, và giống giá trị của resistor than tổng hợp (carbon-composition) thông dụng, có thể sai lệch từ 5 phần trăm tới 10 phần trăm so với đặc tả của nhà sản xuất. Tuy nhiên, độ ổn định và độ chính xác này nhìn chung đủ tốt để diode zener được dùng làm linh kiện ổn áp trong mạch nguồn cấp thông dụng ở Hình 3.58.

![](images/p145_2.png)

Hình 3.58: Mạch ổn áp dùng diode zener, Điện áp zener = 12.6V).

Hãy lưu ý chiều của diode zener trong mạch trên: diode bị *phân cực ngược* (reverse-biased), và là cố ý như vậy. Nếu ta đặt diode theo cách “bình thường”, để được phân cực thuận (forward-biased), nó sẽ chỉ có sụt áp 0.7 volt, giống hệt một diode chỉnh lưu thông thường. Nếu muốn khai thác tính chất đánh thủng ngược của diode này, ta phải cho nó hoạt động ở chế độ phân cực ngược (reverse-bias). Chừng nào điện áp nguồn cấp còn trên điện áp zener (12.6 volt, trong ví dụ này), điện áp rơi trên diode zener sẽ giữ ở khoảng 12.6 volt.

Như mọi linh kiện semiconductor, diode zener nhạy với nhiệt độ. Nhiệt độ quá cao sẽ phá huỷ diode zener, và vì nó vừa có điện áp rơi vừa dẫn dòng điện, nó tự sinh nhiệt theo Định luật Joule (P=IE). Vì vậy, phải cẩn thận thiết kế mạch ổn áp sao cho không vượt quá định mức tiêu tán power của diode. Điều thú vị là khi diode zener hỏng do tiêu tán power quá mức, chúng thường hỏng ở trạng thái *ngắn mạch* thay vì hở mạch. Một diode hỏng theo cách này dễ phát hiện: nó có điện áp rơi gần bằng không khi phân cực theo cả hai chiều, như một đoạn dây dẫn.

Hãy khảo sát một mạch ổn áp diode zener bằng toán học, xác định mọi điện áp, dòng điện và power tiêu tán. Với cùng dạng mạch đã trình bày trước đó, ta sẽ tính toán với giả thiết điện áp zener là 12.6 volt, điện áp nguồn cấp là 45 volt, và resistor nối tiếp có giá trị 1000 Ω (ta sẽ coi điện áp zener là *chính xác* 12.6 volt để khỏi phải ghi mọi con số là “xấp xỉ” trong Hình 3.59 (a)

Nếu điện áp của diode zener là 12.6 volt và điện áp nguồn cấp là 45 volt, sẽ có 32.4 volt rơi trên resistor (45 volt - 12.6 volt = 32.4 volt). 32.4 volt rơi trên 1000 Ω cho dòng điện 32.4 mA trong mạch. (Hình 3.59 (b))

![](images/p146_1.png)

Hình 3.59: (a) Mạch ổn áp Zener với resistor 1000 Ω. (b) Tính các sụt áp và dòng điện.

Power được tính bằng cách nhân dòng điện với điện áp (P=IE), nên ta có thể tính power tiêu tán cho cả resistor lẫn diode zener khá dễ dàng:

![](images/p146_2.png)

Một diode zener có định mức power 0.5 watt là đủ, cũng như một resistor có định mức tiêu tán 1.5 hoặc 2 watt.

Nếu tiêu tán power quá mức là có hại, vậy sao không thiết kế mạch với mức tiêu tán nhỏ nhất có thể? Sao không chọn resistor có giá trị điện trở rất cao, nhờ đó hạn chế mạnh dòng điện và giữ các con số tiêu tán power rất thấp? Lấy ví dụ mạch này, với resistor 100 kΩ thay vì resistor 1 kΩ. Lưu ý rằng cả điện áp nguồn cấp lẫn điện áp zener của diode trong Hình 3.60 đều giống ví dụ trước:

Với chỉ 1/100 dòng điện so với trước (324 µA thay vì 32.4 mA), cả hai con số tiêu tán power đều phải nhỏ hơn 100 lần:

![](images/p147_1.png)

Hình 3.60: Mạch ổn áp Zener với resistor 100 kΩ.

![](images/p147_2.png)

Có vẻ lý tưởng, phải không? Tiêu tán power ít hơn nghĩa là nhiệt độ làm việc thấp hơn cho cả diode lẫn resistor, và cũng ít năng lượng bị lãng phí hơn trong hệ thống, đúng không? Giá trị điện trở cao hơn *có* làm giảm mức tiêu tán power trong mạch, nhưng đáng tiếc nó lại gây ra một vấn đề khác. Hãy nhớ rằng mục đích của một mạch ổn áp là cung cấp điện áp ổn định *cho một mạch khác*. Nói cách khác, rốt cuộc ta sẽ cấp nguồn 12.6 volt cho một thứ gì đó, và thứ đó sẽ có dòng điện tiêu thụ riêng của nó. Hãy xét mạch ổn áp đầu tiên của ta, lần này có một tải 500 Ω mắc song song với diode zener như trong Hình 3.61.

![](images/p147_3.png)

Hình 3.61: Mạch ổn áp Zener với resistor nối tiếp 1000 Ω và tải 500 Ω.

Nếu duy trì được 12.6 volt trên tải 500 Ω, tải sẽ tiêu thụ dòng điện 25.2 mA. Để resistor “giảm áp” (dropping) 1 kΩ nối tiếp có sụt áp 32.4 volt (giảm điện áp nguồn cấp 45 volt xuống 12.6 trên zener), nó vẫn phải dẫn dòng điện 32.4 mA. Như vậy còn lại 7.2 mA dòng điện qua diode zener.

Giờ hãy xét mạch ổn áp “tiết kiệm power” (power-saving) của ta với resistor giảm áp 100 kΩ, cấp power cho cùng tải 500 Ω. Điều nó phải làm là duy trì 12.6 volt trên tải, giống như mạch trước. Tuy nhiên, như ta sẽ thấy, nó *không thể* làm được việc này. (Hình 3.62)

![](images/p148_1.png)

Hình 3.62: Mạch không ổn áp (non-regulator) Zener với resistor nối tiếp 100 KΩ và tải 500 Ω.¿ *(ghi chú: ký tự ¿ ở cuối là lỗi in, đúng là không có)*

Với resistor giảm áp giá trị lớn hơn, sẽ chỉ có khoảng 224 mV điện áp trên tải 500 Ω, thấp hơn nhiều so với giá trị kỳ vọng 12.6 volt! Tại sao vậy? Nếu thực sự có 12.6 volt trên tải, nó sẽ tiêu thụ dòng điện 25.2 mA, như trước. Dòng điện tải này sẽ phải đi qua resistor giảm áp nối tiếp như trước, nhưng với một resistor giảm áp mới (lớn hơn nhiều!), điện áp rơi trên resistor đó khi có 25.2 mA đi qua sẽ là 2,520 volt! Vì rõ ràng pin không cấp được nhiều điện áp như vậy, điều này không thể xảy ra.

Tình huống dễ hiểu hơn nếu ta tạm thời bỏ diode zener khỏi mạch và phân tích riêng hành vi của hai resistor như trong Hình 3.63.

![](images/p148_2.png)

Hình 3.63: Mạch không ổn áp (Non-regulator) khi bỏ Zener ra.

Cả resistor giảm áp 100 kΩ lẫn điện trở tải 500 Ω đều nối tiếp với nhau, cho tổng điện trở mạch là 100.5 kΩ. Với tổng điện áp 45 volt và tổng điện trở 100.5 kΩ, Định luật Ohm (I=E/R) cho biết dòng điện sẽ là 447.76 µA. Tính sụt áp trên cả hai resistor (E=IR), ta được lần lượt 44.776 volt và 224 mV. Nếu lắp lại (re-install) diode zener lúc này, nó cũng sẽ “thấy” 224 mV trên nó, vì nó mắc song song với điện trở tải. Mức này thấp hơn nhiều so với điện áp đánh thủng zener của diode, nên nó sẽ không bị “đánh thủng” và không dẫn dòng điện. Thực ra, ở điện áp thấp như vậy, diode sẽ không dẫn ngay cả khi được phân cực thuận (forward-biased)! Vì vậy, diode ngừng ổn định điện áp. Phải có ít nhất 12.6 volt rơi trên nó thì mới “kích hoạt” được nó.

Kỹ thuật phân tích bằng cách bỏ diode zener khỏi mạch và xem có đủ điện áp để làm nó dẫn hay không là một kỹ thuật đúng đắn. Chỉ vì một diode zener được nối trong mạch không có nghĩa là toàn bộ điện áp zener sẽ luôn rơi trên nó! Hãy nhớ rằng diode zener hoạt động bằng cách *giới hạn* điện áp ở một mức tối đa nào đó; chúng không thể *bù* cho sự thiếu hụt điện áp.

Tóm lại, bất kỳ mạch ổn áp diode zener nào cũng sẽ hoạt động chừng nào điện trở tải còn bằng hoặc lớn hơn một giá trị tối thiểu nào đó. Nếu điện trở tải quá thấp, nó sẽ tiêu thụ quá nhiều dòng điện, gây sụt áp quá lớn trên resistor giảm áp nối tiếp, để lại không đủ điện áp trên diode zener để làm nó dẫn. Khi diode zener ngừng dẫn dòng điện, nó không còn ổn định được điện áp, và điện áp tải sẽ giảm xuống dưới điểm ổn định.

Tuy vậy, mạch ổn áp của ta với resistor giảm áp 100 kΩ hẳn phải dùng được với một giá trị điện trở tải nào đó. Để tìm giá trị điện trở tải chấp nhận được này, ta có thể dùng một bảng để tính điện trở trong mạch nối tiếp hai resistor (two-resistor) (không có diode), điền các giá trị đã biết của tổng điện áp và điện trở của resistor giảm áp, và tính cho điện áp tải kỳ vọng 12.6 volt:

![](images/p149_1.png)

Với tổng điện áp 45 volt và 12.6 volt trên tải, ta phải có 32.4 volt trên R<sub>dropping</sub>:

![](images/p149_2.png)

Với 32.4 volt trên resistor giảm áp, và điện trở 100 kΩ của nó, dòng điện qua nó sẽ là 324 µA:

![](images/p149_3.png)

Vì là mạch nối tiếp, tại bất kỳ thời điểm nào dòng điện qua mọi linh kiện đều bằng nhau:

![](images/p150_1.png)

Giờ việc tính điện trở tải chỉ đơn giản là áp dụng Định luật Ohm (R = E/I), cho ta 38.889 kΩ:

![](images/p150_2.png)

Như vậy, nếu điện trở tải đúng bằng 38.889 kΩ, sẽ có 12.6 volt trên nó, dù có diode hay không. Bất kỳ điện trở tải nào nhỏ hơn 38.889 kΩ đều sẽ cho điện áp tải nhỏ hơn 12.6 volt, dù có diode hay không. Khi có diode, điện áp tải sẽ được ổn định ở mức tối đa 12.6 volt với bất kỳ điện trở tải nào *lớn hơn* 38.889 kΩ.

Với giá trị ban đầu 1 kΩ cho resistor giảm áp, mạch ổn áp của ta có thể ổn định điện áp tốt ngay cả với điện trở tải thấp tới 500 Ω. Điều ta thấy là một sự đánh đổi giữa tiêu tán power và điện trở tải chấp nhận được. Resistor giảm áp giá trị cao hơn (higher-value) cho ta tiêu tán power ít hơn, với cái giá là làm tăng giá trị điện trở tải tối thiểu chấp nhận được. Nếu muốn ổn định điện áp cho các điện trở tải giá trị thấp (low-value), mạch phải sẵn sàng chịu mức tiêu tán power cao hơn.

Diode zener ổn định điện áp bằng cách đóng vai trò tải bù, tiêu thụ nhiều hay ít dòng điện tuỳ theo cần thiết để bảo đảm sụt áp trên tải không đổi. Điều này tương tự việc điều chỉnh tốc độ ô tô bằng phanh thay vì thay đổi vị trí bướm ga: không những lãng phí, mà phanh còn phải được chế tạo để chịu toàn bộ power của động cơ khi điều kiện lái không cần tới. Bất chấp sự kém hiệu quả cơ bản này trong thiết kế, mạch ổn áp diode zener vẫn được dùng rộng rãi nhờ tính đơn giản tuyệt đối của chúng. Trong các ứng dụng công suất cao (high-power), nơi sự kém hiệu quả là không chấp nhận được, người ta áp dụng các kỹ thuật ổn định điện áp (voltage-regulating) khác. Nhưng ngay cả khi đó, các mạch nhỏ dựa trên zener (zener-based) vẫn thường được dùng để cung cấp một điện áp “tham chiếu” để điều khiển một mạch khuếch đại hiệu quả hơn, mạch này điều khiển power chính.

Diode zener được sản xuất theo các định mức điện áp tiêu chuẩn liệt kê trong Bảng 3.1. Bảng “Các điện áp diode zener thông dụng” liệt kê các điện áp thông dụng cho linh kiện 0.3W và 1.3W. Số watt tương ứng với kích thước die và vỏ, và là power mà diode có thể tiêu tán mà không bị hư hại.

Bảng 3.1: Các điện áp diode zener thông dụng

| 0.5W |  |  |  |  |  |  |
|---|---|---|---|---|---|---|
| 2.7V | 3.0V | 3.3V | 3.6V | 3.9V | 4.3V | 4.7V |
| 5.1V | 5.6V | 6.2V | 6.8V | 7.5V | 8.2V | 9.1V |
| 10V | 11V | 12V | 13V | 15V | 16V | 18V |
| 20V | 24V | 27V | 30V |  |  |  |
| 1.3W |  |  |  |  |  |  |
| 4.7V | 5.1V | 5.6V | 6.2V | 6.8V | 7.5V | 8.2V |
| 9.1V | 10V | 11V | 12V | 13V | 15V | 16V |
| 18V | 20V | 22V | 24V | 27V | 30V | 33V |
| 36V | 39V | 43V | 47V | 51V | 56V | 62V |
| 68V | 75V | 100V | 200V |  |  |  |

**Mạch xén dùng diode zener:** Một mạch xén cắt các đỉnh của dạng sóng ở khoảng điện áp zener của các diode. Mạch trong Hình 3.64 có hai zener mắc nối tiếp ngược chiều để xén đối xứng một dạng sóng ở gần điện áp Zener. Resistor giới hạn dòng điện do các zener tiêu thụ ở một giá trị an toàn.

![](images/p151_1.png)

```
*SPICE 03445.eps
D1 4 0 diode
D2 4 2 diode
R1 2 1 1.0k
V1 1 0 SIN(0 20
1k)
.model diode d
bv=10
.tran 0.001m 2m
.end
```

Hình 3.64: Mạch xén dùng diode zener:

Điện áp đánh thủng zener của các diode được đặt ở 10 V bằng tham số model diode “bv=10” trong net list spice ở Hình 3.64. Điều này làm các zener xén ở khoảng 10 V. Các diode mắc ngược đầu nhau (back-to-back) xén cả hai đỉnh. Với một nửa chu kỳ (half-cycle) dương, zener phía trên bị phân cực ngược, bị đánh thủng ở điện áp zener 10 V. Zener phía dưới có sụt áp khoảng 0.7 V vì nó được phân cực thuận. Vì vậy, mức xén chính xác hơn là 10+0.7=10.7V. Việc xén nửa chu kỳ (half-cycle) âm tương tự xảy ra ở -10.7 V. (Hình 3.65) cho thấy mức xén hơi trên ±10 V một chút.

- **ÔN TẬP:**
- Diode zener được thiết kế để hoạt động ở chế độ phân cực ngược (reverse-bias), cung cấp một điện áp đánh thủng, hay điện áp *zener*, tương đối thấp và ổn định, tại đó chúng bắt đầu dẫn dòng điện ngược đáng kể.

![](images/p152_1.png)

Hình 3.65: Mạch xén dùng diode zener: đầu vào v(1) bị xén thành dạng sóng v(2).

- Diode zener có thể hoạt động như một bộ ổn áp bằng cách đóng vai trò một tải phụ, tiêu thụ nhiều dòng điện hơn từ nguồn nếu điện áp quá cao, và ít hơn nếu điện áp quá thấp.

## 3.12 Các diode chuyên dụng (Special-purpose)

### 3.12.1 Diode Schottky

*Diode Schottky* được cấu tạo từ một tiếp giáp *kim loại*-N (*metal*-to-N) thay vì một tiếp giáp semiconductor P-N. Còn được gọi là diode *hạt tải nóng* (hot-carrier), diode Schottky có đặc điểm là thời gian chuyển mạch nhanh (thời gian phục hồi ngược (reverse-recovery) thấp), sụt áp thuận thấp (thường là 0.25 tới 0.4 volt đối với tiếp giáp kim loại-silicon (metal-silicon)), và điện dung tiếp giáp thấp.

Ký hiệu sơ đồ của diode schottky được vẽ trong Hình 3.66.

![](images/p152_2.png)

Hình 3.66: Ký hiệu sơ đồ diode Schottky.

Sụt áp thuận (V<sub>F</sub> ), thời gian phục hồi ngược (reverse-recovery) (t<sub>rr</sub> ) và điện dung tiếp giáp (C<sub>J</sub> ) của diode Schottky gần với lý tưởng hơn so với diode “chỉnh lưu” thông thường. Điều này khiến chúng rất phù hợp cho các ứng dụng tần số cao (high-frequency). Tuy nhiên, đáng tiếc là diode Schottky thường có định mức dòng điện thuận (I<sub>F</sub> ) và điện áp ngược (V<sub>RRM</sub> và V<sub>DC</sub>) thấp hơn diode chỉnh lưu, nên không phù hợp với các ứng dụng có lượng power đáng kể. Dù vậy, chúng vẫn được dùng trong các nguồn cấp ổn áp chuyển mạch điện áp thấp.

Công nghệ diode Schottky được ứng dụng rộng rãi trong các mạch máy tính tốc độ cao (high-speed), nơi thời gian chuyển mạch nhanh đồng nghĩa với khả năng tốc độ cao, và sụt áp thuận thấp đồng nghĩa với tiêu tán power ít hơn khi dẫn.

Các nguồn cấp ổn áp chuyển mạch hoạt động ở hàng trăm kHz không thể dùng diode silicon thông thường làm bộ chỉnh lưu vì tốc độ chuyển mạch chậm của chúng. Khi tín hiệu đặt vào diode chuyển từ phân cực thuận sang phân cực ngược, sự dẫn điện vẫn tiếp tục trong một thời gian ngắn, trong khi các hạt tải đang bị quét ra khỏi vùng nghèo. Sự dẫn điện chỉ chấm dứt sau khi hết *thời gian phục hồi ngược* t<sub>r</sub> này. Diode Schottky có thời gian phục hồi ngược ngắn hơn.

Bất kể tốc độ chuyển mạch, sụt áp thuận 0.7 V của diode silicon gây ra hiệu suất kém ở các nguồn cấp điện áp thấp. Điều này không phải là vấn đề ở, chẳng hạn, một nguồn cấp 10 V. Ở một nguồn cấp 1 V, sụt áp 0.7 V là một phần đáng kể của đầu ra. Một giải pháp là dùng diode power schottky, loại có sụt áp thuận thấp hơn.

### 3.12.2 Diode xuyên hầm (Tunnel diode)

*Diode xuyên hầm* (tunnel diode) khai thác một hiện tượng lượng tử kỳ lạ gọi là *xuyên hầm cộng hưởng* (resonant tunneling) để tạo ra đặc tính phân cực thuận (forward-bias) có điện trở âm. Khi đặt một điện áp phân cực thuận (forward-bias) nhỏ lên diode xuyên hầm, nó bắt đầu dẫn dòng điện. (Hình 3.67(b)) Khi tăng điện áp, dòng điện tăng và đạt một giá trị đỉnh gọi là *dòng điện đỉnh* (peak current) (I<sub>P</sub> ). Nếu tăng điện áp thêm chút nữa, dòng điện thực ra bắt đầu *giảm* cho tới khi đạt một điểm thấp gọi là *dòng điện thung lũng* (valley current) (I<sub>V</sub> ). Nếu tăng điện áp thêm nữa, dòng điện lại bắt đầu tăng, lần này không giảm xuống một “thung lũng” khác. Ký hiệu sơ đồ của diode xuyên hầm được vẽ trong Hình 3.67(a).

![](images/p153_1.png)

Hình 3.67: Diode xuyên hầm (a) Ký hiệu sơ đồ. (b) Đồ thị dòng điện theo điện áp (c) Bộ dao động.

Các điện áp thuận cần thiết để đưa diode xuyên hầm tới dòng điện đỉnh và dòng điện thung lũng lần lượt được gọi là điện áp đỉnh (V<sub>P</sub> ) và điện áp thung lũng (V<sub>V</sub> ). Vùng trên đồ thị nơi dòng điện giảm trong khi điện áp đặt vào tăng (giữa V<sub>P</sub> và V<sub>V</sub> trên trục ngang) được gọi là vùng *điện trở âm* (negative resistance).

Diode xuyên hầm, còn gọi là *diode Esaki* để vinh danh người phát minh ra nó, nhà khoa học người Nhật Leo Esaki, có thể chuyển giữa các mức dòng điện đỉnh và dòng điện thung lũng rất nhanh, “chuyển mạch” giữa trạng thái dẫn cao và thấp nhanh hơn nhiều so với cả diode Schottky. Đặc tính của diode xuyên hầm cũng tương đối ít bị ảnh hưởng bởi thay đổi nhiệt độ.

Diode xuyên hầm được pha tạp đậm ở cả vùng P và vùng N, gấp 1000 lần mức pha tạp trong một bộ chỉnh lưu. Điều này có thể thấy trong Hình 3.68. Diode tiêu chuẩn nằm ở tận bên trái, diode zener ở gần bên trái, và diode xuyên hầm ở bên phải đường đứt nét. Việc pha tạp đậm tạo ra một vùng nghèo mỏng bất thường. Điều này tạo ra điện áp đánh thủng ngược thấp bất thường với dòng rò cao. Vùng nghèo mỏng gây ra điện dung lớn. Để khắc phục điều này, diện tích tiếp giáp của diode xuyên hầm phải rất nhỏ. Đặc tính thuận của diode gồm hai vùng: một đặc tính diode thuận bình thường với dòng điện tăng theo hàm mũ khi vượt quá V<sub>F</sub> , 0.3 V với Ge, 0.7 V với Si. Giữa 0 V và V<sub>F</sub> là một đỉnh đặc tính “điện trở âm” bổ sung. Đỉnh này là do hiện tượng xuyên hầm cơ học lượng tử liên quan tới lưỡng tính hạt-sóng (particle-wave) của electron. Vùng nghèo đủ mỏng so với bước sóng tương đương của electron để chúng có thể xuyên hầm qua. Chúng không cần vượt qua điện áp diode thuận bình thường V<sub>F</sub> . Mức năng lượng của vùng dẫn trong vật liệu loại N (N-type) chồng lấn với mức của vùng hoá trị trong vùng loại P (P-type). Khi điện áp tăng, hiện tượng xuyên hầm bắt đầu; các mức chồng lấn nhau; dòng điện tăng, tới một mức nào đó. Khi dòng điện tăng thêm, các mức năng lượng chồng lấn ít hơn; dòng điện giảm khi điện áp tăng. Đây là phần “điện trở âm” của đường cong.

![](images/p154_1.png)

Hình 3.68: Điện áp đánh thủng ngược theo mức pha tạp. Theo Sze [22]

Diode xuyên hầm không phải là bộ chỉnh lưu tốt, vì chúng có dòng “rò” tương đối cao khi bị phân cực ngược (reverse-biased). Vì vậy, chúng chỉ được ứng dụng trong các mạch đặc biệt, nơi hiệu ứng xuyên hầm độc đáo của chúng có giá trị. Để khai thác hiệu ứng xuyên hầm, các diode này được duy trì ở một điện áp phân cực nằm đâu đó giữa mức điện áp đỉnh và mức điện áp thung lũng, luôn ở cực tính phân cực thuận (forward-biased) (anode dương và cathode âm).

Có lẽ ứng dụng phổ biến nhất của diode xuyên hầm là trong các mạch dao động tần số cao (high-frequency) đơn giản như trong Hình 3.67(c), nơi nó cho phép một nguồn điện áp DC góp power cho một mạch “bể” (tank) LC, diode dẫn khi điện áp trên nó đạt mức đỉnh (xuyên hầm) và thực chất cách điện ở mọi điện áp khác. Các resistor phân cực diode xuyên hầm ở vài phần mười volt, nằm giữa phần điện trở âm của đường đặc tính. Mạch cộng hưởng L-C có thể là một đoạn ống dẫn sóng để hoạt động ở dải vi ba. Có thể dao động tới 5 GHz.

Đã có thời diode xuyên hầm là bộ khuếch đại vi ba bán dẫn (solid-state) duy nhất. Diode xuyên hầm trở nên phổ biến từ thập niên 1960. Chúng có tuổi thọ dài hơn các bộ khuếch đại đèn sóng chạy (traveling wave tube), một yếu tố quan trọng trong các máy phát vệ tinh. Diode xuyên hầm cũng chịu được bức xạ nhờ được pha tạp đậm. Ngày nay nhiều loại transistor hoạt động ở tần số vi ba. Ngày nay ngay cả diode xuyên hầm tín hiệu nhỏ cũng đắt và khó tìm. Chỉ còn một nhà sản xuất diode xuyên hầm germanium, và không còn nhà sản xuất nào cho linh kiện silicon. Đôi khi chúng được dùng trong thiết bị quân sự vì không nhạy với bức xạ và với thay đổi nhiệt độ lớn.

Đã có một số nghiên cứu về khả năng tích hợp diode xuyên hầm silicon vào mạch tích hợp CMOS. Người ta cho rằng chúng có thể chuyển mạch ở 100 GHz trong mạch số. Nhà sản xuất linh kiện germanium duy nhất làm chúng từng chiếc một. Cần phát triển một quy trình sản xuất theo lô cho diode xuyên hầm silicon, rồi tích hợp với các quy trình CMOS thông thường. [21]

Không nên nhầm diode xuyên hầm Esaki với *diode xuyên hầm cộng hưởng* (resonant tunneling diode) (trang 84), loại có cấu tạo phức tạp hơn từ semiconductor hợp chất. RTD là một phát triển gần đây hơn, có tốc độ cao hơn.

### 3.12.3 Diode phát quang (Light-emitting diode)

Diode, như mọi linh kiện semiconductor, tuân theo các nguyên lý được mô tả trong vật lý lượng tử. Một trong các nguyên lý đó là sự phát ra năng lượng bức xạ có tần số xác định (specific-frequency) mỗi khi electron rơi từ một mức năng lượng cao hơn xuống một mức năng lượng thấp hơn. Đây cũng là nguyên lý hoạt động trong bóng đèn neon, với ánh sáng màu hồng cam (pink-orange) đặc trưng của neon bị ion hoá, do các chuyển mức năng lượng đặc thù của electron của nó khi có dòng điện chạy qua. Màu sắc độc nhất của ánh sáng bóng đèn neon là do bên trong ống là khí *neon*, chứ không phải do cường độ dòng điện cụ thể qua ống hay điện áp giữa hai điện cực. Khí neon phát sáng màu hồng cam (pinkish-orange) trong một dải điện áp và dòng điện ion hoá rộng. Mỗi nguyên tố hoá học có một kiểu phát năng lượng bức xạ “đặc trưng” riêng khi electron của nó “nhảy” giữa các mức năng lượng lượng tử hoá khác nhau. Ví dụ, khí hydro phát sáng màu đỏ khi bị ion hoá; hơi thuỷ ngân phát sáng màu xanh lam. Đây là điều giúp nhận diện các nguyên tố bằng quang phổ.

Electron chạy qua một tiếp giáp PN trải qua những chuyển mức năng lượng tương tự, và phát ra năng lượng bức xạ khi làm vậy. Tần số của năng lượng bức xạ này được quyết định bởi cấu trúc tinh thể của vật liệu semiconductor và các nguyên tố cấu thành nó. Một số tiếp giáp semiconductor, cấu tạo từ những tổ hợp hoá chất đặc biệt, phát ra năng lượng bức xạ nằm trong phổ ánh sáng nhìn thấy khi electron thay đổi mức năng lượng. Nói đơn giản, các tiếp giáp này *phát sáng* khi được phân cực thuận. Một diode được thiết kế có chủ ý để phát sáng như một bóng đèn được gọi là *diode phát quang* (light-emitting diode), hay *LED*.

Diode silicon phân cực thuận toả nhiệt khi electron và lỗ trống, lần lượt từ vùng loại N (N-type) và vùng loại P (P-type), tái hợp tại tiếp giáp. Trong một LED phân cực thuận, sự tái hợp của electron và lỗ trống trong vùng tích cực ở Hình 3.69 (c) tạo ra photon. Quá trình này được gọi là *điện phát quang* (electroluminescence). Để phát ra photon, hàng rào thế mà electron rơi qua phải cao hơn so với diode silicon. Sụt áp thuận của diode có thể lên tới vài volt đối với một số màu LED.

Diode làm từ tổ hợp các nguyên tố gallium, arsenic và phosphor (gọi là *gallium-arsenide-phosphide*) phát sáng màu đỏ tươi, và là một trong những loại LED được sản xuất phổ biến nhất. Bằng cách thay đổi thành phần hoá học của tiếp giáp PN, có thể có được những màu khác nhau. Các thế hệ LED đầu tiên có màu đỏ, xanh lá, vàng, cam và hồng ngoại (infra-red), các thế hệ sau có thêm xanh lam và tử ngoại, với màu tím là màu mới nhất được thêm vào. Có thể có các màu khác bằng cách kết hợp hai hoặc nhiều LED màu cơ bản (primary-color) (đỏ, xanh lá và xanh lam) trong cùng một vỏ, dùng chung một thấu kính quang học. Điều này cho phép tạo LED nhiều màu, như LED ba màu (thương mại hoá vào thập niên 1980) dùng đỏ và xanh lá (có thể tạo ra màu vàng) và sau này là LED RGB (đỏ, xanh lá và xanh lam), bao quát toàn bộ phổ màu.

Ký hiệu sơ đồ của LED là hình diode thông thường bên trong một vòng tròn, với hai mũi tên nhỏ chỉ ra ngoài (biểu thị ánh sáng phát ra), như trong Hình 3.69.

![](images/p156_1.png)

Hình 3.69: LED, Diode phát quang (Light Emitting Diode): (a) ký hiệu sơ đồ. (b) Mặt phẳng và chân ngắn của linh kiện tương ứng với cathode, cũng như cách bố trí bên trong của cathode. (c) Mặt cắt die LED.

Ký hiệu có hai mũi tên nhỏ chỉ ra xa linh kiện này là chung cho ký hiệu sơ đồ của mọi linh kiện semiconductor phát sáng (light-emitting). Ngược lại, nếu một linh kiện được *kích hoạt bằng ánh sáng* (light-*activated*, nghĩa là ánh sáng chiếu tới kích thích nó), thì ký hiệu sẽ có hai mũi tên nhỏ chỉ *vào* nó. LED có thể cảm nhận ánh sáng. Chúng tạo ra một điện áp nhỏ khi được chiếu sáng, giống như một pin mặt trời cỡ nhỏ. Tính chất này có thể được ứng dụng hữu ích trong nhiều mạch cảm biến ánh sáng (light-sensing).

Vì LED được làm từ những chất hoá học khác với diode silicon, sụt áp thuận của chúng sẽ khác. Thông thường, LED có sụt áp thuận lớn hơn nhiều so với diode chỉnh lưu, từ khoảng 1.6 volt tới hơn 3 volt, tuỳ theo màu. Dòng điện làm việc điển hình cho một LED cỡ tiêu chuẩn (standard-sized) là khoảng 20 mA. Khi cấp điện cho LED từ một nguồn điện áp DC lớn hơn điện áp thuận của LED, phải có một resistor “giảm áp” mắc nối tiếp (series-connected) để ngăn toàn bộ điện áp nguồn làm hỏng LED. Hãy xét mạch ví dụ trong Hình 3.70 (a) dùng nguồn 6 V.

Với LED có sụt áp 1.6 volt, sẽ có 4.4 volt rơi trên resistor. Chọn resistor cho dòng điện LED 20 mA đơn giản là lấy sụt áp của nó (4.4 volt) chia cho dòng điện mạch (20 mA), theo Định luật Ohm (R=E/I). Điều này cho ta con số 220 Ω. Tính tiêu tán power cho resistor này, ta lấy sụt áp của nó nhân với dòng điện của nó (P=IE), và được 88 mW, nằm thoải mái trong định mức của một resistor 1/8 watt. Điện áp pin cao hơn sẽ cần resistor giảm áp giá trị lớn hơn (larger-value), và có thể cả resistor có định mức power cao hơn (higher-power). Hãy xét ví dụ trong Hình 3.70 (b) với điện áp nguồn cấp 24 volt:

Ở đây, resistor giảm áp phải được tăng lên giá trị 1.12 kΩ để có sụt áp 22.4 volt ở 20 mA, để LED vẫn chỉ nhận 1.6 volt. Điều này cũng làm tiêu tán power trên resistor cao hơn: 448 mW, gần một nửa (one-half) watt power! Rõ ràng, một resistor có định mức tiêu tán power 1/8 watt hay thậm chí 1/4 watt sẽ quá nóng nếu dùng ở đây.

![](images/p157_1.png)

Hình 3.70: Đặt dòng điện LED ở 20 ma. (a) với nguồn 6 V, (b) với nguồn 24 V.

Giá trị resistor giảm áp không cần chính xác đối với mạch LED. Giả sử ta dùng resistor 1 kΩ thay vì resistor 1.12 kΩ trong mạch trên. Kết quả là dòng điện mạch và sụt áp LED hơi lớn hơn, khiến LED sáng hơn và tuổi thọ giảm đi chút ít. Một resistor giảm áp có điện trở quá lớn (chẳng hạn 1.5 kΩ thay vì 1.12 kΩ) sẽ cho dòng điện mạch nhỏ hơn, điện áp LED thấp hơn và ánh sáng mờ hơn. LED khá chịu được biến động power đặt vào, nên bạn không cần cố đạt độ hoàn hảo khi chọn resistor giảm áp.

Đôi khi cần nhiều LED, chẳng hạn trong chiếu sáng. Nếu LED được mắc song song, mỗi LED phải có resistor hạn dòng riêng như trong Hình 3.71 (a) để bảo đảm dòng điện chia đều hơn. Tuy nhiên, mắc LED nối tiếp (Hình 3.71 (b)) với một resistor giảm áp duy nhất thì hiệu quả hơn. Khi số LED nối tiếp tăng, giá trị resistor nối tiếp phải giảm để duy trì dòng điện, tới một mức nào đó. Số LED nối tiếp (V<sub>f</sub>) không được vượt quá khả năng của nguồn cấp. Có thể dùng nhiều chuỗi nối tiếp như trong Hình 3.71 (c).

Dù đã cân bằng dòng điện trong nhiều LED, độ sáng của các linh kiện vẫn có thể không khớp nhau do biến động giữa từng linh kiện. Với các ứng dụng khắt khe, có thể chọn linh kiện để khớp độ sáng.

![](images/p157_2.png)

Hình 3.71: Nhiều LED: (a) Song song, (b) nối tiếp, (c) nối tiếp-song song (series-parallel)

Cũng do thành phần hoá học đặc biệt, LED có định mức điện áp ngược đỉnh (peak-inverse voltage, PIV) thấp hơn rất, rất nhiều so với diode chỉnh lưu thông thường. Một LED điển hình có thể chỉ có định mức 5 volt ở chế độ phân cực ngược (reverse-bias). Vì vậy, khi dùng dòng điện xoay chiều để cấp cho LED, hãy mắc một diode chỉnh lưu bảo vệ song song ngược (anti-parallel) với LED để tránh đánh thủng ngược ở mỗi nửa chu kỳ (half-cycle) xen kẽ như trong Hình 3.72 (a).

![](images/p158_1.png)

Hình 3.72: Cấp điện AC cho LED

Diode song song ngược (anti-parallel) trong Hình 3.72 có thể được thay bằng một LED song song ngược (anti-parallel). Cặp LED song song ngược (anti-parallel) thu được sẽ sáng luân phiên theo các nửa chu kỳ (half-cycles) của sóng sin AC. Cấu hình này tiêu thụ 20 ma, chia đều cho các LED theo các nửa chu kỳ AC luân phiên. Mỗi LED chỉ nhận 10 mA do sự chia sẻ này. Điều tương tự cũng đúng với tổ hợp LED song song ngược (anti-parallel) với một diode chỉnh lưu. LED chỉ nhận 10 ma. Nếu (các) LED cần 20 mA, có thể giảm giá trị resistor đi một nửa.

Sụt áp thuận của LED tỷ lệ nghịch với bước sóng (λ). Khi bước sóng giảm, đi từ hồng ngoại qua các màu nhìn thấy tới tử ngoại, V<sub>f</sub> tăng. Dù xu hướng này rõ rệt nhất ở các linh kiện khác nhau của cùng một nhà sản xuất, dải điện áp cho một màu LED cụ thể của các nhà sản xuất khác nhau thì khác nhau. Dải điện áp này được trình bày trong Bảng 3.2.

Bảng 3.2: Tính chất quang và điện của LED

| **LED** | λ **nm (= 10** <sup>−</sup> <sup>9</sup> **m)** | **V** <sub>f</sub> **(từ)** | **V** <sub>f</sub> **(đến)** |
|---|---|---|---|
| hồng ngoại | 940 | 1.2 | 1.7 |
| đỏ | 660 | 1.5 | 2.4 |
| cam | 602-620 | 2.1 | 2.2 |
| vàng, xanh lá | 560-595 | 1.7 | 2.8 |
| trắng, xanh lam, tím | - | 3 | 4 |
| tử ngoại | 370 | 4.2 | 4.8 |

Làm đèn chiếu sáng, LED vượt trội hơn bóng đèn sợi đốt ở nhiều mặt. Trước hết và quan trọng nhất là hiệu suất: LED cho ra power ánh sáng trên mỗi watt điện đầu vào nhiều hơn hẳn bóng đèn sợi đốt. Đây là ưu điểm đáng kể nếu mạch đang xét chạy bằng pin (battery-powered), vì hiệu suất đồng nghĩa với tuổi thọ pin dài hơn. Thứ hai là LED tin cậy hơn nhiều, có tuổi thọ dài hơn nhiều so với bóng đèn sợi đốt. Đó là vì LED là linh kiện “lạnh”: chúng hoạt động ở nhiệt độ thấp hơn nhiều so với bóng đèn sợi đốt có dây tóc kim loại nóng trắng (white-hot), vốn dễ gãy do va đập cơ học và sốc nhiệt. Thứ ba là tốc độ bật và tắt LED rất cao. Ưu điểm này cũng là nhờ LED hoạt động “lạnh”: chúng không phải vượt qua quán tính nhiệt khi chuyển từ tắt sang bật hoặc ngược lại. Vì lý do này, LED được dùng để truyền thông tin số (bật/tắt) dưới dạng các xung ánh sáng, truyền trong không gian trống hoặc qua cáp quang (fiber-optic), ở tốc độ rất cao (hàng triệu xung mỗi giây).

LED vượt trội trong các ứng dụng chiếu sáng đơn sắc như đèn tín hiệu giao thông và đèn hậu ô tô. Bóng đèn sợi đốt rất tệ trong ứng dụng này vì cần lọc màu, làm giảm hiệu suất. LED không cần lọc màu.

Một nhược điểm lớn của việc dùng LED làm nguồn chiếu sáng là chúng phát ra ánh sáng đơn sắc (một màu, single-color). Không ai muốn đọc sách dưới ánh sáng của một LED đỏ, xanh lá hay xanh lam. Tuy nhiên, nếu dùng kết hợp, các màu LED có thể được trộn để có ánh sáng phổ rộng (broad-spectrum) hơn. Một nguồn sáng phổ rộng mới là LED trắng. Dù các đèn báo trên bảng điều khiển màu trắng cỡ nhỏ đã có từ nhiều năm, các linh kiện cấp chiếu sáng vẫn đang được phát triển.

Bảng 3.3: Hiệu suất chiếu sáng

| **Loại đèn** | **Hiệu suất lumen/watt** | **Tuổi thọ giờ** | **ghi chú** |
|---|---|---|---|
| LED trắng | 35 | 100,000 | đắt |
| LED trắng, tương lai | 100 | 100,000 | mục tiêu R&D |
| Sợi đốt | 12 | 1000 | rẻ |
| Halogen | 15-17 | 2000 | ánh sáng chất lượng cao |
| Huỳnh quang compact | 50-100 | 10,000 | hiệu quả chi phí |
| Hơi natri, lp | 70-200 | 20,000 | ngoài trời |
| Hơi thuỷ ngân | 13-48 | 18,000 | ngoài trời |

LED trắng là một LED xanh lam kích thích một lớp phosphor phát ra ánh sáng vàng. Xanh lam cộng vàng xấp xỉ ánh sáng trắng. Bản chất của lớp phosphor quyết định đặc tính của ánh sáng. Có thể thêm phosphor đỏ để cải thiện chất lượng của hỗn hợp vàng cộng xanh lam, với cái giá là hiệu suất. Bảng 3.3 so sánh LED chiếu sáng trắng với các linh kiện dự kiến trong tương lai và các loại đèn thông thường khác. Hiệu suất được đo bằng số lumen ánh sáng đầu ra trên mỗi watt power đầu vào. Nếu linh kiện 50 lumen/watt có thể được cải thiện lên 100 lumen/watt, LED trắng sẽ tương đương đèn huỳnh quang compact về hiệu suất.

LED nói chung đã là một đề tài R&D lớn từ thập niên 1960. Vì vậy, không thực tế khi trình bày mọi hình dạng, thành phần hoá học và đặc tính đã được tạo ra qua nhiều thập kỷ. Các linh kiện đời đầu tương đối mờ và cần dòng điện vừa phải. Hiệu suất đã được cải thiện ở các thế hệ sau tới mức nhìn gần và trực tiếp vào một LED đang sáng là nguy hiểm. Việc này có thể gây tổn thương mắt, trong khi LED chỉ cần tăng nhẹ điện áp rơi (Vf) và dòng điện. Các linh kiện cường độ cao hiện đại đã đạt 180 lumen với 0.7 Ampere (82 lumen/watt, dòng Luxeon Rebel màu trắng lạnh), và các model cường độ còn cao hơn có thể dùng dòng điện còn cao hơn với độ sáng tăng tương ứng. Các phát triển khác, như chấm lượng tử, đang là đề tài nghiên cứu hiện nay, nên hãy chờ đón những điều mới cho các linh kiện này trong tương lai

### 3.12.4 Diode laser

*Diode laser* là một bước phát triển tiếp theo của diode phát quang (light-emitting diode) thông thường, hay LED. Bản thân thuật ngữ “laser” thực ra là một từ viết tắt, dù nó thường được viết bằng chữ thường (lower-case). “Laser” là viết tắt của **L**ight **A**mplification by **S**timulated **E**mission of **R**adiation (khuếch đại ánh sáng bằng phát xạ kích thích), và chỉ một quá trình lượng tử kỳ lạ khác, trong đó ánh sáng đặc trưng do electron phát ra khi rơi từ trạng thái năng lượng mức cao (high-level) xuống mức thấp (low-level) trong một vật liệu kích thích các electron khác trong chất đó thực hiện những “cú nhảy” tương tự, kết quả là vật liệu phát ra ánh sáng đồng bộ. Sự đồng bộ này mở rộng tới cả *pha* của ánh sáng phát ra, nên mọi sóng ánh sáng phát ra từ một vật liệu đang “phát laser” không chỉ cùng tần số (màu) mà còn cùng pha với nhau, nhờ đó chúng tăng cường lẫn nhau và có thể truyền thành một chùm tia bó rất chặt (tightly-confined), không tán xạ. Đây là lý do ánh sáng laser giữ được độ hội tụ đáng kinh ngạc qua những khoảng cách xa: mọi sóng ánh sáng phát ra từ laser đều đồng bước với nhau.

![](images/p160_1.png)

Hình 3.73: (a) Ánh sáng trắng gồm nhiều bước sóng. (b) Ánh sáng LED đơn sắc (Mono-chromatic), một bước sóng duy nhất. (c) Ánh sáng laser kết hợp pha.

Bóng đèn sợi đốt tạo ra ánh sáng “trắng” (trộn tần số (mixed-frequency), hay trộn màu (mixed-color)) như trong Hình 3.73 (a). LED thông thường tạo ra ánh sáng đơn sắc: cùng tần số (màu) nhưng khác pha, dẫn tới chùm tia tán xạ tương tự như trong Hình 3.73 (b). LED laser tạo ra *ánh sáng kết hợp* (coherent light): ánh sáng vừa đơn sắc (một màu, single-color) vừa đơn pha (một pha, single-phase), dẫn tới chùm tia bó chính xác như trong Hình 3.73 (c).

Ánh sáng laser được ứng dụng rộng rãi trong thế giới hiện đại: từ trắc địa, nơi một chùm sáng thẳng và không tán xạ rất hữu ích để ngắm chính xác các mốc đo, cho tới việc đọc và ghi đĩa quang, nơi chỉ có độ hẹp của một chùm laser hội tụ mới phân giải được các “hố” (pits) siêu nhỏ trên bề mặt đĩa, tạo nên các bit 1 và 0 nhị phân của thông tin số.

Một số diode laser cần các mạch “tạo xung” công suất cao (high-power) đặc biệt để cung cấp lượng lớn điện áp và dòng điện trong những đợt ngắn. Các diode laser khác có thể hoạt động liên tục ở power thấp hơn. Trong laser liên tục, hiệu ứng laser chỉ xảy ra trong một dải dòng điện diode nhất định, nên cần một dạng mạch ổn dòng (current-regulator) nào đó. Khi diode laser lão hoá, yêu cầu power của chúng có thể thay đổi (cần nhiều dòng điện hơn cho power đầu ra ít hơn), nhưng cần nhớ rằng diode laser power thấp (low-power), giống như LED, là các linh kiện khá bền (long-lived), với tuổi thọ điển hình hàng chục nghìn giờ.

### 3.12.5 Photodiode

*Photodiode* là một diode được tối ưu để tạo ra dòng electron khi được chiếu bằng ánh sáng tử ngoại, nhìn thấy hoặc hồng ngoại. Silicon thường được dùng nhất để chế tạo photodiode; tuy vậy, cũng có thể dùng germanium và gallium arsenide. Tiếp giáp mà ánh sáng đi qua để vào semiconductor phải đủ mỏng để cho phần lớn ánh sáng đi tới vùng tích cực (vùng nghèo), nơi ánh sáng được chuyển thành các cặp electron lỗ trống.

Trong Hình 3.74, một vùng khuếch tán loại P (P-type) nông vào wafer loại N (N-type) tạo ra một tiếp giáp PN gần bề mặt wafer. Lớp loại P (P-type) cần mỏng để cho càng nhiều ánh sáng đi qua càng tốt. Một vùng khuếch tán N+ đậm ở mặt sau wafer tạo tiếp xúc với lớp kim loại hoá. Lớp kim loại hoá phía trên có thể là một lưới mảnh gồm các ngón kim loại trên mặt wafer đối với các cell lớn. Ở photodiode nhỏ, tiếp xúc phía trên có thể chỉ là một sợi dây bond duy nhất tiếp xúc với mặt silicon loại P (P-type) trần.

![](images/p161_1.png)

Hình 3.74: Photodiode: Ký hiệu sơ đồ và mặt cắt.

Ánh sáng đi vào mặt trên của chồng lớp photodiode suy giảm theo hàm mũ theo độ sâu trong silicon. Lớp loại P (P-type) mỏng phía trên cho phép phần lớn photon đi vào vùng nghèo, nơi hình thành các cặp electron-lỗ trống (electron-hole). Điện trường qua vùng nghèo do thế tiếp giáp sẵn có của diode khiến electron bị quét vào lớp N (N-layer), lỗ trống vào lớp P (P-layer). Thực ra, các cặp electron-lỗ trống (electron-hole) có thể hình thành ở bất kỳ vùng semiconductor nào. Tuy nhiên, những cặp hình thành trong vùng nghèo có khả năng cao nhất bị tách ra về vùng N và vùng P (P-regions) tương ứng. Nhiều cặp electron-lỗ trống (electron-hole) hình thành ở vùng P và vùng N (N-regions) tái hợp. Chỉ một số ít tái hợp trong vùng nghèo. Vì vậy, một số ít cặp electron-lỗ trống (electron-hole) ở vùng N và vùng P (P-regions), và phần lớn các cặp trong vùng nghèo, góp phần tạo ra *dòng quang điện* (photocurrent), tức dòng điện sinh ra do ánh sáng chiếu vào photodiode.

Có thể quan sát điện áp ra của photodiode. Hoạt động ở chế độ *quang điện áp* (photovoltaic, PV) này không tuyến tính trong một dải động lớn, dù nó nhạy và có nhiễu thấp ở tần số dưới 100 kHz. Chế độ hoạt động được ưa dùng thường là chế độ *dòng quang điện* (photocurrent, PC) vì dòng điện tỷ lệ tuyến tính với quang thông trong nhiều decade cường độ, và có thể đạt đáp ứng tần số cao hơn. Chế độ PC đạt được bằng phân cực ngược hoặc phân cực không trên photodiode. Nên dùng một bộ khuếch đại dòng điện (bộ khuếch đại xuyên trở (transimpedance amplifier)) với photodiode ở chế độ PC. Tính tuyến tính và chế độ PC đạt được chừng nào diode không bị phân cực thuận.

Photodiode thường được yêu cầu hoạt động tốc độ cao, khác với pin mặt trời (solar cell). Tốc độ là hàm của điện dung diode, có thể giảm thiểu bằng cách giảm diện tích cell. Vì vậy, một cảm biến cho tuyến cáp quang tốc độ cao sẽ dùng diện tích không lớn hơn mức cần thiết, chẳng hạn 1 mm<sup>2</sup>. Điện dung cũng có thể giảm bằng cách tăng độ dày vùng nghèo, trong quá trình sản xuất hoặc bằng cách tăng điện áp phân cực ngược trên diode.

**Diode PIN** *Diode p-i-n* (p-i-n diode) hay *diode PIN* là một photodiode có một lớp thuần (intrinsic) giữa vùng P và vùng N (N-regions) như trong Hình 3.75. Cấu trúc **P**-**I**ntrinsic-**N** làm tăng khoảng cách giữa các lớp dẫn P và N, giảm điện dung, tăng tốc độ. Thể tích của vùng nhạy quang cũng tăng, cải thiện hiệu suất chuyển đổi. Băng thông có thể lên tới hàng chục gHz. Photodiode PIN được ưa dùng cho độ nhạy cao và tốc độ cao với chi phí vừa phải.

![](images/p162_1.png)

Hình 3.75: Photodiode PIN: Vùng thuần làm tăng độ dày của vùng nghèo.

**Photodiode thác lũ (Avalanche photo diode):** *Photodiode thác lũ* (avalanche photodiode, APD) được thiết kế để hoạt động ở điện áp phân cực ngược cao, thể hiện hiệu ứng nhân electron tương tự đèn nhân quang (photomultiplier tube). Điện áp phân cực ngược có thể từ hàng chục volt tới gần 2000 V. Mức phân cực ngược cao tăng tốc các cặp electron-lỗ trống (electron-hole) do photon tạo ra trong vùng thuần tới vận tốc đủ cao để giải phóng thêm hạt tải qua va chạm với mạng tinh thể. Vì vậy, mỗi photon tạo ra nhiều electron. Động lực của APD là đạt được khuếch đại ngay bên trong photodiode để vượt qua nhiễu trong các bộ khuếch đại bên ngoài. Điều này có tác dụng ở một mức độ nào đó. Tuy nhiên, APD tự tạo ra nhiễu của riêng nó. Ở tốc độ cao, APD vượt trội so với tổ hợp diode PIN cộng bộ khuếch đại, nhưng không phải trong các ứng dụng tốc độ thấp. APD đắt, giá xấp xỉ một đèn nhân quang. Vì vậy, chúng chỉ cạnh tranh được với photodiode PIN trong các ứng dụng ngách. Một ứng dụng như vậy là đếm photon đơn lẻ, áp dụng trong vật lý hạt nhân.

### 3.12.6 Pin mặt trời (Solar cell)

Một photodiode được tối ưu để cung cấp power cho tải một cách hiệu quả là *pin mặt trời* (solar cell). Nó hoạt động ở chế độ quang điện áp (photovoltaic, PV) vì nó được phân cực thuận bởi điện áp sinh ra trên điện trở tải.

Pin mặt trời đơn tinh thể (monocrystalline) được sản xuất theo một quy trình tương tự quy trình chế tạo semiconductor. Quy trình này gồm việc nuôi một khối đơn tinh thể (boule) từ silicon độ tinh khiết cao nóng chảy (loại P (P-type)), dù không tinh khiết bằng silicon cho semiconductor. Boule được cưa bằng lưỡi kim cương hoặc cưa dây thành các wafer. Hai đầu của boule phải bỏ đi hoặc tái chế, và silicon bị hao hụt theo đường cắt của lưỡi cưa. Vì các cell hiện đại gần như vuông, silicon bị hao hụt khi cắt vuông boule. Các cell có thể được ăn mòn để tạo vân (làm nhám) bề mặt, giúp giữ ánh sáng bên trong cell. Một lượng silicon đáng kể bị hao hụt khi sản xuất các wafer vuông 10 hoặc 15 cm. Ngày nay (2007), các nhà sản xuất pin mặt trời thường mua wafer ở giai đoạn này từ một nhà cung cấp cho ngành semiconductor.

Các wafer loại P (P-type) được xếp quay lưng vào nhau (back-to-back) trong các khay silica nung chảy, chỉ để lộ mặt ngoài ra chất pha tạp loại N (N-type) trong lò khuếch tán. Quá trình khuếch tán tạo ra một lớp loại n (n-type) mỏng ở mặt trên cell. Quá trình khuếch tán cũng làm ngắn mạch các mép cell giữa mặt trước và mặt sau. Phần chu vi phải được loại bỏ bằng ăn mòn plasma để hết ngắn mạch cho cell. Hồ bạc và/hoặc nhôm được in lụa lên mặt sau cell, và một lưới bạc lên mặt trước. Chúng được thiêu kết trong lò để có tiếp xúc điện tốt. (Hình 3.76)

Các cell được nối nối tiếp bằng các dải băng kim loại. Để sạc pin 12 V, 36 cell khoảng 0.5 V được ép chân không giữa kính và một mặt lưng kim loại polymer. Kính có thể có bề mặt tạo vân để giúp giữ ánh sáng.

![](images/p163_1.png)

Hình 3.76: Pin mặt trời silicon

Pin mặt trời silicon đơn tinh thể thương mại hiệu suất cao nhất (21.5%) có mọi tiếp xúc ở mặt sau cell. Diện tích tích cực của cell được tăng lên nhờ chuyển các dây dẫn tiếp xúc (-) phía trên ra mặt sau cell. Các tiếp xúc (-) phía trên thường được nối vào silicon loại N (N-type) ở mặt trên cell. Trong Hình 3.77, các tiếp xúc (-) được nối vào các vùng khuếch tán N<sup>+</sup> ở mặt dưới, xen kẽ với các tiếp xúc (+). Mặt trên được tạo vân để giúp giữ ánh sáng bên trong cell. [18]

**Cell silicon đa tinh thể (Multicrystalline silicon cells)** bắt đầu từ silicon nóng chảy được đúc vào một khuôn hình chữ nhật. Khi silicon nguội, nó kết tinh thành một vài tinh thể lớn (cỡ mm tới cm) định hướng ngẫu nhiên thay vì một tinh thể duy nhất. Phần còn lại của quy trình giống như với cell đơn tinh thể. Các cell thành phẩm có những đường phân chia các tinh thể riêng lẻ, như thể cell bị nứt. Hiệu suất cao nhất không cao bằng cell đơn tinh thể do tổn hao tại biên hạt tinh thể.

![](images/p164_1.png)

Hình 3.77: Pin mặt trời hiệu suất cao với mọi tiếp xúc ở mặt sau. Phỏng theo Hình 1 [18]

Bề mặt cell không thể làm nhám bằng ăn mòn do các tinh thể định hướng ngẫu nhiên. Tuy nhiên, một lớp phủ chống phản xạ cải thiện hiệu suất. Các cell này cạnh tranh được trong mọi ứng dụng trừ ứng dụng vũ trụ.

**Cell ba lớp**: Pin mặt trời hiệu suất cao nhất là một chồng ba cell được điều chỉnh để hấp thụ các phần khác nhau của phổ mặt trời. Dù có thể xếp chồng ba cell lên nhau, một cấu trúc đơn tinh thể nguyên khối gồm 20 lớp semiconductor thì gọn hơn. Với hiệu suất 32 %, hiện nay (2007) nó được ưa dùng hơn silicon cho ứng dụng vũ trụ. Chi phí cao khiến nó khó có nhiều ứng dụng trên mặt đất, ngoài các bộ hội tụ dựa trên thấu kính hoặc gương.

Nghiên cứu chuyên sâu gần đây đã tạo ra một phiên bản cải tiến cho các bộ hội tụ trên mặt đất ở 400 - 1000 mặt trời và hiệu suất 40.7%. Điều này cần hoặc một thấu kính Fresnel lớn rẻ tiền hoặc một gương phản xạ, cùng một diện tích nhỏ semiconductor đắt tiền. Người ta cho rằng tổ hợp này cạnh tranh được với cell silicon rẻ tiền cho các nhà máy điện mặt trời. [9] [23]

*Lắng đọng hơi hoá học kim loại hữu cơ* (metal organic chemical vapor deposition, MOCVD) lắng đọng các lớp lên trên một đế germanium loại P (P-type). Các lớp trên cùng gồm gallium indium phosphide (GaInP) loại N và loại P (P-type) có vùng cấm 1.85 eV, hấp thụ ánh sáng tử ngoại và ánh sáng nhìn thấy. Các bước sóng này có đủ năng lượng để vượt qua vùng cấm. Các bước sóng dài hơn (năng lượng thấp hơn) không đủ năng lượng để tạo cặp electron-lỗ trống (electron-hole), và đi xuyên qua tới lớp tiếp theo. Một lớp gallium arsenide có vùng cấm 1.42 eV hấp thụ ánh sáng hồng ngoại gần. Cuối cùng, lớp germanium và đế hấp thụ hồng ngoại xa. Chuỗi nối tiếp ba cell tạo ra một điện áp bằng tổng điện áp của ba cell. Điện áp do mỗi vật liệu tạo ra thấp hơn 0.4 V so với năng lượng vùng cấm liệt kê trong Bảng 3.4. Ví dụ, với GaInP: 1.8 eV/e - 0.4 V = 1.4 V. Với cả ba, điện áp là 1.4 V + 1.0 V + 0.3 V = 2.7 V. [4]

Dàn pin mặt trời tinh thể có tuổi thọ sử dụng dài. Nhiều dàn được bảo hành 25 năm, và được cho là dùng tốt được 40 năm. Chúng không bị suy giảm ban đầu như silicon vô định hình.

Cả pin mặt trời đơn tinh thể lẫn đa tinh thể đều dựa trên wafer silicon. Silicon vừa là đế vừa là các lớp linh kiện tích cực. Lượng silicon tiêu tốn rất lớn. Loại cell này đã có từ nhiều thập kỷ, và chiếm khoảng 86% thị trường điện mặt trời. Để biết thêm về pin mặt trời tinh thể, xem Honsberg. [8]

Bảng 3.4: Pin mặt trời ba lớp hiệu suất cao.

| **Lớp** | **Vùng cấm** | **Ánh sáng hấp thụ** |
|---|---|---|
| Gallium indium phosphide | 1.8 eV | UV, nhìn thấy |
| Gallium arsenide | 1.4 eV | hồng ngoại gần |
| Germanium | 0.7 eV | hồng ngoại xa |

Pin mặt trời màng mỏng **silicon vô định hình** (amorphous silicon) dùng lượng rất nhỏ nguyên liệu tích cực là silicon. Khoảng một nửa chi phí của pin mặt trời tinh thể thông thường là silicon cấp pin mặt trời. Quy trình lắng đọng màng mỏng giảm chi phí này. Nhược điểm là hiệu suất chỉ khoảng một nửa so với cell tinh thể thông thường. Hơn nữa, hiệu suất suy giảm 15-35% khi tiếp xúc với ánh nắng. Một cell hiệu suất 7% sẽ sớm lão hoá xuống hiệu suất 5%. Cell silicon vô định hình màng mỏng hoạt động tốt hơn cell tinh thể trong ánh sáng yếu. Chúng được dùng hiệu quả trong máy tính bỏ túi chạy bằng năng lượng mặt trời.

Pin mặt trời không dựa trên silicon (Non-silicon) chiếm khoảng 7% thị trường. Đây là các sản phẩm đa tinh thể màng mỏng (thin-film). Nhiều semiconductor hợp chất khác nhau đang là đề tài nghiên cứu và phát triển. Một số sản phẩm không dùng silicon (non-silicon) đã được sản xuất. Nhìn chung, hiệu suất tốt hơn silicon vô định hình, nhưng kém xa silicon tinh thể.

**Cadmium telluride** dưới dạng màng mỏng đa tinh thể trên kim loại hoặc kính có thể có hiệu suất cao hơn màng mỏng silicon vô định hình. Nếu được lắng đọng trên kim loại, lớp kim loại đó là tiếp xúc âm của màng mỏng cadmium telluride. Lớp cadmium sulfide loại P (P-type) trong suốt phía trên cadmium telluride đóng vai trò lớp đệm. Tiếp xúc dương phía trên là tin oxide pha tạp fluorine, trong suốt và dẫn điện. Các lớp này có thể được phủ lên một lá kim loại hy sinh thay cho kính trong quy trình ở đoạn sau. Lá hy sinh được bóc đi sau khi cell được gắn lên một đế cố định.

![](images/p165_1.png)

Hình 3.78: Pin mặt trời cadmium telluride trên kính hoặc kim loại.

Một quy trình lắng đọng cadmium telluride trên kính bắt đầu bằng việc lắng đọng tin oxide loại N (N-type), trong suốt và dẫn điện, lên đế kính. Lớp tiếp theo là cadmium telluride loại P (P-type); tuy vậy, cũng có thể dùng loại N (N-type) hoặc thuần. Hai lớp này tạo thành tiếp giáp NP. Một lớp lead telluride P<sup>+</sup> (loại P đậm (heavy P-type)) giúp tạo tiếp xúc điện trở thấp. Một lớp kim loại tạo tiếp xúc cuối cùng với lead telluride. Các lớp này có thể được phủ bằng lắng đọng chân không, lắng đọng hơi hoá học (chemical vapor deposition, CVD), in lụa, mạ điện, hoặc lắng đọng hơi hoá học ở áp suất khí quyển (atmospheric pressure chemical vapor deposition, APCVD) trong helium. [10]

Một biến thể của cadmium telluride là mercury cadmium telluride. Nhờ có điện trở khối thấp hơn và điện trở tiếp xúc thấp hơn, nó cải thiện hiệu suất so với cadmium telluride.

![](images/p166_1.png)

Hình 3.79: Pin mặt trời Cadmium Indium Gallium diSelenide (CIGS)

**Cadmium Indium Gallium diSelenide**: Một pin mặt trời màng mỏng hứa hẹn nhất vào thời điểm này (2007) được sản xuất trên một cuộn polyimide dẻo rộng mười inch– Cadmium Indium Gallium diSelenide (CIGS). Nó có hiệu suất ngoạn mục 10%. Dù các cell silicon tinh thể cấp thương mại đã vượt mức này từ nhiều thập kỷ trước, CIGS hẳn sẽ cạnh tranh được về chi phí. Các quy trình lắng đọng diễn ra ở nhiệt độ đủ thấp để dùng polymer polyimide làm đế thay cho kim loại hoặc kính. (Hình 3.79) CIGS được sản xuất theo quy trình cuộn sang cuộn (roll to roll), điều này hẳn sẽ giảm chi phí. Cell CIGS cũng có thể được sản xuất bằng một quy trình điện hoá vốn có chi phí thấp. [7]

- **ÔN TẬP**:
- Hầu hết pin mặt trời là silicon đơn tinh thể hoặc đa tinh thể nhờ hiệu suất tốt và chi phí vừa phải.
- Các màng mỏng kém hiệu quả hơn làm từ nhiều vật liệu vô định hình hoặc đa tinh thể khác nhau chiếm phần còn lại của thị trường.
- Bảng 3.5 so sánh một số pin mặt trời chọn lọc.

Bảng 3.5: Tính chất của pin mặt trời

| **Loại pin mặt trời** | **Hiệu suất tối đa** | **Hiệu suất thực tế** | **Ghi chú** |
|---|---|---|---|
| Selenium, đa tinh thể | 0.7% | - | 1883, Charles Fritts |
| Silicon, đơn tinh thể | - | 4% | thập niên 1950, pin mặt trời silicon đầu tiên |
| Silicon, đơn tinh thể PERL, mặt đất, vũ trụ | 25% | - | xe mặt trời, chi phí=100x loại thương mại |
| Silicon, đơn tinh thể, thương mại mặt đất | 24% | 14-17% | $5-$10/watt đỉnh |
| Cypress Semiconductor, Sunpower, silicon đơn tinh thể | 21.5% | 19% | mọi tiếp xúc ở mặt sau cell |
| Gallium Indium Phosphide/ Gallium Arsenide/ Germanium, đơn tinh thể, nhiều lớp | - | 32% | Ưa dùng cho vũ trụ. |
| Phiên bản mặt đất cải tiến của loại trên. | - | 40.7% | Dùng bộ hội tụ quang. |
| Silicon, đa tinh thể | 18.5% | 15.5% | - |
| Màng mỏng, | - | - | - |
| Silicon, vô định hình | 13% | 5-7% | Suy giảm dưới ánh nắng. Tốt khi dùng trong nhà cho máy tính bỏ túi hoặc ngoài trời nhiều mây. |
| Cadmium telluride, đa tinh thể | 16% | - | đế kính hoặc kim loại |
| Copper indium arsenide diselenide, đa tinh thể | 18% | 10% | dải polymer dẻo 10 inch. [17] |
| Polymer hữu cơ, 100% nhựa | 4.5% | - | dự án R&D |

### 3.12.7 Diode varicap hay varactor

Diode có điện dung thay đổi được gọi là *diode varicap* (varicap diode) hay *varactor*. Nếu một diode bị phân cực ngược, một vùng nghèo cách điện hình thành giữa hai lớp bán dẫn. Ở nhiều diode, độ rộng vùng nghèo có thể thay đổi bằng cách thay đổi điện áp phân cực ngược. Điều này làm thay đổi điện dung. Hiệu ứng này được làm nổi bật ở diode varicap. Các ký hiệu sơ đồ được vẽ trong Hình 3.80, trong đó một ký hiệu là diode kép đóng gói chung cathode.

![](images/p168_1.png)

Hình 3.80: Diode varicap: Điện dung thay đổi theo điện áp phân cực ngược. Điều này làm thay đổi tần số của một mạch cộng hưởng.

Nếu một diode varicap là một phần của mạch cộng hưởng như trong Hình 3.80, tần số có thể được thay đổi bằng một điện áp điều khiển, V<sub>control</sub>. Một điện dung lớn, X<sub>c</sub> thấp, mắc nối tiếp với varicap ngăn V<sub>control</sub> bị cuộn cảm L nối tắt. Chừng nào tụ nối tiếp còn lớn, nó ảnh hưởng rất ít tới tần số của mạch cộng hưởng. C<sub>optional</sub> có thể được dùng để đặt tần số cộng hưởng trung tâm. Khi đó V<sub>control</sub> có thể thay đổi tần số quanh điểm này. Lưu ý rằng mạch tích cực cần thiết để làm mạch cộng hưởng dao động không được vẽ. Để xem ví dụ về máy thu thanh AM điều hưởng bằng diode varicap, xem “điều hưởng điện tử bằng diode varicap,” (trang 438)

Một số diode varicap có thể được gọi là abrupt, hyperabrupt, hoặc super hyper abrupt. Các tên này chỉ sự thay đổi điện dung tiếp giáp theo điện áp phân cực ngược là đột ngột (abrupt), siêu đột ngột (hyper-abrupt), hoặc cực kỳ đột ngột (super hyperabrupt). Các diode này cho mức thay đổi điện dung tương đối lớn. Điều này hữu ích khi quét các bộ dao động hoặc bộ lọc trên một dải tần rộng. Thay đổi điện áp phân cực của varicap abrupt trong giới hạn định mức làm điện dung thay đổi theo tỷ lệ 4:1, hyperabrupt là 10:1, super hyperabrupt là 20:1.

Diode varactor có thể được dùng trong các mạch nhân tần số. Xem “Các mạch semiconductor analog thực tế,” Mạch nhân varactor

### 3.12.8 Diode snap

*Diode snap* (snap diode), còn gọi là *diode phục hồi bậc* (step recovery diode), được thiết kế để dùng trong các mạch nhân tần số hệ số cao tới 20 gHz. Khi diode được phân cực thuận, điện tích được tích trữ trong tiếp giáp PN. Điện tích này bị rút ra khi diode bị phân cực ngược. Trong lúc phân cực thuận, diode trông như một nguồn dòng điện trở kháng thấp. Khi đặt điện áp phân cực ngược, nó vẫn trông như một nguồn trở kháng thấp cho tới khi toàn bộ điện tích bị rút hết. Khi đó nó “bật” (snap) sang trạng thái trở kháng cao, gây ra một xung điện áp giàu hài. Một ứng dụng là bộ tạo răng lược (comb generator), tức bộ tạo ra nhiều hài. Các mạch nhân 2x và 4x power vừa phải là một ứng dụng khác.

### 3.12.9 Diode PIN

*Diode PIN* là một diode chuyển mạch nhanh, điện dung thấp. Đừng nhầm diode chuyển mạch PIN với photodiode PIN (trang 153). Diode PIN được chế tạo giống một diode chuyển mạch silicon, có thêm một vùng thuần giữa các lớp của tiếp giáp PN. Điều này tạo ra một vùng nghèo dày hơn, tức lớp cách điện tại tiếp giáp của một diode phân cực ngược. Kết quả là điện dung thấp hơn so với một diode chuyển mạch phân cực ngược.

![](images/p169_1.png)

Hình 3.81: Diode Pin: Mặt cắt căn thẳng với ký hiệu sơ đồ.

Diode PIN được dùng thay cho diode chuyển mạch trong các ứng dụng tần số vô tuyến (radio frequency, RF), ví dụ như công tắc T/R (trang 441). Diode power đa dụng 1n4007 1000 V, 1 A được cho là có thể dùng làm diode chuyển mạch PIN. Định mức điện áp cao của diode này đạt được nhờ có một lớp thuần chia đôi tiếp giáp PN. Lớp thuần này khiến 1n4007 trở thành một diode PIN. Một ứng dụng khác của diode PIN là làm công tắc anten (trang 441) cho một máy thu định hướng.

Diode PIN đóng vai trò điện trở thay đổi được khi điện áp phân cực thuận thay đổi. Một ứng dụng như vậy là bộ suy giảm thay đổi theo điện áp (trang 441). Đặc tính điện dung thấp của diode PIN mở rộng đáp ứng tần số phẳng của bộ suy giảm lên tới tần số vi ba.

### 3.12.10 Diode IMPATT

¡ *(ghi chú: ký tự ¡ ở đầu là lỗi in, đúng là không có)* Diode *IMPact Avalanche Transit Time* (thời gian chuyển tiếp thác lũ va chạm) là một bộ tạo tần số vô tuyến (RF) power cao hoạt động từ 3 tới 100 gHz. Diode IMPATT được chế tạo từ silicon, gallium arsenide, hoặc silicon carbide.

Diode IMPATT được phân cực ngược trên điện áp đánh thủng. Mức pha tạp cao tạo ra một vùng nghèo mỏng. Điện trường cao thu được tăng tốc nhanh các hạt tải, chúng giải phóng các hạt tải khác qua va chạm với mạng tinh thể. Lỗ trống bị quét vào vùng P<sub>+</sub>. Electron trôi về phía các vùng N. Hiệu ứng dây chuyền tạo ra một dòng điện thác lũ tăng lên ngay cả khi điện áp trên tiếp giáp giảm. Các xung dòng điện trễ pha so với đỉnh điện áp trên tiếp giáp. Hiệu ứng “điện trở âm” kết hợp với một mạch cộng hưởng tạo ra dao động ở các mức power cao (cao đối với semiconductor).

![](images/p170_1.png)

Hình 3.82: Diode IMPATT: Mạch dao động và các lớp P và N pha tạp đậm.

Mạch cộng hưởng trong sơ đồ ở Hình 3.82 là mạch tương đương tập trung của một đoạn ống dẫn sóng, nơi diode IMPATT được gắn. Điện áp phân cực ngược DC được đặt qua một cuộn chặn để giữ RF không bị thất thoát vào nguồn phân cực. Đây có thể là một đoạn ống dẫn sóng gọi là bias Tee. Các máy phát RADAR power thấp có thể dùng diode IMPATT làm nguồn power. Chúng quá nhiễu để dùng trong máy thu. [20]

### 3.12.11 Diode Gunn

*Diode, gunn Gunn diode*

*Diode gunn* (gunn diode) chỉ gồm semiconductor loại N (N-type). Vì vậy, nó không phải là một diode thực sự. Hình 3.83 vẽ một lớp N<sup>−</sup> pha tạp nhẹ được bao quanh bởi các lớp N<sup>+</sup> pha tạp đậm. Một điện áp đặt lên diode gunn gallium arsenide loại N (N-type) tạo ra một điện trường mạnh qua lớp N<sup>−</sup> pha tạp nhẹ.

![](images/p170_2.png)

Hình 3.83: Diode Gunn: Mạch dao động và mặt cắt của diode chỉ gồm semiconductor loại N (N-type).

Khi tăng điện áp, sự dẫn điện tăng do các electron trong một vùng dẫn năng lượng thấp. Khi tăng điện áp vượt ngưỡng khoảng 1 V, electron chuyển từ vùng dẫn thấp hơn lên vùng dẫn năng lượng cao hơn, nơi chúng không còn góp phần dẫn điện. Nói cách khác, khi điện áp tăng, dòng điện giảm, tức một tình trạng điện trở âm. Tần số dao động được quyết định bởi thời gian chuyển tiếp của các electron dẫn, tỷ lệ nghịch với độ dày của lớp N<sup>−</sup>.

Tần số có thể được điều khiển ở một mức độ nào đó bằng cách đặt diode gunn vào một mạch cộng hưởng. Mạch tương đương tập trung trong Hình 3.83 thực ra là một đường truyền đồng trục hoặc ống dẫn sóng. Diode gunn gallium arsenide có loại hoạt động từ 10 tới 200 gHz ở power 5 tới 65 mw. Diode Gunn cũng có thể đóng vai trò bộ khuếch đại. [19] [14]

### 3.12.12 Diode Shockley

*Diode Shockley* là một thyristor 4 lớp (4-layer) dùng để kích các thyristor lớn hơn. Nó chỉ dẫn theo một chiều khi được kích bởi một điện áp vượt quá *điện áp vượt ngưỡng* (breakover voltage), khoảng 20 V. Xem “Thyristor,” Diode Shockley. Phiên bản hai chiều được gọi là *diac*. Xem “Thyristor,” DIAC.

### 3.12.13 Diode dòng điện không đổi (Constant-current)

*Diode dòng điện không đổi* (constant-current diode), còn gọi là *diode hạn dòng* (current-limiting diode), hay *diode ổn dòng* (current-regulating diode), làm đúng như tên gọi của nó: nó ổn định dòng điện qua nó ở một mức tối đa nào đó. Diode dòng điện không đổi là phiên bản hai cực của một JFET. Nếu ta cố ép một dòng điện lớn hơn điểm ổn dòng (current-regulation) qua một diode dòng điện không đổi (constant-current), nó chỉ đơn giản “chống lại” bằng cách tăng sụt áp. Nếu ta lắp mạch trong Hình 3.84(a) và vẽ dòng điện diode theo điện áp diode, ta sẽ có một đồ thị lúc đầu tăng rồi chững lại tại điểm ổn dòng như trong Hình 3.84(b).

![](images/p171_1.png)

Hình 3.84: Diode dòng điện không đổi: (a) Mạch thử, (b) đặc tính dòng điện theo điện áp.

Một ứng dụng của diode dòng điện không đổi (constant-current) là tự động giới hạn dòng điện qua LED hoặc diode laser trong một dải điện áp nguồn cấp rộng như trong Hình 3.85.

Dĩ nhiên, điểm ổn định của diode dòng điện không đổi (constant-current) nên được chọn khớp với dòng điện thuận tối ưu của LED hoặc diode laser. Điều này đặc biệt quan trọng với diode laser, không quan trọng bằng với LED, vì LED thông thường có xu hướng chịu được biến động dòng điện thuận tốt hơn.

Một ứng dụng khác là sạc các pin thứ cấp (secondary-cell) nhỏ, nơi dòng điện sạc không đổi cho thời gian sạc dự đoán được. Dĩ nhiên, các dàn pin thứ cấp (secondary-cell) lớn cũng có thể hưởng lợi từ sạc dòng điện không đổi (constant-current), nhưng diode dòng điện không đổi (constant-current) thường là linh kiện rất nhỏ, chỉ ổn định được dòng điện trong dải milliampere.

![](images/p172_1.png)

Hình 3.85: Ứng dụng diode dòng điện không đổi: điều khiển diode laser.

## 3.13 Các công nghệ diode khác

### 3.13.1 Diode SiC

Diode chế tạo từ silicon carbide có khả năng hoạt động ở nhiệt độ cao tới 400<sup>o</sup>C. Đó có thể là trong môi trường nhiệt độ cao: đo ghi giếng dầu dưới lòng giếng, động cơ tuabin khí, động cơ ô tô. Hoặc hoạt động trong môi trường vừa phải ở mức tiêu tán power cao. Các ứng dụng hạt nhân và vũ trụ rất hứa hẹn vì SiC chịu bức xạ tốt gấp 100 lần so với silicon. SiC dẫn nhiệt tốt hơn mọi kim loại. Vì vậy, SiC tản nhiệt tốt hơn silicon. Điện áp đánh thủng là vài kV. Các linh kiện power SiC được kỳ vọng sẽ giảm tổn hao năng lượng điện trong ngành điện lực đi 100 lần.

### 3.13.2 Diode polymer

Diode dựa trên các hợp chất hữu cơ đã được sản xuất bằng các quy trình nhiệt độ thấp. Các polymer dẫn điện giàu lỗ trống và giàu electron có thể được in phun thành từng lớp. Phần lớn nghiên cứu và phát triển là về *LED hữu cơ* (organic LED, OLED). Tuy nhiên, việc phát triển các thẻ RFID (radio frequency identification, nhận dạng bằng tần số vô tuyến) hữu cơ in được, rẻ tiền vẫn đang tiếp diễn. Trong nỗ lực này, một bộ chỉnh lưu hữu cơ pentacene đã hoạt động ở 50 MHz. Chỉnh lưu tới 800 MHz là một mục tiêu phát triển. Một diode *kim loại cách điện kim loại* (metal insulator metal, MIM) rẻ tiền, hoạt động như một mạch xén diode zener mắc ngược đầu nhau (back-to-back), đã được phát triển. Ngoài ra, một linh kiện giống diode xuyên hầm cũng đã được chế tạo.

## 3.14 Model SPICE

Chương trình mô phỏng mạch SPICE cho phép mô hình hoá diode trong mô phỏng mạch. Model diode dựa trên đặc tính của từng linh kiện như được mô tả trong datasheet của sản phẩm và các đặc tính quy trình sản xuất không được liệt kê. Một số thông tin đã được trích từ datasheet 1N4004 trong Hình 3.86.

Câu lệnh diode bắt đầu bằng một tên phần tử diode, tên này phải bắt đầu bằng “d” cộng các ký tự tuỳ chọn. Ví dụ về tên phần tử diode gồm: d1, d2, dtest, da, db, d101. Hai số node chỉ định lần lượt cách nối anode và cathode với các linh kiện khác. Theo sau các số node là một tên model, tham chiếu tới một câu lệnh “.model” phía sau.

![](images/p173_1.png)

Hình 3.86: Trích datasheet 1N4004, theo [6].

Dòng câu lệnh model bắt đầu bằng “.model,” theo sau là tên model khớp với một hoặc nhiều câu lệnh diode. Tiếp theo, một chữ “d” cho biết đang mô hình hoá một diode. Phần còn lại của câu lệnh model là danh sách các tham số diode tuỳ chọn có dạng Parameter-Name=ParameterValue. Không tham số nào được dùng trong Example dưới đây. Example2 có định nghĩa một số tham số. Để xem danh sách các tham số diode, xem Bảng 3.6.

```
 General form:  d[name] [anode] [cathode] [modelname]
                .model ([modelname] d [parmtr1=x] [parmtr2=y] . . .)

 Example:       d1 1 2 mod1
                 .model mod1 d

 Example2:      D2 1 2 Da1N4004
                 .model Da1N4004 D (IS=18.8n RS=0 BV=400 IBV=5.00u CJO=30
M=0.333 N=2)
```

Cách dễ nhất để có model SPICE cũng giống như để có datasheet: tham khảo trang web của nhà sản xuất. Bảng 3.7 liệt kê các tham số model cho một số diode chọn lọc. Một chiến lược dự phòng là tự xây dựng model SPICE từ các tham số liệt kê trên datasheet. Chiến lược thứ ba, không được xét ở đây, là đo đạc một linh kiện thực. Sau đó, tính toán, so sánh và điều chỉnh các tham số SPICE theo kết quả đo.

Nếu các tham số diode không được chỉ định như trong model “Example” ở trên, các tham số sẽ nhận các giá trị mặc định liệt kê trong Bảng 3.6 và Bảng 3.7. Các giá trị mặc định này mô hình hoá diode trong mạch tích hợp. Chúng chắc chắn đủ dùng cho công việc sơ bộ với linh kiện rời. Với công việc khắt khe hơn, hãy dùng model SPICE do nhà sản xuất cung cấp [5], các nhà cung cấp SPICE, và các nguồn khác. [16]

Bảng 3.6: Các tham số SPICE của diode

| **Ký hiệu** | **Tên** | **Tham số** | **Đơn vị** | **Mặc định** |
|---|---|---|---|---|
| I<sub>S</sub> | IS | Dòng điện bão hoà (phương trình diode) | A | 1E-14 |
| R<sub>S</sub> | RS | Điện trở ký sinh (điện trở nối tiếp) | Ω | 0 |
| n | N | Hệ số phát xạ, 1 tới 2 | - | 1 |
| τ<sub>D</sub> | TT | Thời gian chuyển tiếp | s | 0 |
| C<sub>D</sub>(0) | CJO | Điện dung tiếp giáp ở phân cực không (Zero-bias) | F | 0 |
| φ<sub>0</sub> | VJ | Thế tiếp giáp | V | 1 |
| m | M | Hệ số phân bậc tiếp giáp | - | 0.5 |
| - | - | 0.33 với tiếp giáp phân bậc tuyến tính | - | - |
| - | - | 0.5 với tiếp giáp đột ngột | - | - |
| E<sub>g</sub> | EG | Năng lượng kích hoạt: | eV | 1.11 |
| - | - | Si: 1.11 | - | - |
| - | - | Ge: 0.67 | - | - |
| - | - | Schottky: 0.69 | - | - |
| p<sub>i</sub> | XTI | Số mũ nhiệt độ của IS | - | 3.0 |
| - | - | tiếp giáp pn: 3.0 | - | - |
| - | - | Schottky: 2.0 | - | - |
| k<sub>f</sub> | KF | Hệ số nhiễu flicker | - | 0 |
| a<sub>f</sub> | AF | Số mũ nhiễu flicker | - | 1 |
| FC | FC | Hệ số điện dung vùng nghèo khi phân cực thuận | - | 0.5 |
| BV | BV | Điện áp đánh thủng ngược | V | ∞ |
| IBV | IBV | Dòng điện đánh thủng ngược | A | 1E-3 |

Bảng 3.7: Tham số SPICE cho một số diode chọn lọc; sk=schottky Ge=germanium; còn lại là silicon.

| **Linh kiện** | **IS** | **RS** | **N** | **TT** | **CJO** | **M** | **VJ** | **EG** | **XTI** | **BV** | **IBV** |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mặc định | 1E-14 | 0 | 1 | 0 | 0 | 0.5 | 1 | 1.11 | 3 | ∞ | 1m |
| 1N5711 sk | 315n | 2.8 | 2.03 | 1.44n | 2.00p | 0.333 | - | 0.69 | 2 | 70 | 10u |
| 1N5712 sk | 680p | 12 | 1.003 | 50p | 1.0p | 0.5 | 0.6 | 0.69 | 2 | 20 | - |
| 1N34 Ge | 200p | 84m | 2.19 | 144n | 4.82p | 0.333 | 0.75 | 0.67 | - | 60 | 15u |
| 1N4148 | 35p | 64m | 1.24 | 5.0n | 4.0p | 0.285 | 0.6 | - | - | 75 | - |
| 1N3891 | 63n | 9.6m | 2 | 110n | 114p | 0.255 | 0.6 | - | - | 250 | - |
| 10A04 10A | 844n | 2.06m | 2.06 | 4.32u | 277p | 0.333 | - | - | - | 400 | 10u |
| 1N4004 1A | 76.9n | 42.2m | 1.45 | 4.32u | 39.8p | 0.333 | - | - | - | 400 | 5u |
| Datasheet 1N4004 | 18.8n | - | 2 | - | 30p | 0.333 | - | - | - | 400 | 5u |

Nếu không, hãy suy ra một số tham số từ datasheet. Trước tiên chọn một giá trị cho tham số spice N trong khoảng 1 tới 2. Nó cần cho phương trình diode (n). Massobrio [1] tr. 9 khuyên rằng ”.. n, hệ số phát xạ, thường khoảng 2.” Trong Bảng 3.7, ta thấy các bộ chỉnh lưu power 1N3891 (12 A) và 10A04 (10 A) đều dùng khoảng 2. Bốn linh kiện đầu trong bảng không liên quan vì chúng lần lượt là schottky, schottky, germanium và silicon tín hiệu nhỏ. Dòng điện bão hoà IS được suy ra từ phương trình diode, một cặp giá trị (V<sub>D</sub>, I<sub>D</sub>) trên đồ thị ở Hình 3.86, và N=2 (n trong phương trình diode).

I<sub>D</sub> = I<sub>S</sub> (e<sup>V<sub>D</sub>/nV<sub>T</sub></sup> − 1)

V<sub>T</sub> = 26 mV ở 25<sup>o</sup>C n = 2.0 V<sub>D</sub> = 0.925 V ở 1 A theo đồ thị

1 A = I<sub>S</sub> (e<sup>(0.925V )/(2)(26mV )</sup> − 1)

I<sub>S</sub> = 18.8E-9

Các giá trị số IS=18.8n và N=2 được điền vào dòng cuối của Bảng 3.7 để so sánh với model của nhà sản xuất cho 1N4004, vốn khác biệt đáng kể. Tạm thời RS lấy mặc định là 0. Nó sẽ được ước lượng sau. Các tham số tĩnh DC quan trọng là N, IS và RS.

Rashid [15] đề xuất xấp xỉ TT, τ<sub>D</sub>, tức thời gian chuyển tiếp, từ điện tích tích trữ khi phục hồi ngược Q<sub>RR</sub>, một tham số datasheet (không có trên datasheet của ta), và I<sub>F</sub> , dòng điện thuận.

I<sub>D</sub> = I<sub>S</sub> (e<sup>V<sub>D</sub>/nV<sub>T</sub></sup> − 1)

τ<sub>D</sub> = Q<sub>RR</sub>/I<sub>F</sub>

Ta lấy giá trị mặc định TT=0 vì thiếu Q<sub>RR</sub>. Dù vậy, cũng hợp lý nếu lấy TT của một bộ chỉnh lưu tương tự như 10A04 là 4.32u. TT của 1N3891 không phải là lựa chọn hợp lệ vì nó là bộ chỉnh lưu phục hồi nhanh. CJO, điện dung tiếp giáp ở phân cực không, được ước lượng từ đồ thị V<sub>R</sub> theo C<sub>J</sub> trong Hình 3.86. Điện dung ở điện áp gần không nhất trên đồ thị là 30 pF ở 1 V. Nếu mô phỏng đáp ứng quá độ tốc độ cao, như trong các nguồn cấp ổn áp chuyển mạch, phải cung cấp các tham số TT và CJO.

Hệ số phân bậc tiếp giáp M liên quan tới phân bố pha tạp của tiếp giáp. Đây không phải là một mục trên datasheet. Giá trị mặc định là 0.5 cho tiếp giáp đột ngột. Ta chọn M=0.333, tương ứng với tiếp giáp phân bậc tuyến tính. Các bộ chỉnh lưu power trong Bảng 3.7 dùng giá trị M thấp hơn 0.5.

Ta lấy giá trị mặc định cho VJ và EG. Có nhiều diode dùng VJ=0.6 hơn so với những gì thể hiện trong Bảng 3.7. Tuy nhiên, bộ chỉnh lưu 10A04 dùng giá trị mặc định, và ta dùng giá trị đó cho model 1N4004 của ta (Da1N4001 trong Bảng 3.6 *(ghi chú: đúng là Da1N4004 trong Bảng 3.8)*). Hãy dùng giá trị mặc định EG=1.11 cho diode và bộ chỉnh lưu silicon. Bảng 3.6 liệt kê các giá trị cho diode schottky và germanium. Lấy XTI=3, hệ số nhiệt độ của IS mặc định cho linh kiện silicon. Xem Bảng 3.6 để biết XTI cho diode schottky.

Datasheet rút gọn, Hình 3.86, ghi I<sub>R</sub> = 5 µA @ V<sub>R</sub> = 400 V, lần lượt tương ứng với IBV=5u và BV=400. Các tham số SPICE của 1n4004 suy ra từ datasheet được liệt kê ở dòng cuối của Bảng 3.7 để so sánh với model của nhà sản xuất liệt kê ngay trên nó. BV chỉ cần thiết nếu mô phỏng vượt quá điện áp đánh thủng ngược của diode, như trường hợp diode zener. IBV, dòng điện đánh thủng ngược, thường được bỏ qua, nhưng có thể điền nếu có cung cấp BV.

Hình 3.87 vẽ một mạch để so sánh model của nhà sản xuất, model suy ra từ datasheet, và model mặc định dùng các tham số mặc định. Ba nguồn 0 V giả là cần thiết để đo dòng điện diode. Nguồn 1 V được quét từ 0 tới 1.4 V với bước 0.2 mV. Xem câu lệnh .DC trong netlist ở Bảng 3.8. DI1N4004 là model diode của nhà sản xuất, Da1N4004 là model diode do ta suy ra.

![](images/p176_1.png)

Hình 3.87: Mạch SPICE để so sánh model của nhà sản xuất (D1), model tính từ datasheet (D2), và model mặc định (D3).

Ta so sánh ba model trong Hình 3.88 và với dữ liệu đồ thị datasheet trong Bảng 3.9. VD là điện áp diode so với các dòng điện diode của model nhà sản xuất, model tính từ datasheet của ta và model diode mặc định. Cột cuối “1N4004 graph” lấy từ đường cong điện áp theo dòng điện của datasheet trong Hình 3.86, đường mà ta cố gắng khớp theo. So sánh dòng điện của ba model với cột cuối cho thấy model mặc định tốt ở dòng điện thấp, model của nhà sản xuất tốt ở dòng điện cao, và model tính từ datasheet của ta là tốt nhất cho tới 1 A. Sự khớp gần như hoàn hảo ở 1 A vì phép tính IS dựa trên điện áp diode ở 1 A. Model của ta cho dòng điện lớn hơn thực tế rất nhiều khi trên 1 A.

Bảng 3.8: Các tham số netlist SPICE: (D1) DI1N4004 model của nhà sản xuất, (D2) Da1N40004 *(ghi chú: đúng là Da1N4004)* suy ra từ datasheet, (D3) model diode mặc định.

```
*SPICE circuit <03468.eps> from XCircuit v3.20
D1 1 5 DI1N4004
V1 5 0 0
D2 1 3 Da1N4004
V2 3 0 0
D3 1 4 Default
V3 4 0 0
V4 1 0 1
.DC V4 0 1400mV 0.2m
.model Da1N4004 D (IS=18.8n RS=0      BV=400 IBV=5.00u CJO=30
+M=0.333   N=2.0  TT=0)
.MODEL DI1N4004 D (IS=76.9n RS=42.0m  BV=400 IBV=5.00u CJO=39.8p
+M=0.333 N=1.45 TT=4.32u)
.MODEL Default D
.end
```

![](images/p177_1.png)

Hình 3.88: Lần thử thứ nhất với model nhà sản xuất, model tính từ datasheet, và model mặc định.

Giải pháp là tăng RS từ giá trị mặc định RS=0. Đổi RS từ 0 thành 8m trong model datasheet làm đường cong cắt 10 A (không vẽ) ở cùng điện áp với model của nhà sản xuất. Tăng RS lên 28.6m dịch đường cong sang phải thêm nữa như trong Hình 3.89. Việc này giúp model datasheet của ta khớp hơn với đồ thị datasheet (Hình 3.86). Bảng 3.10 cho thấy dòng điện 1.224470e+01 A ở 1.4 V khớp với đồ thị ở 12 A. Tuy nhiên, dòng điện ở 0.925 V đã giảm từ 1.096870e+00 ở trên xuống 7.318536e-01.

Bảng 3.9: So sánh model nhà sản xuất, model tính từ datasheet, và model mặc định với đồ thị V theo I trong datasheet 1N4004.

```
                     model        model       model      1N4004
index    VD         manufacturer   datasheet    default      graph
3500  7.000000e-01  1.612924e+00  1.416211e-02  5.674683e-03  0.01
4001  8.002000e-01  3.346832e+00  9.825960e-02  2.731709e-01  0.13
4500  9.000000e-01  5.310740e+00  6.764928e-01  1.294824e+01  0.7
4625  9.250000e-01  5.823654e+00  1.096870e+00  3.404037e+01  1.0
5000  1.000000e-00  7.395953e+00  4.675526e+00  6.185078e+02  2.0
5500  1.100000e+00  9.548779e+00  3.231452e+01  2.954471e+04  3.3
6000  1.200000e+00  1.174489e+01  2.233392e+02  1.411283e+06  5.3
6500  1.300000e+00  1.397087e+01  1.543591e+03  6.741379e+07  8.0
7000  1.400000e+00  1.621861e+01  1.066840e+04  3.220203e+09 12.0
```

![](images/p178_1.png)

Hình 3.89: Lần thử thứ hai để cải thiện model tính từ datasheet so với model nhà sản xuất và model mặc định.

Bài tập đề nghị cho người đọc: giảm N để dòng điện tại VD=0.925 V trở lại 1 A. Việc này có thể làm tăng dòng điện (12.2 A) tại VD=1.4 V, đòi hỏi tăng RS để giảm dòng điện về 12 A.

Bảng 3.10: Đổi câu lệnh model Da1N4004 từ RS=0 thành RS=28.6m làm giảm dòng điện tại VD=1.4 V xuống 12.2 A.

```
.model Da1N4004 D (IS=18.8n RS=28.6m  BV=400 IBV=5.00u CJO=30
+M=0.333   N=2.0  TT=0)
                        model            model           1N4001
index      VD           manufacturer     datasheet        graph
3505    7.010000e-01    1.628276e+00    1.432463e-02      0.01
4000    8.000000e-01    3.343072e+00    9.297594e-02      0.13
4500    9.000000e-01    5.310740e+00    5.102139e-01      0.7
4625    9.250000e-01    5.823654e+00    7.318536e-01      1.0
5000    1.000000e-00    7.395953e+00    1.763520e+00      2.0
5500    1.100000e+00    9.548779e+00    3.848553e+00      3.3
6000    1.200000e+00    1.174489e+01    6.419621e+00      5.3
6500    1.300000e+00    1.397087e+01    9.254581e+00      8.0
7000    1.400000e+00    1.621861e+01    1.224470e+01     12.
```

**Diode zener:** Có hai cách mô hình hoá diode zener: đặt tham số BV bằng điện áp zener trong câu lệnh model, hoặc mô hình hoá zener bằng một subcircuit chứa một mạch ghim diode đặt ở điện áp zener. Một ví dụ của cách thứ nhất đặt điện áp đánh thủng BV bằng 15 cho model diode zener 15 V 1n4469 (IBV tuỳ chọn):

```
.model D1N4469 D ( BV=15 IBV=17m )
```

Cách thứ hai mô hình hoá zener bằng một subcircuit. Mạch ghim D1 và VZ trong Hình 3.90 mô hình hoá điện áp đánh thủng ngược 15 V của diode zener 1N4477A. Diode DR đảm nhận sự dẫn thuận của zener trong subcircuit.

![](images/p179_1.png)

```
.SUBCKT DI-1N4744A
1 2
* Terminals A K
D1 1 2 DF
DZ 3 1 DR
VZ 2 3 13.7
.MODEL DF D (
IS=27.5p RS=0.620
N=1.10
+ CJO=78.3p
VJ=1.00 M=0.330
TT=50.1n )
.MODEL DR D (
IS=5.49f RS=0.804
N=1.77 )
.ENDS
```

Hình 3.90: Subcircuit diode zener dùng mạch ghim (D1 và VZ) để mô hình hoá zener.

**Diode xuyên hầm:** Có thể mô hình hoá diode xuyên hầm bằng một cặp transistor hiệu ứng trường (JFET) trong một subcircuit SPICE. [11] Tài liệu tham khảo này cũng có trình bày một mạch dao động.

**Diode Gunn:** Diode Gunn cũng có thể được mô hình hoá bằng một cặp JFET. [12] Tài liệu tham khảo này trình bày một mạch dao động hồi phục (relaxation) vi ba.

- **ÔN TẬP:**
- Diode được mô tả trong SPICE bằng một câu lệnh linh kiện diode tham chiếu tới câu lệnh .model. Câu lệnh .model chứa các tham số mô tả diode. Nếu không cung cấp tham số, model sẽ nhận các giá trị mặc định.
- Các tham số tĩnh DC gồm N, IS và RS. Các tham số đánh thủng ngược: BV, IBV.
- Thời gian động chính xác cần các tham số TT và CJO
- Rất nên dùng các model do nhà sản xuất cung cấp.

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Jered Wierzbicki** (tháng 12 năm 2002): Chỉ ra lỗi trong phương trình diode – hằng số Boltzmann bị ghi sai.

## Tài liệu tham khảo

[1] Paolo Antognetti, Giuseppe Massobrio “Semiconductor Device Modeling with SPICE,” ISBN 0-07-002107-4, 1988

[2] ATCO Newsletter, Volume 14 No. 1, January 1997 at `http://www.atco.tv/homepage/vol14_1.pdf`

[3] D.A. Brunner, et al,, “A Cockcroft-Walton Base for the FEU84-3 Photomultiplier Tube,” Department of Physics, Indiana University, Bloomington, Indiana 47405 January 1998, at `http://dustbunny.physics.indiana.edu/˜paul/cwbase/`

[4] Brenton Burnet, “The Basic Physics and Design of III-V Multijunction Solar,” NREL, at `photochemistry.epfl.ch/EDEY/NREL.pdf`

[5] Diodes Incorporated `http://www.diodes.com/products/spicemodels/index.php`

[6] Diodes Incorporated, “1N4001/L - 1N4007/l, 1.0A rectifier,” at `http://www.diodes.com/datasheets/ds28002.pdf`

[7] “Solar firm gains $30 million in funding,” EE Times, 07/12/2007 at `http://www.eetimes.com/news/latest/showArticle.jhtml?articleID=201001129`

[8] Christiana Honsberg, Stuart Bowden, “Photovoltaics CDROM,” at `http://www.udel.edu/igert/pvcdrom/`

[9] R. R. King, et. al., “40% efficient metamorphic GaInP/GaInAs/Ge multijunction solar cells”, Applied Physics Letters, 90, 183516 (2007) , at `http://scitation.aip.org/getabs/servlet/GetabsServlet?prog=normal&id=APPLAB000090000018183516000001&idtype=cvips&gifs=yes`

[10] Kim W Mitchell, “Method of making a thin film cadmium telluride solar cell,” United States Patent 4734381,`http://www.freepatentsonline.com/4734381.html`

[11] Karl H. Muller “RF/Microwave Analysis” Intusoft Newsletter #51, November 1997, at `http://www.intusoft.com/nlhtm/nl51.htm`

[12] “A Gunn Diode Relaxation Oscillator,” Intusoft Newsletter #52, February 1998, at `http://www.intusoft.com/nlhtm/nl52.htm`

[13] OAK Solar., “Technical LED’s LED color chart,” at `http://www.oksolar.com/led/led_color_chart.htm`

[14] Ian Poole, “Summary of the Gunn Diode,” at `http://www.radio-electronics.com/nfo/data/semicond/gunndiode/gunndiode.php`

[15] Muhammad H. Rashid, “SPICE for Power Electronics and Electric Power,” ISBN 0-13-030420-4, 1993

[16] “SPICE model index,” V2.16 30-Nov-05, at `http://homepages.which.net/˜paul.hills/Circuits/Spice/ModelIndex.html`

[17] Neil Thomas, “Advancing CIGS Solar Cell Manufacturing Technology,” April 6, 2007 at `http://www.renewableenergyaccess.com/rea/news/story?id=48033&src=rss`

[18] P.J. Verlinden, Sinton, K. Wickham, R.M. Swanson Crane, “BACKSIDE-CONTACT SILICON SOLAR CELLS WITH IMPROVED EFFICIENCY.” at `http://www.sunpowercorp.com/techpapers/EPSEC97.pdf`

[19] Christian Wolff, “Radar Principles,” Radar components, Gunn diodes at at `http://www.radartutorial.eu/17.bauteile/bt12.en.htm`

[20] L. Yuan, M. R. Melloch, J. A. Cooper, K. J. Webb,“Silicon Carbide IMPATT Oscillators for High-Power Microwave and Millimeter-Wave Generation,” IEEE/Cornell Conference on Advanced Concepts in High Speed Semiconductor Devices and Circuits, Ithaca, NY, August 7-9, 2000. at `http://www.ecn.purdue.edu/WBG/Device_Research/IMPATT_Diodes/Index.html`

[21] Alan Seabaugh, Zhaoming HU, Qingmin LIU, David Rink, Jinli Wang, “Silicon Based Tunnel Diodes and Integrated Circuits,” at `http://www.nd.edu/˜nano/0a1003QFDpaper_v1.pdf`

[22] S. M. Sze, G. Gibbons, “Avalanche breakdown voltages of abrupt and linearly graded p-n junctions in Ge, Si, GaAs, and Ga P,” Appl. Phys. Lett., 8, 111 (1966).

[23] Lisa Zyga, “40% efficient solar cells to be used for solar electricity”, PhysOrgForum, at `http://www.physorg.com/news99904887.html`
