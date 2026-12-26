# Chương 15: INDUCTOR (INDUCTORS)

## 15.1 Từ trường và điện cảm

Bất cứ khi nào electron chảy qua một conductor, một từ trường sẽ hình thành xung quanh conductor đó. Hiệu ứng này được gọi là *hiện tượng điện từ* (*electromagnetism*). Từ trường ảnh hưởng tới sự sắp hàng của electron trong nguyên tử, và có thể khiến lực vật lý hình thành giữa các nguyên tử qua không gian, giống như điện trường tạo ra lực giữa các hạt mang điện. Giống như điện trường, từ trường có thể chiếm không gian hoàn toàn trống, và tác động tới vật chất ở xa.

Trường có hai thước đo: *lực* trường (field *force*) và *thông lượng* trường (field *flux*). *Lực* trường là lượng ”đẩy” mà một trường tác dụng qua một khoảng cách nhất định. *Thông lượng* trường là tổng lượng, hay tác dụng, của trường qua không gian. Lực trường và thông lượng trường tương tự một cách đại khái lần lượt với điện áp (”đẩy”) và dòng điện (dòng chảy) qua một conductor, dù thông lượng trường có thể tồn tại trong không gian hoàn toàn trống (không có chuyển động của các hạt như electron) trong khi dòng điện chỉ có thể xảy ra ở nơi có electron tự do để di chuyển. Thông lượng trường có thể bị cản trở trong không gian, giống như dòng electron có thể bị cản trở bởi điện trở. Lượng thông lượng trường hình thành trong không gian tỷ lệ với lượng lực trường đặt vào, chia cho lượng cản trở thông lượng. Giống như loại vật liệu dẫn điện quyết định điện trở suất của conductor đó đối với dòng điện, loại vật liệu chiếm không gian mà lực từ trường tác dụng qua quyết định mức cản trở riêng đối với từ thông.

Trong khi điện thông giữa hai conductor cho phép tích luỹ điện tích electron tự do bên trong các conductor đó, từ thông cho phép một ”quán tính” nhất định tích luỹ trong dòng electron qua conductor tạo ra trường.

*Inductor* là các linh kiện được thiết kế để tận dụng hiện tượng này bằng cách tạo hình đoạn dây dẫn điện thành một cuộn. Hình dạng này tạo ra từ trường mạnh hơn so với từ trường do một dây thẳng tạo ra. Một số inductor được tạo bằng dây quấn thành cuộn tự đỡ (self-supporting). Số khác quấn dây quanh một vật liệu lõi đặc nào đó. Đôi khi lõi của inductor thẳng, và những lúc khác nó được nối thành vòng kín (vuông, chữ nhật hay tròn) để chứa trọn từ thông. Các lựa chọn thiết kế này đều ảnh hưởng tới hiệu năng và đặc tính của inductor.

Ký hiệu sơ đồ của inductor, giống capacitor, khá đơn giản, chẳng qua là một ký hiệu cuộn biểu diễn dây quấn. Dù hình cuộn đơn giản là ký hiệu chung cho mọi inductor, các inductor có lõi đôi khi được phân biệt bằng cách thêm các vạch song song với trục cuộn. Một phiên bản mới hơn của ký hiệu inductor bỏ hình cuộn để thay bằng vài ”bướu” liên tiếp:

![](images/p492_1.png)

Khi dòng điện tạo ra một từ trường tập trung quanh cuộn dây, thông lượng trường này tương đương với một lượng năng lượng lưu trữ biểu thị chuyển động động học của các electron qua cuộn dây. Dòng điện trong cuộn dây càng nhiều, từ trường càng mạnh, và inductor sẽ lưu trữ càng nhiều năng lượng.

![](images/p492_2.png)

Vì inductor lưu trữ động năng của các electron chuyển động dưới dạng từ trường, chúng hoạt động khá khác resistor (vốn chỉ tiêu tán năng lượng dưới dạng nhiệt) trong mạch. Năng lượng lưu trữ trong inductor là hàm của lượng dòng điện qua nó. Khả năng lưu trữ năng lượng của inductor như một hàm của dòng điện dẫn tới xu hướng cố giữ dòng điện ở mức không đổi. Nói cách khác, inductor có xu hướng chống lại *thay đổi* dòng điện. Khi dòng điện qua inductor tăng hoặc giảm, inductor ”chống lại” *thay đổi* đó bằng cách tạo ra một điện áp giữa hai chân của nó có cực tính ngược với *thay đổi* đó.

