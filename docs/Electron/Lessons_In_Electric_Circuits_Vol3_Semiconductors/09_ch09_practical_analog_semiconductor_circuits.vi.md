# Chương 9: MẠCH SEMICONDUCTOR ANALOG THỰC TẾ (PRACTICAL ANALOG SEMICONDUCTOR CIRCUITS)

**\*\*\* CHƯA HOÀN THÀNH (INCOMPLETE) \*\*\***

## 9.1 Phóng tĩnh điện (ElectroStatic Discharge)

Tập I chương 1.1 bàn về tĩnh điện, và cách nó được tạo ra. Điều này có ý nghĩa lớn hơn nhiều so với điều người ta có thể nghĩ lúc đầu, vì việc kiểm soát tĩnh điện đóng vai trò lớn trong điện tử hiện đại và các nghề khác. Một sự kiện Phóng tĩnh điện (ElectroStatic Discharge) là khi một điện tích tĩnh được xả đi theo cách không kiểm soát, và từ đây sẽ được gọi là ESD.

ESD có nhiều dạng, nó có thể nhỏ như 50 volt điện được cân bằng cho tới hàng chục nghìn volt. Power thực tế cực kỳ nhỏ, nhỏ tới mức nhìn chung không gây nguy hiểm cho người nằm trên đường phóng của ESD. Thường phải vài nghìn volt thì một người mới nhận thấy ESD dưới dạng tia lửa và tiếng tách quen thuộc đi kèm. Vấn đề với ESD là ngay cả một lần phóng nhỏ hoàn toàn không ai nhận thấy cũng có thể làm hỏng semiconductor. Điện tích tĩnh hàng nghìn volt là phổ biến, tuy nhiên lý do nó không phải là mối đe doạ là không có dòng điện nào kéo dài đáng kể đi kèm. Các điện áp cực cao này cho phép không khí bị ion hoá và cho phép các vật liệu khác bị đánh thủng, đó chính là gốc rễ của hư hại.

ESD không phải là vấn đề mới. Ngành sản xuất thuốc súng đen và các ngành pháo hoa khác luôn nguy hiểm nếu một sự kiện ESD xảy ra không đúng lúc đúng chỗ. Trong thời kỳ đèn điện tử (AKA valve, còn gọi là van) ESD không phải là vấn đề đối với điện tử, nhưng với sự ra đời của semiconductor, và việc thu nhỏ ngày càng tăng, nó đã trở nên nghiêm trọng hơn nhiều.

Hư hại cho linh kiện có thể, và thường, xảy ra khi linh kiện nằm trên đường phóng ESD. Nhiều linh kiện, như diode power, rất bền và có thể chịu được lần phóng, nhưng nếu một linh kiện có hình dạng nhỏ hoặc mỏng trong cấu trúc vật lý thì điện áp có thể đánh thủng phần đó của semiconductor. Dòng điện trong các sự kiện này trở nên khá cao, nhưng chỉ trong khung thời gian nano giây tới micro giây. Một phần linh kiện bị hư hại vĩnh viễn do điều này, có thể gây ra hai kiểu hỏng. Hỏng hoàn toàn là kiểu dễ, khiến linh kiện mất chức năng hoàn toàn. Kiểu kia có thể nghiêm trọng hơn nhiều. Hư hại tiềm ẩn có thể cho phép linh kiện có vấn đề hoạt động hàng giờ, hàng ngày, hay thậm chí hàng tháng sau hư hại ban đầu trước khi hỏng hoàn toàn. Nhiều khi các linh kiện này được gọi là ”thương binh còn đi được” (walking wounded), vì chúng vẫn hoạt động nhưng đã hỏng. Hình 9.1 cho thấy một ví dụ về hư hại ESD tiềm ẩn (”thương binh còn đi được”). Nếu các linh kiện này rốt cuộc nằm trong vai trò hỗ trợ sự sống, như trong y tế hay quân sự, thì hậu quả có thể rất nghiêm trọng. Với hầu hết người chơi điện tử, đó là một sự phiền toái, nhưng có thể là một sự phiền toái tốn kém.

Ngay cả các linh kiện được coi là khá bền cũng có thể bị ESD làm hỏng. Transistor lưỡng cực, bộ khuếch đại bán dẫn sớm nhất, không miễn nhiễm, dù ít nhạy hơn. Một số linh kiện tốc độ cao mới hơn có thể bị hỏng chỉ với 3 volt. Có những linh kiện có thể không được coi là có nguy cơ, như một số resistor và tụ điện chuyên dụng được sản xuất bằng công nghệ MOS (Metal Oxide Semiconductor), mà vẫn có thể bị ESD làm hỏng.

### 9.1.1 Phòng ngừa hư hại do ESD

Trước khi có thể phòng ngừa ESD, điều quan trọng là hiểu nguyên nhân gây ra nó. Nhìn chung, vật liệu quanh bàn làm việc có thể được chia thành 3 nhóm. Đó là ESD Sinh tĩnh điện (Generative), ESD Trung tính (Neutral), và ESD Tiêu tán (Dissipative) (hay ESD Dẫn điện (Conductive)). Vật liệu ESD Sinh tĩnh điện (Generative) là các vật tích cực sinh tĩnh điện, như hầu hết các loại nhựa, lông mèo và quần áo polyester. Vật liệu ESD Trung tính (Neutral) nhìn chung có tính cách điện, nhưng không có xu hướng sinh hay giữ điện tích tĩnh tốt lắm. Ví dụ gồm gỗ, giấy và bông. Điều này không có nghĩa là chúng không thể sinh tĩnh điện hay gây nguy cơ ESD, nhưng nguy cơ được giảm phần nào nhờ các yếu tố khác. Ví dụ, gỗ và sản phẩm từ gỗ có xu hướng giữ ẩm, điều này có thể làm chúng hơi dẫn điện. Điều này đúng với nhiều vật liệu hữu cơ. Một mặt bàn đánh bóng cao sẽ không thuộc nhóm này, vì lớp bóng thường là nhựa, hoặc vecni, vốn là những chất cách điện hiệu quả cao. Vật liệu ESD Dẫn điện (Conductive) khá hiển nhiên, đó là các dụng cụ kim loại nằm quanh bàn. Tay cầm bằng nhựa có thể là vấn đề, nhưng kim loại sẽ xả điện tích tĩnh nhanh như khi nó được sinh ra nếu nó nằm trên một bề mặt nối đất. Có nhiều vật liệu khác, như một số loại nhựa, được thiết kế để dẫn điện. Chúng thuộc nhóm ESD Tiêu tán (Dissipative). Đất và bê tông cũng dẫn điện, và thuộc nhóm ESD Tiêu tán (Dissipative).

![](images/p424_1.png)

Hình 9.1:

Có nhiều hoạt động sinh tĩnh điện mà bạn cần biết như một phần của chế độ kiểm soát ESD. Hành động đơn giản là kéo băng dính khỏi hộp đựng có thể sinh điện áp cực cao. Lăn qua lăn lại trên ghế là một nguồn sinh tĩnh điện khác, gãi cũng vậy. Thực ra, bất kỳ hoạt động nào để 2 hay nhiều bề mặt cọ xát vào nhau gần như chắc chắn sẽ sinh ra một ít điện tích tĩnh. Điều này đã được nhắc tới ở đầu bộ sách này, nhưng các ví dụ thực tế có thể rất khó nhận ra. Đây là lý do cần một phương pháp xả liên tục điện áp này. Những thứ sinh ra lượng tĩnh điện lớn nên được tránh trong khi làm việc với linh kiện.

Nhựa thường gắn với việc sinh tĩnh điện. Điều này đã được khắc phục dưới dạng nhựa dẫn điện. Cách thông thường để làm nhựa dẫn điện là một chất phụ gia thay đổi đặc tính điện của nhựa từ chất cách điện thành chất dẫn điện, dù nó vẫn có thể có điện trở hàng triệu ohm trên mỗi inch vuông. Các loại nhựa đã được phát triển để có thể dùng làm chất dẫn điện trong các ứng dụng trọng lượng thấp, như trong ngành hàng không. Đây là các ứng dụng chuyên biệt, và nhìn chung không gắn với việc kiểm soát ESD.

Với việc bảo vệ chống ESD, không phải tất cả đều là tin xấu. Cơ thể người là một chất dẫn điện khá tốt. Độ ẩm không khí cao cũng sẽ cho phép điện tích tĩnh tiêu tán đi một cách vô hại, đồng thời làm vật liệu ESD Trung tính dẫn điện tốt hơn. Đây là lý do những ngày đông lạnh, khi độ ẩm trong nhà có thể khá thấp, có thể làm tăng số tia lửa trên tay nắm cửa. Vào mùa hè, hay những ngày mưa, bạn sẽ phải cố gắng khá nhiều mới sinh ra được một lượng tĩnh điện đáng kể. Vì lý do này, phòng sạch công nghiệp và sàn nhà máy chịu khó điều tiết cả nhiệt độ lẫn độ ẩm. Sàn bê tông cũng dẫn điện, nên có thể có sẵn một số thành phần trong nhà có thể giúp thiết lập các biện pháp bảo vệ.

Để thiết lập bảo vệ chống ESD, phải có một mức điện áp chuẩn mà mọi thứ lấy làm mốc. Một mức như vậy tồn tại dưới dạng đất. Có những lý do an toàn rất chính đáng khiến đất được dùng trong các ổ cắm quanh nhà. Theo một số cách, điều này liên quan tới tĩnh điện, nhưng không trực tiếp. Nó cho ta một nơi để đổ các electron thừa, hoặc lấy thêm nếu ta thiếu, để trung hoà mọi điện tích mà cơ thể và dụng cụ của ta có thể tích. Nếu mọi thứ trên bàn làm việc được nối trực tiếp hoặc gián tiếp xuống đất qua một chất dẫn điện, tĩnh điện sẽ tiêu tán rất lâu trước khi một sự kiện ESD có cơ hội xảy ra.

Có thể tạo một điểm nối đất tốt bằng vài cách khác nhau. Trong những ngôi nhà có hệ thống dây hiện đại đạt chuẩn quy phạm, có thể dùng chân đất trên ổ cắm AC, hoặc con vít giữ tấm che ổ cắm. Điều này là vì hệ thống dây trong nhà thực sự có một dây hoặc cọc cắm xuống đất ở đâu đó nơi power được lấy từ đường dây điện chính. Với những người có hệ thống dây trong nhà không thật chuẩn, có thể dùng một cọc đóng xuống đất ít nhất 3 feet hoặc một kết nối điện đơn giản tới đường ống nước kim loại (lựa chọn tệ nhất). Điều chính là thiết lập một đường điện xuống đất bên ngoài ngôi nhà.

Mười megohm được coi là chất dẫn điện trong lĩnh vực kiểm soát ESD. Tĩnh điện là điện áp không có dòng điện thực sự, và nếu một điện tích được xả đi vài giây sau khi sinh ra thì nó bị vô hiệu hoá. Vì lý do này, nhìn chung một resistor 1 tới 10 megohm được dùng để nối bất kỳ biện pháp bảo vệ ESD nào. Nó có lợi ích là làm chậm tốc độ phóng trong một sự kiện ESD, điều này tăng khả năng linh kiện sống sót không hư hại. Phóng càng nhanh, gai dòng điện đi qua linh kiện càng cao. Một lý do khác khiến điện trở như vậy được coi là đáng mong muốn là nếu người dùng vô tình bị chạm vào điện áp cao, như điện lưới gia dụng, thì không phải các biện pháp bảo vệ ESD sẽ giết họ.

Một ngành công nghiệp lớn đã phát triển quanh việc kiểm soát ESD trong ngành điện tử. Thứ chủ chốt của bất kỳ công việc lắp ráp điện tử nào là bàn làm việc có bề mặt dẫn tĩnh điện hoặc tiêu tán. Bề mặt này có thể mua thương mại, hoặc tự làm dưới dạng một tấm kim loại hay giấy bạc. Trong trường hợp bề mặt kim loại, có thể nên đặt một lớp giấy mỏng lên trên, dù điều đó không cần thiết nếu bạn không làm phép thử có cấp nguồn nào trên bề mặt. Phiên bản thương mại thường là một dạng nhựa dẫn điện nào đó có điện trở đủ cao để không gây vấn đề, đây là giải pháp tốt hơn. Nếu bạn tự làm bề mặt cho bàn làm việc, hãy nhớ thêm resistor 10 megohm xuống đất, nếu không bạn hoàn toàn không được bảo vệ.

Thứ lớn khác cần nối đất ESD là chính bạn. Con người là những máy sinh tĩnh điện biết đi. Tuy nhiên, vì cơ thể bạn dẫn điện, việc nối đất nó tương đối dễ, thường được thực hiện bằng vòng đeo tay. Các phiên bản thương mại đã có sẵn resistor tích hợp, và có dây đeo rộng để có bề mặt tiếp xúc tốt với da. Có thể mua các phiên bản dùng một lần với giá vài đô la. Dây đồng hồ kim loại cũng là một điểm nối bảo vệ ESD tốt. Chỉ cần thêm một dây (có resistor) tới điểm nối đất của bạn. Hầu hết các ngành công nghiệp coi trọng vấn đề này đủ để dùng các bộ giám sát thời gian thực sẽ phát cảnh báo nếu người vận hành không được nối đất đúng cách.

Một cách khác để tự nối đất là dây đeo gót chân. Một bộ phận nhựa dẫn điện được quấn quanh gót giày, với một dây nhựa dẫn điện đi lên và luồn dưới tất để tiếp xúc tốt với da. Nó chỉ hoạt động trên sàn có sáp dẫn điện hoặc bê tông. Phương pháp này sẽ giúp một người không sinh ra các điện tích lớn có thể áp đảo các biện pháp bảo vệ ESD khác, và tự nó không được coi là đủ. Bạn có thể có cùng tác dụng bằng cách đi chân trần trên sàn bê tông.

Một biện pháp bảo vệ ESD khác nữa là mặc áo choàng dẫn điện ESD. Giống như dây đeo gót chân, đây là biện pháp bảo vệ thứ cấp, không nhằm thay thế vòng đeo tay. Chúng nhằm ngắn mạch mọi điện tích mà quần áo của bạn có thể sinh ra.

