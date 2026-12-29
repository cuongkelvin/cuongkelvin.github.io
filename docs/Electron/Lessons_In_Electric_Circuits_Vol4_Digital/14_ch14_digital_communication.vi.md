# Chương 14: TRUYỀN THÔNG DIGITAL (DIGITAL COMMUNICATION)

## 14.1 Giới thiệu

Trong thiết kế các hệ thống digital lớn và phức tạp, thường cần có một thiết bị truyền thông tin digital tới và từ các thiết bị khác. Một ưu điểm của thông tin digital là nó có xu hướng chống chịu lỗi truyền và lỗi diễn giải tốt hơn nhiều so với thông tin được biểu diễn ở môi trường analog. Điều này giải thích sự rõ ràng của các kết nối điện thoại mã hoá digital (digitally-encoded), đĩa âm thanh compact, và phần lớn sự nhiệt tình của cộng đồng kỹ thuật đối với công nghệ truyền thông digital. Tuy nhiên, truyền thông digital có những cạm bẫy riêng, và có vô số cách khác nhau và không tương thích để gửi nó. Hy vọng chương này sẽ giúp bạn hiểu những điều cơ bản về truyền thông digital, các ưu điểm, nhược điểm và những lưu ý thực tế của nó.

Giả sử ta được giao nhiệm vụ giám sát từ xa mực nước của một bồn chứa nước. Công việc của ta là thiết kế một hệ thống đo mực nước trong bồn và gửi thông tin này tới một địa điểm ở xa để người khác có thể giám sát. Đo mực bồn khá dễ, và có thể được thực hiện bằng nhiều loại thiết bị khác nhau, như switch phao, bộ phát áp suất, bộ dò mực siêu âm, đầu dò điện dung, cảm biến biến dạng (strain gauge), hay bộ dò mực bằng radar.

Để minh hoạ, ta sẽ dùng một thiết bị đo mực (level-measuring) analog có tín hiệu đầu ra 4-20 mA. 4 mA biểu diễn mực bồn 0%, 20 mA biểu diễn mực bồn 100%, và bất kỳ giá trị nào giữa 4 và 20 mA biểu diễn mực bồn nằm tỷ lệ giữa 0% và 100%. Nếu muốn, ta có thể đơn giản gửi tín hiệu dòng điện analog 4-20 milliamp này tới địa điểm giám sát từ xa bằng một cặp dây đồng, ở đó nó sẽ điều khiển một đồng hồ bảng nào đó, có thang đo được hiệu chuẩn để phản ánh độ sâu nước trong bồn, theo bất kỳ đơn vị đo nào ưa thích.

![](images/p441_1.png)

Hệ thống truyền thông analog này sẽ đơn giản và bền vững. Với nhiều ứng dụng, nó sẽ đáp ứng hoàn hảo nhu cầu của ta. Nhưng nó không phải là cách *duy nhất* để hoàn thành công việc. Nhằm tìm hiểu các kỹ thuật digital, ta sẽ tìm hiểu các phương pháp khác để giám sát bồn chứa giả định này, dù phương pháp analog vừa mô tả có thể là thực tế nhất.

Hệ thống analog, dù đơn giản, vẫn có những hạn chế. Một trong số đó là vấn đề nhiễu tín hiệu analog. Vì mực nước của bồn được biểu diễn bằng độ lớn dòng điện DC trong mạch, mọi ”nhiễu” trong tín hiệu này sẽ bị diễn giải thành thay đổi mực nước. Khi không có nhiễu, đồ thị tín hiệu dòng điện theo thời gian cho mực bồn ổn định 50% sẽ trông như thế này:

![](images/p441_2.png)

Chẳng hạn, nếu dây của mạch này được bố trí quá gần các dây mang power AC 60 Hz, ghép cảm ứng và ghép điện dung có thể tạo ra một tín hiệu ”nhiễu” giả xâm nhập vào mạch vốn là DC này. Dù trở kháng thấp của một vòng 4-20 mA (thường là 250 Ω) có nghĩa là các điện áp nhiễu nhỏ bị tải đáng kể (và do đó bị suy giảm bởi sự kém hiệu quả của ghép điện dung/cảm ứng do các dây power tạo thành), nhiễu như vậy vẫn có thể đủ đáng kể để gây vấn đề đo lường:

![](images/p442_1.png)

Ví dụ trên hơi phóng đại, nhưng khái niệm hẳn đã rõ: *bất kỳ* nhiễu điện nào xâm nhập vào một hệ thống đo analog đều sẽ bị diễn giải thành thay đổi của đại lượng được đo. Một cách chống lại vấn đề này là biểu diễn mực nước của bồn bằng tín hiệu digital thay vì tín hiệu analog. Ta có thể làm điều này một cách rất thô sơ bằng cách thay thiết bị phát analog bằng một bộ switch mực nước gắn ở các độ cao khác nhau trên bồn:

![](images/p442_2.png)

Mỗi switch này được đi dây để đóng một mạch, gửi dòng điện tới từng đèn riêng gắn trên một bảng ở địa điểm giám sát. Khi mỗi switch đóng, đèn tương ứng của nó sẽ sáng, và bất kỳ ai nhìn vào bảng sẽ thấy một biểu diễn mực bồn bằng năm đèn (5-lamp).

Vì mỗi mạch đèn có bản chất digital – hoặc *bật* 100% hoặc *tắt* 100% – nhiễu điện từ các dây khác dọc đường đi có tác động lên độ chính xác đo ở đầu giám sát ít hơn nhiều so với trường hợp tín hiệu analog. Sẽ cần một lượng nhiễu *khổng lồ* để làm một tín hiệu ”tắt” bị diễn giải thành tín hiệu ”bật”, hoặc ngược lại. Khả năng chống nhiễu điện tương đối là một ưu điểm mà mọi dạng truyền thông digital đều có so với analog.

Giờ ta đã biết tín hiệu digital chống chịu lỗi do ”nhiễu” gây ra tốt hơn nhiều, hãy cải tiến hệ thống đo mực bồn này. Chẳng hạn, ta có thể tăng độ phân giải của hệ thống đo bồn này bằng cách thêm switch, để xác định mực nước chính xác hơn. Giả sử ta lắp 16 switch dọc chiều cao bồn thay vì năm. Điều này sẽ cải thiện đáng kể độ phân giải đo, nhưng phải trả giá bằng việc tăng mạnh số dây cần kéo giữa bồn và địa điểm giám sát. Một cách giảm chi phí đi dây này là dùng một bộ mã hoá ưu tiên để nhận 16 switch và tạo ra một số nhị phân biểu diễn cùng thông tin đó:

![](images/p443_1.png)

Giờ chỉ cần 4 dây (cộng với dây đất và dây nguồn cần thiết) để truyền thông tin, thay vì 16 dây (cộng với dây đất và dây nguồn). Ở địa điểm giám sát, ta sẽ cần một loại thiết bị hiển thị nào đó có thể nhận dữ liệu nhị phân 4-bit và tạo ra màn hiển thị dễ đọc (easy-to-read) cho người xem. Một bộ giải mã, được đi dây để nhận dữ liệu 4-bit làm đầu vào và thắp sáng một trong mười sáu (1-of-16) đèn đầu ra, có thể được dùng cho việc này, hoặc ta có thể dùng một mạch giải mã/điều khiển 4-bit để điều khiển một loại màn hiển thị chữ số nào đó.

Tuy vậy, độ phân giải 1/16 chiều cao bồn có thể vẫn chưa đủ tốt cho ứng dụng của ta. Để phân giải mực nước tốt hơn, ta cần nhiều bit hơn ở đầu ra nhị phân. Ta có thể thêm nhiều switch nữa, nhưng việc này nhanh chóng trở nên không thực tế. Một lựa chọn tốt hơn là gắn lại (re-attach) thiết bị phát analog ban đầu vào bồn và chuyển đổi bằng điện tử đầu ra analog 4-20 milliamp của nó thành một số nhị phân có nhiều bit hơn hẳn mức thực tế có thể đạt được khi dùng một bộ switch mực rời. Vì nhiễu điện mà ta cố tránh gặp phải dọc đường dây dài từ bồn tới địa điểm giám sát, việc chuyển đổi A/D này có thể diễn ra tại bồn (nơi ta có tín hiệu 4-20 mA ”sạch”). Có nhiều phương pháp chuyển tín hiệu analog sang digital, nhưng ta sẽ bỏ qua thảo luận chuyên sâu (in-depth) về các kỹ thuật đó và tập trung vào chính việc truyền tín hiệu digital.

