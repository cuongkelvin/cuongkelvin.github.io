# Thí nghiệm 8: Bộ dao động relay

Khi bạn dùng test lead kẹp cá sấu trong các thí nghiệm trước, chúng có hai ưu điểm lớn: bạn có thể lắp mạch nhanh, và bạn có thể dễ dàng nhìn thấy các kết nối.

Tuy nhiên, sớm muộn gì bạn cũng phải làm quen với thiết bị thử nghiệm mạch được dùng rộng rãi nhất: *solderless breadboard*, như chiếc ở Hình 6-10.

Từ lâu, vào những năm 1940, mạch được thử nghiệm trên một tấm đế gỗ trông thực sự như thể có thể dùng để thái bánh mì (bread). Dây và linh kiện được đóng đinh, đóng ghim hoặc bắt vít vào nó, vì làm vậy dễ hơn phương án khác là gắn chúng lên các tấm kim loại. Hãy nhớ, hồi đó nhựa hầu như chưa tồn tại. (Một thế giới không có nhựa—bạn có tưởng tượng nổi không?)

Ngày nay solderless breadboard là một tấm nhỏ cỡ khoảng 2” x 7”, và dày không quá 0.5”. Đây là cách lắp mạch nhanh hơn nhiều so với đóng đinh nó lên một tấm gỗ, nhưng nó có một nhược điểm: Nó tạo ra các kết nối bên trong giữa các linh kiện mà không thể nhìn thấy và khó hình dung. Tôi sẽ cố giúp bạn xử lý điều đó.

Trước tiên tôi nghĩ bạn nên bắt tay ngay vào lắp một mạch, đưa thí nghiệm relay trước đó tiến thêm một bước.

**Bạn sẽ cần:**

- Pin 9V (1).

- Connector pin (tuỳ chọn) (1).

- Breadboard (1).

- Relay DPDT 9VDC (1)

- LED đỏ thông dụng (2).

- Tactile switch (2).

- Resistor, 100 ohm (1), 470 ohm (1), 1K (2).

- Electrolytic capacitor, 100µF (1), 1,000µF (1).

- Ceramic capacitor, 1µF (1).

- Kìm, kìm cắt dây, kìm tuốt dây (mỗi loại 1).

- Hookup wire, ít nhất hai màu, mỗi màu khoảng 6”.

## Làm jumper

Để lắp mạch trên breadboard, bạn sẽ cần các jumper như những chiếc tôi minh họa trong Hình 6-14. Bước đầu tiên là tự làm vài chiếc.

Kẹp một đoạn hookup wire giữa các khấc có kích thước phù hợp (appropriate-sized) trên kìm tuốt dây, như trong Hình 8-1. Dây của bạn nên là 22 gauge, và nếu bạn đã mua kìm tuốt phù hợp, một cặp khấc trên lưỡi kìm sẽ được đánh dấu “22.” Các khấc có kích thước vừa đúng để cắn vào lớp cách điện bằng nhựa mà không cắt lõi đồng bên trong.

![](images/fig141.png)

*Hình 8-1. Tuốt lớp cách điện ở đầu một đoạn dây.*

Ở Bước 2, sau khi bóp kìm tuốt dây, bạn kéo kìm lên trong khi kéo dây xuống, như các mũi tên trong hình chỉ ra.

Giờ bạn đã biết cách bóc lớp cách điện, tôi sẽ gợi ý cách dễ nhất để làm jumper có kích thước cụ thể. Các bước được cho trong Hình 8-2. Trước tiên, bóc vài inch lớp cách điện và vứt đi. Thứ hai, đo dọc theo phần cách điện còn lại một khoảng bằng chiều dài jumper bạn muốn làm. Hãy nhớ, các lỗ trên breadboard cách nhau 0.1”.

Tôi tình cờ biết rằng bạn sẽ cần vài jumper đỏ và xanh dương dài 1/2”. Một cặp sẽ cấp dòng điện cho breadboard từ pin, và hai cặp nữa sẽ được dùng trên chính board. Với điều này, khoảng cách có nhãn “X” trong Hình 8-2 nên là 1/2”, và bạn sẽ cần ba jumper đỏ và ba jumper xanh dương.

![](images/fig142.png)

*Hình 8-2. Cách làm jumper.*

## Đưa nguồn vào

*Bus* là một dây dẫn điện mang nguồn đến một số linh kiện. Bạn cấp nguồn ở một đầu bus, và các linh kiện lấy điện từ nó.