Không khí chuyển động cũng có thể sinh ra điện tích tĩnh đáng kể. Khi bạn thổi bụi khỏi thiết bị điện tử, sẽ có tĩnh điện được sinh ra. Một giải pháp công nghiệp cho vấn đề này gồm hai mặt: Thứ nhất, súng thổi khí có một lượng nhỏ vật liệu phóng xạ được che chắn kỹ cấy bên trong để ion hoá không khí. Không khí bị ion hoá là chất dẫn điện, và sẽ xả điện tích tĩnh khá tốt. Thứ hai, dùng điện cao áp để ion hoá không khí thổi ra từ quạt, cách này có cùng tác dụng như súng thổi khí. Điều này sẽ giúp hiệu quả một trạm làm việc giảm mạnh khả năng sinh ESD.

![](images/p426_1.png)

Hình 9.2:

Một biện pháp bảo vệ ESD khác là đơn giản nhất: khoảng cách. Nhiều ngành công nghiệp có quy định rằng mọi vật liệu Trung tính và Sinh tĩnh điện phải cách bất kỳ công việc đang thực hiện nào ít nhất 12 inch hoặc hơn.

Người dùng cũng có thể giảm khả năng hư hại do ESD bằng cách đơn giản là không lấy linh kiện ra khỏi bao bì bảo vệ cho tới khi tới lúc cắm nó vào mạch. Điều này sẽ giảm khả năng tiếp xúc ESD, và dù mạch vẫn dễ bị tổn thương, linh kiện sẽ được bảo vệ phần nào nhờ các linh kiện còn lại, vì các linh kiện khác sẽ tạo các đường phóng khác cho ESD.

### 9.1.2 Bảo quản và vận chuyển linh kiện và bảng mạch nhạy ESD

Tuân theo các biện pháp bảo vệ ESD trên bàn làm việc sẽ chẳng ích gì nếu linh kiện bị hư hại trong khi bảo quản hay mang đi. Phương pháp phổ biến nhất là dùng một biến thể của lồng Faraday, túi ESD. Túi ESD bao quanh linh kiện bằng một lớp che chắn dẫn điện, và thường có một lớp cách điện không sinh tĩnh điện bên trong. Trong các lồng Faraday cố định, lớp che chắn này được nối đất, như trong trường hợp phòng chống RFI, nhưng với các hộp đựng di động thì điều này không thực tế. Đặt túi ESD trên một bề mặt nối đất sẽ đạt được cùng điều đó. Lồng Faraday hoạt động bằng cách dẫn điện tích đi vòng quanh vật bên trong và nối đất chúng ngay lập tức. Một chiếc xe hơi bị sét đánh là một ví dụ cực đoan về lồng Faraday.

Túi chống tĩnh điện là phương pháp phổ biến nhất, hơn hẳn các cách khác, để bảo quản linh kiện và bảng mạch. Chúng được làm bằng các lớp kim loại cực mỏng, mỏng tới mức gần như trong suốt. Một chiếc túi có lỗ thủng, dù nhỏ, hoặc không được gập miệng để bịt kín vật bên trong khỏi điện tích bên ngoài thì không có tác dụng.

Một phương pháp khác để bảo vệ linh kiện trong kho là hộp hoặc ống. Trong các trường hợp này, linh kiện được đặt vào các hộp dẫn điện, có nắp cùng vật liệu. Điều này thực chất tạo thành một lồng Faraday. Ống dùng cho IC và các linh kiện khác có nhiều chân, và chứa linh kiện trong một ống nhựa dẫn điện đúc khuôn giữ linh kiện an toàn cả về cơ học lẫn về điện.

### 9.1.3 Kết luận

ESD có thể là một sự kiện nhỏ không cảm nhận được, chỉ vài volt, hoặc một sự kiện lớn gây nguy hiểm thực sự cho người vận hành. Mọi biện pháp bảo vệ ESD đều có thể bị hoàn cảnh áp đảo, nhưng có thể tránh được điều này bằng nhận thức về nó là gì và cách phòng ngừa. Nhiều dự án đã được chế tạo hoàn toàn không có biện pháp bảo vệ ESD nào mà vẫn hoạt động tốt. Vì việc bảo vệ các dự án này chỉ là một phiền toái nhỏ, tốt hơn là nên bỏ công.

Ngành công nghiệp coi vấn đề này rất nghiêm túc, vừa là một vấn đề có thể đe doạ tính mạng vừa là một vấn đề chất lượng. Ai đó mua một thiết bị điện tử đắt tiền hay phần cứng công nghệ cao sẽ không vui nếu phải trả lại nó sau 6 tháng. Khi uy tín bị đặt lên bàn cân, làm điều đúng đắn sẽ dễ hơn.

![](images/p428_1.png)

Hình 9.3:

## 9.2 Mạch nguồn cấp (Power Supply)

### 9.2.1 Các loại nguồn cấp

Có ba loại nguồn cấp chính: *không ổn áp* (unregulated) (còn gọi là *thô* (brute force)), *ổn áp tuyến tính* (linear regulated), và *chuyển mạch* (switching). Loại mạch nguồn cấp thứ tư gọi là *ổn áp theo gợn* (ripple-regulated), là dạng lai giữa thiết kế ”thô” và ”chuyển mạch”, và xứng đáng có một tiểu mục riêng.

**Không ổn áp**

Nguồn cấp không ổn áp là loại sơ khai nhất, gồm một biến áp, bộ chỉnh lưu và bộ lọc thông thấp (low-pass). Các nguồn cấp này thường có nhiều điện áp gợn (tức là sự bất ổn định thay đổi nhanh (rapidly-varying)) và ”nhiễu” AC khác chồng lên power DC. Nếu điện áp vào thay đổi, điện áp ra sẽ thay đổi theo một lượng tỷ lệ. Ưu điểm của nguồn cấp không ổn áp là nó rẻ, đơn giản và hiệu quả.

Xem Mạch chỉnh lưu trong chương Diode để biết các cấu hình khác nhau của bộ chỉnh lưu dùng trong nguồn cấp không ổn áp. Lưu ý rằng các mạch đó không có lọc. Một bộ lọc thông thấp thường được thêm vào đầu ra của mạch chỉnh lưu để loại bỏ một phần gợn.

Nguồn cấp ổn áp tuyến tính đơn giản là một nguồn cấp ”thô” (không ổn áp) theo sau là một mạch transistor hoạt động ở chế độ ”tích cực”, hay ”tuyến tính”, do đó có tên bộ ổn áp *tuyến tính*. (Nhìn lại thì hiển nhiên, phải không?) Một bộ ổn áp tuyến tính điển hình được thiết kế để xuất một điện áp cố định với một dải điện áp vào rộng, và nó đơn giản làm rơi mọi điện áp vào dư thừa để cho phép điện áp ra tối đa tới tải. Sụt áp dư thừa này dẫn tới tiêu tán power đáng kể dưới dạng nhiệt. Nếu điện áp vào xuống quá thấp, mạch transistor sẽ mất khả năng ổn áp, nghĩa là nó sẽ không giữ được điện áp ổn định. Nó chỉ có thể làm rơi điện áp dư thừa, chứ không bù được sự thiếu hụt điện áp từ phần thô của mạch. Vì vậy, bạn phải giữ điện áp vào cao hơn đầu ra mong muốn ít nhất 1 tới 3 volt, tuỳ loại bộ ổn áp. Điều này có nghĩa là lượng power tương đương với *ít nhất* 1 tới 3 volt nhân với toàn bộ dòng điện tải sẽ bị mạch ổn áp tiêu tán, sinh ra nhiều nhiệt. Điều này làm cho nguồn cấp ổn áp tuyến tính khá kém hiệu quả. Ngoài ra, để loại bỏ toàn bộ lượng nhiệt đó, chúng phải dùng các tản nhiệt lớn, khiến chúng to, nặng và đắt.

**Chuyển mạch**

Nguồn cấp ổn áp chuyển mạch (”switcher”) là một nỗ lực nhằm đạt được ưu điểm của cả thiết kế thô lẫn thiết kế ổn áp tuyến tính (nhỏ, hiệu quả và rẻ, nhưng cũng có điện áp ra ”sạch”, ổn định). Nguồn cấp chuyển mạch hoạt động theo nguyên lý chỉnh lưu điện áp đường dây power AC đi vào thành DC, chuyển đổi lại (re-converting) nó thành AC sóng vuông (square-wave) tần số cao (high-frequency) qua các transistor hoạt động như công tắc bật/tắt, nâng hoặc hạ điện áp AC đó bằng một biến áp nhẹ, rồi chỉnh lưu đầu ra AC của biến áp thành DC và lọc để ra đầu ra cuối cùng. Việc ổn áp đạt được bằng cách thay đổi ”chu kỳ làm việc” của phép nghịch lưu DC sang AC (DC-to-AC) ở phía sơ cấp của biến áp. Ngoài trọng lượng nhẹ hơn nhờ lõi biến áp nhỏ hơn, switcher còn có một ưu điểm to lớn khác so với hai thiết kế trước: loại nguồn cấp này có thể được làm hoàn toàn độc lập với điện áp vào tới mức nó có thể hoạt động trên bất kỳ hệ thống điện nào trên thế giới; chúng được gọi là nguồn cấp ”đa năng” (universal).

Nhược điểm của switcher là chúng phức tạp hơn, và do cách hoạt động, chúng có xu hướng sinh ra nhiều ”nhiễu” AC tần số cao (high-frequency) trên đường dây power. Hầu hết switcher cũng có điện áp gợn đáng kể ở đầu ra. Với các loại rẻ hơn, nhiễu và gợn này có thể tệ như ở nguồn cấp không ổn áp; các switcher cấp thấp (low-end) như vậy không vô dụng, vì chúng vẫn cung cấp một điện áp ra trung bình ổn định, và có khả năng nhận đầu vào ”đa năng”.

Các switcher đắt tiền không có gợn (ripple-free) và có nhiễu thấp gần bằng một số loại tuyến tính; các switcher này có xu hướng đắt ngang nguồn cấp tuyến tính. Lý do dùng một switcher đắt tiền thay vì một nguồn tuyến tính tốt là nếu bạn cần tương thích với mọi hệ thống điện hoặc cần hiệu suất cao. Hiệu suất cao, trọng lượng nhẹ và kích thước nhỏ là những lý do khiến nguồn cấp chuyển mạch gần như được dùng phổ biến để cấp nguồn cho mạch máy tính số.

**Ổn áp theo gợn**

Nguồn cấp ổn áp theo gợn (ripple-regulated) là một phương án thay thế cho sơ đồ thiết kế ổn áp tuyến tính: một nguồn cấp ”thô” (biến áp, bộ chỉnh lưu, bộ lọc) tạo thành ”phần đầu” (front end) của mạch, nhưng một transistor hoạt động thuần tuý ở chế độ bật/tắt (bão hoà/ngắt) truyền power DC tới một tụ điện lớn khi cần để duy trì điện áp ra giữa một điểm đặt cao và một điểm đặt thấp. Như trong switcher, transistor trong bộ ổn áp theo gợn không bao giờ cho dòng điện qua khi ở chế độ ”tích cực”, hay ”tuyến tính”, trong bất kỳ khoảng thời gian đáng kể nào, nghĩa là rất ít năng lượng bị lãng phí dưới dạng nhiệt. Tuy nhiên, nhược điểm lớn nhất của sơ đồ ổn áp này là nhất thiết có một ít điện áp gợn ở đầu ra, vì điện áp DC thay đổi giữa hai điểm đặt điều khiển điện áp. Ngoài ra, điện áp gợn này thay đổi tần số tuỳ theo dòng điện tải, điều này khiến việc lọc cuối cùng power DC khó khăn hơn.

Các mạch ổn áp theo gợn có xu hướng đơn giản hơn khá nhiều so với mạch switcher, và chúng không cần chịu điện áp đường dây power cao như các transistor của switcher phải chịu, khiến chúng an toàn hơn khi làm việc.

### 9.2.2 Giới thiệu nguồn cấp

Mạch nguồn cấp là một nhóm mạch được thiết kế để chuyển đổi năng lượng điện cho một tải nào đó. Mọi nguồn cấp đều gồm ít nhất ba phần:

- Một nguồn power đầu vào, cấp power ở một điện áp hay một dải điện áp V1 nào đó
- Một tải, cần power được cấp ở một điện áp hay một dải điện áp V2 nào đó
- Mạch chuyển đổi, nhận điện áp V1 làm đầu vào và tạo ra điện áp V2 làm đầu ra

Một số thiết bị đủ đơn giản để có thể hoạt động đúng mà không cần sửa đổi gì điện áp và dòng điện do nguồn vào cung cấp. Ví dụ, bóng đèn bên trong một chiếc đèn pin giá rẻ (low-cost) được thiết kế để phát sáng khi nối tiếp với vài viên pin, nghĩa là toàn bộ mạch chuyển đổi chỉ là dây dẫn. Tương tự, bóng đèn sợi đốt gia dụng được thiết kế để hoạt động đúng khi nối với một nguồn AC, vận hành ở điện áp và tần số lưới được điều tiết tốt (well-regulated). Nhưng với đa số thiết bị điện tử, việc vận hành toàn bộ mạch ở các điện áp có sẵn phổ biến là không thực tế. Máy tính, điện thoại di động, dàn âm thanh xe hơi, cảm biến máy bay, đèn giao thông và máy tạo nhịp tim đều có các phần tử cần điện áp khác hẳn so với điện áp do bất kỳ nguồn power thông thường nào cung cấp. Các mạch nguồn cấp được thiết kế tốt (Well-designed) chuyển đổi gần như toàn bộ năng lượng do pin, pin mặt trời, đường dây AC và các nguồn power khác cung cấp thành các mức điện áp phù hợp cho hoạt động của các thiết bị điện tử phức tạp.

Đây là một số cân nhắc điển hình khi thiết kế mạch nguồn cấp:

**Hiệu suất** (Efficiency)