Loại thông tin digital được gửi từ thiết bị đo ở bồn tới thiết bị giám sát được gọi là dữ liệu digital *song song* (*parallel*). Nghĩa là, mỗi bit nhị phân được gửi theo dây riêng của nó, để mọi bit tới đích đồng thời. Điều này hiển nhiên đòi hỏi phải dùng ít nhất một dây cho mỗi bit để truyền tới địa điểm giám sát. Ta có thể giảm hơn nữa nhu cầu đi dây bằng cách gửi dữ liệu nhị phân theo một kênh duy nhất (một dây + đất), để mỗi bit được truyền đi lần lượt từng bit một. Loại thông tin này được gọi là dữ liệu digital *nối tiếp* (*serial*).

Ta có thể dùng một bộ dồn kênh hoặc một thanh ghi dịch để nhận dữ liệu song song từ bộ chuyển đổi A/D (ở bộ phát tại bồn), và chuyển nó thành dữ liệu nối tiếp. Ở đầu nhận (địa điểm giám sát), ta có thể dùng một bộ phân kênh hoặc một thanh ghi dịch khác để chuyển dữ liệu nối tiếp trở lại song song để dùng trong mạch hiển thị. Chi tiết chính xác về cách các cặp mux/demux hay các cặp thanh ghi dịch được giữ đồng bộ, cũng như việc chuyển đổi A/D, là chủ đề của một bài học khác. May mắn là có các chip IC digital gọi là UART (Universal Asynchronous Receiver-Transmitters) tự xử lý mọi chi tiết này và làm cuộc sống của người thiết kế đơn giản hơn nhiều. Bây giờ, ta phải tiếp tục tập trung vào vấn đề trước mắt: làm thế nào truyền thông tin digital từ bồn tới địa điểm giám sát.

## 14.2 Mạng và bus

Tập hợp dây mà tôi cứ nhắc tới giữa bồn và địa điểm giám sát có thể được gọi là *bus* hoặc *mạng* (*network*). Sự phân biệt giữa hai thuật ngữ này mang tính ngữ nghĩa nhiều hơn là kỹ thuật, và trong mọi mục đích thực tế, hai thuật ngữ có thể dùng thay thế cho nhau. Theo kinh nghiệm của tôi, thuật ngữ ”bus” thường được dùng để chỉ một tập dây nối các thành phần digital bên trong vỏ của một thiết bị máy tính, còn ”mạng” dùng cho thứ gì đó trải rộng hơn về mặt vật lý. Tuy nhiên, những năm gần đây, từ ”bus” đã trở nên phổ biến trong việc mô tả các mạng chuyên kết nối các cảm biến đo lường rời qua khoảng cách xa (”Fieldbus” và ”Profibus” là hai ví dụ). Trong cả hai trường hợp, ta đang nói đến phương tiện nối hai hay nhiều thiết bị digital với nhau để dữ liệu có thể được truyền giữa chúng.

Những cái tên như ”Fieldbus” hay ”Profibus” bao hàm không chỉ việc đi dây vật lý của bus hay mạng, mà còn các mức điện áp quy định cho truyền thông, các trình tự định thời của chúng (đặc biệt với truyền dữ liệu nối tiếp), đặc tả sơ đồ chân connector, và mọi đặc điểm kỹ thuật phân biệt khác của mạng. Nói cách khác, khi ta nói về một loại bus hay mạng nhất định theo tên, thực ra ta đang nói về một *tiêu chuẩn* truyền thông, gần tương tự như các quy tắc và từ vựng của một ngôn ngữ viết. Ví dụ, trước khi hai hay nhiều người có thể trở thành bạn qua thư (pen-pals), họ phải có thể viết cho nhau theo một định dạng chung. Chỉ có một hệ thống bưu chính có thể chuyển thư của họ cho nhau là chưa đủ. Nếu họ đồng ý viết cho nhau bằng tiếng Pháp, họ đồng ý tuân theo các quy ước về bộ ký tự, từ vựng, chính tả và ngữ pháp được quy định bởi chuẩn của tiếng Pháp. Tương tự, nếu ta nối hai thiết bị Profibus với nhau, chúng sẽ có thể truyền thông với nhau chỉ vì chuẩn Profibus đã quy định những chi tiết quan trọng như mức điện áp, trình tự định thời, v.v. Chỉ có một tập dây kéo giữa nhiều thiết bị là chưa đủ để xây dựng một hệ thống hoạt động được (đặc biệt nếu các thiết bị do các nhà sản xuất khác nhau chế tạo!).

Để minh hoạ chi tiết, hãy thiết kế chuẩn bus của riêng ta. Lấy hệ thống đo bồn nước thô sơ với năm switch để phát hiện các mực nước khác nhau, và dùng (ít nhất) năm dây để dẫn tín hiệu tới đích, ta có thể đặt nền móng cho *BogusBus* hùng mạnh:

![](images/p445_1.png)

Việc đi dây vật lý của BogusBus gồm bảy dây giữa thiết bị phát (các switch) và thiết bị nhận (các đèn). Bộ phát gồm mọi linh kiện và kết nối dây ở bên trái các connector ngoài cùng bên trái (các ký hiệu ”–>>–”). Mỗi ký hiệu connector biểu diễn một cặp phần tử đực và cái bổ sung cho nhau. Phần dây bus gồm bảy dây giữa các cặp connector. Cuối cùng, bộ nhận và mọi dây cấu thành của nó nằm ở bên phải các connector ngoài cùng bên phải. Năm dây mạng (đánh nhãn 1 tới 5) mang dữ liệu, còn hai dây (đánh nhãn +V và -V) cung cấp kết nối cho các nguồn cấp DC. Cũng có một chuẩn cho các phích connector bảy chân (7-pin). Bố trí chân không đối xứng để ngăn việc cắm ”ngược”.

Để các nhà sản xuất nhận được chứng nhận ”tương thích BogusBus” (”BogusBus-compliant”) đáng nể (awe-inspiring) cho sản phẩm của họ, họ sẽ phải tuân thủ các đặc tả do những người thiết kế BogusBus đặt ra (nhiều khả năng là một công ty khác, đã thiết kế bus cho một nhiệm vụ cụ thể rồi rốt cuộc đem bán nó cho đủ loại mục đích). Chẳng hạn, mọi thiết bị phải có thể dùng nguồn cấp 24 Volt DC của BogusBus: tiếp điểm switch trong bộ phát phải có định mức chuyển mạch điện áp DC đó, các đèn chắc chắn phải có định mức để được cấp điện bằng điện áp đó, và các connector phải chịu được tất cả. Tất nhiên, việc đi dây phải tuân theo cùng chuẩn đó: chẳng hạn, các đèn 1 tới 5 phải được nối vào đúng các chân để khi LS4 của bộ phát của Nhà sản xuất XYZ đóng, đèn 4 của bộ nhận của Nhà sản xuất ABC sáng lên, và cứ thế. Vì cả bộ phát lẫn bộ nhận đều chứa nguồn cấp DC có định mức đầu ra 24 Volt, mọi tổ hợp bộ phát/bộ nhận (từ mọi nhà sản xuất được chứng nhận) *phải* có các nguồn cấp có thể nối song song một cách an toàn. Hãy xét điều gì có thể xảy ra nếu Nhà sản xuất XYZ làm một bộ phát có cực âm (-) của nguồn cấp 24VDC nối với đất, còn Nhà sản xuất ABC làm một bộ nhận có cực dương (+) của nguồn cấp 24VDC nối với đất. Nếu cả hai điểm nối đất tương đối ”chắc” (tức là điện trở giữa chúng thấp, như có thể xảy ra nếu hai điểm nối đất được làm trên kết cấu kim loại của một toà nhà công nghiệp), hai nguồn cấp sẽ ngắn mạch (short-circuit) lẫn nhau!

Tất nhiên, BogusBus là một ví dụ hoàn toàn giả định và rất phi thực tế về mạng digital. Nó có độ phân giải dữ liệu cực kỳ kém, cần đi dây nhiều để nối các thiết bị, và chỉ truyền thông theo một chiều (từ bộ phát tới bộ nhận). Tuy nhiên, nó đủ làm một ví dụ hướng dẫn về mạng là gì và một số lưu ý liên quan đến việc chọn và vận hành mạng.

Có nhiều loại bus và mạng mà bạn có thể gặp trong nghề nghiệp. Mỗi loại có ứng dụng, ưu điểm và nhược điểm riêng. Đáng để làm quen với một phần ”món súp chữ cái” được dùng để đặt tên các thiết kế khác nhau:

### 14.2.1 Bus khoảng cách ngắn (Short-distance)