Để lưu trữ thêm năng lượng trong inductor, dòng điện qua nó phải được tăng. Điều này có nghĩa là từ trường của nó phải tăng cường độ, và sự thay đổi cường độ trường đó tạo ra điện áp tương ứng theo nguyên lý tự cảm (self-induction) điện từ. Ngược lại, để giải phóng năng lượng khỏi inductor, dòng điện qua nó phải được giảm. Điều này có nghĩa là từ trường của inductor phải giảm cường độ, và sự thay đổi cường độ trường đó tự cảm ứng (self-induces) một sụt áp có cực tính hoàn toàn ngược lại.

Giống như định luật chuyển động thứ nhất của Isaac Newton (”một vật đang chuyển động có xu hướng tiếp tục chuyển động; một vật đang đứng yên có xu hướng tiếp tục đứng yên”) mô tả xu hướng của một khối lượng chống lại thay đổi vận tốc, ta có thể phát biểu xu hướng của inductor chống lại thay đổi dòng điện như sau: ”Các electron đang chuyển động qua inductor có xu hướng tiếp tục chuyển động; các electron đang đứng yên trong inductor có xu hướng tiếp tục đứng yên.” Về mặt giả thuyết, một inductor để ở trạng thái nối tắt (short-circuited) sẽ duy trì một tốc độ dòng điện không đổi qua nó mà không cần trợ giúp bên ngoài:

![](images/p493_1.png)

Tuy nhiên, trên thực tế, khả năng tự duy trì (self-sustain) dòng điện của inductor chỉ hiện thực được với dây siêu dẫn, vì điện trở dây trong bất kỳ inductor thông thường nào cũng đủ để khiến dòng điện suy giảm rất nhanh khi không có nguồn điện bên ngoài.

Khi dòng điện qua inductor tăng, nó làm rơi một điện áp ngược với chiều dòng electron, hoạt động như một load điện. Trong điều kiện này inductor được gọi là đang *nạp* (*charging*), vì có một lượng năng lượng ngày càng tăng được lưu trữ trong từ trường của nó. Hãy để ý cực tính của điện áp so với chiều dòng điện:

![](images/p493_2.png)

Ngược lại, khi dòng điện qua inductor giảm, nó làm rơi một điện áp hỗ trợ chiều dòng electron, hoạt động như một nguồn điện. Trong điều kiện này inductor được gọi là đang *phóng điện* (*discharging*), vì nguồn dự trữ năng lượng của nó đang giảm khi nó giải phóng năng lượng từ từ trường cho phần còn lại của mạch. Hãy để ý cực tính của điện áp so với chiều dòng điện.

![](images/p494_1.png)

Nếu một nguồn điện được đặt đột ngột lên một inductor chưa bị từ hoá, ban đầu inductor sẽ chống lại dòng electron bằng cách làm rơi toàn bộ điện áp của nguồn. Khi dòng điện bắt đầu tăng, một từ trường ngày càng mạnh sẽ được tạo ra, hấp thụ năng lượng từ nguồn. Cuối cùng dòng điện đạt tới mức cực đại, và ngừng tăng. Tại thời điểm này, inductor ngừng hấp thụ năng lượng từ nguồn, và đang làm rơi điện áp tối thiểu trên hai chân của nó, trong khi dòng điện vẫn ở mức cực đại. Khi inductor lưu trữ nhiều năng lượng hơn, mức dòng điện của nó tăng, trong khi sụt áp của nó giảm. Hãy để ý rằng điều này hoàn toàn ngược với hành vi của capacitor, nơi việc lưu trữ năng lượng dẫn tới điện áp trên linh kiện tăng! Trong khi capacitor lưu trữ năng lượng bằng cách duy trì một điện áp tĩnh, inductor duy trì ”điện tích” năng lượng của chúng bằng cách duy trì một dòng điện ổn định qua cuộn dây.

