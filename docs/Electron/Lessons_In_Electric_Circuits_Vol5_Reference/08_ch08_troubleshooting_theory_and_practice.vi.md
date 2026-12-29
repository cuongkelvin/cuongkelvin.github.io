# Chương 8: XỬ LÝ SỰ CỐ – LÝ THUYẾT VÀ THỰC HÀNH (TROUBLESHOOTING – THEORY AND PRACTICE)

## 8.1

Có lẽ kỹ năng giá trị nhất nhưng khó học (difficult-to-learn) mà một người làm kỹ thuật có thể có là khả năng xử lý sự cố một hệ thống. Với những ai chưa quen với thuật ngữ này, *troubleshooting* (xử lý sự cố) là hành động xác định chính xác và khắc phục các vấn đề trong bất kỳ loại hệ thống nào. Với một thợ sửa ô tô, điều này có nghĩa là xác định và sửa các vấn đề của xe dựa trên biểu hiện của xe. Với một bác sĩ, điều này có nghĩa là chẩn đoán đúng bệnh của bệnh nhân và kê đơn chữa trị. Với một chuyên gia kinh doanh, điều này có nghĩa là xác định (các) nguồn gốc của sự kém hiệu quả trong một công ty và đề xuất các biện pháp khắc phục.

Người xử lý sự cố phải có khả năng xác định nguyên nhân của một vấn đề chỉ bằng cách xem xét các hậu quả của nó. Hiếm khi nguồn gốc của một vấn đề tự hiện ra trực tiếp cho mọi người thấy. Các mối quan hệ nhân/quả thường phức tạp, ngay cả với những hệ thống có vẻ đơn giản, và người xử lý sự cố thành thạo thường được người khác coi như một kiểu người làm phép màu (miracle-worker) vì khả năng nhanh chóng nhận ra nguyên nhân gốc của một vấn đề. Tuy có những người được trời phú tài năng xử lý sự cố bẩm sinh, đây là một kỹ năng có thể học được như bất kỳ kỹ năng nào khác.

Đôi khi hệ thống cần phân tích ở trong tình trạng tồi tệ đến mức không còn hy vọng làm nó hoạt động trở lại. Khi các điều tra viên sàng lọc đống đổ nát của một chiếc máy bay bị rơi, hoặc khi một bác sĩ khám nghiệm tử thi, họ phải cố hết sức để xác định nguyên nhân của sự hư hỏng nghiêm trọng sau khi sự việc đã xảy ra. May thay, công việc của người xử lý sự cố thường không u ám như vậy. Thông thường, một hệ thống hoạt động sai vẫn còn chạy ở một mức độ nào đó và có thể được người xử lý sự cố kích thích và điều chỉnh như một phần của quy trình chẩn đoán. Theo nghĩa này, xử lý sự cố rất giống phương pháp khoa học: xác định các mối quan hệ nhân/quả bằng thực nghiệm trực tiếp.

Giống như khoa học, xử lý sự cố là sự kết hợp giữa quy trình chuẩn và sự sáng tạo cá nhân. Có những quy trình nhất định được dùng như công cụ để phân biệt (các) nguyên nhân với các hậu quả, nhưng chúng vô dụng nếu không đi kèm một đầu óc sáng tạo và ham tìm hiểu. Trong quá trình xử lý sự cố, người xử lý sự cố có thể phải tự sáng chế kỹ thuật riêng của mình – phù hợp với hệ thống cụ thể đang làm việc – và/hoặc sửa đổi công cụ để thực hiện một nhiệm vụ đặc biệt. Sự sáng tạo là cần thiết khi xem xét một vấn đề từ các góc nhìn khác nhau: học cách đặt những câu hỏi khác khi các câu hỏi ”chuẩn” không dẫn đến câu trả lời hữu ích.

Nếu có một nét tính cách mà tôi thấy gắn liền với khả năng xử lý sự cố xuất sắc hơn bất kỳ nét nào khác, thì đó là óc tò mò kỹ thuật. Những người say mê tìm hiểu cách mọi thứ hoạt động, và không nản lòng trước một vấn đề hóc búa, thường xử lý sự cố giỏi hơn người khác. Richard Feynman, nhà vật lý quá cố từng giảng dạy tại Caltech nhiều năm, đối với tôi là hình mẫu tột bậc của tính cách xử lý sự cố. Đọc bất kỳ cuốn sách (tự) truyện nào của ông vừa bổ ích vừa thú vị, và tôi giới thiệu chúng cho bất kỳ ai muốn phát triển kỹ năng lập luận khoa học/xử lý sự cố của riêng mình.

## 8.2 Những câu hỏi cần đặt ra trước khi tiến hành

- Hệ thống đã từng hoạt động bao giờ chưa? Nếu có, kể từ đó có điều gì xảy ra với nó có thể gây ra vấn đề không?
- Hệ thống này đã từng cho thấy là dễ gặp một số loại hỏng hóc nhất định không?
- Nhu cầu sửa chữa cấp bách đến mức nào?
- Những *mối lo ngại về an toàn* là gì, trước khi tôi bắt đầu xử lý sự cố?
- Những mối lo ngại về chất lượng quy trình là gì, trước khi tôi bắt đầu xử lý sự cố (tôi có thể làm gì mà không gây gián đoạn sản xuất)?

Những câu hỏi sơ bộ này không hề tầm thường. Thực vậy, chúng thiết yếu cho việc xử lý sự cố nhanh chóng và an toàn. Chúng đặc biệt quan trọng khi hệ thống cần xử lý sự cố (trouble-shot) lớn, nguy hiểm và/hoặc đắt tiền.

Đôi khi người xử lý sự cố sẽ phải làm việc trên một hệ thống vẫn đang vận hành đầy đủ (có lẽ ví dụ tột cùng của điều này là một bác sĩ chẩn đoán một bệnh nhân còn sống). Khi (các) nguyên nhân đã được xác định với độ chắc chắn cao, sẽ đến bước hành động khắc phục. Việc khắc phục một lỗi hệ thống mà không làm gián đoạn đáng kể hoạt động của hệ thống có thể rất khó khăn, và nó cần được lập kế hoạch kỹ lưỡng.