**PC/AT** Bus dùng trong các máy tính tương thích IBM (IBM-compatible) đời đầu để nối các thiết bị ngoại vi như ổ đĩa và card âm thanh với bo mạch chủ của máy tính.

**PCI** Một bus khác dùng trong máy tính cá nhân, nhưng không giới hạn ở các máy tương thích IBM (IBM-compatibles). Nhanh hơn nhiều so với PC/AT. Tốc độ truyền dữ liệu điển hình 100 Mbytes/giây (32 bit) và 200 Mbytes/giây (64 bit).

**PCMCIA** Một bus được thiết kế để nối thiết bị ngoại vi với máy tính cá nhân cỡ laptop và notebook. Có ”diện tích chiếm chỗ” vật lý rất nhỏ, nhưng chậm hơn đáng kể so với các bus PC phổ biến khác.

**VME** Một bus hiệu năng cao (high-performance) (do Motorola đồng thiết kế (co-designed), và dựa trên chuẩn Versa-Bus trước đó của Motorola) để xây dựng các máy tính công nghiệp và quân sự linh hoạt, trong đó nhiều card memory, card ngoại vi, và thậm chí card vi xử lý có thể được cắm vào một ”giá” (”rack”) hay ”lồng card” thụ động để tạo thuận lợi cho các thiết kế hệ thống tuỳ biến. Tốc độ truyền dữ liệu điển hình 50 Mbytes/giây (rộng 64 bit).

**VXI** Thực ra là một mở rộng của bus VME, VXI (VME eXtension for Instrumentation) bao gồm bus VME chuẩn cùng với các connector cho tín hiệu analog giữa các card trong giá.

**S-100** Đôi khi được gọi là bus Altair, chuẩn bus này là sản phẩm của một hội nghị năm 1976, nhằm làm giao diện cho chip vi xử lý Intel 8080. Tương tự về triết lý với VME, trong đó nhiều card chức năng có thể được cắm vào một ”giá” thụ động, tạo thuận lợi cho việc xây dựng các hệ thống tuỳ biến.

**MC6800** Tương đương của Motorola cho bus S-100 lấy Intel làm trung tâm (Intel-centric), được thiết kế để giao tiếp các thiết bị ngoại vi với chip vi xử lý Motorola 6800 phổ biến.

**STD** Viết tắt của *Simple-To-Design* (Dễ thiết kế), và là thêm một ”giá” thụ động nữa tương tự bus PC/AT, rất phù hợp cho các thiết kế dựa trên phần cứng tương thích IBM (IBM-compatible). Do Pro-Log thiết kế, nó rộng 8 bit (song song), chứa các card mạch tương đối nhỏ (4.5 inch x 6.5 inch).

**Multibus I và II** Một bus khác dành cho thiết kế linh hoạt các hệ thống máy tính tuỳ biến, do Intel thiết kế. Rộng 16 bit (song song).

**CompactPCI** Một phiên bản công nghiệp của chuẩn PCI máy tính cá nhân, được thiết kế như một phương án hiệu năng cao hơn (higher-performance) thay cho bus VME cũ hơn. Ở tốc độ clock bus 66 MHz, tốc độ truyền dữ liệu là 200 Mbytes/ giây (32 bit) hoặc 400 Mbytes/giây (64 bit).

**Microchannel** Thêm một bus nữa, bus này do IBM thiết kế cho dòng máy tính PS/2 xấu số (ill-fated) của họ, dùng để giao tiếp bo mạch chủ PC với các thiết bị ngoại vi.

**IDE** Một bus dùng chủ yếu để nối ổ đĩa cứng máy tính cá nhân với các card ngoại vi thích hợp. Được dùng rộng rãi trong máy tính cá nhân ngày nay để giao tiếp ổ cứng và ổ CD-ROM.

**SCSI** Một bus thay thế (vượt trội IDE về kỹ thuật) dùng cho ổ đĩa máy tính cá nhân. SCSI là viết tắt của *Small Computer System Interface*. Được dùng trong một số PC tương thích IBM (IBM-compatible), cũng như Macintosh (Apple), và nhiều máy tính doanh nghiệp mini và mainframe. Được dùng để giao tiếp ổ cứng, ổ CD-ROM, ổ đĩa mềm, máy in, máy quét, modem, và vô số thiết bị ngoại vi khác. Tốc độ lên tới 1.5 Mbytes mỗi giây với chuẩn ban đầu.

**GPIB (IEEE 488)** *General Purpose Interface Bus*, còn được biết đến là HPIB hay IEEE 488, dùng để giao tiếp các thiết bị đo kiểm điện tử như máy hiện sóng và đồng hồ vạn năng với máy tính cá nhân. ”Đường” địa chỉ/dữ liệu rộng 8 bit với 8 đường bổ sung cho điều khiển truyền thông.

**Centronics parallel** Được dùng rộng rãi trên máy tính cá nhân để giao tiếp máy in và máy vẽ. Đôi khi được dùng để giao tiếp với các thiết bị ngoại vi khác, như ổ đĩa ZIP (đĩa mềm 100 Mbyte) gắn ngoài và ổ băng từ.

**USB** *Universal Serial Bus*, dùng để kết nối nhiều thiết bị ngoại vi bên ngoài (như bàn phím, modem, chuột, v.v.) với máy tính cá nhân. Từ lâu đã được dùng trên PC Macintosh, giờ nó đang được lắp làm thiết bị mới trên các máy tương thích IBM (IBM-compatible).

**FireWire (IEEE 1394)** Một mạng nối tiếp tốc độ cao (high-speed) có khả năng hoạt động ở 100, 200 hoặc 400 Mbps với các tính năng linh hoạt như ”hot swapping” (cắm nóng: thêm hoặc bớt thiết bị khi đang có nguồn) và topology linh hoạt. Được thiết kế cho giao tiếp máy tính cá nhân hiệu năng cao (high-performance).

**Bluetooth** Một mạng truyền thông dựa trên vô tuyến (radio-based) được thiết kế để liên kết các thiết bị máy tính trong văn phòng. Có các biện pháp bảo mật dữ liệu được thiết kế sẵn trong chuẩn mạng này.

### 14.2.2 Mạng khoảng cách xa (Extended-distance)

**Vòng dòng điện 20 mA** Đừng nhầm với chuẩn analog đo lường 4-20 mA thông dụng, đây là một mạng truyền thông digital dựa trên việc ngắt một vòng dòng điện 20 mA (hoặc đôi khi 60 mA) để biểu diễn dữ liệu nhị phân. Dù trở kháng thấp cho khả năng chống nhiễu tốt, nó dễ bị ảnh hưởng bởi lỗi đi dây (như đứt dây), có thể làm hỏng toàn bộ mạng.

**RS-232C** Mạng nối tiếp phổ biến nhất dùng trong các hệ thống máy tính, thường được dùng để liên kết các thiết bị ngoại vi như máy in và chuột với máy tính cá nhân. Bị giới hạn về tốc độ và khoảng cách (thường là 45 feet và 20 kbps, dù có thể chạy tốc độ cao hơn với khoảng cách ngắn hơn). Tôi đã chạy được RS-232 một cách tin cậy ở tốc độ vượt quá 100 kbps, nhưng khi đó dùng cáp chỉ dài 6 feet! RS-232C thường được gọi đơn giản là RS-232 (không có ”C”).

**RS-422A/RS-485** Hai mạng nối tiếp được thiết kế để khắc phục một số hạn chế về khoảng cách và tính linh hoạt của RS-232C. Được dùng rộng rãi trong công nghiệp để liên kết các thiết bị nối tiếp với nhau trong môi trường nhà máy ”nhiễu” về điện. Giới hạn khoảng cách và tốc độ lớn hơn nhiều so với RS-232C, thường hơn nửa dặm và ở tốc độ gần 10 Mbps.

**Ethernet (IEEE 802.3)** Một mạng tốc độ cao (high-speed) liên kết các máy tính và một số loại thiết bị ngoại vi với nhau. Ethernet ”bình thường” chạy ở tốc độ 10 triệu bit/giây, và Ethernet ”Nhanh” (”Fast”) chạy ở 100 triệu bit/giây. Ethernet chậm hơn (10 Mbps) đã được triển khai theo nhiều cách trên dây đồng (coax dày = ”10BASE5”, coax mỏng = ”10BASE2”, cáp xoắn đôi (twisted-pair) = ”10BASE-T”), vô tuyến, và trên sợi quang (”10BASE-F”). Fast Ethernet cũng đã được triển khai trên vài phương tiện khác nhau (cáp xoắn đôi (twisted-pair), 2 đôi = 100BASETX; cáp xoắn đôi (twisted-pair), 4 đôi = 100BASE-T4; sợi quang = 100BASE-FX).

