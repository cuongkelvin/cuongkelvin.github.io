# Chương 12: THANH GHI DỊCH (SHIFT REGISTERS)

**Tác giả gốc: Dennis Crunkilton**

## 12.1 Giới thiệu

Thanh ghi dịch, giống như bộ đếm, là một dạng *logic tuần tự*. Logic tuần tự, khác với logic tổ hợp, không chỉ bị ảnh hưởng bởi các đầu vào hiện tại mà còn bởi lịch sử trước đó. Nói cách khác, logic tuần tự ghi nhớ các sự kiện đã qua.

Thanh ghi dịch tạo ra một độ trễ rời rạc của một tín hiệu hay dạng sóng digital. Một dạng sóng được đồng bộ với *clock*, một sóng vuông lặp lại, bị trễ đi **”n”** thời điểm clock rời rạc, trong đó **”n”** là số tầng của thanh ghi dịch. Như vậy, một thanh ghi dịch bốn tầng làm trễ ”data in” (dữ liệu vào) bốn clock tới ”data out” (dữ liệu ra). Các tầng trong thanh ghi dịch là các *tầng trễ*, thường là Flip-Flops loại **”D”** hoặc Flip-flops loại **”JK”**.

Trước đây, các thanh ghi dịch rất dài (vài trăm tầng) được dùng làm memory digital. Ứng dụng đã lỗi thời này gợi nhớ đến các đường trễ thuỷ ngân âm học được dùng làm memory máy tính thời kỳ đầu.

Truyền dữ liệu nối tiếp, qua khoảng cách từ vài mét tới vài kilômét, dùng thanh ghi dịch để chuyển dữ liệu song song sang dạng nối tiếp. Truyền thông dữ liệu nối tiếp thay nhiều dây dữ liệu song song chậm bằng một mạch nối tiếp tốc độ cao duy nhất.

Dữ liệu nối tiếp qua các khoảng cách ngắn hơn, cỡ vài chục centimét, dùng thanh ghi dịch để đưa dữ liệu vào và ra khỏi vi xử lý. Nhiều thiết bị ngoại vi, bao gồm bộ chuyển đổi analog sang digital, bộ chuyển đổi digital sang analog, bộ điều khiển hiển thị và memory, dùng thanh ghi dịch để giảm lượng dây nối trên bảng mạch.

Một số mạch bộ đếm chuyên dụng thực ra dùng thanh ghi dịch để tạo các dạng sóng lặp lại. Các thanh ghi dịch dài hơn, nhờ hồi tiếp, tạo ra các khuôn mẫu dài đến mức trông giống nhiễu ngẫu nhiên, *giả nhiễu* (*pseudo-noise*).

Các thanh ghi dịch cơ bản được phân loại theo cấu trúc như sau:

- Vào nối tiếp/ra nối tiếp (Serial-in/serial-out)
- Vào song song/ra nối tiếp (Parallel-in/serial-out)
- Vào nối tiếp/ra song song (Serial-in/parallel-out)
- Vạn năng vào song song/ra song song (parallel-in/parallel-out)
- Bộ đếm vòng (Ring counter)

![](images/p357_1.png)

Ở trên, ta trình bày sơ đồ khối của một thanh ghi dịch vào nối tiếp/ra nối tiếp (serial-in/serial-out), dài bốn tầng (4-stages). Dữ liệu ở đầu vào sẽ bị trễ bốn chu kỳ clock từ đầu vào tới đầu ra của thanh ghi dịch.

Dữ liệu ở ”data in”, ở trên, sẽ có mặt ở đầu ra tầng **A** sau xung clock đầu tiên. Sau xung thứ hai, dữ liệu tầng **A** được chuyển tới đầu ra tầng **B**, và ”data in” được chuyển tới đầu ra tầng **A**. Sau clock thứ ba, tầng **C** được thay bằng tầng **B**; tầng **B** được thay bằng tầng **A**; và tầng A được thay bằng ”data in”. Sau clock thứ tư, dữ liệu ban đầu có ở ”data in” nằm ở tầng **D**, ”output” (đầu ra). Dữ liệu ”vào trước” (”first in”) là ”ra trước” (”first out”) khi nó được dịch từ ”data in” tới ”data out”.

![](images/p358_1.png)

Dữ liệu được nạp vào tất cả các tầng cùng một lúc của một thanh ghi dịch vào song song/ra nối tiếp (parallel-in/serial-out). Sau đó dữ liệu được dịch ra qua ”data out” bởi các xung clock. Vì ở trên trình bày một thanh ghi dịch bốn tầng (4- stage), cần bốn xung clock để dịch ra hết dữ liệu. Trong sơ đồ trên, dữ liệu tầng **D** sẽ có mặt ở ”data out” cho đến xung clock đầu tiên; dữ liệu tầng **C** sẽ có mặt ở ”data out” giữa clock thứ nhất và xung clock thứ hai; dữ liệu tầng **B** sẽ có mặt giữa clock thứ hai và clock thứ ba; và dữ liệu tầng **A** sẽ có mặt giữa clock thứ ba và clock thứ tư. Sau xung clock thứ tư và từ đó trở đi, các bit liên tiếp của ”data in” sẽ xuất hiện ở ”data out” của thanh ghi dịch sau một độ trễ bốn xung clock.

Nếu nối bốn switch vào D<sub>A</sub> tới D<sub>D</sub>, trạng thái của chúng có thể được đọc vào một vi xử lý chỉ dùng một chân dữ liệu và một chân clock. Vì thêm switch sẽ không cần thêm chân nào, cách tiếp cận này có vẻ hấp dẫn khi có nhiều đầu vào.

![](images/p358_2.png)

Ở trên, bốn bit dữ liệu sẽ được dịch vào từ ”data in” bởi bốn xung clock và có sẵn ở Q<sub>A</sub> tới Q<sub>D</sub> để điều khiển mạch bên ngoài như LED, đèn, mạch điều khiển relay và còi.

Sau clock đầu tiên, dữ liệu ở ”data in” xuất hiện ở Q<sub>A</sub>. Sau clock thứ hai, dữ liệu Q<sub>A</sub> cũ xuất hiện ở Q<sub>B</sub>; Q<sub>A</sub> nhận dữ liệu tiếp theo từ ”data in”. Sau clock thứ ba, dữ liệu Q<sub>B</sub> nằm ở Q<sub>C</sub> . Sau clock thứ tư, dữ liệu Q<sub>C</sub> nằm ở Q<sub>D</sub>. Tầng này chứa dữ liệu có mặt đầu tiên ở ”data in”. Lúc này thanh ghi dịch sẽ chứa bốn bit dữ liệu.

![](images/p359_1.png)

Một thanh ghi dịch vào song song/ra song song (parallel-in/parallel-out) kết hợp chức năng của thanh ghi dịch vào song song, ra nối tiếp (parallel-in, serial-out) với chức năng của thanh ghi dịch vào nối tiếp, ra song song (serial-in, parallel-out) để cho ra thanh ghi dịch vạn năng. Bộ dịch ”làm được mọi thứ” này có cái giá của nó – số chân I/O (Input/Output, vào/ra) tăng lên có thể làm giảm số tầng có thể đóng gói được.

Dữ liệu đưa vào D<sub>A</sub> tới D<sub>D</sub> được nạp song song vào các thanh ghi. Dữ liệu này ở Q<sub>A</sub> tới Q<sub>D</sub> có thể được dịch đi một số lần bằng số xung đưa vào đầu vào clock. Dữ liệu đã dịch có sẵn ở Q<sub>A</sub> tới Q<sub>D</sub>. Đầu vào ”mode” (chế độ), có thể gồm nhiều hơn một đầu vào, điều khiển việc nạp song song dữ liệu từ D<sub>A</sub> tới D<sub>D</sub>, việc dịch dữ liệu, và chiều dịch. Có những thanh ghi dịch sẽ dịch dữ liệu sang trái hoặc sang phải.

![](images/p359_2.png)

Nếu đầu ra nối tiếp của một thanh ghi dịch được nối vào đầu vào nối tiếp, dữ liệu có thể được dịch vòng quanh mãi mãi chừng nào còn có xung clock. Nếu đầu ra được đảo trước khi được hồi tiếp như trình bày ở trên, ta không phải lo về việc nạp dữ liệu ban đầu vào ”bộ đếm vòng” (”ring counter”).

## 12.2 Thanh ghi dịch vào nối tiếp/ra nối tiếp (Serial-in/serial-out)

Thanh ghi dịch vào nối tiếp, ra nối tiếp (Serial-in, serial-out) làm trễ dữ liệu một thời điểm clock cho mỗi tầng. Chúng sẽ lưu một bit dữ liệu cho mỗi thanh ghi. Một thanh ghi dịch vào nối tiếp, ra nối tiếp (serial-in, serial-out) có thể dài từ một tới 64 bit, dài hơn nếu các thanh ghi hay các vỏ IC được mắc nối tầng.

Dưới đây là một thanh ghi dịch một tầng nhận dữ liệu không được đồng bộ với clock của thanh ghi. ”Data in” ở chân **D** của **D FF** (Flip-Flop) không đổi mức khi clock chuyển từ thấp lên cao. Ta có thể muốn đồng bộ dữ liệu với một clock toàn hệ thống trên bảng mạch để cải thiện độ tin cậy của mạch logic digital.

![](images/p360_1.png)

Điểm hiển nhiên (so với hình dưới) được minh hoạ ở trên là bất kỳ ”data in” nào có mặt ở chân **D** của FF loại **D** đều được chuyển từ D tới đầu ra Q tại thời điểm clock. Vì thanh ghi dịch ví dụ của ta dùng các phần tử lưu trữ nhạy theo sườn dương, đầu ra **Q** đi theo đầu vào **D** khi clock chuyển từ thấp lên cao như các mũi tên hướng lên trên sơ đồ trên cho thấy. Không có nghi ngờ gì về mức logic có mặt tại thời điểm clock vì dữ liệu ổn định từ rất lâu trước và sau sườn clock. Điều này hiếm khi đúng trong các thanh ghi dịch nhiều tầng (multi-stage). Nhưng đây là một ví dụ dễ để bắt đầu. Ta chỉ quan tâm đến sườn clock dương, từ thấp lên cao. Có thể bỏ qua sườn xuống. Rất dễ thấy **Q** đi theo **D** tại thời điểm clock ở trên. Hãy so sánh điều này với sơ đồ dưới đây, nơi ”data in” có vẻ thay đổi cùng với sườn clock dương.

![](images/p360_2.png)

Vì ”data in” có vẻ thay đổi tại thời điểm clock t<sub>1</sub> ở trên, FF loại **D** thấy gì tại thời điểm clock? Câu trả lời ngắn gọn, đơn giản hoá quá mức là nó thấy dữ liệu đã có mặt ở **D** trước clock. Đó là thứ được chuyển tới **Q** tại thời điểm clock t<sub>1</sub>. Dạng sóng đúng là Q<sub>C</sub>. Tại t<sub>1</sub>, Q về không nếu nó chưa ở không. Thanh ghi **D** không thấy số một cho đến thời điểm t<sub>2</sub>, lúc đó Q lên cao.

![](images/p361_1.png)

Vì dữ liệu có mặt ở **D**, ở trên, được clock tới **Q** tại thời điểm clock, và **Q** không thể thay đổi cho đến thời điểm clock tiếp theo, FF **D** làm trễ dữ liệu một chu kỳ clock, với điều kiện dữ liệu đã được đồng bộ với clock. Dạng sóng Q<sub>A</sub> giống ”data in” với độ trễ một chu kỳ clock.

Sau đây là cái nhìn chi tiết hơn về những gì đầu vào của Flip-Flop loại **D** thấy tại thời điểm clock. Hãy tham khảo hình dưới. Vì ”data in” có vẻ thay đổi tại thời điểm clock (ở trên), ta cần thêm thông tin để xác định FF **D** thấy gì. Nếu ”data in” đến từ một tầng thanh ghi dịch khác, một FF loại **D** cùng loại khác, ta có thể rút ra vài kết luận dựa trên thông tin *datasheet* (*data sheet*). Các nhà sản xuất logic digital cung cấp thông tin về linh kiện của họ trong datasheet, trước đây chỉ có trong một bộ sưu tập gọi là *data book* (sổ tay dữ liệu). Data book vẫn còn có; tuy nhiên, website của nhà sản xuất là nguồn hiện đại.

![](images/p361_2.png)

Dữ liệu sau được trích từ datasheet CD4006b cho hoạt động ở 5V<sub>DC</sub>, dùng làm ví dụ để minh hoạ việc định thời.

```
(http://focus.ti.com/docs/prod/folders/print/cd4006b.html)
```

- t<sub>S</sub> =100ns
- t<sub>H</sub> =60ns
- t<sub>P</sub> =200-400ns typ/max

t<sub>S</sub> là *thời gian thiết lập* (*setup time*), thời gian dữ liệu phải có mặt trước thời điểm clock. Trong trường hợp này, dữ liệu phải có mặt ở **D** 100ns trước clock. Hơn nữa, dữ liệu phải được giữ trong *thời gian giữ* (*hold time*) t<sub>H</sub>=60ns sau thời điểm clock. Hai điều kiện này phải được thoả để clock dữ liệu từ **D** tới **Q** của Flip-Flop một cách tin cậy.

Không có vấn đề gì trong việc đáp ứng thời gian thiết lập 60ns vì dữ liệu ở **D** đã có mặt ở đó trong suốt chu kỳ clock trước nếu nó đến từ một tầng thanh ghi dịch khác. Ví dụ, ở tần số clock 1 Mhz, chu kỳ clock là 1000 µs, thừa thời gian. Dữ liệu thực tế sẽ có mặt 1000µs trước clock, lớn hơn nhiều so với t<sub>S</sub> tối thiểu cần thiết là 60ns.