Khi việc hành động khắc phục có rủi ro cao, chẳng hạn như phẫu thuật cho một bệnh nhân hoặc sửa chữa một quy trình đang vận hành trong một nhà máy hóa chất, điều thiết yếu là (những) người làm phải lên kế hoạch trước cho những rắc rối có thể xảy ra. Một câu hỏi cần đặt ra trước khi tiến hành sửa chữa là, ”tôi có thể hủy việc sửa chữa như thế nào và tại (những) điểm nào nếu có gì đó trục trặc?” Trong các tình huống rủi ro, điều sống còn là phải có sẵn ”đường thoát” trong kế hoạch hành động khắc phục, phòng khi mọi việc không diễn ra như dự định. Một bác sĩ phẫu thuật đang mổ cho bệnh nhân biết trong ca mổ như vậy có ”điểm không thể quay lại” nào không, và dừng lại để kiểm tra lại (re-check) bệnh nhân trước khi đi qua những điểm đó. Người bác sĩ đó cũng biết cách ”rút lui” khỏi một ca phẫu thuật tại những điểm đó nếu cần.

## 8.3 Các mẹo xử lý sự cố chung

Khi mới tiếp cận một hệ thống bị hỏng hoặc hoạt động sai theo cách nào đó, người mới xử lý sự cố thường không biết bắt đầu từ đâu. Các chiến lược sau đây hoàn toàn không đầy đủ, nhưng cung cấp cho người xử lý sự cố một danh sách kiểm tra đơn giản gồm những câu hỏi cần đặt ra để bắt đầu khoanh vùng vấn đề.

Là các mẹo, những gợi ý xử lý sự cố này không phải là quy trình toàn diện: chúng chỉ đóng vai trò điểm khởi đầu cho quá trình xử lý sự cố. Một phần thiết yếu của việc xử lý sự cố nhanh chóng là đánh giá xác suất, và những mẹo này giúp người xử lý sự cố xác định điểm hỏng khả dĩ nào có khả năng cao hơn hoặc thấp hơn những điểm khác. Việc khoanh vùng cuối cùng hỏng hóc của hệ thống thường được xác định qua các kỹ thuật cụ thể hơn (trình bày ở phần tiếp theo – *Các kỹ thuật xử lý sự cố cụ thể*).

### 8.3.1 Sự cố từng xảy ra trước đây

Nếu thiết bị hoặc quy trình này trước đây đã được biết là hỏng theo một cách cụ thể nhất định, và các điều kiện dẫn đến hỏng hóc thường gặp này không thay đổi, hãy kiểm tra ”cách” này trước. Một hệ quả của mẹo xử lý sự cố này là chỉ thị phải lưu hồ sơ hỏng hóc chi tiết. Lý tưởng nhất là một nhật ký hỏng hóc trên máy tính (computer-based), để các hỏng hóc có thể được tra cứu theo và đối chiếu với một số yếu tố như thời gian, ngày tháng và điều kiện môi trường.

**Ví dụ:** *Động cơ ô tô bị quá nhiệt. Hai lần gần nhất chuyện này xảy ra, nguyên nhân là mức nước làm mát trong bộ tản nhiệt thấp.*

Cách làm: Kiểm tra mức nước làm mát trước. Tất nhiên, lịch sử không hề bảo đảm rằng các triệu chứng hiện tại do cùng một vấn đề gây ra, nhưng vì điều này có khả năng cao hơn, nên kiểm tra nó trước là hợp lý.

Tuy nhiên, nếu nguyên nhân của hỏng hóc thường gặp trong một hệ thống đã được khắc phục (ví dụ chỗ rò gây mức nước làm mát thấp trước đây đã được sửa), thì lần này nó có thể không phải là nguyên nhân có khả năng của sự cố.

### 8.3.2 Những thay đổi gần đây

Nếu một hệ thống gặp vấn đề ngay sau một đợt bảo trì hoặc thay đổi nào đó, các vấn đề có thể liên quan đến những thay đổi đó.

**Ví dụ:** *Người thợ vừa điều chỉnh động cơ xe của tôi, và giờ tôi nghe thấy một tiếng lạch cạch mà trước khi đưa xe đi sửa tôi không nghe thấy.*

Cách làm: Kiểm tra xem có thứ gì người thợ để lỏng sau công việc điều chỉnh động cơ (tune-up) không.

### 8.3.3 Chức năng hoạt động và không hoạt động (non-function)

Nếu một hệ thống không tạo ra kết quả cuối cùng mong muốn, hãy tìm xem nó *đang* làm đúng những gì; nói cách khác, xác định vấn đề *không* nằm ở đâu, và tập trung nỗ lực vào chỗ khác. Bất kỳ linh kiện hay hệ thống con nào cần thiết để các phần đang hoạt động đúng vận hành được thì có lẽ đều ổn. Mức độ hỏng thường có thể cho bạn biết phần nào của nó là thủ phạm.

**Ví dụ:** *Chiếc radio hoạt động tốt ở băng AM, nhưng không hoạt động ở băng FM.*

Cách làm: Loại khỏi danh sách các nguyên nhân khả dĩ mọi thứ trong radio cần thiết cho chức năng của băng AM. Dù nguồn gốc vấn đề là gì, nó chỉ liên quan đến băng FM chứ không liên quan đến băng AM. Điều này loại trừ bộ khuếch đại âm thanh, loa, cầu chì, bộ nguồn và gần như toàn bộ dây nối bên ngoài. Việc có thể loại trừ các phần của hệ thống khỏi danh sách hỏng hóc khả dĩ sẽ thu hẹp phạm vi vấn đề và làm cho phần còn lại của quy trình xử lý sự cố hiệu quả hơn.

### 8.3.4 Đặt giả thuyết

Dựa trên hiểu biết của bạn về cách một hệ thống hoạt động, hãy nghĩ đến các loại hỏng hóc khác nhau có thể khiến vấn đề này (hoặc các hiện tượng này) xảy ra, và kiểm tra những hỏng hóc đó (bắt đầu từ cái có khả năng nhất dựa trên hoàn cảnh, lịch sử, hoặc hiểu biết về các điểm yếu của linh kiện).

**Ví dụ:** *Động cơ ô tô bị quá nhiệt.*

Cách làm: Xem xét các nguyên nhân khả dĩ gây quá nhiệt, dựa trên những gì bạn biết về hoạt động của động cơ. Hoặc động cơ đang sinh ra quá nhiều nhiệt, hoặc nó không thải nhiệt đủ tốt (nhiều khả năng là trường hợp sau). Động não ra một số nguyên nhân khả dĩ: dây curoa quạt bị lỏng, bộ tản nhiệt bị tắc, bơm nước hỏng, mức nước làm mát thấp, v.v. Hãy kiểm tra từng khả năng đó trước khi kiểm tra các khả năng khác.

## 8.4 Các kỹ thuật xử lý sự cố cụ thể

Sau khi áp dụng một số mẹo xử lý sự cố chung để thu hẹp phạm vi vị trí của vấn đề, có những kỹ thuật hữu ích để khoanh vùng nó sâu hơn. Dưới đây là một vài kỹ thuật:

### 8.4.1 Hoán đổi các linh kiện giống nhau