**Token ring** Một mạng tốc độ cao (high-speed) khác liên kết các thiết bị máy tính với nhau, dùng một triết lý truyền thông khác hẳn Ethernet, cho phép thời gian đáp ứng chính xác hơn từ từng thiết bị mạng, và khả năng chịu hư hỏng dây mạng cao hơn.

**FDDI** Một mạng tốc độ rất cao (high-speed) chỉ được triển khai trên cáp sợi quang (fiber-optic).

**Modbus/Modbus Plus** Ban đầu được triển khai bởi tập đoàn Modicon, một hãng lớn sản xuất Bộ điều khiển logic khả trình (Programmable Logic Controllers, PLC) để liên kết các giá I/O (Input/Output) từ xa với bộ xử lý PLC. Vẫn khá phổ biến.

**Profibus** Ban đầu được triển khai bởi tập đoàn Siemens, một hãng lớn khác sản xuất thiết bị PLC.

**Foundation Fieldbus** Một bus hiệu năng cao (high-performance) được thiết kế chuyên để cho phép nhiều thiết bị đo lường quá trình (bộ phát, bộ điều khiển, bộ định vị van) truyền thông với máy tính chủ và với nhau. Trong tương lai, nó có thể rốt cuộc thay thế tín hiệu analog 4-20 mA làm phương tiện chuẩn để kết nối thiết bị đo lường điều khiển quá trình.

## 14.3 Luồng dữ liệu

Bus và mạng được thiết kế để cho phép truyền thông diễn ra giữa các thiết bị riêng lẻ được kết nối với nhau. Luồng thông tin, hay dữ liệu, giữa các node có thể có nhiều dạng:

![](images/p448_1.png)

Với truyền thông đơn công (simplex), mọi luồng dữ liệu đều một chiều: từ bộ phát được chỉ định tới bộ nhận được chỉ định. BogusBus là một ví dụ về truyền thông đơn công, trong đó bộ phát gửi thông tin tới địa điểm giám sát từ xa, nhưng không bao giờ có thông tin nào được gửi ngược về bồn nước. Nếu tất cả những gì ta muốn là gửi thông tin một chiều (one-way), thì đơn công là ổn. Tuy nhiên, hầu hết các ứng dụng đòi hỏi nhiều hơn:

![](images/p448_2.png)

Với truyền thông song công (duplex), luồng thông tin là hai chiều đối với mỗi thiết bị. Song công có thể được chia tiếp thành hai loại con (sub-categories):

![](images/p449_1.png)

Truyền thông bán song công (Half-duplex) có thể được ví với hai lon thiếc ở hai đầu một sợi dây căng duy nhất: Lon nào cũng có thể dùng để phát hoặc nhận, nhưng không cùng lúc. Truyền thông song công toàn phần (Full-duplex) giống một chiếc điện thoại thật hơn, trong đó hai người có thể nói cùng lúc và nghe nhau đồng thời, ống nói của một máy phát tới ống nghe của máy kia, và ngược lại. Song công toàn phần (Full-duplex) thường được thực hiện bằng cách dùng hai kênh hay hai mạng riêng biệt, với một bộ dây riêng cho mỗi chiều truyền thông. Đôi khi nó được thực hiện bằng các sóng mang nhiều tần số (multiple-frequency), đặc biệt trong các liên kết vô tuyến, trong đó mỗi chiều truyền thông được dành riêng một tần số.

## 14.4 Các loại tín hiệu điện

Với BogusBus, tín hiệu của ta rất đơn giản và rõ ràng: mỗi dây tín hiệu (1 tới 5) mang một bit dữ liệu digital, 0 Volt biểu diễn ”tắt” và 24 Volt DC biểu diễn ”bật.” Vì mọi bit tới đích đồng thời, ta sẽ gọi BogusBus là một công nghệ mạng *song song*. Nếu ta cải thiện hiệu năng của BogusBus bằng cách thêm mã hoá nhị phân (ở đầu phát) và giải mã (ở đầu nhận), để có nhiều bước phân giải hơn với ít dây hơn, nó vẫn sẽ là một mạng song song. Tuy nhiên, nếu ta thêm một bộ chuyển đổi song song sang nối tiếp (parallel-to-serial) ở đầu phát và một bộ chuyển đổi nối tiếp sang song song (serial-to-parallel) ở đầu nhận, ta sẽ có một thứ khá khác.

Chủ yếu là khi dùng công nghệ nối tiếp, ta buộc phải nghĩ ra những cách khéo léo để truyền các bit dữ liệu. Vì dữ liệu nối tiếp đòi hỏi ta gửi mọi bit dữ liệu qua cùng một kênh dây từ bộ phát tới bộ nhận, nó tiềm ẩn đòi hỏi một tín hiệu tần số cao trên dây mạng. Hãy xét hình minh hoạ sau: một hệ thống BogusBus sửa đổi đang truyền dữ liệu digital ở dạng song song, mã hoá nhị phân (binary-encoded). Thay vì 5 bit rời như BogusBus ban đầu, ta đang gửi 8 bit từ bộ phát tới bộ nhận. Bộ chuyển đổi A/D ở phía bộ phát tạo một đầu ra mới mỗi giây. Như vậy có 8 bit dữ liệu mỗi giây được gửi tới bộ nhận. Để minh hoạ, giả sử bộ phát nhảy qua lại giữa đầu ra 10101010 và 10101011 ở mỗi lần cập nhật (mỗi giây một lần):

![](images/p450_1.png)

Vì chỉ có bit có trọng số nhỏ nhất (Bit 1) thay đổi, tần số trên dây đó (so với đất) chỉ là 1/2 Hertz. Thực tế, bất kể bộ chuyển đổi A/D tạo ra số nào giữa các lần cập nhật, tần số trên bất kỳ dây nào trong mạng BogusBus sửa đổi này cũng không thể vượt quá 1/2 Hertz, vì đó là tốc độ A/D cập nhật đầu ra digital của nó. 1/2 Hertz là khá chậm, và sẽ không gây vấn đề gì cho dây mạng của ta.

Mặt khác, nếu ta dùng một mạng nối tiếp 8-bit, mọi bit dữ liệu phải xuất hiện lần lượt trên một kênh duy nhất. Và các bit này phải được bộ phát xuất ra trong cửa sổ thời gian một giây (1-second) giữa các lần cập nhật của bộ chuyển đổi A/D. Vì vậy, đầu ra digital xen kẽ 10101010 và 10101011 (mỗi giây một lần) sẽ trông giống như thế này:

![](images/p450_2.png)

Tần số tín hiệu BogusBus của ta giờ xấp xỉ 4 Hertz thay vì 1/2 Hertz, tăng gấp tám lần! Dù 4 Hertz vẫn khá chậm, và không tạo thành vấn đề kỹ thuật, bạn hẳn có thể hình dung điều gì có thể xảy ra nếu ta truyền 32 hay 64 bit dữ liệu mỗi lần cập nhật, cùng với các bit khác cần cho kiểm tra chẵn lẻ và đồng bộ tín hiệu, với tốc độ cập nhật hàng nghìn lần mỗi giây! Tần số mạng dữ liệu nối tiếp bắt đầu đi vào dải vô tuyến, và các dây đơn giản bắt đầu hoạt động như anten, các cặp dây như đường truyền, với mọi đặc tính kỳ quặc đi kèm do cảm kháng và dung kháng.

Tệ hơn nữa, các tín hiệu mà ta cố truyền dọc mạng nối tiếp có dạng sóng vuông (square-wave), vì là các bit thông tin nhị phân. Sóng vuông là những thứ đặc biệt, về mặt toán học tương đương với một chuỗi vô hạn các sóng sin có biên độ giảm dần và tần số tăng dần. Một sóng vuông đơn giản ở 10 kHz thực ra được điện dung và điện cảm của mạng ”nhìn thấy” như một chuỗi nhiều tần số sóng sin (sine-wave) kéo dài tới hàng trăm kHz ở biên độ đáng kể. Thứ ta nhận được ở đầu kia của một mạng hai dây dẫn (2-conductor) dài sẽ không còn trông như một sóng vuông sạch nữa, ngay cả trong điều kiện tốt nhất!