Thời gian giữ t<sub>H</sub>=60ns được đáp ứng vì D nối với Q của một tầng khác không thể thay đổi nhanh hơn độ trễ lan truyền của tầng trước t<sub>P</sub> =200ns. Thời gian giữ được đáp ứng chừng nào độ trễ lan truyền của FF **D** trước đó lớn hơn thời gian giữ. Dữ liệu ở **D** được điều khiển bởi **Q** của một tầng khác sẽ không thay đổi nhanh hơn 200ns đối với CD4006b.

Tóm lại, đầu ra **Q** đi theo đầu vào D gần như tại thời điểm clock nếu các Flip-Flops được mắc nối tầng thành một thanh ghi dịch nhiều tầng (multi-stage).

![](images/p362_1.png)

Ba Flip-Flops loại **D** được mắc nối tầng Q tới D và các clock được nối song song để tạo thành một thanh ghi dịch ba tầng ở trên.

![](images/p362_2.png)

Các FF loại **JK** mắc nối tầng Q tới J, Q’ tới K với các clock nối song song để cho ra một dạng thay thế của thanh ghi dịch ở trên.

Một thanh ghi dịch vào nối tiếp/ra nối tiếp (serial-in/serial-out) có một đầu vào clock, một đầu vào dữ liệu, và một đầu ra dữ liệu từ tầng cuối cùng. Nói chung, các đầu ra tầng khác không có sẵn. Nếu không, nó sẽ là một thanh ghi dịch vào nối tiếp, ra song song (serial-in, parallel-out)..

Các dạng sóng dưới đây áp dụng cho cả hai phiên bản trước của thanh ghi dịch vào nối tiếp, ra nối tiếp (serial-in, serial-out). Ba cặp mũi tên cho thấy một thanh ghi dịch ba tầng lưu tạm ba bit (3-bits) dữ liệu và làm trễ nó ba chu kỳ clock từ đầu vào tới đầu ra.

![](images/p363_1.png)

Tại thời điểm clock t<sub>1</sub>, một ”data in” bằng **0** được clock từ **D** tới **Q** của cả ba tầng. Cụ thể, **D** của tầng **A** thấy một logic **0**, được clock tới Q<sub>A</sub>, nơi nó ở lại cho đến thời điểm t<sub>2</sub>.

Tại thời điểm clock t<sub>2</sub>, một ”data in” bằng **1** được clock từ **D** tới Q<sub>A</sub>. Ở các tầng **B** và **C**, một số **0** được đưa từ các tầng trước được clock tới Q<sub>B</sub> và Q<sub>C</sub>.

Tại thời điểm clock t<sub>3</sub>, một ”data in” bằng **0** được clock từ **D** tới Q<sub>A</sub>. Q<sub>A</sub> xuống thấp và giữ thấp trong các clock còn lại do ”data in” bằng **0**. Q<sub>B</sub> lên cao tại t<sub>3</sub> do số **1** từ tầng trước. Q<sub>C</sub> vẫn thấp sau t<sub>3</sub> do mức thấp từ tầng trước.

Cuối cùng Q<sub>C</sub> lên cao tại clock t<sub>4</sub> do mức cao được đưa vào **D** từ tầng trước Q<sub>B</sub>. Tất cả các tầng trước đó đã được dịch các số **0** vào. Và, sau xung clock tiếp theo tại t<sub>5</sub>, mọi logic **1** sẽ đã được dịch ra hết, thay bằng các số **0**

### 12.2.1 Các linh kiện vào nối tiếp/ra nối tiếp (Serial-in/serial-out)

Ta sẽ xem kỹ hơn các linh kiện sau có sẵn dưới dạng mạch tích hợp, do Texas Instruments cung cấp. Để có datasheet đầy đủ của linh kiện, hãy theo các liên kết.

- CD4006b thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) 18-bit<br>`(http://focus.ti.com/docs/prod/folders/print/cd4006b.html)`
- CD4031b thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) 64-bit<br>`(http://focus.ti.com/docs/prod/folders/print/cd4031b.html)`
- CD4517b hai thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) 64-bit<br>`(http://focus.ti.com/docs/prod/folders/print/cd4517b.html)`

Các thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) sau đây là linh kiện thuộc họ *CMOS* (Complementary Metal Oxide Semiconductor) series 4000. Vì vậy, chúng sẽ chấp nhận V<sub>DD</sub>, nguồn cấp dương, từ ba volt (3-Volts) tới mười lăm volt (15-Volts). Chân V<sub>SS</sub> được nối đất. Tần số tối đa của clock dịch, thay đổi theo V<sub>DD</sub>, là vài megahertz. Xem datasheet đầy đủ để biết chi tiết.

![](images/p364_1.png)

CD4006b 18-bit gồm hai tầng bốn bit (4-bits) và hai tầng năm bit (5-bits) nữa với một đầu ra trích ở bit thứ tư (4-bits). Như vậy, các tầng năm bit (5-bit) có thể được dùng như thanh ghi dịch bốn bit (4-bit). Để có một thanh ghi dịch 18-bit đầy đủ, đầu ra của một thanh ghi dịch phải được mắc nối tầng vào đầu vào của thanh ghi khác và cứ thế cho đến khi tất cả các tầng tạo thành một thanh ghi dịch duy nhất như trình bày dưới đây.

![](images/p364_2.png)

Một thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) 64-bit CD4031 được trình bày dưới đây. Một số chân không được nối (nc). Cả Q lẫn Q’ đều có sẵn từ tầng thứ 64, cụ thể là Q<sub>64</sub> và Q’<sub>64</sub>. Cũng có một Q<sub>64</sub> ”delayed” (bị trễ) từ một nửa tầng, bị trễ nửa chu kỳ clock. Một tính năng chính là bộ chọn dữ liệu nằm ở đầu vào dữ liệu của thanh ghi dịch.

![](images/p365_1.png)

”Mode control” (điều khiển chế độ) chọn giữa hai đầu vào: data 1 và data 2. Nếu ”mode control” ở mức cao, dữ liệu sẽ được chọn từ ”data 2” để đưa vào thanh ghi dịch. Trong trường hợp ”mode control” ở logic thấp, ”data 1” được chọn. Các ví dụ về điều này được trình bày trong hai hình dưới.

![](images/p366_1.png)

”Data 2” ở trên được nối vào đầu ra Q<sub>64</sub> của thanh ghi dịch. Khi ”mode control” ở mức cao, đầu ra Q<sub>64</sub> được đưa trở lại đầu vào dữ liệu D của bộ dịch. Dữ liệu sẽ *tuần hoàn* (*recirculate*) từ đầu ra về đầu vào. Dữ liệu sẽ lặp lại mỗi 64 xung clock như trình bày ở trên. Câu hỏi đặt ra là ngay từ đầu, khuôn mẫu dữ liệu này đã vào thanh ghi dịch bằng cách nào?

![](images/p366_2.png)

Khi ”mode control” ở mức thấp, ”data 1” của CD4031 được chọn để đưa vào bộ dịch. Đầu ra Q<sub>64</sub> không được tuần hoàn vì cổng chọn dữ liệu phía dưới bị *vô hiệu hoá*. Khi nói bị vô hiệu hoá, ý ta là logic thấp ”mode select” được đảo hai lần thành mức thấp ở cổng NAND phía dưới ngăn nó cho bất kỳ tín hiệu nào trên chân dưới (data 2) đi tới đầu ra cổng. Như vậy, nó bị vô hiệu hoá.

![](images/p367_1.png)

Ở trên là một thanh ghi dịch kép 64-bit CD4517b. Hãy để ý các điểm trích ở tầng thứ 16, 32 và 48. Điều đó có nghĩa là có thể cấu hình các thanh ghi dịch với các độ dài đó từ một trong các bộ dịch 64-bit. Tất nhiên, các bộ dịch 64-bit có thể được mắc nối tầng để cho ra một thanh ghi dịch 80-bit, 96-bit, 112-bit hoặc 128-bit. Clock CL<sub>A</sub> và CL<sub>B</sub> cần được nối song song khi mắc nối tầng hai bộ dịch. WE<sub>B</sub> và WE<sub>B</sub> được nối đất cho các hoạt động dịch bình thường. Các đầu vào dữ liệu của thanh ghi dịch A và B lần lượt là D<sub>A</sub> và D<sub>B</sub>.

Giả sử ta cần một thanh ghi dịch 16-bit. Có thể cấu hình nó bằng CD4517b không? Còn một thanh ghi dịch sáu mươi bốn tầng (64-shift) từ cùng linh kiện đó thì sao?

![](images/p368_1.png)

Ở trên, ta trình bày một CD4517b được đi dây thành thanh ghi dịch 16-bit cho phần B. Clock cho phần B là CL<sub>B</sub>. Dữ liệu được clock vào tại CL<sub>B</sub>. Và dữ liệu bị trễ mười sáu clock (16-clocks) được lấy ra từ Q<sub>16B</sub>. WE<sub>B</sub> , chân cho phép ghi (write enable), được nối đất.

Ở trên, ta cũng trình bày chính CD4517b đó được đi dây thành thanh ghi dịch 64-bit cho phần A độc lập. Clock cho phần A là CL<sub>A</sub>. Dữ liệu đi vào tại CL<sub>A</sub>. Dữ liệu bị trễ sáu mươi bốn xung clock (64-clock) được lấy ra từ Q<sub>64A</sub>. WE<sub>A</sub>, chân cho phép ghi của phần A, được nối đất.

## 12.3 Thanh ghi dịch vào song song, ra nối tiếp (Parallel-in, serial-out)

Thanh ghi dịch vào song song/ ra nối tiếp (Parallel-in/ serial-out) làm mọi thứ mà thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) trước đó làm, cộng thêm việc đưa dữ liệu vào tất cả các tầng đồng thời. Thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) lưu dữ liệu, dịch nó theo từng clock một, và làm trễ nó một khoảng bằng số tầng nhân với chu kỳ clock. Ngoài ra, vào song song/ ra nối tiếp (parallel-in/ serial-out) thực sự có nghĩa là ta có thể nạp dữ liệu song song vào tất cả các tầng trước khi bắt đầu bất kỳ việc dịch nào. Đây là một cách chuyển dữ liệu từ định dạng *song song* sang định dạng *nối tiếp*. Định dạng song song nghĩa là các bit dữ liệu có mặt đồng thời trên các dây riêng lẻ, mỗi dây cho một bit dữ liệu như trình bày dưới đây. Định dạng nối tiếp nghĩa là các bit dữ liệu được đưa ra lần lượt theo thời gian trên một dây hay mạch duy nhất như trường hợp ”data out” trên sơ đồ khối dưới đây.

![](images/p369_1.png)

Dưới đây ta xem kỹ các chi tiết bên trong của một thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) ba tầng (3-stage). Một tầng gồm một Flip-Flop loại **D** để lưu trữ, và một bộ chọn AND-OR để quyết định dữ liệu sẽ được nạp song song, hay dữ liệu đã lưu sẽ được dịch sang phải. Nói chung, các phần tử này sẽ được nhân bản theo số tầng cần thiết. Ta trình bày ba tầng do giới hạn không gian. Bốn, tám hay mười sáu bit là bình thường với linh kiện thực.

![](images/p369_2.png)

Ở trên ta trình bày đường nạp song song khi SHIFT/LD’ ở logic thấp. Các cổng NAND phía trên phục vụ D<sub>A</sub> D<sub>B</sub> D<sub>C</sub> được cho phép, chuyển dữ liệu tới các đầu vào D của các Flip-Flops loại **D** lần lượt là Q<sub>A</sub> Q<sub>B</sub> D<sub>C</sub> *(ghi chú: đúng là Q<sub>C</sub>)*. Ở sườn clock đi lên tiếp theo, dữ liệu sẽ được clock từ D tới Q của ba FF. Ba bit dữ liệu sẽ được nạp vào Q<sub>A</sub> Q<sub>B</sub> D<sub>C</sub> *(ghi chú: đúng là Q<sub>C</sub>)* cùng một lúc.

Kiểu nạp song song vừa mô tả, trong đó dữ liệu được nạp theo một xung clock, được gọi là *nạp đồng bộ* (*synchronous load*) vì việc nạp dữ liệu được đồng bộ với clock. Cần phân biệt điều này với *nạp bất đồng bộ* (*asynchronous load*), trong đó việc nạp được điều khiển bởi các chân preset và clear của các Flip-Flops, không cần clock. Chỉ một trong hai phương pháp nạp này được dùng trong một linh kiện riêng lẻ, nạp đồng bộ phổ biến hơn trong các linh kiện mới hơn.

![](images/p369_3.png)

Đường dịch được trình bày ở trên khi SHIFT/LD’ ở logic cao. Các cổng AND phía dưới của các cặp cấp cho cổng OR được cho phép, cho ta kết nối thanh ghi dịch SI tới D<sub>A</sub> , Q<sub>A</sub> tới D<sub>B</sub> , Q<sub>B</sub> tới D<sub>C</sub> , Q<sub>C</sub> tới SO. Các xung clock sẽ làm dữ liệu bị dịch phải ra SO ở các xung liên tiếp.

Các dạng sóng dưới đây cho thấy cả việc nạp song song ba bit dữ liệu lẫn việc dịch nối tiếp dữ liệu này. Dữ liệu song song ở D<sub>A</sub> D<sub>B</sub> D<sub>C</sub> được chuyển thành dữ liệu nối tiếp ở SO.

![](images/p370_1.png)

Những gì trước đây ta mô tả bằng lời cho việc nạp song song và dịch giờ được ghi lại dưới dạng các dạng sóng ở trên. Làm ví dụ, ta đưa **101** vào các đầu vào song song D<sub>AA</sub> D<sub>BB</sub> D<sub>CC</sub> *(ghi chú: đúng là D<sub>A</sub> D<sub>B</sub> D<sub>C</sub>)* . Tiếp theo, SHIFT/LD’ xuống thấp, cho phép nạp dữ liệu thay vì dịch dữ liệu. Nó cần ở mức thấp một khoảng ngắn trước và sau xung clock do các yêu cầu thời gian thiết lập và thời gian giữ. Nó rộng hơn đáng kể so với mức cần thiết. Tuy nhiên, với logic đồng bộ, làm nó rộng cũng tiện. Ta có thể đã làm SHIFT/LD’ tích cực mức thấp rộng gần hai clock, xuống thấp gần một clock trước t<sub>1</sub> và trở lại cao ngay trước t<sub>3</sub>. Yếu tố quan trọng là nó cần ở mức thấp quanh thời điểm clock t<sub>1</sub> để cho phép clock nạp song song dữ liệu.