Loại vật liệu mà dây được quấn quanh ảnh hưởng lớn tới cường độ từ thông (và do đó lượng năng lượng lưu trữ) tạo ra với bất kỳ lượng dòng điện nào qua cuộn dây. Lõi cuộn dây làm bằng vật liệu sắt từ (như sắt non) sẽ thúc đẩy hình thành thông lượng trường mạnh hơn với một lực trường nhất định so với các chất không từ tính như nhôm hay không khí.

Thước đo khả năng lưu trữ năng lượng của inductor với một lượng dòng điện nhất định được gọi là *inductance* (điện cảm). Chẳng có gì ngạc nhiên, điện cảm cũng là thước đo cường độ chống lại thay đổi dòng điện (chính xác là bao nhiêu điện áp tự cảm (self-induced) sẽ được tạo ra với một tốc độ thay đổi dòng điện nhất định). Điện cảm được ký hiệu bằng chữ in hoa ”L”, và được đo bằng đơn vị Henry, viết tắt là ”H”.

Một tên lỗi thời của inductor là *choke* (cuộn chặn), được gọi như vậy vì thường được dùng để chặn (”choke”) các tín hiệu AC tần số cao (high-frequency) trong mạch radio. Một tên khác của inductor, vẫn được dùng ngày nay, là *reactor* (cuộn kháng), đặc biệt khi dùng trong các ứng dụng điện lực lớn. Cả hai tên này sẽ dễ hiểu hơn sau khi bạn đã học lý thuyết mạch dòng điện xoay chiều (AC), và đặc biệt là một nguyên lý gọi là *cảm kháng* (*inductive reactance*).

- **ÔN TẬP:**
- Inductor phản ứng chống lại thay đổi dòng điện bằng cách làm rơi điện áp theo cực tính cần thiết để chống lại thay đổi đó.
- Khi inductor gặp dòng điện đang tăng, nó hoạt động như một load: làm rơi điện áp khi hấp thụ năng lượng (âm ở phía dòng điện đi vào và dương ở phía dòng điện đi ra, giống một resistor).
- Khi inductor gặp dòng điện đang giảm, nó hoạt động như một nguồn: tạo ra điện áp khi giải phóng năng lượng đã lưu trữ (dương ở phía dòng điện đi vào và âm ở phía dòng điện đi ra, giống một pin).
- Khả năng của inductor lưu trữ năng lượng dưới dạng từ trường (và do đó chống lại thay đổi dòng điện) được gọi là *inductance* (điện cảm). Nó được đo bằng đơn vị *Henry* (H).
- Inductor từng được biết tới phổ biến bằng một thuật ngữ khác: *choke*. Trong các ứng dụng điện lực lớn, đôi khi chúng được gọi là *reactor*.

## 15.2 Inductor và giải tích

Inductor không có ”điện trở” ổn định như conductor. Tuy nhiên, có một quan hệ toán học xác định giữa điện áp và dòng điện của một inductor, như sau:

![](images/p495_1.png)

Bạn hẳn nhận ra dạng của phương trình này từ chương capacitor. Nó liên hệ một biến (trong trường hợp này là sụt áp trên inductor) với *tốc độ thay đổi* của một biến khác (trong trường hợp này là dòng điện inductor). Cả điện áp (v) và tốc độ thay đổi dòng điện (di/dt) đều là *tức thời*: tức là, liên quan tới một thời điểm cụ thể, do đó dùng chữ thường (lower-case) ”v” và ”i”. Cũng như với công thức capacitor, quy ước là biểu diễn điện áp tức thời là *v* thay vì *e*, nhưng dùng ký hiệu sau cũng không sai. Tốc độ thay đổi (rate-of-change) dòng điện (di/dt) được biểu diễn theo đơn vị amp mỗi giây, số dương biểu thị tăng và số âm biểu thị giảm.