Trong một hệ thống có các hệ thống con giống nhau hoặc song song, hãy hoán đổi linh kiện giữa các hệ thống con đó và xem vấn đề có di chuyển theo linh kiện được hoán đổi hay không. Nếu có, bạn vừa hoán đổi đúng linh kiện bị lỗi; nếu không, hãy tiếp tục tìm!

Đây là một phương pháp xử lý sự cố mạnh, vì nó cho bạn cả chỉ thị dương lẫn chỉ thị âm về lỗi của linh kiện được hoán đổi: khi bộ phận hỏng được trao đổi giữa các hệ thống giống nhau, hệ thống con trước đó bị hỏng sẽ hoạt động lại và hệ thống con trước đó tốt sẽ bị hỏng.

Có lần tôi đã xử lý được một vấn đề khó nắm bắt với hệ thống đánh lửa động cơ ô tô bằng phương pháp này: tình cờ tôi có một người bạn có chiếc xe dùng đúng cùng model hệ thống đánh lửa. Chúng tôi hoán đổi các bộ phận giữa hai động cơ (bộ chia điện, dây bugi, mô-bin đánh lửa – từng cái một) cho đến khi vấn đề chuyển sang chiếc xe kia. Vấn đề hóa ra là một mô-bin đánh lửa ”yếu”, và nó chỉ bộc lộ khi tải nặng (một điều kiện không thể mô phỏng trong ga-ra của tôi). Bình thường, loại vấn đề này chỉ có thể xác định chính xác bằng một máy phân tích hệ thống đánh lửa (hoặc oscilloscope) *và* một máy đo công suất (dynamometer) để mô phỏng điều kiện lái có tải. Tuy nhiên, kỹ thuật này đã xác nhận nguồn gốc vấn đề với độ chính xác 100%, mà không dùng bất kỳ thiết bị chẩn đoán nào.

Thỉnh thoảng bạn có thể hoán đổi một linh kiện và thấy vấn đề vẫn còn, nhưng đã thay đổi theo cách nào đó. Điều này cho bạn biết các linh kiện bạn vừa hoán đổi *khác nhau theo cách nào đó* (hiệu chuẩn khác, chức năng khác), và không gì hơn. Tuy nhiên, đừng gạt bỏ thông tin này chỉ vì nó không dẫn bạn thẳng đến vấn đề – hãy tìm những thay đổi khác trong toàn bộ hệ thống do việc hoán đổi gây ra, và cố tìm hiểu xem những thay đổi này cho bạn biết gì về nguồn gốc vấn đề.

Một lưu ý quan trọng với kỹ thuật này là khả năng gây thêm hư hỏng. Giả sử một linh kiện bị hỏng do một hỏng hóc khác, ít lộ rõ hơn, trong hệ thống. Hoán đổi linh kiện bị hỏng với một linh kiện tốt sẽ khiến linh kiện tốt cũng bị hỏng. Ví dụ, giả sử một mạch bị ngắn mạch, làm ”đứt” cầu chì bảo vệ của mạch đó. Cầu chì đứt không thể thấy rõ khi nhìn, và bạn không có đồng hồ đo để kiểm tra cầu chì bằng điện, nên bạn quyết định hoán đổi cầu chì nghi ngờ với một cầu chì cùng định mức từ một mạch đang hoạt động. Kết quả là cầu chì tốt bạn chuyển sang mạch bị ngắn mạch cũng bị đứt, để lại cho bạn hai cầu chì đứt và hai mạch không hoạt động (non-working). Ít ra thì bạn biết chắc chắn rằng cầu chì ban đầu *đã* bị đứt, vì mạch mà nó được chuyển sang đã ngừng hoạt động sau khi hoán đổi, nhưng hiểu biết này chỉ có được với cái giá là mất một cầu chì tốt và thêm ”thời gian ngừng hoạt động” của mạch thứ hai.

Một ví dụ khác minh họa lưu ý này là vấn đề hệ thống đánh lửa đã nói ở trên. Giả sử mô-bin đánh lửa ”yếu” đã khiến động cơ bị nổ ngược (backfire), làm hỏng ống xả. Nếu việc hoán đổi các bộ phận hệ thống đánh lửa với một xe khác khiến vấn đề chuyển sang xe kia, ống xả của xe kia cũng có thể bị hỏng. Theo quy tắc chung, kỹ thuật hoán đổi các linh kiện giống nhau chỉ nên dùng khi khả năng gây thêm hư hỏng là tối thiểu. Đây là một kỹ thuật tuyệt vời để khoanh vùng các vấn đề không gây hư hỏng thêm (non-destructive).

**Ví dụ 1:** *Bạn đang làm việc với một máy công cụ CNC có các bộ truyền động trục X, Y và Z-axis. Trục Y không hoạt động, nhưng các trục X và Z hoạt động. Cả ba trục dùng chung các linh kiện giống nhau (bộ mã hóa phản hồi, bộ truyền động động cơ servo, động cơ servo).*

Cách làm: Hoán đổi các linh kiện giống nhau này, từng cái một, giữa trục Y và một trong hai trục đang hoạt động (X hoặc Z), và sau mỗi lần hoán đổi xem vấn đề có di chuyển theo việc hoán đổi hay không.

**Ví dụ 2:** *Một hệ thống âm thanh stereo không phát ra tiếng ở loa trái, nhưng loa phải hoạt động bình thường.*

Cách làm: Thử hoán đổi các linh kiện tương ứng giữa hai kênh và xem vấn đề có đổi bên, từ trái sang phải không. Khi nó đổi bên, bạn đã tìm ra linh kiện bị lỗi. Chẳng hạn, bạn có thể hoán đổi loa giữa hai kênh: nếu vấn đề chuyển sang bên kia (tức là cùng chiếc loa trước đó bị câm vẫn câm, khi giờ nó đã được nối vào cáp kênh phải) thì bạn biết chiếc loa đó bị hỏng. Nếu vấn đề vẫn ở cùng một bên (tức là chiếc loa trước đó câm giờ phát ra tiếng sau khi được chuyển sang phía bên kia phòng và nối vào cáp kia), thì bạn biết các loa đều tốt, và vấn đề phải nằm ở chỗ khác (có thể ở cáp nối chiếc loa câm với bộ khuếch đại, hoặc ở chính bộ khuếch đại).