Khi các kỹ sư nói về *băng thông* (*bandwidth*) mạng, họ đang nói đến giới hạn tần số thực tế của một môi trường mạng. Trong truyền thông nối tiếp, băng thông là tích của khối lượng dữ liệu (số bit nhị phân mỗi ”word” được truyền) và tốc độ dữ liệu (số ”word” mỗi giây). Thước đo chuẩn của băng thông mạng là bit mỗi giây, hay *bps*. Một đơn vị băng thông lỗi thời gọi là *baud* đôi khi bị đánh đồng sai với bit mỗi giây, nhưng thực ra là thước đo *số lần thay đổi mức tín hiệu* mỗi giây. Nhiều chuẩn mạng nối tiếp dùng nhiều lần thay đổi mức điện áp hay dòng điện để biểu diễn một bit, nên với các ứng dụng này bps và baud không tương đương.

Thiết kế BogusBus tổng quát, trong đó mọi bit là các điện áp so với một kết nối ”đất” chung, là tình huống xấu nhất (worst-case) cho truyền thông dữ liệu sóng vuông tần số cao (high-frequency). Mọi thứ sẽ hoạt động tốt ở khoảng cách ngắn, nơi các hiệu ứng cảm và dung có thể được giữ ở mức tối thiểu, nhưng ở khoảng cách xa, phương pháp này chắc chắn sẽ gây rắc rối:

![](images/p451_1.png)

Một phương án bền vững thay cho phương pháp tín hiệu đất chung là phương pháp điện áp *vi sai* (*differential*), trong đó mỗi bit được biểu diễn bằng hiệu điện áp giữa một cặp dây cách ly với đất (ground-isolated), thay vì điện áp giữa một dây và đất chung. Điều này có xu hướng hạn chế các hiệu ứng điện dung và điện cảm áp lên mỗi tín hiệu cũng như xu hướng tín hiệu bị hỏng do nhiễu điện từ bên ngoài, nhờ đó cải thiện đáng kể khoảng cách thực tế của một mạng nối tiếp:

![](images/p451_2.png)