Giống capacitor, hành vi của inductor bắt nguồn từ biến thời gian. Ngoài bất kỳ điện trở nào vốn có trong cuộn dây của inductor (mà ta sẽ giả định bằng không cho phần này), điện áp rơi trên các cực của inductor hoàn toàn liên quan tới việc dòng điện của nó thay đổi nhanh đến đâu theo thời gian.

Giả sử ta nối một inductor hoàn hảo (có điện trở dây bằng không ohm) vào một mạch mà ta có thể thay đổi lượng dòng điện qua nó bằng một potentiometer nối như resistor biến đổi:

![](images/p496_1.png)

Nếu cơ cấu potentiometer giữ nguyên một vị trí (wiper đứng yên), ammeter nối tiếp (series-connected) sẽ ghi nhận một dòng điện không đổi (không thay đổi), và voltmeter nối trên inductor sẽ ghi nhận 0 volt. Trong tình huống này, tốc độ thay đổi dòng điện tức thời (di/dt) bằng không, vì dòng điện ổn định. Phương trình cho ta biết với di/dt là 0 amp mỗi giây, điện áp tức thời (v) trên inductor phải bằng không. Xét về mặt vật lý, khi không có thay đổi dòng điện, sẽ có một từ trường ổn định do inductor tạo ra. Khi không có thay đổi từ thông (dΦ/dt = 0 Weber mỗi giây), sẽ không có điện áp nào rơi dọc theo chiều dài cuộn dây do cảm ứng.

![](images/p497_1.png)

Nếu ta di chuyển chậm wiper của potentiometer theo hướng ”lên”, điện trở giữa hai đầu của nó sẽ giảm dần. Điều này có tác dụng làm tăng dòng điện trong mạch, nên chỉ thị của ammeter sẽ tăng với tốc độ chậm:

![](images/p497_2.png)

Giả sử wiper của potentiometer đang được di chuyển sao cho *tốc độ* tăng dòng điện qua inductor đều đặn, số hạng di/dt của công thức sẽ là một giá trị cố định. Giá trị cố định này, nhân với điện cảm của inductor tính bằng Henry (cũng cố định), cho ra một điện áp cố định có độ lớn nào đó. Xét về mặt vật lý, sự tăng dần dòng điện dẫn tới một từ trường cũng tăng dần. Sự tăng dần từ thông này khiến một điện áp được cảm ứng trong cuộn dây như biểu diễn bởi phương trình cảm ứng của Michael Faraday e = N(dΦ/dt). Điện áp tự cảm (self-induced) này trên cuộn dây, do sự thay đổi dần độ lớn dòng điện qua cuộn dây, tình cờ có cực tính cố chống lại thay đổi dòng điện. Nói cách khác, cực tính điện áp cảm ứng do dòng điện *tăng* sẽ được định hướng sao cho đẩy *ngược* chiều dòng điện, để cố giữ dòng điện ở độ lớn trước đó. Hiện tượng này thể hiện một nguyên lý vật lý tổng quát hơn gọi là *Lenz’s Law* (định luật Lenz), phát biểu rằng một hiệu ứng cảm ứng sẽ luôn chống lại nguyên nhân tạo ra nó.

Trong tình huống này, inductor sẽ hoạt động như một *load*, với phía âm của điện áp cảm ứng ở đầu electron đi vào, và phía dương của điện áp cảm ứng ở đầu electron đi ra.

![](images/p498_1.png)

Thay đổi tốc độ tăng dòng điện qua inductor bằng cách di chuyển wiper của potentiometer ”lên” với các tốc độ khác nhau dẫn tới các lượng điện áp khác nhau rơi trên inductor, tất cả đều cùng cực tính (chống lại sự tăng dòng điện):

![](images/p499_1.png)

Ở đây một lần nữa ta thấy hàm *đạo hàm* của giải tích thể hiện trong hành vi của inductor. Theo ngôn ngữ giải tích, ta sẽ nói điện áp cảm ứng trên inductor là đạo hàm của dòng điện qua inductor: tức là, tỷ lệ với tốc độ thay đổi (rate-of-change) của dòng điện theo thời gian.