Hiệu suất được định nghĩa là power ra chia cho tổng power vào. Hiệu suất lý thuyết tối đa của một mạch là 100%, và điều này hợp lý: nơi duy nhất power ra có thể đến trong một nguồn cấp là nguồn power đầu vào. Năng lượng bị tiêu thụ trong quá trình chuyển đổi, và không được cấp ra dưới dạng power ra, được gọi là tổn hao power (power loss). Mọi mạch nguồn cấp đều có một ít tổn hao, dù tổn hao đó rất nhỏ. Tối đa hoá hiệu suất và tối thiểu hoá tổn hao có tầm quan trọng then chốt trong thiết kế nguồn cấp. Các thiết bị hiệu suất cao có thể dùng lâu hơn với một lần sạc pin, tốn ít tiền hơn khi vận hành từ đường dây AC của điện lưới, và sinh ít nhiệt hơn.

**Nhiệt**

Tổn hao power được tiêu tán khỏi mạch nguồn cấp dưới dạng nhiệt. Các linh kiện semiconductor rất nhỏ có thể chỉ tiêu tán được vài trăm milliwatt trước khi trở nên quá nóng và hỏng. Mặt khác, các nguồn cấp rất lớn có thể chuyển đổi nhiều kilowatt power, và thường xuyên có hàng chục watt bị tiêu tán chỉ trên vài linh kiện. Làm vấn đề phức tạp thêm, nhiều nguồn cấp được thiết kế để hoạt động trong môi trường nóng hoặc lạnh, nơi nhiệt độ có thể thay đổi hơn 100<sup>o</sup> C. Ở nhiệt độ nóng hơn, linh kiện phải được giảm định mức theo nhiệt để tránh quá nhiệt, điều này làm giảm đáng kể power ra tối đa có được. Ở nhiệt độ lạnh hơn, có thể sẽ có sai lệch đáng kể về giá trị linh kiện, và những thay đổi tải nhanh có thể dẫn tới hiệu ứng sốc nhiệt, khi việc nóng lên và nguội đi lặp lại gây ứng suất làm hỏng linh kiện. Trong hầu hết trường hợp, hiệu năng ở nhiệt độ lạnh có thể được bảo đảm bằng việc chọn linh kiện đúng; việc loại bỏ nhiệt thải và ngăn hư hại do quá nhiệt được quan tâm nhiều hơn hẳn.

Để ngăn linh kiện hỏng, các linh kiện tiêu tán cao thường được gắn vào tản nhiệt. Đôi khi tản nhiệt duy nhất cần thiết là một kết nối chắc chắn tới một mặt đồng trong bảng mạch in. Nhưng với bất cứ thứ gì trên vài watt, linh kiện cần được gắn vào một khối kim loại dẫn nhiệt riêng. Bằng cách gắn các cánh kim loại dài lên các khối này, diện tích bề mặt có thể được tăng để tăng truyền nhiệt đối lưu. Cũng có thể dùng quạt để tăng luồng khí. Một số thiết kế thậm chí dùng nước hoặc dầu chảy qua khối để loại bỏ nhiệt thải hiệu quả hơn.

Theo nguyên tắc chung, hầu hết semiconductor bắt đầu bị hư hại khi nhiệt độ bên trong mạch đạt 150<sup>o</sup>C, dù một số linh kiện được thiết kế để chịu nhiệt độ còn cao hơn. Các linh kiện khác như cuộn cảm và tụ điện có sẵn với dải nhiệt độ làm việc và dung sai rộng, với giá cao hơn cho nhiệt độ khắc nghiệt hơn và dung sai chặt hơn.

**Kích thước**

Trong một số thiết bị như điện thoại di động hay đồng hồ thông minh, có thể có hàng chục hay hàng trăm linh kiện được làm để vừa chỉ trong vài centimet vuông. Mạch nguồn cấp trong các loại thiết bị này phải nhỏ để chừa chỗ cho các linh kiện khác giàu tính năng (feature-rich). Trong các thiết bị khác như điện tử máy bay, yêu cầu power đủ lớn tới mức nhiều linh kiện phải được gắn vào tản nhiệt. Điều này có thể làm tăng đáng kể trọng lượng của toàn bộ thiết kế, làm giảm khả năng tiết kiệm nhiên liệu của máy bay. Kích thước liên quan trực tiếp tới lượng power được chuyển đổi, và hiệu suất chuyển đổi. Càng nhiều power được chuyển đổi, linh kiện càng phải lớn để phân tán sự tự nóng lên (self-heating) và để chịu các điện áp cao dùng cho các chuyển đổi power lớn hơn. Cải thiện hiệu suất có thể giúp giảm kích thước nguồn cấp, vì cần ít tản nhiệt hơn.

**Chi phí**

Không có gì ngạc nhiên, chi phí là một yếu tố then chốt. Nhìn chung, khi cả power lẫn hiệu suất đều tăng, chi phí của nguồn cấp cũng tăng. Sự tăng chi phí này đến từ sự kết hợp của các linh kiện đắt nhưng được tối ưu tốt (well-optimized), độ phức tạp tăng dẫn tới chu kỳ thiết kế và thử nghiệm dài hơn, và các chi phí liên quan tới việc tuân thủ quy định. Như trong bất kỳ thách thức kỹ thuật nào, thiết kế nguồn cấp là sự đánh đổi giữa hiệu năng chấp nhận được và chi phí. Vì mọi thiết bị điện tử đều cần một hoặc nhiều mạch nguồn cấp, việc tối ưu chi phí ráo riết là phổ biến. Trong sản xuất số lượng lớn (high-volume), tiết kiệm dù chỉ vài cent mỗi sản phẩm cũng có thể giảm chi phí sản xuất hàng nghìn đô la.

**Độ ổn định theo nguồn vào** (Line Regulation)

Độ ổn định theo nguồn vào (Line regulation) là thước đo mạch nguồn cấp đáp ứng tốt tới đâu với những thay đổi của điện áp nguồn vào. Nhiều nguồn power đầu vào đưa tới đầu vào nguồn cấp một dải điện áp rộng: điện áp pin có thể thay đổi 30% hoặc hơn trong một chu kỳ sạc, điện áp pin mặt trời thay đổi tỷ lệ với ánh nắng chiếu tới, và điện áp đường dây AC có thể (hiếm khi) lệch tới 20% theo chiều này hay chiều kia. Độ ổn định theo nguồn vào được định nghĩa là điện áp ra ở điện áp vào tối đa/tối thiểu, trừ đi điện áp ra ở điện áp vào danh định. Nó cũng có thể được cho dưới dạng phần trăm giá trị điện áp ra danh định. Một nguồn cấp lý tưởng có độ ổn định theo nguồn vào hoàn hảo, thay đổi ±0V hay ±0%. Không hiếm các nguồn cấp hiện đại đạt giá trị < ±5mV hay < ±0.1%.

**Độ ổn định theo tải** (Load Regulation)

Độ ổn định theo tải (Load regulation) là thước đo mạch nguồn cấp đáp ứng tốt tới đâu với những thay đổi của tải đầu ra. Khi power ra tăng, nhiệt do tổn hao power làm thay đổi các tham số tham chiếu mà mạch dùng để điều khiển đầu ra. Các nhà thiết kế nguồn cấp dùng các mạch tham chiếu được thiết kế cẩn thận để giảm thiểu tác động của biến đổi nhiệt độ, nhưng các tác động quan sát được vẫn tồn tại. Độ ổn định theo tải được định nghĩa là điện áp ra khi đầy tải, trừ đi điện áp ra khi không tải. Nó cũng có thể được cho dưới dạng phần trăm giá trị điện áp ra danh định. Một nguồn cấp lý tưởng có độ ổn định theo tải hoàn hảo, thay đổi 0V hay 0%. Các mạch nguồn cấp hiện đại có thể đạt giá trị tương tự độ ổn định theo nguồn vào.

**Triệt gợn** (Ripple Rejection)

Với nhiều mạch nguồn cấp có đầu vào là đường dây AC, tần số lưới bị ghép qua nguồn cấp tới đầu ra. Một số mạch nguồn cấp quy định mức triệt gợn, thường tính bằng dB, được định nghĩa là độ lớn của một tần số cụ thể ở đầu ra (thường là 100Hz hoặc 120Hz) so với độ lớn của chính tần số cụ thể đó ở đầu vào.

**Dòng điện tĩnh** (Quiescent Current)

Ngay cả khi không tải, vẫn cần một ít power để giữ nguồn cấp ở trạng thái ổn áp. Dòng điện phục vụ nội bộ dùng để cấp nguồn cho mạch điều khiển của nguồn cấp được gọi là dòng điện tĩnh. Giá trị này có dải rộng, từ hàng trăm milliamp xuống tới hàng trăm nanoamp.

**Trở kháng ra** (Output Impedance)

Một nguồn điện áp lý tưởng có trở kháng ra bằng không. Các bộ chuyển đổi thực tế có một trở kháng ra nhỏ, có xu hướng tăng ở tần số cao hơn. Để một nguồn cấp ổn áp hiệu quả trước các tải thay đổi trong vài millisecond hoặc nhanh hơn, trở kháng ra thấp là bắt buộc. Nếu không, những thay đổi đột ngột của dòng điện tải sẽ tạo ra những thay đổi nghiêm trọng ở điện áp ra. Gần như mọi bộ chuyển đổi đều dễ dàng đạt trở kháng ra nhỏ hơn một ohm; < 10mΩ ở DC không phải là hiếm.

**Nhiễu điện áp ra** (Output Voltage Noise)

Các electron chạy trong resistor và transistor chịu tác động của các sự kiện nhiệt động học, các biến động thống kê của mật độ dòng điện, và các hiện tượng phức tạp khác ở cấp độ hạt (particle-scale). Các xu hướng này biểu hiện trong mọi mạch, kể cả mạch nguồn cấp, dưới dạng nhiễu trên điện áp ra. Dù giá trị trung bình của đầu ra nguồn cấp là không đổi, nhiễu có thể làm đầu ra có những dao động vài millivolt ở thang thời gian micro giây hoặc dưới micro giây. Với các mạch analog power thấp hơn phụ thuộc vào điện áp nguồn được ổn định chặt chẽ, như các bộ chuyển đổi analog sang số (analog-to-digital) độ phân giải cao (high-resolution) hay các mạch dao động tần số cao (high-frequency), nhiễu nguồn cấp có thể làm tê liệt hiệu năng. Vì các nguồn nhiễu có xu hướng là hàm của tần số, nhiễu thường được liệt kê dưới dạng một giá trị tích phân trên một dải tần số (theo Volt RMS), hoặc được quy định dưới dạng đồ thị mật độ phổ nhiễu so sánh nhiễu (theo Volts/¡radic¿Hz *(ghi chú: đúng là Volts/√Hz)*) theo tần số. Nhiễu tích phân băng rộng (10Hz tới 100kHz) có thể được kiểm soát tới < 10µVrms, và nhiễu ở tần số cao có thể đạt tới < 10nV/¡radic¿Hz *(ghi chú: đúng là 10nV/√Hz)*.

Các thiết kế power cao hơn có xu hướng gây ra nhiễu cỡ hàng chục hay hàng trăm millivolt, tập trung ở các tần số cụ thể, như một hàm của cấu tạo của chúng. Dù có một số thiết kế có thể kiểm soát chặt chẽ ngay cả nhiễu của nguồn cấp power cao (high-power), chúng đắt tiền và vì vậy được dành cho các thiết bị thử nghiệm và đo lường chuyên dụng. Hầu như mọi nguồn cấp thực tế trên vài watt đều sinh ra nhiễu vài millivolt ở đầu ra, và với nhiều loại tải, điều này hoàn toàn không ảnh hưởng tới hiệu năng thiết bị. Việc dùng một nguồn cấp hiệu quả nhưng nhiễu cho các tải không nhạy, và làm đầu vào cho một nguồn cấp thứ hai ít nhiễu hơn, là điều phổ biến.

### 9.2.3 Nguồn cấp tuyến tính

