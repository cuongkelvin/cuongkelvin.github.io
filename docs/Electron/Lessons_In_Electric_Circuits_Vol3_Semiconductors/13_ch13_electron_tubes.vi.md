# Chương 13: ĐÈN ĐIỆN TỬ (ELECTRON TUBES)

## 13.1 Giới thiệu

Một lĩnh vực nghiên cứu thường bị bỏ qua trong điện tử hiện đại là *đèn* (tubes), gọi chính xác hơn là *đèn chân không* (vacuum tubes) hay *đèn điện tử* (electron tubes). Gần như bị lu mờ hoàn toàn bởi các linh kiện semiconductor, hay ”bán dẫn” (solid-state), trong hầu hết các ứng dụng hiện đại, công nghệ đèn từng thống trị thiết kế mạch điện tử.

Thực ra, sự chuyển tiếp lịch sử từ mạch ”điện” sang mạch ”điện tử” thực sự bắt đầu với đèn, vì chính với đèn mà ta bước vào một lĩnh vực chức năng mạch hoàn toàn mới: một cách điều khiển dòng electron (dòng điện) trong mạch bằng một tín hiệu điện khác (với hầu hết các loại đèn, tín hiệu điều khiển là một điện áp nhỏ). Dĩ nhiên, linh kiện semiconductor tương ứng với đèn là transistor. Transistor thực hiện chức năng gần giống đèn: điều khiển dòng electron trong mạch bằng một dòng electron khác trong trường hợp transistor lưỡng cực, và điều khiển dòng electron bằng một điện áp trong trường hợp transistor hiệu ứng trường (field-effect). Trong cả hai trường hợp, một tín hiệu điện tương đối nhỏ điều khiển một dòng điện tương đối lớn. Đây là bản chất của từ ”điện tử”, để phân biệt với ”điện”, vốn liên quan nhiều hơn tới cách dòng electron được chi phối bởi Định luật Ohm và các thuộc tính vật lý của dây dẫn và linh kiện.

Dù đèn giờ đã lỗi thời cho mọi ứng dụng trừ vài ứng dụng chuyên biệt, chúng vẫn là một lĩnh vực đáng nghiên cứu. Nếu không vì gì khác, thì việc khám phá ”cách mọi thứ từng được làm” cũng rất thú vị để trân trọng hơn công nghệ hiện đại.

## 13.2 Lịch sử đèn thời kỳ đầu

Thomas Edison, nhà phát minh người Mỹ năng suất ấy, thường được ghi công phát minh bóng đèn sợi đốt. Chính xác hơn, có thể nói Edison là người *hoàn thiện* bóng đèn sợi đốt. Thiết kế thành công năm 1879 của Edison thực ra đã có người đi trước 77 năm, đó là nhà khoa học người Anh Sir Humphry Davy, người đầu tiên trình diễn nguyên lý dùng dòng điện để nung một dải kim loại mỏng (gọi là ”sợi đốt”) tới mức nóng sáng (phát sáng trắng).

Edison đạt được thành công bằng cách đặt sợi đốt (làm bằng chỉ khâu đã cacbon hoá) bên trong một bóng thuỷ tinh trong suốt đã được hút hết không khí. Trong chân không này, sợi đốt có thể phát sáng ở nhiệt độ nóng trắng (white-hot) mà không bị cháy:

![](images/p487_1.png)

Trong quá trình thí nghiệm (vào khoảng năm 1883), Edison đặt một dải kim loại bên trong một bóng thuỷ tinh đã hút chân không cùng với sợi đốt. Giữa dải kim loại này và một đầu nối của sợi đốt, ông gắn một ammeter nhạy. Điều ông phát hiện là electron sẽ chạy qua meter bất cứ khi nào sợi đốt nóng, nhưng ngừng khi sợi đốt nguội đi:

![](images/p488_1.png)

Sợi đốt nóng trắng (white-hot) trong bóng đèn của Edison đang giải phóng các electron tự do vào chân không của bóng đèn, các electron đó tìm đường tới dải kim loại, qua galvanometer, và trở về sợi đốt. Tính tò mò trỗi dậy, Edison sau đó nối một pin điện áp khá cao (high-voltage) vào mạch galvanometer để hỗ trợ dòng điện nhỏ:

![](images/p488_2.png)

Quả nhiên, sự có mặt của pin đã tạo ra một dòng điện lớn hơn nhiều từ sợi đốt tới dải kim loại. Tuy nhiên, khi đảo chiều pin, dòng điện còn rất ít hoặc hoàn toàn không có!

![](images/p488_3.png)

Thực chất, thứ mà Edison tình cờ phát hiện ra là một diode! Đáng tiếc là ông không thấy ứng dụng thực tế nào cho một linh kiện như vậy và tiếp tục cải tiến thêm thiết kế bóng đèn của mình.

Dòng electron một chiều (one-way) của linh kiện này (được biết đến là *Hiệu ứng Edison* (Edison Effect)) vẫn chỉ là một điều lạ cho tới khi J. A. Fleming thử nghiệm ứng dụng nó năm 1895. Fleming đưa linh kiện của mình ra thị trường dưới tên ”van” (valve), mở ra một lĩnh vực nghiên cứu hoàn toàn mới trong mạch điện. Diode đèn chân không – ”van” của Fleming cũng không ngoại lệ – không thể chịu lượng dòng điện lớn, nên phát minh của Fleming không thực tế cho bất kỳ ứng dụng nào trong power AC, mà chỉ cho các tín hiệu điện nhỏ.

Rồi năm 1906, một nhà phát minh khác tên Lee De Forest bắt đầu mày mò với ”Hiệu ứng Edison”, xem có thể thu được thêm gì từ hiện tượng này. Khi làm vậy, ông đã có một phát hiện đáng kinh ngạc: bằng cách đặt một tấm lưới kim loại giữa sợi đốt đang phát sáng và dải kim loại (lúc này đã có dạng một tấm cực để có diện tích bề mặt lớn hơn), dòng electron chạy từ sợi đốt tới tấm cực có thể được điều tiết bằng cách đặt một điện áp nhỏ giữa tấm lưới kim loại và sợi đốt:

![](images/p489_1.png)

De Forest gọi tấm lưới kim loại giữa sợi đốt và tấm cực này là *lưới* (grid). Không chỉ lượng điện áp giữa lưới và sợi đốt điều khiển dòng điện từ sợi đốt tới tấm cực, mà cả cực tính cũng vậy. Một điện áp âm đặt vào lưới so với sợi đốt sẽ có xu hướng chặn dòng electron tự nhiên, trong khi một điện áp dương sẽ có xu hướng tăng cường dòng chảy. Dù có một lượng dòng điện nào đó qua lưới, nó rất nhỏ; nhỏ hơn nhiều so với dòng điện qua tấm cực.

Có lẽ quan trọng nhất là phát hiện của ông rằng lượng nhỏ điện áp lưới và dòng điện lưới có tác động lớn tới lượng điện áp tấm cực (so với sợi đốt) và dòng điện tấm cực. Khi thêm lưới vào ”van” của Fleming, De Forest đã làm cho van điều chỉnh được: giờ nó hoạt động như một linh kiện *khuếch đại*, nhờ đó một tín hiệu điện nhỏ có thể kiểm soát một đại lượng điện lớn hơn.

Linh kiện semiconductor tương đương gần nhất với đèn Audion, và với mọi phiên bản đèn hiện đại hơn của nó, là MOSFET loại D (D-type) kênh n (n-channel). Nó là một linh kiện điều khiển bằng điện áp (voltage-controlled) có độ lợi dòng điện lớn.