Lưu ý rằng tại t<sub>1</sub> dữ liệu **101** ở D<sub>A</sub> D<sub>B</sub> D<sub>C</sub> được clock từ D tới Q của các Flip-Flops như thấy ở Q<sub>A</sub> Q<sub>B</sub> Q<sub>C</sub> tại thời điểm t<sub>1</sub>. Đây là việc nạp song song dữ liệu đồng bộ với clock.

![](images/p371_1.png)

Giờ dữ liệu đã được nạp, ta có thể dịch nó với điều kiện SHIFT/LD’ ở mức cao để cho phép dịch, và nó đã ở mức cao trước t<sub>2</sub>. Tại t<sub>2</sub>, dữ liệu **0** ở Q<sub>C</sub> được dịch ra khỏi SO, giống như dạng sóng Q<sub>C</sub>. Nó hoặc được dịch vào một mạch tích hợp khác, hoặc bị mất nếu không có gì nối vào SO. Dữ liệu ở Q<sub>B</sub>, một số **0**, được dịch tới Q<sub>C</sub>. Số **1** ở Q<sub>A</sub> được dịch vào Q<sub>B</sub>. Với ”data in” bằng **0**, Q<sub>A</sub> trở thành **0**. Sau t<sub>2</sub>, Q<sub>A</sub> Q<sub>B</sub> Q<sub>C</sub> = **010**.

Sau t<sub>3</sub>, Q<sub>A</sub> Q<sub>B</sub> Q<sub>C</sub> = **001**. Số **1** này, ban đầu có mặt ở Q<sub>A</sub> sau t<sub>1</sub>, giờ có mặt ở SO và Q<sub>C</sub>. Bit dữ liệu cuối cùng được dịch ra một mạch tích hợp bên ngoài nếu có. Sau t<sub>4</sub>, toàn bộ dữ liệu từ lần nạp song song đã hết. Tại clock t<sub>5</sub>, ta trình bày việc dịch vào một dữ liệu **1** có mặt ở SI, đầu vào nối tiếp.

Tại sao lại cung cấp các chân SI và SO trên một thanh ghi dịch? Các kết nối này cho phép ta mắc nối tầng các tầng thanh ghi dịch để có các bộ dịch lớn hơn mức có sẵn trong một vỏ IC (Integrated Circuit, mạch tích hợp) duy nhất. Chúng cũng cho phép kết nối nối tiếp tới và từ các IC khác như vi xử lý.

### 12.3.1 Các linh kiện vào song song/ra nối tiếp (Parallel-in/serial-out)

Hãy xem kỹ hơn các thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) có sẵn dưới dạng mạch tích hợp, do Texas Instruments cung cấp. Để có datasheet đầy đủ của linh kiện, hãy theo các liên kết này.

- SN74ALS166 thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) 8-bit, nạp đồng bộ<br>`(http://www-s.ti.com/sc/ds/sn74als166.pdf)`
- SN74ALS165 thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) 8-bit, nạp bất đồng bộ<br>`(http://www-s.ti.com/sc/ds/sn74als165.pdf)`
- CD4014B thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) 8-bit, nạp đồng bộ<br>`(http://www-s.ti.com/sc/ds/cd4014b.pdf)`
- SN74LS647 *(ghi chú: đúng là SN74LS674)* thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) 16-bit, nạp đồng bộ<br>`(http://www-s.ti.com/sc/ds/sn74ls674.pdf)`

![](images/p372_1.png)

SN74ALS166 trình bày ở trên là linh kiện thực gần nhất với các hình bộ dịch vào song song/ ra nối tiếp (parallel-in/ serial out) trước đó. Hãy lưu ý các thay đổi nhỏ so với hình của ta ở trên. Trước hết, có tám tầng (8-stages). Ta chỉ trình bày ba. Cả tám tầng (8-stages) được trình bày trên datasheet có ở liên kết trên. Nhà sản xuất đánh nhãn các đầu vào dữ liệu là A, B, C, và cứ thế tới H. Tín hiệu điều khiển SHIFT/LOAD được gọi là SH/LD’. Nó được viết tắt từ thuật ngữ trước đây của ta, nhưng hoạt động giống vậy: nạp song song nếu thấp, dịch nếu cao. Đầu vào dịch (dữ liệu nối tiếp vào) là SER trên ALS166 thay vì SI. Clock CLK được điều khiển bởi một tín hiệu cấm, CLKINH. Nếu CLKINH ở mức cao, clock bị cấm, hay bị vô hiệu hoá. Ngoài những điểm đó, ”linh kiện thực” này giống với những gì ta đã xem chi tiết.

![](images/p372_2.png)

Ở trên là ký hiệu ANSI (American National Standards Institute) của SN74ALS166 như được cung cấp trên datasheet. Một khi ta đã biết linh kiện hoạt động thế nào, ẩn các chi tiết vào trong một ký hiệu là tiện. Có nhiều dạng ký hiệu chung. Ưu điểm của ký hiệu ANSI là các nhãn cung cấp gợi ý về cách linh kiện hoạt động.

Khối lớn có khía ở phía trên của ’74ASL166 *(ghi chú: đúng là ’74ALS166)* là phần điều khiển của ký hiệu ANSI. Có một tín hiệu reset được chỉ bằng **R**. Có ba tín hiệu điều khiển: **M1** (Shift, dịch), **M2** (Load, nạp), và **C3/1 (arrow)** (clock bị cấm). Clock có hai chức năng. Thứ nhất, **C3** để dịch dữ liệu song song ở bất cứ đâu xuất hiện tiền tố 3. Thứ hai, bất cứ khi nào **M1** được xác lập, như số **1** của **C3/1 (arrow)** chỉ ra, dữ liệu được dịch như mũi tên chỉ sang phải cho thấy. Dấu gạch chéo (/) là dấu phân cách giữa hai chức năng này. Tám tầng dịch (8-shift), như tiêu đề **SRG8** chỉ ra, được nhận dạng bởi các đầu vào ngoài **A, B, C,** tới **H**. **2, 3D** bên trong cho biết dữ liệu, **D**, được điều khiển bởi **M2** [Load] và clock **C3**. Trong trường hợp này, ta có thể kết luận rằng dữ liệu song song được nạp đồng bộ với clock **C3**. Tầng trên cùng ở **A** là một khối rộng hơn các khối khác để chứa đầu vào **SER**. Chú giải **1, 3D** ngụ ý rằng **SER** được điều khiển bởi **M1** [Shift] và clock **C3**. Do đó, ta chờ đợi clock dữ liệu vào ở **SER** khi dịch, trái với khi nạp song song.

![](images/p373_1.png)

Các *ký hiệu chữ nhật* (*rectangular symbols*) của cổng cơ bản theo ANSI/IEEE được cung cấp ở trên để so sánh với các *ký hiệu hình dạng* (*shape symbols*) quen thuộc hơn, để ta có thể giải mã ý nghĩa của hệ ký hiệu gắn với các chân **CLKIN**H và **CLK** trên ký hiệu ANSI SN74ALS166 trước đó. **CLK** và CLKINH đi vào một cổng **OR** trên ký hiệu ANSI SN74ALS166. **OR** được chỉ bằng **=**> trên ký hiệu chữ nhật lồng bên trong. Tam giác dài ở đầu ra chỉ một clock. Nếu có một bong bóng với mũi tên, nó sẽ chỉ việc dịch ở sườn clock âm (cao xuống thấp). Vì không có bong bóng với mũi tên clock, thanh ghi dịch ở sườn clock dương (chuyển từ thấp lên cao). Mũi tên dài sau chú giải **C3/1** chỉ sang phải cho biết dịch phải, tức là đi xuống trên ký hiệu.

![](images/p374_1.png)

Một phần logic bên trong của thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out), nạp bất đồng bộ SN74ALS165 được tái hiện từ datasheet ở trên. Xem liên kết ở đầu mục này để có sơ đồ đầy đủ. Đến lúc này ta chưa xem xét việc nạp dữ liệu bất đồng bộ. Trước hết, việc nạp được thực hiện bằng cách đưa các tín hiệu thích hợp vào các đầu vào **Set** (preset) và **Reset** (clear) của các Flip-Flops. Các cổng **NAND** phía trên cấp cho các chân **Set** của các FF và cũng nối tầng vào cổng **NAND** phía dưới cấp cho các chân **Reset** của các FF. Cổng **NAND** phía dưới đảo tín hiệu khi đi từ chân **Set** tới chân **Reset**.

Trước hết, **SH/LD’** phải được kéo **Low** (Thấp) để cho phép các cổng **NAND** phía trên và phía dưới. Nếu thay vào đó **SH/LD’** ở logic **high** (cao), bộ đảo cấp logic **low** (thấp) cho tất cả các cổng **NAND** sẽ buộc đầu ra **High** (Cao), giải phóng các chân **Set** và **Reset** ”tích cực mức thấp” của tất cả các FF. Sẽ không có khả năng nạp các FF.

Với **SH/LD’** được giữ ở **Low**, chẳng hạn ta có thể đưa một dữ liệu **1** vào đầu vào song song **A**, nó được đảo thành số không ở đầu ra cổng **NAND** phía trên, set FF Q<sub>A</sub> thành **1**. Số **0** ở chân **Set** được đưa vào cổng **NAND** phía dưới, nơi nó được đảo thành **1** , giải phóng chân **Reset** của **Q**<sub>A</sub>. Như vậy, một dữ liệu **A=1** set **Q**<sub>A</sub>**=1**. Vì không bước nào trong số này cần clock, việc nạp là bất đồng bộ đối với clock. Ta dùng thanh ghi dịch nạp bất đồng bộ nếu không thể đợi clock để nạp song song dữ liệu, hoặc nếu tạo một xung clock đơn lẻ là bất tiện.

Khác biệt duy nhất khi đưa một dữ liệu **0** vào đầu vào song song **A** là nó được đảo thành **1** ở đầu ra cổng phía trên, giải phóng **Set**. Số **1** này ở **Set** được đảo thành **0** ở cổng phía dưới, kéo **Reset** xuống **Low**, làm reset **Q**<sub>A</sub>**=0**.

![](images/p375_1.png)

Ký hiệu ANSI của SN74ALS166 *(ghi chú: đúng là SN74ALS165)* ở trên có hai tín hiệu điều khiển bên trong **C1** [LOAD] và clock **C2** từ hàm **OR** của (**CLKINH, CLK**). **SRG8** cho biết bộ dịch tám tầng (8-stage). Mũi tên sau **C2** chỉ việc dịch phải hay dịch xuống. Đầu vào **SER** là một hàm của clock như nhãn bên trong **2D** chỉ ra. Các đầu vào dữ liệu song song **A, B, C** tới **H** là hàm của **C1** [LOAD], như nhãn bên trong **1D** chỉ ra. **C1** được xác lập khi **sh/LD’ =0** nhờ bộ đảo nửa mũi tên (half-arrow) ở đầu vào. Hãy so sánh điều này với việc điều khiển các đầu vào dữ liệu song song bằng clock ở SN75ALS166 *(ghi chú: đúng là SN74ALS166)* ANSI đồng bộ trước đó. Lưu ý các khác biệt ở các nhãn Data của ANSI.

![](images/p375_2.png)

Trên CD4014B ở trên, **M1** được xác lập khi **LD/SH’=0**. **M2** được xác lập khi **LD/SH’=1**. Clock **C3/1** được dùng để nạp song song dữ liệu ở **2, 3D** khi **M2** tích cực, như các nhãn tiền tố **2,3** chỉ ra. Các chân **P3** tới **P7** được hiểu là có cùng các nhãn tiền tố **2,3** bên trong như **P2** và **P8**. Ở **SER**, tiền tố **1,3D** ngụ ý rằng cần **M1** và clock **C3** để đưa dữ liệu nối tiếp vào. Việc dịch phải diễn ra khi M1 tích cực, như số **1** trong **C3/1 arrow** chỉ ra.

CD4021B là một linh kiện tương tự, chỉ khác ở việc nạp song song dữ liệu bất đồng bộ, như được ngụ ý bởi việc không có tiền tố **2** nào trong nhãn dữ liệu **1D** cho các chân P1, P2, tới P8. Tất nhiên, tiền tố **2** trong nhãn **2D** ở đầu vào **SER** cho biết dữ liệu được clock vào chân này. Ký hiệu cổng **OR** lồng bên trong cho thấy clock được điều khiển bởi **LD/SH’**.

![](images/p376_1.png)

Nhãn bên trong **SRG 16** của SN74LS674 ở trên cho biết thanh ghi dịch 16-bit. Đầu vào **MODE** đi vào phần điều khiển ở phía trên ký hiệu được đánh nhãn **1,2 M3**. **M3** bên trong là hàm của đầu vào **MODE** và **G1** và **G2** như **1,2** đứng trước **M3** chỉ ra. Nhãn gốc **G** chỉ một hàm **AND** của bất kỳ đầu vào **G** nào như vậy. Đầu vào **R/W’** được đánh nhãn bên trong là **G1/2 EN**. Đây là một tín hiệu enable **EN** (được điều khiển bởi **G1 AND G2**) cho các linh kiện ba trạng thái dùng ở chỗ khác trong ký hiệu. Ta lưu ý rằng **CS’** trên (chân 1) là **G2** bên trong. Chip select (chọn chip) **CS’** cũng được **AND** với đầu vào **CLK** để cho ra clock bên trong **C4**. Bong bóng trong mũi tên clock cho biết hoạt động diễn ra ở sườn clock âm (chuyển từ cao xuống thấp). Dấu gạch chéo (/) là dấu phân cách ngụ ý hai chức năng cho clock. Trước dấu gạch chéo, **C4** chỉ việc điều khiển bất cứ thứ gì có tiền tố **4**. Sau dấu gạch chéo, **3’ (arrow)** chỉ việc dịch. **3’** của **C4/3’** ngụ ý việc dịch khi M3 bị bỏ xác lập (de-asserted) (**MODE=0**). Mũi tên dài chỉ dịch phải (xuống).