Breadboard của bạn có một cặp bus ở mỗi bên, nằm chìm trong lớp nhựa. Tất cả các bus giống hệt nhau về mặt vật lý, nhưng được đánh dấu bên ngoài bằng sọc đỏ và xanh dương để nhắc bạn dùng bus nào cho nguồn dương và nguồn âm. Mọi sơ đồ breadboard của tôi sẽ có sọc đỏ ở ngoài cùng bên trái, nên bạn nên tập thói quen dùng breadboard theo hướng đó.

Ban đầu tôi sẽ chỉ dùng một bus trong mỗi cặp, vì tôi sẽ không tạo kết nối phức tạp. Bạn cần cấp nguồn dương cho bus đỏ far-left và nguồn âm cho bus xanh far-right. Một cách làm được cho trong Hình 8-3, nơi các jumper đã được cắm vào board và được xoay một phần tư vòng (quarter-twist) để test lead kẹp cá sấu dễ dàng nối chúng với pin.

Một lựa chọn khác được cho trong Hình 8-4, nếu bạn tình cờ có connector pin với dây đầu trần. Bạn có thể cắm thẳng hai đầu dây vào breadboard—có vẻ là một lựa chọn dễ dàng, chỉ có điều đầu dây rất mảnh, và có thể khó cắm. Hơn nữa, chúng sẽ không chắc chắn bằng hookup wire 22-gauge, và có thể tuột ra vào lúc bạn ít mong muốn nhất. Cá nhân tôi thích dùng test lead như trong Hình 8-3.

![](images/fig143.png)

*Hình 8-3. Cấp nguồn cho board bằng test lead và jumper.*

## Board đầu tiên

Tôi tin rằng sơ đồ rõ ràng hơn ảnh chụp khi minh họa bố trí breadboard, nên tôi sẽ dùng sơ đồ trong suốt cuốn sách, và Hình 8-5 cho thấy một số linh kiện mà bạn sẽ thấy. Bạn chưa gặp hầu hết chúng, nhưng bạn có thể quay lại hình này để tra cứu.

Đây là vài điều quan trọng cần nhớ về các ký hiệu hình ảnh:

- Chân bị che khuất. Khi một linh kiện có chân bên dưới mà tôi không thể thể hiện dễ dàng, tôi sẽ đánh dấu vị trí của chúng bằng các chấm hồng viền trắng. Bạn có thể thấy chúng ở tactile switch (pushbutton), slide switch, trimmer và relay.

- Nhiều linh kiện được vẽ theo phối cảnh, nhìn hơi nghiêng từ một bên, để trông thực tế hơn. Khi bạn cắm chúng vào breadboard, chúng thực ra sẽ nằm sát mặt board và đứng thẳng.

- Tôi sẽ thêm dấu cộng cho mỗi LED bên cạnh lead dài, dương của nó, còn mỗi electrolytic capacitor sẽ có dấu trừ để nhắc bạn tìm các ký hiệu trừ in ở phía đó trên vỏ nhôm của nó. (Tôi sẽ giới thiệu capacitor ở phần sau của thí nghiệm này.) Đầu âm của diode sẽ được nhà sản xuất đánh dấu theo cách nào đó, nhưng tôi sẽ thêm dấu trừ cho chắc. Nếu bạn thắc mắc, loại diode này ra đời trước loại mà giờ bạn biết là LED.

![](images/fig144.png)

*Hình 8-4. Cấp nguồn cho board bằng connector pin.*

- Tôi vẽ hình nhìn xuyên thấu x-ray các tiếp điểm bên trong relay, để nhắc bạn cách nó hoạt động.

Trong Hình 8-6 mạch dùng cùng relay bạn đã dùng trong Thí nghiệm 7. Thật tiện là hai hàng chân cách nhau 0.3”, cho phép bạn cắm chúng ngang qua rãnh chạy dọc giữa breadboard. Bạn cũng sẽ nhận ra một resistor được ghi là 470 ohm, và hai LED đỏ. Pushbutton là một tactile switch có chân cách nhau 0.2”, nên chúng cắm vừa vặn vào board.

![](images/fig145.png)

*Hình 8-5. Các linh kiện sẽ được lắp trên breadboard, bây giờ và về sau.*

Lưu ý rằng hai dây đỏ, bên trái, và hai dây xanh dương, bên phải, là các jumper đã được cắm vào board.

- Một lưu ý về cách trình bày: Trong sơ đồ breadboard, bất cứ khi nào tôi ghi giá trị của một linh kiện, nó sẽ nằm trong một hình oval xanh nhạt, để bạn có thể dễ dàng phân biệt với mẫu lỗ trên board. Tôi sẽ không thêm hình oval xanh trong schematic, vì không cần thiết.

Giờ hãy cấp nguồn, và LED left-hand sẽ sáng. Ấn tactile switch (pushbutton ở bottom-left), và LED left-hand tắt, trong khi LED right-hand sáng lên. Đó là mạch đầu tiên của bạn trên breadboard. Giờ bạn cần hiểu các kết nối bên trong board làm cho nó hoạt động.