Nếu các loa đã được xác nhận là tốt, bạn có thể kiểm tra các cáp bằng cùng phương pháp. Hoán đổi các cáp sao cho mỗi cáp giờ nối vào kênh kia của bộ khuếch đại và vào chiếc loa kia. Một lần nữa, nếu vấn đề đổi bên (tức là giờ loa phải ”câm” và loa trái phát ra tiếng), thì cáp đang nối vào loa phải phải là cáp bị lỗi. Nếu không lần hoán đổi nào (cả loa lẫn cáp) khiến vấn đề đổi bên từ trái sang phải, thì vấn đề phải nằm bên trong bộ khuếch đại (tức là đầu ra kênh trái hẳn đã ”chết”).

### 8.4.2 Tháo bỏ các linh kiện song song

Nếu một hệ thống gồm nhiều linh kiện song song hoặc dự phòng có thể tháo ra mà không làm tê liệt toàn bộ hệ thống, hãy bắt đầu tháo các linh kiện này (từng cái một) và xem mọi thứ có bắt đầu hoạt động lại không.

**Ví dụ 1:** *Một mạng truyền thông topo ”hình sao” giữa nhiều máy tính bị hỏng. Không máy tính nào có thể giao tiếp với nhau.*

Cách làm: Thử rút từng máy tính ra khỏi mạng, từng cái một, và xem mạng có hoạt động lại sau khi rút một máy nào đó không. Nếu có, thì máy tính được rút ra cuối cùng đó có thể là thủ phạm (nó có thể đã ”gây nghẽn” mạng do liên tục xuất dữ liệu hoặc nhiễu).

**Ví dụ 2:** *Cầu chì trong nhà cứ bị đứt (hoặc cầu dao cứ nhảy) sau một khoảng thời gian ngắn.*

Cách làm: Rút các thiết bị gia dụng khỏi mạch đó cho đến khi cầu chì hoặc cầu dao không còn ngắt mạch nữa. Nếu bạn có thể loại bỏ vấn đề bằng cách rút một thiết bị duy nhất, thì thiết bị đó có thể bị lỗi. Nếu bạn thấy rằng rút gần như bất kỳ thiết bị nào cũng giải quyết được vấn đề, thì có thể mạch chỉ đơn giản là bị quá tải do có quá nhiều thiết bị, chẳng thiết bị nào bị lỗi cả.

### 8.4.3 Chia hệ thống thành các phần và kiểm tra các phần đó

Trong một hệ thống có nhiều phần hoặc nhiều tầng, hãy đo cẩn thận các biến đi vào và đi ra khỏi mỗi tầng cho đến khi bạn tìm thấy một tầng mà mọi thứ có vẻ không ổn.

**Ví dụ 1:** *Một chiếc radio không hoạt động (không phát ra tiếng ở loa))*

Cách làm: Chia mạch thành các tầng: tầng dò đài, các tầng trộn, tầng khuếch đại, cho đến tận (các) loa. Đo tín hiệu tại các điểm kiểm tra giữa các tầng này và xác định xem một tầng có hoạt động đúng hay không.

**Ví dụ 2:** *Một mạch cộng analog không hoạt động đúng.*

![](images/p127_1.png)

Cách làm: Tôi sẽ kiểm tra mạng lấy trung bình thụ động (ba điện trở ở góc dưới bên trái (lower-left) của sơ đồ) để xem điện áp đúng (đã lấy trung bình) có xuất hiện tại đầu vào không đảo của op-amp không. Sau đó tôi sẽ đo điện áp tại đầu vào đảo để xem nó có bằng điện áp tại đầu vào không đảo không (hoặc, cách khác, đo hiệu điện áp giữa hai đầu vào của op-amp, vì nó phải bằng không). Tiếp tục kiểm tra các phần của mạch (hoặc chỉ các điểm kiểm tra trong mạch) để xem bạn có đo được các điện áp và dòng điện như kỳ vọng không.

### 8.4.4 Đơn giản hóa và xây dựng lại

Có liên hệ chặt chẽ với chiến lược chia hệ thống thành các phần, đây thực ra là một kỹ thuật thiết kế và chế tạo hữu ích cho các mạch, máy móc hoặc hệ thống mới. Bắt đầu quá trình thiết kế và xây dựng bằng những bước nhỏ, dẫn đến những bước ngày càng lớn hơn, luôn dễ hơn là xây dựng toàn bộ một lúc rồi cố xử lý sự cố nó như một tổng thể.

Giả sử có người đang chế tạo một chiếc ô tô theo yêu cầu riêng. Người đó sẽ thật dại dột nếu bắt vít tất cả các bộ phận lại với nhau mà không kiểm tra và thử nghiệm các linh kiện và hệ thống con trong quá trình làm, rồi kỳ vọng mọi thứ hoạt động hoàn hảo sau khi đã lắp ráp xong. Lý tưởng nhất là người chế tạo sẽ kiểm tra hoạt động đúng của các linh kiện dọc theo quá trình xây dựng: khởi động và điều chỉnh động cơ *trước khi* nối nó với hệ truyền động, kiểm tra các vấn đề về dây điện *trước khi* lắp tất cả các tấm che vào chỗ, kiểm tra hệ thống phanh trên lối đi trong nhà *trước khi* đưa xe ra đường, v.v.

Vô số lần tôi đã chứng kiến sinh viên lắp một mạch thí nghiệm phức tạp rồi gặp khó khăn trong việc làm cho nó hoạt động vì họ đã không dừng lại để kiểm tra mọi thứ trong quá trình làm: kiểm tra mọi điện trở *trước khi* cắm chúng vào chỗ, bảo đảm bộ nguồn điều chỉnh điện áp đầy đủ *trước khi* cố cấp nguồn cho bất cứ thứ gì bằng nó, v.v. Bản tính con người là vội vã hoàn thành một dự án, nghĩ rằng những bước kiểm tra như vậy là phí thời gian quý báu. Tuy nhiên, thời gian lãng phí cho việc xử lý sự cố một mạch hoạt động sai sẽ nhiều hơn thời gian bỏ ra để kiểm tra hoạt động của các hệ thống con trong suốt quá trình xây dựng.

Hãy lấy ví dụ mạch cộng analog ở phần trước: nếu nó không hoạt động đúng thì sao? Bạn sẽ đơn giản hóa nó và kiểm tra nó theo từng tầng như thế nào? Bạn có thể nối lại op-amp thành một bộ so sánh cơ bản và xem nó có đáp ứng với điện áp đầu vào vi sai không, và/hoặc nối nó thành một bộ theo điện áp (đệm) và xem nó có xuất ra cùng điện áp analog với đầu vào không. Nếu nó không thực hiện được những chức năng đơn giản này, nó sẽ không bao giờ thực hiện được chức năng của nó trong mạch cộng! Bằng cách lột bỏ sự phức tạp của mạch cộng, rút gọn nó xuống còn một op-amp (gần như) trần, bạn có thể kiểm tra chức năng của linh kiện đó rồi xây dựng tiếp từ đó (thêm điện trở hồi tiếp và kiểm tra việc khuếch đại điện áp, rồi thêm các điện trở đầu vào và kiểm tra việc cộng điện áp), kiểm tra các kết quả kỳ vọng dọc đường.