Đi xuống dưới phần điều khiển tới phần dữ liệu, ta có các đầu vào ngoài **P0-P15**, các chân (7-11, 13-23). Tiền tố **3,4** của nhãn bên trong **3,4D** cho biết **M3** và clock **C4** điều khiển việc nạp dữ liệu song song. **D** là viết tắt của Data. Nhãn này được coi là áp dụng cho mọi đầu vào song song, dù không được viết ra rõ ràng. Hãy tìm nhãn **3’,4D** ở bên phải tầng **P0** (chân 7). Phần lấy bù (complemented-**3**) cho biết **M3=MODE=0** đưa vào (dịch) **SER/Q**<sub>15</sub> (chân 5) tại thời điểm clock, (**4** của 3’,4D) tương ứng với clock **C4**. Nói cách khác, với **MODE=0**, ta dịch dữ liệu vào **Q**<sub>0</sub> từ đầu vào nối tiếp (chân 6). Tất cả các tầng khác dịch phải (xuống) tại thời điểm clock.

Đi xuống phía dưới ký hiệu, tam giác chỉ sang phải cho biết một buffer giữa **Q** và chân đầu ra. Tam giác chỉ xuống cho biết một linh kiện ba trạng thái (tri-state). Trước đây ta đã nói rằng đầu ra ba trạng thái được điều khiển bởi enable **EN**, mà thực ra là **G1 AND G2** từ phần điều khiển. Nếu **R/W=0**, đầu ra ba trạng thái (tri-state) bị vô hiệu hoá, và ta có thể dịch dữ liệu vào **Q**<sub>0</sub> qua **SER** (chân 6), một chi tiết ta đã bỏ qua ở trên. Thực ra ta cần **MODE=0, R/W’=0, CS’=0**

Logic bên trong của SN74LS674 và một bảng tóm tắt hoạt động của các tín hiệu điều khiển có trong liên kết ở danh sách gạch đầu dòng, đầu mục.

Nếu **R/W’=1**, đầu ra ba trạng thái được cho phép, **Q**<sub>15</sub> dịch ra **SER/Q**<sub>15</sub> (chân 6) và tuần hoàn về tầng **Q**<sub>0</sub> qua dây bên phải tới **3’,4D**. Ta đã giả định rằng CS’ ở mức thấp, cho ta clock C4/3’ và G2 để **EN**able (cho phép) đầu ra ba trạng thái (tri-state).

### 12.3.2 Ứng dụng thực tế

Một ứng dụng của thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) là đọc dữ liệu vào vi xử lý.

![](images/p377_1.png)

Thiết bị Báo động ở trên được điều khiển bởi một bàn phím từ xa. Hộp báo động cấp +5V và đất cho bàn phím từ xa để cấp power cho nó. Thiết bị báo động đọc bàn phím từ xa vài chục mili giây một lần bằng cách gửi các clock dịch tới bàn phím, bàn phím trả về dữ liệu nối tiếp cho biết trạng thái các phím qua một thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out). Như vậy, ta đọc chín switch phím bằng bốn dây. Sẽ cần bao nhiêu dây nếu ta phải đi một mạch riêng cho mỗi phím trong chín phím?

![](images/p378_1.png)

Một ứng dụng thực tế của thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) là đọc trạng thái đóng của nhiều switch vào một vi xử lý chỉ trên vài chân. Một số vi xử lý cấp thấp chỉ có sáu chân I/O (6-I/O) (Input/Output) có sẵn trên một vỏ tám chân (8-pin). Hoặc, có thể ta đã dùng hầu hết các chân trên một vỏ tám mươi tư chân (84-pin). Ta có thể muốn giảm số dây chạy quanh một bảng mạch, máy móc, xe cộ hay toà nhà. Điều này sẽ tăng độ tin cậy của hệ thống. Có báo cáo rằng các nhà sản xuất đã giảm số dây trong ô tô tạo ra sản phẩm tin cậy hơn. Dù sao đi nữa, chỉ cần ba chân vi xử lý để đọc vào tám bit (8-bits) dữ liệu từ các switch trong hình trên.

Ta đã chọn một linh kiện nạp bất đồng bộ, CD4021B, vì điều khiển việc nạp dữ liệu dễ hơn mà không phải tạo một clock nạp song song đơn lẻ. Các đầu vào dữ liệu song song của thanh ghi dịch được kéo lên +5V bằng một resistor trên mỗi đầu vào. Nếu tất cả các switch đều hở, toàn bộ số **1** sẽ được nạp vào thanh ghi dịch khi vi xử lý chuyển đường **LD/SH’** từ thấp lên cao, rồi trở về thấp để chuẩn bị dịch. Bất kỳ switch nào đóng sẽ đặt logic **0** vào đầu vào song song tương ứng. Khuôn mẫu dữ liệu ở P1-P7 sẽ được nạp song song nhờ **LD/SH’=1** do phần mềm vi xử lý tạo ra.

Vi xử lý tạo các xung dịch và đọc một bit dữ liệu cho mỗi bit trong tám bit (8-bits). Quá trình này có thể được thực hiện hoàn toàn bằng phần mềm, hoặc các vi xử lý lớn hơn có thể có một hay nhiều giao diện nối tiếp để làm việc này nhanh hơn bằng phần cứng. Với **LD/SH’=0**, vi xử lý tạo một lần chuyển từ **0** lên **1** trên **Shift clock line** (đường clock dịch), rồi đọc một bit dữ liệu trên đường **Serial data in** (dữ liệu nối tiếp vào). Việc này được lặp lại cho cả tám bit (8-bits).

Đường **SER** của thanh ghi dịch có thể được điều khiển bởi một mạch CD4021B giống hệt khác nếu cần đọc thêm tiếp điểm switch. Trong trường hợp đó, vi xử lý tạo mười sáu xung dịch (16-shift). Nhiều khả năng hơn, nó sẽ được điều khiển bởi một thứ khác tương thích với định dạng dữ liệu nối tiếp này, ví dụ, một bộ chuyển đổi analog sang digital, một cảm biến nhiệt độ, một bộ quét bàn phím, một memory chỉ đọc (read-only) nối tiếp. Còn về các switch đóng, chúng có thể là các switch hành trình trên bàn trượt của một máy, một cảm biến quá nhiệt (over-temperature), một switch lưỡi gà từ tính, một switch cửa ra vào hay cửa sổ, một switch áp suất khí hay nước, hoặc một bộ ngắt quang bán dẫn.

## 12.4 Thanh ghi dịch vào nối tiếp, ra song song (Serial-in, parallel-out)

Một thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out) tương tự thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) ở chỗ nó dịch dữ liệu vào các phần tử lưu trữ bên trong và dịch dữ liệu ra ở chân ra nối tiếp (serial-out), dữ liệu ra (data-out). Nó khác ở chỗ nó đưa tất cả các tầng bên trong ra làm đầu ra. Vì vậy, một thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out) chuyển dữ liệu từ định dạng nối tiếp sang định dạng song song. Nếu bốn bit dữ liệu được dịch vào bởi bốn xung clock qua một dây duy nhất ở dữ liệu vào (data-in), dưới đây, dữ liệu trở nên có sẵn đồng thời trên bốn Đầu ra Q<sub>A</sub> tới Q<sub>D</sub> sau xung clock thứ tư.

![](images/p379_1.png)

Ứng dụng thực tế của thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out) là chuyển dữ liệu từ định dạng nối tiếp trên một dây duy nhất sang định dạng song song trên nhiều dây. Có thể ta sẽ thắp sáng bốn LED (Light Emitting Diodes, diode phát quang) bằng bốn đầu ra (**Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub> ).

![](images/p379_2.png)

Các chi tiết trên của thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out) khá đơn giản. Nó trông giống một thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) được thêm các điểm trích ở đầu ra mỗi tầng. Dữ liệu nối tiếp dịch vào ở **SI** (Serial Input, đầu vào nối tiếp). Sau một số clock bằng số tầng, bit dữ liệu vào đầu tiên xuất hiện ở SO (Q<sub>D</sub>) trong hình trên. Nói chung, không có chân SO. Tầng cuối cùng (Q<sub>D</sub> ở trên) đóng vai trò SO và được mắc nối tầng tới vỏ IC tiếp theo nếu có.

Nếu thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out) giống thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) đến vậy, tại sao các nhà sản xuất lại mất công cung cấp cả hai loại? Tại sao không chỉ cung cấp thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out)? Thực ra họ chỉ cung cấp thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out), chừng nào nó không quá tám bit (8-bits). Lưu ý rằng thanh ghi dịch vào nối tiếp/ ra nối tiếp (serial-in/ serial-out) có độ dài lớn hơn 8-bit, từ 18 tới 64-bits. Cung cấp một thanh ghi dịch vào nối tiếp/ra song song (serial-in/parallel-out) 64-bit đòi hỏi chừng ấy chân đầu ra là không thực tế. Xem các dạng sóng dưới đây cho thanh ghi dịch ở trên.

![](images/p380_1.png)

Thanh ghi dịch đã được xoá trước khi có bất kỳ dữ liệu nào bằng **CLR’**, một tín hiệu tích cực mức thấp, xoá tất cả các Flip-Flops loại D trong thanh ghi dịch. Hãy để ý khuôn mẫu dữ liệu nối tiếp **1011** đưa vào đầu vào **SI**. Dữ liệu này được đồng bộ với clock **CLK**. Điều này sẽ đúng nếu nó được dịch vào từ một thứ như một thanh ghi dịch khác, chẳng hạn, một thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) (không trình bày ở đây). Ở clock đầu tiên tại **t1**, dữ liệu **1** ở **SI** được dịch từ **D** tới **Q** của tầng thanh ghi dịch thứ nhất. Sau **t2**, bit dữ liệu đầu tiên này nằm ở **Q**<sub>B</sub>. Sau **t3** nó nằm ở **Q**<sub>C</sub> . Sau **t4** nó nằm ở **Q**<sub>D</sub>. Bốn xung clock đã dịch bit dữ liệu đầu tiên tới tận tầng cuối cùng **Q**<sub>D</sub>. Bit dữ liệu thứ hai, một số **0**, nằm ở **Q**<sub>C</sub> sau clock thứ 4. Bit dữ liệu thứ ba, một số **1**, nằm ở **Q**<sub>B</sub>. Bit dữ liệu thứ tư, một số **1** nữa, nằm ở **Q**<sub>A</sub>. Như vậy, khuôn mẫu dữ liệu nối tiếp vào **1011** được chứa trong (**Q**<sub>D</sub> **Q**<sub>C</sub> **Q**<sub>B</sub> **Q**<sub>A</sub>). Giờ nó có sẵn trên bốn đầu ra.

Nó sẽ có sẵn trên bốn đầu ra từ ngay sau clock **t**<sub>4</sub> tới ngay trước **t**<sub>5</sub>. Dữ liệu song song này phải được dùng hoặc lưu giữa hai thời điểm này, nếu không nó sẽ bị mất do bị dịch ra khỏi tầng Q<sub>D</sub> ở các clock tiếp theo **t**<sub>5</sub> tới **t**<sub>8</sub> như trình bày ở trên.

### 12.4.1 Các linh kiện vào nối tiếp/ ra song song (Serial-in/ parallel-out)

Hãy xem kỹ hơn các thanh ghi dịch vào nối tiếp/ ra song song (Serial-in/ parallel-out) có sẵn dưới dạng mạch tích hợp, do Texas Instruments cung cấp. Để có datasheet đầy đủ của linh kiện, hãy theo các liên kết.

- SN74ALS164A thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) 8-bit<br>`(http://www-s.ti.com/sc/ds/sn74als164a.pdf)`
- SN74AHC594 thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) 8-bit có thanh ghi đầu ra<br>`(http://www-s.ti.com/sc/ds/sn74ahct594.pdf)`
- SN74AHC595 thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) 8-bit có thanh ghi đầu ra<br>`(http://www-s.ti.com/sc/ds/sn74ahct595.pdf)`
- CD4094 thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) 8-bit có thanh ghi đầu ra

```
(http://www-s.ti.com/sc/ds/cd4094b.pdf)

(http://www.st.com/stonline/books/pdf/docs/2069.pdf)
```

![](images/p381_1.png)

74ALS164A gần như giống hệt sơ đồ trước của ta, ngoại trừ hai đầu vào nối tiếp **A** và **B**. Đầu vào không dùng nên được kéo lên cao để cho phép đầu vào kia. Ta không trình bày tất cả các tầng ở trên. Tuy nhiên, tất cả các đầu ra được trình bày trên ký hiệu ANSI dưới đây, cùng với số chân.

![](images/p382_1.png)

Đầu vào **CLK** đi vào phần điều khiển của ký hiệu ANSI ở trên có hai chức năng bên trong: **C1**, điều khiển bất cứ thứ gì có tiền tố **1**. Đó sẽ là việc clock dữ liệu vào ở **1D**. Chức năng thứ hai, mũi tên sau dấu gạch chéo (/), là dịch phải (xuống) dữ liệu trong thanh ghi dịch. Tám đầu ra có sẵn ở bên phải tám thanh ghi bên dưới phần điều khiển. Tầng đầu tiên rộng hơn các tầng khác để chứa đầu vào **A&B**.

![](images/p382_2.png)

Sơ đồ logic bên trong ở trên được phỏng theo datasheet của TI (Texas Instruments) cho 74AHC594. Các FF loại ”D” ở hàng trên cùng tạo thành một thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out). Phần này hoạt động giống các linh kiện đã mô tả trước đó. Các đầu ra (**Q**<sub>A</sub>**’ Q**<sub>B</sub>**’** tới **Q**<sub>H</sub>**’** ) của nửa thanh ghi dịch của linh kiện cấp song song cho các FF loại ”D” ở nửa dưới. **Q**<sub>H</sub> **’** (chân 9) được dịch ra tới bất kỳ vỏ linh kiện mắc nối tầng tuỳ chọn nào.