Đảo chiều chuyển động của wiper trên potentiometer (đi ”xuống” thay vì ”lên”) sẽ dẫn tới điện trở giữa hai đầu (end-to-end) của nó tăng. Điều này sẽ dẫn tới dòng điện mạch giảm (một con số di/dt *âm*). Inductor, luôn chống lại mọi thay đổi dòng điện, sẽ tạo ra một sụt áp ngược với chiều thay đổi:

![](images/p499_2.png)

Tất nhiên, inductor sẽ tạo ra bao nhiêu điện áp phụ thuộc vào việc dòng điện qua nó giảm nhanh đến đâu. Như Lenz’s Law mô tả, điện áp cảm ứng sẽ chống lại thay đổi dòng điện. Với dòng điện *giảm*, cực tính điện áp sẽ được định hướng sao cho cố giữ dòng điện ở độ lớn trước đó. Trong tình huống này, inductor sẽ hoạt động như một *nguồn*, với phía âm của điện áp cảm ứng ở đầu electron đi ra, và phía dương của điện áp cảm ứng ở đầu electron đi vào. Dòng điện giảm càng nhanh, inductor sẽ tạo ra càng nhiều điện áp, trong lúc giải phóng năng lượng đã lưu trữ để cố giữ dòng điện không đổi.

Một lần nữa, lượng điện áp trên một inductor hoàn hảo tỷ lệ thuận với tốc độ thay đổi dòng điện qua nó. Khác biệt duy nhất giữa tác dụng của dòng điện *giảm* và dòng điện *tăng* là *cực tính* của điện áp cảm ứng. Với cùng tốc độ thay đổi dòng điện theo thời gian, dù tăng hay giảm, độ lớn điện áp (volt) sẽ như nhau. Chẳng hạn, di/dt là -2 amp mỗi giây sẽ tạo ra cùng lượng sụt áp cảm ứng trên inductor như di/dt là +2 amp mỗi giây, chỉ là ngược cực tính.

Nếu dòng điện qua inductor bị buộc thay đổi rất nhanh, sẽ tạo ra điện áp rất cao. Hãy xét mạch sau:

![](images/p500_1.png)

Trong mạch này, một đèn được nối trên các cực của một inductor. Một switch được dùng để điều khiển dòng điện trong mạch, và nguồn điện được cấp bởi một pin 6 volt. Khi switch đóng, inductor sẽ chống lại trong chốc lát sự thay đổi dòng điện từ không lên một độ lớn nào đó, nhưng sẽ chỉ làm rơi một lượng điện áp nhỏ. Cần khoảng 70 volt để ion hoá khí neon bên trong một bóng đèn neon như thế này, nên bóng đèn không thể sáng với 6 volt do pin tạo ra, hay với điện áp thấp tạm thời rơi trên inductor khi switch đóng:

![](images/p500_2.png)

Tuy nhiên, khi switch mở, nó đột ngột đưa vào mạch một điện trở cực kỳ cao (điện trở của khe hở không khí giữa các tiếp điểm). Sự đưa vào đột ngột điện trở cao này khiến dòng điện mạch giảm gần như tức thì. Về mặt toán học, số hạng di/dt sẽ là một số âm rất lớn. Một sự thay đổi dòng điện nhanh như vậy (từ một độ lớn nào đó xuống không trong thời gian rất ngắn) sẽ cảm ứng một điện áp rất cao trên inductor, định hướng âm ở bên trái và dương ở bên phải, nhằm chống lại sự giảm dòng điện này. Điện áp tạo ra thường thừa đủ để làm sáng đèn neon, dù chỉ trong một khoảnh khắc ngắn cho tới khi dòng điện giảm dần về không:

![](images/p501_1.png)

Để có hiệu quả tối đa, inductor nên có kích thước càng lớn càng tốt (điện cảm ít nhất 1 Henry).

## 15.3 Các yếu tố ảnh hưởng tới điện cảm

Có bốn yếu tố cơ bản trong cấu tạo inductor quyết định lượng điện cảm tạo ra. Các yếu tố này đều quyết định điện cảm bằng cách ảnh hưởng tới lượng từ thông sẽ hình thành với một lượng lực từ trường nhất định (dòng điện qua cuộn dây của inductor):