Các ký hiệu bộ khuếch đại tam giác biểu diễn *bộ khuếch đại vi sai* (*differential amplifiers*), xuất ra một tín hiệu điện áp giữa hai dây, không dây nào chung điện với đất. Khi đã loại bỏ mọi liên hệ giữa tín hiệu điện áp và đất, điện dung đáng kể duy nhất áp lên điện áp tín hiệu là điện dung tồn tại giữa hai dây tín hiệu. Điện dung giữa một dây tín hiệu và một dây dẫn nối đất có tác dụng nhỏ hơn nhiều, vì đường điện dung giữa hai dây tín hiệu qua một kết nối đất là hai điện dung mắc nối tiếp (từ dây tín hiệu #1 xuống đất, rồi từ đất tới dây tín hiệu #2), và giá trị điện dung nối tiếp luôn nhỏ hơn bất kỳ điện dung riêng lẻ nào. Hơn nữa, mọi điện áp ”nhiễu” do một nguồn bên ngoài cảm ứng giữa các dây tín hiệu và đất sẽ bị bỏ qua, vì điện áp nhiễu đó nhiều khả năng sẽ được cảm ứng lên *cả hai* dây tín hiệu với mức như nhau, và bộ khuếch đại nhận chỉ đáp ứng với điện áp *vi sai* giữa hai dây tín hiệu, chứ không phải điện áp giữa bất kỳ dây nào trong đó và đất.

RS-232C là một ví dụ điển hình về mạng nối tiếp tham chiếu đất (ground-referenced), còn RS-422A là một ví dụ điển hình về mạng nối tiếp điện áp vi sai. RS-232C được ứng dụng phổ biến trong môi trường văn phòng, nơi ít nhiễu điện và khoảng cách đi dây ngắn. RS-422A được dùng rộng rãi hơn trong các ứng dụng công nghiệp, nơi có khoảng cách đi dây dài hơn và khả năng nhiễu điện từ dây power AC lớn hơn.

Tuy nhiên, một phần lớn vấn đề với tín hiệu mạng digital là bản chất sóng vuông (square-wave) của các điện áp đó, như đã đề cập trước đây. Giá như ta có thể tránh hẳn sóng vuông, ta có thể tránh được nhiều khó khăn cố hữu của chúng trong các mạng dài, tần số cao (high-frequency). Một cách làm điều này là *điều chế* (*modulate*) một tín hiệu điện áp sóng sin bằng dữ liệu digital của ta. ”Điều chế” nghĩa là độ lớn của một tín hiệu có quyền điều khiển một khía cạnh nào đó của tín hiệu khác. Công nghệ vô tuyến đã dùng điều chế hàng chục năm nay, khi cho phép một tín hiệu điện áp âm tần (audio-frequency) điều khiển biên độ (AM) hoặc tần số (FM) của một điện áp ”sóng mang” tần số cao hơn nhiều, điện áp này sau đó được đưa tới anten để phát. Kỹ thuật điều tần (frequency-modulation) (FM) được dùng trong mạng digital nhiều hơn điều biên (amplitude-modulation) (AM), chỉ có điều nó được gọi là Khoá dịch tần (Frequency Shift Keying, FSK). Với FSK đơn giản, các sóng sin có hai tần số khác nhau được dùng để biểu diễn hai trạng thái nhị phân, 1 và 0:

![](images/p452_1.png)

Do những vấn đề thực tế trong việc làm cho các sóng sin tần số thấp/cao bắt đầu và kết thúc tại các điểm cắt không với bất kỳ tổ hợp số 0 và số 1 nào, một biến thể của FSK gọi là FSK pha liên tục (phase-continuous) đôi khi được dùng, trong đó *tổ hợp* liên tiếp tần số thấp/cao biểu diễn một trạng thái nhị phân và tổ hợp tần số cao/thấp biểu diễn trạng thái kia. Điều này cũng tạo ra tình huống mỗi bit, dù là 0 hay 1, cần đúng cùng một khoảng thời gian để truyền dọc mạng:

![](images/p452_2.png)

Với điện áp tín hiệu sóng sin, nhiều vấn đề gặp phải với tín hiệu digital sóng vuông được giảm thiểu, dù mạch cần để điều chế (và giải điều chế) tín hiệu mạng phức tạp và đắt tiền hơn.

## 14.5 Truyền thông dữ liệu quang

Một phương án hiện đại thay cho việc gửi thông tin digital (nhị phân) qua tín hiệu điện áp là dùng tín hiệu quang (ánh sáng). Tín hiệu điện từ mạch digital (điện áp cao/thấp) có thể được chuyển thành tín hiệu quang rời rạc (có ánh sáng hoặc không có ánh sáng) bằng LED hoặc laser bán dẫn (solid-state). Tương tự, tín hiệu ánh sáng có thể được chuyển trở lại dạng điện bằng photodiode hoặc phototransistor để đưa vào đầu vào các mạch cổng.

![](images/p453_1.png)

Truyền thông tin digital ở dạng quang có thể được thực hiện trong không khí, đơn giản bằng cách chiếu một tia laser vào một bộ tách sóng quang ở khoảng cách xa, nhưng sự cản trở chùm tia dưới dạng các lớp nghịch nhiệt, bụi, mưa, sương mù và các vật cản khác có thể gây ra những vấn đề kỹ thuật đáng kể:

![](images/p453_2.png)

Một cách tránh các vấn đề của việc truyền dữ liệu quang trong không khí (open-air) là gửi các xung ánh sáng dọc theo một sợi thuỷ tinh siêu tinh khiết (ultra-pure). Sợi thuỷ tinh sẽ ”dẫn” một chùm sáng giống như dây đồng dẫn electron, với ưu điểm là tránh hoàn toàn mọi vấn đề liên quan đến điện cảm, điện dung và nhiễu bên ngoài vốn gây khó khăn cho tín hiệu điện. Sợi quang giữ chùm sáng bên trong lõi sợi nhờ một hiện tượng gọi là phản xạ toàn phần.

Một sợi quang gồm hai lớp thuỷ tinh siêu tinh khiết (ultra-pure), mỗi lớp làm bằng thuỷ tinh có *chiết suất* (*refractive index*), hay khả năng ”bẻ cong” ánh sáng, hơi khác nhau. Với một loại thuỷ tinh được phủ thành lớp đồng tâm quanh một lõi thuỷ tinh trung tâm, ánh sáng đưa vào lõi trung tâm không thể thoát ra ngoài sợi, mà bị giam để truyền bên trong lõi:

![](images/p454_1.png)

Các lớp thuỷ tinh này rất mỏng, ”lớp vỏ phản xạ” (”cladding”) bên ngoài thường có đường kính 125 micron (1 micron = 1 phần triệu mét, hay 10<sup>−6</sup> mét). Độ mỏng này cho sợi độ mềm dẻo đáng kể. Để bảo vệ sợi khỏi hư hỏng vật lý, nó thường được phủ một lớp nhựa mỏng, đặt bên trong một ống nhựa, quấn sợi kevlar để tăng độ bền kéo, và bọc một lớp vỏ nhựa ngoài cùng tương tự lớp cách điện của dây điện. Giống như dây điện, các sợi quang thường được bó lại với nhau trong cùng một lớp vỏ để tạo thành một sợi cáp duy nhất.

Sợi quang vượt trội dây đồng về hiệu năng xử lý dữ liệu (data-handling) ở hầu hết mọi mặt. Chúng hoàn toàn miễn nhiễm với nhiễu điện từ và có băng thông rất cao. Tuy nhiên, chúng không phải không có điểm yếu.

Một điểm yếu của sợi quang là hiện tượng gọi là *vi uốn* (*microbending*). Đây là khi sợi bị uốn quanh một bán kính quá nhỏ, làm ánh sáng thoát khỏi lõi trong, xuyên qua lớp vỏ phản xạ:

![](images/p454_2.png)

Vi uốn không chỉ dẫn đến cường độ tín hiệu giảm do ánh sáng bị thất thoát, mà còn tạo thành một điểm yếu bảo mật, ở chỗ một cảm biến ánh sáng cố ý đặt ở bên ngoài một chỗ uốn gắt có thể chặn bắt dữ liệu digital truyền qua sợi.

Một vấn đề khác chỉ có ở sợi quang là méo tín hiệu do nhiều đường đi ánh sáng, hay *mode*, có độ dài khác nhau dọc chiều dài sợi. Khi ánh sáng được một nguồn phát ra, các photon (hạt ánh sáng) không phải đều đi theo đúng cùng một đường. Điều này hiển nhiên ở bất kỳ nguồn sáng nào không phát thành một chùm thẳng, nhưng vẫn đúng ngay cả với các thiết bị như laser. Nếu lõi sợi quang có đường kính đủ lớn, nó sẽ hỗ trợ nhiều đường cho photon đi, mỗi đường có độ dài hơi khác nhau từ đầu này tới đầu kia của sợi. Loại sợi quang này được gọi là sợi *đa mode* (*multimode*):

![](images/p455_1.png)

Một xung ánh sáng do LED phát ra đi theo đường ngắn hơn qua sợi sẽ tới bộ tách sóng sớm hơn các xung ánh sáng đi theo đường dài hơn. Kết quả là sườn lên và sườn xuống của sóng vuông (square-wave’s) bị méo, gọi là *giãn xung* (*pulse stretching*). Vấn đề này trở nên tệ hơn khi tổng chiều dài sợi tăng lên:

![](images/p455_2.png)

Tuy nhiên, nếu lõi sợi được làm đủ nhỏ (đường kính khoảng 5 micron), các mode ánh sáng bị giới hạn trong một đường duy nhất với một độ dài. Sợi được thiết kế như vậy để chỉ cho phép một mode ánh sáng được gọi là sợi *đơn mode* (*single-mode*). Vì sợi đơn mode (single-mode) thoát khỏi vấn đề giãn xung gặp ở cáp dài, nó là loại sợi được chọn cho các mạng đường dài (long-distance) (vài dặm trở lên). Tất nhiên, nhược điểm là chỉ với một mode ánh sáng, sợi đơn mode (single-mode) không dẫn được nhiều ánh sáng bằng sợi đa mode. Qua khoảng cách xa, điều này làm tăng nhu cầu dùng các bộ ”lặp” (”repeater”) để khuếch đại công suất ánh sáng.

## 14.6 Topology mạng

Nếu ta muốn nối hai thiết bị digital bằng một mạng, ta sẽ có một loại mạng gọi là ”điểm-điểm” (point-to-point):

![](images/p456_1.png)

Để đơn giản, dây mạng được ký hiệu bằng một đường duy nhất giữa hai thiết bị. Thực tế, nó có thể là một cặp dây xoắn, một cáp đồng trục, một sợi quang, hay thậm chí một BogusBus bảy dây dẫn (seven-conductor). Lúc này, ta chỉ tập trung vào ”hình dạng” của mạng, về mặt kỹ thuật gọi là *topology* của nó.

Nếu ta muốn đưa thêm thiết bị (đôi khi gọi là *node*) vào mạng này, ta có vài lựa chọn cấu hình mạng:

![](images/p456_2.png)

Nhiều chuẩn mạng quy định loại topology được dùng, trong khi các chuẩn khác linh hoạt hơn. Chẳng hạn, Ethernet thường được triển khai theo topology ”bus” nhưng cũng có thể được triển khai theo topology ”sao” (”star”) hoặc ”vòng” (”ring”) với thiết bị kết nối thích hợp. Các mạng khác, như RS-232C, gần như chỉ là điểm-điểm (point-to-point); còn token ring (như bạn có thể đã đoán) chỉ được triển khai theo topology vòng.

Các topology khác nhau có các ưu nhược điểm khác nhau:

### 14.6.1 Điểm-điểm (Point-to-point)

Hiển nhiên là lựa chọn duy nhất cho hai node.

### 14.6.2 Bus

Rất đơn giản để lắp đặt và bảo trì. Các node có thể được thêm hoặc bớt dễ dàng với thay đổi dây tối thiểu. Mặt khác, mạng bus duy nhất đó phải xử lý *mọi* tín hiệu truyền thông từ *mọi* node. Điều này được gọi là mạng *quảng bá* (*broadcast*), và tương tự như một nhóm người nói chuyện với nhau qua một kết nối điện thoại duy nhất, trong đó mỗi lúc chỉ một người có thể nói (giới hạn tốc độ trao đổi dữ liệu), và mọi người đều có thể nghe mọi người khác khi họ nói (có thể là một vấn đề bảo mật dữ liệu). Ngoài ra, một chỗ đứt trên dây bus có thể khiến các node bị cô lập thành từng nhóm.

### 14.6.3 Sao (Star)

Với các thiết bị gọi là ”cổng nối” (”gateways”) ở các điểm rẽ nhánh của mạng, luồng dữ liệu giữa các node có thể bị hạn chế, cho phép truyền thông riêng giữa các nhóm node cụ thể. Điều này giải quyết một số vấn đề tốc độ và bảo mật của topology bus đơn giản. Tuy nhiên, các nhánh đó có thể dễ dàng bị cắt khỏi phần còn lại của mạng ”sao” nếu một trong các cổng nối bị hỏng. Cũng có thể được triển khai bằng các ”switch” để nối từng node vào một mạng lớn hơn theo yêu cầu. Mạng *chuyển mạch* (*switched*) như vậy tương tự như hệ thống điện thoại tiêu chuẩn.

### 14.6.4 Vòng (Ring)

Topology này cho độ tin cậy tốt nhất với lượng dây ít nhất. Vì mỗi node có hai điểm kết nối vào vòng, một chỗ đứt duy nhất ở bất kỳ phần nào của vòng không ảnh hưởng đến tính toàn vẹn của mạng. Tuy nhiên, các thiết bị phải được thiết kế với topology này trong đầu. Ngoài ra, mạng phải bị gián đoạn để lắp thêm hoặc gỡ bỏ node. Cũng như topology bus, mạng vòng có bản chất *quảng bá* (*broadcast*).

Như bạn có thể đoán, hai hay nhiều topology vòng có thể được kết hợp để có được ”cái tốt nhất của cả hai” trong một ứng dụng cụ thể. Khá thường xuyên, các mạng công nghiệp rốt cuộc thành ra như vậy theo thời gian, đơn giản vì các kỹ sư và kỹ thuật viên nối nhiều mạng với nhau để có lợi ích truy cập thông tin toàn nhà máy (plant-wide).

## 14.7 Giao thức mạng

Ngoài các vấn đề của mạng vật lý (loại tín hiệu và mức điện áp, sơ đồ chân connector, cáp, topology, v.v.), cần có một cách chuẩn hoá để phân xử truyền thông giữa nhiều node trong một mạng, ngay cả khi nó đơn giản như một hệ thống điểm-điểm (point-to-point) hai node (two-node). Khi một node ”nói” trên mạng, nó đang tạo ra một tín hiệu trên dây mạng, dù là các mức điện áp DC cao và thấp, một loại tín hiệu sóng mang AC được điều chế nào đó, hay thậm chí các xung ánh sáng trong sợi quang. Các node ”nghe” chỉ đơn giản đo tín hiệu đó trên mạng (từ node phát) và giám sát nó một cách thụ động. Tuy nhiên, nếu hai hay nhiều node ”nói” cùng lúc, tín hiệu đầu ra của chúng có thể xung đột (hãy tưởng tượng hai cổng logic cố đặt các điện áp tín hiệu ngược nhau lên một đường duy nhất trên bus!), làm hỏng dữ liệu được truyền.

Phương pháp chuẩn hoá mà theo đó các node được phép phát lên dây bus hay dây mạng được gọi là *giao thức* (*protocol*). Có nhiều giao thức khác nhau để phân xử việc dùng một mạng chung giữa nhiều node, và tôi sẽ chỉ trình bày vài giao thức ở đây. Tuy nhiên, biết về vài giao thức này và hiểu tại sao một số giao thức hoạt động tốt hơn cho một số mục đích so với các giao thức khác là điều tốt. Thông thường, một giao thức cụ thể gắn với một loại mạng đã chuẩn hoá. Đây chỉ là một ”lớp” nữa trong tập các chuẩn được quy định dưới tên của các mạng khác nhau.

Tổ chức Tiêu chuẩn Quốc tế (International Standards Organization, ISO) đã quy định một kiến trúc chung cho các đặc tả mạng trong mô hình DIS7498 của họ (áp dụng cho hầu hết mọi mạng digital). Gồm bảy ”lớp”, khung này cố gắng phân loại mọi mức trừu tượng cần thiết để truyền dữ liệu digital.

- **Lớp 1: Vật lý (Physical)** Quy định các chi tiết điện và cơ khí của truyền thông: loại dây, thiết kế connector, loại và mức tín hiệu.
- **Lớp 2: Liên kết dữ liệu (Data link)** Định nghĩa định dạng thông điệp, cách đánh địa chỉ dữ liệu, và các kỹ thuật phát hiện/sửa lỗi.
- **Lớp 3: Mạng (Network)** Thiết lập các thủ tục đóng gói dữ liệu thành các ”gói” (”packets”) để phát và nhận.
- **Lớp 4: Giao vận (Transport)** Ngoài những việc khác, lớp giao vận định nghĩa cách xử lý các tập tin dữ liệu hoàn chỉnh qua mạng.
- **Lớp 5: Phiên (Session)** Tổ chức việc truyền dữ liệu theo điểm bắt đầu và kết thúc của một lần truyền cụ thể. Tương tự như *điều khiển công việc* (*job control*) trên một hệ điều hành máy tính đa nhiệm.
- **Lớp 6: Trình bày (Presentation)** Bao gồm các định nghĩa cho bộ ký tự, điều khiển terminal và các lệnh đồ hoạ để dữ liệu trừu tượng có thể dễ dàng được mã hoá và giải mã giữa các thiết bị truyền thông.
- **Lớp 7: Ứng dụng (Application)** Các chuẩn cho người dùng cuối (end-user) để tạo và/hoặc diễn giải dữ liệu được truyền ở dạng cuối cùng của nó. Nói cách khác, chính các chương trình máy tính dùng dữ liệu được truyền.

Một số giao thức mạng đã được thiết lập chỉ bao phủ một hay vài lớp DIS7498. Ví dụ, giao thức truyền thông nối tiếp RS-232C được dùng rộng rãi thực ra chỉ đề cập lớp thứ nhất (”vật lý”) của mô hình bảy lớp (seven-layer) này. Các giao thức khác, như hệ thống client/server đồ hoạ X-windows được phát triển tại MIT cho các hệ thống máy tính giao diện người dùng đồ hoạ (graphic-user-interface) phân tán, bao phủ cả bảy lớp.

Các giao thức khác nhau có thể dùng cùng một chuẩn lớp vật lý. Một ví dụ là các giao thức RS-422A và RS-485, cả hai đều dùng cùng mạch phát và nhận điện áp vi sai (differential-voltage), dùng cùng các mức điện áp để biểu thị số 1 và số 0 nhị phân. Ở mức vật lý, hai giao thức truyền thông này giống hệt nhau. Tuy nhiên, ở mức trừu tượng hơn, các giao thức khác nhau: RS-422A chỉ là điểm-điểm (point-to-point), còn RS-485 hỗ trợ topology bus *”multidrop”* (nhiều điểm thả) với tối đa 32 node có thể đánh địa chỉ.

Có lẽ loại giao thức đơn giản nhất là loại chỉ có một bộ phát, và mọi node khác chỉ là bộ nhận. Đó là trường hợp của BogusBus, trong đó một bộ phát duy nhất tạo ra các tín hiệu điện áp đặt lên dây mạng, và một hay nhiều bộ nhận (mỗi bộ có 5 đèn) sáng lên theo đầu ra của bộ phát. Điều này luôn đúng với mạng đơn công: chỉ có một người nói, và mọi người khác đều nghe!

Khi có nhiều node phát, ta phải điều phối việc phát của chúng sao cho chúng không xung đột với nhau. Không nên cho phép các node nói khi một node khác đang nói, nên ta cho mỗi node khả năng ”nghe” và kiềm chế không nói cho đến khi mạng im lặng. Cách tiếp cận cơ bản này được gọi là *Đa truy cập cảm nhận sóng mang* (*Carrier Sense Multiple Access*, CSMA), và có vài biến thể của chủ đề này. Xin lưu ý rằng bản thân CSMA không phải là một giao thức chuẩn hoá, mà là một phương pháp luận mà một số giao thức tuân theo.

Một biến thể là đơn giản để bất kỳ node nào bắt đầu nói ngay khi mạng im lặng. Điều này tương tự như một nhóm người họp quanh một bàn tròn: bất kỳ ai cũng có thể bắt đầu nói, miễn là họ không ngắt lời người khác. Ngay khi người cuối cùng thôi nói, người kế tiếp đang chờ nói sẽ bắt đầu. Vậy điều gì xảy ra khi hai hay nhiều người bắt đầu nói cùng lúc? Trong một mạng, việc hai hay nhiều node phát đồng thời được gọi là *xung đột* (*collision*). Với CSMA/CD (*CSMA/Collision Detection*, phát hiện xung đột), các node xung đột đơn giản tự reset bằng một mạch định thời trễ ngẫu nhiên, và node nào hết thời gian trễ trước sẽ thử nói lại. Đây là giao thức cơ bản của mạng Ethernet phổ biến.

Một biến thể khác của CSMA là CSMA/BA (*CSMA/Bitwise Arbitration*, phân xử theo bit), trong đó các node xung đột tham chiếu tới các số ưu tiên đặt trước (pre-set) quy định node nào được quyền nói trước. Nói cách khác, mỗi node có một ”thứ hạng” giải quyết mọi tranh chấp về việc ai được bắt đầu nói trước sau khi xảy ra xung đột, giống như một nhóm người có lẫn quan chức và thường dân. Nếu xảy ra xung đột, quan chức thường được phép nói trước và người thường chờ sau.

Trong cả hai ví dụ trên (CSMA/CD và CSMA/BA), ta đã giả định rằng bất kỳ node nào cũng có thể khởi đầu một cuộc hội thoại miễn là mạng im lặng. Điều này được gọi là chế độ truyền thông ”không được yêu cầu” (”unsolicited”). Có một biến thể gọi là chế độ ”được yêu cầu” (”solicited”) cho cả CSMA/CD lẫn CSMA/BA, trong đó lần phát đầu tiên chỉ được phép xảy ra khi một node chủ được chỉ định yêu cầu (solicit) một câu trả lời. Phát hiện xung đột (CD) hay phân xử theo bit (BA) chỉ áp dụng cho việc phân xử sau xung đột (post-collision) khi nhiều node đáp lại yêu cầu của thiết bị chủ.

Một chiến lược hoàn toàn khác cho truyền thông giữa các node là giao thức *Chủ/Tớ* (*Master/Slave*), trong đó một thiết bị chủ duy nhất phân bổ các khe thời gian cho mọi node khác trên mạng để phát, và lên lịch các khe thời gian này sao cho nhiều node *không thể* xung đột. Thiết bị chủ gọi từng node theo tên, mỗi lần một node, cho node đó nói trong một khoảng thời gian nhất định. Khi node đó xong, thiết bị chủ gọi node tiếp theo, và cứ thế, cứ thế.

Thêm một chiến lược nữa là giao thức *Chuyển thẻ bài* (*Token-Passing*), trong đó mỗi node đến lượt được nói (mỗi lần một node), rồi cấp quyền cho node tiếp theo nói khi nó xong. Quyền nói được chuyển từ node này sang node khác khi mỗi node trao ”thẻ bài” (”token”) cho node kế tiếp theo thứ tự tuần tự. Bản thân thẻ bài không phải là một vật thể vật lý: nó là một chuỗi số 1 và số 0 nhị phân được quảng bá trên mạng, mang địa chỉ cụ thể của node tiếp theo được phép nói. Dù giao thức chuyển thẻ bài (token-passing) thường gắn với các mạng topology vòng (ring-topology), nó không bị giới hạn ở bất kỳ topology cụ thể nào. Và khi giao thức này được triển khai trên một mạng vòng, trình tự chuyển thẻ bài không nhất thiết phải theo trình tự kết nối vật lý của vòng.

Cũng như với topology, nhiều giao thức có thể được kết hợp trên các phân đoạn khác nhau của một mạng không đồng nhất để có lợi ích tối đa. Chẳng hạn, một mạng Chủ/Tớ (Master/Slave) chuyên dụng nối các thiết bị đo trên sàn nhà máy sản xuất có thể được liên kết qua một thiết bị cổng nối tới một mạng Ethernet liên kết nhiều máy trạm để bàn với nhau, một trong các máy trạm đó đóng vai trò cổng nối để liên kết dữ liệu tới một mạng sợi quang FDDI dẫn về máy tính mainframe của nhà máy. Mỗi loại mạng, topology và giao thức phục vụ tốt nhất những nhu cầu và ứng dụng khác nhau, nhưng nhờ các thiết bị cổng nối, chúng đều có thể chia sẻ cùng dữ liệu.

Cũng có thể pha trộn nhiều chiến lược giao thức thành một dạng lai mới trong một loại mạng duy nhất. Đó là trường hợp của Foundation Fieldbus, kết hợp Chủ/Tớ (Master/Slave) với một dạng chuyển thẻ bài (token-passing). Một thiết bị Link Active Scheduler (LAS, bộ lập lịch liên kết tích cực) gửi các lệnh ”Compel Data” (CD) theo lịch để truy vấn các thiết bị tớ trên Fieldbus lấy thông tin quan trọng về thời gian (time-critical). Ở khía cạnh này, Fieldbus là một giao thức Chủ/Tớ (Master/Slave). Tuy nhiên, khi có thời gian giữa các lần truy vấn CD, LAS gửi ”thẻ bài” tới từng thiết bị khác trên Fieldbus, mỗi lần một thiết bị, cho chúng cơ hội phát bất kỳ dữ liệu ngoài lịch nào. Khi các thiết bị đó phát xong thông tin, chúng trả thẻ bài về LAS. LAS cũng dò tìm các thiết bị mới trên Fieldbus bằng một thông điệp ”Probe Node” (PN), thông điệp này được chờ đợi sẽ tạo ra một ”Probe Response” (PR) trả về LAS. Phản hồi của các thiết bị về LAS, dù bằng thông điệp PR hay thẻ bài được trả về, quyết định vị trí của chúng trên một cơ sở dữ liệu ”Live List” mà LAS duy trì. Hoạt động đúng của thiết bị LAS là cực kỳ quan trọng đối với hoạt động của Fieldbus, nên có các biện pháp cho hoạt động LAS dự phòng bằng cách gán trạng thái ”Link Master” cho một số node, cho phép chúng trở thành Link Active Scheduler thay thế nếu LAS đang hoạt động bị hỏng.

Có các giao thức truyền thông dữ liệu khác, nhưng đây là những giao thức phổ biến nhất. Tôi đã có dịp làm việc với một hệ thống điều khiển công nghiệp cũ (khoảng năm 1975) do Honeywell sản xuất, trong đó một thiết bị chủ gọi là *Highway Traffic Director* (Bộ điều phối giao thông đường trục), hay HTD, phân xử mọi truyền thông mạng. Điều làm mạng này thú vị là tín hiệu gửi từ HTD tới mọi thiết bị tớ để cho phép phát *không* được truyền trên chính dây mạng, mà trên các bộ cáp xoắn đôi (twisted-pair) riêng nối HTD với từng thiết bị tớ. Các thiết bị trên mạng khi đó được chia thành hai loại: các node nối với HTD được phép khởi đầu việc phát, và các node không nối với HTD chỉ có thể phát để đáp lại một truy vấn do một trong các node loại trước gửi. *Thô sơ* và *chậm* là những tính từ duy nhất phù hợp cho sơ đồ mạng truyền thông này, nhưng nó đã hoạt động đủ tốt vào thời của nó.

## 14.8 Những lưu ý thực tế

Một lưu ý chủ yếu đối với mạng điều khiển công nghiệp, nơi việc giám sát và điều khiển các quá trình thực tế (real-life) thường phải diễn ra nhanh và vào những thời điểm định sẵn, là thời gian truyền thông tối đa được bảo đảm từ node này tới node khác. Nếu bạn đang điều khiển vị trí van chất làm mát lò phản ứng hạt nhân bằng một mạng digital, bạn cần có khả năng bảo đảm rằng node mạng của van sẽ nhận được tín hiệu định vị đúng từ máy tính điều khiển vào đúng lúc. Nếu không, những điều rất tệ có thể xảy ra!

Khả năng của một mạng bảo đảm ”thông lượng” dữ liệu được gọi là *tính tất định* (*determinism*). Một mạng tất định có thời gian trễ tối đa được bảo đảm cho việc truyền dữ liệu từ node tới node, còn một mạng không tất định (non-deterministic) thì không. Ví dụ tiêu biểu nhất về mạng không tất định (non-deterministic) là Ethernet, trong đó các node dựa vào các mạch trễ thời gian (time-delay) ngẫu nhiên để reset và thử phát lại sau xung đột. Vì việc phát dữ liệu của một node có thể bị trì hoãn vô thời hạn do một chuỗi dài các lần reset (re-sets) và thử lại (re-tries) sau các xung đột lặp đi lặp lại, không có gì bảo đảm rằng dữ liệu của nó sẽ *bao giờ* được gửi ra mạng. Tuy nhiên, trên thực tế, khả năng điều đó xảy ra nhỏ đến mức thiên văn, nên nó ít đáng lo ngại trong thực tế ở một mạng tải nhẹ (lightly-loaded).

Một lưu ý quan trọng khác, đặc biệt với mạng điều khiển công nghiệp, là khả năng chịu lỗi của mạng: nghĩa là, cách truyền tín hiệu, topology và/hoặc giao thức của một mạng cụ thể dễ bị hỏng hóc đến mức nào? Ta đã bàn sơ qua một số vấn đề xung quanh topology, nhưng giao thức ảnh hưởng đến độ tin cậy không kém. Ví dụ, một mạng Chủ/Tớ (Master/Slave), dù cực kỳ tất định (điều tốt cho các điều khiển quan trọng), lại phụ thuộc hoàn toàn vào node chủ để giữ mọi thứ vận hành (nói chung là điều xấu cho các điều khiển quan trọng). Nếu node chủ hỏng vì bất kỳ lý do gì, không node nào khác có thể phát được bất kỳ dữ liệu nào, vì chúng sẽ không bao giờ nhận được quyền khe thời gian được phân bổ để làm việc đó, và toàn bộ hệ thống sẽ hỏng.

Một vấn đề tương tự xoay quanh các hệ thống chuyển thẻ bài (token-passing): điều gì xảy ra nếu node đang giữ thẻ bài bị hỏng trước khi chuyển thẻ bài cho node tiếp theo? Một số hệ thống chuyển thẻ bài (token-passing) giải quyết khả năng này bằng cách để vài node được chỉ định tạo ra thẻ bài mới nếu mạng im lặng quá lâu. Cách này hoạt động tốt nếu một node đang giữ thẻ bài chết, nhưng nó gây vấn đề nếu một phần mạng rơi vào im lặng vì một kết nối cáp bị tuột: phần mạng rơi vào im lặng sẽ tự tạo thẻ bài riêng sau một lúc, và về cơ bản bạn còn lại hai mạng nhỏ hơn, mỗi mạng có một thẻ bài được chuyển vòng quanh để duy trì truyền thông. Tuy nhiên, rắc rối xảy ra nếu kết nối cáp đó được cắm lại: hai mạng bị phân đoạn đó được nối lại thành một, và giờ có hai thẻ bài được chuyển vòng quanh một mạng, dẫn đến việc phát của các node xung đột nhau!

Không có ”mạng hoàn hảo” cho mọi ứng dụng. Nhiệm vụ của kỹ sư và kỹ thuật viên là hiểu ứng dụng và hiểu hoạt động của (các) mạng có sẵn. Chỉ khi đó, việc thiết kế và bảo trì hệ thống hiệu quả mới trở thành hiện thực.