Một sườn clock dương duy nhất ở RCLK sẽ chuyển dữ liệu từ **D** tới **Q** của các FF phía dưới. Cả tám bit (8-bits) được chuyển song song tới *thanh ghi* (*register*) đầu ra (một tập hợp các phần tử lưu trữ). Mục đích của thanh ghi đầu ra là duy trì một đầu ra dữ liệu không đổi trong khi dữ liệu mới đang được dịch vào phần thanh ghi dịch phía trên. Điều này cần thiết nếu các đầu ra điều khiển relay, van, động cơ, solenoid, còi hay chuông. Tính năng này có thể không cần thiết khi điều khiển LED, chừng nào hiện tượng nhấp nháy trong lúc dịch không phải là vấn đề.

Lưu ý rằng 74AHC594 có các clock riêng cho thanh ghi dịch (**SRCLK**) và thanh ghi đầu ra ( **RCLK**). Ngoài ra, bộ dịch có thể được xoá bằng **SRCLR** và thanh ghi đầu ra bằng **RCLR**. Ta mong muốn đặt các đầu ra ở một trạng thái đã biết khi bật nguồn (power-on), đặc biệt nếu chúng điều khiển relay, động cơ, v.v. Các dạng sóng dưới đây minh hoạ việc dịch và chốt dữ liệu.

![](images/p383_1.png)

Các dạng sóng trên cho thấy việc dịch bốn bit (4-bits) dữ liệu vào bốn tầng đầu tiên của 74AHC594, rồi chuyển song song tới thanh ghi đầu ra. Trên thực tế, 74AHC594 là một thanh ghi dịch 8-bit, và sẽ cần tám clock (8-clocks) để dịch vào tám bit (8-bits) dữ liệu, đó sẽ là chế độ hoạt động bình thường. Tuy nhiên, bốn bit (4-bits) mà ta trình bày tiết kiệm không gian và minh hoạ đủ hoạt động.

Ta xoá thanh ghi dịch nửa clock trước **t**<sub>0</sub> bằng **SRCLR’=0**. **SRCLR’** phải được thả về mức cao trước khi dịch. Ngay trước **t**<sub>0</sub>, thanh ghi đầu ra được xoá bằng **RCLR’=0**. Nó cũng được thả ra ( **RCLR’=1**).

Dữ liệu nối tiếp **1011** được đưa vào chân SI giữa các clock **t**<sub>0</sub> và **t**<sub>4</sub>. Nó được dịch vào bởi các clock **t**<sub>1</sub> **t**<sub>2</sub> **t**<sub>3</sub> **t**<sub>4</sub>, xuất hiện ở các tầng dịch bên trong **Q**<sub>A</sub>**’ Q**<sub>B</sub> **’ Q**<sub>C</sub>**’ Q**<sub>D</sub>**’** . Dữ liệu này có mặt ở các tầng này giữa **t**<sub>4</sub> và **t**<sub>5</sub>. Sau **t**<sub>5</sub>, dữ liệu mong muốn (**1011**) sẽ không còn trên các tầng dịch bên trong này.

Giữa **t**<sub>4</sub> và **t**<sub>5</sub>, ta đưa vào một **RCLK** đi lên, chuyển dữ liệu **1011** tới các đầu ra thanh ghi **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub> . Dữ liệu này sẽ bị giữ cố định ở đây khi có thêm dữ liệu (các số **0**) được dịch vào trong các **SRCLK** tiếp theo (**t**<sub>5</sub> tới **t**<sub>8</sub>). Dữ liệu ở đây sẽ không thay đổi cho đến khi có một **RCLK** khác được đưa vào.

![](images/p384_1.png)

74AHC595 giống hệt ’594 ngoại trừ việc **RCLR’** được thay bằng một **OE’** cho phép một buffer ba trạng thái (tri-state) ở đầu ra của mỗi bit trong tám bit của thanh ghi đầu ra. Dù thanh ghi đầu ra không thể bị xoá, các đầu ra có thể được ngắt kết nối bằng **OE’=1**. Điều này cho phép các resistor kéo lên (pull-up) hoặc kéo xuống (pull-down) bên ngoài buộc mọi mạch điều khiển relay, solenoid hay van về một trạng thái đã biết trong lúc hệ thống được cấp nguồn (power-up). Một khi hệ thống đã được cấp nguồn (powered-up) và, chẳng hạn, một vi xử lý đã dịch và chốt dữ liệu vào ’595, tín hiệu cho phép đầu ra có thể được xác lập (**OE’=0**) để điều khiển các relay, solenoid và van bằng dữ liệu hợp lệ, nhưng không phải trước thời điểm đó.

![](images/p385_1.png)

Ở trên là các ký hiệu ANSI được đề xuất cho các linh kiện này. **C3** clock dữ liệu vào đầu vào nối tiếp (**SER** bên ngoài) như tiền tố **3** của **2,3D** chỉ ra. Mũi tên sau **C3/** chỉ việc dịch phải (xuống) của thanh ghi dịch, tám tầng (8-stages) ở bên trái ký hiệu ’595 bên dưới phần điều khiển. Tiền tố **2** của **2,3D** và **2D** cho biết các tầng này có thể được reset bởi **R2** (**SRCLR’** bên ngoài).

Tiền tố **1** của **1,4D** trên **’594** cho biết **R1** (**RCLR’** bên ngoài) có thể reset thanh ghi đầu ra, nằm ở bên phải phần thanh ghi dịch. **’595**, có một **EN** ở **OE’** bên ngoài, không thể reset thanh ghi đầu ra. Nhưng **EN** cho phép các buffer đầu ra ba trạng thái (tam giác ngược). Tam giác chỉ sang phải của cả **’594** lẫn **’595** cho biết có buffer bên trong. Các thanh ghi đầu ra của cả **’594** lẫn **’595** được clock bởi C4 như lần lượt **4** của **1,4D** và **4D** chỉ ra.

![](images/p385_2.png)

CD4094B là một thanh ghi dịch có chốt, làm việc được ở 3 tới 15V<sub>DC</sub>, thay thế cho các linh kiện 74AHC594 trước đó. **CLOCK**, **C**1, dịch dữ liệu vào ở **SERIAL IN** như tiền tố **1** của **1D** ngụ ý. Nó cũng là clock của thanh ghi dịch dịch phải (nửa bên trái thân ký hiệu) như /(mũi tên phải (right-arrow)) của **C1**/(arrow) ở đầu vào **CLOCK** chỉ ra.

**STROBE**, **C2** là clock cho thanh ghi đầu ra 8-bit ở bên phải thân ký hiệu. Số **2** của **2D** cho biết **C2** là clock cho thanh ghi đầu ra. Tam giác ngược trong latch đầu ra cho biết đầu ra là ba trạng thái, được cho phép bởi **EN3**. Số **3** đứng trước tam giác ngược và số **3** của **EN3** thường bị lược bỏ, vì bất kỳ enable (**EN**) nào cũng được hiểu là điều khiển các đầu ra ba trạng thái.

**Q**<sub>S</sub> và **Q**<sub>S</sub> **’** là các đầu ra không chốt (non-latched) của tầng thanh ghi dịch. **Q**<sub>S</sub> có thể được mắc nối tầng tới **SERIAL IN** của một linh kiện tiếp theo.

### 12.4.2 Ứng dụng thực tế

Một ứng dụng thực tế (real-world) của thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) là xuất dữ liệu từ vi xử lý tới một bảng chỉ thị từ xa. Hoặc, một thiết bị đầu ra từ xa khác chấp nhận dữ liệu định dạng nối tiếp.

![](images/p386_1.png)

Hình ”Alarm with remote key pad” (Báo động với bàn phím từ xa) được lặp lại ở đây từ mục vào song song/ ra nối tiếp (parallel-in/ serial-out), có thêm màn hiển thị từ xa. Như vậy, chẳng hạn, ta có thể hiển thị trạng thái các vòng báo động nối với hộp báo động chính. Nếu thiết bị Báo động phát hiện một cửa sổ mở, nó có thể gửi dữ liệu nối tiếp tới màn hiển thị từ xa để cho ta biết. Cả bàn phím lẫn màn hiển thị có lẽ sẽ được đặt trong cùng một vỏ từ xa, tách biệt với hộp báo động chính. Tuy nhiên, trong mục này ta sẽ chỉ xem xét bảng hiển thị.

Nếu màn hiển thị nằm trên cùng bảng mạch với thiết bị Báo động, ta có thể chỉ cần đi tám dây tới tám LED cùng với hai dây cho nguồn và đất. Tám dây này kém mong muốn hơn nhiều khi phải đi xa tới một bảng từ xa. Dùng thanh ghi dịch, ta chỉ cần đi năm dây – clock, dữ liệu nối tiếp, strobe, nguồn và đất. Nếu bảng chỉ cách bảng mạch chính vài inch, vẫn có thể muốn giảm số dây trong cáp nối để cải thiện độ tin cậy. Ngoài ra, đôi khi ta dùng gần hết các chân có sẵn trên vi xử lý và cần dùng kỹ thuật nối tiếp để mở rộng số đầu ra. Một số linh kiện đầu ra mạch tích hợp, như bộ chuyển đổi Digital sang Analog, chứa thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) để nhận dữ liệu từ vi xử lý. Các kỹ thuật minh hoạ ở đây áp dụng được cho các linh kiện đó.

![](images/p387_1.png)

Ta đã chọn thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) có thanh ghi đầu ra 74AHC594; dù nó cần thêm một chân, **RCLK**, để nạp song song dữ liệu đã dịch vào (shifted-in) ra các chân đầu ra. Chân thêm này ngăn các đầu ra thay đổi trong khi dữ liệu đang được dịch vào. Điều này không thành vấn đề lớn với LED. Nhưng nó sẽ là vấn đề nếu điều khiển relay, van, động cơ, v.v.

Mã chạy trong vi xử lý sẽ bắt đầu với tám bit (8-bits) dữ liệu cần xuất. Một bit sẽ được xuất ra chân ”Serial data out” (dữ liệu nối tiếp ra), điều khiển **SER** của 74AHC594 từ xa. Tiếp theo, vi xử lý tạo một lần chuyển từ thấp lên cao trên ”Shift clock” (clock dịch), điều khiển **SRCLK** của thanh ghi dịch ’595. Clock dương này dịch bit dữ liệu ở **SER** từ ”D” tới ”Q” của tầng thanh ghi dịch thứ nhất. Việc này chưa có tác dụng gì lên LED **Q**<sub>A</sub> lúc này vì có thanh ghi đầu ra 8-bit bên trong nằm giữa thanh ghi dịch và các chân đầu ra (**Q**<sub>A</sub> tới **Q**<sub>H</sub>). Cuối cùng, ”Shift clock” được vi xử lý kéo trở lại mức thấp. Việc này hoàn tất việc dịch một bit vào ’595.

Quy trình trên được lặp lại thêm bảy lần để hoàn tất việc dịch tám bit (8-bits) dữ liệu từ vi xử lý vào thanh ghi dịch vào nối tiếp/ ra song song (serial-in/ parallel-out) 74AHC594. Để chuyển tám bit (8-bits) dữ liệu trong thanh ghi dịch bên trong ’595 ra đầu ra, vi xử lý cần tạo một lần chuyển từ thấp lên cao trên **RCLK**, clock của thanh ghi đầu ra. Việc này đưa dữ liệu mới tới các LED. **RCLK** cần được kéo trở lại mức thấp để chuẩn bị cho lần chuyển dữ liệu 8-bit tiếp theo.

Dữ liệu có mặt ở đầu ra của ’595 sẽ giữ nguyên cho đến khi quá trình trong hai đoạn trên được lặp lại cho tám bit (8-bits) dữ liệu mới. Đặc biệt, dữ liệu mới có thể được dịch vào thanh ghi dịch bên trong ’595 mà không ảnh hưởng đến các LED. Các LED sẽ chỉ được cập nhật dữ liệu mới khi có sườn lên của **RCLK**.

Nếu ta cần điều khiển nhiều hơn tám LED thì sao? Chỉ cần mắc nối tầng chân **SER** của một 74AHC594 khác vào **Q**<sub>H</sub>**’** của bộ dịch hiện có. Nối song song các chân **SRCLK** và **RCLK**. Vi xử lý sẽ cần chuyển mười sáu bit (16-bits) dữ liệu bằng mười sáu clock (16-clocks) trước khi tạo một **RCLK** cấp cho cả hai linh kiện.

Các đèn chỉ thị LED rời mà ta trình bày có thể là LED bảy đoạn (7-segment). Tuy nhiên, có các linh kiện LSI (Large Scale Integration, tích hợp mật độ lớn) có khả năng điều khiển vài chữ số bảy đoạn (7-segment). Linh kiện này nhận dữ liệu từ vi xử lý ở định dạng nối tiếp, điều khiển nhiều đoạn LED hơn số chân nó có bằng cách dồn kênh các LED. Ví dụ, xem liên kết dưới đây cho MAX6955

```
(http://www.maxim-ic.com/appnotes.cfm/appnote_number/3211)
```

## 12.5 Thanh ghi dịch vạn năng vào song song, ra song song (Parallel-in, parallel-out)

Mục đích của thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out) là nhận dữ liệu song song, dịch nó, rồi xuất nó ra như trình bày dưới đây. Thanh ghi dịch vạn năng là một linh kiện làm được mọi thứ (do-everything), ngoài chức năng vào song song/ ra song song (parallel-in/ parallel-out).

![](images/p388_1.png)