### 8.4.5 Bẫy tín hiệu

Thiết lập thiết bị đo (chẳng hạn bộ ghi dữ liệu, máy ghi biểu đồ, hoặc đồng hồ vạn năng đặt ở chế độ ”record”) để theo dõi một tín hiệu trong một khoảng thời gian. Điều này đặc biệt hữu ích khi truy tìm các vấn đề chập chờn, những vấn đề hay xuất hiện đúng lúc bạn vừa quay lưng bỏ đi.

Điều này có thể thiết yếu để chứng minh cái gì xảy ra trước trong một hệ thống tác động nhanh (fast-acting). Nhiều hệ thống nhanh (đặc biệt là các hệ thống ”trip” ngắt máy) có khả năng giám sát ”first out” để cung cấp loại dữ liệu này.

**Ví dụ #1:** *Một hệ thống điều khiển turbine tự động ngắt máy để đáp ứng một tình trạng bất thường. Tuy nhiên, đến khi một kỹ thuật viên tới hiện trường để khảo sát tình trạng của turbine, mọi thứ đã ở trạng thái ”dừng” và không thể biết tín hiệu hay tình trạng nào đã gây ra lần ngắt máy ban đầu, vì giờ mọi thông số vận hành đều ”bất thường.”*

Cách làm: Một kỹ thuật viên tôi quen đã dùng máy quay video để ghi lại bảng điều khiển turbine, để anh ấy có thể thấy cái gì xảy ra trước (qua chỉ thị trên các đồng hồ) trong một sự kiện ngắt máy tự động (automatic-shutdown). Chỉ nhìn vào bảng sau khi sự việc đã xảy ra thì không có cách nào biết *tín hiệu nào* đã ngắt turbine, nhưng việc phát lại băng video sẽ cho thấy những gì xảy ra theo trình tự, đến độ phân giải thời gian từng khung hình (frame-by-frame).

**Ví dụ #2**: *Một hệ thống báo động đang kích hoạt sai, và bạn nghi rằng nguyên nhân có thể là một mối nối dây cụ thể đang bị hỏng dần. Đáng tiếc, vấn đề không bao giờ xuất hiện khi bạn đang theo dõi nó!*

Cách làm: Nhiều đồng hồ vạn năng digital hiện đại có chế độ ”record”, nhờ đó chúng có thể theo dõi một điện áp, dòng điện hoặc điện trở theo thời gian và ghi lại liệu số đo đó có lệch đáng kể khỏi một giá trị bình thường hay không. Đây là một công cụ vô giá để dùng với các hỏng hóc ”chập chờn” của hệ thống điện tử.

## 8.5 Những hỏng hóc có khả năng xảy ra trong các hệ thống đã được kiểm chứng

Các vấn đề sau được sắp xếp theo thứ tự từ có khả năng nhất đến ít có khả năng nhất, từ trên xuống dưới. Thứ tự này được xác định phần lớn từ kinh nghiệm cá nhân trong việc xử lý sự cố điện và điện tử trong các ứng dụng ô tô, công nghiệp và gia đình. Thứ tự này cũng giả định một mạch hoặc hệ thống đã được kiểm chứng là hoạt động như thiết kế và đã hỏng sau một thời gian vận hành đáng kể. Các vấn đề gặp ở những mạch và hệ thống mới lắp ráp không nhất thiết có cùng xác suất xảy ra.

### 8.5.1 Lỗi của người vận hành

Một nguyên nhân thường gặp của hỏng hóc hệ thống là lỗi từ phía những con người vận hành nó. Nguyên nhân gây sự cố này được đặt ở đầu danh sách, nhưng tất nhiên khả năng thực tế phụ thuộc phần lớn vào những cá nhân cụ thể chịu trách nhiệm vận hành. Khi lỗi của người vận hành là nguyên nhân của một hỏng hóc, *khó có khả năng* nó được thừa nhận trước khi điều tra. Tôi không có ý ngụ ý rằng người vận hành thiếu năng lực và vô trách nhiệm – hoàn toàn ngược lại: những người này thường là thầy giỏi nhất để bạn học về chức năng của hệ thống và nắm được lịch sử hỏng hóc – nhưng thực tế về lỗi con người là không thể bỏ qua. Một thái độ tích cực kết hợp với kỹ năng giao tiếp tốt từ phía người xử lý sự cố sẽ giúp ích rất nhiều trong việc xử lý sự cố khi lỗi con người là nguyên nhân gốc của hỏng hóc.

### 8.5.2 Mối nối dây kém

Dù điều này nghe có vẻ khó tin với người mới học điện tử, một tỉ lệ cao các vấn đề của hệ thống điện và điện tử là do một nguồn gây sự cố rất đơn giản: các mối nối dây kém (tức là bị hở hoặc bị ngắn mạch). Điều này đặc biệt đúng khi môi trường khắc nghiệt, bao gồm các yếu tố như rung động mạnh và/hoặc không khí ăn mòn. Các điểm nối trong mọi loại đầu nối phích cắm-ổ cắm (plug-and-socket), dải đầu nối (terminal strip) hay mối nối dây có nguy cơ hỏng cao nhất. Loại ”mối nối” cũng bao gồm các tiếp điểm switch cơ khí, có thể được coi như một đầu nối đóng cắt nhiều lần (high-cycle). Đầu cốt nối dây không đúng (chẳng hạn một đầu nối kiểu bấm ép (compression-style) được bấm lên đầu một dây đặc – một *faux pas* (sai lầm) rõ ràng) có thể gây ra mối nối có điện trở cao (high-resistance) sau một thời gian dùng không trục trặc (trouble-free).

Cần lưu ý rằng các mối nối trong hệ thống điện áp thấp (low-voltage) thường gây rắc rối hơn nhiều so với các mối nối trong hệ thống điện áp cao (high-voltage). Lý do chính là tác động của hồ quang qua một chỗ gián đoạn (chỗ đứt mạch) trong các hệ thống điện áp cao hơn (higher-voltage) có xu hướng thổi bay các lớp bụi bẩn và ăn mòn cách điện, thậm chí có thể hàn dính hai đầu với nhau nếu kéo dài đủ lâu. Các hệ thống điện áp thấp (Low-voltage) thường không tạo ra hồ quang mạnh như vậy qua khe hở của chỗ đứt mạch, và cũng có xu hướng nhạy hơn với điện trở thêm vào trong mạch. Các tiếp điểm switch cơ khí dùng trong hệ thống điện áp thấp (low-voltage) có lợi khi được cho dẫn *dòng điện làm ướt* (*wetting current*) tối thiểu được khuyến nghị để tạo ra một lượng hồ quang vừa phải khi mở, ngay cả khi mức dòng điện này không cần thiết cho hoạt động của các linh kiện khác trong mạch.