Có hai loại nguồn cấp chính mà hành vi đầu ra có thể được xác định theo các phương trình tuyến tính: bộ ổn áp song song (shunt regulators), và bộ ổn áp nối tiếp (series regulators). Bộ ổn áp song song (vẽ trong Hình 9.4 được gọi như vậy vì chúng rẽ dòng điện tải không cần thiết đi để giữ đầu ra ở trạng thái ổn áp. Trong bộ ổn áp song song, cần dòng điện tĩnh cao, vì nhánh rẽ phải có khả năng chuyển hướng toàn bộ dòng điện tải khi không tải. Điều này có thể dẫn tới tiêu tán power cao, đặc biệt với dòng điện đầy tải khá lớn. Mặt tích cực là chúng tương đối đơn giản, thường được làm hoàn toàn từ các phần tử thụ động, và có thể được rút gọn thành linh kiện hai cực (two-terminal).

![](images/p433_1.png)

Hình 9.4: Bộ ổn áp song song

![](images/p433_2.png)

Ngược lại, bộ ổn áp nối tiếp điều tiết dòng điện vào bằng một phần tử truyền (pass element) để điều khiển dòng điện ra cấp tới tải, như vẽ trong Hình 9.5. Điều này có thể được tận dụng để giảm dòng điện tĩnh xuống gần như bằng không khi tải nhẹ hoặc không tải, dù luôn phải có một ít dòng điện qua phần tử nối tiếp để bảo đảm ổn định đúng điện áp ra. Tuy nhiên, bộ ổn áp nối tiếp phải điều khiển cả sụt áp trên lẫn dòng điện qua phần tử nối tiếp để ổn định điện áp ra, và không phần tử thụ động nào có thể được dùng để bảo đảm hành vi này. Vì cần một dạng mạch cảm nhận đầu ra nào đó, gần như luôn cần một giải pháp ba cực.

![](images/p433_3.png)

Để minh hoạ các thuật ngữ thông dụng trong thiết kế nguồn cấp, hãy xét đặc tả sau: Giả sử cần lấy một đầu ra tĩnh 15V từ một bộ chuyển đổi, và hạ nó xuống mức 5V. Điện áp vào có thể thay đổi tới ±3V, và dòng điện ra phải tối đa 500mA. Trong các ví dụ sau, vài topology cơ bản sẽ được khảo sát, và các điểm mạnh và điểm yếu tương đối của các cách tiếp cận khác nhau sẽ được so sánh.

![](images/p434_1.png)

Hình 9.5: Bộ ổn áp nối tiếp

**Nguồn cấp ví dụ: Mạch chia điện trở**

![](images/p434_2.png)

Hình 9.6: Nguồn cấp dùng mạch chia điện trở

Mạch chia điện trở khiêm tốn trong Hình 9.6 có lẽ là mạch nguồn cấp đơn giản nhất. Dù hành vi của nó hoàn toàn tuyến tính, khó nói liệu nguồn cấp như vậy nên được coi là bộ ổn áp song song hay nối tiếp, vì điện áp ra là hàm của cả phần tử song song lẫn phần tử nối tiếp. Với mục đích của ví dụ đầu tiên này, sự phân biệt đó không quan trọng. Các điểm không lý tưởng của mạch này, đặc biệt khi bị ràng buộc bởi đặc tả trên, khiến nó hữu ích để hình dung các thuật ngữ thông dụng dùng trong thiết kế nguồn cấp.

Các giá trị resistor phải nhỏ để đồng thời cho 500mA qua phần tử truyền mà không gây sụt áp quá lớn, và duy trì điện áp ra danh định 5V từ nguồn 15V. Các giá trị 15Ω và 7.5Ω lần lượt được chọn cho R1 và R2. Hành vi của mạch có thể được mô tả bằng một hệ phương trình, thứ nhất dùng định luật ohm ở đầu ra, thứ hai dùng phương trình mạch chia chuẩn khi xét R2 và tải mắc song song:

![](images/p435_1.png)

Bằng cách chọn giá trị cho Vin và một tham số khác, rồi giải các ẩn còn lại, có thể khảo sát hiệu năng của mạch này. Các điểm chính được tóm tắt dưới đây.

**Hiệu suất:** Để đạt dòng điện ra tối đa 500mA với điều kiện vào danh định (Vin = 15V), giải hệ phương trình cho:

![](images/p435_2.png)

Trong khi đó, power vào là điện áp vào nhân với dòng điện vào, và dòng điện vào được tìm như sau:

![](images/p435_3.png)

Vì vậy,

![](images/p436_1.png)

Khi đó hiệu suất của ta khi đầy tải là:

![](images/p436_2.png)

Cũng có thể chứng minh bằng giải tích rằng hiệu suất tối đa đạt được với điện trở tải 5Ω, chỉ cho hiệu suất 10.1%. Các giá trị này không ấn tượng. Thú vị là một phép tính nhanh sẽ cho thấy hiệu suất tối đa này là như nhau, bất kể điện áp vào. Điều này hợp lý, vì power ra tỷ lệ với power vào đối với cùng một mạch.

**Dòng điện tĩnh:** Khi không tải, mạch kéo:

![](images/p436_3.png)

Con số này lớn hơn đầu ra tối đa một khoảng, và rất lãng phí so với những gì có thể đạt được với các topology khác. Tệ hơn nữa, tổng dòng điện chỉ tăng khi tải tăng.

**Nhiệt:** Khi không tải, mạch tiêu tán power 10W, và khi đầy tải con số này tăng lên 12.5W. Trong điều kiện ngắn mạch, con số này tăng lên 15W, tất cả tiêu tán trên R1. Cả R1 và R2 sẽ cần là các resistor dây quấn lớn, hoặc cần làm mát chủ động, để nguồn cấp này hoạt động ở nhiệt độ môi trường. Hoạt động trên nhiệt độ môi trường còn khó hơn.

**Độ ổn định theo tải:** Khi đầy tải, điện áp ra giảm từ 5V xuống 2.5V. Từ phương trình độ ổn định theo tải, ta thấy nguồn cấp này có độ ổn định theo tải như sau:

![](images/p436_4.png)

Điều này thật kinh khủng. Mọi cải thiện về độ ổn định theo tải cũng gần như không khả thi; để tổ hợp song song của R2 và tải khác tải một lượng không đáng kể, ngay cả khi đầy tải, giá trị của R1 và R2 sẽ cần giảm thêm hơn một bậc độ lớn, điều này tất yếu sẽ làm tăng dòng điện tĩnh và giảm hiệu suất ở cùng mức độ. Thật vô lý khi cần tiêu tán hơn 100W power để duy trì một độ ổn định theo tải hợp lý từ một mạch chia điện trở. Lý tưởng thì việc đó thậm chí không nên tốn tới milliwatt.

**Độ ổn định theo nguồn vào:** Ở 18V khi không tải, điện áp ra là:

![](images/p436_5.png)

Trong khi đó, ở 12V, điện áp ra là:

![](images/p437_1.png)

Điều này tương ứng với độ ổn định theo nguồn vào ±1V, hay ±20%. Điều này khá tệ.

Nhân nói về biến đổi điện áp vào, hãy xét rằng giá trị dòng điện tĩnh và độ ổn định theo tải sẽ thay đổi với các điện áp vào khác nhau. Khi điện áp vào tăng, dòng điện tĩnh tăng, và lượng nhiệt sinh ra tăng. Đầu ra sẽ cấp 500mA cho tải 7Ω ở 3.5V. Ở ¡15V *(ghi chú: đúng là <15V, tức 12V)* điện áp ra giảm đáng kể, cấp 500mA cho tải 3Ω ở 1.5V. Vì điện áp ra tỷ lệ thuận với điện áp vào, đầu ra phụ thuộc vào một điện áp vào ổn định, điều không phải lúc nào cũng có được.

**Trở kháng ra:** Theo phân tích tín hiệu nhỏ, nguồn điện áp tại Vin bị ngắn mạch, và trở kháng ra rõ ràng là tổ hợp song song R1||R2, hay 5Ω. Vì trở kháng ra này cố định qua mọi thay đổi của điện áp vào và dòng điện ra, có thể hiểu tại sao điện áp ra thay đổi nhiều như vậy với mỗi thay đổi của điều kiện vào và tải.

**Nhiễu đầu ra:** Dù resistor này sẽ chịu ảnh hưởng của nhiễu nhiệt, nhiễu 1/f thông thường, và nhiễu dư do cấu tạo resistor, rốt cuộc nhiễu khó có thể là mối lo lớn nhất trong thiết kế này, và việc phân tích nhiễu thực sự sẽ được để dành cho các mạch xứng đáng hơn.

Hiệu năng của mạch này với vai trò nguồn cấp thật sự tồi tệ. Công bằng mà nói với mạch chia điện trở, cách dùng phổ biến nhất của mạch như vậy là chia điện áp cho các tải trở kháng cao (high-impedance), như chân vào của bộ khuếch đại và gate của transistor. Với các điều kiện tải trở kháng cao (high-impedance) này, mạch chia có thể được coi là rất gần lý tưởng, và vì vậy nó không thường được nghĩ tới như một mạch nguồn cấp. Tuy nhiên, khi điều kiện hoạt động bắt đầu thay đổi (như khi điện áp nguồn biến đổi hay thậm chí dòng điện tải tăng nhẹ), các đầu vào bộ khuếch đại và transistor trở kháng cao vẫn có thể bị làm cho hoạt động sai.

Trong ví dụ không thực tế này, hẳn đã rõ rằng mạch chia điện trở không phù hợp cho bất kỳ việc cấp power nghiêm túc nào, với độ ổn định theo nguồn vào và theo tải hoàn toàn không dùng được và hiệu suất tổng thể kinh khủng. Tuy nhiên, chỉ với một sửa đổi nhỏ, mạch này có thể được nâng cấp với độ ổn định theo nguồn vào và theo tải cải thiện vượt bậc. Điều này được khảo sát trong ví dụ sau.

**Nguồn cấp ví dụ:** Mạch chia Zener

Mạch ở Hình 9.7 là một mạch chia Zener (diode Zener được bàn trong chương 3). Bằng cách thay R2 trong mạch trước bằng một diode Zener phân cực ngược (reverse-biased), trở kháng Zener thay đổi khi trên một điểm gối dòng điện ngược nhất định có thể được tận dụng để bảo đảm điện áp ra ổn định trong các điều kiện nguồn vào và tải khác nhau. Nhớ rằng diode Zener chỉ có thể được chế tạo với một số điện áp ngược nhất định, giá trị ổn định gần 5V nhất được chọn, cho điện áp Zener 5.1V. Khi không tải, toàn bộ dòng điện có sẵn sẽ đi qua diode Zener. Bằng cách chọn dòng điện tải này hơi lớn hơn 500mA ở tải tối đa (chẳng hạn lớn hơn 10mA), có thể bảo đảm ổn áp ngay cả khi toàn bộ dòng điện đầy tải được cấp tới tải. R1 được chọn cho mọi điện áp trong dung sai của dải điện áp vào: trường hợp xấu nhất, ở 12V, đòi hỏi:

![](images/p437_2.png)

![](images/p438_1.png)

Hình 9.7: Nguồn cấp dùng mạch chia Zener

Chừng nào diode Zener còn có dòng điện qua nó, giờ có thể gắn một tải 10.2Ω, với bất kỳ điện áp nguồn vào nào trong dải quy định, và 500mA sẽ được cấp tới nó. Để chứng minh khẳng định này, hãy thử hành vi ở Vin = 12V và Vin = 18V:

![](images/p438_2.png)

Về lý thuyết, vì vậy thiết kế này lẽ ra có khả năng đáp ứng mọi yêu cầu. Xem xét kỹ hơn các tham số bị ảnh hưởng cho thấy vài điều cần lưu ý.

**Hiệu suất:** Hiệu suất của bộ ổn áp Zener khác nhau tuỳ điện áp vào và mức tải đầu ra. Hiệu suất tốt nhất với bất kỳ điện áp vào nào là khi đầy tải, và hiệu suất tốt nhất với bất kỳ tải nào là ở điện áp vào tối thiểu. Trong điều kiện này, ta thấy:

![](images/p438_3.png)

Con số này tốt hơn mạch chia điện trở, nhưng không nhiều, và chỉ ở một góc cực đoan của vùng hoạt động. Ở góc kia, kết quả kém ấn tượng hơn:

![](images/p438_4.png)

**Dòng điện tĩnh:** Khi không tải, toàn bộ dòng điện hoạt động của bộ ổn áp Zener phải đi qua diode Zener. Trường hợp tốt nhất, con số này luôn lớn hơn dòng điện ra tối đa; trường hợp xấu nhất, nó có thể lớn hơn nhiều. Ở 17V, bộ ổn áp này tiêu thụ gần gấp đôi dòng điện ra tối đa!

**Nhiệt:** Vì dòng điện tĩnh của bộ ổn áp Zener luôn lớn hơn dòng điện hoạt động tối đa, tiêu tán power trong trường hợp xấu nhất dẫn tới rất nhiều nhiệt tiêu tán cả trên R1 lẫn trên diode. Tuy nhiên, khi dòng điện tải tăng, diode Zener tiêu tán ngày càng ít power, vì dòng điện và do đó power phải được chuyển hướng từ diode sang tải đầu ra. Trong khi đó, tiêu tán power trên R1 gần như không đổi theo mức tải, nhưng được lợi từ điện áp vào thấp hơn. Nếu vì bất kỳ lý do gì dòng điện ra vượt quá dòng điện tĩnh (như khi ngắn mạch), tiêu tán power trên R1 tăng vượt trên điểm hoạt động xấu nhất thông thường, đòi hỏi một linh kiện lớn hơn hoặc làm mát tốt hơn để chịu được ứng suất này. Ngay cả trong điều kiện hoạt động bình thường, R1 vẫn tiêu tán đủ để cần một resistor dây quấn lớn và có lẽ một hình thức làm mát chủ động nào đó:

![](images/p439_1.png)

Tiện thể cũng nên lưu ý rằng trong trường hợp xấu nhất, diode Zener phải tiêu tán gần 5W; dù có những diode Zener làm được điều này, 5W là một giá trị lớn bất thường đối với diode Zener. Với yêu cầu dòng điện tải tối đa nhỏ hơn, có thể dùng các Zener power thấp với chi phí giảm đáng kể.

**Độ ổn định theo nguồn vào và theo tải:** Từ góc độ lý tưởng, điện áp Zener luôn là 5.1V, trong mọi điều kiện nguồn vào và tải. Tuy nhiên, trong thực tế, diode Zener có một số hiệu ứng liên quan tới nhiệt độ làm điện áp Zener thay đổi. Tệ hơn nữa, các hiệu ứng nhiệt độ không tác động cùng một chiều. Diode Zener điện áp thấp hoạt động chủ yếu theo hiệu ứng Zener, một quá trình electron xuyên hầm, có hệ số nhiệt độ âm (điện áp Zener giảm khi nhiệt tăng). Diode Zener điện áp cao hơn hoạt động chủ yếu theo hiệu ứng thác lũ, một dạng nhân dòng điện có hệ số nhiệt độ dương (điện áp Zener tăng khi nhiệt tăng). Ở khoảng 4V tới 6V, và tuỳ thuộc dòng điện Zener, các hệ số nhiệt độ của hai cơ chế này sẽ kết hợp và đôi khi có thể triệt tiêu nhau gần như hoàn toàn. Đáng tiếc là vẫn còn một ít tác động ở 5.1V; Ví dụ, chiếc 1N5338B định mức 5W có thể có chênh lệch gần 0.4V theo nhiệt độ, thường là tăng điện áp.

Một phép xấp xỉ cơ bản về hiệu ứng này có thể giải thích khó khăn. Với điện áp nguồn 15V, khi không tải, dòng điện và power của Zener được tìm như sau:

![](images/p439_2.png)

Giả sử thay đổi điện áp Zener lên tới 0.4V ở 5W đối với diode Zener đã cho, và thay đổi đó vừa tuyến tính vừa dương, điện áp Zener có thể tăng để đáp ứng với nhiệt độ tiếp giáp tăng tới mức:

![](images/p440_1.png)

Điều này thay đổi dòng điện và power của Zener thành:

![](images/p440_2.png)

Lặp lại phép tính cho thấy sự thay đổi điện áp Zener theo nhiệt độ này cuối cùng ổn định; dù vậy, đầu ra vẫn còn xa giá trị lý tưởng. Khi dòng điện tải tăng, dòng điện Zener giảm, đưa điện áp ra trở lại một giá trị thấp hơn. Độ ổn định theo nguồn vào và theo tải khó ước lượng chính xác, vì vị trí chính xác của điểm gối Zener, ảnh hưởng của biến đổi quy trình sản xuất lên hệ số nhiệt độ, và sự thay đổi của hệ số nhiệt độ theo dòng điện Zener không phải lúc nào cũng dự đoán được. Cả hai thường được xác minh bằng thực nghiệm hoặc bằng mô phỏng spice. Nói chung, với biên độ dao động ổn áp tối đa quy định khoảng 0.4V, và giả định điều này có thể dương hoặc âm đối với diode Zener 5.1V, độ ổn định kết hợp theo nguồn vào và theo tải có thể được phát biểu là:

![](images/p440_3.png)

**Trở kháng ra:** Với phân tích tín hiệu nhỏ, các nguồn điện áp bị ngắn mạch. Trở kháng nhìn vào đầu ra chỉ là R1||RZ. Nhưng RZ là một giá trị động, dựa trên điện áp Zener (Vout) và dòng điện Zener (Iz).

![](images/p440_4.png)

Ở giới hạn khi RL tiến tới vô cùng, Zout trở thành Vout x R1 / Vin, xấp xỉ 4.59Ω ở đầu vào 15V. Thú vị là từ phương trình này ta có thể khám phá rằng trở kháng ra tăng theo tải tăng, tới cực đại là R1 khi ngắn mạch hoàn toàn ở đầu ra. Đầu ra được ổn áp vì trở kháng ra liên tục thay đổi để khớp với mức tải.

**Nhiễu đầu ra:** Chủ đề nhiễu đầu ra của diode Zener rất phức tạp. Do các cơ chế hoạt động khác nhau của diode Zener, có các nguồn nhiễu khác nhau cho các điện áp và dòng điện Zener khác nhau. Ở đây sẽ có một số cố gắng đơn giản hoá các chủ đề này.

Diode Zener điện áp thấp hoạt động theo hiệu ứng Zener, trong đó các electron rời rạc xuyên hầm qua một hàng rào. Vì đây là một quá trình rời rạc, ngẫu nhiên, tập trung quanh một giá trị trung bình, nó tuân theo phân bố Poisson và tạo ra nhiễu bắn tương ứng. Mức nhiễu tỷ lệ với căn bậc hai của số sự kiện rời rạc. Vì vậy, khi dòng điện tăng, nhiễu bắn cũng tăng. Với một dòng điện Zener I<sub>Z</sub> và điện áp Zener V<sub>Z</sub> cho trước, và nhắc lại điện tích nguyên tố của electron q = 1.6 x 10-19 *(ghi chú: đúng là 1.6 x 10<sup>-19</sup>)* coulomb, nhiễu bắn là:

![](images/p441_1.png)

Khi không tải, hiệu ứng này gần như không đáng kể, vì nó tỷ lệ nghịch với I<sub>Z</sub>. Nhưng khi đầy tải, I<sub>Z</sub> giảm đáng kể. Nhiễu khi đầy tải với V<sub>in</sub> = 12V tệ hơn 7 lần so với nhiễu khi không tải. Ở 18V, vì chênh lệch I<sub>Z</sub> giữa không tải và đầy tải nhỏ hơn, hiệu ứng kém rõ rệt hơn nhiều.

Diode Zener điện áp cao hoạt động theo hiệu ứng thác lũ, trong đó một hạt tải va chạm với nhiều hạt tải khác và gây ra sự nhân thác lũ các chuyển động của hạt tải, dẫn tới nhiễu băng rộng (wide-bandwidth) có thể vượt nhiễu bắn đơn thuần nhiều bậc độ lớn. Thực ra, phương trình gần như giống hệt, nhưng phụ thuộc phần nào vào thời gian sống tái hợp của mỗi electron mới trong thác lũ. Không đi quá sâu vào vật lý, thường chỉ cần đưa một hệ số nhân lớn nào đó vào phương trình nhiễu bắn ban đầu. Trong khi một diode Zener điện áp thấp có thể có nhiễu băng rộng đo được cỡ hàng trăm nV, một diode Zener điện áp cao có thể có nhiễu băng rộng cỡ hàng trăm µvolt hay thậm chí vài millivolt.

Để giữ diode Zener ở mức nhiễu thấp nhất có thể, chỉ có hai yêu cầu: thứ nhất, dùng diode Zener điện áp thấp, để giảm thiểu nhiễu thác lũ; thứ hai, dùng dòng điện Zener lớn, ngay cả khi đầy tải. Dù tăng dòng điện làm tăng tiêu tán power, có khả năng dẫn tới nhiễu nhiệt lớn hơn, hãy nhớ rằng nhiễu nhiệt tỷ lệ với trở kháng Zener, và trở kháng Zener giảm nhanh hơn nhiệt độ tuyệt đối tăng. Trong thiết kế nguồn cấp, một lần nữa nhiễu Zener hiếm khi là vấn đề, vì có thể tạo các bộ ổn áp khác ít nhiễu hơn, hiệu suất cao hơn, và độ ổn định theo nguồn vào và theo tải tốt hơn.

Nhìn chung, bộ ổn áp song song được dùng trong các trường hợp tiêu tán power không đáng kể, và dòng điện tải nhỏ (hàng chục milliamp hoặc ít hơn). Các bộ ổn áp song song phức tạp hơn có thể tích hợp các sơ đồ bù giúp giảm thiểu tác động của biến đổi nguồn vào, tải và nhiệt độ. Cơ chế chính xác của các sơ đồ bù này nằm ngoài phạm vi thảo luận ở đây, nhưng có thể đạt được giá trị độ ổn định theo nguồn vào và theo tải ¡1% *(ghi chú: đúng là <1%)* với các sơ đồ ổn áp song song, trong một dải nhiệt độ và điện áp vào rất rộng.

## 9.3 Mạch khuếch đại – CHƯA VIẾT (PENDING)

Lưu ý, Q<sub>3</sub> và Q<sub>4</sub> trong Hình 9.8 là cặp bù, lần lượt là NPN và PNP. Mạch này hoạt động tốt cho các bộ khuếch đại âm thanh power vừa phải. Để biết giải thích về mạch này, xem “Cặp bù ghép trực tiếp” (Direct coupled complementary-pair),

(trang 255).

![](images/p442_1.png)

Hình 9.8: Bộ khuếch đại âm thanh 3 w đối xứng bù ghép trực tiếp. Theo Mullard. [2]

## 9.4 Mạch dao động – CHƯA HOÀN THÀNH (INCOMPLETE)

![](images/p442_2.png)

Hình 9.9: Mạch dao động dịch pha. R<sub>1</sub>C<sub>1</sub>, R<sub>2</sub>C<sub>2</sub>, và R<sub>3</sub>C<sub>3</sub> mỗi cặp tạo 60<sup>o</sup> dịch pha.

Mạch dao động dịch pha ở Hình 9.9 tạo ra đầu ra sóng sin trong dải tần số âm thanh. Hồi tiếp điện trở từ collector sẽ là hồi tiếp âm do lệch pha 180<sup>o</sup> (đảo pha từ base sang collector). Tuy nhiên, ba bộ dịch pha RC 60<sup>o</sup> ( R<sub>1</sub>C<sub>1</sub>, R<sub>2</sub>C<sub>2</sub>, và R<sub>3</sub>C<sub>3</sub>) tạo thêm 180<sup>o</sup> cho tổng cộng 360<sup>o</sup>. Hồi tiếp cùng pha (in-phase) này tạo thành hồi tiếp dương. Dao động xảy ra nếu độ lợi transistor vượt quá tổn hao của mạng hồi tiếp.

### 9.4.1 Bộ nhân tần dùng varactor

Varactor hay diode điện dung biến đổi, với đặc tính điện dung theo tần số phi tuyến, làm méo sóng sin f1 đặt vào trong Hình 9.10, tạo ra các hài, f3.

![](images/p443_1.png)

Hình 9.10: Diode varactor, có đặc tính điện dung theo điện áp phi tuyến, được dùng trong bộ nhân tần số.

Bộ lọc tần số cơ bản cho f1 đi qua, chặn các hài không cho quay về máy phát. Cuộn chặn cho DC đi qua, và chặn tần số vô tuyến (RF) không cho đi vào nguồn V<sub>bias</sub>. Bộ lọc hài cho hài mong muốn, chẳng hạn hài bậc 3, đi tới đầu ra, f3. Tụ điện ở đáy cuộn cảm có giá trị lớn, điện kháng thấp, để chặn DC nhưng nối đất cuộn cảm đối với RF. Diode varicap mắc song song với cuộn cảm tạo thành một mạng cộng hưởng song song. Nó được điều hưởng tới hài mong muốn. Lưu ý rằng điện áp phân cực ngược, V<sub>bias</sub>, là cố định.

Bộ nhân tần dùng varicap chủ yếu được dùng để tạo các tín hiệu vi ba không thể tạo trực tiếp bằng mạch dao động. Biểu diễn mạch tập trung trong Hình 9.10 thực tế là các đoạn stripline hoặc ống dẫn sóng. Bộ nhân tần varactor có thể tạo ra tần số lên tới hàng trăm gHz.

## 9.5 Vòng khoá pha (Phase-locked loops) – CHƯA VIẾT (PENDING)

## 9.6 Mạch vô tuyến – CHƯA HOÀN THÀNH (INCOMPLETE)

Hệ thống đất anten, mạch bể (tank circuit), mạch tách đỉnh và tai nghe là các thành phần chính của một *radio tinh thể* (crystal radio). Xem Hình 9.11 (a). Anten hấp thụ các tín hiệu vô tuyến được phát đi (b), các tín hiệu này chạy xuống đất qua các linh kiện khác. Tổ hợp C1 và L1 tạo thành một mạch cộng hưởng, được gọi là *mạch bể* (tank circuit). Mục đích của nó là chọn một trong nhiều tín hiệu vô tuyến có sẵn. Tụ biến đổi C1 cho phép *điều hưởng* tới các tín hiệu khác nhau. Diode cho các nửa chu kỳ dương của RF đi qua, loại bỏ các nửa chu kỳ âm (c). C2 được chọn kích thước để lọc các tần số vô tuyến khỏi đường bao RF (c), cho các tần số âm thanh (d) đi tới tai nghe. Lưu ý rằng radio tinh thể không cần nguồn cấp. Diode germanium, có sụt áp thuận thấp hơn, cho độ nhạy cao hơn diode silicon.

Dù tai nghe từ tính 2000Ω được vẽ ở trên, một tai nghe gốm, đôi khi được gọi là tai nghe tinh thể, nhạy hơn. Tai nghe gốm đáng dùng cho mọi tín hiệu vô tuyến trừ những tín hiệu mạnh nhất

![](images/p444_1.png)

Hình 9.11: (a) Radio tinh thể. (b) RF đã điều chế ở anten. (c) RF đã chỉnh lưu ở cathode diode, không có tụ lọc C2. (d) Âm thanh đã giải điều chế tới tai nghe.

Mạch ở Hình 9.12 tạo ra đầu ra mạnh hơn bộ tách sóng tinh thể. Vì transistor không được phân cực trong vùng tuyến tính (không có resistor phân cực base), nó chỉ dẫn trong các nửa chu kỳ dương của RF vào, tách ra phần điều chế âm thanh. Một ưu điểm của bộ tách sóng dùng transistor là có khuếch đại bên cạnh tách sóng. Mạch mạnh hơn này có thể dễ dàng điều khiển tai nghe từ tính 2000Ω. Lưu ý transistor là linh kiện PNP germanium. Điều này có lẽ nhạy hơn, do V<sub>BE</sub> thấp hơn là 0.2V, so với silicon. Tuy nhiên, một linh kiện silicon vẫn sẽ hoạt động. Hãy đảo cực tính pin cho các linh kiện silicon NPN.

![](images/p444_2.png)

Hình 9.12: TR One, radio một transistor. Không có resistor phân cực (No-bias-resistor) làm nó hoạt động như bộ tách sóng. Theo Stoner, Hình 4.4A. [8]

Tai nghe 2000Ω không còn là món hàng dễ tìm. Tuy nhiên, có thể thay bằng loại tai nghe nhét tai trở kháng thấp thường dùng với thiết bị âm thanh di động khi ghép với một biến áp âm tần phù hợp. Xem Tập 6 Thí nghiệm, Mạch AC, Bộ dò âm thanh nhạy để biết chi tiết.

Mạch ở Hình 9.13 thêm một bộ khuếch đại âm thanh vào bộ tách sóng tinh thể để có âm lượng tai nghe lớn hơn. Mạch gốc dùng một diode và một transistor germanium. [8] Có thể thay diode germanium bằng một diode schottky. Có thể dùng transistor silicon nếu resistor phân cực base (base-bias) được thay theo bảng.

Để biết thêm các mạch radio tinh thể, radio một transistor (one-transistor) đơn giản, và các radio ít transistor tiên tiến hơn, xem Wenzel [9]

![](images/p445_1.png)

Hình 9.13: Radio tinh thể với bộ khuếch đại âm thanh một transistor, phân cực base (base-bias). Theo Stoner, Hình 4.3A. [8]

Mạch ở Hình 9.15 là một radio AM mạch tích hợp chứa toàn bộ mạch tần số vô tuyến tích cực trong một IC duy nhất. Mọi tụ điện và cuộn cảm, cùng vài resistor, nằm bên ngoài IC. Tụ biến đổi 370 Pf điều hưởng tín hiệu RF mong muốn. Tụ biến đổi 320 pF điều hưởng mạch dao động nội cao hơn tín hiệu RF vào 455 KHz. Tần số tín hiệu RF và tần số dao động nội trộn với nhau tạo ra tổng và hiệu của hai tần số ở chân 15. Bộ lọc gốm 455 KHz bên ngoài giữa chân 15 và 12 chọn tần số hiệu 455 KHz. Phần lớn việc khuếch đại nằm ở bộ khuếch đại trung tần (IF) giữa chân 12 và 7. Một diode ở chân 7 khôi phục âm thanh từ IF. Một ít tín hiệu điều khiển độ lợi tự động (AGC) được khôi phục và lọc thành DC rồi đưa ngược vào chân 9.

Hình 9.16 cho thấy cách điều hưởng cơ học thông thường (a) cho bộ điều hưởng RF đầu vào và mạch dao động nội, so với điều hưởng bằng diode varactor (b). Các bản cực đan xen của tụ biến đổi đôi tạo thành một linh kiện cồng kềnh. Thay nó bằng các diode điều hưởng varicap là kinh tế hơn. Tăng điện áp phân cực ngược V<sub>tune</sub> làm giảm điện dung, điều này làm tăng tần số. V<sub>tune</sub> có thể được tạo bởi một chiết áp.

Hình 9.17 cho thấy một radio AM còn ít linh kiện hơn nữa. Các kỹ sư Sony đã đưa bộ lọc thông dải trung tần (IF) vào trong IC 8 chân (8-pin). Điều này loại bỏ các biến áp IF bên ngoài và bộ lọc gốm IF. Vẫn cần các linh kiện điều hưởng L-C cho đầu vào tần số vô tuyến (RF) và mạch dao động nội. Dù vậy, các tụ biến đổi có thể được thay bằng diode điều hưởng varicap.

Hình 9.18 cho thấy một radio FM ít linh kiện (low-parts-count) dựa trên mạch tích hợp TDA7021T của NXP Wireless. Các biến áp lọc IF bên ngoài cồng kềnh đã được thay bằng các bộ lọc R-C. Các resistor được tích hợp, còn các tụ điện ở bên ngoài. Mạch này đã được đơn giản hoá từ Hình 5 trong Datasheet của NXP. Xem Hình 5 hoặc 8 của datasheet để biết mạch cường độ tín hiệu đã bị lược bỏ. Mạch điều hưởng đơn giản lấy từ Mạch thử ở Hình 5. Hình 8 có bộ điều hưởng phức tạp hơn. Hình 8 trong datasheet cho thấy một radio FM stereo có bộ khuếch đại âm thanh để điều khiển loa. [7]

Cho một dự án lắp ráp, radio FM đơn giản hoá ở Hình 9.18 được khuyến nghị. Với cuộn cảm 56nH, hãy quấn 8 vòng dây trần #22 AWG hoặc dây điện từ trên một mũi khoan 0.125 inch hoặc lõi quấn khác. Rút lõi quấn ra và kéo giãn cuộn tới chiều dài 0.6 inch. Tụ điều hưởng có thể là một tụ tinh chỉnh (trimmer) nhỏ.

![](images/p446_1.png)

Hình 9.14: Regency TR1: Radio transistor sản xuất hàng loạt đầu tiên, 1954.

![](images/p447_1.png)

Hình 9.15: Radio IC, Theo Signetics [3]

![](images/p447_2.png)

Hình 9.16: So sánh radio IC giữa (a) điều hưởng cơ học và (b) điều hưởng điện tử bằng diode varicap.[3]

![](images/p448_1.png)

Hình 9.17: Radio IC gọn nhẹ loại bỏ các bộ lọc IF bên ngoài. Theo Sony [4]

![](images/p449_1.png)

Hình 9.18: Radio FM dùng IC, không vẽ mạch cường độ tín hiệu. Theo NXP Wireless Hình 5. [7]

Hình 9.19 là một ví dụ về bộ khuếch đại RF base chung (common-base) (CB). Đây là một minh hoạ tốt vì nó trông giống CB do không có mạng phân cực. Vì không có phân cực, đây là một bộ khuếch đại lớp C. Transistor dẫn ít hơn 180<sup>o</sup> của tín hiệu vào vì cần phân cực ít nhất 0.7 V để có 180<sup>o</sup> lớp B. Cấu hình base chung (common-base) có độ lợi power cao hơn ở tần số RF cao so với emitter chung (common-emitter). Đây là một bộ khuếch đại power (3/4 W) chứ không phải bộ khuếch đại tín hiệu nhỏ. Các mạng π đầu vào và đầu ra (π-networks) lần lượt phối hợp emitter và collector với các đầu nối đồng trục 50 Ω ở đầu vào và đầu ra. Mạng π (π-network) đầu ra cũng giúp lọc các hài do bộ khuếch đại lớp C tạo ra. Dù vậy, có lẽ cần nhiều tầng lọc hơn theo các tiêu chuẩn phát xạ bức xạ hiện đại.

![](images/p450_1.png)

Hình 9.19: Bộ khuếch đại power RF 750 mW base chung (common-base) lớp C. L1 = dây Cu #10 1/2 vòng, ID 5/8 in. cao 3/4 in. L2 = dây Cu mạ thiếc #14 1 1/2 vòng, ID 1/2 in. khoảng cách 1/3 in. Theo Texas Instruments [5]

Một ví dụ về bộ khuếch đại RF base chung (common-base) độ lợi cao được vẽ trong Hình 9.20. Mạch base chung (common-base) có thể được đẩy tới tần số cao hơn các cấu hình khác. Đây là cấu hình base chung vì các base của transistor được nối đất về AC qua các tụ 1000 pF. Các tụ điện là cần thiết (không như lớp C, Hình 9.19) để mạch chia áp 1KΩ-4KΩ phân cực base transistor cho hoạt động lớp A. Các resistor 500Ω là resistor phân cực emitter. Chúng ổn định dòng điện collector. Các resistor 850Ω là tải DC ở collector. Bộ khuếch đại ba tầng cho độ lợi tổng 38 dB ở 100 MHz với băng thông 9 MHz.

Bộ khuếch đại cascode có băng thông rộng như bộ khuếch đại base chung (common-base) và trở kháng vào khá cao như bố trí emitter chung. Việc phân cực cho bộ khuếch đại cascode này (Hình 9.21) được tính trong một bài toán ví dụ (trang 246).

Mạch này (Hình 9.21) được mô phỏng trong mục “Cascode” của chương BJT (trang 219). Hãy dùng transistor RF hoặc vi ba để có đáp ứng tần số cao tốt nhất.

Các diode PIN được bố trí thành một mạng suy giảm π (π-attenuator). Các diode mắc nối tiếp ngược chiều (anti-series) triệt tiêu một phần méo hài so với một diode nối tiếp duy nhất. Nguồn cố định 1.25 V phân cực thuận các diode song song, các diode này không chỉ dẫn dòng điện DC từ đất qua các resistor, mà còn dẫn RF xuống đất qua điện dung của diode. Điện áp điều khiển V<sub>control</sub>, khi tăng sẽ làm tăng dòng điện qua các diode song song. Điều này làm giảm điện trở và độ suy giảm, cho nhiều RF hơn đi từ đầu vào tới đầu ra. Độ suy giảm khoảng 3 dB ở V<sub>control</sub>= 5 V. Độ suy giảm là 40 dB ở V<sub>control</sub>= 1 V với đáp ứng tần số phẳng tới 2 gHz. Ở V<sub>control</sub>= 0.5 V, độ suy giảm là 80 dB ở 10 MHz. Tuy nhiên, đáp ứng tần số thay đổi quá nhiều để có thể dùng. [1]

![](images/p451_1.png)

Hình 9.20: Bộ khuếch đại độ lợi cao tín hiệu nhỏ (small-signal) base chung (common-base) lớp A. Theo Texas Instruments [6]

![](images/p451_2.png)

Hình 9.21: Bộ khuếch đại cascode độ lợi cao tín hiệu nhỏ (small-signal) lớp A.

![](images/p452_1.png)

Hình 9.22: Công tắc T/R dùng diode PIN ngắt máy thu khỏi anten trong lúc phát.

![](images/p452_2.png)

Hình 9.23: Công tắc anten dùng diode PIN cho máy thu định hướng.

![](images/p452_3.png)

Hình 9.24: Bộ suy giảm dùng diode PIN: Diode PIN hoạt động như các điện trở biến đổi theo điện áp. Theo Lin [1].

## 9.7 Mạch tính toán

Khi ai đó nhắc tới từ ”máy tính”, thứ thường hiện ra trong đầu là một thiết bị số. Mạch số biểu diễn các đại lượng số ở định dạng *nhị phân*: các mẫu 1 và 0 được biểu diễn bởi rất nhiều mạch transistor hoạt động ở trạng thái bão hoà hoặc ngắt. Tuy nhiên, mạch analog cũng có thể được dùng để biểu diễn các đại lượng số và thực hiện các phép tính toán học, bằng cách dùng các tín hiệu điện áp thay đổi thay vì các trạng thái bật/tắt rời rạc.

Đây là một ví dụ đơn giản về biểu diễn nhị phân (số) so với biểu diễn analog của số ”hai mươi lăm” (twenty-five):

![](images/p453_1.png)

Mạch số rất khác với mạch được xây dựng trên các nguyên lý analog. Mạch tính toán số có thể phức tạp khủng khiếp, và các phép tính thường phải được thực hiện theo từng ”bước” tuần tự để có câu trả lời cuối cùng, giống như con người thực hiện các phép tính số học theo từng bước bằng bút chì và giấy. Ngược lại, mạch tính toán analog khá đơn giản khi so sánh, và thực hiện phép tính theo kiểu liên tục, thời gian thực (real-time). Tuy nhiên, việc dùng mạch analog để biểu diễn số có một nhược điểm: thiếu chính xác. Mạch số vẽ ở trên đang biểu diễn chính xác số hai mươi lăm (twenty-five). Mạch analog vẽ ở trên có thể được hoặc không được hiệu chuẩn chính xác tới 25.000 volt, nhưng chịu ”trôi” và sai số.

Trong các ứng dụng mà độ chính xác không quan trọng, mạch tính toán analog rất thực tế và thanh lịch. Đây là vài mạch op-amp để thực hiện tính toán analog:

![](images/p454_1.png)

![](images/p455_1.png)

![](images/p456_1.png)

Mỗi mạch này có thể được dùng theo kiểu module để tạo ra một mạch có khả năng thực hiện nhiều phép tính. Ví dụ, giả sử ta cần trừ một phần nhất định của một biến khỏi một biến khác. Bằng cách kết hợp mạch chia cho hằng số (divide-by-constant) với mạch trừ, ta có thể có được chức năng cần thiết:

![](images/p457_1.png)

Các thiết bị gọi là *máy tính analog* từng phổ biến trong các trường đại học và xưởng kỹ thuật, nơi hàng chục mạch op-amp có thể được ”nối” với nhau bằng các dây nối tắt tháo rời được để mô hình hoá các biểu thức toán học, thường nhằm mô phỏng một quá trình vật lý nào đó mà các phương trình cơ sở đã biết. Máy tính số gần như đã khiến máy tính analog lỗi thời, nhưng mạch tính toán analog không thể bị mạch số đánh bại về sự thanh lịch thuần tuý và tính tiết kiệm linh kiện cần thiết.

Mạch tính toán analog vượt trội trong việc thực hiện các phép toán giải tích *tích phân* và *vi phân* theo thời gian, bằng cách dùng tụ điện trong vòng hồi tiếp op-amp. Tuy nhiên, để hiểu đầy đủ hoạt động và ứng dụng của các mạch này, trước hết ta phải nắm được ý nghĩa của các khái niệm giải tích cơ bản này. May thay, việc áp dụng mạch op-amp vào các bài toán thực tế (real-world) liên quan tới giải tích là một phương tiện tuyệt vời để dạy giải tích cơ bản. Theo lời John I. Smith, trích từ cuốn sách giáo khoa xuất sắc của ông, *Modern Operational Circuit Design*:

*”Xin gửi lời khích lệ tới một số độc giả: giải tích tích phân là một trong những ngành toán học mà mạch [khuếch đại] thuật toán khai thác và, trong quá trình đó, gần như phá bỏ nó như một rào cản đối với sự hiểu biết.”* (tr. 4)

Quan điểm của ông Smith về giá trị sư phạm của mạch analog như một công cụ học toán không phải là duy nhất. Hãy xét ý kiến của kỹ sư George Fox Lang, trong một bài báo ông viết cho số tháng 8 năm 2000 của tạp chí *Sound and Vibration*, có tựa đề ”Analog was not a Computer Trademark!” (Analog không phải là một Thương hiệu Máy tính!):

*”Tạo ra một thực thể vật lý thật (một mạch) chịu sự chi phối của một bộ phương trình cụ thể và tương tác với nó mang lại cái nhìn độc đáo về các biểu thức toán học đó. Không có cách nào tốt hơn để phát triển ”cảm nhận trực giác” về sự tương tác giữa vật lý và toán học hơn là trải nghiệm một sự tương tác như vậy. Máy tính analog là một công cụ giảng dạy liên ngành mạnh mẽ; sự lỗi thời của nó được nhiều nhà giáo dục trong nhiều lĩnh vực tiếc thương.”* (tr. 23)

Phép vi phân là phép toán đầu tiên mà sinh viên mới học giải tích thường được học. Nói đơn giản, phép vi phân là xác định tốc độ thay đổi (rate-of-change) tức thời của một biến trong quan hệ với một biến khác. Trong các mạch vi phân analog, biến độc lập là thời gian, nên các tốc độ thay đổi ta đang xét là tốc độ thay đổi của một tín hiệu điện tử (điện áp hoặc dòng điện) theo thời gian.

Giả sử ta đo vị trí của một chiếc xe hơi, đi theo một đường thẳng (không rẽ), tính từ điểm xuất phát. Hãy gọi phép đo này là *x*. Nếu chiếc xe di chuyển với tốc độ sao cho khoảng cách từ ”điểm xuất phát” tăng đều theo thời gian, vị trí của nó sẽ được vẽ trên đồ thị như một hàm *tuyến tính* (đường thẳng):

![](images/p458_1.png)

Nếu ta tính *đạo hàm* của vị trí chiếc xe theo thời gian (tức là xác định tốc độ thay đổi (rate-of-change) của vị trí chiếc xe theo thời gian), ta sẽ được một đại lượng biểu diễn vận tốc của chiếc xe. Hàm vi phân được biểu diễn bằng ký hiệu phân số *d/d*, nên khi vi phân vị trí (*x*) theo thời gian (*t*), ta ký hiệu kết quả (đạo hàm) là *dx/dt*:

![](images/p458_2.png)

Với một đồ thị tuyến tính của *x* theo thời gian, đạo hàm của vị trí (*dx/dt*), còn được biết đến phổ biến hơn là *vận tốc*, sẽ là một đường phẳng, giá trị không đổi. Đạo hàm của một hàm toán học có thể được hiểu bằng đồ thị là *độ dốc* của nó khi vẽ trên đồ thị, và ở đây ta có thể thấy đồ thị vị trí (*x*) có độ dốc không đổi, nghĩa là đạo hàm của nó (*dx/dt*) phải không đổi theo thời gian.

Giờ, giả sử quãng đường chiếc xe đi được tăng theo hàm mũ theo thời gian: tức là nó bắt đầu hành trình bằng những chuyển động chậm, nhưng đi thêm được quãng đường lớn hơn trong mỗi khoảng thời gian trôi qua. Khi đó ta sẽ thấy đạo hàm của vị trí (*dx/dt*), còn gọi là vận tốc (*v*), sẽ không cố định theo thời gian, mà sẽ tăng:

![](images/p459_1.png)

Độ cao của các điểm trên đồ thị vận tốc tương ứng với tốc độ thay đổi (rates-of-change), hay độ dốc, của các điểm ở thời điểm tương ứng trên đồ thị vị trí:

![](images/p459_2.png)

Điều này liên quan gì tới mạch điện tử analog? Vậy, nếu ta có một tín hiệu điện áp analog biểu diễn vị trí chiếc xe (hãy nghĩ tới một chiết áp khổng lồ có con trượt gắn vào chiếc xe, tạo ra một điện áp tỷ lệ với vị trí chiếc xe), ta có thể nối một mạch vi phân vào tín hiệu này và để mạch liên tục *tính* vận tốc của chiếc xe, hiển thị kết quả qua một voltmeter nối với đầu ra mạch vi phân:

![](images/p460_1.png)

Nhớ lại từ chương trước rằng mạch vi phân xuất một điện áp tỷ lệ với *tốc độ thay đổi theo thời gian* (rate-of-change over time) (*d/dt*) của điện áp vào. Vì vậy, nếu điện áp vào thay đổi theo thời gian với một *tốc độ* không đổi, điện áp ra sẽ ở một giá trị không đổi. Nếu chiếc xe di chuyển sao cho quãng đường đi được theo thời gian tăng với tốc độ đều, thì điều đó có nghĩa chiếc xe đang đi với vận tốc không đổi, và mạch vi phân sẽ xuất một điện áp không đổi tỷ lệ với vận tốc đó. Nếu quãng đường đi được của chiếc xe theo thời gian thay đổi không đều (non-steady), đầu ra của mạch vi phân cũng sẽ không đều (non-steady), nhưng luôn ở một mức biểu diễn tốc độ thay đổi (rate-of-change) theo thời gian của đầu vào.

Lưu ý rằng voltmeter ghi nhận vận tốc (ở đầu ra mạch vi phân) được nối với cực tính ”ngược” so với đầu ra op-amp. Điều này là vì mạch vi phân vẽ ở đây là mạch *đảo*: xuất điện áp âm khi tốc độ thay đổi (rate-of-change) của điện áp vào là dương. Nếu ta muốn voltmeter ghi nhận giá trị dương cho vận tốc, nó sẽ phải được nối với op-amp như vẽ. Dù việc nối một chiết áp khổng lồ vào một vật chuyển động như ô tô có thể không thực tế, khái niệm hẳn đã rõ: bằng cách thực hiện bằng điện tử hàm giải tích vi phân trên một tín hiệu biểu diễn vị trí, ta có được một tín hiệu biểu diễn vận tốc.

Sinh viên mới học giải tích học các kỹ thuật vi phân bằng ký hiệu. Tuy nhiên, điều này đòi hỏi phải biết phương trình mô tả đồ thị ban đầu. Ví dụ, sinh viên giải tích học cách lấy một hàm như *y = 3x* và tìm đạo hàm của nó theo *x* (*d/dx*), là *3*, đơn giản bằng cách biến đổi phương trình. Ta có thể xác minh độ chính xác của phép biến đổi này bằng cách so sánh đồ thị của hai hàm:

![](images/p461_1.png)

Các hàm phi tuyến như *y = 3x*<sup>2</sup> cũng có thể được vi phân bằng ký hiệu. Trong trường hợp này, đạo hàm của *y = 3x*<sup>2</sup> theo *x* là *6x*:

![](images/p461_2.png)

Tuy nhiên, trong thực tế, ta thường không thể mô tả hành vi của bất kỳ sự kiện vật lý nào bằng một phương trình đơn giản như *y = 3x*, nên phép vi phân bằng ký hiệu kiểu sinh viên giải tích học có thể không áp dụng được cho một phép đo vật lý. Nếu ai đó muốn xác định đạo hàm của vị trí chiếc xe giả định của ta (*dx/dt* = vận tốc) bằng ký hiệu, trước hết họ sẽ phải có được một phương trình mô tả vị trí chiếc xe theo thời gian, dựa trên các phép đo vị trí lấy từ một thí nghiệm thật – một nhiệm vụ gần như bất khả thi trừ khi chiếc xe được vận hành trong những điều kiện được kiểm soát cẩn thận dẫn tới một đồ thị vị trí rất đơn giản. Tuy nhiên, một mạch vi phân analog, nhờ khai thác hành vi của tụ điện đối với điện áp, dòng điện và thời gian *i = C(dv/dt)*, tự nhiên vi phân bất kỳ tín hiệu thật nào theo thời gian, và có thể xuất một tín hiệu tương ứng với vận tốc tức thời (*dx/dt*) tại bất kỳ thời điểm nào. Bằng cách ghi lại tín hiệu vị trí của chiếc xe cùng tín hiệu ra của mạch vi phân bằng một máy ghi biểu đồ hay thiết bị thu thập dữ liệu khác, cả hai đồ thị sẽ tự nhiên hiện ra để xem xét và phân tích.

Ta có thể đưa nguyên lý vi phân thêm một bước nữa bằng cách áp dụng nó cho tín hiệu vận tốc bằng một mạch vi phân khác. Nói cách khác, dùng nó để tính tốc độ thay đổi (rate-of-change) của vận tốc, mà ta biết là tốc độ thay đổi (rate-of-change) của vị trí. Ta sẽ có được đại lượng thực tế nào nếu làm điều này? Hãy nghĩ điều này theo đơn vị ta dùng để đo vị trí và vận tốc. Nếu ta đo vị trí chiếc xe từ điểm xuất phát theo dặm, thì có lẽ ta sẽ biểu thị vận tốc của nó theo đơn vị dặm *trên giờ* (*dx/dt*). Nếu ta vi phân vận tốc (đo bằng dặm trên giờ) theo thời gian, ta sẽ có đơn vị dặm trên giờ *trên giờ*. Các lớp vật lý nhập môn dạy sinh viên về hành vi của vật rơi, đo vị trí bằng *mét*, vận tốc bằng *mét trên giây*, và thay đổi vận tốc theo thời gian bằng *mét trên giây, trên giây*. Đại lượng cuối cùng này được gọi là *gia tốc*: tốc độ thay đổi của vận tốc theo thời gian:

![](images/p462_1.png)

Biểu thức *d*<sup>2</sup>*x/dt*<sup>2</sup> được gọi là *đạo hàm bậc hai* của vị trí (*x*) theo thời gian (*t*). Nếu ta nối một mạch vi phân thứ hai vào đầu ra của mạch thứ nhất, voltmeter cuối cùng sẽ ghi nhận gia tốc:

![](images/p463_1.png)

Suy ra vận tốc từ vị trí, và gia tốc từ vận tốc, ta thấy nguyên lý vi phân được minh hoạ rất rõ ràng. Đây không phải là những đại lượng vật lý duy nhất có quan hệ với nhau theo cách này, nhưng có lẽ chúng là phổ biến nhất. Một ví dụ khác về giải tích trong thực tế là quan hệ giữa lưu lượng chất lỏng (*q*) và thể tích chất lỏng (*v*) tích tụ trong một bình chứa theo thời gian:

![](images/p463_2.png)

Một thiết bị ”Bộ truyền mức” (Level Transmitter) gắn trên bồn chứa nước cung cấp một tín hiệu tỷ lệ thuận với mực nước trong bồn, mà – nếu bồn có diện tích mặt cắt ngang (cross-sectional) không đổi theo suốt chiều cao – tương đương trực tiếp với thể tích nước chứa. Nếu ta lấy tín hiệu thể tích này và vi phân nó theo thời gian (*dv/dt*), ta sẽ có được một tín hiệu tỷ lệ với *lưu lượng* nước qua đường ống dẫn nước vào bồn. Một mạch vi phân được nối sao cho nhận tín hiệu thể tích này sẽ tạo ra một tín hiệu ra tỷ lệ với lưu lượng, có thể thay thế cho một thiết bị đo lưu lượng (flow-measurement) (”Bộ truyền lưu lượng” (Flow Transmitter)) lắp trên đường ống.

Quay lại thí nghiệm chiếc xe, giả sử chiếc xe giả định của ta được trang bị một máy phát tốc (tachogenerator) trên một bánh xe, tạo ra một tín hiệu điện áp tỷ lệ thuận với vận tốc. Ta có thể vi phân tín hiệu để có gia tốc bằng một mạch, như thế này:

![](images/p464_1.png)

Về bản chất, máy phát tốc vi phân vị trí của chiếc xe theo thời gian, tạo ra một điện áp tỷ lệ với tốc độ thay đổi vị trí góc của bánh xe theo thời gian. Điều này cho ta một tín hiệu thô vốn đã biểu diễn vận tốc, chỉ cần một bước vi phân để có tín hiệu gia tốc. Dĩ nhiên, một máy phát tốc đo vận tốc là một ví dụ thực tế hơn nhiều về thiết bị đo trên ô tô so với một chiết áp khổng lồ đo vị trí vật lý của nó, nhưng cái ta được về tính thực tế thì ta mất về phép đo vị trí. Dù vi phân bao nhiêu lần, ta không bao giờ suy ra được vị trí chiếc xe từ tín hiệu vận tốc. Nếu quá trình vi phân đưa ta từ vị trí tới vận tốc tới gia tốc, thì bằng cách nào đó ta cần thực hiện quá trình ”ngược” của vi phân để đi từ vận tốc tới vị trí. Một quá trình toán học như vậy có tồn tại, và nó được gọi là *phép tích phân* (integration). Mạch ”tích phân” có thể được dùng để thực hiện chức năng tích phân theo thời gian này:

![](images/p465_1.png)

Nhớ lại từ chương trước rằng mạch tích phân xuất một điện áp có tốc độ thay đổi (rate-of-change) theo thời gian tỷ lệ với độ lớn điện áp vào. Vì vậy, với một điện áp vào không đổi, điện áp ra sẽ *thay đổi* với một *tốc độ* không đổi. Nếu chiếc xe đi với vận tốc không đổi (điện áp vào không đổi từ máy phát tốc tới mạch tích phân), thì quãng đường nó đi được sẽ tăng đều theo thời gian, và mạch tích phân sẽ xuất một điện áp thay đổi đều tỷ lệ với quãng đường đó. Nếu vận tốc chiếc xe không cố định, thì tốc độ thay đổi (rate-of-change) theo thời gian của đầu ra mạch tích phân cũng không cố định, nhưng điện áp ra *sẽ* biểu diễn trung thành quãng đường chiếc xe đã đi được tại bất kỳ thời điểm nào.

Ký hiệu tích phân trông giống một chữ ”S” viết tay (cursive) rất hẹp (∫). Phương trình dùng ký hiệu này (∫ *v dt = x*) cho ta biết ta đang tích phân vận tốc (*v*) theo thời gian (*dt*), và thu được vị trí (*x*) làm kết quả.

Vậy, ta có thể biểu diễn ba đại lượng chuyển động của chiếc xe (vị trí, vận tốc và gia tốc) theo vận tốc (*v*) cũng dễ dàng như theo vị trí (*x*):

![](images/p466_1.png)

Nếu ta có một gia tốc kế gắn vào chiếc xe, tạo ra một tín hiệu tỷ lệ với mức tăng tốc hoặc giảm tốc, ta có thể (về giả thuyết) có được tín hiệu vận tốc bằng một bước tích phân, và tín hiệu vị trí bằng bước tích phân thứ hai:

![](images/p467_1.png)

Vì vậy, cả ba đại lượng chuyển động của chiếc xe (vị trí, vận tốc và gia tốc) đều có thể được biểu diễn theo gia tốc:

![](images/p467_2.png)

Như bạn có thể đã đoán, quá trình tích phân cũng có thể được minh hoạ trong, và áp dụng cho, các hệ vật lý khác. Lấy ví dụ bồn chứa nước và lưu lượng đã trình bày trước đó. Nếu lưu lượng là *đạo hàm* của thể tích bồn theo thời gian (*q = dv/dt*), thì ta cũng có thể nói thể tích là *tích phân* của lưu lượng theo thời gian:

![](images/p468_1.png)

Nếu ta dùng một thiết bị ”Bộ truyền lưu lượng” (Flow Transmitter) để đo lưu lượng nước, thì bằng tích phân theo thời gian (time-integration) ta có thể tính thể tích nước tích tụ trong bồn theo thời gian. Dù về lý thuyết có thể dùng một mạch tích phân op-amp dùng tụ để suy ra tín hiệu thể tích từ tín hiệu lưu lượng, các thiết bị ”tích phân” cơ khí và điện tử số phù hợp hơn cho việc tích phân trong khoảng thời gian dài, và được dùng thường xuyên trong ngành xử lý và phân phối nước.

Cũng như có các kỹ thuật vi phân bằng ký hiệu, cũng có các kỹ thuật tích phân bằng ký hiệu, dù chúng có xu hướng phức tạp và đa dạng hơn. Tuy nhiên, áp dụng tích phân bằng ký hiệu cho một bài toán thực tế (real-world) như gia tốc của chiếc xe vẫn phụ thuộc vào việc có sẵn một phương trình mô tả chính xác tín hiệu đo được – thường là một thứ khó hoặc không thể suy ra từ dữ liệu đo. Tuy nhiên, các mạch tích phân điện tử thực hiện chức năng toán học này liên tục, theo thời gian thực, và với *bất kỳ* dạng tín hiệu vào nào, nhờ đó là một công cụ mạnh mẽ cho các nhà khoa học và kỹ sư.

Nói vậy, vẫn có những điều cần lưu ý khi dùng các kỹ thuật giải tích để suy ra một loại phép đo từ một loại khác. Phép vi phân có xu hướng không mong muốn là khuếch đại ”nhiễu” có trong biến đo, vì nhiễu thường xuất hiện ở các tần số cao hơn nhiều so với biến đo, và các tần số cao về bản chất có tốc độ thay đổi (rates-of-change) theo thời gian cao.

Để minh hoạ vấn đề này, giả sử ta đang suy ra phép đo gia tốc của chiếc xe từ tín hiệu vận tốc lấy từ một máy phát tốc có chổi than hoặc các thanh cổ góp bị mòn. Các điểm tiếp xúc kém giữa chổi than và cổ góp sẽ tạo ra các ”sụt” thoáng qua ở điện áp ra của máy phát tốc, và mạch vi phân nối với nó sẽ hiểu các sụt này là những thay đổi vận tốc rất nhanh. Với một chiếc xe chạy ở tốc độ không đổi – không tăng tốc cũng không giảm tốc – tín hiệu gia tốc lẽ ra phải là 0 volt, nhưng ”nhiễu” trong tín hiệu vận tốc do máy phát tốc bị lỗi gây ra sẽ làm tín hiệu đã vi phân (gia tốc) chứa các ”gai”, chỉ báo sai các khoảng thời gian ngắn có gia tốc và giảm tốc cao:

![](images/p469_1.png)

Điện áp nhiễu có trong một tín hiệu cần vi phân không cần có biên độ đáng kể mới gây rắc rối: tất cả những gì cần là dạng nhiễu có thời gian tăng hoặc giảm nhanh. Nói cách khác, bất kỳ nhiễu điện nào có thành phần *dv/dt* cao đều sẽ gây vấn đề khi được vi phân, ngay cả khi nó có biên độ thấp.

Cần lưu ý rằng vấn đề này không phải là một tạo tác (artifact) (một sai số đặc thù của thiết bị đo/tính toán) của mạch analog; thay vào đó, nó vốn có trong quá trình vi phân. Dù ta thực hiện phép vi phân bằng cách nào, ”nhiễu” trong tín hiệu vận tốc chắc chắn sẽ làm hỏng tín hiệu ra. Dĩ nhiên, nếu ta vi phân một tín hiệu hai lần, như ta đã làm để có cả vận tốc lẫn gia tốc từ tín hiệu vị trí, tín hiệu nhiễu đã khuếch đại do mạch vi phân thứ nhất xuất ra sẽ được mạch vi phân tiếp theo khuếch đại lần nữa, nhờ đó làm vấn đề trầm trọng thêm:

![](images/p470_1.png)

Phép tích phân không gặp vấn đề này, vì mạch tích phân hoạt động như bộ lọc thông thấp (low-pass), làm suy giảm các tín hiệu vào tần số cao (high-frequency). Thực chất, tất cả các đỉnh cao và thấp do nhiễu trên tín hiệu được lấy trung bình với nhau theo thời gian, cho kết quả ròng giảm đi. Vậy thì người ta có thể cho rằng ta có thể tránh mọi rắc rối bằng cách đo gia tốc trực tiếp và tích phân tín hiệu đó để có vận tốc; thực chất là tính theo chiều ”ngược” so với cách vẽ trước đó:

![](images/p471_1.png)

Đáng tiếc là theo phương pháp này có thể dẫn ta tới những khó khăn khác, một trong số đó là một tạo tác (artifact) phổ biến của mạch tích phân analog gọi là *trôi* (drift). Mọi op-amp (op-amps) đều có một lượng dòng điện phân cực đầu vào nào đó, và dòng điện này sẽ có xu hướng làm điện tích tích tụ trên tụ điện, ngoài lượng điện tích tích tụ do tín hiệu điện áp vào. Nói cách khác, mọi mạch tích phân analog đều có xu hướng để điện áp ra ”trôi” hay ”bò” ngay cả khi hoàn toàn không có điện áp vào, kết quả là tích luỹ sai số theo thời gian. Ngoài ra, các tụ điện không hoàn hảo sẽ có xu hướng mất điện tích tích trữ theo thời gian do điện trở bên trong, dẫn tới ”trôi” về điện áp ra bằng không. Các vấn đề này *là* tạo tác (artifacts) của mạch analog, và có thể được loại bỏ bằng cách dùng tính toán số.

Không kể các tạo tác (artifacts) của mạch, các sai số có thể phát sinh từ việc tích phân một phép đo (như gia tốc) để có phép đo khác (như vận tốc) đơn giản do cách phép tích phân hoạt động. Nếu điểm hiệu chuẩn ”không” của cảm biến tín hiệu thô không hoàn hảo, nó sẽ xuất một tín hiệu dương hoặc âm nhỏ ngay cả trong những điều kiện mà lẽ ra nó không xuất gì. Hãy xét một chiếc xe có gia tốc kế hiệu chuẩn không hoàn hảo, hoặc gia tốc kế bị trọng lực tác động khiến phát hiện một gia tốc nhỏ không liên quan tới chuyển động của xe. Ngay cả với một máy tính tích phân hoàn hảo, sai số cảm biến này sẽ làm mạch tích phân tích luỹ sai số, dẫn tới tín hiệu ra chỉ báo vận tốc thay đổi khi chiếc xe không tăng tốc cũng không giảm tốc.

![](images/p472_1.png)

Như với phép vi phân, sai số này cũng sẽ tự cộng dồn nếu tín hiệu đã tích phân được đưa tiếp sang một mạch tích phân khác, vì đầu ra ”trôi” của mạch tích phân thứ nhất sẽ rất sớm tạo ra một tín hiệu dương hoặc âm đáng kể để mạch tích phân tiếp theo tích phân. Vì vậy, cần cẩn thận khi tích phân tín hiệu cảm biến: nếu việc chỉnh ”không” của cảm biến không *hoàn hảo*, kết quả tích phân sẽ trôi, ngay cả khi bản thân mạch tích phân hoàn hảo.

Cho tới giờ, các sai số tích phân được bàn tới đều có bản chất nhân tạo: bắt nguồn từ các khiếm khuyết trong mạch và cảm biến. Cũng có một nguồn sai số vốn có trong chính quá trình tích phân, đó là vấn đề *hằng số chưa biết*. Sinh viên mới học giải tích học rằng bất cứ khi nào một hàm được tích phân, có một hằng số chưa biết (thường được biểu diễn bằng biến *C*) được cộng vào kết quả. Sự bất định này dễ hiểu nhất khi so sánh đạo hàm của vài hàm chỉ khác nhau ở việc cộng thêm một giá trị hằng số:

![](images/p473_1.png)

Hãy để ý mỗi đường parabol (*y = 3x*<sup>2</sup> *+ C*) có hình dạng giống hệt nhau, chỉ khác nhau ở độ lệch theo chiều dọc. Tuy nhiên, tất cả đều có cùng hàm đạo hàm: *y’ = (d/dx)( 3x*<sup>2</sup> *+ C) = 6x*, vì tất cả đều có *tốc độ thay đổi* (độ dốc) giống hệt nhau tại các điểm tương ứng dọc trục *x*. Dù điều này có vẻ khá tự nhiên và dễ đoán từ góc độ vi phân (các phương trình khác nhau có chung một đạo hàm), nó thường khiến sinh viên mới học thấy lạ từ góc độ tích phân, vì có nhiều đáp án đúng cho tích phân của một hàm. Đi từ một phương trình tới đạo hàm của nó, chỉ có một đáp án, nhưng đi từ đạo hàm đó ngược về phương trình ban đầu lại dẫn ta tới cả một dải nghiệm đúng. Để ghi nhận sự bất định này, hàm tích phân dạng ký hiệu được gọi là *tích phân bất định*.

Khi một mạch tích phân thực hiện tích phân tín hiệu trực tiếp theo thời gian, đầu ra là tổng của tín hiệu vào đã tích phân theo thời gian *và* một giá trị ban đầu có độ lớn tuỳ ý, biểu diễn đầu ra có sẵn (pre-existing) của mạch tích phân tại thời điểm bắt đầu tích phân. Ví dụ, nếu tôi tích phân vận tốc của một chiếc xe chạy theo đường thẳng ra xa một thành phố, tính rằng vận tốc không đổi 50 dặm một giờ trong thời gian 2 giờ sẽ cho quãng đường (∫ *v dt*) 100 dặm, điều đó không nhất thiết có nghĩa là chiếc xe sẽ cách thành phố 100 dặm sau 2 giờ. Tất cả những gì nó cho ta biết là chiếc xe sẽ ở xa thành phố *thêm* 100 dặm sau 2 giờ lái. Khoảng cách thực tế từ thành phố sau 2 giờ lái phụ thuộc vào chiếc xe cách thành phố bao xa khi bắt đầu tích phân. Nếu ta không biết giá trị ban đầu này của khoảng cách, ta không thể xác định khoảng cách chính xác của chiếc xe tới thành phố sau 2 giờ lái.

Vấn đề tương tự xuất hiện khi ta tích phân gia tốc theo thời gian để có vận tốc:

![](images/p474_1.png)

Trong hệ tích phân này, vận tốc tính được của chiếc xe chỉ hợp lệ nếu mạch tích phân được *khởi tạo* về giá trị đầu ra bằng không khi chiếc xe đứng yên (*v* = 0). Nếu không, mạch tích phân rất có thể đang xuất một tín hiệu vận tốc khác không (non-zero) (*v*<sub>0</sub>) khi chiếc xe đứng yên, vì gia tốc kế không thể phân biệt giữa trạng thái đứng yên (0 dặm một giờ) và trạng thái vận tốc không đổi (chẳng hạn 60 dặm một giờ, không thay đổi). Sự bất định này ở đầu ra mạch tích phân vốn có trong quá trình tích phân, chứ không phải là tạo tác (artifact) của mạch hay của cảm biến.

Tóm lại, nếu muốn độ chính xác tối đa cho bất kỳ phép đo vật lý nào, tốt nhất là đo trực tiếp biến đó thay vì tính nó từ các phép đo khác. Điều này không có nghĩa là tính toán vô dụng. Hoàn toàn ngược lại, thường nó là cách thực tế duy nhất để có được phép đo mong muốn. Tuy nhiên, phải hiểu và tôn trọng giới hạn của việc tính toán để có được các phép đo chính xác.

## 9.8 Mạch đo lường – CHƯA HOÀN THÀNH (INCOMPLETE)

Hình 9.25 cho thấy một bộ khuếch đại photodiode để đo mức ánh sáng thấp. Độ nhạy và băng thông tốt nhất đạt được với *bộ khuếch đại xuyên trở* (transimpedance amplifier), một bộ khuếch đại dòng điện sang điện áp, thay vì một bộ khuếch đại thuật toán thông thường. Photodiode được giữ phân cực ngược để có điện dung diode thấp nhất, do đó băng thông rộng hơn, và nhiễu thấp hơn. Resistor hồi tiếp đặt ”độ lợi”, tức hệ số khuếch đại dòng điện sang điện áp. Giá trị điển hình là 1 tới 10 Meg Ω. Giá trị cao hơn cho độ lợi cao hơn. Có thể cần một tụ điện vài pF để bù điện dung photodiode, và ngăn mất ổn định ở độ lợi cao. Dây nối tại nút cộng phải gọn nhất có thể. Điểm này nhạy với chất bẩn trên bảng mạch và phải được làm sạch kỹ. Các bộ khuếch đại nhạy nhất chứa photodiode và bộ khuếch đại trong một vỏ vi mạch lai (hybrid microcircuit) hoặc trên một die duy nhất.

![](images/p475_1.png)

Hình 9.25: Bộ khuếch đại photodiode.

## 9.9 Mạch điều khiển – CHƯA VIẾT (PENDING)

## Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần nhất tới sớm nhất. Xem Phụ lục 2 (Danh sách người đóng góp) để biết ngày tháng và thông tin liên hệ.

**Warren Young** (Tháng 8 năm 2002): Ý tưởng và văn bản ban đầu cho mục ”Mạch nguồn cấp” (Power supply circuits). Các đoạn được Tony Kuphaldt chỉnh sửa (thay đổi từ ngữ, cùng bổ sung thêm các khái niệm).

**Bill Marsden** (Tháng 4 năm 2008) Tác giả mục “Phóng tĩnh điện” (ElectroStatic Discharge).

## Tài liệu tham khảo

[1] Chin-Leong Lim, Lim Yeam Ch’ng, Goh Swee Chye, “Diode Quad Is Foundation For PIN Diode Attenuator,” Microwaves & RF, May 2006, at `http://www.mwrf.com/Articles/Index.cfm?Ad=1&ArticleID=12523`

[2] “Transistor Audio and Radio Circuits,” TP1399, 2nd Ed., pp 39-40, Mullard, London, 1972.

[3] “AM Receiver Circuit TCA440,” Analog Data Manual, 2nd Ed., pp 14-20 to 14-26, Signetics, 1982.

[4] Sony “8-pin Single-Chip AM Radio with Builot-in Power Amplifier,” pp 5, at `http://www.datasheetcatalog.com/datasheets_pdf/C/X/A/1/CXA1600.shtml`

[5] Texas Instruments “Solid State Communications,” pp 318, McGraw-Hill, N.Y., 1966.

[6] Texas Instruments “Transistor Circuit Design,” pp 290, McGraw-Hill, N.Y., 1963.

[7] “Datasheet TDA7021T”, STR-NXP Wireless, at `http://www.nxp.com/acrobat_download/datasheets/TDA7021T_CNV_2.pdf`

[8] Donald L. Stoner, L. A. Earnshaw, “The Transistor Radio Handbook,” pp 76, Editors and Eenineers, Sumerland, CA, 1963.

[9] ,Charles Wenzel, “Crystal Radio Circuits,” at `http://www.techlib.com/electronics/crystal.html`.