Ở trên, ta đưa bốn bit dữ liệu vào một thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out) ở **D**<sub>A</sub> **D**<sub>B</sub> **D**<sub>C</sub> **D**<sub>D</sub>. Tín hiệu điều khiển chế độ (mode control), có thể gồm nhiều đầu vào, điều khiển việc nạp song song so với việc dịch. Tín hiệu điều khiển chế độ cũng có thể điều khiển chiều dịch trong một số linh kiện thực. Dữ liệu sẽ được dịch đi một vị trí bit cho mỗi xung clock. Dữ liệu đã dịch có sẵn ở các đầu ra **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub> . ”Data in” và ”data out” được cung cấp để mắc nối tầng nhiều tầng. Tuy nhiên, ở trên, ta chỉ có thể nối tầng dữ liệu cho việc dịch phải. Ta có thể hỗ trợ nối tầng dữ liệu dịch trái (left-shift) bằng cách thêm một cặp tín hiệu chỉ sang trái, ”data in” và ”data out”, ở trên.

Các chi tiết bên trong của một thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out) dịch phải được trình bày dưới đây. Các buffer ba trạng thái (tri-state) không thực sự cần thiết cho thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out), nhưng là một phần của linh kiện thực tế (real-world) trình bày dưới đây.

![](images/p389_1.png)

74LS395 khớp với khái niệm thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out) dịch phải giả định của ta đến mức ta dùng một phiên bản đơn giản hoá quá mức của các chi tiết datasheet ở trên. Xem liên kết tới datasheet đầy đủ để biết thêm chi tiết, ở phần sau chương này.

**LD/SH’** điều khiển bộ dồn kênh AND-OR ở đầu vào dữ liệu của các FF. Nếu **LD/SH’=1**, bốn cổng AND phía trên được cho phép, cho phép đưa các đầu vào song song **D**<sub>A</sub> **D**<sub>B</sub> **D**<sub>C</sub> **D**<sub>D</sub> tới bốn đầu vào dữ liệu của FF. Hãy để ý bong bóng đảo ở đầu vào clock của bốn FF. Điều này cho biết 74LS395 clock dữ liệu ở clock đi xuống, tức là lần chuyển từ cao xuống thấp. Bốn bit dữ liệu sẽ được clock song song từ **D**<sub>A</sub> **D**<sub>B</sub> **D**<sub>C</sub> **D**<sub>D</sub> tới **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub> ở clock đi xuống tiếp theo. Trong ”linh kiện thực” này, **OC’** phải ở mức thấp nếu dữ liệu cần có sẵn ở các chân đầu ra thực tế thay vì chỉ ở các FF bên trong.

Dữ liệu đã nạp trước đó có thể được dịch phải một vị trí bit nếu **LD/SH’=0** ở các sườn clock đi xuống tiếp theo. Bốn clock sẽ dịch dữ liệu ra hết khỏi thanh ghi dịch 4-bit của ta. Dữ liệu sẽ bị mất trừ khi linh kiện của ta được mắc nối tầng từ **Q**<sub>D</sub>**’** tới **SER** của một linh kiện khác.

![](images/p389_2.png)

Ở trên, một khuôn mẫu dữ liệu được đưa vào các đầu vào **D**<sub>A</sub> **D**<sub>B</sub> **D**<sub>C</sub> **D**<sub>D</sub>. Khuôn mẫu được nạp vào **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub> . Rồi nó được dịch một bit sang phải. Dữ liệu đi vào được chỉ bằng **X**, nghĩa là ta không biết nó là gì. Chẳng hạn, nếu đầu vào (**SER**) được nối đất, ta sẽ biết dữ liệu nào (**0**) đã được dịch vào. Cũng được trình bày là việc dịch phải hai vị trí, cần hai clock.

![](images/p390_1.png)

Hình trên dùng làm tham khảo cho phần cứng liên quan đến việc dịch phải dữ liệu. Nó đơn giản đến mức chẳng đáng bận tâm, ngoại trừ để so sánh với các hình phức tạp hơn sau đây.

![](images/p390_2.png)

Việc dịch phải dữ liệu được đưa ra ở trên để tham khảo cho bộ dịch phải trước đó.

![](images/p390_3.png)

Nếu ta cần dịch trái, các FF cần được đi dây lại. Hãy so sánh với bộ dịch phải trước đó. Ngoài ra, **SI** và **SO** đã được đảo ngược. **SI** dịch tới **Q**<sub>C</sub>. **Q**<sub>C</sub> dịch tới **Q**<sub>B</sub>. **Q**<sub>B</sub> dịch tới **Q**<sub>A</sub>. **Q**<sub>A</sub> ra ở kết nối **SO**, nơi nó có thể nối tầng tới **SI** của một bộ dịch khác. Dãy dịch trái này ngược với dãy dịch phải.

![](images/p390_4.png)

Ở trên, ta dịch cùng khuôn mẫu dữ liệu đó sang trái một bit.

Có một vấn đề với hình ”shift left” (dịch trái) ở trên. Không có thị trường cho nó. Không ai sản xuất linh kiện dịch trái (shift-left). Một ”linh kiện thực” dịch theo một chiều có thể được đi dây bên ngoài để dịch theo chiều kia. Hoặc, ta có nên nói rằng không có trái hay phải trong bối cảnh một linh kiện chỉ dịch theo một chiều. Tuy nhiên, có thị trường cho một linh kiện sẽ dịch trái hoặc phải theo lệnh của một đường điều khiển. Tất nhiên, trái và phải có nghĩa trong bối cảnh đó.

![](images/p391_1.png)

Thứ ta có ở trên là một thanh ghi dịch giả định có khả năng dịch theo một trong hai chiều dưới sự điều khiển của **L’/R**. Nó được thiết lập với **L’/R=1** để dịch theo chiều bình thường, sang phải. **L’/R=1** cho phép các cổng AND của bộ dồn kênh được đánh nhãn **R**. Điều này cho phép dữ liệu đi theo đường minh hoạ bằng các mũi tên, khi có clock. Đường kết nối giống như hình ”shift right” (dịch phải) ”quá đơn giản” ở trên.

Dữ liệu dịch vào ở **SR**, tới **Q**<sub>A</sub>, tới **Q**<sub>B</sub> , tới **Q**<sub>C</sub>, nơi nó ra ở **SR cascade**. Chân này có thể điều khiển **SR** của một linh kiện khác ở bên phải.

Nếu ta đổi **L’/R** thành **L’/R=0** thì sao?

![](images/p392_1.png)

Với **L’/R=0**, các cổng AND của bộ dồn kênh được đánh nhãn **L** được cho phép, cho ra một đường, trình bày bằng các mũi tên, giống như hình ”shift left” ở trên. Dữ liệu dịch vào ở **SL**, tới **Q**<sub>C</sub>, tới **Q**<sub>B</sub>, tới **Q**<sub>A</sub>, nơi nó ra ở **SL cascade**. Chân này có thể điều khiển **SL** của một linh kiện khác ở bên trái.

Ưu điểm chính của hai hình trên minh hoạ ”thanh ghi dịch trái/ phải” là sự đơn giản. Hoạt động của điều khiển trái phải **L’/R=0** dễ theo dõi. Một linh kiện thương mại cần việc nạp dữ liệu song song như tiêu đề mục ngụ ý. Điều này xuất hiện trong hình dưới.

![](images/p392_2.png)

Giờ ta đã có thể dịch cả trái lẫn phải qua **L’/R**, hãy thêm **SH/LD’**, shift/ load (dịch/ nạp), và các cổng AND được đánh nhãn ”load” để hỗ trợ nạp song song dữ liệu từ các đầu vào **D**<sub>A</sub> **D**<sub>B</sub> **D**<sub>C</sub>. Khi **SH/LD’=0**, các cổng AND **R** và **L** bị vô hiệu hoá, các cổng AND ”load” được cho phép để chuyển dữ liệu **D**<sub>A</sub> **D**<sub>B</sub> **D**<sub>C</sub> tới các đầu vào dữ liệu của FF. Clock **CLK** tiếp theo sẽ clock dữ liệu tới **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub>. Chừng nào cùng dữ liệu đó còn có mặt, nó sẽ được nạp lại (re-loaded) ở các clock tiếp theo. Tuy nhiên, dữ liệu chỉ có mặt trong một clock sẽ bị mất khỏi các đầu ra khi nó không còn có mặt ở các đầu vào dữ liệu. Một giải pháp là nạp dữ liệu ở một clock, rồi tiến hành dịch ở bốn clock tiếp theo. Vấn đề này được khắc phục trong 74ALS299 bằng cách thêm một cổng AND nữa vào bộ dồn kênh.

Nếu **SH/LD’** được đổi thành **SH/LD’=1**, các cổng AND được đánh nhãn ”load” bị vô hiệu hoá, cho phép điều khiển trái/ phải **L’/R** đặt chiều dịch trên các cổng AND **L** hoặc **R**. Việc dịch diễn ra như trong các hình trước.

Điều duy nhất cần để tạo ra một linh kiện tích hợp khả thi là thêm cổng AND thứ tư vào bộ dồn kênh như đã ám chỉ cho 74ALS299. Điều này được trình bày ở mục tiếp theo cho linh kiện đó.

### 12.5.1 Các linh kiện vào song song/ ra song song (Parallel-in/ parallel-out) và vạn năng

Hãy xem kỹ hơn các thanh ghi dịch vào nối tiếp/ ra song song (Serial-in/ parallel-out) có sẵn dưới dạng mạch tích hợp, do Texas Instruments cung cấp. Để có datasheet đầy đủ của linh kiện, hãy theo các liên kết.

- SN74LS395A thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out) 4-bit<br>`(http://www-s.ti.com/sc/ds/sn74ls395a.pdf)`
- SN74ALS299 thanh ghi dịch vạn năng vào song song/ ra song song (parallel-in/ parallel-out) 8-bit<br>`(http://www-s.ti.com/sc/ds/sn74als299.pdf)`

![](images/p393_1.png)

Ta đã xem các chi tiết bên trong của SN74LS395A, xem hình trước ở trên, thanh ghi dịch vào song song/ ra song song (parallel-in/ parallel-out) có đầu ra ba trạng thái (tri-state) 74LS395. Ngay phía trên là ký hiệu ANSI của 74LS395.

Tại sao chỉ có bốn bit (4-bits), như **SRG4** ở trên chỉ ra? Có cả đầu vào song song lẫn đầu ra song song, cộng thêm các chân điều khiển và nguồn, không cho phép thêm bit I/O (Input/Output) nào nữa trong một vỏ DIP (Dual Inline Package) mười sáu chân (16-pin).

**R** cho biết các tầng thanh ghi dịch được reset bởi đầu vào **CLR’** (tích cực mức thấp (active low-) – nửa mũi tên đảo ở đầu vào) của phần điều khiển ở phía trên ký hiệu. **OC’**, khi ở mức thấp, (lại là mũi tên đảo) sẽ cho phép (**EN4**) bốn buffer đầu ra ba trạng thái (**Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub> ) trong phần dữ liệu. Load/shift’ (**LD/SH’**) ở chân (7) tương ứng với **M1** (load) và **M2** (shift) bên trong. Hãy tìm các tiền tố **1** và **2** ở phần còn lại của ký hiệu để biết chúng điều khiển những gì.

Clock nhạy theo sườn âm (được chỉ bằng mũi tên đảo ở chân pin-10) **C3/2**có hai chức năng. Thứ nhất, số **3** của **C3/2** tác động lên bất kỳ đầu vào nào có tiền tố **3**, chẳng hạn **2,3D** hoặc **1,3D** trong phần dữ liệu. Đó sẽ là việc nạp song song ở **A, B, C, D** do **M1** và **C3** đảm nhận đối với **1,3D**. Thứ hai, số **2** của **C3/2**-right-arrow (mũi tên phải) chỉ việc clock dữ liệu ở bất cứ đâu **2** xuất hiện trong tiền tố (**2,3D** ở chân pin-2). Như vậy, ta có việc clock dữ liệu ở **SER** vào **Q**<sub>A</sub> với chế độ **2** . Mũi tên phải sau **C3/2** đảm nhận việc dịch ở các tầng thanh ghi dịch bên trong **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub>.

Các tam giác chỉ sang phải chỉ buffer; tam giác ngược chỉ ba trạng thái (tri-state), được điều khiển bởi **EN4**. Lưu ý, tất cả các số **4** trong ký hiệu gắn với **EN** thường bị lược bỏ. Các tầng **Q**<sub>B</sub> **Q**<sub>C</sub> được hiểu là có cùng thuộc tính như **Q**<sub>D</sub>. **Q**<sub>D</sub>**’** nối tầng tới **SER** của vỏ IC tiếp theo ở bên phải.

![](images/p394_1.png)

Bảng trên, rút gọn từ datasheet ’299, tóm tắt hoạt động của thanh ghi dịch/ lưu trữ vạn năng 74ALS299. Theo liên kết ’299 ở trên để biết đầy đủ chi tiết. Các cổng của bộ Dồn kênh **R**, **L**, **load** hoạt động như trong các hình ”thanh ghi dịch trái/ phải” trước đó. Khác biệt là các đầu vào chế độ **S1** và **S0** chọn dịch trái, dịch phải và nạp với chế độ đặt là **S1 S0 =** tới **01**, **10**, và **11** tương ứng như trình bày trong bảng, lần lượt cho phép các cổng dồn kênh **L**, **R** và **load**. Xem bảng. Một khác biệt nhỏ là đường nạp song song từ các đầu ra ba trạng thái (tri-state). Thực ra các buffer ba trạng thái (tri-state) bị (phải bị) vô hiệu hoá bởi **S1 S0 = 11** để thả nổi *bus* I/O dùng làm đầu vào. Bus là một tập hợp các tín hiệu tương tự nhau. Các đầu vào được đưa tới **A**, **B** tới **H** (cùng các chân như **Q**<sub>A</sub>, **Q**<sub>B</sub> , tới **Q**<sub>H</sub> ) và được dẫn tới cổng **load** trong các bộ dồn kênh, rồi tới các đầu vào **D** của các FF. Dữ liệu được nạp song song ở một xung clock.