## Bên trong board

Trong Hình 8-7, ở trang sau, tôi đã vẽ các dải ẩn tạo kết nối, với những chấm nhỏ cho biết chỗ mỗi lead của linh kiện có thể tiếp xúc.

![](images/fig146.png)

*Hình 8-6. Mạch breadboard đầu tiên.*

- Bất cứ khi nào bạn gặp khó khăn khi lắp một linh kiện vào mạch theo cách tôi vẽ, bạn có thể dời nó sang trái hoặc phải một ô trên breadboard (nếu còn chỗ), vì các lead vẫn tiếp xúc với cùng các dải ngang bên trong board.

![](images/fig147.png)

*Hình 8-7. Các kết nối bên trong breadboard.*

Bạn sẽ để ý rằng mỗi bus có một chỗ ngắt. Một số board có đặc điểm này, số khác thì không. Mục đích của nó là cho phép bạn dùng hai nguồn khác nhau, một cho nửa trên của board và một ở nửa dưới. Trong thực tế bạn ít khi làm vậy, và các chỗ ngắt trên bus gây phiền toái, vì bạn có thể quên rằng chúng ở đó. Khi bạn lắp một mạch kéo dài xuống board, và thấy mất nguồn một cách bí ẩn quanh khoảng giữa, bạn có thể nhận ra rằng mình quên thêm jumper bắc qua chỗ hở trên bus.

![](images/fig148.png)

*Hình 8-8. Khi board có chỗ hở ở giữa các bus, hãy thêm jumper như trong hình.*

Để biết board của bạn có chỗ hở trên mỗi bus hay không, hãy cắm một jumper ở mỗi đầu, để hở đầu của chúng, và dùng meter kiểm tra thông mạch giữa chúng. Nếu cần, hãy thêm jumper bắc qua chỗ hở trên bus trước khi bắt đầu lắp mạch. Hình 8-8 cho thấy phần giữa của một board đã thêm jumper.

![](images/fig149.png)

*Hình 8-9. Các kết nối giữa linh kiện trong mạch relay. Các dải không được nối đã được tô tối.*

## Mạch relay, lộ diện

Tôi hy vọng Hình 8-9 sẽ giúp giải thích cách mạch relay hoạt động, vì nó cho thấy cách các linh kiện được nối với nhau bằng các dải bên trong board. Tôi đã tô tối các dải không nối linh kiện nào và không làm gì cả. Bạn có thể hình dung dòng điện đi theo một đường zigzag, bắt đầu từ bus dương, đi qua các tiếp điểm relay, một LED, và resistor 470-ohm, cuối cùng tới bus âm. Điện trở của các dải thấp đến mức chiều dài đường đi không quan trọng.

Giờ hãy nhìn schematic của cùng mạch đó trong Hình 8-10. Tôi đã sắp xếp nó để giống breadboard nhất có thể. Dần dần tôi sẽ dựa nhiều hơn vào schematic, và sẽ chỉ đưa sơ đồ breadboard cho các mạch lớn hơn.

Bạn có thể thấy dòng điện từ bus dương được nối với LED left-hand qua các tiếp điểm relay, dù tactile switch chưa cấp điện cho relay. Các tiếp điểm ở trạng thái nghỉ tại vị trí này.

Ngoài việc tô màu dây để cho biết dây nào xấp xỉ 9V và dây nào xấp xỉ 0V, tôi tô màu các LED để gợi ý chiếc nào sáng và chiếc nào tối. Các dây giữa LED và resistor màu đen, vì điện áp sẽ ở đâu đó giữa 0V và 9V, nhưng tôi không biết giá trị chính xác.

Giờ hãy nhìn Hình 8-11, và bạn thấy coil relay nhận nguồn và kích hoạt switch, khiến LED kia sáng lên.

Nếu bạn thắc mắc tại sao chỉ có một resistor 470-ohm bảo vệ hai LED, đó là vì các LED chỉ sáng lần lượt từng chiếc (one-at-a-time).

## Làm cho nó kêu rè rè

Bước tiếp theo là sửa mạch để nó thú vị hơn. Hãy nhìn schematic mới trong Hình 8-12, và so sánh với phiên bản trước trong Hình 8-10. Bạn có nhận ra điểm khác không? Trong phiên bản mới, dòng điện từ bus phải vòng qua các tiếp điểm bên trong relay trước khi tới nút bấm, nút có thể cấp điện cho coil.

![](images/fig150.png)

*Hình 8-10. Schematic của mạch relay.*

![](images/fig151.png)

*Hình 8-11. Relay khi được cấp nguồn.*