Gọi phát minh của mình là ”Audion”, ông hăng hái áp dụng nó vào việc phát triển công nghệ truyền thông. Năm 1912, ông bán quyền sử dụng đèn Audion làm bộ khuếch đại tín hiệu điện thoại cho American Telephone and Telegraph Company (AT and T), điều này làm cho liên lạc điện thoại đường dài (long-distance) trở nên khả thi. Năm sau, ông trình diễn việc dùng đèn Audion để tạo tín hiệu AC tần số vô tuyến (radio-frequency). Năm 1915, ông đạt được kỳ tích đáng chú ý là phát tín hiệu giọng nói qua vô tuyến từ Arlington, Virginia tới Paris, và năm 1916 khai trương buổi phát thanh tin tức vô tuyến đầu tiên. Những thành tựu như vậy đã mang lại cho De Forest danh hiệu ”Cha đẻ của Radio” ở Mỹ.

![](images/p490_1.png)

## 13.3 Triode

Đèn Audion của De Forest dần được biết đến là đèn *triode*, vì nó có ba phần tử: sợi đốt, lưới và tấm cực (cũng như ”di” trong tên *diode* chỉ hai phần tử, sợi đốt và tấm cực). Những phát triển sau này trong công nghệ đèn diode dẫn tới việc cải tiến phần tử phát electron: thay vì dùng trực tiếp sợi đốt làm phần tử phát xạ, một dải kim loại khác gọi là *cathode* có thể được sợi đốt nung nóng.

Cải tiến này là cần thiết để tránh một số tác dụng không mong muốn của sợi đốt nóng sáng khi làm phần tử phát electron. Thứ nhất, sợi đốt có sụt áp dọc theo chiều dài của nó, khi dòng điện vượt qua điện trở của vật liệu sợi đốt và tiêu tán năng lượng nhiệt. Điều này có nghĩa là hiệu điện thế giữa các điểm khác nhau dọc theo dây sợi đốt và các phần tử khác trong đèn sẽ không cố định. Vì lý do này và các lý do tương tự, dòng điện xoay chiều dùng làm nguồn power để nung dây sợi đốt sẽ có xu hướng đưa ”nhiễu” AC không mong muốn vào phần còn lại của mạch đèn. Hơn nữa, diện tích bề mặt của một sợi đốt mỏng rất hạn chế, và diện tích bề mặt hạn chế ở phần tử phát electron có xu hướng đặt ra một giới hạn tương ứng cho khả năng mang dòng điện (current-carrying) của đèn.

Cathode là một ống kim loại mỏng ôm khít bên ngoài dây sợi đốt xoắn. Ống cathode sẽ được dây sợi đốt nung đủ nóng để phát electron tự do, mà không có các tác dụng phụ không mong muốn của việc thực sự mang dòng điện nung như dây sợi đốt phải làm. Ký hiệu đèn cho triode có cathode nung gián tiếp (indirectly-heated) trông như thế này:

![](images/p490_2.png)

Vì sợi đốt là cần thiết cho mọi loại đèn chân không trừ vài loại, nó thường được lược bỏ trong ký hiệu cho đơn giản, hoặc có thể được vẽ nhưng không vẽ các kết nối nguồn tới nó:

![](images/p491_1.png)

Một mạch triode đơn giản được vẽ để minh hoạ hoạt động cơ bản của nó như một bộ khuếch đại:

![](images/p491_2.png)

Tín hiệu AC điện áp thấp (low-voltage) nối giữa lưới và cathode lần lượt kìm hãm, rồi tăng cường dòng electron giữa cathode và tấm cực. Điều này gây ra sự thay đổi điện áp ở đầu ra của mạch (giữa tấm cực và cathode). Độ lớn điện áp và dòng điện AC trên lưới của đèn nhìn chung khá nhỏ so với biến đổi điện áp và dòng điện trong mạch tấm cực. Vì vậy, triode hoạt động như một bộ khuếch đại tín hiệu AC đi vào (lấy power DC điện áp cao (high-voltage), dòng điện cao (high-current) từ nguồn DC lớn ở bên phải và ”tiết lưu” nó bằng độ dẫn điện có điều khiển của đèn).