Cổng dồn kênh mới duy nhất là cổng AND được đánh nhãn **hold** (giữ), được cho phép bởi **S1 S0 = 00**. Cổng **hold** cho phép một đường từ đầu ra **Q** của FF trở lại cổng **hold**, tới đầu vào D của cùng FF đó. Kết quả là với chế độ **S1 S0 = 00**, đầu ra liên tục được nạp lại (re-loaded) ở mỗi xung clock mới. Như vậy, dữ liệu được giữ. Điều này được tóm tắt trong bảng.

Để đọc dữ liệu từ các đầu ra **Q**<sub>A</sub>, **Q**<sub>B</sub>, tới **Q**<sub>H</sub> , các buffer ba trạng thái (tri-state) phải được cho phép bởi **OE2’, OE1’ =00** và chế độ =**S1 S0 = 00, 01, hoặc 10**. Nghĩa là, chế độ là bất kỳ chế độ nào ngoại trừ **load**. Xem bảng thứ hai.

![](images/p395_1.png)

Dữ liệu dịch phải từ một vỏ IC ở bên trái dịch vào ở đầu vào **SR**. Mọi dữ liệu được dịch ra bên phải từ tầng Q<sub>H</sub> nối tầng sang phải qua Q<sub>H</sub>’. Đầu ra này không bị ảnh hưởng bởi các buffer ba trạng thái (tri-state). Dãy dịch phải với **S1 S0 = 10** là:

SR > Q<sub>A</sub> > Q<sub>B</sub> > Q<sub>C</sub> > Q<sub>D</sub> > Q<sub>E</sub> > Q<sub>F</sub> > Q<sub>G</sub> > Q<sub>H</sub> (Q<sub>H</sub>’)

Dữ liệu dịch trái từ một vỏ IC ở bên phải dịch vào ở đầu vào **SL**. Mọi dữ liệu được dịch ra bên trái từ tầng Q<sub>A</sub> nối tầng sang trái qua Q<sub>A</sub>’, cũng không bị ảnh hưởng bởi các buffer ba trạng thái (tri-state). Dãy dịch trái với **S1 S0 = 01** là:

(Q<sub>A</sub>’) Q<sub>A</sub> < Q<sub>B</sub> < Q<sub>C</sub> < Q<sub>D</sub> < Q<sub>E</sub> < Q<sub>F</sub> < Q<sub>G</sub> < Q<sub>H</sub> (Q<sub>SL</sub>’)

Việc dịch có thể diễn ra khi các buffer ba trạng thái (tri-state) bị vô hiệu hoá bởi một trong **OE2’** hoặc **OE1’ = 1**. Tuy nhiên, các đầu ra nội dung thanh ghi sẽ không truy cập được. Xem bảng.

![](images/p396_1.png)

Ký hiệu ANSI ”sạch” của thanh ghi dịch vạn năng vào song song/ ra song song (parallel-in/ parallel-out) 8-bit có đầu ra ba trạng thái (tri-state) SN74ALS299 được trình bày ở trên để tham khảo.

![](images/p396_2.png)

Phiên bản có chú thích của ký hiệu ANSI được trình bày để làm rõ thuật ngữ chứa trong đó. Lưu ý rằng chế độ ANSI (S0 S1) bị đảo ngược so với thứ tự (S1 S0) dùng trong bảng trước. Điều đó đảo ngược các số chế độ thập phân (1 & 2). Dù sao đi nữa, ta hoàn toàn khớp với datasheet chính thức, sao chép cả sự không nhất quán này.

### 12.5.2 Ứng dụng thực tế

Sơ đồ khối Báo động với bàn phím từ xa được lặp lại dưới đây. Trước đây, ta đã xây dựng bộ đọc bàn phím và màn hiển thị từ xa như các khối riêng. Giờ ta sẽ kết hợp cả bàn phím và màn hiển thị vào một khối duy nhất bằng một thanh ghi dịch vạn năng. Dù tách riêng trong sơ đồ, Bàn phím và Màn hiển thị đều nằm trong cùng một vỏ từ xa.

![](images/p397_1.png)

Ta sẽ nạp song song dữ liệu bàn phím vào thanh ghi dịch trong một xung clock duy nhất, rồi dịch nó ra tới hộp báo động chính. Cùng lúc đó, ta sẽ dịch dữ liệu LED từ thiết bị báo động chính tới thanh ghi dịch từ xa để thắp sáng các LED. Ta sẽ đồng thời dịch dữ liệu bàn phím ra và dữ liệu LED vào thanh ghi dịch.

![](images/p398_1.png)

Tám LED và resistor hạn dòng được nối vào tám chân I/O của thanh ghi dịch vạn năng 74ALS299. Các LED chỉ có thể được điều khiển trong Mode 3 (chế độ ba) với **S1=0 S0=0**. Các chân cho phép ba trạng thái **OE1’** và **OE2’** được nối đất để cho phép vĩnh viễn các đầu ra ba trạng thái trong các chế độ **0, 1, 2**. Điều đó sẽ làm các LED sáng (nhấp nháy) trong khi dịch. Nếu điều này là vấn đề, **EN1**’ và **EN2’** có thể được bỏ nối đất và nối song song với **S1** và **S0** tương ứng để chỉ cho phép các buffer ba trạng thái và thắp sáng các LED trong chế độ giữ, chế độ **3**. Hãy giữ cho ví dụ này đơn giản.

Trong khi nạp song song, **S0=1** được đảo thành 0, cho phép tám buffer ba trạng thái nối đất các cần gạt switch. Các tiếp điểm switch phía trên, đang hở, được kéo lên logic cao bởi tổ hợp resistor-LED ở tám đầu vào. Bất kỳ switch nào đóng sẽ ngắn mạch đầu vào xuống thấp. Ta nạp song song dữ liệu switch vào **’299** ở clock **t0** khi cả **S0** và **S1** đều ở mức cao. Xem các dạng sóng dưới.

![](images/p399_1.png)

Một khi **S0** xuống thấp, tám clock (**t0** tới**t8**) dịch dữ liệu đóng switch ra khỏi **’299** qua chân **Q**<sub>h</sub>**’**. Cùng lúc đó, dữ liệu LED mới được dịch vào ở **SR** của **299** bởi cùng tám clock đó. Dữ liệu LED thay thế dữ liệu đóng switch khi việc dịch tiến triển.

Sau clock dịch thứ 8, **t8**, **S1** xuống thấp để cho ra chế độ giữ (**S1 S0 = 00**). Dữ liệu trong thanh ghi dịch giữ nguyên ngay cả khi có thêm clock, chẳng hạn **T9**, **t10**, v.v. Các dạng sóng này đến từ đâu? Chúng có thể được tạo bởi một vi xử lý nếu tốc độ clock không quá 100 kHz, trong trường hợp đó, tạo bất kỳ clock nào sau **t8** sẽ là bất tiện. Nếu clock ở dải megahertz, clock sẽ chạy liên tục. Clock, **S1** và **S0** sẽ được tạo bởi logic digital, không trình bày ở đây.

## 12.6 Bộ đếm vòng

Nếu đầu ra của một thanh ghi dịch được hồi tiếp về đầu vào, kết quả là một bộ đếm vòng. Khuôn mẫu dữ liệu chứa trong thanh ghi dịch sẽ tuần hoàn chừng nào còn có xung clock. Ví dụ, khuôn mẫu dữ liệu sẽ lặp lại mỗi bốn xung clock trong hình dưới. Tuy nhiên, ta phải nạp một khuôn mẫu dữ liệu. Toàn số **0** hay toàn số **1** thì không tính. Một mức logic liên tục từ điều kiện như vậy có hữu ích không?

![](images/p399_2.png)

Ta chuẩn bị cho việc nạp dữ liệu vào thanh ghi dịch vào song song/ ra nối tiếp (parallel-in/ serial-out) được cấu hình thành bộ đếm vòng dưới đây. Có thể nạp bất kỳ khuôn mẫu ngẫu nhiên nào. Khuôn mẫu hữu ích nói chung nhất là một số **1** duy nhất.

![](images/p400_1.png)

Nạp số nhị phân **1000** vào bộ đếm vòng, ở trên, trước khi dịch cho ra một khuôn mẫu có thể quan sát được. Khuôn mẫu dữ liệu cho một tầng lặp lại mỗi bốn xung clock trong ví dụ bốn tầng (4-stage) của ta. Các dạng sóng của cả bốn tầng trông giống nhau, ngoại trừ độ trễ một thời điểm clock từ tầng này sang tầng kế tiếp. Xem hình dưới.

![](images/p400_2.png)

Mạch trên là một bộ đếm chia **4**. So sánh đầu vào clock với bất kỳ đầu ra nào cho thấy tỷ số tần số là 4:1. Ta sẽ cần bao nhiêu tầng cho một bộ đếm vòng chia 10? Mười tầng sẽ tuần hoàn số **1** mỗi **10** xung clock.

![](images/p401_1.png)

Một phương pháp thay thế để khởi tạo bộ đếm vòng về **1000** được trình bày ở trên. Các dạng sóng dịch giống hệt các dạng sóng ở trên, lặp lại mỗi xung clock thứ tư. Yêu cầu khởi tạo là một nhược điểm của bộ đếm vòng so với bộ đếm thông thường. Tối thiểu, nó phải được khởi tạo khi cấp nguồn (power-up) vì không có cách nào đoán trước các flip-flops sẽ ở trạng thái nào khi cấp nguồn. Về lý thuyết, việc khởi tạo sẽ không bao giờ cần lại nữa. Trong thực tế, các flip-flops cuối cùng có thể bị nhiễu làm hỏng, phá huỷ khuôn mẫu dữ liệu. Một bộ đếm ”tự sửa sai”, như bộ đếm nhị phân đồng bộ thông thường, sẽ tin cậy hơn.

![](images/p401_2.png)

Bộ đếm đồng bộ nhị phân ở trên chỉ cần hai tầng, nhưng cần các cổng giải mã. Bộ đếm vòng có nhiều tầng hơn, nhưng tự giải mã, tiết kiệm được các cổng giải mã ở trên. Một nhược điểm khác của bộ đếm vòng là nó không ”tự khởi động”. Nếu ta cần các đầu ra đã giải mã, bộ đếm vòng trông hấp dẫn, đặc biệt nếu phần lớn logic nằm trong một vỏ thanh ghi dịch duy nhất. Nếu không, bộ đếm nhị phân thông thường không có bộ giải mã sẽ ít phức tạp hơn.

![](images/p402_1.png)

Các dạng sóng giải mã từ bộ đếm nhị phân đồng bộ giống hệt các dạng sóng bộ đếm vòng trước. Dãy đếm là (**Q**<sub>A</sub> **Q**<sub>B</sub>**)** = (**00 01 10 11**).

### 12.6.1 Bộ đếm Johnson

*Bộ đếm vòng đuôi đảo* (*switch-tail ring counter*), còn được biết đến là *bộ đếm Johnson* (*Johnson counter*), khắc phục một số hạn chế của bộ đếm vòng. Giống như bộ đếm vòng, bộ đếm Johnson là một thanh ghi dịch được hồi tiếp về chính nó. Nó cần một nửa số tầng của một bộ đếm vòng tương đương cho một tỷ số chia cho trước. Nếu đầu ra bù của một bộ đếm vòng được hồi tiếp về đầu vào thay cho đầu ra thật, kết quả là một bộ đếm Johnson. Khác biệt giữa bộ đếm vòng và bộ đếm Johnson là đầu ra nào của tầng cuối cùng được hồi tiếp (Q hay Q’). Hãy so sánh kỹ kết nối hồi tiếp dưới đây với bộ đếm vòng trước.

![](images/p402_2.png)

Kết nối hồi tiếp ”đảo ngược” này có tác động sâu sắc lên hành vi của các mạch vốn tương tự nhau. Tuần hoàn một số **1** duy nhất quanh bộ đếm vòng chia clock đầu vào cho một hệ số bằng số tầng. Trong khi đó, bộ đếm Johnson chia cho một hệ số bằng hai lần số tầng. Ví dụ, một bộ đếm vòng bốn tầng (4-stage) chia cho **4**. Một bộ đếm Johnson bốn tầng (4-stage) chia cho **8**.

Khởi động một bộ đếm Johnson bằng cách xoá tất cả các tầng về **0** trước clock đầu tiên. Việc này thường được làm vào lúc cấp nguồn (power-up). Tham khảo hình dưới, clock đầu tiên dịch ba số **0** từ ( **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> ) sang phải vào ( **Q**<sub>B</sub> **Q**<sub>C</sub> **Q**<sub>D</sub>). Số **1** ở **Q**<sub>D</sub>**’** (phần bù của Q) được dịch trở lại vào **Q**<sub>A</sub>. Như vậy, ta bắt đầu dịch các số **1** sang phải, thay thế các số **0**. Trong khi bộ đếm vòng tuần hoàn một số **1** duy nhất, bộ đếm Johnson bốn tầng (4-stage) tuần hoàn bốn số **0** rồi bốn số **1** cho một khuôn mẫu 8-bit, rồi lặp lại.

![](images/p403_1.png)

Các dạng sóng trên minh hoạ rằng bộ đếm Johnson tạo ra các sóng vuông nhiều pha (multi-phase). Khối bốn tầng (4-stage) ở trên tạo ra bốn pha chồng lấn có chu kỳ làm việc 50%. Sẽ cần bao nhiêu tầng để tạo một bộ dạng sóng ba pha? Ví dụ, một bộ đếm Johnson ba tầng, được điều khiển bởi một clock 360 Hertz, sẽ tạo ra ba sóng vuông lệch pha 120<sup>o</sup> ở 60 Hertz.

Các đầu ra của các flip-flops trong bộ đếm Johnson dễ giải mã thành một trạng thái duy nhất. Chẳng hạn dưới đây, tám trạng thái của một bộ đếm Johnson bốn tầng (4-stage) được giải mã bởi không quá một cổng hai đầu vào cho mỗi trạng thái. Trong ví dụ của ta, tám cổng hai đầu vào giải mã các trạng thái cho bộ đếm Johnson ví dụ của ta.

![](images/p404_1.png)