![](images/fig152.png)

*Hình 8-12. Schematic đã sửa.*

Điều này sẽ có tác dụng gì? Hãy thử, và bạn sẽ thấy relay phát ra tiếng rè rè. (Nếu thính giác của bạn không tốt, hãy chạm vào relay để cảm nhận nó rung.)

Cùng mạch đó được cho trong Hình 8-13. Jumper đỏ giờ cấp nguồn cho cực của relay. Nó đi qua các tiếp điểm relay đang nghỉ, ra qua chân và xuống dọc jumper xanh lá mới mà tôi đã thêm. Jumper này cấp điện cho tactile switch. Giờ khi bạn ấn nút, relay di chuyển các tiếp điểm—nhưng khoan! Khi các tiếp điểm mở, chúng cắt nguồn đến nút bấm, nên coil relay không còn được cấp điện nữa, và các tiếp điểm lại trở về trạng thái nghỉ. Việc này nối lại nguồn, nên các tiếp điểm lại mở—và chu trình cứ lặp đi lặp lại. Relay đang rung qua lại giữa hai trạng thái của nó.

Vì bạn đang dùng relay nhỏ, nó bật tắt khá nhanh. Thực ra, nó rung có lẽ 50 lần mỗi giây (quá nhanh để các LED thể hiện được chuyện gì đang xảy ra).

Khi bạn ép relay hoạt động như thế này, nó dễ tự cháy hoặc làm hỏng tiếp điểm—nên đừng giữ pushbutton lâu. Để mạch bớt tự huỷ (self-destructive), tôi muốn mọi thứ diễn ra chậm hơn, và tôi sẽ đạt được điều này bằng cách dùng một *capacitor*.

![](images/fig153.png)

*Hình 8-13. Phiên bản breadboard của schematic đã cho ở Hình 8-12.*

## Thêm capacitance

Xem sơ đồ breadboard trong Hình 8-14, bạn sẽ thấy tôi đã thêm một linh kiện mới ở dưới cùng. Đây là một capacitor *electrolytic* có giá trị 1,000µF, đọc là “một nghìn microfarad.” Tôi sẽ giải thích các thuật ngữ này ngay sau đây, sau khi bạn thấy capacitor làm gì.

Hãy chắc chắn cắm nó đúng chiều, với lead âm hướng về đầu trên của breadboard. Đầu dưới của capacitor nối qua một jumper vàng tới phía bên kia của coil, và trong cấu hình này ta nói rằng capacitor được đấu *ngang qua* (across) coil.

Nếu capacitor của bạn có lead dài, chúng có thể với ngang qua các chân coil của relay mà không cần jumper vàng.

Giờ khi bạn giữ nút, relay sẽ kêu tách tách ngắt quãng thay vì rè rè, và các LED sẽ nhấp nháy luân phiên.

Capacitor giống như một viên pin sạc tí hon, nhưng nó tích được điện áp trong một phần nhỏ của giây, trước cả khi relay kịp mở cặp tiếp điểm dưới. Rồi, khi các tiếp điểm mở, capacitor nhả năng lượng của nó cho relay (và cho LED left-hand) để giữ coil relay được cấp điện thêm một lúc.

![](images/fig154.png)

*Hình 8-14. Một capacitor 1,000µF đã được thêm vào mạch trong Hình 8-13.*

Ban đầu capacitor lấy năng lượng từ mạch, rồi trả lại. Trong quá trình này, capacitor đang *nạp* (charging) và *xả* (discharging).

![](images/fig155.png)

*Hình 8-15. Một mạch cho thấy việc nạp và xả của capacitor.*

## Tích trữ điện tích

Để hiểu rõ hơn điều gì thực sự đang diễn ra bên trong capacitor, hãy lắp một mạch mới như trong Hình 8- 15. Hãy để ý rằng capacitor đã được xoay lại với phía âm giờ hướng về đầu dưới của breadboard.

Trước tiên hãy ấn nút dưới trong một giây. Nút này được nối qua board và một resistor 100-ohm, ngang qua hai lead của capacitor. Khi bạn giữ nút, mọi điện tích ở một phía của capacitor sẽ trung hoà điện tích ở phía kia, nên bạn đưa nó về không.

Nếu bạn thắc mắc tại sao cần resistor, đó là để bảo vệ các tiếp điểm trong tactile switch khỏi dòng điện tăng vọt đột ngột, vì chúng chỉ được định mức 50mA.