Mặc dù hỏng *hở mạch* có xu hướng phổ biến hơn hỏng *ngắn mạch*, ”ngắn mạch” vẫn chiếm một tỉ lệ đáng kể trong các dạng hỏng của dây điện. Nhiều trường hợp ngắn mạch là do lớp cách điện của dây bị xuống cấp. Điều này, một lần nữa, đặc biệt đúng khi môi trường khắc nghiệt, bao gồm các yếu tố như rung động mạnh, nhiệt độ cao, độ ẩm cao hoặc điện áp cao. Hiếm khi thấy một tiếp điểm switch cơ khí hỏng ở trạng thái ngắn mạch, trừ trường hợp các tiếp điểm dòng điện lớn (high-current), nơi có thể xảy ra hiện tượng ”hàn dính” tiếp điểm trong điều kiện quá dòng. Ngắn mạch cũng có thể do chất dẫn điện tích tụ qua các đoạn của dải đầu nối hoặc ở mặt sau của bảng mạch in.

Một trường hợp ngắn mạch dây phổ biến là *chạm đất* (*ground fault*), khi một dây dẫn vô tình tiếp xúc với đất hoặc với khung máy nối đất. Điều này có thể làm thay đổi (các) điện áp hiện có giữa các dây dẫn khác trong mạch và đất, từ đó gây ra những trục trặc hệ thống kỳ quặc và/hoặc nguy hiểm cho con người.

### 8.5.3 Các vấn đề về bộ nguồn

Những vấn đề này thường gồm các thiết bị bảo vệ quá dòng bị ngắt hoặc hư hỏng do quá nhiệt. Mặc dù mạch của bộ nguồn thường ít phức tạp hơn mạch được cấp nguồn, và vì vậy chỉ xét riêng điều đó thì đáng lẽ phải ít bị hỏng hơn, nhưng nó thường xử lý nhiều công suất hơn bất kỳ phần nào khác của hệ thống và do đó phải chịu điện áp và/hoặc dòng điện lớn hơn. Ngoài ra, do thiết kế tương đối đơn giản, bộ nguồn của một hệ thống có thể không nhận được sự quan tâm kỹ thuật xứng đáng, vì phần lớn sự tập trung kỹ thuật dành cho những phần hào nhoáng hơn của hệ thống.

### 8.5.4 Linh kiện tích cực

Linh kiện tích cực (thiết bị khuếch đại) có xu hướng hỏng thường xuyên hơn các thiết bị thụ động (không khuếch đại – non-amplifying), do độ phức tạp lớn hơn và xu hướng khuếch đại các tình trạng quá áp/quá dòng (overvoltage/overcurrent). Các linh kiện bán dẫn nổi tiếng là dễ hỏng do quá tải quá độ về điện (xung điện áp/dòng điện) và quá tải nhiệt. Các linh kiện đèn điện tử chịu được cả hai dạng hỏng này tốt hơn nhiều, nhưng nói chung dễ bị hỏng cơ học hơn do cấu tạo mỏng manh.

### 8.5.5 Linh kiện thụ động

Các linh kiện không khuếch đại (Non-amplifying) là bền bỉ nhất, sự đơn giản tương đối cho chúng một lợi thế thống kê so với các thiết bị tích cực. Danh sách sau đưa ra quan hệ gần đúng về xác suất hỏng (một lần nữa, trên cùng là có khả năng nhất và dưới cùng là ít có khả năng nhất):

- Tụ điện (ngắn mạch), đặc biệt là tụ điện *hóa* (*electrolytic*). Chất điện phân dạng sệt có xu hướng mất ẩm theo thời gian, dẫn đến hỏng. Các lớp điện môi mỏng có thể bị đánh thủng bởi các xung quá áp quá độ.
- Diode hở mạch (diode chỉnh lưu) hoặc ngắn mạch (diode Zener).
- Cuộn dây của cuộn cảm và biến áp bị hở hoặc bị ngắn mạch với lõi dẫn điện. Các hỏng hóc liên quan đến quá nhiệt (đánh thủng cách điện) dễ được phát hiện qua mùi.
- Điện trở hở mạch, hầu như không bao giờ ngắn mạch. Thường là do nóng vì quá dòng, dù ít gặp hơn là do xung quá áp quá độ (phóng hồ quang – arc-over) hoặc hư hỏng vật lý (rung động hoặc va đập). Điện trở cũng có thể thay đổi giá trị điện trở nếu bị quá nhiệt!

## 8.6 Những hỏng hóc có khả năng xảy ra trong các hệ thống chưa được kiểm chứng

*”Mọi người đều có thể mắc lỗi;”* **John Locke**

Trong khi phần trước nói về hỏng hóc linh kiện trong các hệ thống đã vận hành thành công một thời gian, phần này tập trung vào những vấn đề gây khó khăn cho các hệ thống hoàn toàn mới (brand-new). Trong trường hợp này, các dạng hỏng thường không thuộc loại do lão hóa, mà liên quan đến những sai sót trong thiết kế và lắp ráp do con người gây ra.

### 8.6.1 Các vấn đề về dây điện

Trong trường hợp này, mối nối kém thường do lỗi lắp ráp, chẳng hạn nối vào sai điểm hoặc chế tạo đầu nối kém. Hỏng do ngắn mạch cũng có gặp, nhưng thường liên quan đến nối sai (dây dẫn vô tình được gắn vào điểm nối đất) hoặc dây bị kẹp dưới nắp hộp.

Một vấn đề khác liên quan đến dây điện (wiring-related) gặp ở các hệ thống mới là nhiễu tĩnh điện hoặc nhiễu điện từ giữa các mạch khác nhau do dây đi quá gần nhau. Loại vấn đề này dễ phát sinh khi đi các bó dây quá gần nhau (đặc biệt là đi cáp tín hiệu gần dây dẫn điện lực), và thường rất khó nhận biết và định vị bằng thiết bị đo kiểm.

### 8.6.2 Các vấn đề về bộ nguồn

Cầu chì bị đứt và cầu dao bị nhảy là những nguồn gây sự cố có khả năng, đặc biệt nếu dự án được nói đến là phần bổ sung vào một hệ thống đang hoạt động sẵn (already-functioning). Tải có thể lớn hơn dự kiến, dẫn đến quá tải và sau đó là hỏng bộ nguồn.