Dù bộ đếm Johnson dài bao nhiêu, cũng chỉ cần các cổng giải mã hai đầu vào (2-input). Lưu ý, ta có thể đã dùng các đầu vào không đảo cho các cổng **AND** bằng cách đổi đầu vào cổng từ thật sang đảo ở các FF, **Q** thành **Q’**, (và ngược lại). Tuy nhiên, ta đang cố làm cho sơ đồ trên khớp với datasheet của CD4022B, sát nhất có thể trong thực tế.

![](images/p404_2.png)

Ở trên, bốn sóng vuông lệch pha **Q**<sub>A</sub> tới **Q**<sub>D</sub> của ta được giải mã thành tám tín hiệu (**G**<sub>0</sub> tới **G**<sub>7</sub>), tích cực trong một chu kỳ clock trên một chu trình đầy đủ tám clock (8-clock). Ví dụ, **G**<sub>0</sub> tích cực mức cao khi cả **Q**<sub>A</sub> lẫn **Q**<sub>D</sub> đều ở mức thấp. Như vậy, các cặp đầu ra thanh ghi khác nhau xác định từng trạng thái trong tám trạng thái của bộ đếm Johnson ví dụ của ta.

![](images/p405_1.png)

Ở trên là sơ đồ bên trong đầy đủ hơn của bộ đếm Johnson CD4022B. Xem datasheet của nhà sản xuất để biết các chi tiết nhỏ bị lược bỏ. Bổ sung mới chủ yếu cho sơ đồ so với các hình trước là *bộ phát hiện trạng thái không được phép* (*disallowed state detector*) gồm hai cổng **NOR**. Hãy xem bảng trạng thái lồng bên trong. Có tám trạng thái cho phép (8-permissible) như liệt kê trong bảng. Vì bộ dịch của ta có bốn flip-flops, có tổng cộng mười sáu trạng thái (16-states), trong đó có tám trạng thái không được phép (8-disallowed). Đó sẽ là những trạng thái không được liệt kê trong bảng.

Về lý thuyết, ta sẽ không rơi vào bất kỳ trạng thái không được phép nào chừng nào thanh ghi dịch được **RESET** trước lần dùng đầu tiên. Tuy nhiên, trong ”thế giới thực”, sau nhiều ngày hoạt động liên tục, do nhiễu không lường trước, nhiễu loạn đường dây điện, sét đánh gần, v.v., bộ đếm Johnson có thể rơi vào một trong các trạng thái không được phép. Với các ứng dụng độ tin cậy cao, ta cần tính đến khả năng nhỏ nhoi này. Nghiêm trọng hơn là trường hợp mạch không được xoá khi cấp nguồn (power-up). Trong trường hợp này, không có cách nào biết mạch sẽ khởi động ở trạng thái nào trong mười sáu trạng thái (16-states). Một khi ở trong một trạng thái không được phép, bộ đếm Johnson sẽ không trở về bất kỳ trạng thái cho phép nào nếu không có can thiệp. Đó là mục đích của các cổng **NOR**.

Hãy xem bảng để tìm dãy (**Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub>) = (**010**). Dãy này không xuất hiện ở đâu trong bảng các trạng thái cho phép. Vì vậy (**010**) là không được phép. Nó không bao giờ nên xảy ra. Nếu nó xảy ra, bộ đếm Johnson đang ở trạng thái không được phép, và cần thoát ra tới bất kỳ trạng thái cho phép nào. Giả sử (**Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub>) = (**010**). Cổng **NOR** thứ hai sẽ thay **Q**<sub>B</sub> = **1** bằng một số **0** ở đầu vào **D** của FF **Q**<sub>C</sub>. Nói cách khác, **010** vi phạm được thay bằng **000**. Và **000**, có xuất hiện trong bảng, sẽ được dịch sang phải. Có nhiều dãy ba số không (triple-0) trong bảng. Đây là cách các cổng **NOR** đưa bộ đếm Johnson ra khỏi trạng thái không được phép tới một trạng thái cho phép.

Không phải mọi trạng thái không được phép đều chứa dãy **010**. Tuy nhiên, sau vài clock, dãy này sẽ xuất hiện, nên cuối cùng mọi trạng thái không được phép đều sẽ được thoát ra. Nếu mạch được cấp nguồn (powered-up) mà không có **RESET**, các đầu ra sẽ không đoán trước được trong vài clock cho đến khi đạt tới một trạng thái cho phép. Nếu đây là vấn đề với một ứng dụng cụ thể, hãy bảo đảm **RESET** khi cấp nguồn (power-up).

**Các linh kiện bộ đếm Johnson**

Có sẵn một cặp linh kiện bộ đếm Johnson dạng mạch tích hợp với các trạng thái đầu ra đã được giải mã. Ta đã xem logic bên trong của CD4017 khi bàn về bộ đếm Johnson. Các linh kiện series 4000 có thể hoạt động từ nguồn cấp 3V tới 15V. Linh kiện 74HC’, được thiết kế để tương thích TTL, có thể hoạt động từ nguồn 2V tới 6V, đếm nhanh hơn, và có khả năng điều khiển đầu ra lớn hơn. Để có datasheet đầy đủ của linh kiện, hãy theo các liên kết.

- CD4017 bộ đếm Johnson với 10 đầu ra đã giải mã<br>CD4022 bộ đếm Johnson với 8 đầu ra đã giải mã<br>`(http://www-s.ti.com/sc/ds/cd4017b.pdf)`
- 74HC4017 bộ đếm Johnson, 10 đầu ra đã giải mã<br>`(http://www-s.ti.com/sc/ds/cd74hc4017.pdf)`

![](images/p406_1.png)

Ký hiệu ANSI của các bộ đếm Johnson *modulo*-10 (chia 10) và modulo-8 được trình bày ở trên. Ký hiệu mang đặc điểm của một bộ đếm hơn là một dẫn xuất của thanh ghi dịch, dù thực chất nó là vậy. Các dạng sóng cho CD4022 modulo-8 và hoạt động của nó đã được trình bày trước đây. Bộ đếm thập phân CD4017B/ 74HC4017 là một bộ đếm Johnson năm tầng (5-stage) với mười đầu ra đã giải mã. Hoạt động và dạng sóng tương tự CD4017. Thực tế, CD4017 và CD4022 đều được mô tả chi tiết trên cùng một datasheet. Xem các liên kết trên. 74HC4017 là một phiên bản hiện đại hơn của bộ đếm thập phân.

Các linh kiện này được dùng khi cần các đầu ra đã giải mã thay vì các đầu ra nhị phân hay BCD (Binary Coded Decimal) có ở các bộ đếm thông thường. Giải mã nghĩa là mỗi lúc chỉ một đường trong mười đường tích cực đối với ’4017, thay cho mã BCD bốn bit ở đầu ra các bộ đếm thông thường. Xem các dạng sóng trước cho việc giải mã một trong tám (1-of-8) của bộ đếm Johnson bát phân ’4022.

**Ứng dụng thực tế**

![](images/p407_1.png)

Bộ đếm Johnson ở trên dịch một LED sáng mỗi một phần năm giây quanh vòng mười LED. Lưu ý rằng 74HC4017 được dùng thay cho ’40017 *(ghi chú: đúng là ’4017)* vì linh kiện trước có khả năng điều khiển dòng điện lớn hơn. Theo datasheet (ở liên kết trên), khi hoạt động ở V<sub>CC</sub>= 5V, V<sub>OH</sub> = 4.6V ở 4ma. Nói cách khác, các đầu ra có thể cấp 4 ma ở 4.6 V để điều khiển LED. Hãy nhớ rằng LED thường được điều khiển với dòng điện 10 tới 20 ma. Tuy nhiên, chúng vẫn nhìn thấy được ở mức thấp tới 1 ma. Mạch đơn giản này minh hoạ một ứng dụng của ’HC4017. Cần một màn hiển thị sáng cho một mô hình trưng bày? Khi đó, hãy dùng các buffer đảo để điều khiển cathode của các LED được kéo lên nguồn cấp bởi các resistor anode giá trị thấp hơn.

Bộ định thời 555, đóng vai trò multivibrator không trạng thái bền (astable), tạo ra tần số clock được quyết định bởi R<sub>1</sub> R<sub>2</sub> C<sub>1</sub>. Clock này điều khiển 74HC4017 đi một bước mỗi clock, như được chỉ ra bởi một LED duy nhất sáng trên vòng. Lưu ý, nếu 555 không điều khiển chân clock của ’4015 *(ghi chú: đúng là ’4017)* một cách tin cậy, hãy cho nó đi qua một tầng buffer đơn giữa 555 và ’4017. Một R<sub>2</sub> biến đổi có thể thay đổi tốc độ bước. Giá trị tụ tách ghép C<sub>2</sub> không quan trọng. Nên đặt một tụ tương tự giữa chân nguồn và chân đất của ’4017.

![](images/p408_1.png)

Bộ đếm Johnson ở trên tạo ra các sóng vuông ba pha (3-phase), lệch pha nhau 60<sup>o</sup> đối với (**Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub>). Tuy nhiên, ta cần các dạng sóng lệch pha 120<sup>o</sup> cho các ứng dụng power (xem Tập II, AC). Chọn **P**<sub>1</sub>**=Q**<sub>A</sub> **P**<sub>2</sub>**=Q**<sub>C</sub> **P**<sub>3</sub>**=Q**<sub>B</sub>**’** cho ra độ lệch pha 120<sup>o</sup> mong muốn. Xem hình dưới. Nếu các tín hiệu này (**P**<sub>1</sub> **P**<sub>2</sub> **P**<sub>3</sub>) được lọc thông thấp (low-pass) thành sóng sin và được khuếch đại, đây có thể là khởi đầu của một nguồn cấp ba pha (3-phase). Ví dụ, bạn có cần điều khiển một động cơ máy bay nhỏ ba pha (3-phase) 400 Hz không? Khi đó, hãy đưa 6x 400Hz vào **CLOCK** của mạch trên. Lưu ý rằng tất cả các dạng sóng này đều có chu kỳ làm việc 50%.

![](images/p408_2.png)

Mạch dưới đây tạo ra các dạng sóng ba pha (3-phase) không chồng lấn, chu kỳ làm việc nhỏ hơn 50%, để điều khiển động cơ bước ba pha (3-phase).

![](images/p409_1.png)

Ở trên, ta giải mã các đầu ra chồng lấn **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> thành các đầu ra không chồng lấn (non-overlapping) **P**<sub>0</sub> **P**<sub>1</sub> **P**<sub>2</sub> như trình bày dưới đây. Các dạng sóng này điều khiển một động cơ bước ba pha (3-phase) sau khi được khuếch đại thích hợp từ mức miliampe lên mức phân số ampe bằng các mạch điều khiển ULN2003 trình bày ở trên, hoặc mạch điều khiển cặp Darlington bằng linh kiện rời trình bày trong mạch sau đây. Không tính mạch điều khiển động cơ, mạch này cần ba vỏ IC (Integrated Circuit, mạch tích hợp): hai vỏ FF loại ”D” kép và một vỏ bốn cổng NAND.

![](images/p409_2.png)

![](images/p410_1.png)

Một CD4017 duy nhất, ở trên, tạo ra các dạng sóng động cơ bước ba pha (3-phase) cần thiết trong mạch trên bằng cách xoá bộ đếm Johnson ở số đếm **3**. Số đếm **3** tồn tại chưa tới một micro giây trước khi nó tự xoá. Các số đếm khác (**Q**<sub>0</sub>**=G**<sub>0</sub> **Q**<sub>1</sub>**=G**<sub>1</sub> **Q**<sub>2</sub>**=G**<sub>2</sub>) mỗi số giữ nguyên trong cả một chu kỳ clock.

Các mạch điều khiển bằng transistor lưỡng cực Darlington trình bày ở trên là sự thay thế cho mạch bên trong của ULN2003. Thiết kế mạch điều khiển nằm ngoài phạm vi chương điện tử digital này. Có thể dùng một trong hai mạch điều khiển với một trong hai mạch tạo dạng sóng.

![](images/p410_2.png)

Các dạng sóng trên có ý nghĩa nhất trong bối cảnh logic bên trong của CD4017 trình bày trước đó trong mục này. Tuy vậy, các phương trình cổng **AND** cho bộ giải mã bên trong được trình bày. Các tín hiệu **Q**<sub>A</sub> **Q**<sub>B</sub> **Q**<sub>C</sub> là các đầu ra thanh ghi dịch trực tiếp của bộ đếm Johnson, không có trên sơ đồ chân (pin-outs). Dạng sóng **Q**<sub>D</sub> cho thấy việc reset **’4017** mỗi ba clock. **Q**<sub>0</sub> **Q**<sub>1</sub> **Q**<sub>2</sub>, v.v. là các đầu ra đã giải mã thực sự có ở các chân đầu ra.

![](images/p411_1.png)

Ở trên, ta tạo các dạng sóng để điều khiển một *động cơ bước đơn cực* (*unipolar stepper motor*), chỉ cần một cực tính của tín hiệu điều khiển. Nghĩa là, ta không phải đảo cực tính điều khiển các cuộn dây. Điều này đơn giản hoá mạch điều khiển power giữa ’4017 và động cơ. Có thể thay ULN3003 *(ghi chú: đúng là ULN2003)* bằng các cặp Darlington từ sơ đồ trước.

![](images/p411_2.png)

Một lần nữa, CD4017B tạo ra các dạng sóng cần thiết với một lần reset sau số đếm cuối. Các đầu ra đã giải mã **Q**<sub>0</sub> **Q**<sub>1</sub> **Q**<sub>2</sub> **Q**<sub>3</sub> lần lượt điều khiển các cuộn dây động cơ bước, với **Q**<sub>4</sub> reset bộ đếm ở cuối mỗi nhóm bốn xung.

## 12.7 Tài liệu tham khảo

DataSheetCatalog.com http://www.datasheetcatalog.com/

http://www.st.com/stonline/psearch/index.htm chọn standard logics

http://www.st.com/stonline/books/pdf/docs/2069.pdf

http://www.ti.com/ (Products, Logic, Product Tree)