Thả nút dưới ra. Giờ hãy giữ nút trên, và LED sáng lên từ từ; thả nút ra và LED mờ dần. Hãy hình dung đường đi của dòng điện, và bạn sẽ thấy rằng khi bạn ấn nút trên, nguồn đi qua một resistor 1K tới lead trên của capacitor. Capacitor có điện trở trong thấp đến mức khi bắt đầu nạp, nó hút dòng điện—nhưng khi điện áp trên capacitor tăng lên, LED cùng chia sẻ điện áp đó, vì dây dẫn bên trong breadboard truyền nó đi. Tất cả diễn ra tương đối chậm, vì resistor 1K hạn chế dòng điện.

![](images/fig156.png)

*Hình 8-16. Phiên bản schematic của mạch bên trái trong Hình 8-15.*

- Một resistor mắc nối tiếp làm capacitor nạp chậm hơn.

Chạm vào nút dưới một lần nữa, và LED tắt rất nhanh, vì điện tích trên capacitor ưu tiên xả xuống ground qua resistor 100-ohm thay vì qua LED.

Bạn có thể thấy cùng mạch đó được vẽ lại thành schematic trong Hình 8-16, có một ký hiệu mới mà tôi dùng để biểu diễn capacitor.

Bạn cũng có thể thấy hình nhìn xuyên thấu x-ray của mạch trên breadboard trong Hình 8-17 ở trang sau.

![](images/fig157.png)

*Hình 8-17. Hình nhìn xuyên thấu x-ray của Hình 8-15.*

Đây là vài bài học rút ra (take-home) từ mạch rất đơn giản này.

- Capacitor phải có lead dưới nối ground, nếu không mạch sẽ không hoạt động. Bạn có thể tự kiểm chứng điều này bằng cách tháo jumper xanh dương ở giữa board.

- Khi một resistor và một capacitor mắc nối tiếp, tổ hợp đó được gọi là *RC network* (viết tắt của mạng “resistor-capacitor”).

- Một resistor trị số cao hơn (higher-value) trong RC network sẽ làm capacitor nạp chậm hơn. Bạn có thể tự thử. Thay một trong hai resistor 1K bằng một resistor trị số cao hơn (higher-value).

- Một capacitor trị số cao hơn (higher-value) trong RC network sẽ nạp chậm hơn. Nếu bạn không có capacitor nào lớn hơn 1,000µF, hãy thay bằng một chiếc nhỏ hơn và xem LED có sáng lên và mờ đi nhanh hơn không.

- Capacitor loại bạn đang dùng có thể chứa hai dải lá nhôm rất mỏng cuộn lại với nhau, mỗi dải gắn với một lead của capacitor. Các dải lá này thường được gọi là *bản cực* (plate), vì các capacitor rất đời đầu đúng là gồm hai tấm kim loại với một khe hở nhỏ giữa chúng.

- Khi một bản cực có điện áp dương, nó hút điện áp âm đến bản cực kia, đó là lý do lead dưới của capacitor trong mạch này phải nối ground. Các dây xanh dương cung cấp nguồn electron.

Khái niệm các điện tích trái dấu hút nhau bên trong capacitor được cho trong Hình 8-18.

- Capacitor giữ điện tích sau khi bạn ngắt nó khỏi mạch, nhưng lớp cách điện bên trong nó không hoàn hảo, và cho phép điện tích rò rỉ dần giữa hai bản cực.

![](images/fig158.png)

*Hình 8-18. Bốn ảnh chụp nhanh minh họa quá trình capacitor tích điện tích.*

## Cơ bản về farad

Khả năng tích trữ của capacitor được đo bằng farad, ký hiệu là chữ hoa F. Thuật ngữ này được đặt theo tên Michael Faraday, một nhân vật khác trong hàng ngũ những nhà tiên phong lừng danh về điện.

Capacitor lớn có giá trị tính bằng farad khó làm và đắt, nhưng may mắn là trong điện tử hiện đại chúng ta ít cần đến chúng. Các mạch thường chứa capacitor được định mức bằng microfarad, nanofarad và picofarad. Đi từ đơn vị nhỏ nhất đến lớn nhất:

```
1,000 picofarads (pF) = 1 nanofarad (nF)
1,000 nanofarads (nF) = 1 microfarad (µF)
1,000,000 microfarads (µF) = 1 farad (F)
```

Xem Hình 8-19.

Thế còn millifarad? Chúng có tồn tại không? Lẽ ra phải có, đúng không? Rốt cuộc chúng ta có milliamp và millivolt. Liệu có 1,000 microfarad trong một millifarad, và 1,000 millifarad trong một farad không?

Câu trả lời cho tất cả những câu hỏi này là “có”, và từ viết tắt mF có được dùng, nhưng không thường xuyên. Một lý do có thể là “mF” quá dễ gây nhầm lẫn, vì người ta có thể đọc nhầm nó thành “microfarad.” Bạn sẽ ít khi gặp “mF”.

![](images/fig159.png)