**SỐ LƯỢT QUẤN DÂY, HAY ”VÒNG” TRONG CUỘN (NUMBER OF WIRE WRAPS, OR ”TURNS” IN THE COIL):** Khi mọi yếu tố khác như nhau, số vòng dây trong cuộn lớn hơn dẫn tới điện cảm lớn hơn; ít vòng dây trong cuộn hơn dẫn tới điện cảm nhỏ hơn.

*Giải thích:* Nhiều vòng dây hơn nghĩa là cuộn dây sẽ tạo ra lượng lực từ trường lớn hơn (đo bằng amp-vòng (amp-turns)!), với một lượng dòng điện cuộn dây nhất định.

![](images/p501_2.png)

**DIỆN TÍCH CUỘN (COIL AREA):** Khi mọi yếu tố khác như nhau, diện tích cuộn lớn hơn (đo khi nhìn dọc theo chiều dài (length-wise) qua cuộn, ở mặt cắt ngang (cross-section) của lõi) dẫn tới điện cảm lớn hơn; diện tích cuộn nhỏ hơn dẫn tới điện cảm nhỏ hơn.

*Giải thích:* Diện tích cuộn lớn hơn cản trở ít hơn sự hình thành từ thông, với một lượng lực trường nhất định (amp-vòng, amp-turns).

![](images/p502_1.png)

**CHIỀU DÀI CUỘN (COIL LENGTH):** Khi mọi yếu tố khác như nhau, chiều dài cuộn càng dài, điện cảm càng nhỏ; chiều dài cuộn càng ngắn, điện cảm càng lớn.

*Giải thích:* Đường đi dài hơn cho từ thông dẫn tới sự cản trở lớn hơn đối với sự hình thành thông lượng đó với bất kỳ lượng lực trường nào (amp-vòng, amp-turns).

![](images/p502_2.png)

**VẬT LIỆU LÕI (CORE MATERIAL):** Khi mọi yếu tố khác như nhau, độ từ thẩm của lõi mà cuộn dây quấn quanh càng lớn, điện cảm càng lớn; độ từ thẩm của lõi càng nhỏ, điện cảm càng nhỏ.

*Giải thích:* Vật liệu lõi có độ từ thẩm lớn hơn dẫn tới từ thông lớn hơn với bất kỳ lượng lực trường nào (amp-vòng, amp-turns).

![](images/p502_3.png)

Có thể tìm điện cảm gần đúng của bất kỳ cuộn dây nào bằng công thức này:

![](images/p503_1.png)

Cần hiểu rằng công thức này chỉ cho ra các con số *gần đúng*. Một lý do là độ từ thẩm thay đổi khi cường độ trường biến thiên (hãy nhớ các đường cong ”B/H” phi tuyến của các vật liệu khác nhau). Hiển nhiên, nếu độ từ thẩm (µ) trong phương trình không ổn định, thì điện cảm (L) cũng sẽ không ổn định ở một mức độ nào đó khi dòng điện qua cuộn dây thay đổi độ lớn. Nếu từ trễ của vật liệu lõi đáng kể, điều này cũng sẽ có những ảnh hưởng kỳ lạ lên điện cảm của cuộn dây. Người thiết kế inductor cố giảm thiểu các ảnh hưởng này bằng cách thiết kế lõi sao cho mật độ thông lượng của nó không bao giờ tiến gần mức bão hoà, và vì vậy inductor hoạt động ở phần tuyến tính hơn của đường cong B/H.

Nếu một inductor được thiết kế sao cho bất kỳ yếu tố nào trong số này có thể được thay đổi tuỳ ý, điện cảm của nó sẽ thay đổi tương ứng. Inductor biến đổi thường được làm bằng cách cung cấp một cách để thay đổi số vòng dây được dùng tại một thời điểm, hoặc bằng cách thay đổi vật liệu lõi (một lõi trượt có thể di chuyển vào và ra khỏi cuộn dây). Một ví dụ về thiết kế thứ nhất được trình bày trong bức ảnh này:

![](images/p504_1.png)