Trong triode, lượng dòng điện từ cathode tới tấm cực (dòng điện ”được điều khiển” là hàm của cả điện áp lưới-cathode (grid-to-cathode) (tín hiệu điều khiển) lẫn điện áp tấm cực-cathode (plate-to-cathode) (sức điện động có sẵn để đẩy electron qua chân không). Đáng tiếc là không biến độc lập nào trong số này có tác dụng thuần tuyến tính lên lượng dòng điện qua linh kiện (thường gọi đơn giản là ”dòng điện tấm cực”). Tức là, dòng điện triode không nhất thiết đáp ứng một cách trực tiếp, tỷ lệ với các điện áp đặt vào.

Trong mạch khuếch đại cụ thể này, các tính phi tuyến bị cộng dồn, vì điện áp tấm cực (so với cathode) thay đổi cùng với điện áp lưới (cũng so với cathode) khi dòng điện tấm cực bị đèn tiết lưu. Kết quả sẽ là một dạng sóng điện áp ra không giống chính xác dạng sóng điện áp vào. Nói cách khác, các điểm kỳ quặc của đèn triode và động học của mạch cụ thể này sẽ *làm méo* dạng sóng. Nếu thực sự muốn nói phức tạp về điều này, ta có thể nói rằng đèn tạo ra *các hài* do không tái tạo chính xác dạng sóng vào.

Một vấn đề khác với hành vi của triode là điện dung ký sinh. Hãy nhớ rằng bất cứ khi nào có hai bề mặt dẫn điện ngăn cách bởi một môi trường cách điện, sẽ hình thành một tụ điện. Bất kỳ điện áp nào giữa hai bề mặt dẫn điện đó sẽ tạo ra một điện trường trong vùng cách điện, có thể tích trữ năng lượng và đưa điện kháng vào mạch. Đó là trường hợp với triode, gây vấn đề nhiều nhất là giữa lưới và tấm cực. Như thể có các tụ điện nhỏ xíu nối giữa các cặp phần tử trong đèn:

![](images/p492_1.png)

Điện dung ký sinh này khá nhỏ, và trở kháng điện kháng thường cao. Thường là vậy, trừ khi phải xử lý tần số vô tuyến. Như ta đã thấy với đèn Audion của De Forest, vô tuyến có lẽ là ứng dụng hàng đầu của công nghệ mới này, nên các điện dung ”nhỏ xíu” này trở thành hơn cả một vấn đề tiềm tàng. Cần thêm một cải tiến nữa trong công nghệ đèn để vượt qua các hạn chế của triode.

## 13.4 Tetrode

Như tên gọi gợi ý, đèn *tetrode* có bốn phần tử: cathode (với sợi đốt ngầm định, hay ”sợi nung”), lưới, tấm cực, và một phần tử mới gọi là *lưới chắn* (screen). Có cấu tạo tương tự lưới, lưới chắn là một lưới hoặc cuộn dây đặt giữa lưới và tấm cực, nối với một nguồn điện thế DC dương (so với cathode, như thường lệ) bằng một phần điện áp tấm cực. Khi được nối đất qua một tụ điện bên ngoài, lưới chắn có tác dụng che chắn tĩnh điện cho lưới khỏi tấm cực. Không có lưới chắn, liên kết điện dung giữa tấm cực và lưới có thể gây hồi tiếp tín hiệu đáng kể ở tần số cao, dẫn tới các dao động không mong muốn.

Lưới chắn, có diện tích bề mặt nhỏ hơn và điện thế dương thấp hơn tấm cực, không hút nhiều electron đi qua lưới từ cathode, nên đại đa số electron trong đèn vẫn bay qua lưới chắn để được tấm cực thu gom:

![](images/p493_1.png)

Với điện áp lưới chắn DC không đổi, dòng electron từ cathode tới tấm cực gần như chỉ phụ thuộc vào điện áp lưới, nghĩa là điện áp tấm cực có thể thay đổi trong một dải rộng mà ít ảnh hưởng tới dòng điện tấm cực. Điều này tạo ra độ lợi ổn định hơn trong các mạch khuếch đại, và độ tuyến tính tốt hơn để tái tạo chính xác hơn dạng sóng tín hiệu vào.

Bất chấp các ưu điểm có được nhờ thêm lưới chắn, cũng có một số nhược điểm. Nhược điểm đáng kể nhất liên quan tới thứ gọi là *phát xạ thứ cấp* (secondary emission). Khi electron từ cathode đập vào tấm cực với vận tốc cao, chúng có thể làm các electron tự do bị bật ra khỏi nguyên tử trong kim loại của tấm cực. Các electron này, bị đánh bật khỏi tấm cực do va chạm của electron từ cathode, được gọi là ”phát xạ thứ cấp”. Trong đèn triode, phát xạ thứ cấp không phải là vấn đề lớn, nhưng trong tetrode có lưới chắn tích điện dương (positively-charged) ở rất gần, các electron thứ cấp này sẽ bị hút về lưới chắn thay vì về tấm cực nơi chúng xuất phát, dẫn tới mất dòng điện tấm cực. Ít dòng điện tấm cực hơn nghĩa là độ lợi của bộ khuếch đại thấp hơn, điều không tốt.

Hai chiến lược khác nhau đã được phát triển để giải quyết vấn đề này của đèn tetrode: đèn *power chùm tia* (beam power) và *pentode*. Cả hai giải pháp đều dẫn tới các thiết kế đèn mới với đặc tính điện xấp xỉ như nhau.

## 13.5 Đèn power chùm tia (Beam power)

Trong đèn power chùm tia, cấu trúc bốn phần tử (four-element) cơ bản của tetrode được giữ nguyên, nhưng các dây lưới và lưới chắn được bố trí cẩn thận cùng với một cặp tấm phụ để tạo ra một hiệu ứng thú vị: các chùm tia hay ”tấm” electron hội tụ đi từ cathode tới tấm cực. Các chùm electron này tạo thành một ”đám mây” electron đứng yên giữa lưới chắn và tấm cực (gọi là ”điện tích không gian” (space charge)), đám mây này tác động đẩy các electron thứ cấp phát ra từ tấm cực trở về tấm cực. Một bộ tấm ”tạo chùm” (beam-forming), mỗi tấm nối với cathode, được thêm vào để giúp duy trì sự hội tụ đúng của chùm electron. Các cuộn dây lưới và lưới chắn được bố trí sao cho mỗi vòng quấn của lưới chắn nằm ngay sau một vòng quấn của lưới, đặt các dây lưới chắn vào ”bóng” do lưới tạo ra. Sự thẳng hàng chính xác này cho phép lưới chắn vẫn thực hiện chức năng che chắn với mức cản trở tối thiểu đối với đường đi của electron từ cathode tới tấm cực.

![](images/p494_1.png)

Điều này dẫn tới dòng điện lưới chắn thấp hơn (và dòng điện tấm cực nhiều hơn!) so với đèn tetrode thông thường, với ít chi phí tăng thêm cho việc chế tạo đèn.

Tetrode power chùm tia thường được phân biệt với các loại không chùm tia (non-beam) tương ứng bằng một ký hiệu sơ đồ khác, có vẽ các tấm tạo chùm (beam-forming):

![](images/p494_2.png)

## 13.6 Pentode

Một chiến lược khác để giải quyết vấn đề electron thứ cấp bị lưới chắn hút là thêm một phần tử dây thứ năm vào cấu trúc đèn: một *lưới triệt* (suppressor). Các đèn năm phần tử (five-element) này tất nhiên được gọi là *pentode*.

![](images/p495_1.png)

Lưới triệt là một cuộn dây hoặc lưới khác đặt giữa lưới chắn và tấm cực, thường nối trực tiếp với điện thế đất. Trong một số thiết kế đèn pentode, lưới triệt được nối bên trong với cathode để giảm thiểu số chân nối phải xuyên qua vỏ bóng đèn:

![](images/p495_2.png)

Nhiệm vụ của lưới triệt là đẩy mọi electron phát xạ thứ cấp trở về tấm cực: một tương đương về cấu trúc của điện tích không gian trong đèn power chùm tia. Điều này, dĩ nhiên, làm tăng dòng điện tấm cực và giảm dòng điện lưới chắn, dẫn tới độ lợi và hiệu năng tổng thể tốt hơn. Trong một số trường hợp, nó cũng cho phép điện áp tấm cực làm việc cao hơn.

## 13.7 Đèn tổ hợp

Tương tự ý tưởng mạch tích hợp, các nhà thiết kế đèn đã cố tích hợp các chức năng đèn khác nhau vào một vỏ bóng đèn duy nhất để giảm yêu cầu không gian trong các thiết bị điện tử dùng đèn (tube-type) hiện đại hơn. Một tổ hợp phổ biến thấy trong một vỏ thuỷ tinh duy nhất là hai diode hoặc hai triode. Ý tưởng lắp các cặp diode vào trong một vỏ bóng duy nhất rất hợp lý khi xét tới các thiết kế bộ chỉnh lưu toàn sóng (full-wave) của nguồn cấp, vốn luôn cần nhiều diode.

Dĩ nhiên, không thể nào gộp hàng nghìn phần tử đèn vào một vỏ bóng đèn duy nhất theo cách hàng nghìn transistor có thể được khắc lên một mẩu silicon duy nhất, nhưng các kỹ sư vẫn cố hết sức đẩy giới hạn của việc thu nhỏ và hợp nhất đèn. Một số đèn này, được gọi đùa là *compactron*, chứa bốn hay nhiều phần tử đèn hoàn chỉnh trong một vỏ bóng duy nhất.

Đôi khi chức năng của hai đèn khác nhau có thể được tích hợp vào một đèn tổ hợp duy nhất theo cách đơn giản là hoạt động thanh lịch hơn hai đèn riêng có thể làm được. Một ví dụ là *bộ đổi tần năm lưới* (pentagrid converter), thường được gọi chung là *heptode*, dùng trong một số thiết kế radio đổi tần (superheterodyne). Các đèn này có bảy phần tử: 5 lưới cộng một cathode và một tấm cực. Hai trong số các lưới thường được dành cho tín hiệu vào, ba lưới còn lại được dùng cho các chức năng chắn và triệt (nâng cao hiệu năng (performance-enhancing)). Khi gộp các chức năng đổi tần của mạch dao động và bộ trộn tín hiệu vào một đèn, việc ghép tín hiệu giữa hai tầng này là có sẵn bên trong. Thay vì có các mạch dao động và bộ trộn riêng, mạch dao động tạo ra một điện áp AC và bộ trộn ”trộn” điện áp đó với một tín hiệu khác, phần dao động của bộ đổi tần năm lưới tạo ra một dòng electron dao động về cường độ, dòng này sau đó đi thẳng qua một lưới khác để ”trộn” với một tín hiệu khác.

Chính đèn này đôi khi được dùng theo một cách khác: bằng cách đặt một điện áp DC vào một trong các lưới điều khiển, độ lợi của đèn có thể được thay đổi đối với tín hiệu đặt vào lưới điều khiển kia. Điều này được gọi là hoạt động *mu biến đổi* (variable-mu), vì ”mu” (µ) của đèn (hệ số khuếch đại của nó, đo bằng tỷ số giữa thay đổi điện áp tấm cực-cathode (plate-to-cathode) trên thay đổi điện áp lưới-cathode (grid-to-cathode) khi dòng điện tấm cực không đổi) có thể được thay đổi tuỳ ý bằng một tín hiệu điện áp điều khiển DC.

Các kỹ sư điện tử năng động cũng đã khám phá ra cách khai thác khả năng đa biến (multi-variable) như vậy của các đèn ”kém hơn” như tetrode và pentode. Một cách như vậy là bộ khuếch đại power âm thanh gọi là (so-called) *siêu tuyến tính* (ultralinear), do một cặp kỹ sư tên Hafler và Keroes phát minh, dùng một đèn tetrode kết hợp với một biến áp ra có ”điểm trích” để cải thiện đáng kể độ tuyến tính của bộ khuếch đại (giảm mức méo). Hãy xét một bộ khuếch đại đèn triode ”một đầu” (single-ended) có một biến áp ra ghép power tới loa:

![](images/p496_1.png)

Nếu ta thay triode bằng tetrode trong mạch này, ta sẽ thấy độ lợi mạch được cải thiện nhờ sự che chắn tĩnh điện của lưới chắn, ngăn hồi tiếp không mong muốn giữa tấm cực và lưới điều khiển:

![](images/p497_1.png)

Tuy nhiên, lưới chắn của tetrode có thể được dùng cho các chức năng khác ngoài việc chỉ che chắn lưới khỏi tấm cực. Nó cũng có thể được dùng như một phần tử điều khiển khác, giống như chính lưới. Nếu tạo một ”điểm trích” trên cuộn sơ cấp của biến áp, và điểm trích này nối với lưới chắn, lưới chắn sẽ nhận một điện áp thay đổi theo tín hiệu đang được khuếch đại (hồi tiếp). Cụ thể hơn, tín hiệu hồi tiếp tỷ lệ với tốc độ thay đổi (rate-of-change) của từ thông trong lõi biến áp (dΦ/dt), nhờ đó cải thiện khả năng của bộ khuếch đại tái tạo dạng sóng tín hiệu vào ở các cực loa chứ không chỉ ở cuộn sơ cấp của biến áp:

![](images/p497_2.png)

Hồi tiếp tín hiệu này cải thiện đáng kể độ tuyến tính của bộ khuếch đại (và do đó, độ méo), miễn là có biện pháp phòng ngừa việc ”áp đảo” lưới chắn bằng một điện áp dương quá lớn so với cathode. Về mặt khái niệm, thiết kế siêu tuyến tính (hồi tiếp lưới chắn (screen-feedback)) cho thấy tính linh hoạt hoạt động có được nhờ nhiều phần tử lưới (grid-elements) bên trong một đèn duy nhất: một khả năng hiếm khi linh kiện semiconductor sánh được.

Một số thiết kế đèn gộp nhiều chức năng đèn theo cách tiết kiệm nhất: hai tấm cực với một cathode duy nhất, dòng điện của mỗi tấm cực được điều khiển bởi các bộ lưới điều khiển riêng. Các ví dụ phổ biến của các đèn này là đèn *triode-heptode* và *triode-hexode* (đèn hexode là đèn có bốn lưới, một cathode và một tấm cực).

Các thiết kế đèn khác đơn giản là đặt các cấu trúc đèn riêng biệt bên trong một vỏ thuỷ tinh duy nhất để tiết kiệm hơn. Đèn diode đôi (chỉnh lưu) khá phổ biến, cũng như đèn triode đôi, đặc biệt khi tiêu tán power của mỗi đèn tương đối thấp.

![](images/p498_1.png)

Các model 12AX7 và 12AU7 là các ví dụ phổ biến của đèn triode đôi (dual-triode), cả hai đều có định mức power thấp (low-power). 12AX7 đặc biệt phổ biến làm đèn tiền khuếch đại trong các mạch khuếch đại đàn guitar điện.

## 13.8 Các tham số của đèn

Đối với transistor lưỡng cực tiếp giáp, thước đo cơ bản của khuếch đại là tỷ số Beta (β), được định nghĩa là tỷ số dòng điện collector trên dòng điện base (I<sub>C</sub>/I<sub>B</sub> ). Các đặc tính transistor khác như điện trở tiếp giáp, vốn trong một số mạch khuếch đại có thể ảnh hưởng tới hiệu năng nhiều như β, được định lượng để phục vụ phân tích mạch. Đèn điện tử cũng không khác, các đặc tính hiệu năng của chúng đã được các kỹ sư điện khảo sát và định lượng từ lâu.

Trước khi có thể nói một cách có ý nghĩa về các đặc tính này, ta phải định nghĩa vài biến toán học dùng để biểu thị các phép đo điện áp, dòng điện và điện trở thông thường cũng như một số đại lượng phức tạp hơn:

![](images/p499_1.png)

Hai thước đo cơ bản nhất của đặc tính một đèn khuếch đại là hệ số khuếch đại (µ) và độ dẫn tương hỗ (mutual conductance) (g<sub>m</sub>), còn gọi là *độ dẫn truyền* (transconductance). Độ dẫn truyền ở đây được định nghĩa giống như với transistor hiệu ứng trường (field-effect), một loại linh kiện điều khiển bằng điện áp (voltage-controlled) khác. Đây là hai phương trình định nghĩa từng đặc tính hiệu năng này:

![](images/p499_2.png)

Một thước đo hiệu năng đèn quan trọng khác, dù trừu tượng hơn, là *điện trở tấm cực* (plate resistance). Đây là phép đo thay đổi điện áp tấm cực trên thay đổi dòng điện tấm cực ứng với một giá trị điện áp lưới không đổi. Nói cách khác, đây là biểu thị đèn hoạt động giống một resistor tới đâu ứng với một lượng điện áp lưới bất kỳ, tương tự hoạt động của JFET ở chế độ ohmic:

![](images/p499_3.png)

Độc giả tinh ý sẽ để ý thấy điện trở tấm cực có thể được xác định bằng cách chia hệ số khuếch đại cho độ dẫn truyền:

![](images/p500_1.png)

Ba thước đo hiệu năng này của đèn có thể thay đổi từ đèn này sang đèn khác (cũng như tỷ số β giữa hai transistor lưỡng cực ”giống hệt nhau” không bao giờ chính xác như nhau) và giữa các điều kiện hoạt động khác nhau. Sự biến đổi này một phần do các tính phi tuyến không tránh khỏi của đèn điện tử và một phần do cách chúng được định nghĩa. Ngay cả khi giả sử tồn tại một đèn tuyến tính hoàn hảo, sẽ không thể để cả ba thước đo này không đổi trong các dải hoạt động cho phép. Hãy xét một đèn ổn định dòng điện *hoàn hảo* ở bất kỳ lượng điện áp lưới nào (như một transistor lưỡng cực có β hoàn toàn không đổi): điện trở tấm cực của đèn đó *phải* thay đổi theo điện áp tấm cực, vì dòng điện tấm cực sẽ không thay đổi dù điện áp tấm cực có thay đổi.

Dù vậy, đèn đã (và vẫn) được định mức theo các giá trị này ở các điều kiện hoạt động cho trước, và có thể có họ đường đặc tính được công bố giống như transistor.

## 13.9 Đèn ion hoá (nạp khí (gas-filled))

Cho tới giờ, ta đã khảo sát các đèn được ”hút” hoàn toàn mọi khí và hơi bên trong vỏ thuỷ tinh, gọi đúng là *đèn chân không*. Tuy nhiên, khi thêm một số khí hoặc hơi nhất định, đèn có các đặc tính khác hẳn, và có thể đảm nhận một số vai trò đặc biệt trong mạch điện tử.

Khi đặt một điện áp đủ cao lên một khoảng có khí hoặc hơi, hoặc khi khí hoặc hơi đó được nung đủ nóng, electron của các phân tử khí đó sẽ bị tước khỏi hạt nhân tương ứng, tạo ra trạng thái *ion hoá*. Khi đã được giải phóng khỏi liên kết tĩnh điện với hạt nhân nguyên tử, các electron tự do di chuyển dưới dạng dòng điện, khiến khí bị ion hoá trở thành chất dẫn điện tương đối tốt. Ở trạng thái này, khí được gọi đúng hơn là *plasma*.

Khí bị ion hoá không phải là chất dẫn điện hoàn hảo. Vì vậy, dòng electron qua khí bị ion hoá sẽ có xu hướng tiêu tán năng lượng dưới dạng nhiệt, nhờ đó giúp giữ khí ở trạng thái ion hoá. Kết quả là một đèn sẽ bắt đầu dẫn trong những điều kiện nhất định, rồi có xu hướng giữ ở trạng thái dẫn cho tới khi điện áp đặt lên khí và/hoặc dòng điện sinh nhiệt (heat-generating) giảm xuống một mức tối thiểu.

Người quan sát tinh ý sẽ để ý rằng đây chính xác là kiểu hành vi của một nhóm linh kiện semiconductor gọi là ”thyristor”, vốn có xu hướng giữ ”bật” một khi đã ”bật” và giữ ”tắt” một khi đã ”tắt”. Có thể nói các đèn nạp khí (Gas-filled) biểu hiện cùng tính chất *trễ* (hysteresis) này.

Không như các loại chân không tương ứng, đèn ion hoá thường được sản xuất hoàn toàn không có sợi đốt (sợi nung). Chúng được gọi là đèn *cathode lạnh* (cold-cathode), còn các phiên bản có nung được gọi là đèn *cathode nóng* (hot-cathode). Việc đèn có chứa nguồn nhiệt hay không rõ ràng ảnh hưởng tới đặc tính của đèn nạp khí (gas-filled), nhưng không tới mức mà việc thiếu nhiệt ảnh hưởng tới hiệu năng của một đèn chân không cao (hard-vacuum).

Loại linh kiện ion hoá đơn giản nhất không nhất thiết là một đèn; thay vào đó, nó được cấu tạo từ hai điện cực ngăn cách bởi một khe chứa khí (gas-filled). Được gọi đơn giản là *khe phóng điện* (spark gap), khe giữa các điện cực có thể chứa không khí xung quanh, có khi chứa một loại khí đặc biệt, trong trường hợp đó linh kiện phải có một vỏ kín nào đó.

![](images/p501_1.png)

Một ứng dụng hàng đầu của khe phóng điện là bảo vệ quá áp. Được thiết kế để không bị ion hoá, hay ”đánh thủng” (bắt đầu dẫn), khi điện áp hệ thống bình thường đặt lên các điện cực, chức năng của khe phóng điện là dẫn khi điện áp tăng đáng kể. Một khi đã dẫn, nó sẽ hoạt động như một tải nặng, giữ điện áp hệ thống xuống nhờ dòng điện lớn nó kéo và sụt áp kéo theo dọc các dây dẫn và các trở kháng nối tiếp khác. Trong một hệ thống được thiết kế đúng, khe phóng điện sẽ ngừng dẫn (”tắt”) khi điện áp hệ thống giảm về mức bình thường, thấp hơn hẳn điện áp cần để khởi phát sự dẫn.

Một lưu ý lớn về khe phóng điện là tuổi thọ của chúng hữu hạn rõ rệt. Sự phóng điện do linh kiện như vậy tạo ra có thể khá dữ dội, và vì vậy sẽ có xu hướng làm hư hại bề mặt các điện cực do rỗ và/hoặc nóng chảy.

Có thể làm khe phóng điện dẫn theo lệnh bằng cách đặt một điện cực thứ ba (thường có cạnh sắc hoặc đầu nhọn) giữa hai điện cực kia và đặt một xung điện áp cao giữa điện cực đó và một trong các điện cực kia. Xung sẽ tạo ra một tia lửa nhỏ giữa hai điện cực, ion hoá một phần đường đi giữa hai điện cực lớn, và cho phép dẫn điện giữa chúng nếu điện áp đặt vào đủ cao:

![](images/p502_1.png)

Khe phóng điện cả loại có kích lẫn không kích đều có thể được chế tạo để chịu lượng dòng điện khổng lồ, một số thậm chí tới mức mega-ampere (mega-amps) (hàng triệu ampere)! Kích thước vật lý là yếu tố giới hạn chính đối với lượng dòng điện mà khe phóng điện có thể chịu một cách an toàn và tin cậy.

Khi hai điện cực chính được đặt trong một ống kín chứa một loại khí đặc biệt, ta có một *đèn phóng điện* (discharge tube). Loại đèn phóng điện phổ biến nhất là đèn neon, được dùng phổ biến làm nguồn chiếu sáng nhiều màu sắc, màu ánh sáng phát ra phụ thuộc vào loại khí nạp trong ống.

Cấu tạo của bóng đèn neon rất giống khe phóng điện, nhưng đặc tính hoạt động khá khác:

![](images/p503_1.png)

Bằng cách kiểm soát khoảng cách giữa các điện cực và loại khí trong ống, đèn neon có thể được làm cho dẫn mà không kéo dòng điện quá mức như khe phóng điện. Chúng vẫn thể hiện tính trễ ở chỗ cần điện áp cao hơn để khởi phát sự dẫn so với điện áp để làm chúng ”tắt”, và điện trở của chúng chắc chắn phi tuyến (càng nhiều điện áp đặt lên ống, càng nhiều dòng điện, do đó càng nhiều nhiệt, do đó điện trở càng thấp). Do xu hướng phi tuyến này, điện áp trên ống neon không được phép vượt quá một giới hạn nhất định, kẻo ống bị hỏng do nhiệt độ quá cao.

Xu hướng phi tuyến này cho ống neon một ứng dụng khác ngoài chiếu sáng nhiều màu: nó có thể hoạt động phần nào giống diode zener, ”ghim” điện áp trên nó bằng cách kéo ngày càng nhiều dòng điện nếu điện áp giảm. Khi được dùng theo cách này, ống được gọi là *đèn phát sáng* (glow tube), hay *đèn ổn áp* (voltage-regulator tube), và từng là một phương tiện ổn áp phổ biến trong thời kỳ thiết kế mạch đèn điện tử.

![](images/p503_2.png)

Xin lưu ý chấm đen trong ký hiệu đèn vẽ ở trên (và trong ký hiệu bóng đèn neon vẽ trước đó). Dấu đó cho biết đèn được nạp khí (gas-filled). Đây là một dấu chung dùng trong mọi ký hiệu đèn nạp khí (gas-filled).

Một ví dụ về đèn phát sáng được thiết kế để ổn áp là VR-150, với điện áp ổn định danh định 150 volt. Điện trở của nó trong giới hạn dòng điện cho phép có thể thay đổi từ 5 kΩ tới 30 kΩ, một khoảng 6:1. Giống như các mạch ổn áp diode zener ngày nay, các bộ ổn áp dùng đèn phát sáng có thể được ghép với các đèn khuếch đại để ổn áp tốt hơn và có dải dòng điện tải cao hơn.

Nếu một triode thông thường được nạp khí thay vì chân không cao, nó sẽ biểu hiện mọi tính trễ và phi tuyến của các đèn khí khác với một ưu điểm lớn: lượng điện áp đặt giữa lưới và cathode sẽ quyết định điện áp tấm cực-cathode (plate-to cathode) tối thiểu cần để khởi phát sự dẫn. Về bản chất, đèn này tương đương với SCR (Silicon-Controlled Rectifier) semiconductor, và được gọi là *thyratron*.

![](images/p504_1.png)

Cần lưu ý rằng sơ đồ vẽ ở trên được đơn giản hoá rất nhiều so với hầu hết mục đích và thiết kế đèn thyratron. Ví dụ, một số thyratron đòi hỏi điện áp lưới đổi cực tính giữa trạng thái ”bật” và ”tắt” để hoạt động đúng. Ngoài ra, một số thyratron có nhiều hơn một lưới!

Thyratron được dùng gần giống cách SCR được dùng ngày nay: điều khiển AC đã chỉnh lưu tới các tải lớn như động cơ. Đèn thyratron đã được sản xuất với các loại khí nạp khác nhau cho các đặc tính khác nhau: khí trơ (không phản ứng hoá học (non-reactive)), khí hydro, và thuỷ ngân (hoá hơi thành dạng khí khi được kích hoạt). Deuterium, một đồng vị hiếm của hydro, được dùng trong một số ứng dụng đặc biệt đòi hỏi chuyển mạch điện áp cao.

## 13.10 Đèn hiển thị

Ngoài việc thực hiện các nhiệm vụ khuếch đại và chuyển mạch, đèn có thể được thiết kế để làm thiết bị hiển thị.

Có lẽ đèn hiển thị nổi tiếng nhất (best-known) là *đèn tia âm cực* (cathode ray tube), hay *CRT*. Ban đầu được phát minh như một công cụ nghiên cứu hành vi của ”tia âm cực” (electron) trong chân không, các đèn này phát triển thành công cụ hữu ích để phát hiện điện áp, rồi sau đó thành thiết bị hiển thị hình ảnh với sự ra đời của truyền hình. Khác biệt chính giữa CRT dùng trong máy hiện sóng và CRT dùng trong tivi là loại máy hiện sóng chỉ dùng lái tia tĩnh điện (bản cực), còn tivi dùng lái tia điện từ (cuộn dây). Bản cực hoạt động tốt hơn nhiều so với cuộn dây trong một dải tần số tín hiệu rộng hơn, điều này rất tốt cho máy hiện sóng nhưng không liên quan tới tivi, vì chùm electron của tivi quét dọc và ngang ở các tần số cố định. Cuộn lái tia điện từ được ưa dùng hơn nhiều trong cấu tạo CRT tivi vì chúng không phải xuyên qua vỏ thuỷ tinh của đèn, nhờ đó giảm chi phí sản xuất và tăng độ tin cậy của đèn.

Một ”họ hàng” thú vị của CRT là đèn chỉ thị *Mắt mèo* (Cat-Eye) hay *Mắt thần* (Magic-Eye). Về bản chất, đèn này là một thiết bị đo điện áp (voltage-measuring) có màn hiển thị giống một vòng sáng màu xanh lục. Electron phát ra từ cathode của đèn này đập vào một màn huỳnh quang, làm phát ra ánh sáng màu xanh lục (green-colored). Hình dạng vùng sáng do màn huỳnh quang tạo ra thay đổi khi lượng điện áp đặt vào một lưới thay đổi:

![](images/p505_1.png)

Bề rộng của vùng bóng được quyết định trực tiếp bởi hiệu điện thế giữa điện cực điều khiển và màn huỳnh quang. Điện cực điều khiển là một thanh hẹp đặt giữa cathode và màn huỳnh quang. Nếu điện cực điều khiển (thanh) âm hơn đáng kể so với màn huỳnh quang, nó sẽ lái một số electron ra khỏi vùng đó của màn. Vùng màn bị điện cực điều khiển ”che bóng” sẽ trông tối hơn khi có chênh lệch điện áp đáng kể giữa hai thứ. Khi điện cực điều khiển và màn huỳnh quang ở cùng điện thế (điện áp giữa chúng bằng không), hiệu ứng che bóng sẽ tối thiểu và màn sẽ được chiếu sáng đều.

Ký hiệu sơ đồ của đèn ”mắt mèo” (cat-eye) trông giống thế này:

![](images/p505_2.png)

Đây là ảnh chụp một đèn mắt mèo (cat-eye), cho thấy vùng hiển thị hình tròn cũng như vỏ thuỷ tinh, đế (màu đen, ở đầu xa của đèn), và một phần cấu trúc bên trong:

![](images/p506_1.png)

Bình thường, chỉ có đầu đèn nhô ra khỏi một lỗ trên mặt bảng thiết bị, để người dùng có thể xem màn huỳnh quang hình tròn.

Trong cách dùng đơn giản nhất, đèn ”mắt mèo” (cat-eye) có thể được vận hành mà không dùng lưới khuếch đại. Tuy nhiên, để làm nó nhạy hơn, lưới khuếch đại *được* dùng, và được dùng như thế này:

![](images/p506_2.png)

Cathode, lưới khuếch đại và tấm cực hoạt động như một triode để tạo ra những thay đổi lớn ở điện áp tấm cực-cathode (plate-to-cathode) khi có những thay đổi nhỏ ở điện áp lưới-cathode (grid-to-cathode). Vì điện cực điều khiển được nối bên trong với tấm cực, nó chung điện với tấm cực và do đó có cùng lượng điện áp so với cathode như tấm cực. Vì vậy, những thay đổi điện áp lớn được gây ra trên tấm cực do những thay đổi điện áp nhỏ trên lưới khuếch đại rốt cuộc gây ra những thay đổi lớn ở bề rộng vùng bóng mà người xem đèn nhìn thấy.

![](images/p507_1.png)

Đèn ”mắt mèo” (Cat-eye) không bao giờ đủ chính xác để được trang bị thang chia độ như trường hợp CRT và các meter movement cơ điện, nhưng chúng dùng tốt làm bộ chỉ không trong các mạch cầu, và làm bộ chỉ thị cường độ tín hiệu trong các mạch điều hưởng radio. Một hạn chế đáng tiếc của đèn ”mắt mèo” (cat-eye) khi làm bộ chỉ không là nó không có khả năng chỉ thị điện áp trực tiếp theo cả hai cực tính.

## 13.11 Đèn vi ba

Với các ứng dụng tần số cực cao (high-frequency) (trên 1 GHz), điện dung giữa các điện cực và độ trễ thời gian di chuyển (transit-time) của cấu tạo đèn điện tử tiêu chuẩn trở nên quá lớn. Tuy nhiên, dường như không có giới hạn nào cho các cách sáng tạo để chế tạo đèn, và vài thiết kế đèn điện tử tần số cao (high-frequency) đã được tạo ra để vượt qua những thách thức này.

Năm 1939 người ta phát hiện ra rằng một hốc hình xuyến làm bằng vật liệu dẫn điện, gọi là *hốc cộng hưởng* (cavity resonator), bao quanh một chùm electron có cường độ dao động có thể lấy power từ chùm tia mà không thực sự chắn chùm tia. Các điện trường và từ trường dao động gắn với chùm tia ”vang” bên trong hốc, theo cách tương tự âm thanh của ô tô chạy qua vang trong một hẻm núi ven đường, cho phép năng lượng tần số vô tuyến (radio-frequency) được truyền từ chùm tia tới một ống dẫn sóng hoặc cáp đồng trục nối với hốc cộng hưởng bằng một vòng ghép. Đèn này được gọi là *đèn ra cảm ứng* (inductive output tube), hay *IOT*:

![](images/p507_2.png)

Hai trong số các nhà nghiên cứu có vai trò then chốt trong việc phát triển ban đầu của IOT, một cặp anh em tên Sigurd và Russell Varian, đã thêm một hốc cộng hưởng thứ hai làm đầu vào tín hiệu cho đèn ra cảm ứng. Hốc cộng hưởng đầu vào này hoạt động như một cặp lưới cảm ứng để lần lượt ”dồn cụm” rồi thả các gói electron xuống khoảng trôi của đèn, để chùm electron gồm các electron di chuyển với vận tốc khác nhau. ”Điều chế vận tốc” này của chùm tia chuyển thành cùng kiểu biến đổi biên độ ở hốc cộng hưởng đầu ra, nơi năng lượng được lấy ra từ chùm tia. Anh em Varian gọi phát minh của họ là *klystron*.

![](images/p508_1.png)

Một phát minh khác của anh em Varian là đèn *klystron phản xạ* (reflex klystron). Trong đèn này, electron phát ra từ cathode được nung đi qua các lưới của hốc về phía tấm đẩy, rồi bị đẩy lại và quay về theo đường cũ (do đó có tên *phản xạ* (reflex)) qua các lưới của hốc. Các dao động tự duy trì (Self-sustaining) sẽ hình thành trong đèn này, với tần số có thể thay đổi bằng cách chỉnh điện áp tấm đẩy. Vì vậy, đèn này hoạt động như một mạch dao động điều khiển bằng điện áp (voltage-controlled).

![](images/p508_2.png)

Là một mạch dao động điều khiển bằng điện áp (voltage-controlled), đèn klystron phản xạ thường được dùng làm ”mạch dao động nội” cho thiết bị radar và máy thu vi ba:

![](images/p509_1.png)

Ban đầu được phát triển như các linh kiện power thấp (low-power) mà đầu ra cần khuếch đại thêm để dùng cho máy phát vô tuyến, thiết kế klystron phản xạ đã được cải tiến tới mức các đèn có thể tự đóng vai trò linh kiện power. Từ đó klystron phản xạ đã bị các linh kiện semiconductor thay thế trong ứng dụng mạch dao động nội, nhưng klystron khuếch đại vẫn tiếp tục được dùng trong các máy phát vô tuyến công suất cao (high-power), tần số cao (high-frequency) và trong các ứng dụng nghiên cứu khoa học.

Có một đèn vi ba thực hiện nhiệm vụ tốt và tiết kiệm chi phí (cost-effectively) tới mức nó vẫn tiếp tục thống trị trong lĩnh vực cạnh tranh của điện tử tiêu dùng: đèn magnetron. Linh kiện này là trái tim của mọi lò vi sóng, tạo ra vài trăm watt năng lượng RF vi ba dùng để hâm nóng thức ăn và đồ uống, và làm việc đó trong những điều kiện khắc nghiệt nhất đối với một chiếc đèn: bật và tắt nguồn vào những thời điểm ngẫu nhiên và trong những khoảng thời gian ngẫu nhiên.

Đèn magnetron đại diện cho một loại đèn hoàn toàn khác so với IOT và klystron. Trong khi các đèn sau dùng chùm electron thẳng, magnetron lái chùm electron theo một quỹ đạo tròn nhờ một từ trường mạnh:

![](images/p510_1.png)

Một lần nữa, các hốc cộng hưởng được dùng làm ”mạch bể” tần số vi ba (microwave-frequency), lấy năng lượng từ chùm electron đi qua bằng cảm ứng. Như mọi linh kiện tần số vi ba (microwave-frequency) dùng hốc cộng hưởng, ít nhất một trong các hốc cộng hưởng được trích bằng một *vòng ghép* (coupling loop): một vòng dây ghép từ cáp đồng trục với cấu trúc cộng hưởng của hốc, cho phép power RF được dẫn ra khỏi đèn tới tải. Trong trường hợp lò vi sóng, power ra được dẫn qua một ống dẫn sóng tới thức ăn hoặc đồ uống cần hâm nóng, các phân tử nước bên trong đóng vai trò các resistor tải nhỏ xíu, tiêu tán năng lượng điện dưới dạng nhiệt.

Nam châm cần cho hoạt động của magnetron không được vẽ trong sơ đồ. Từ thông chạy vuông góc với mặt phẳng của quỹ đạo electron tròn. Nói cách khác, từ góc nhìn đèn vẽ trong sơ đồ, bạn đang nhìn thẳng vào một trong các cực từ.

## 13.12 Đèn so với Semiconductor

Dành cả một chương trong một sách điện tử hiện đại cho thiết kế và chức năng của đèn điện tử có thể có vẻ hơi lạ, khi công nghệ semiconductor gần như đã khiến đèn lỗi thời trong hầu hết mọi ứng dụng. Tuy nhiên, việc khảo sát đèn có giá trị không chỉ vì mục đích lịch sử, mà còn vì các ứng dụng ngách đòi hỏi phải có cụm từ hạn định ”*gần như* mọi ứng dụng” khi nói về sự thống trị của semiconductor.

Trong một số ứng dụng, đèn điện tử không chỉ tiếp tục được dùng trong thực tế, mà còn thực hiện nhiệm vụ của mình tốt hơn bất kỳ linh kiện bán dẫn (solid-state) nào từng được phát minh. Trong một số trường hợp, hiệu năng và độ tin cậy của công nghệ đèn điện tử vượt trội *hơn hẳn*.

Trong các lĩnh vực chuyển mạch công suất cao (high-power), tốc độ cao (high-speed), các đèn chuyên dụng như thyratron hydro và krytron có thể chuyển mạch lượng dòng điện lớn hơn nhiều, nhanh hơn nhiều so với bất kỳ linh kiện semiconductor nào được thiết kế cho tới nay. Các giới hạn về nhiệt và thời gian của vật lý semiconductor đặt ra những hạn chế về khả năng chuyển mạch mà đèn – vốn không hoạt động theo cùng nguyên lý – được miễn trừ.

Trong các ứng dụng máy phát vi ba công suất cao (high-power), chỉ riêng khả năng chịu nhiệt tuyệt vời của đèn cũng đủ bảo đảm sự thống trị của chúng so với semiconductor. Sự dẫn electron qua vật liệu semiconductor bị nhiệt độ ảnh hưởng rất lớn. Sự dẫn electron qua chân không thì không. Do đó, giới hạn nhiệt thực tế của linh kiện semiconductor khá thấp so với của đèn. Việc có thể vận hành đèn ở nhiệt độ cao hơn nhiều so với linh kiện semiconductor tương đương cho phép đèn tiêu tán nhiều năng lượng nhiệt hơn với cùng một diện tích tản nhiệt, điều này làm chúng nhỏ hơn và nhẹ hơn trong các ứng dụng power cao liên tục.

Một ưu điểm rõ rệt khác của đèn so với linh kiện semiconductor trong các ứng dụng công suất cao (high-power) là khả năng tái chế tạo. Khi một đèn lớn hỏng, nó có thể được tháo ra và sửa với chi phí thấp hơn nhiều so với giá mua một đèn mới. Khi một linh kiện semiconductor hỏng, dù lớn hay nhỏ, nhìn chung không có cách nào sửa.

Bức ảnh sau cho thấy mặt trước của một máy phát vô tuyến AM 5 kW từ thập niên 1960. Có thể thấy một trong hai đèn power hiệu ”Eimac” trong một khu vực thụt vào, phía sau cửa kính. Theo kỹ sư của đài đã dẫn đi tham quan cơ sở, chi phí tái chế tạo một đèn như vậy chỉ $800: khá rẻ so với giá một đèn mới, và vẫn khá hợp lý so với giá một linh kiện semiconductor mới tương đương!

![](images/p511_1.png)

Đèn, vì quy trình sản xuất ít phức tạp hơn linh kiện semiconductor, cũng có tiềm năng sản xuất rẻ hơn, dù sản lượng linh kiện semiconductor khổng lồ trên thế giới đã bù trừ phần lớn lợi thế lý thuyết này. Sản xuất semiconductor khá phức tạp, liên quan tới nhiều hoá chất nguy hiểm và đòi hỏi môi trường lắp ráp siêu sạch (super-clean). Về bản chất, đèn không gì hơn thuỷ tinh và kim loại, với một mối bịt chân không. Dung sai vật lý đủ ”lỏng” để cho phép lắp ráp đèn chân không bằng tay (hand-assembly), và công việc lắp ráp không cần thực hiện trong môi trường ”phòng sạch” như cần thiết đối với sản xuất semiconductor.

Một lĩnh vực hiện đại mà đèn điện tử chiếm ưu thế so với linh kiện semiconductor là thị trường bộ khuếch đại âm thanh chuyên nghiệp và cao cấp (high-end), dù điều này một phần do văn hoá âm nhạc. Ví dụ, nhiều người chơi guitar chuyên nghiệp ưa bộ khuếch đại đèn hơn bộ khuếch đại transistor vì kiểu méo đặc trưng do mạch đèn tạo ra. Bộ khuếch đại guitar điện được thiết kế để *tạo ra méo* thay vì tránh méo như trường hợp bộ khuếch đại tái tạo âm thanh (audio-reproduction) (đây là lý do guitar điện có âm thanh khác hẳn guitar thùng), và kiểu méo do bộ khuếch đại tạo ra là vấn đề sở thích cá nhân nhiều ngang với đo lường kỹ thuật. Vì nhạc rock nói riêng ra đời với các tay guitar chơi thiết bị khuếch đại đèn (tube-amplifier), có một mức ”sức hút của đèn” đáng kể vốn có trong chính thể loại này, và sức hút đó thể hiện qua nhu cầu liên tục đối với bộ khuếch đại guitar ”dùng đèn” trong giới guitar rock.

Để minh hoạ thái độ của một số tay guitar, hãy xét câu trích sau lấy từ trang thuật ngữ kỹ thuật của một website về bộ khuếch đại đèn (tube-amplifier) xin được giấu tên:

**Solid State (Bán dẫn):** *Một linh kiện được thiết kế riêng để làm cho bộ khuếch đại guitar nghe dở. So với đèn, các linh kiện này có thể có tuổi thọ rất dài, điều này bảo đảm rằng bộ khuếch đại của bạn sẽ giữ được âm thanh mỏng, vô hồn và rè của nó trong một thời gian dài sắp tới.*

Trong lĩnh vực bộ khuếch đại tái tạo âm thanh (bộ khuếch đại phòng thu âm nhạc và bộ khuếch đại giải trí gia đình), tốt nhất là bộ khuếch đại tái tạo tín hiệu âm nhạc với *càng ít* méo càng tốt. Nghịch lý thay, trái với thị trường bộ khuếch đại guitar nơi méo là một mục tiêu thiết kế, âm thanh cao cấp (high-end) là một lĩnh vực khác mà bộ khuếch đại đèn được người tiêu dùng tiếp tục ưa chuộng. Dù người ta có thể cho rằng yêu cầu kỹ thuật khách quan về độ méo thấp sẽ loại bỏ mọi thiên kiến chủ quan của giới audiophile, người ta sẽ sai hoàn toàn. Thị trường thiết bị khuếch đại ”dùng đèn” cao cấp (high-end) khá biến động, thay đổi nhanh theo xu hướng và mốt, bị chi phối bởi những tuyên bố hết sức chủ quan về âm thanh ”kỳ diệu” từ những người đánh giá hệ thống âm thanh và người bán hàng. Như trong thế giới guitar điện, có không ít sự tôn sùng kiểu giáo phái (cult-like) đối với bộ khuếch đại đèn trong một số giới audiophile. Một ví dụ về sự phi lý này là thiết kế của nhiều bộ khuếch đại siêu cao cấp (ultra-high-end), với khung máy được chế tạo để phô bày các đèn đang hoạt động, dù việc để lộ đèn như vậy rõ ràng làm tăng tác động không mong muốn của *hiệu ứng micro* (microphonics) (thay đổi hiệu năng của đèn do sóng âm làm rung cấu trúc đèn).

Dù vậy, có rất nhiều tài liệu kỹ thuật so sánh đèn với semiconductor cho ứng dụng bộ khuếch đại power âm thanh, đặc biệt trong lĩnh vực phân tích méo. Không ít kỹ sư điện có năng lực ưa các thiết kế bộ khuếch đại đèn hơn transistor, và có thể đưa ra bằng chứng thực nghiệm ủng hộ lựa chọn của mình. Khó khăn chính trong việc định lượng hiệu năng hệ thống âm thanh là đáp ứng không chắc chắn của thính giác con người. *Mọi* bộ khuếch đại đều làm méo tín hiệu vào ở một mức nào đó, đặc biệt khi quá tải, nên câu hỏi là kiểu thiết kế bộ khuếch đại nào làm méo ít nhất. Tuy nhiên, vì thính giác con người rất phi tuyến, con người không cảm nhận mọi kiểu méo âm thanh như nhau, nên một số bộ khuếch đại sẽ nghe ”hay hơn” các bộ khác ngay cả khi phân tích méo định lượng bằng thiết bị điện tử cho thấy mức méo tương tự. Để xác định loại bộ khuếch đại âm thanh nào sẽ làm méo tín hiệu âm nhạc ”ít nhất”, ta phải coi tai và não người là một phần của toàn bộ hệ thống âm học. Vì chưa có model hoàn chỉnh nào cho đáp ứng thính giác con người, việc đánh giá khách quan khó khăn, ở mức tốt nhất. Tuy nhiên, một số nghiên cứu cho thấy kiểu méo đặc trưng của mạch khuếch đại đèn (đặc biệt khi quá tải) ít gây khó chịu hơn méo do transistor tạo ra.

Đèn cũng có ưu điểm rõ rệt là ”trôi” thấp trong một dải điều kiện hoạt động rộng. Không như linh kiện semiconductor, vốn có điện áp hàng rào, tỷ số β, điện trở khối và điện dung tiếp giáp có thể thay đổi đáng kể khi nhiệt độ linh kiện và/hoặc các điều kiện hoạt động khác thay đổi, các đặc tính cơ bản của đèn chân không gần như không đổi trong một dải điều kiện hoạt động rộng, vì các đặc tính đó được quyết định chủ yếu bởi kích thước vật lý của các phần tử cấu trúc của đèn (cathode, (các) lưới, và tấm cực) chứ không phải bởi tương tác của các hạt hạ nguyên tử trong mạng tinh thể.

Đây là một trong những lý do chính khiến các nhà thiết kế bộ khuếch đại bán dẫn (solid-state) thường thiết kế mạch để tối đa hoá hiệu suất power (power-efficiency) ngay cả khi điều đó làm giảm hiệu năng về méo, vì một bộ khuếch đại kém hiệu suất power (power-inefficient) tiêu tán nhiều năng lượng dưới dạng nhiệt thải, và đặc tính transistor có xu hướng thay đổi đáng kể theo nhiệt độ. ”Trôi” do nhiệt độ gây ra (Temperature-induced) khiến khó ổn định điểm ”Q” và các thước đo liên quan tới hiệu năng (performance-related) quan trọng khác trong mạch khuếch đại. Đáng tiếc là hiệu suất power và độ méo thấp có vẻ là các mục tiêu thiết kế loại trừ lẫn nhau.

Ví dụ, các mạch khuếch đại âm thanh lớp A thường có mức méo rất thấp, nhưng rất lãng phí power, nghĩa là sẽ khó thiết kế một bộ khuếch đại lớp A bán dẫn (solid-state) với định mức power đáng kể nào do sự trôi đặc tính transistor kéo theo. Vì vậy, hầu hết các nhà thiết kế bộ khuếch đại âm thanh bán dẫn (solid-state) chọn cấu hình mạch lớp B để có hiệu suất cao hơn, dù các thiết kế lớp B nổi tiếng là tạo ra một kiểu méo gọi là *méo giao chéo* (crossover distortion). Tuy nhiên, với đèn thì dễ thiết kế một mạch khuếch đại âm thanh lớp A ổn định vì đèn không bị ảnh hưởng xấu nhiều bởi những thay đổi nhiệt độ xảy ra trong một cấu hình mạch kém hiệu suất power (power-inefficient) như vậy.

Tuy nhiên, các tham số hiệu năng của đèn có xu hướng ”trôi” nhiều hơn linh kiện semiconductor khi đo trong thời gian dài (nhiều năm). Một cơ chế chính của sự ”lão hoá” đèn có vẻ là rò chân không: khi không khí lọt vào bên trong đèn chân không, các đặc tính điện của nó bị thay đổi không thể đảo ngược. Chính hiện tượng này là một nguyên nhân chính khiến đèn hỏng, hay lý do đèn thường không bền bằng các linh kiện bán dẫn (solid-state) tương ứng. Tuy nhiên, khi chân không trong đèn được duy trì ở mức cao, có thể đạt hiệu năng và tuổi thọ tuyệt vời. Một ví dụ là một đèn klystron (dùng để tạo sóng vô tuyến tần số cao (high-frequency) dùng trong hệ thống radar) đã hoạt động được 240,000 giờ (được Robert S. Symons thuộc Litton Electron Devices Division trích dẫn trong bài báo giàu thông tin của ông, ”Tubes: Still vital after all these years”, đăng trên số tháng 4 năm 1998 của tạp chí *IEEE Spectrum*).

Nếu không vì gì khác, thì sự căng thẳng giữa các audiophile về đèn so với semiconductor đã thúc đẩy một mức độ thử nghiệm và đổi mới kỹ thuật đáng kể, là một nguồn tài nguyên tuyệt vời cho những ai muốn tự học lý thuyết bộ khuếch đại. Nhìn rộng hơn, tính linh hoạt của công nghệ đèn điện tử (các cấu hình vật lý khác nhau, nhiều lưới điều khiển) gợi ý tiềm năng cho các thiết kế mạch đa dạng hơn nhiều so với khả năng khi dùng semiconductor. Vì lý do này và các lý do khác, đèn điện tử sẽ không bao giờ ”lỗi thời”, mà sẽ tiếp tục phục vụ trong các vai trò ngách, và thúc đẩy đổi mới cho những kỹ sư điện tử, nhà phát minh và người chơi điện tử không muốn để tư duy của mình bị quy ước bóp nghẹt.