*Hình 8-19. Bảng quy đổi các đơn vị capacitance.*

Capacitor thường dùng trong các mạch điện tử nhỏ có lẽ nằm trong khoảng từ 0.1nF (tức 0.0001µF) đến 1,000µF. Capacitor trị số thấp (Lower-value) có xu hướng dùng cùng các hệ số two-digit mà tôi đã mô tả cho giá trị resistor: 1.0, 1.5, 2.2, 3.3, 4.7 và 6.8.

Bạn cần làm quen với ý nghĩa của picofarad, nanofarad và microfarad. Để đổi một giá trị từ pF sang nF, dời dấu thập phân sang trái ba chỗ. Để đổi nF sang µF, dời dấu thập phân sang trái thêm ba chỗ nữa.

Để đổi một giá trị từ µF sang nF, thêm ba số không. Để đổi nF sang pF, thêm ba số không nữa. Bạn có thể thấy điều này trong Hình 8-19.

## Tra cứu về capacitor

Đây là vài chi tiết mà bạn có thể muốn tra lại sau này.

Có nhiều loại capacitor, nhưng hai loại phổ biến nhất là *ceramic* và *electrolytic*, cả hai sẽ được dùng trong suốt cuốn sách này.

*Ceramic capacitor* thường trông như những chiếc đĩa nhỏ hoặc những khối tròn nhỏ, như chiếc bên phải trong Hình 6-25. Chúng thường, nhưng không phải luôn luôn, có màu be hoặc xanh dương, và được dùng phổ biến nhất ở các giá trị nhỏ dưới 1µF. Chúng không có cực tính; bạn có thể nối chúng theo chiều nào cũng được.

*Electrolytic capacitor* có hình như những lon thiếc thu nhỏ, bọc trong lớp màng nhựa mỏng màu bất kỳ, như chiếc bên trái trong Hình 6-25. Chúng được dùng phổ biến nhất ở giá trị trên 1µF, nơi chúng trở nên rẻ hơn ceramic. Chúng có cực tính và phải được nối đúng chiều. Phía âm được đánh dấu trên vỏ lon, và lead âm hầu như luôn ngắn hơn lead dương.

![](images/fig160.png)

*Hình 8-20. Ký hiệu schematic của capacitor. Xem chi tiết trong bài.*

Ký hiệu schematic của capacitor có hai biến thể đáng chú ý, được cho trong Hình 8-20. Ký hiệu có hai vạch thẳng được dùng chung cho mọi capacitor, và bạn có thể coi các vạch biểu diễn các bản cực bên trong nó. Biến thể bên phải, có một vạch cong, chỉ được dùng để biểu diễn capacitor có cực tính, và phía cong là phía âm. Tôi sẽ luôn thêm dấu cộng với ký hiệu này, nhưng bạn sẽ thấy những schematic mà người ta không buồn làm vậy. Bạn cũng sẽ thấy những schematic mà người ta dùng ký hiệu chung hai bản cực thẳng trong khi thực tế bạn có khả năng sẽ dùng electrolytic capacitor, và bạn phải tự tìm ra phía nào có khả năng “dương hơn” phía kia.

Đây là một quy tắc chung về thay thế capacitor:

- Vì ceramic capacitor có thể nối chiều nào cũng được, bạn luôn có thể dùng nó thay cho electrolytic capacitor.

- Nếu một mạch được thiết kế sao cho dòng điện có thể chạy theo cả hai chiều qua một capacitor, bạn nên tránh dùng electrolytic capacitor.

- Có loại electrolytic capacitor không phân cực (Non-polarized), nhưng ít khi được dùng. Thực ra chúng gồm hai electrolytic thông thường mắc nối tiếp, với cực tính ngược nhau.

Nếu nhìn lại schematic trong Hình 8-16, bạn sẽ thấy rất rõ phía nào của capacitor sẽ dương hơn phía kia, vì một phía được nối trực tiếp với negative ground. Tôi sẽ nhắc đến vấn đề cực tính ở bất kỳ chỗ nào cần làm rõ trong các mạch suốt cuốn sách.

## Chặn DC

Bạn đã thấy rằng capacitor có thể tích trữ và nhả điện tích. Nhưng điều này không giống với việc cho dòng điện đi qua. Thực ra, capacitor sẽ chặn dòng DC—nói chung là vậy—vì các bản cực bên trong nó không chạm nhau.

Bạn có thể làm một thí nghiệm rất đơn giản để kiểm tra điều này. Đặt meter đo mA, và mắc nó nối tiếp với một resistor 10K và một ceramic capacitor 1uF. Đặt 9V từ đầu này đến đầu kia của chuỗi nối tiếp, và bạn sẽ đo được không có dòng điện nào chạy qua. Rút capacitor ra và cắm lại theo chiều ngược lại. Bạn vẫn sẽ không thấy dòng điện nào. Ceramic capacitor không có cực tính.