Linh kiện này dùng các tiếp điểm đồng trượt để lấy điện từ cuộn dây tại các điểm khác nhau dọc theo chiều dài của nó. Linh kiện trong ảnh tình cờ là một inductor lõi không khí (air-core) dùng trong công việc radio thời kỳ đầu.

Một inductor có giá trị cố định (fixed-value) được trình bày trong bức ảnh tiếp theo, một linh kiện lõi không khí (air-core) cổ khác chế tạo cho radio. Có thể thấy các cực nối ở đáy, cũng như vài vòng dây tương đối dày:

![](images/p504_2.png)

Đây là một inductor khác (có giá trị điện cảm lớn hơn), cũng dành cho các ứng dụng radio. Cuộn dây của nó được quấn quanh một ống gốm trắng để cứng cáp hơn:

![](images/p505_1.png)

Inductor cũng có thể được làm rất nhỏ cho các ứng dụng bảng mạch in. Hãy xem kỹ bức ảnh sau và xem bạn có nhận ra hai inductor gần nhau không:

![](images/p506_1.png)

Hai inductor trên bảng mạch này được ghi nhãn L<sub>1</sub> và L<sub>2</sub>, và chúng nằm ở phía giữa bên phải (right-center) của bảng. Hai linh kiện gần đó là R<sub>3</sub> (một resistor) và C<sub>16</sub> (một capacitor). Các inductor này được gọi là ”toroidal” (hình xuyến) vì cuộn dây của chúng được quấn quanh lõi hình bánh donut (donut-shaped, ”torus”).

Giống resistor và capacitor, inductor cũng có thể được đóng gói thành ”linh kiện dán bề mặt” (”surface mount devices”). Bức ảnh sau cho thấy một inductor có thể nhỏ tới mức nào khi được đóng gói như vậy:

![](images/p507_1.png)

Có thể thấy một cặp inductor trên bảng mạch này, ở bên phải và giữa, trông như những chip đen nhỏ có in số ”100” trên cả hai. Có thể thấy nhãn của inductor phía trên được in trên bảng mạch xanh là L<sub>5</sub>. Tất nhiên các inductor này có giá trị điện cảm rất nhỏ, nhưng nó cho thấy chúng có thể được sản xuất nhỏ xíu tới mức nào để đáp ứng một số nhu cầu thiết kế mạch.

## 15.4 Inductor nối tiếp và song song

Khi các inductor được nối tiếp, điện cảm tổng là tổng điện cảm của các inductor riêng lẻ. Để hiểu tại sao lại như vậy, hãy xét điều sau: thước đo xác định của điện cảm là lượng điện áp rơi trên một inductor với một tốc độ thay đổi dòng điện nhất định qua nó. Nếu các inductor được nối tiếp với nhau (do đó có chung dòng điện, và chịu cùng tốc độ thay đổi dòng điện), thì điện áp tổng rơi do thay đổi dòng điện sẽ cộng dồn qua mỗi inductor, tạo ra điện áp tổng lớn hơn so với bất kỳ inductor riêng lẻ nào. Điện áp lớn hơn với cùng tốc độ thay đổi dòng điện nghĩa là điện cảm lớn hơn.

![](images/p508_1.png)

Do đó, điện cảm tổng của các inductor nối tiếp lớn hơn điện cảm của bất kỳ inductor riêng lẻ nào. Công thức tính điện cảm tổng nối tiếp có cùng dạng như công thức tính điện trở nối tiếp:

![](images/p508_2.png)

Khi các inductor được nối song song, điện cảm tổng nhỏ hơn điện cảm của bất kỳ inductor song song nào. Một lần nữa, hãy nhớ rằng thước đo xác định của điện cảm là lượng điện áp rơi trên một inductor với một tốc độ thay đổi dòng điện nhất định qua nó. Vì dòng điện qua mỗi inductor song song sẽ chỉ là một phần của dòng điện tổng, và điện áp trên mỗi inductor song song sẽ bằng nhau, một thay đổi dòng điện tổng sẽ dẫn tới điện áp rơi trên cụm song song nhỏ hơn so với bất kỳ inductor nào xét riêng. Nói cách khác, sẽ có ít điện áp rơi trên các inductor song song hơn với một tốc độ thay đổi dòng điện nhất định so với bất kỳ inductor nào xét riêng, vì dòng điện tổng chia ra giữa các nhánh song song. Điện áp nhỏ hơn với cùng tốc độ thay đổi dòng điện nghĩa là điện cảm nhỏ hơn.