### 8.6.3 Linh kiện bị lỗi

Trong trường hợp một hệ thống mới lắp ráp (newly-assembled), xác suất lỗi linh kiện không dễ dự đoán như trường hợp một hệ thống đang vận hành rồi hỏng theo thời gian. *Bất kỳ* loại linh kiện nào – tích cực hay thụ động – cũng có thể bị phát hiện là lỗi hoặc có giá trị không chính xác ngay khi ”mới mở hộp” với xác suất xấp xỉ như nhau, trừ khi có những độ nhạy cụ thể khi vận chuyển (ví dụ đèn chân không dễ vỡ hoặc các linh kiện bán dẫn nhạy tĩnh điện). Hơn nữa, những loại hỏng hóc này không phải lúc nào cũng dễ nhận biết bằng mắt hay bằng mũi như một hỏng hóc do lão hóa (age-) hay do xung quá độ (transient-induced).

### 8.6.4 Cấu hình hệ thống không đúng

Ngày càng hay gặp trong các hệ thống lớn dùng linh kiện dựa trên vi xử lý (microprocessor-based), các vấn đề ”lập trình” vẫn có thể gây khó khăn cho các hệ thống không dùng vi xử lý (non-microprocessor) dưới dạng cài đặt relay trễ thời gian (time-delay) sai, hiệu chuẩn công tắc hành trình (limit switch) sai và trình tự của drum switch sai. Các linh kiện phức tạp có ”jumper” cấu hình hoặc switch để điều khiển hoạt động có thể không được ”lập trình” đúng.

Các linh kiện có thể được dùng trong một hệ thống mới ngoài dải chịu đựng của chúng. Ví dụ, có thể đã lắp những điện trở có công suất định mức quá thấp, hoặc dung sai quá lớn. Cảm biến, thiết bị đo và cơ cấu điều khiển có thể chưa được hiệu chuẩn, hoặc được hiệu chuẩn sai dải.

### 8.6.5 Lỗi thiết kế

Có lẽ khó xác định chính xác nhất và chậm được nhận ra nhất (đặc biệt là bởi người thiết kế chính) là vấn đề lỗi thiết kế, khi hệ thống không hoạt động đơn giản vì nó *không thể* hoạt động như đã thiết kế. Điều này có thể tầm thường như việc người thiết kế chỉ định sai linh kiện trong một hệ thống, hoặc căn bản như việc một hệ thống không hoạt động do người thiết kế hiểu sai về vật lý.

Có lần tôi thấy một hệ thống điều khiển turbine được lắp đặt dùng một công tắc áp suất thấp (low-pressure) trên đường ống dầu bôi trơn để ngắt turbine nếu áp suất dầu giảm xuống mức không đủ. Áp suất dầu bôi trơn được cung cấp bởi một bơm dầu do chính turbine quay. Khi lắp đặt xong, turbine không chịu khởi động. Tại sao? Vì khi nó dừng, bơm dầu không quay, do đó không có áp suất dầu để bôi trơn turbine. Công tắc áp suất dầu thấp (low-oil-pressure) phát hiện tình trạng này và hệ thống điều khiển giữ turbine ở chế độ ngắt máy, ngăn nó khởi động. Đây là một ví dụ kinh điển về khiếm khuyết thiết kế, và nó chỉ có thể được khắc phục bằng một thay đổi trong logic của hệ thống.

Trong khi hầu hết các khiếm khuyết thiết kế bộc lộ sớm trong vòng đời vận hành của hệ thống, một số vẫn ẩn giấu cho đến khi có đúng những điều kiện kích hoạt lỗi. Những loại khiếm khuyết này khó phát hiện nhất, vì người xử lý sự cố thường bỏ qua khả năng có lỗi thiết kế do hệ thống được giả định là ”đã được kiểm chứng.” Ví dụ hệ thống bôi trơn turbine là một khiếm khuyết thiết kế không thể bỏ qua khi khởi động (start-up). Một ví dụ về khiếm khuyết thiết kế ”ẩn” có thể là một hệ thống làm mát khẩn cấp bị lỗi của một chiếc máy, được thiết kế để không hoạt động cho đến khi đạt tới những điều kiện bất thường nhất định – những điều kiện có thể không bao giờ xảy ra trong suốt vòng đời của hệ thống.

## 8.7 Những cạm bẫy tiềm ẩn

Lập luận sai lầm và quan hệ giao tiếp kém là nguyên nhân khiến các nỗ lực xử lý sự cố thất bại hoặc kéo dài nhiều hơn bất kỳ trở ngại nào khác. Với điều này trong đầu, người muốn trở thành người xử lý sự cố cần biết một vài sai lầm xử lý sự cố thường gặp.

**Tin rằng một linh kiện hoàn toàn mới (brand-new) sẽ luôn luôn tốt.** Tuy nói chung đúng là một linh kiện mới sẽ ở tình trạng tốt, điều đó không *phải lúc nào* cũng đúng. Cũng có thể một linh kiện đã bị dán nhãn sai (mis-labeled) và có thể có sai giá trị (thường thì việc dán nhãn sai (mis-labeling) này là sai sót xảy ra ở khâu phân phối hoặc lưu kho chứ không phải ở nhà sản xuất, nhưng một lần nữa, *không phải lúc nào cũng vậy*!).

**Không kiểm tra định kỳ thiết bị đo của bạn.** Điều này đặc biệt đúng với các đồng hồ đo chạy pin (battery-powered), vì pin yếu có thể cho số đo sai. Khi dùng đồng hồ đo để kiểm tra an toàn (safety-check) điện áp nguy hiểm, hãy nhớ thử đồng hồ trên một nguồn điện áp đã biết cả *trước* và *sau* khi kiểm tra mạch cần bảo dưỡng, để bảo đảm đồng hồ ở tình trạng hoạt động đúng.

**Cho rằng chỉ có một hỏng hóc gây ra vấn đề.** Các vấn đề hệ thống chỉ có một hỏng hóc (Single-failure) là lý tưởng cho việc xử lý sự cố, nhưng đôi khi hỏng hóc xảy ra nhiều cái cùng lúc. Trong một số trường hợp, hỏng hóc của một linh kiện có thể dẫn đến một tình trạng hệ thống làm hỏng các linh kiện khác. Đôi khi một linh kiện ở tình trạng chập chờn không bị phát hiện trong một thời gian dài, rồi khi một linh kiện khác hỏng thì hệ thống gặp vấn đề với *cả hai* linh kiện.