Bạn có thể thử điều tương tự với một electrolytic capacitor 100uF. Mắc nó nối tiếp với resistor 10K và meter, và khi cực tính của capacitor đúng, dòng điện mà meter đo được sẽ giảm dần về gần không, vì capacitor chặn dòng điện. Giờ hãy xoay ngược capacitor, và meter sẽ cho thấy capacitor đang cho một ít dòng điện đi qua.

- Electrolytic capacitor chặn dòng DC khi được dùng đúng, nhưng nếu bạn dùng nó ngược chiều, nó có điện trở tương đối nhỏ.

Chuyện gì sẽ xảy ra nếu bạn bỏ meter ra và đặt dòng điện trực tiếp vào capacitor, sai cực tính, và không có resistor 10K mắc nối tiếp để bảo vệ nó?

Tôi không nghĩ đây là một ý hay. Bạn sẽ làm hỏng capacitor vĩnh viễn, và thực tế nó có thể nóng đủ mức, đủ nhanh, để nổ tung.

Electrolytic không phải là loại capacitor duy nhất đòi hỏi bạn chú ý cực tính. Ví dụ, tantalum capacitor rất kén về việc lắp đúng chiều. Bạn phải cẩn thận với chúng, nhớ rằng cực tính của chúng được đánh dấu bằng một dấu cộng nhỏ đến mức một số người có thể không để ý. Ví dụ như những người như tôi.

Hình 8-21 cho thấy chuyện gì đã xảy ra sau khi tôi nối ngược một tantalum capacitor vào một nguồn có thể cấp dòng điện đáng kể. Sau khoảng mười giây, capacitor nổ bung như một quả pháo hoa tí hon và văng ra những mảnh nhỏ đang cháy, vài mảnh cháy xuyên vào breadboard. Vậy đó—bài học đã rõ. Hãy chú ý cực tính!

![](images/fig161.png)

*Hình 8-21. Breadboard bị cháy sém bởi một tantalum capacitor phát nổ.*

## Michael Faraday và capacitor

Farad được đặt theo tên Michael Faraday, người đã khám phá ra rằng khi có hai tấm kim loại song song với nhau và rất gần nhau, điện tích đặt vào một tấm có xu hướng hút điện tích trái dấu đến tấm kia. Faraday là nhà hoá học và vật lý người Anh sống từ 1791 đến 1867, và bạn có thể thấy ông trong Hình 8-22.

Dù Faraday tương đối ít học và biết rất ít về toán học, ông có cơ hội học về khoa học nhờ đọc nhiều loại sách trong bảy năm làm thợ học việc đóng sách. Hơn nữa, ông sống vào thời mà những thí nghiệm tương đối đơn giản có thể tiết lộ các tính chất cơ bản của điện. Ông đã có những khám phá lớn, kể cả cảm ứng điện từ, dẫn đến sự phát triển của motor điện. Ông cũng khám phá ra rằng từ tính có thể ảnh hưởng đến tia sáng.

Công trình của ông mang lại cho ông nhiều vinh dự, và chân dung ông được in trên tờ tiền giấy Anh mệnh giá 20 bảng Anh, từ 1991 đến 2001.

![](images/fig162.png)

*Hình 8-22. Michael Faraday, người được lấy tên đặt cho đơn vị Farad.*

## Đọc electrolytic capacitor

Electrolytic capacitor có in giá trị trên thân, cùng với điện áp làm việc, là mức tối đa mà capacitor chịu được một cách đáng tin cậy. Điều này quan trọng, vì lớp cách điện bên trong capacitor rất mỏng và có thể bị đánh thủng nếu chịu điện áp quá mức.

![](images/fig163.png)

*Hình 8-23. Ceramic capacitor hiện đại rất nhỏ và thường có hình tròn. Các vạch chia thang đo cách nhau 0.1".*

Tuy nhiên, capacitor luôn có thể được dùng với điện áp thấp hơn điện áp làm việc định mức của nó.

Thật sao? Câu này có giới hạn nào không? Giả sử bạn có một capacitor định mức 250V—bạn có thể dùng nó trong mạch có nguồn 5V không? Có, bạn có thể. Định mức điện áp cao hơn chỉ có nghĩa là capacitor có lẽ sẽ to hơn về kích thước và đắt hơn. Nó vẫn hoạt động ở điện áp thấp hơn.

## Đọc ceramic capacitor