![](images/p508_3.png)

Do đó, điện cảm tổng nhỏ hơn điện cảm của bất kỳ inductor riêng lẻ nào. Công thức tính điện cảm tổng song song có cùng dạng như công thức tính điện trở song song:

![](images/p508_4.png)

- **ÔN TẬP:**
- Điện cảm cộng lại khi nối tiếp.
- Điện cảm giảm đi khi song song.

## 15.5 Các cân nhắc thực tế

Inductor, giống mọi linh kiện điện, có những giới hạn phải được tôn trọng vì độ tin cậy và để mạch hoạt động đúng.

*Dòng điện định mức* (*Rated current*): Vì inductor được cấu tạo từ dây quấn, và bất kỳ dây nào cũng bị giới hạn khả năng mang dòng điện (current-carrying) bởi điện trở và khả năng tiêu tán nhiệt của nó, bạn phải chú ý tới dòng điện cực đại cho phép qua một inductor.

*Mạch tương đương* (*Equivalent circuit*): Vì dây inductor có một điện trở nào đó, và các ràng buộc thiết kế mạch thường đòi hỏi inductor được chế tạo với kích thước nhỏ nhất có thể, không có cái gọi là inductor ”hoàn hảo”. Dây cuộn inductor thường có một lượng điện trở nối tiếp đáng kể, và khoảng cách sát nhau của dây từ vòng này sang vòng khác (ngăn cách bởi lớp cách điện) có thể tạo ra lượng điện dung lạc đo được tương tác với các đặc tính thuần điện cảm của nó. Khác với capacitor, vốn tương đối dễ sản xuất với các hiệu ứng lạc không đáng kể, inductor khó tìm thấy ở dạng ”thuần”. Trong một số ứng dụng, những đặc tính không mong muốn này có thể gây ra các vấn đề kỹ thuật đáng kể.

*Kích thước inductor* (*Inductor size*): Inductor có xu hướng lớn hơn nhiều về mặt vật lý so với capacitor để lưu trữ lượng năng lượng tương đương. Điều này đặc biệt đúng khi xét tới những tiến bộ gần đây trong công nghệ capacitor điện phân, cho phép nhồi những giá trị điện dung lớn khó tin vào một vỏ nhỏ. Nếu một người thiết kế mạch cần lưu trữ một lượng năng lượng lớn trong một thể tích nhỏ và được tự do chọn capacitor hoặc inductor cho việc đó, nhiều khả năng họ sẽ chọn capacitor. Một ngoại lệ đáng chú ý cho quy tắc này là trong các ứng dụng đòi hỏi lượng điện dung hay điện cảm *khổng lồ* để lưu trữ năng lượng điện: inductor làm bằng dây siêu dẫn (điện trở bằng không) thực tế hơn để chế tạo và vận hành an toàn so với capacitor có giá trị tương đương, và có lẽ cũng nhỏ hơn.

*Nhiễu* (*Interference*): Inductor có thể ảnh hưởng tới các linh kiện gần đó trên bảng mạch bằng từ trường của chúng, vốn có thể lan ra những khoảng cách đáng kể ngoài inductor. Điều này đặc biệt đúng nếu có các inductor khác ở gần trên bảng mạch. Nếu từ trường của hai hay nhiều inductor có thể ”móc vòng” với các vòng dây của nhau, sẽ có hỗ cảm trong mạch cũng như tự cảm (self-inductance), điều này rất có thể gây ra những hiệu ứng không mong muốn. Đây là một lý do khác khiến người thiết kế mạch có xu hướng chọn capacitor thay vì inductor để thực hiện các nhiệm vụ tương tự: capacitor vốn chứa gọn điện trường tương ứng của chúng bên trong vỏ linh kiện và do đó thường không tạo ra bất kỳ hiệu ứng ”hỗ” nào với các linh kiện khác.

## 15.6 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).