**Nhầm sự trùng hợp với quan hệ nhân quả.** Chỉ vì hai sự kiện xảy ra gần như cùng lúc *không* nhất thiết có nghĩa là sự kiện này *gây ra* sự kiện kia! Chúng có thể đều là hệ quả của một nguyên nhân chung, hoặc có thể hoàn toàn không liên quan! Nếu có thể, hãy thử tái tạo cùng tình trạng bị nghi là nguyên nhân và xem sự kiện bị nghi là trùng hợp có xảy ra lần nữa không. Nếu không, thì hoặc là không có quan hệ nhân quả như đã giả định. Điều này có thể có nghĩa là hoàn toàn không có quan hệ nhân quả nào giữa hai sự kiện, hoặc là có một quan hệ nhân quả, chỉ là không phải cái bạn đã nghĩ.

**Mù quáng do tự gây ra (Self-induced).** Sau một thời gian dài cố gắng xử lý một vấn đề khó, bạn có thể trở nên mệt mỏi và bắt đầu bỏ sót những manh mối quan trọng của vấn đề. Hãy nghỉ một chút và để người khác xem xét nó một lúc. Bạn sẽ ngạc nhiên về sự khác biệt mà điều này có thể tạo ra. Mặt khác, nhờ giúp đỡ ngay từ đầu quá trình xử lý sự cố nói chung là một ý tồi. Xử lý sự cố hiệu quả đòi hỏi tư duy phức tạp, nhiều tầng (multi-level), vốn không dễ truyền đạt cho người khác. Thường thì ”xử lý sự cố theo nhóm” tốn nhiều thời gian hơn và gây nhiều bực bội hơn là tự làm. Một ngoại lệ của quy tắc này là khi kiến thức của những người xử lý sự cố bổ sung cho nhau: ví dụ, một kỹ thuật viên biết điện tử nhưng không biết vận hành máy, làm việc cùng một người vận hành biết chức năng của máy nhưng không biết điện tử.

**Không đặt câu hỏi về công việc xử lý sự cố của người khác trong cùng một công việc.** Điều này nghe có vẻ khá hoài nghi và khó chịu với người khác, nhưng đó là thực hành khoa học đúng đắn. Vì rất dễ bỏ sót những chi tiết quan trọng, dữ liệu xử lý sự cố nhận từ một người xử lý sự cố khác nên được tự mình xác minh trước khi tiến hành. Đây là tình huống thường gặp khi những người xử lý sự cố ”đổi ca” và một kỹ thuật viên tiếp quản công việc từ một kỹ thuật viên khác ra về trước khi công việc xong. Trao đổi thông tin là quan trọng, nhưng đừng cho rằng kỹ thuật viên trước đã kiểm tra mọi thứ họ nói là đã kiểm tra, hoặc đã kiểm tra một cách hoàn hảo. Tôi đã nhiều lần bị cản trở trong nỗ lực xử lý sự cố vì không xác minh những gì người khác nói với tôi là họ đã kiểm tra.

**Bị thúc ép phải ”nhanh lên.”** Khi một hệ thống quan trọng bị hỏng, sẽ có áp lực từ những người khác phải sửa vấn đề càng nhanh càng tốt. Như dân kinh doanh vẫn nói, ”thời gian là tiền bạc.” Đã nhiều lần là người phải chịu áp lực này, tôi có thể hiểu nhu cầu cần nhanh chóng. Tuy nhiên, trong nhiều trường hợp có một ưu tiên cao hơn: sự thận trọng. Nếu hệ thống được nói đến tiềm ẩn nguy hiểm lớn đến tính mạng và thân thể, áp lực ”nhanh lên” có thể dẫn đến thương tích hoặc tử vong. Ít nhất thì việc sửa chữa vội vàng có thể gây thêm hư hỏng khi hệ thống được khởi động lại. Hầu hết các hỏng hóc có thể được khôi phục hoặc ít nhất là sửa tạm trong thời gian ngắn nếu được tiếp cận một cách thông minh. Những ”bản sửa” không đúng do vội vàng thường dẫn đến hư hỏng *không thể* khôi phục trong thời gian ngắn, nếu không muốn nói là không bao giờ. Nếu có khả năng gây hại lớn hơn, người xử lý sự cố cần lịch sự đối mặt với áp lực từ người khác, và giữ vững quan điểm của mình giữa sự hỗn loạn. Kỹ năng giao tiếp trong lĩnh vực này cũng quan trọng không kém khả năng kỹ thuật!

**Đổ lỗi (Finger-pointing).** Thật quá dễ để đổ lỗi một vấn đề cho người khác, vì sự thiếu hiểu biết, tự ái, lười biếng, hoặc một khía cạnh đáng tiếc nào khác của bản tính con người. Khi trách nhiệm bảo trì hệ thống được chia cho các phòng ban hoặc tổ đội, các nỗ lực xử lý sự cố thường bị cản trở bởi việc các nhóm đổ lỗi cho nhau. ”Đó là vấn đề cơ khí . . . đó là vấn đề điện . . . đó là vấn đề thiết bị đo . . .” ad infinitum, ad nauseum (cứ thế mãi đến phát chán), là chuyện quá phổ biến ở nơi làm việc. Tôi nhận thấy một thái độ tích cực dập tắt ngọn lửa đổ lỗi hiệu quả hơn bất cứ thứ gì khác.

Trong một công việc cụ thể, tôi được gọi đến để sửa một vấn đề trong một hệ thống thủy lực được cho là liên quan đến phần đo lường và điều khiển điện tử. Việc xử lý sự cố của tôi đã khoanh vùng nguồn gây sự cố là một van điều khiển bị lỗi, thuộc phạm vi của tổ thợ máy (cơ khí). Tôi biết người thợ máy trực ca là người hay gây gổ, nên tôi đoán sẽ có rắc rối nếu tôi chỉ đơn giản chuyển vấn đề sang bộ phận của anh ta. Thay vào đó, tôi lịch sự giải thích cho anh ta và người giám sát của anh ta bản chất của vấn đề cùng một bản tóm tắt ngắn về lập luận của tôi, rồi giúp anh ta thay chiếc van bị lỗi, dù đó không phải là trách nhiệm ”của tôi”. Kết quả là vấn đề được sửa rất nhanh, và tôi đã có được sự tôn trọng của người thợ máy.

## 8.8 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Alejandro Gamero Divasto** (Tháng 1 năm 2002): đóng góp các mẹo xử lý sự cố về các mối nguy tiềm ẩn khi hoán đổi hai linh kiện tương tự, tránh áp lực đặt lên người xử lý sự cố, những nguy hiểm của việc xử lý sự cố ”theo nhóm”, sự khôn ngoan của việc ghi lại lịch sử hệ thống, lỗi của người vận hành như một nguyên nhân gây hỏng hóc, và những nguy hiểm của việc đổ lỗi (finger-pointing).