Ceramic capacitor hiện đại có thể chứa nhiều bản cực xếp xen kẽ có kích thước siêu nhỏ. Một số ceramic capacitor được cho trong Hình 8-23. Từ trái sang phải, chúng là 56pF, 22pF và 100,000pF (0.1 microfarad). Thang đo ở trên cùng có các khoảng chia 0.1”.

Hồi thế kỷ hai mươi, disc capacitor phổ biến hơn, chứa hai đĩa phẳng làm bản cực. Hai ví dụ được cho trong Hình 8-24. Trái: 1,500pF (1.5nF). Phải: 47pF với dung sai 20%, định mức 1kV. Thang đo ở trên cùng có các khoảng chia 0.2”.

Như bạn có thể thấy, ceramic capacitor thường có in một mã trên thân. Đây là cách đọc nó:

**Hai chữ số đầu: Phần đầu của giá trị**

capacitor.

**Chữ số thứ ba: Số lượng số không theo sau.**

Ngoài ra, có thể có một chữ cái ở cuối, cho biết dung sai của capacitor. Các ví dụ bạn có khả năng gặp được liệt kê ở trang sau.

![](images/fig164.png)

*Hình 8-24. Hai ceramic disc capacitor kiểu cũ (old-school). Các vạch chia thang đo cách nhau 0.2".*

`J` nghĩa là 5%

`K` nghĩa là 10%

`L` nghĩa là 15%

`M` nghĩa là 20%

Cặp số đầu tiên luôn tính bằng picofarad, nên nếu bạn có một ceramic capacitor in 473M, giá trị sẽ là 47,000pF (47 theo sau là ba số không) với dung sai 20%.

Hãy nhớ cách đổi từ đơn vị nhỏ sang đơn vị lớn hơn bằng cách dời dấu thập phân sang trái ba chỗ: 47,000 pF tương đương 47nF, cũng chính là 0.047µF.

Đây là một ví dụ khác. Giả sử bạn có một ceramic capacitor ghi là 685K. Giá trị sẽ là 68 theo sau là 5 số không, tức 6,800,000pF. Đó là 6,800nF, hay 6.8µF—một giá trị cao bất thường cho ceramic capacitor, nhưng chúng có tồn tại. Còn chữ K thì không có nghĩa là kilo của bất cứ thứ gì (kilo-anything). Trên ceramic capacitor, nó có nghĩa là dung sai 10%, trừ khi nó được dùng riêng và theo sau là chữ V để chỉ “kilovolt.”

Nếu một mã chỉ gồm hai chữ số, như 22, thì sao? Đây sẽ là giá trị tính bằng picofarad, không có thêm số không nào—như trường hợp capacitor màu xanh dương trong Hình 8-23.

Nhưng làm sao bạn biết điện áp làm việc? Thường điện áp không được ghi, và bạn phải dựa vào nhà cung cấp cho biết. Khi bạn mua linh kiện nhỏ, thường chúng sẽ được giao trong túi nhựa nhỏ có dán nhãn, và bạn có thể cất capacitor theo cách đó. Hoặc, nếu bạn muốn giữ linh kiện trong hộp đựng linh kiện (như chiếc trong Hình 24-3), bạn sẽ phải tự làm nhãn nhỏ. Hệ thống cất giữ capacitor của riêng tôi được cho trong Hình 24-7.

Nếu bạn lấy một ceramic capacitor ra khỏi hộp đựng và quên điện áp làm việc của nó, bạn gặp rắc rối. May mắn là hầu hết được định mức 25VDC hoặc cao hơn (không như electrolytic, có thể chỉ định mức thấp tới 5VDC). Khi tôi kiểm tra một số nhà cung cấp, tôi thấy chưa tới 1 phần trăm ceramic capacitor through-hole được định mức dưới 25VDC. Vì có lẽ bạn sẽ không lắp mạch dùng quá 12VDC, tôi đề nghị nếu tự mua linh kiện, bạn luôn chọn ceramic capacitor định mức 25VDC hoặc cao hơn. Khi đó bạn sẽ không phải lo về định mức điện áp của chúng.

## Cẩn thận: Bị điện giật

Nếu một capacitor rất lớn được nạp với điện áp cao, nó có thể giữ điện áp đó trong nhiều phút hoặc thậm chí nhiều giờ. Vì các mạch trong cuốn sách này dùng điện áp thấp, bạn không phải lo về điều này ở đây, nhưng nếu bạn đủ liều lĩnh để mở một thiết bị cũ dùng điện áp cao (như một chiếc TV cổ có ống tia âm cực (cathode-ray tube)), bạn có thể gặp một bất ngờ có thể gây tử vong. Nói nghiêm túc: Nếu bạn đã cắm điện một chiếc TV cũ, đừng chọc ngoáy bên trong nó, kể cả sau khi đã rút phích. Các điện áp đó có thể gây chết người.
