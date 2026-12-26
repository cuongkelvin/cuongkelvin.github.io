# Chương 13: MOTOR AC (AC MOTORS)

**Tác giả gốc: Dennis Crunkilton**

![](images/p423_1.png)

Hình 13.1: Các conductor của motor cảm ứng lồng sóc (squirrel cage) được tháo ra khỏi rotor.

## 13.1 Giới thiệu

Sau khi Edison giới thiệu hệ thống phân phối điện DC ở Hoa Kỳ, một quá trình chuyển dần sang hệ thống AC kinh tế hơn đã bắt đầu. Chiếu sáng hoạt động trên AC tốt như trên DC. Truyền tải năng lượng điện đi được những khoảng cách xa hơn với tổn hao thấp hơn bằng dòng điện xoay chiều. Tuy nhiên, motor là một vấn đề với dòng điện xoay chiều. Ban đầu, motor AC được chế tạo giống motor DC. Đã gặp nhiều vấn đề do từ trường thay đổi, so với từ trường tĩnh trong các cuộn dây kích từ của motor DC.

Charles P. Steinmetz đã góp phần giải quyết những vấn đề này bằng nghiên cứu của ông về tổn hao trễ từ trong phần ứng sắt. Nikola Tesla đã hình dung ra một loại motor hoàn toàn mới khi ông tưởng tượng một turbine quay, không phải do nước hay hơi nước làm quay, mà do một từ trường quay. Loại motor mới của ông, motor cảm ứng AC, là “con ngựa thồ” của công nghiệp cho tới ngày nay. Sự bền chắc và đơn giản của nó (Hình 13.1) mang lại tuổi thọ dài, độ tin cậy cao và ít phải bảo trì. Tuy vậy, các motor AC có chổi than cỡ nhỏ, tương tự loại DC, vẫn tồn tại trong các thiết bị gia dụng nhỏ cùng với các motor cảm ứng Tesla nhỏ. Trên một mã lực (750 W), motor Tesla chiếm ưu thế tuyệt đối.

Các mạch điện tử bán dẫn (solid state) hiện đại lái *brushless DC motors* (motor DC không chổi than) bằng các dạng sóng AC tạo ra từ một nguồn DC. Motor DC không chổi than, thực ra là một motor AC, đang thay thế motor DC có chổi than truyền thống trong nhiều ứng dụng. Và *stepper motor* (motor bước), một phiên bản kỹ thuật số của motor, được lái bằng các sóng vuông dòng điện xoay chiều, cũng lại do mạch bán dẫn tạo ra. Hình 13.2 trình bày cây phả hệ của các motor AC được mô tả trong chương này.

Tàu du lịch và các tàu lớn khác thay các trục truyền động qua hộp giảm tốc bằng các máy phát và motor lớn nhiều megawatt. Điều này cũng đã diễn ra với đầu máy diesel-điện (diesel-electric) ở quy mô nhỏ hơn trong nhiều năm.

Ở cấp hệ thống, (Hình 13.3) một motor nhận năng lượng điện dưới dạng một hiệu điện thế và một dòng điện, chuyển nó thành công cơ học. Than ôi, motor điện không hiệu suất 100%. Một phần năng lượng điện bị mất thành nhiệt, một dạng năng lượng khác, do tổn hao I<sup>2</sup>R trong các cuộn dây motor. Nhiệt là một sản phẩm phụ không mong muốn của quá trình chuyển đổi. Nó phải được tản ra khỏi motor và có thể ảnh hưởng xấu tới tuổi thọ. Do đó, một mục tiêu là tối đa hoá hiệu suất motor, giảm tổn hao nhiệt. Motor AC cũng có một số tổn hao mà motor DC không gặp: trễ từ và dòng điện xoáy.

### 13.1.1 Trễ từ và dòng điện xoáy

Những người thiết kế motor AC ban đầu đã gặp các vấn đề bắt nguồn từ những tổn hao riêng của từ tính dòng điện xoay chiều. Các vấn đề này nảy sinh khi chuyển thể motor DC sang hoạt động AC. Dù ngày nay ít motor AC nào còn giống motor DC, những vấn đề này phải được giải quyết trước khi có thể thiết kế đúng bất kỳ loại motor AC nào trước khi chế tạo chúng.

Cả lõi rotor lẫn lõi stator của motor AC đều gồm một chồng lá thép cách điện. Các lá thép được phủ vecni cách điện trước khi xếp chồng và bắt bulông thành hình dạng cuối cùng. *Eddy currents* (dòng điện xoáy) được giảm thiểu bằng cách chia vòng dẫn điện tiềm tàng thành các đoạn nhỏ hơn, ít tổn hao hơn. (Hình 13.4) Các vòng dòng điện trông giống như các vòng thứ cấp transformer bị ngắn mạch. Các lá thép mỏng cách ly cắt đứt các vòng này. Ngoài ra, silicon (một chất bán dẫn) được thêm vào hợp kim dùng làm lá thép làm tăng điện trở, qua đó giảm độ lớn của dòng điện xoáy.

Nếu các lá thép được làm từ thép hợp kim silicon có định hướng hạt (grain oriented), tổn hao *hysteresis* (trễ từ) được giảm thiểu. Trễ từ là sự trễ của cường độ từ trường so với lực từ hoá. Nếu một cây đinh sắt mềm được từ hoá tạm thời bằng một solenoid, ta sẽ mong cây đinh mất từ trường khi solenoid ngừng được cấp điện (de-energized). Tuy nhiên, vẫn còn lại một lượng nhỏ *residual magnetization* (từ dư), B<sub>r</sub>, do trễ từ. (Hình 13.5) Một dòng điện xoay chiều phải tiêu tốn năng lượng, -H<sub>c</sub> *coercive force* (lực kháng từ), để vượt qua từ dư này trước khi

![](images/p425_1.png)

Hình 13.2: Sơ đồ họ motor điện AC.

![](images/p426_1.png)

Hình 13.3: Sơ đồ cấp hệ thống của motor.

![](images/p426_2.png)

Hình 13.4: Dòng điện xoáy trong lõi sắt.

nó có thể từ hoá lõi trở về không, chưa nói tới theo chiều ngược lại. Tổn hao trễ từ xảy ra mỗi lần cực tính của AC đảo chiều. Tổn hao tỷ lệ với diện tích bao bởi vòng trễ trên đường cong B-H. Các hợp kim sắt “mềm” có tổn hao thấp hơn các hợp kim thép carbon cao “cứng”. Thép silicon có định hướng hạt, 4% silicon, được cán để định hướng ưu tiên hạt hay cấu trúc tinh thể, có tổn hao còn thấp hơn nữa.

![](images/p426_3.png)

Hình 13.5: Đường cong trễ từ cho hợp kim tổn hao thấp và tổn hao cao.

Một khi các Định luật trễ từ của Steinmetz có thể dự đoán tổn hao lõi sắt, người ta đã có thể thiết kế các motor AC hoạt động đúng như thiết kế. Điều này giống như có thể thiết kế trước một cây cầu sẽ không sụp đổ khi được xây thực tế. Kiến thức về dòng điện xoáy và trễ từ này lần đầu được áp dụng để chế tạo các motor AC có cổ góp tương tự các đối tác DC của chúng. Ngày nay đây chỉ là một nhóm nhỏ của motor AC. Những người khác đã phát minh ra các loại motor AC mới ít giống họ hàng DC của chúng.

## 13.2 Motor đồng bộ

Motor đồng bộ một pha có sẵn ở cỡ nhỏ cho các ứng dụng cần định thời chính xác như giữ thời gian (đồng hồ) và máy phát băng. Dù đồng hồ chạy pin ổn định bằng thạch anh có mặt rộng rãi, loại chạy bằng lưới AC có độ chính xác dài hạn tốt hơn−− qua khoảng thời gian nhiều tháng. Đó là vì những người vận hành nhà máy điện cố ý duy trì độ chính xác dài hạn của tần số hệ thống phân phối AC. Nếu nó bị chậm vài chu kỳ, họ sẽ bù lại các chu kỳ AC bị mất để đồng hồ không bị chậm giờ.

Trên 10 mã lực (10 kW), hiệu suất cao hơn và power factor sớm pha khiến motor đồng bộ lớn hữu ích trong công nghiệp. Motor đồng bộ lớn hiệu suất cao hơn vài phần trăm so với motor cảm ứng thông dụng hơn. Tuy vậy, motor đồng bộ phức tạp hơn.

Vì motor và máy phát có cấu tạo tương tự nhau, có thể dùng một máy phát làm motor, và ngược lại, dùng một motor làm máy phát. Một motor đồng bộ tương tự một alternator có từ trường quay. Hình dưới đây trình bày các alternator nhỏ có từ trường quay bằng nam châm vĩnh cửu. Hình 13.6 này có thể là hai alternator song song và được đồng bộ, được một nguồn năng lượng cơ học kéo, hoặc một alternator kéo một motor đồng bộ. Hoặc, nó có thể là hai motor, nếu nối một nguồn power bên ngoài. Điểm mấu chốt là trong cả hai trường hợp, các rotor phải chạy ở cùng tần số danh định, và cùng pha với nhau. Nghĩa là, chúng phải được *đồng bộ*. Quy trình đồng bộ hai alternator là (1) mở công tắc, (2) kéo cả hai alternator ở cùng tốc độ quay, (3) đẩy sớm hoặc làm trễ pha của một máy cho tới khi cả hai đầu ra AC cùng pha, (4) đóng công tắc trước khi chúng trôi lệch pha. Một khi đã đồng bộ, các alternator sẽ bị khoá vào nhau, cần mô-men xoắn đáng kể để tách một máy (ra khỏi đồng bộ) khỏi máy kia.

![](images/p427_1.png)

Hình 13.6: Motor đồng bộ chạy đồng bước với alternator.

Nếu đặt thêm mô-men xoắn theo chiều quay vào rotor của một trong các alternator đang quay ở trên, góc của rotor sẽ sớm lên (ngược với (3)) so với từ trường trong các cuộn stator trong khi vẫn đồng bộ, và rotor sẽ cấp năng lượng vào lưới AC như một alternator. Rotor cũng sẽ sớm lên so với rotor trong alternator kia. Nếu đặt một load như phanh vào một trong các máy ở trên, góc của rotor sẽ trễ so với từ trường stator như ở (3), lấy năng lượng từ lưới AC, như một motor. Nếu đặt mô-men xoắn hay lực cản quá mức, rotor sẽ vượt quá *torque angle* (góc mô-men) cực đại, sớm hoặc trễ nhiều tới mức mất đồng bộ. Mô-men xoắn chỉ được tạo ra khi motor được duy trì đồng bộ.

Trong trường hợp một motor đồng bộ nhỏ thay cho alternator ở Hình 13.6 bên phải, không cần trải qua quy trình đồng bộ phức tạp dành cho alternator. Tuy nhiên, motor đồng bộ không tự khởi động được và vẫn phải được đưa lên xấp xỉ tốc độ điện của alternator trước khi nó khoá (đồng bộ) vào tốc độ quay của máy phát. Một khi đạt tốc độ, motor đồng bộ sẽ duy trì đồng bộ với nguồn power AC và tạo ra mô-men xoắn.

![](images/p428_1.png)

Hình 13.7: Sóng sin lái motor đồng bộ.

Giả sử motor đã đạt tốc độ đồng bộ, khi sóng sin chuyển sang dương ở Hình 13.7 (1), cuộn dây bắc phía dưới đẩy cực bắc của rotor, trong khi cuộn dây nam phía trên hút cực bắc rotor đó. Tương tự, cực nam rotor bị cuộn dây nam phía trên đẩy và bị cuộn dây bắc phía dưới hút. Tới lúc sóng sin đạt đỉnh tại (2), mô-men xoắn giữ cực bắc của rotor hướng lên là cực đại. Mô-men xoắn này giảm khi sóng sin giảm về 0 V<sub>DC</sub> tại (3), với mô-men xoắn ở mức cực tiểu.

Khi sóng sin chuyển sang âm giữa (3&4), cuộn dây nam phía dưới đẩy cực nam rotor, đồng thời hút cực bắc rotor. Tương tự, cực bắc rotor bị cuộn dây bắc phía trên đẩy và bị cuộn dây nam phía dưới hút. Tại (4), sóng sin đạt đỉnh âm với mô-men giữ lại ở mức cực đại. Khi sóng sin chuyển từ âm qua 0 V<sub>DC</sub> sang dương, quá trình lặp lại cho một chu kỳ sóng sin mới.

Lưu ý, hình trên minh hoạ vị trí rotor cho điều kiện không tải (no-load) (α=0<sup>o</sup>). Trong thực tế, đặt load lên rotor sẽ khiến rotor trễ so với các vị trí trình bày một góc α. Góc này tăng theo load cho tới khi đạt mô-men xoắn cực đại của motor tại α=90<sup>o</sup> điện. Vượt quá góc này sẽ mất đồng bộ và mô-men xoắn.

Dòng điện trong các cuộn dây của motor đồng bộ một pha đập mạch trong khi đổi cực tính luân phiên. Nếu tốc độ rotor nam châm vĩnh cửu gần với tần số của sự luân phiên này, nó sẽ đồng bộ với sự luân phiên này. Vì từ trường cuộn dây đập mạch mà không quay, cần đưa rotor nam châm vĩnh cửu lên tốc độ bằng một motor phụ. Đây là một motor cảm ứng nhỏ tương tự những motor trong phần tiếp theo.

![](images/p429_1.png)

Hình 13.8: Thêm cực từ làm giảm tốc độ.

Một alternator 2 cực (2-pole) (một cặp cực N-S) sẽ tạo ra sóng sin 60 Hz khi quay ở 3600 rpm (vòng mỗi phút). 3600 rpm tương ứng với 60 vòng mỗi giây. Một motor đồng bộ nam châm vĩnh cửu 2 cực (2-pole) tương tự cũng sẽ quay ở 3600 rpm. Có thể chế tạo motor tốc độ thấp hơn bằng cách thêm nhiều cặp cực hơn. Một motor 4 cực (4-pole) sẽ quay ở 1800 rpm, một motor 12 cực (12-pole) ở 600 rpm. Kiểu cấu tạo trình bày (Hình 13.8) là để minh hoạ. Các motor đồng bộ stator nhiều cực (multi-pole) hiệu suất cao hơn, mô-men xoắn cao hơn thực ra có nhiều cực trên rotor.

![](images/p429_2.png)

Hình 13.9: Motor đồng bộ 12 cực (12-pole) một cuộn dây (One-winding).

Thay vì quấn 12 cuộn dây (12-coils) cho một motor 12 cực (12-pole), hãy quấn một cuộn dây duy nhất với mười hai miếng cực thép đan xen như trình bày ở Hình 13.9. Dù cực tính của cuộn dây luân phiên do AC đặt vào, hãy giả sử đỉnh tạm thời là bắc, đáy là nam. Các miếng cực dẫn từ thông nam từ đáy và bên ngoài cuộn dây lên đỉnh. 6 cực nam (6-souths) này được xen kẽ với 6 tai bắc (6-north) uốn lên từ đỉnh miếng cực thép của cuộn dây. Do đó, một thanh nam châm vĩnh cửu làm rotor sẽ gặp 6 cặp cực (6-pole) tương ứng với 6 chu kỳ (6-cycles) AC trong một vòng quay vật lý của thanh nam châm. Tốc độ quay sẽ là 1/6 tốc độ điện của AC. Tốc độ rotor sẽ là 1/6 so với ở motor đồng bộ 2 cực (2-pole). Ví dụ: 60 Hz sẽ làm motor 2 cực (2-pole) quay ở 3600 rpm, hoặc 600 rpm với motor 12 cực (12-pole).

Stator (Hình 13.10) cho thấy một motor đồng hồ đồng bộ 12 cực (12-pole) của Westclox. Cấu tạo tương tự hình trước với một cuộn dây duy nhất. Kiểu cấu tạo một cuộn dây

![](images/p430_1.png)

Hình 13.10: In lại với sự cho phép của Westclox History tại `www.clockHistory.com`

là tiết kiệm cho các motor mô-men xoắn thấp. Motor 600 rpm này kéo các bánh răng giảm tốc làm chuyển động kim đồng hồ.

Nếu motor Westclox chạy ở 600 rpm từ nguồn power 50 Hz, cần bao nhiêu cực? Một motor 10 cực (10-pole) sẽ có 5 cặp (5-pairs) cực N-S. Nó sẽ quay ở 50/5 = 10 vòng mỗi giây hay 600 rpm (10 s<sup>−1</sup> x 60 s/phút.)

![](images/p430_2.png)

Hình 13.11: In lại với sự cho phép của Westclox History tại `www.clockHistory.com`

Rotor (Hình 13.11) gồm một thanh nam châm vĩnh cửu và một cốc motor cảm ứng bằng thép. Thanh nam châm của motor đồng bộ quay giữa các tai cực giữ thời gian chính xác. Cốc motor cảm ứng bên ngoài thanh nam châm lắp bên ngoài và trùm lên các tai để tự khởi động. Đã có thời các motor không tự khởi động (non-self-starting) không có cốc motor cảm ứng được sản xuất.

Một motor đồng bộ 3 pha (3-phase) như trình bày ở Hình 13.12 tạo ra một từ trường quay về điện trong stator. Các motor như vậy không tự khởi động nếu được khởi động từ một nguồn power tần số cố định như 50 hoặc 60 Hz như trong môi trường công nghiệp. Hơn nữa, với các motor nhiều mã lực (multi-horsepower) (nhiều kilowatt (multi-kilowatt)) dùng trong công nghiệp, rotor không phải là nam châm vĩnh cửu như trình bày dưới đây, mà là một nam châm điện. Motor đồng bộ công nghiệp lớn hiệu suất cao hơn motor cảm ứng. Chúng được dùng khi cần tốc độ không đổi. Có power factor sớm pha, chúng có thể hiệu chỉnh lưới AC có power factor trễ pha.

Ba pha kích từ stator cộng theo vector để tạo ra một từ trường tổng duy nhất quay f/2n vòng mỗi giây, trong đó f là tần số lưới power, 50 hoặc 60 Hz với các motor công nghiệp chạy bằng lưới power. Số cực là n. Để có tốc độ rotor theo rpm, nhân với 60.

```
S = f120/n

where: S = rotor speed in rpm
       f = AC line frequency
       n = number of poles per phase
```

Motor đồng bộ 3 pha (3-phase) 4 cực (4-pole) (mỗi pha) (Hình 13.12) sẽ quay ở 1800 rpm với power 60 Hz hoặc 1500 rpm với power 50 Hz. Nếu các cuộn dây được cấp điện lần lượt từng cái theo thứ tự φ-1, φ-2, φ-3, rotor sẽ lần lượt chỉ về các cực tương ứng. Vì các sóng sin thực ra chồng lấn nhau, từ trường tổng sẽ quay, không theo bước, mà trơn tru. Ví dụ, khi sóng sin φ-1 và φ-2 trùng nhau, từ trường sẽ ở đỉnh, chỉ vào giữa các cực này. Rotor thanh nam châm trình bày chỉ phù hợp cho motor nhỏ. Rotor có nhiều cực từ (dưới, bên phải) được dùng trong mọi motor hiệu suất kéo một load đáng kể. Trong các motor công nghiệp lớn, đây sẽ là các nam châm điện cấp điện qua vành trượt (slip ring). Motor đồng bộ công nghiệp lớn tự khởi động nhờ các conductor lồng sóc (squirrel cage) gắn trong phần ứng, hoạt động như một motor cảm ứng. Phần ứng điện từ chỉ được cấp điện sau khi rotor được đưa lên gần tốc độ đồng bộ.

![](images/p431_1.png)

Hình 13.12: Motor đồng bộ ba pha, 4 cực (4-pole)

Các motor đồng bộ nhiều pha (multi-phase) nhỏ (Hình 13.12) có thể được khởi động bằng cách tăng dần tần số lái từ không tới tần số chạy cuối cùng. Các tín hiệu lái nhiều pha (multi-phase) được tạo bởi các mạch điện tử, và sẽ là sóng vuông trong mọi ứng dụng trừ những ứng dụng khắt khe nhất. Các motor như vậy được biết là motor DC không chổi than (brushless DC motors). Motor đồng bộ thực sự được lái bằng dạng sóng sin. Có thể dùng cách lái hai hoặc ba pha bằng cách bố trí số cuộn dây phù hợp trong stator. Ở trên chỉ trình bày loại 3 pha (3-phase).

Sơ đồ khối (Hình 13.13) trình bày phần điện tử lái đi kèm một motor đồng bộ điện áp thấp (12 V<sub>DC</sub>). Các motor này có một *position sensor* (cảm biến vị trí) tích hợp trong motor, cung cấp một tín hiệu mức thấp có tần số tỷ lệ với tốc độ quay của motor. Cảm biến vị trí có thể đơn giản là các cảm biến từ trường bán dẫn như

![](images/p432_1.png)

Hình 13.13: Motor đồng bộ điện tử

các linh kiện *Hall effect* (hiệu ứng Hall) cung cấp định thời chuyển mạch (commutation) (chiều dòng điện phần ứng) cho phần điện tử lái. Cảm biến vị trí có thể là một cảm biến góc độ phân giải cao như resolver, inductosyn (encoder từ), hay encoder quang.

Nếu cần tốc độ quay không đổi và chính xác, (như cho ổ đĩa) có thể thêm một *tachometer* (máy đo tốc độ) và *phase locked loop* (vòng khoá pha). (Hình 13.14) Tín hiệu tachometer này, một chuỗi xung tỷ lệ với tốc độ motor, được hồi tiếp về vòng khoá pha, nơi so sánh tần số và pha của tachometer với một nguồn tần số chuẩn ổn định như bộ dao động thạch anh.

![](images/p432_2.png)

Hình 13.14: Vòng khoá pha điều khiển tốc độ motor đồng bộ.

Một motor được lái bằng sóng vuông dòng điện, như do các cảm biến hiệu ứng Hall đơn giản cung cấp, được biết là *brushless DC motor* (motor DC không chổi than). Loại motor này có *ripple torque* (mô-men gợn), tức sự biến thiên mô-men xoắn qua một vòng quay trục, cao hơn so với motor lái bằng sóng sin. Đây không phải là vấn đề với nhiều ứng dụng. Tuy vậy, trong phần này ta chủ yếu quan tâm tới motor đồng bộ.

Mô-men gợn, hay hiện tượng răng cưa (cogging), gây ra bởi lực hút từ giữa các cực rotor và các miếng cực stator. (Hình 13.15) Lưu ý rằng không có cuộn dây stator, thậm chí không phải một motor. Rotor PM (nam châm vĩnh cửu) có thể được quay bằng tay nhưng sẽ gặp lực hút tới các miếng cực khi ở gần chúng. Điều này tương tự với tình huống cơ khí. Mô-men gợn có phải là vấn đề với motor dùng trong máy phát băng không? Có, ta không muốn motor luân phiên nhanh lên rồi chậm lại khi nó kéo băng âm thanh qua đầu đọc băng. Mô-men gợn có phải là vấn đề với motor quạt không? Không.

Nếu một motor được lái bằng sóng sin dòng điện đồng bộ với back emf (sức phản điện động) của motor, nó được xếp loại là motor AC đồng bộ, bất kể dạng sóng lái có được tạo ra bằng phương tiện điện tử hay không. Một motor đồng bộ sẽ tạo ra back emf hình sin nếu từ trường stator có phân bố hình sin. Nó sẽ hình sin hơn nếu các cuộn dây cực được phân bố thành một dải (Hình 13.16) trải qua nhiều rãnh thay vì tập trung trên một cực lớn (như vẽ trong hầu hết các hình minh hoạ đơn giản hoá của chúng ta). Cách bố trí này triệt tiêu nhiều hài bậc lẻ của từ trường stator. Các rãnh có ít vòng dây hơn ở rìa cuộn dây pha có thể chia sẻ

![](images/p433_1.png)

Hình 13.15: Mô-men gợn của motor và mô hình cơ học tương tự.

![](images/p433_2.png)

Hình 13.16: Các cuộn dây phân bố thành dải tạo ra từ trường hình sin hơn.

không gian với các pha khác. Các dải cuộn dây có thể có dạng đồng tâm thay thế như trình bày ở Hình 13.78.

Với một motor 2 pha (2-phase), được lái bằng sóng sin, mô-men xoắn không đổi suốt một vòng quay theo đẳng thức lượng giác:

sin<sup>2</sup>θ + cos<sup>2</sup>θ = 1

Việc tạo ra và đồng bộ dạng sóng lái cần chỉ thị vị trí rotor chính xác hơn so với các cảm biến hiệu ứng Hall dùng trong motor DC không chổi than. Một *resolver*, hay *encoder quang hoặc từ* (optical or magnetic encoder) cung cấp độ phân giải từ hàng trăm tới hàng nghìn phần (xung) mỗi vòng. Resolver cung cấp tín hiệu vị trí góc tương tự dưới dạng các tín hiệu tỷ lệ với sin và cosin của góc trục. Encoder cung cấp chỉ thị vị trí góc dạng số ở định dạng nối tiếp hoặc song song. Cách lái sóng sin thực ra có thể từ một PWM, *Pulse Width Modulator* (bộ điều chế độ rộng xung), một phương pháp hiệu suất cao để xấp xỉ sóng sin bằng một dạng sóng số. (Hình 13.17) Mỗi pha cần phần điện tử lái cho dạng sóng này, lệch pha (phase-shifted) một lượng phù hợp theo từng pha.

![](images/p434_1.png)

Hình 13.17: PWM xấp xỉ một sóng sin.

Hiệu suất motor đồng bộ cao hơn motor cảm ứng. Motor đồng bộ cũng có thể nhỏ hơn, đặc biệt nếu dùng nam châm vĩnh cửu năng lượng cao trong rotor. Sự ra đời của điện tử bán dẫn hiện đại cho phép lái các motor này ở tốc độ biến đổi. Motor cảm ứng chủ yếu được dùng trong sức kéo đường sắt. Tuy nhiên, một motor đồng bộ nhỏ, lắp bên trong bánh xe dẫn động, khiến nó hấp dẫn cho những ứng dụng như vậy. Phiên bản *siêu dẫn nhiệt độ cao* (high temperature superconducting) của motor này nặng bằng một phần năm tới một phần ba motor quấn dây đồng.[1] Motor đồng bộ siêu dẫn thử nghiệm lớn nhất có khả năng kéo một con tàu cỡ tàu khu trục hải quân. Trong mọi ứng dụng này, bộ lái tốc độ biến đổi điện tử là thiết yếu.

Bộ lái tốc độ biến đổi cũng phải giảm điện áp lái ở tốc độ thấp do cảm kháng giảm ở tần số thấp hơn. Để tạo ra mô-men xoắn cực đại, rotor cần trễ so với hướng từ trường stator 90<sup>o</sup>. Trễ nhiều hơn nữa thì nó sẽ mất đồng bộ. Trễ ít hơn nhiều thì mô-men xoắn giảm. Do đó, cần biết chính xác vị trí của rotor. Và vị trí của rotor so với từ trường stator cần được tính toán, và điều khiển. Kiểu điều khiển này được biết là *vector phase control* (điều khiển pha vector). Nó được triển khai bằng một bộ vi xử lý nhanh lái một bộ điều chế độ rộng xung cho các pha stator.

Stator của motor đồng bộ giống như stator của motor cảm ứng phổ biến hơn. Do đó, bộ điều khiển tốc độ điện tử cấp công nghiệp dùng cho motor cảm ứng cũng áp dụng được cho motor đồng bộ công nghiệp lớn.

Nếu rotor và stator của một motor đồng bộ quay thông thường được trải phẳng ra, ta có một motor tuyến tính đồng bộ. Loại motor này được dùng cho định vị tuyến tính tốc độ cao chính xác.[2]

Một phiên bản lớn hơn của motor tuyến tính đồng bộ với một xe trượt di động chứa nam châm vĩnh cửu NdBFe năng lượng cao đang được phát triển để phóng máy bay từ tàu sân bay hải quân.[3]

## 13.3 Máy bù đồng bộ (Synchronous condenser)

Motor đồng bộ đặt lên lưới power một power factor sớm pha. Điều này thường hữu ích để triệt tiêu power factor trễ pha thường gặp hơn do motor cảm ứng và các load điện cảm khác gây ra. Ban đầu, motor đồng bộ công nghiệp lớn được dùng rộng rãi nhờ khả năng hiệu chỉnh power factor trễ pha của motor cảm ứng này.

Power factor sớm pha này có thể được khuếch đại bằng cách bỏ load cơ học và *quá kích từ* (over exciting) cuộn kích từ của motor đồng bộ. Một thiết bị như vậy được biết là *synchronous condenser* (máy bù đồng bộ). Hơn nữa, power factor sớm pha có thể được điều chỉnh bằng cách thay đổi dòng kích từ. Điều này cho phép hiệu chỉnh gần như hoàn toàn một power factor trễ pha bất kỳ về bằng một, bằng cách mắc song song load trễ pha với một motor đồng bộ. Máy bù đồng bộ được vận hành ở trạng thái ranh giới giữa motor và máy phát, không có load cơ học, để thực hiện chức năng này. Nó có thể bù cả power factor sớm pha lẫn trễ pha, bằng cách hấp thụ hoặc cung cấp power phản kháng cho lưới. Điều này cải thiện độ ổn định điện áp của lưới power.

Vì máy bù đồng bộ không cung cấp mô-men xoắn, có thể bỏ trục đầu ra và dễ dàng bao kín thiết bị trong một vỏ kín khí. Khi đó máy bù đồng bộ có thể được nạp hydro để hỗ trợ làm mát và giảm tổn hao do gió (windage). Vì mật độ của hydro bằng 7% mật độ không khí, tổn hao do gió của một thiết bị nạp hydro bằng 7% so với trong không khí. Hơn nữa, độ dẫn nhiệt của hydro gấp mười lần không khí. Do đó, việc tản nhiệt hiệu quả hơn mười lần. Kết quả là một máy bù đồng bộ nạp hydro có thể được vận hành nặng hơn một thiết bị làm mát bằng không khí, hoặc có thể nhỏ hơn về kích thước với cùng một dung lượng (capacity). Không có nguy cơ nổ miễn là nồng độ hydro được duy trì trên 70%, thường là trên 91%.

Hiệu suất của các đường dây truyền tải power dài có thể được tăng bằng cách đặt các máy bù đồng bộ dọc theo đường dây để bù dòng điện trễ pha do điện cảm đường dây gây ra. Có thể truyền nhiều power thực hơn qua một đường dây có kích thước cố định nếu power factor được đưa gần tới một hơn nhờ các máy bù đồng bộ hấp thụ power phản kháng.

Khả năng của máy bù đồng bộ hấp thụ hoặc tạo ra power phản kháng theo kiểu quá độ giúp ổn định lưới power trước ngắn mạch và các tình trạng sự cố quá độ khác. Các sụt và lõm quá độ kéo dài vài mili giây được ổn định. Điều này bổ sung cho thời gian đáp ứng dài hơn của bộ ổn định điện áp tác động nhanh và kích từ của thiết bị phát điện. Máy bù đồng bộ hỗ trợ ổn định điện áp bằng cách lấy dòng điện sớm pha khi điện áp lưới bị sụt, điều làm tăng kích từ máy phát, qua đó khôi phục điện áp lưới. (Hình 13.18) Một dãy capacitor không có khả năng này.

![](images/p436_1.png)

Hình 13.18: Máy bù đồng bộ cải thiện độ ổn định điện áp lưới power.

Dung lượng (capacity) của máy bù đồng bộ có thể được tăng bằng cách thay rotor kích từ lõi sắt quấn dây đồng bằng một rotor không lõi sắt bằng *dây siêu dẫn nhiệt độ cao* (high temperature superconducting wire), phải được làm lạnh tới nhiệt độ sôi của nitơ lỏng là 77<sup>o</sup>K (-196<sup>o</sup>C). Dây siêu dẫn mang dòng điện gấp 160 lần dây đồng tương đương, trong khi tạo ra mật độ từ thông 3 Tesla hoặc cao hơn. Một lõi sắt sẽ bão hoà ở 2 Tesla trong khe hở không khí của rotor. Do đó, một lõi sắt, µ<sub>r</sub>=1000 xấp xỉ, không hữu ích hơn không khí, hay bất kỳ vật liệu nào khác có độ từ thẩm tương đối µ<sub>r</sub>=1, trong rotor. Một máy như vậy được cho là có thêm khả năng quá độ đáng kể để cung cấp power phản kháng cho các load gây rắc rối như lò hồ quang nấu chảy kim loại. Nhà sản xuất mô tả nó là một “bộ giảm chấn power phản kháng”. Một máy bù đồng bộ như vậy có mật độ power cao hơn (nhỏ hơn về kích thước) so với một dãy capacitor đóng cắt. Khả năng hấp thụ hoặc tạo ra power phản kháng theo kiểu quá độ giúp ổn định toàn bộ lưới power trước các tình trạng sự cố.

## 13.4 Motor từ trở (Reluctance motor)

*Variable reluctance motor* (motor từ trở biến đổi) dựa trên nguyên lý rằng một miếng sắt không bị ràng buộc sẽ di chuyển để hoàn tất một đường từ thông có *reluctance* (từ trở) nhỏ nhất, đại lượng từ tương tự với điện trở. (Hình 13.19)

### 13.4.1 Từ trở đồng bộ (Synchronous reluctance)

Nếu từ trường quay của một motor đồng bộ lớn có cực lồi được ngừng cấp điện (de-energized), nó vẫn tạo ra 10 hoặc 15% mô-men xoắn đồng bộ. Điều này là do từ trở biến đổi suốt một vòng quay của rotor. Không có ứng dụng thực tế nào cho một motor từ trở đồng bộ lớn. Tuy nhiên, nó thực tế ở cỡ nhỏ.

Nếu cắt các rãnh vào rotor không có conductor của một motor cảm ứng, tương ứng với các rãnh stator, ta có một *synchronous reluctance motor* (motor từ trở đồng bộ). Nó khởi động như một motor cảm ứng nhưng chạy với một lượng nhỏ mô-men xoắn đồng bộ. Mô-men xoắn đồng bộ là do sự thay đổi từ trở của mạch từ từ stator qua rotor khi các rãnh thẳng hàng. Motor này là một phương tiện rẻ tiền để tạo ra mô-men xoắn đồng bộ vừa phải. Power factor thấp, mô-men kéo ra (pull-out) thấp và hiệu suất thấp là các đặc điểm của motor từ trở biến đổi lái trực tiếp từ lưới power. Đó là tình trạng của motor từ trở biến đổi trong một thế kỷ trước khi có sự phát triển của điều khiển power bằng bán dẫn.

### 13.4.2 Từ trở đóng cắt (Switched reluctance)

Nếu một rotor sắt có cực, nhưng không có conductor nào, được lắp vào một stator nhiều pha (multi-phase), ta có một *switched reluctance motor* (motor từ trở đóng cắt), có khả năng đồng bộ với từ trường stator. Khi một cặp cực cuộn dây stator được cấp điện, rotor sẽ di chuyển tới đường có từ trở nhỏ nhất. (Hình 13.19) Motor từ trở đóng cắt cũng được biết là motor từ trở biến đổi. Từ trở của đường từ thông từ rotor tới stator thay đổi theo vị trí của rotor.

![](images/p437_1.png)

Hình 13.19: Từ trở là hàm của vị trí rotor trong motor từ trở biến đổi.

Đóng cắt tuần tự (Hình 13.20) các pha stator làm rotor di chuyển từ vị trí này sang vị trí kế tiếp. Từ thông tìm đường có từ trở nhỏ nhất, đại lượng từ tương tự với điện trở. Đây là một rotor và các dạng sóng được đơn giản hoá quá mức để minh hoạ hoạt động.

![](images/p437_2.png)

Hình 13.20: Motor từ trở biến đổi, hoạt động đơn giản hoá quá mức (over-simplified).

Nếu một đầu của mỗi cuộn dây 3 pha (3-phase) của motor từ trở đóng cắt được đưa ra qua một dây dẫn chung, ta có thể giải thích hoạt động như thể đó là một motor bước. (Hình 13.20) Các đầu nối cuộn dây còn lại lần lượt được kéo xuống ground, mỗi lần một cái, theo kiểu *wave drive* (lái sóng). Điều này hút rotor theo từ trường quay theo chiều kim đồng hồ với các bước 60<sup>o</sup>.

Nhiều dạng sóng khác nhau có thể lái motor từ trở biến đổi. (Hình 13.21) Lái sóng (wave drive) (a) đơn giản, chỉ cần một công tắc đơn cực một đầu (single ended unipolar). Nghĩa là, công tắc chỉ đóng cắt theo một chiều. Cách lái lưỡng cực (bipolar) (b) cho nhiều mô-men xoắn hơn, nhưng cần công tắc lưỡng cực. Bộ lái power phải luân phiên kéo lên cao và xuống thấp. Các dạng sóng (a & b) áp dụng cho phiên bản motor bước của motor từ trở biến đổi. Để hoạt động trơn tru không rung, phép xấp xỉ 6 bước (6-step) của sóng sin (c) là đáng mong muốn và dễ tạo ra. Cách lái sóng sin (d) có thể được tạo bởi một bộ điều chế độ rộng xung (PWM), hoặc lấy từ lưới power.

![](images/p438_1.png)

Hình 13.21: Dạng sóng lái motor từ trở biến đổi: (a) lái sóng đơn cực, (b) bước đủ lưỡng cực (c) sóng sin (d) 6 bước (6-step) lưỡng cực.

Tăng gấp đôi số cực stator làm giảm tốc độ quay và tăng mô-men xoắn. Điều này có thể loại bỏ bộ truyền động giảm tốc bằng bánh răng. Một motor từ trở biến đổi được thiết kế để di chuyển theo các bước rời rạc, dừng và khởi động là một *variable reluctance stepper motor* (motor bước từ trở biến đổi), được đề cập trong một phần khác. Nếu mục tiêu là quay trơn tru, có một phiên bản lái bằng điện tử của motor từ trở đóng cắt. Motor từ trở biến đổi hay motor bước thực ra dùng rotor giống như ở Hình 13.22.

### 13.4.3 Motor từ trở biến đổi lái bằng điện tử

Motor từ trở biến đổi hoạt động kém khi lái trực tiếp từ lưới power. Tuy nhiên, bộ vi xử lý và bộ lái power bán dẫn khiến motor này trở thành một giải pháp hiệu năng cao tiết kiệm trong một số ứng dụng sản lượng lớn.

Dù khó điều khiển, motor này dễ làm quay. Đóng cắt tuần tự các cuộn kích từ tạo ra một từ trường quay kéo rotor có hình dạng không đều quay theo khi nó tìm đường có từ trở nhỏ nhất. Quan hệ giữa mô-men xoắn và dòng điện stator rất phi tuyến – khó điều khiển.

Một motor từ trở biến đổi lái bằng điện tử (Hình 13.23) giống một motor DC không chổi than không có rotor nam châm vĩnh cửu. Điều này khiến motor đơn giản và rẻ tiền. Tuy nhiên, điều này bị bù trừ bởi chi phí của phần điều khiển điện tử, vốn không hề đơn giản như của motor DC không chổi than.

Dù motor từ trở biến đổi đơn giản, thậm chí còn đơn giản hơn motor cảm ứng, nó khó điều khiển. Điều khiển điện tử giải quyết vấn đề này và khiến việc lái motor ở tần số cao hơn và thấp hơn nhiều so với tần số lưới power trở nên thực tế. Một motor từ trở biến đổi được lái bởi một *servo*, một hệ thống hồi tiếp điện tử, điều khiển mô-men xoắn và tốc độ, giảm thiểu mô-men gợn. Hình 13.23

![](images/p439_1.png)

Hình 13.22: Motor từ trở biến đổi lái bằng điện tử.

![](images/p439_2.png)

Hình 13.23: Motor từ trở biến đổi lái bằng điện tử.

Điều này ngược với mô-men gợn cao được mong muốn ở motor bước. Thay vì là motor bước, motor từ trở biến đổi được tối ưu cho quay liên tục tốc độ cao với mô-men gợn tối thiểu. Cần đo vị trí rotor bằng một cảm biến vị trí quay như encoder quang hoặc từ, hoặc suy ra từ việc theo dõi back EMF (sức phản điện động) của stator. Một bộ vi xử lý thực hiện các phép tính phức tạp để đóng cắt các cuộn dây đúng lúc bằng các linh kiện bán dẫn. Việc này phải được làm chính xác để giảm thiểu tiếng ồn nghe được và mô-men gợn. Để có mô-men gợn thấp nhất, dòng điện cuộn dây phải được theo dõi và điều khiển. Các yêu cầu lái khắt khe khiến motor này chỉ thực tế cho các ứng dụng sản lượng lớn như motor máy hút bụi tiết kiệm năng lượng, motor quạt hay motor bơm. Một máy hút bụi như vậy dùng một motor quạt 100,000 rpm lái bằng điện tử, nhỏ gọn, hiệu suất cao. Sự đơn giản của motor bù lại chi phí điện tử lái. Không chổi than, không cổ góp, không cuộn dây rotor, không nam châm vĩnh cửu, giúp đơn giản hoá việc sản xuất motor. Hiệu suất của motor lái bằng điện tử này có thể cao. Nhưng nó cần tối ưu hoá đáng kể, dùng các kỹ thuật thiết kế chuyên biệt, điều chỉ đáng làm với sản lượng sản xuất lớn.

**Ưu điểm**

- Cấu tạo đơn giản - không chổi than, cổ góp, hay nam châm vĩnh cửu, không có Cu hay Al trong rotor.
- Hiệu suất và độ tin cậy cao so với motor AC hay DC thông thường.
- Mô-men khởi động cao.
- Tiết kiệm chi phí so với motor DC không chổi than ở sản lượng lớn.
- Thích nghi được với nhiệt độ môi trường rất cao.
- Có thể điều khiển tốc độ chính xác với chi phí thấp nếu sản lượng đủ lớn.

**Nhược điểm**

- Dòng điện so với mô-men xoắn rất phi tuyến
- Đóng cắt pha phải chính xác để giảm thiểu mô-men gợn
- Dòng điện pha phải được điều khiển để giảm thiểu mô-men gợn
- Nhiễu âm thanh và nhiễu điện
- Không áp dụng được cho sản lượng nhỏ do các vấn đề điều khiển phức tạp

## 13.5 Motor bước (Stepper motors)

*Stepper motor* (motor bước) là một phiên bản “kỹ thuật số” của motor điện. Rotor di chuyển theo các bước rời rạc theo lệnh, thay vì quay liên tục như motor thông thường. Khi dừng nhưng vẫn được cấp điện, một *stepper* (viết tắt của stepper motor) giữ load đứng yên bằng *holding torque* (mô-men giữ). Việc motor bước được chấp nhận rộng rãi trong hai thập kỷ qua được thúc đẩy bởi sự lên ngôi của điện tử số. Điện tử lái bán dẫn hiện đại là chìa khoá cho thành công của nó. Và bộ vi xử lý dễ dàng giao tiếp với các mạch lái motor bước.

Về mặt ứng dụng, tiền thân của motor bước là servo motor. Ngày nay đây là giải pháp chi phí cao hơn cho các ứng dụng điều khiển chuyển động hiệu năng cao. Chi phí và độ phức tạp của servomotor là do các thành phần hệ thống bổ sung: cảm biến vị trí và bộ khuếch đại sai số. (Hình 13.24) Đây vẫn là cách để định vị các load nặng vượt quá khả năng của motor bước power thấp hơn. Gia tốc cao hoặc độ chính xác cao bất thường vẫn cần servo motor. Nếu không, lựa chọn mặc định là motor bước nhờ chi phí thấp, điện tử lái đơn giản, độ chính xác tốt, mô-men xoắn tốt, tốc độ vừa phải, và chi phí thấp.

![](images/p441_1.png)

Hình 13.24: Motor bước so với servo motor.

Motor bước định vị các đầu đọc-ghi (read-write) trong ổ đĩa mềm. Chúng từng được dùng cho cùng mục đích trong ổ cứng. Tuy nhiên, tốc độ và độ chính xác cao cần cho việc định vị đầu từ của ổ cứng hiện đại đòi hỏi dùng servomotor tuyến tính (cuộn dây loa (voice coil)).

Bộ khuếch đại servo là một bộ khuếch đại tuyến tính với một số linh kiện rời khó tích hợp. Cần nỗ lực thiết kế đáng kể để tối ưu đáp ứng độ lợi theo pha của bộ khuếch đại servo với các thành phần cơ khí. Các bộ lái motor bước là các công tắc bán dẫn ít phức tạp hơn, chỉ ở trạng thái “on” hoặc “off”. Do đó, bộ điều khiển motor bước ít phức tạp và ít tốn kém hơn bộ điều khiển servo motor.

Motor đồng bộ Slo-syn có thể chạy từ điện áp lưới AC như một motor cảm ứng một pha (single-phase) dùng capacitor thường trực (permanent-capacitor). Capacitor tạo ra một pha thứ hai lệch 90<sup>o</sup>. Cùng với điện áp lưới trực tiếp, ta có cách lái 2 pha (2-phase). Ngày nay các dạng sóng lái là sóng vuông *lưỡng cực* (bipolar) (±) 2-24V phổ biến hơn. Các từ trường lưỡng cực cũng có thể được tạo ra từ các điện áp *đơn cực* (unipolar) (một cực tính) đặt luân phiên vào hai đầu của một cuộn dây có điểm ra ở giữa (center tapped). (Hình 13.25) Nói cách khác, DC có thể được đóng cắt vào motor sao cho motor thấy AC. Khi các cuộn dây được cấp điện theo trình tự, rotor đồng bộ với từ trường stator tạo thành. Do đó, ta coi motor bước là một loại motor đồng bộ AC.

![](images/p441_2.png)

Hình 13.25: Lái đơn cực cuộn dây có điểm ra ở giữa (center tapped) ở (b), mô phỏng dòng điện AC trong một cuộn dây đơn ở (a).

### 13.5.1 Đặc tính

Motor bước bền chắc và rẻ tiền vì rotor không có cuộn dây, vành trượt hay cổ góp. Rotor là một khối trụ đặc, cũng có thể có cực lồi hoặc răng mịn. Thường thì rotor là một nam châm vĩnh cửu. Xác định rotor là nam châm vĩnh cửu bằng cách quay tay khi không cấp điện, thấy có *detent torque* (mô-men hãm), tức các xung mô-men xoắn. Cuộn dây motor bước được quấn trong một stator lá thép, trừ kiểu cấu tạo *can stack* (chồng cốc). Có thể có ít nhất là hai pha cuộn dây hoặc nhiều tới năm. Các pha này thường được chia thành cặp. Do đó, một motor bước 4 cực (4-pole) có thể có hai pha gồm các cặp cực thẳng hàng (in-line) cách nhau 90<sup>o</sup>. Cũng có thể có nhiều cặp cực mỗi pha. Ví dụ, một motor bước 12 cực (12-pole) có 6 cặp (6-pairs) cực, ba cặp mỗi pha.

Vì motor bước không nhất thiết quay liên tục, không có định mức mã lực. Nếu chúng quay liên tục, chúng thậm chí còn không đạt tới định mức một phần nhỏ mã lực (sub-fractional hp). Chúng thực sự là những thiết bị nhỏ, power thấp so với các motor khác. Chúng có định mức mô-men xoắn tới một nghìn in-oz (inch-ounce) hay mười n-m (newton-mét) với thiết bị cỡ 4 kg. Một motor bước nhỏ cỡ “đồng xu” (dime) có mô-men xoắn một phần trăm newton-mét hay vài inch-ounce. Hầu hết motor bước có đường kính vài inch với mô-men xoắn một phần n-m hay vài in-oz. Mô-men xoắn có được là hàm của tốc độ motor, quán tính load, mô-men load và điện tử lái như minh hoạ trên *đường cong tốc độ theo mô-men xoắn* (speed vs torque curve). (Hình 13.26) Một motor bước được cấp điện, đang giữ có định mức *holding torque* (mô-men giữ) tương đối cao. Motor đang chạy có ít mô-men xoắn hơn, giảm về không ở một tốc độ cao nào đó. Tốc độ này thường không đạt được do cộng hưởng cơ học của tổ hợp motor và load.

![](images/p442_1.png)

Hình 13.26: Đặc tính tốc độ của motor bước.

Motor bước di chuyển mỗi lần một bước, gọi là *step angle* (góc bước), khi các dạng sóng lái thay đổi. Góc bước liên quan tới chi tiết cấu tạo motor: số cuộn dây, số cực, số răng. Nó có thể từ 90<sup>o</sup> tới 0.75<sup>o</sup>, tương ứng với 4 tới 500 bước mỗi vòng. Điện tử lái có thể giảm một nửa góc bước bằng cách di chuyển rotor theo *nửa bước* (half-steps).

Motor bước không thể đạt tức thời các tốc độ trên đường cong tốc độ mô-men. *Maximum start frequency* (tần số khởi động cực đại) là tốc độ cao nhất mà một motor bước đang dừng và không tải có thể được khởi động. Bất kỳ load nào cũng sẽ khiến không đạt được thông số này. Trong thực tế, tốc độ bước được tăng dần trong khi khởi động từ mức thấp hơn nhiều so với tần số khởi động cực đại. Khi dừng một motor bước, tốc độ bước có thể được giảm trước khi dừng.

Mô-men xoắn cực đại mà tại đó motor bước có thể khởi động và dừng là *pull-in torque* (mô-men kéo vào). Load mô-men này lên motor bước là do các load ma sát (phanh) và quán tính (bánh đà) trên trục motor. Một khi motor đã đạt tốc độ, *pull-out torque* (mô-men kéo ra) là mô-men xoắn cực đại có thể duy trì mà không mất bước.

Có ba loại motor bước theo thứ tự độ phức tạp tăng dần: từ trở biến đổi, nam châm vĩnh cửu, và hybrid (lai). Motor bước từ trở biến đổi có một rotor thép mềm đặc với các cực lồi. Motor bước nam châm vĩnh cửu có một rotor nam châm vĩnh cửu hình trụ. Motor bước hybrid có thêm các răng thép mềm vào rotor nam châm vĩnh cửu để có góc bước nhỏ hơn.

### 13.5.2 Motor bước từ trở biến đổi

Một *variable reluctance stepper motor* (motor bước từ trở biến đổi) dựa vào việc từ thông tìm đường có từ trở thấp nhất qua một mạch từ. Điều này có nghĩa là một rotor từ mềm có hình dạng không đều sẽ di chuyển để hoàn tất một mạch từ, giảm thiểu chiều dài của mọi khe hở không khí có từ trở cao. Stator thường có ba cuộn dây phân bố giữa các cặp cực, rotor có bốn cực lồi, cho góc bước 30<sup>o</sup>. (Hình 13.27) Một motor bước không được cấp điện (de-energized) không có mô-men hãm khi quay tay có thể được nhận biết là motor bước loại từ trở biến đổi.

![](images/p443_1.png)

Hình 13.27: Motor bước từ trở biến đổi ba pha và bốn pha.

Các dạng sóng lái cho motor bước 3-φ có thể xem ở phần “Motor từ trở”. Cách lái cho motor bước 4-φ được trình bày ở Hình 13.28. Đóng cắt tuần tự các pha stator tạo ra một từ trường quay mà rotor đi theo. Tuy nhiên, do số cực rotor ít hơn, rotor di chuyển ít hơn góc stator ở mỗi bước. Với motor bước từ trở biến đổi, góc bước được cho bởi:

Θ<sub>S</sub> = 360<sup>o</sup>/N<sub>S</sub>

Θ<sub>R</sub> = 360<sup>o</sup>/N<sub>R</sub>

Θ<sub>ST</sub> = Θ<sub>R</sub> - Θ<sub>S</sub>

trong đó: Θ<sub>S</sub> = góc stator, Θ<sub>R</sub> = góc rotor, Θ<sub>ST</sub> = bước

```
angle
```

N<sub>S</sub> = số cực stator, N<sub>P</sub> = số cực rotor *(ghi chú: đúng là N<sub>R</sub>)*

Ở Hình 13.28, khi chuyển từ φ<sub>1</sub> sang φ<sub>2</sub>, v.v., từ trường stator quay theo chiều kim đồng hồ. Rotor di chuyển ngược chiều kim đồng hồ (CCW). Hãy để ý điều không xảy ra! Răng rotor có dấu chấm không di chuyển tới răng stator kế tiếp. Thay vào đó, từ trường stator φ<sub>2</sub> hút một răng khác, làm rotor di chuyển CCW, một góc nhỏ hơn (15<sup>o</sup>) so với góc stator 30<sup>o</sup>. Góc răng rotor 45<sup>o</sup> tham gia vào phép tính theo phương trình trên. Rotor di chuyển CCW tới răng rotor kế tiếp ở 45<sup>o</sup>, nhưng nó thẳng hàng với một răng stator lệch CW 30<sup>o</sup>. Do đó, góc bước

![](images/p444_1.png)

Hình 13.28: Trình tự bước của motor bước từ trở biến đổi.

thực tế là hiệu giữa góc rotor 45<sup>o</sup> và góc stator 30<sup>o</sup>. Motor bước sẽ quay bao xa nếu rotor và stator có cùng số răng? Không – không quay.

Bắt đầu từ trạng thái nghỉ với pha φ<sub>1</sub> được cấp điện, cần ba xung (φ<sub>2</sub>, φ<sub>3</sub>, φ<sub>4</sub>) để đưa răng rotor “có dấu chấm” thẳng hàng với răng stator CCW kế tiếp, tức 45<sup>o</sup>. Với 3 xung (3-pulses) mỗi răng stator, và 8 răng stator (8-stator teeth), 24 xung (24-pulses) hay bước làm rotor quay hết 360<sup>o</sup>.

Bằng cách đảo trình tự xung, chiều quay được đảo, ở trên bên phải. Chiều, tốc độ bước và số bước được điều khiển bởi một bộ điều khiển motor bước cấp cho một bộ lái hay bộ khuếch đại. Hai thứ này có thể được gộp vào một bảng mạch duy nhất. Bộ điều khiển có thể là một bộ vi xử lý hay một mạch tích hợp chuyên dụng. Bộ lái không phải là một bộ khuếch đại tuyến tính, mà là một công tắc on-off đơn giản có khả năng chịu dòng điện đủ lớn để cấp điện cho motor bước. Về nguyên tắc, bộ lái có thể là một relay hay thậm chí một công tắc gạt cho mỗi pha. Trong thực tế, bộ lái là các công tắc transistor rời hoặc một mạch tích hợp. Cả bộ lái lẫn bộ điều khiển có thể được gộp vào một mạch tích hợp duy nhất nhận lệnh chiều quay và xung bước. Nó xuất dòng điện tới các pha thích hợp theo trình tự.

![](images/p444_2.png)

Hình 13.29: Motor bước từ trở biến đổi.

Hãy tháo một motor bước từ trở để xem các thành phần bên trong. Nếu không, ta trình bày cấu tạo bên trong của một motor bước từ trở biến đổi ở Hình 13.29. Rotor có các cực nhô ra để chúng có thể bị hút theo từ trường stator quay khi nó được đóng cắt. Một motor thực tế dài hơn nhiều so với hình minh hoạ đơn giản hoá của chúng ta.

![](images/p445_1.png)

Hình 13.30: Motor bước từ trở biến đổi kéo vít me.

Trục thường được gắn một vít truyền động. (Hình 13.30) Vít này có thể di chuyển các đầu từ của ổ đĩa mềm theo lệnh của bộ điều khiển ổ đĩa mềm.

Motor bước từ trở biến đổi được dùng khi chỉ cần mức mô-men xoắn vừa phải và góc bước thô là đủ. Một bộ truyền động vít, như dùng trong ổ đĩa mềm, là một ứng dụng như vậy. Khi bộ điều khiển bật nguồn (powers-up), nó không biết vị trí của xe trượt. Tuy nhiên, nó có thể lái xe trượt về phía bộ ngắt quang, hiệu chuẩn vị trí mà tại đó cạnh dao cắt bộ ngắt là vị trí “gốc” (home). Bộ điều khiển đếm xung bước từ vị trí này. Miễn là mô-men load không vượt quá mô-men motor, bộ điều khiển sẽ biết vị trí xe trượt.

**Tóm tắt: motor bước từ trở biến đổi**

- Rotor là một hình trụ sắt mềm với các cực lồi (nhô ra).
- Đây là motor bước ít phức tạp nhất, rẻ nhất.
- Loại motor bước duy nhất không có mô-men hãm khi quay tay trục motor không được cấp điện (de-energized).
- Góc bước lớn
- Thường gắn một vít me vào trục để có chuyển động bước tuyến tính.

### 13.5.3 Motor bước nam châm vĩnh cửu

Một *permanent magnet stepper motor* (motor bước nam châm vĩnh cửu) có một rotor nam châm vĩnh cửu hình trụ. Stator thường có hai cuộn dây. Các cuộn dây có thể có điểm ra ở giữa (center tapped) để cho phép một mạch lái *đơn cực* (unipolar), trong đó cực tính của từ trường được thay đổi bằng cách đóng cắt điện áp từ đầu này sang đầu kia của cuộn dây. Cần cách lái *lưỡng cực* (bipolar) với cực tính luân phiên để cấp điện cho các cuộn dây không có điểm ra ở giữa. Một motor bước nam châm vĩnh cửu thuần thường có góc bước lớn. Quay trục của một motor không được cấp điện (de-energized) sẽ thấy mô-men hãm. Nếu góc hãm lớn, chẳng hạn 7.5<sup>o</sup> tới 90<sup>o</sup>, nhiều khả năng đó là motor bước nam châm vĩnh cửu chứ không phải motor bước hybrid (tiểu mục tiếp theo).

Motor bước nam châm vĩnh cửu cần các dòng điện xoay chiều lệch pha đặt vào hai (hoặc nhiều hơn) cuộn dây. Trong thực tế, đây gần như luôn là sóng vuông được điện tử bán dẫn tạo ra từ DC. Cách lái *lưỡng cực* (bipolar) là sóng vuông luân phiên giữa cực tính (+) và (-), chẳng hạn +2.5 V tới -2.5 V. Cách lái *đơn cực* (unipolar) cung cấp cho các cuộn dây một từ thông luân phiên (+) và (-) tạo ra từ một cặp sóng vuông dương đặt vào hai đầu đối diện của một cuộn dây có điểm ra ở giữa. Định thời của sóng lưỡng cực hay đơn cực là lái sóng (wave drive), bước đủ (full step), hoặc nửa bước (half step).

**Lái sóng (Wave drive)**

![](images/p446_1.png)

Hình 13.31: Trình tự lái sóng PM (a) φ<sub>1</sub>+ , (b) φ<sub>2</sub>+ , (c) φ<sub>1</sub>- , (d) φ<sub>2</sub>-.

Về khái niệm, cách lái đơn giản nhất là *wave drive* (lái sóng). (Hình 13.31) Trình tự quay từ trái sang phải là φ-1 dương làm cực bắc rotor chỉ lên, φ-2 (+) làm cực bắc rotor chỉ sang phải, φ-1 âm hút cực bắc rotor xuống, φ-2 (-) làm rotor chỉ sang trái. Các dạng sóng lái sóng dưới đây cho thấy mỗi lần chỉ một cuộn dây được cấp điện. Dù đơn giản, cách này không tạo ra nhiều mô-men xoắn như các kỹ thuật lái khác.

![](images/p446_2.png)

Hình 13.32: Dạng sóng: lái sóng lưỡng cực.

Các dạng sóng (Hình 13.32) là lưỡng cực vì cả hai cực tính, (+) và (-), đều lái motor bước. Từ trường cuộn dây đảo chiều vì cực tính của dòng điện lái đảo chiều.

Các dạng sóng (Hình 13.33) là đơn cực vì chỉ cần một cực tính. Điều này đơn giản hoá điện tử lái, nhưng cần số bộ lái gấp đôi. Có số dạng sóng gấp đôi vì cần một cặp sóng (+) để tạo ra một từ trường luân phiên bằng cách đặt vào hai đầu đối diện của một cuộn dây có điểm ra ở giữa. Motor cần các từ trường luân phiên. Chúng có thể được tạo ra bởi sóng đơn cực hoặc lưỡng cực. Tuy nhiên, cuộn dây motor phải có điểm ra ở giữa để lái đơn cực.

Motor bước nam châm vĩnh cửu được sản xuất với nhiều cấu hình dây ra (lead-wire) khác nhau. (Hình 13.34)

![](images/p447_1.png)

Hình 13.33: Dạng sóng: lái sóng đơn cực.

![](images/p447_2.png)

Hình 13.34: Sơ đồ đi dây motor bước.

Motor 4 dây (4-wire) chỉ có thể được lái bằng dạng sóng lưỡng cực. Motor 6 dây (6-wire), cách bố trí phổ biến nhất, được thiết kế để lái đơn cực nhờ các điểm ra ở giữa. Tuy vậy, nó có thể được lái bằng sóng lưỡng cực nếu bỏ qua các điểm ra ở giữa. Motor 5 dây (5-wire) chỉ có thể được lái bằng sóng đơn cực, vì điểm ra ở giữa chung gây cản trở nếu cả hai cuộn dây được cấp điện đồng thời. Cấu hình 8 dây (8-wire) hiếm gặp, nhưng cho độ linh hoạt tối đa. Nó có thể được đi dây để lái đơn cực như motor 6 dây (6-wire) hay 5 dây (5-wire). Một cặp cuộn dây có thể được nối nối tiếp để lái lưỡng cực điện áp cao, dòng điện thấp, hoặc song song để lái điện áp thấp, dòng điện cao.

*Bifilar winding* (cuộn dây quấn song song hai sợi) được tạo ra bằng cách quấn các cuộn dây với hai sợi dây song song, thường là một sợi dây tráng men đỏ và một sợi xanh lục. Phương pháp này tạo ra tỷ số vòng chính xác 1:1 cho các cuộn dây có điểm ra ở giữa (center tapped). Phương pháp quấn này áp dụng được cho mọi cách bố trí trừ cách 4 dây (4-wire) ở trên.

**Lái bước đủ (Full step drive)**

Cách lái *full step* (bước đủ) cho nhiều mô-men xoắn hơn lái sóng vì cả hai cuộn dây được cấp điện cùng lúc. Điều này hút các cực rotor vào khoảng giữa hai cực từ. (Hình 13.35)

Lái lưỡng cực bước đủ như trình bày ở Hình 13.35 có cùng góc bước như lái sóng. Lái đơn cực (không trình bày) sẽ cần một cặp dạng sóng đơn cực cho mỗi dạng sóng lưỡng cực ở trên, đặt vào hai đầu của một cuộn dây có điểm ra ở giữa. Lái đơn cực dùng mạch lái ít phức tạp hơn, ít tốn kém hơn. Chi phí thêm của lái lưỡng cực là đáng khi cần nhiều mô-men xoắn hơn.

**Lái nửa bước (Half step drive)**

Góc bước với một hình học motor bước nhất định được giảm một nửa bằng cách lái *half step* (nửa bước). Điều này tương ứng với số xung bước mỗi vòng gấp đôi. (Hình 13.36) Lái nửa bước cho

![](images/p448_1.png)

Hình 13.35: Bước đủ, lái lưỡng cực.

độ phân giải cao hơn khi định vị trục motor. Ví dụ, lái nửa bước motor di chuyển đầu in qua giấy của máy in phun sẽ tăng gấp đôi mật độ điểm.

![](images/p448_2.png)

Hình 13.36: Nửa bước, lái lưỡng cực.

Lái nửa bước là sự kết hợp của lái sóng và lái bước đủ, với một cuộn dây được cấp điện, tiếp theo là cả hai cuộn dây được cấp điện, cho số bước gấp đôi. Các dạng sóng đơn cực cho lái nửa bước được trình bày ở trên. Rotor thẳng hàng với các cực từ như ở lái sóng và nằm giữa các cực như ở lái bước đủ.

Có thể vi bước (microstepping) với các bộ điều khiển chuyên dụng. Bằng cách thay đổi dòng điện tới các cuộn dây theo hình sin, có thể nội suy nhiều vi bước giữa các vị trí bình thường.

**Cấu tạo**

Cấu tạo của motor bước nam châm vĩnh cửu khác đáng kể so với các hình vẽ ở trên. Người ta muốn tăng số cực vượt quá số được minh hoạ để có góc bước nhỏ hơn. Người ta cũng muốn giảm số cuộn dây, hoặc ít nhất không tăng số cuộn dây, để dễ sản xuất.

![](images/p449_1.png)

Hình 13.37: Motor bước nam châm vĩnh cửu, cấu tạo chồng cốc (can-stack) 24 cực (24-pole).

Motor bước nam châm vĩnh cửu (Hình 13.37) chỉ có hai cuộn dây, nhưng có 24 cực (24-poles) ở mỗi pha trong hai pha. Kiểu cấu tạo này được biết là *can stack* (chồng cốc). Một cuộn dây pha được bọc bằng một vỏ thép mềm, với các ngón đưa vào tâm. Một pha, tại một thời điểm, sẽ có một phía bắc và một phía nam. Mỗi phía quấn vòng vào tâm của hình xuyến với mười hai ngón đan xen, tổng cộng 24 cực. Các ngón bắc-nam (north-south) luân phiên này sẽ hút rotor nam châm vĩnh cửu. Nếu cực tính của pha bị đảo, rotor sẽ nhảy 360<sup>o</sup>/24 = 15<sup>o</sup>. Ta không biết theo chiều nào, điều này không hữu ích. Tuy nhiên, nếu ta cấp điện φ-1 rồi tới φ-2, rotor sẽ di chuyển 7.5<sup>o</sup> vì φ-2 lệch (quay) 7.5<sup>o</sup> so với φ-1. Xem dưới đây về độ lệch. Và nó sẽ quay theo một chiều lặp lại được nếu các pha được luân phiên. Đặt bất kỳ dạng sóng nào ở trên sẽ làm quay rotor nam châm vĩnh cửu.

Lưu ý rằng rotor là một hình trụ gốm ferrite màu xám được từ hoá theo mẫu 24 cực (24-pole) như trình bày. Có thể quan sát điều này bằng phim xem từ trường hoặc mạt sắt rắc trên một lớp giấy bọc. Tuy vậy, với phim thì màu sẽ là xanh lục cho cả cực bắc lẫn cực nam.

Cấu tạo kiểu chồng cốc (Can-stack) của motor bước PM rất đặc trưng và dễ nhận biết qua các “cốc” xếp chồng. (Hình 13.38) Hãy để ý độ lệch quay giữa hai phần pha. Đây là chìa khoá để rotor đi theo sự đóng cắt từ trường giữa hai pha.

**Tóm tắt: motor bước nam châm vĩnh cửu**

- Rotor là một nam châm vĩnh cửu, thường là một ống ferrite được từ hoá với nhiều cực.
- Cấu tạo chồng cốc (Can-stack) cho nhiều cực từ một cuộn dây duy nhất với các ngón sắt mềm đan xen.
- Góc bước từ lớn tới vừa phải.
- Thường dùng trong máy in máy tính để đẩy giấy.

![](images/p450_1.png)

Hình 13.38: (a) Hình bên ngoài của chồng cốc (can stack), (b) chi tiết độ lệch từ trường.

### 13.5.4 Motor bước hybrid

*Hybrid stepper motor* (motor bước hybrid) kết hợp các đặc điểm của cả motor bước từ trở biến đổi lẫn motor bước nam châm vĩnh cửu để có góc bước nhỏ hơn. Rotor là một nam châm vĩnh cửu hình trụ, được từ hoá dọc theo trục, với các răng sắt mềm hướng tâm (Hình 13.39). Các cuộn dây stator được quấn trên các cực xen kẽ có răng tương ứng. Thường có hai pha cuộn dây phân bố giữa các cặp cực. Cuộn dây này có thể có điểm ra ở giữa (center tapped) để lái đơn cực. Điểm ra ở giữa có được nhờ *bifilar winding* (cuộn dây quấn song song hai sợi), một cặp dây được quấn song song về mặt vật lý, nhưng được nối nối tiếp. Các cực bắc-nam (north-south) của một pha đổi cực tính khi dòng điện lái pha đảo chiều. Cần lái lưỡng cực cho các cuộn dây không có điểm ra (un-tapped).

Lưu ý rằng 48 răng (48-teeth) trên một phần rotor lệch nửa bước răng so với phần kia. Xem chi tiết cực rotor ở trên. Độ lệch răng rotor này cũng được trình bày dưới đây. Do độ lệch này, rotor về thực chất có 96 cực đan xen có cực tính ngược nhau. Độ lệch này cho phép quay theo các bước 1/96 vòng bằng cách đảo cực tính từ trường của một pha. Cuộn dây hai pha là phổ biến như trình bày ở trên và dưới đây. Tuy vậy, có thể có tới năm pha.

Các răng stator trên 8 cực (8-poles) tương ứng với 48 răng rotor (48-rotor teeth), trừ các răng bị thiếu ở khoảng giữa các cực. Do đó, một cực của rotor, chẳng hạn cực nam, có thể thẳng hàng với stator ở 48 vị trí phân biệt. Tuy nhiên, các răng của cực nam lệch so với các răng bắc nửa răng. Vì vậy, rotor có thể thẳng hàng với stator ở 96 vị trí phân biệt. Độ lệch nửa răng này thể hiện ở chi tiết cực rotor ở trên, hay Hình 13.39.

Như thể điều này chưa đủ phức tạp, các cực chính của stator được chia thành hai pha (φ-1, φ-2). Các pha stator này lệch nhau một phần tư (one-quarter) răng. Chi tiết này chỉ nhận ra được trên các sơ đồ nguyên lý dưới đây. Kết quả là rotor di chuyển theo các bước một phần tư răng khi các pha được cấp điện luân phiên. Nói cách khác, rotor di chuyển 2×96=192 bước mỗi vòng với motor bước ở trên.

Hình vẽ trên đại diện cho một motor bước hybrid thực tế. Tuy nhiên, ta đưa ra một biểu diễn hình ảnh và sơ đồ nguyên lý đơn giản hoá (Hình 13.40) để minh hoạ các chi tiết không

![](images/p451_1.png)

Hình 13.39: Motor bước hybrid.

rõ ràng ở trên. Hãy để ý số cuộn dây và số răng ở rotor và stator đã được giảm cho đơn giản. Trong hai hình tiếp theo, ta cố minh hoạ chuyển động quay một phần tư răng do hai pha stator lệch nhau một phần tư răng tạo ra, và độ lệch nửa răng của rotor. Độ lệch một phần tư răng của stator kết hợp với định thời dòng điện lái cũng xác định chiều quay.

![](images/p451_2.png)

Hình 13.40: Sơ đồ nguyên lý motor bước hybrid.

**Các đặc điểm của sơ đồ motor bước hybrid** (Hình 13.40)

- Đỉnh của rotor nam châm vĩnh cửu là cực nam, đáy là cực bắc.
- Các răng bắc-nam (north-south) của rotor lệch nhau nửa răng.
- Nếu stator φ-1 tạm thời được cấp điện với bắc ở trên, nam ở dưới.
- Các răng stator φ-1 trên thẳng hàng bắc với các răng nam trên của rotor.
- Các răng stator φ-1’ dưới thẳng hàng nam với các răng bắc dưới của rotor.
- Mô-men xoắn đủ lớn đặt vào trục để thắng mô-men giữ (hold-in) sẽ làm rotor di chuyển một răng.
- Nếu cực tính của φ-1 bị đảo, rotor sẽ di chuyển nửa (one-half) răng, chưa biết chiều. Sự thẳng hàng sẽ là stator nam ở trên với rotor bắc ở dưới, stator bắc ở dưới với rotor nam.
- Các răng stator φ-2 không thẳng hàng với các răng rotor khi φ-1 được cấp điện. Thực tế, các răng stator φ-2 lệch một phần tư (one-quarter) răng. Điều này sẽ cho phép quay một lượng như vậy nếu φ-1 ngừng được cấp điện (de-energized) và φ-2 được cấp điện. Cực tính lái của φ-1 và φ-2 xác định chiều quay.

![](images/p452_1.png)

Hình 13.41: Trình tự quay của motor bước hybrid.

**Chuyển động quay của motor bước hybrid** (Hình 13.41)

- Đỉnh rotor là cực nam nam châm vĩnh cửu, đáy là cực bắc. Các từ trường φ-1, φ-2 có thể đóng cắt: on, off, đảo.
- **(a)** φ-1=on=bắc-trên (north-top), φ-2=off. **Thẳng hàng (từ trên xuống dưới):** φ-1 stator-N:rotor-trên-S (rotor-top-S), φ-1’ stator-S: rotor-dưới-N (rotor-bottom-N). Vị trí bắt đầu, góc quay=0.
- **(b)** φ-1=off, φ-2=on. **Thẳng hàng (từ phải sang trái):** φ-2 stator-N-phải (stator-N-right):rotor-trên-S (rotor-top-S), φ-2’ stator-S: rotor-dưới-N (rotor-bottom-N). Quay 1/4 răng, tổng góc quay=1/4 răng.
- **(c)** φ-1=đảo(on), φ-2=off. **Thẳng hàng (từ dưới lên trên):** φ-1 stator-S:rotor-dưới-N (rotor-bottom-N), φ-1’ stator-N:rotor-trên-S (rotor-top-S). Quay 1/4 răng so với vị trí trước. Tổng góc quay từ lúc bắt đầu: 1/2 răng.
- Không trình bày: φ-1=off, φ-2=đảo(on). **Thẳng hàng (từ trái sang phải):** Tổng góc quay: 3/4 răng.
- Không trình bày: φ-1=on, φ-2=off (giống (a)). **Thẳng hàng (từ trên xuống dưới):** Tổng góc quay 1 răng (1-tooth).

Một motor bước không được cấp điện (un-powered) có mô-men hãm thì hoặc là motor bước nam châm vĩnh cửu hoặc là motor bước hybrid. Motor bước hybrid sẽ có góc bước nhỏ, nhỏ hơn nhiều so với 7.5<sup>o</sup> của motor bước nam châm vĩnh cửu. Góc bước có thể là một phần của một độ, tương ứng với vài trăm bước mỗi vòng.

**Tóm tắt: motor bước hybrid**

- Góc bước nhỏ hơn so với motor bước từ trở biến đổi hay nam châm vĩnh cửu.
- Rotor là một nam châm vĩnh cửu có răng mịn. Các răng bắc và nam lệch nhau nửa răng để có góc bước nhỏ hơn.
- Các cực stator có răng mịn tương ứng cùng bước răng với rotor.
- Các cuộn dây stator được chia thành không ít hơn hai pha.
- Các cực của một cuộn dây stator lệch một phần tư răng để có góc bước còn nhỏ hơn nữa.

## 13.6 Motor DC không chổi than (Brushless DC motor)

Motor DC không chổi than được phát triển từ motor DC có chổi than truyền thống khi có các linh kiện bán dẫn power. Vậy, tại sao ta lại thảo luận motor DC không chổi than trong một chương về motor AC? Motor DC không chổi than tương tự motor đồng bộ AC. Khác biệt chính là motor đồng bộ tạo ra back EMF (sức phản điện động) hình sin, so với back EMF hình chữ nhật, hay hình thang, ở motor DC không chổi than. Cả hai đều có từ trường quay do stator tạo ra, tạo mô-men xoắn trong một rotor từ tính.

Motor đồng bộ thường có cỡ lớn nhiều kilowatt (multi-kilowatt), thường có rotor nam châm điện. Motor đồng bộ thực sự được coi là chạy một tốc độ, bằng một ước số của tần số lưới power. Motor DC không chổi than có xu hướng nhỏ – vài watt tới vài chục watt, với rotor nam châm vĩnh cửu. Tốc độ của motor DC không chổi than không cố định trừ khi được lái bởi một vòng khoá pha bám theo một tần số chuẩn. Kiểu cấu tạo là hình trụ hoặc dẹt (pancake). (Hình 13.42 và 13.43)

Kiểu cấu tạo thông thường nhất, hình trụ, có thể có hai dạng (Hình 13.42). Kiểu hình trụ phổ biến nhất là với rotor ở bên trong, ở trên bên phải. Kiểu motor này được dùng trong ổ đĩa cứng. Cũng có thể đặt rotor ở bên ngoài bao quanh stator. Đó là trường hợp của motor quạt DC không chổi than, không có trục. Kiểu cấu tạo này có thể ngắn và bè. Tuy nhiên, hướng của từ thông là hướng kính so với trục quay.

Motor dẹt (pancake) mô-men xoắn cao có thể có cuộn dây stator ở cả hai phía rotor (Hình 13.43-b). Các ứng dụng mô-men thấp hơn như motor ổ đĩa mềm chỉ cần một cuộn dây stator ở một phía rotor, (Hình 13.43-a). Hướng của từ thông là dọc trục, tức là song song với trục quay.

Chức năng chuyển mạch (commutation) có thể được thực hiện bởi nhiều loại cảm biến vị trí trục: encoder quang, encoder từ (resolver, synchro, v.v.), hoặc cảm biến từ hiệu ứng Hall. Motor nhỏ rẻ tiền dùng cảm biến hiệu ứng Hall. (Hình 13.44) Cảm biến hiệu ứng Hall là một linh kiện bán dẫn trong đó dòng electron bị ảnh hưởng bởi một từ trường vuông góc với hướng

![](images/p454_1.png)

Hình 13.42: Cấu tạo hình trụ: (a) rotor ngoài, (b) rotor trong.

![](images/p454_2.png)

Hình 13.43: Cấu tạo motor dẹt (pancake): (a) stator đơn, (b) stator kép.

dòng điện. Nó trông giống như một mạng resistor biến đổi bốn cực. Các điện áp ở hai đầu ra bù nhau. Đặt một từ trường vào cảm biến gây ra một thay đổi điện áp nhỏ ở đầu ra. Đầu ra Hall có thể lái một bộ so sánh để có tín hiệu lái ổn định hơn cho linh kiện power. Hoặc, nó có thể lái một tầng transistor ghép nếu được phân cực đúng. Các cảm biến hiệu ứng Hall hiện đại hơn có thể chứa một bộ khuếch đại tích hợp và mạch số. Linh kiện 3 chân (3-lead) này có thể lái trực tiếp transistor power cấp cho một cuộn dây pha. Cảm biến phải được gắn gần rotor nam châm vĩnh cửu để cảm nhận vị trí của nó.

![](images/p455_1.png)

Hình 13.44: Cảm biến hiệu ứng Hall chuyển mạch motor DC không chổi than 3-φ.

Motor 3-φ hình trụ đơn giản ở Hình 13.44 được chuyển mạch bởi một linh kiện hiệu ứng Hall cho mỗi pha trong ba pha stator. Vị trí thay đổi của rotor nam châm vĩnh cửu được linh kiện Hall cảm nhận khi cực tính của cực rotor đi qua thay đổi. Tín hiệu Hall này được khuếch đại để các cuộn dây stator được lái với dòng điện thích hợp. Không trình bày ở đây, các tín hiệu Hall có thể được xử lý bằng logic tổ hợp để có dạng sóng lái hiệu quả hơn.

Motor hình trụ ở trên có thể lái một ổ cứng nếu nó được trang bị một vòng khoá pha (PLL) để duy trì tốc độ không đổi. Mạch tương tự có thể lái motor dẹt (pancake) của ổ đĩa mềm (Hình 13.45). Một lần nữa, nó sẽ cần một PLL để duy trì tốc độ không đổi.

![](images/p455_2.png)

Hình 13.45: Motor dẹt (pancake) không chổi than

Motor dẹt 3-φ (Hình 13.45) có 6 cực stator (6-stator poles) và 8 cực rotor (8-rotor poles). Rotor là một vòng ferrite dẹt được từ hoá với tám cực luân phiên từ hoá dọc trục. Ta không trình bày việc rotor được đậy bằng một tấm thép mềm để lắp vào ổ bi ở giữa stator. Tấm thép cũng giúp hoàn tất mạch từ. Các cực stator cũng được gắn trên một tấm thép, giúp khép kín mạch từ. Các cuộn dây stator dẹt có hình thang để vừa khít các cuộn dây hơn, và xấp xỉ các cực rotor. 6 cuộn dây stator (6-stator coils) gồm ba pha cuộn dây.

Nếu ba pha stator được cấp điện lần lượt, một từ trường quay sẽ được tạo ra. Rotor nam châm vĩnh cửu sẽ đi theo như trong trường hợp motor đồng bộ. Một rotor hai cực sẽ đi theo từ trường này với cùng tốc độ quay như từ trường quay. Tuy nhiên, rotor 8 cực (8-pole) của ta sẽ quay ở một ước số của tốc độ này do có thêm cực ở rotor.

Motor quạt DC không chổi than (Hình 13.46) có các đặc điểm sau:

![](images/p456_1.png)

Hình 13.46: Motor quạt không chổi than, 2-φ.

- Stator có 2 pha (2-phases) phân bố giữa 4 cực (4-poles)
- Có 4 cực lồi (4-salient poles) không có cuộn dây để loại bỏ các điểm mô-men bằng không.
- Rotor có bốn cực lái chính.
- Rotor có 8 cực (8-poles) chồng lên để giúp loại bỏ các điểm mô-men bằng không.
- Các cảm biến hiệu ứng Hall được đặt cách nhau 45<sup>o</sup> vật lý.
- Vỏ quạt được đặt trên rotor, rotor được đặt trùm lên stator.

Mục tiêu của motor quạt không chổi than là giảm thiểu chi phí sản xuất. Đây là động lực để chuyển các sản phẩm hiệu năng thấp hơn từ cấu hình 3-φ sang 2-φ. Tuỳ theo cách lái, nó có thể được gọi là motor 4-φ.

Có thể bạn còn nhớ rằng motor DC thông thường không thể có số cực phần ứng chẵn (2,4, v.v.) nếu muốn tự khởi động (self-starting), 3,5,7 là phổ biến. Do đó, một motor 4 cực (4-pole) giả định có thể dừng lại ở một điểm mô-men cực tiểu, nơi nó không thể khởi động từ trạng thái nghỉ. Việc thêm bốn cực lồi nhỏ không có cuộn dây chồng một mô-men gợn lên đường cong mô-men theo vị trí. Khi mô-men gợn này được cộng vào đường cong mô-men khi cấp điện (energized-torque) thông thường, kết quả là các điểm mô-men cực tiểu được loại bỏ một phần. Điều này cho phép khởi động motor ở mọi vị trí dừng có thể. Việc thêm tám cực nam châm vĩnh cửu vào rotor nam châm vĩnh cửu 4 cực (4-pole) thông thường chồng một mô-men gợn hài bậc hai nhỏ lên mô-men gợn 4 cực (4-pole) thông thường. Điều này loại bỏ thêm các điểm mô-men cực tiểu. Miễn là mô-men cực tiểu không giảm về không, ta sẽ có thể khởi động motor. Ta càng thành công trong việc loại bỏ các điểm mô-men cực tiểu, motor càng dễ khởi động.

Stator 2-φ yêu cầu các cảm biến Hall đặt cách nhau 90<sup>o</sup> điện. Nếu rotor là rotor 2 cực (2-pole), các cảm biến Hall sẽ được đặt cách 90<sup>o</sup> vật lý. Vì ta có một rotor nam châm vĩnh cửu 4 cực (4-pole), các cảm biến phải được đặt cách 45<sup>o</sup> vật lý để đạt khoảng cách 90<sup>o</sup> điện. Hãy để ý khoảng cách Hall ở trên. Phần lớn mô-men xoắn là do tương tác của các cuộn dây 2-φ bên trong stator với phần 4 cực (4-pole) của rotor. Hơn nữa, phần 4 cực (4-pole) của rotor phải ở dưới để các cảm biến Hall cảm nhận đúng các tín hiệu chuyển mạch. Phần rotor 8 cực (8-poles) chỉ để cải thiện việc khởi động motor.

![](images/p457_1.png)

Hình 13.47: Lái đẩy-kéo (push-pull) 2-φ cho motor DC không chổi than.

Ở Hình 13.47, cách lái đẩy-kéo (push-pull) 2-φ (còn được biết là lái 4-φ) dùng hai cảm biến hiệu ứng Hall để lái bốn cuộn dây. Các cảm biến được đặt cách nhau 90<sup>o</sup> điện, tức là 90<sup>o</sup> vật lý với rotor một cực. Vì cảm biến Hall có hai đầu ra bù nhau, một cảm biến cung cấp chuyển mạch cho hai cuộn dây đối diện.

## 13.7 Motor cảm ứng nhiều pha Tesla

Hầu hết motor AC là motor cảm ứng. Motor cảm ứng được ưa chuộng nhờ sự bền chắc và đơn giản. Thực tế, 90% motor công nghiệp là motor cảm ứng.

Nikola Tesla đã hình thành các nguyên lý cơ bản của motor cảm ứng nhiều pha vào năm 1883, và đã có một mô hình nửa mã lực (400 watt) vào năm 1888. Tesla đã bán quyền sản xuất cho George Westinghouse với giá $65,000.

Hầu hết motor công nghiệp lớn ( > 1 hp hay 1 kW) là *poly-phase induction motors* (motor cảm ứng nhiều pha). Nhiều pha nghĩa là stator chứa nhiều cuộn dây riêng biệt cho mỗi cực motor, được lái bởi các sóng sin lệch nhau về thời gian tương ứng. Trong thực tế, đó là hai hoặc ba pha. Motor công nghiệp lớn là 3 pha (3-phase). Dù ta đưa ra nhiều hình minh hoạ motor hai pha (two-phase) cho đơn giản, cần nhấn mạnh rằng gần như mọi motor nhiều pha (poly-phase) đều là ba pha (three-phase). *Induction motor* (motor cảm ứng) nghĩa là các cuộn dây stator cảm ứng một dòng điện trong các conductor rotor, giống như transformer, không giống motor DC cổ góp có chổi than.

### 13.7.1 Cấu tạo

Một motor cảm ứng gồm một rotor, được biết là phần ứng, và một stator chứa các cuộn dây nối với một nguồn năng lượng nhiều pha (poly-phase) như trình bày ở Hình 13.48. Motor cảm ứng 2 pha (2-phase) đơn giản dưới đây tương tự motor 1/2 mã lực mà Nikola Tesla giới thiệu năm 1888.

![](images/p458_1.png)

Hình 13.48: Motor cảm ứng nhiều pha Tesla.

Stator ở Hình 13.48 được quấn các cặp cuộn dây tương ứng với các pha của năng lượng điện có sẵn. Stator motor cảm ứng 2 pha (2-phase) ở trên có 2 cặp (2-pairs) cuộn dây, mỗi cặp cho một trong hai pha AC. Các cuộn dây riêng lẻ của một cặp được nối nối tiếp và tương ứng với các cực đối nhau của một nam châm điện. Nghĩa là, một cuộn dây tương ứng với cực N (N-pole), cuộn kia với cực S (S-pole) cho tới khi pha AC đổi cực tính. Cặp cuộn dây kia được định hướng lệch 90<sup>o</sup> trong không gian so với cặp thứ nhất. Cặp cuộn dây này được nối với AC lệch 90<sup>o</sup> về thời gian trong trường hợp motor 2 pha (2-phase). Vào thời Tesla, nguồn của hai pha AC là một alternator 2 pha (2-phase).

Stator ở Hình 13.48 có các cực *lồi* (salient), nhô ra rõ ràng, như dùng trên motor cảm ứng đầu tiên của Tesla. Thiết kế này được dùng tới ngày nay cho các motor dưới một phần nhỏ mã lực (sub-fractional horsepower) (<50 watt). Tuy nhiên, với các motor lớn hơn, xung mô-men ít hơn và hiệu suất cao hơn nếu các cuộn dây được đặt vào các rãnh cắt trên lá thép stator. (Hình 13.49)

Lá thép stator là các vòng mỏng cách điện có rãnh, được dập từ các tấm thép kỹ thuật điện. Một chồng các lá này được cố định bằng các vít ở hai đầu, các vít này cũng có thể giữ các nắp vỏ hai đầu.

![](images/p459_1.png)

Hình 13.49: Khung stator cho thấy các rãnh để đặt cuộn dây.

![](images/p459_2.png)

Hình 13.50: Stator với (a) cuộn dây 2-φ và (b) cuộn dây 3-φ.

Ở Hình 13.50, các cuộn dây cho cả motor hai pha (two-phase) lẫn motor ba pha (three-phase) đã được lắp vào các rãnh stator. Các cuộn dây được quấn trên một khuôn bên ngoài, rồi được đưa vào các rãnh. Lớp cách điện chèn giữa chu vi cuộn dây và rãnh bảo vệ chống mài mòn.

Cuộn dây stator thực tế phức tạp hơn các cuộn dây đơn cho mỗi cực ở Hình 13.50. So sánh motor 2-φ với motor 2-φ cực lồi của Tesla, số cuộn dây là như nhau. Trong các motor lớn thực tế, một cuộn dây cực được chia thành các cuộn giống nhau đặt vào nhiều rãnh nhỏ hơn so với ở trên. Nhóm này được gọi là *phase belt* (dải pha). Xem Hình 13.16. Các cuộn dây phân bố của dải pha triệt tiêu một số hài bậc lẻ, tạo ra phân bố từ trường hình sin hơn trên cực. Điều này được trình bày trong phần motor đồng bộ. Các rãnh ở rìa cực có thể có ít vòng dây hơn các rãnh khác. Các rãnh rìa có thể chứa cuộn dây từ hai pha. Nghĩa là, các dải pha chồng lấn nhau.

Chìa khoá cho sự phổ biến của motor cảm ứng AC là sự đơn giản, thể hiện qua rotor đơn giản (Hình 13.51). Rotor gồm một trục, một rotor lá thép, và một *squirrel cage* (lồng sóc) bằng đồng hoặc nhôm gắn bên trong, trình bày ở (b) khi được tháo khỏi rotor. So với phần ứng motor DC, không có cổ góp. Điều này loại bỏ chổi than, hồ quang, tia lửa, bụi graphite, việc chỉnh và thay chổi than, và việc gia công lại (re-machining) cổ góp.

![](images/p460_1.png)

Hình 13.51: Rotor lá thép với (a) lồng sóc (squirrel cage) gắn bên trong, (b) lồng dẫn điện được tháo khỏi rotor.

Các conductor lồng sóc có thể được đặt xiên, xoắn, so với trục. Sự lệch so với các rãnh stator làm giảm xung mô-men.

Cả lõi rotor lẫn lõi stator đều gồm một chồng lá thép cách điện. Các lá thép được phủ oxide hoặc vecni cách điện để giảm thiểu tổn hao dòng điện xoáy. Hợp kim dùng làm lá thép được chọn để có tổn hao trễ từ thấp.

### 13.7.2 Nguyên lý hoạt động

Giải thích ngắn gọn về hoạt động là stator tạo ra một từ trường quay kéo rotor quay theo.

Nguyên lý hoạt động của motor cảm ứng dựa trên một từ trường quay. Một cách tạo ra từ trường quay là quay một nam châm vĩnh cửu như trình bày ở Hình 13.52. Nếu các đường sức từ chuyển động cắt một đĩa dẫn điện, đĩa sẽ đi theo chuyển động của nam châm. Các đường sức cắt conductor sẽ cảm ứng một điện áp, và do đó một dòng điện, trong đĩa dẫn điện. Dòng điện này tạo ra một nam châm điện có cực tính chống lại chuyển động của nam châm vĩnh cửu – *Lenz’s Law* (định luật Lenz). Cực tính của nam châm điện sao cho nó kéo ngược lại nam châm vĩnh cửu. Đĩa đi theo với tốc độ thấp hơn một chút so với nam châm vĩnh cửu.

![](images/p461_1.png)

Hình 13.52: Từ trường quay tạo mô-men xoắn trong đĩa dẫn điện.

Mô-men xoắn do đĩa tạo ra tỷ lệ với số đường sức cắt đĩa và tốc độ chúng cắt đĩa. Nếu đĩa quay cùng tốc độ với nam châm vĩnh cửu, sẽ không có từ thông cắt đĩa, không có dòng điện cảm ứng, không có từ trường điện từ, không có mô-men xoắn. Do đó, tốc độ đĩa sẽ luôn chậm hơn tốc độ nam châm vĩnh cửu đang quay, để các đường sức cắt đĩa cảm ứng một dòng điện, tạo ra một từ trường điện từ trong đĩa, từ trường này đi theo nam châm vĩnh cửu. Nếu đặt một load lên đĩa, làm nó chậm lại, sẽ có thêm mô-men xoắn khi có nhiều đường sức cắt đĩa hơn. Mô-men xoắn tỷ lệ với *slip* (độ trượt), mức độ đĩa chậm hơn nam châm quay. Độ trượt nhiều hơn tương ứng với nhiều từ thông cắt đĩa dẫn điện hơn, tạo ra nhiều mô-men xoắn hơn.

Đồng hồ tốc độ ô tô tương tự (analog) kiểu dòng điện xoáy dựa trên nguyên lý minh hoạ ở trên. Với đĩa bị một lò xo giữ lại, độ lệch của đĩa và kim tỷ lệ với tốc độ quay của nam châm.

Một từ trường quay được tạo ra bởi hai cuộn dây đặt vuông góc với nhau, được lái bởi các dòng điện lệch pha 90<sup>o</sup>. Điều này không có gì đáng ngạc nhiên nếu bạn quen với hình Lissajous trên oscilloscope.

Ở Hình 13.53, một hình Lissajous tròn được tạo ra bằng cách lái các đầu vào ngang và dọc của oscilloscope bằng các sóng sin lệch pha 90<sup>o</sup>. Bắt đầu tại (a) với độ lệch “X” cực đại và “Y” cực tiểu, vệt sáng di chuyển lên trên và sang trái về phía (b). Giữa (a) và (b), hai dạng sóng bằng 0.707 V<sub>pk</sub> tại 45<sup>o</sup>. Điểm này (0.707, 0.707) nằm trên bán kính của đường tròn giữa (a) và (b). Vệt sáng di chuyển tới (b) với độ lệch “X” cực tiểu và “Y” cực đại. Với độ lệch “X” âm cực đại và “Y” cực tiểu, vệt sáng di chuyển tới (c). Rồi với “X” cực tiểu và “Y” âm cực đại, nó di chuyển tới (d), và trở về (a), hoàn tất một chu kỳ.

![](images/p462_1.png)

Hình 13.53: Các sóng sin lệch pha (90<sup>o</sup>) tạo ra hình Lissajous tròn.

![](images/p462_2.png)

Hình 13.54: Sin trục X (X-axis) và cosin trục Y (Y-axis) vạch ra đường tròn.

Hình 13.54 trình bày hai sóng sin lệch pha (phase shifted) 90<sup>o</sup> đặt vào các tấm lái tia của oscilloscope vốn vuông góc với nhau trong không gian. Nếu không phải như vậy, sẽ hiển thị một đường thẳng một chiều. Sự kết hợp của các sóng sin lệch pha 90<sup>o</sup> và độ lệch vuông góc tạo ra một hình hai chiều – một đường tròn. Đường tròn này được vạch ra bởi một chùm electron quay ngược chiều kim đồng hồ.

Để tham khảo, Hình 13.55 cho thấy vì sao các sóng sin cùng pha (in-phase) sẽ không tạo ra hình tròn. Độ lệch “X” và “Y” bằng nhau di chuyển điểm sáng từ gốc tại (a) lên phía phải (1,1) tại (b), trở xuống trái về gốc tại (c), xuống trái tới (-1,-1) tại (d), và trở lên phải về gốc. Đường thẳng được tạo ra bởi các độ lệch bằng nhau dọc theo cả hai trục; y=x là một đường thẳng.

![](images/p463_1.png)

Hình 13.55: Không có chuyển động tròn từ các dạng sóng cùng pha (in-phase).

Nếu một cặp sóng sin lệch pha 90<sup>o</sup> tạo ra một hình Lissajous tròn, một cặp dòng điện tương tự sẽ có thể tạo ra một từ trường quay tròn. Đó là trường hợp của motor 2 pha (2-phase). Tương tự, ba cuộn dây đặt cách nhau 120<sup>o</sup> trong không gian, và được cấp các dòng điện lệch pha 120<sup>o</sup> tương ứng cũng sẽ tạo ra một từ trường quay.

Khi các sóng sin lệch pha 90<sup>o</sup>, Hình 13.56, tiến từ điểm (a) tới (d), từ trường quay ngược chiều kim đồng hồ (hình a-d) như sau:

- (a) φ-1 cực đại, φ-2 bằng không
- (a’) φ-1 70%, φ-2 70%
- (b) φ-1 bằng không, φ-2 cực đại
- (c) φ-1 âm cực đại, φ-2 bằng không
- (d) φ-1 bằng không, φ-2 âm cực đại

**Tốc độ motor**

Tốc độ quay của từ trường quay stator liên quan tới số cặp cực mỗi pha stator. Hình 13.57 “tốc độ đủ” có tổng cộng sáu cực hay ba cặp cực (pole-pairs) và ba pha. Tuy nhiên, chỉ có một cặp cực mỗi pha – con số ta cần. Từ trường sẽ quay một vòng mỗi chu kỳ sóng sin. Trong trường hợp power 60 Hz, từ trường quay 60 vòng mỗi giây hay 3600 vòng mỗi phút (rpm). Với power 50 Hz, nó quay 50 vòng mỗi giây, hay 3000 rpm. 3600 và 3000 rpm là *synchronous speed* (tốc độ đồng bộ) của motor. Dù

![](images/p464_1.png)

Hình 13.56: Từ trường quay từ các sóng sin lệch pha 90<sup>o</sup>.

rotor của motor cảm ứng không bao giờ đạt tốc độ này, nó chắc chắn là một giới hạn trên. Nếu ta tăng gấp đôi số cực motor, tốc độ đồng bộ giảm một nửa vì từ trường quay 180<sup>o</sup> trong không gian ứng với 360<sup>o</sup> của sóng sin điện.

![](images/p464_2.png)

Hình 13.57: Tăng gấp đôi số cực stator làm giảm một nửa tốc độ đồng bộ.

Tốc độ đồng bộ được cho bởi:

N<sub>s</sub> = 120·f/P

N<sub>s</sub> = tốc độ đồng bộ tính bằng rpm

f = tần số của power đặt vào, Hz P = tổng số cực mỗi pha, một bội số của 2

```
Example:
```

Hình 13.57 “nửa tốc độ” có bốn cực mỗi pha (3 pha (3-phase)). Tốc độ đồng bộ với power 50 Hz là:

S = 120·50/4 = 1500 rpm

Giải thích ngắn gọn về motor cảm ứng là từ trường quay do stator tạo ra kéo rotor quay theo.

Giải thích dài hơn và đúng hơn là từ trường của stator cảm ứng một dòng điện xoay chiều vào các conductor lồng sóc của rotor, vốn tạo thành cuộn thứ cấp của một transformer. Dòng điện rotor cảm ứng này đến lượt nó tạo ra một từ trường. Từ trường quay của stator tương tác với từ trường rotor này. Từ trường rotor cố thẳng hàng với từ trường quay của stator. Kết quả là rotor lồng sóc quay. Nếu không có load mô-men cơ học nào trên motor, không có tổn hao ổ bi, tổn hao do gió, hay các tổn hao khác, rotor sẽ quay ở tốc độ đồng bộ. Tuy nhiên, *slip* (độ trượt) giữa rotor và từ trường stator ở tốc độ đồng bộ tạo ra mô-men xoắn. Chính từ thông cắt các conductor rotor khi rotor trượt tạo ra mô-men xoắn. Do đó, một motor có tải sẽ trượt tỷ lệ với load cơ học. Nếu rotor chạy ở tốc độ đồng bộ, sẽ không có từ thông stator cắt rotor, không có dòng điện cảm ứng trong rotor, không có mô-men xoắn.

**Mô-men xoắn**

Khi power mới được cấp cho motor, rotor đứng yên, trong khi từ trường stator quay ở tốc độ đồng bộ N<sub>s</sub>. Từ trường stator cắt rotor ở tốc độ đồng bộ N<sub>s</sub>. Dòng điện cảm ứng trong các vòng ngắn mạch của rotor là cực đại, tần số của dòng điện cũng vậy, bằng tần số lưới. Khi rotor tăng tốc, tốc độ mà từ thông stator cắt rotor là hiệu giữa tốc độ đồng bộ N<sub>s</sub> và tốc độ thực tế của rotor N, tức (N<sub>s</sub> - N). Tỷ số giữa tốc độ cắt từ thông thực tế của rotor và tốc độ đồng bộ được định nghĩa là *slip* (độ trượt):

s = (N<sub>s</sub> - N)/N<sub>s</sub>

trong đó: N<sub>s</sub> = tốc độ đồng bộ, N = tốc độ rotor

Tần số của dòng điện cảm ứng vào các conductor rotor chỉ cao bằng tần số lưới lúc motor khởi động, và giảm khi rotor tiến gần tốc độ đồng bộ. *Rotor frequency* (tần số rotor) được cho bởi:

f<sub>r</sub> = s·f

trong đó: s = độ trượt, f = tần số lưới power của stator

Độ trượt ở 100% mô-men xoắn thường là 5% hoặc thấp hơn ở motor cảm ứng. Do đó với tần số lưới f = 50 Hz, tần số của dòng điện cảm ứng trong rotor f<sub>r</sub> = 0.05·50 = 2.5 Hz. Tại sao nó thấp như vậy? Từ trường stator quay ở 50 Hz. Tốc độ rotor thấp hơn 5%. Từ trường quay chỉ cắt rotor ở 2.5 Hz. 2.5 Hz là hiệu giữa tốc độ đồng bộ và tốc độ thực tế của rotor. Nếu rotor quay nhanh hơn một chút, ở tốc độ đồng bộ, sẽ không có từ thông nào cắt rotor cả, f<sub>r</sub> = 0.

![](images/p466_1.png)

Hình 13.58: Mô-men xoắn và tốc độ theo %Độ trượt. %N<sub>s</sub>=%Tốc độ đồng bộ.

Đồ thị Hình 13.58 cho thấy mô-men khởi động, được biết là *locked rotor torque* (LRT, mô-men rotor khoá), cao hơn 100% của *full load torque* (FLT, mô-men đầy tải), định mức mô-men liên tục an toàn. Mô-men rotor khoá khoảng 175% FLT với motor ví dụ có đồ thị ở trên. Dòng điện khởi động, được biết là *locked rotor current* (LRC, dòng điện rotor khoá), bằng 500% *full load current* (FLC, dòng điện đầy tải), dòng điện chạy an toàn. Dòng điện cao vì điều này tương tự cuộn thứ cấp bị ngắn mạch trên một transformer. Khi rotor bắt đầu quay, mô-men xoắn có thể giảm một chút với một số loại motor xuống một giá trị được biết là *pull up torque* (mô-men kéo lên). Đây là giá trị mô-men thấp nhất mà motor gặp phải khi khởi động. Khi rotor đạt 80% tốc độ đồng bộ, mô-men tăng từ 175% lên tới 300% mô-men đầy tải. *Breakdown torque* (mô-men cực đại) này là do độ trượt 20% lớn hơn bình thường. Dòng điện chỉ giảm nhẹ tại điểm này, nhưng sẽ giảm nhanh sau điểm này. Khi rotor tăng tốc tới trong phạm vi vài phần trăm so với tốc độ đồng bộ, cả mô-men lẫn dòng điện sẽ giảm đáng kể. Độ trượt sẽ chỉ vài phần trăm trong hoạt động bình thường. Với motor đang chạy, bất kỳ phần nào của đường cong mô-men dưới 100% mô-men định mức đều bình thường. Load của motor xác định điểm làm việc trên đường cong mô-men. Dù mô-men và dòng điện của motor có thể vượt 100% trong vài giây khi khởi động, hoạt động liên tục trên 100% có thể làm hỏng motor. Bất kỳ load mô-men nào trên mô-men cực đại sẽ làm motor bị kẹt (stall). Mô-men, độ trượt và dòng điện sẽ tiến về không ở điều kiện load “không có mô-men cơ học”. Điều kiện này tương tự một transformer hở mạch thứ cấp.

Có một số thiết kế motor cảm ứng cơ bản (Hình 13.59) cho thấy khác biệt đáng kể so với đường cong mô-men ở trên. Các thiết kế khác nhau được tối ưu để khởi động và chạy các loại load khác nhau. Mô-men rotor khoá (LRT) với các thiết kế và kích cỡ motor khác nhau nằm trong khoảng từ 60% tới 350% mô-men đầy tải (FLT). Dòng điện khởi động hay dòng điện rotor khoá (LRC) có thể từ 500% tới 1400% dòng điện đầy tải (FLC). Mức dòng điện tiêu thụ này có thể gây vấn đề khởi động cho các motor cảm ứng lớn.

**Các lớp thiết kế NEMA**

Nhiều lớp (hay thiết kế) tiêu chuẩn cho motor, tương ứng với các đường cong mô-men (Hình 13.59), đã được xây dựng để lái tốt hơn các loại load khác nhau. National Electrical Manufacturers Association (NEMA, Hiệp hội các nhà sản xuất điện quốc gia) đã quy định các lớp motor A, B, C và D để đáp ứng các yêu cầu lái này. Các lớp N và H tương tự của International Electrotechnical Commission (IEC, Uỷ ban kỹ thuật điện quốc tế) lần lượt tương ứng với thiết kế NEMA B và C.

![](images/p467_1.png)

Hình 13.59: Đặc tính của các thiết kế NEMA.

Mọi motor, trừ lớp D, hoạt động ở độ trượt 5% hoặc thấp hơn khi đầy tải.

- Motor **lớp B (IEC lớp N)** là motor mặc định dùng trong hầu hết ứng dụng. Với mô-men khởi động LRT = 150% tới 170% FLT, nó có thể khởi động hầu hết các load, mà không có dòng điện khởi động (LRC) quá mức. Hiệu suất và power factor cao. Nó thường lái bơm, quạt và máy công cụ.
- Mô-men khởi động của **lớp A** giống lớp B. Mô-men rơi (drop out) và dòng điện khởi động (LRC) cao hơn. Motor này chịu được các quá tải quá độ như gặp ở máy ép phun.
- **Lớp C (IEC lớp H)** có mô-men khởi động cao hơn lớp A và B với LRT = 200% FLT. Motor này được dùng cho các load khó khởi động (hard-starting) cần được lái ở tốc độ không đổi như băng tải, máy nghiền, và bơm và máy nén piston.
- Motor **lớp D** có mô-men khởi động (LRT) cao nhất kết hợp với dòng điện khởi động thấp do độ trượt cao (5% tới 13% tại FLT). Độ trượt cao dẫn tới tốc độ thấp hơn. Độ ổn định tốc độ kém. Tuy nhiên, motor này rất tốt trong việc lái các load có tốc độ biến đổi mạnh như các load cần bánh đà tích trữ năng lượng. Các ứng dụng gồm máy dập, máy cắt và thang máy.
- Motor **lớp E** là một phiên bản hiệu suất cao hơn của lớp B.
- Motor **lớp F** có LRC, LRT và mô-men cực đại thấp hơn nhiều so với lớp B. Chúng lái các load không đổi, dễ khởi động.

**Power factor**

Motor cảm ứng đặt lên lưới power một power factor trễ pha (điện cảm). Power factor ở các motor tốc độ cao, lớn, đầy tải có thể tốt tới 90% với các motor tốc độ cao lớn. Ở 3/4 đầy tải, power factor của motor tốc độ cao lớn nhất có thể đạt 92%. Power factor của các motor tốc độ thấp nhỏ có thể thấp tới 50%. Khi khởi động, power factor có thể trong khoảng 10% tới 25%, tăng dần khi rotor đạt tốc độ.

Power factor (PF) thay đổi đáng kể theo load cơ học của motor (Hình 13.60). Một motor không tải tương tự một transformer không có load điện trở trên cuộn thứ cấp. Rất ít điện trở được phản ánh từ thứ cấp (rotor) sang sơ cấp (stator). Do đó lưới power thấy một load điện kháng, PF thấp tới 10%. Khi rotor được đặt tải, một thành phần điện trở ngày càng tăng được phản ánh từ rotor sang stator, làm tăng power factor.

![](images/p468_1.png)

Hình 13.60: Power factor và hiệu suất của motor cảm ứng.

**Hiệu suất**

Motor ba pha (three phase) lớn hiệu suất cao hơn motor 3 pha (3-phase) nhỏ hơn, và gần như mọi motor một pha. Hiệu suất motor cảm ứng lớn có thể cao tới 95% khi đầy tải, dù 90% phổ biến hơn. Hiệu suất của motor cảm ứng tải nhẹ hoặc không tải (no-load) kém vì phần lớn dòng điện dùng để duy trì từ thông từ hoá. Khi load mô-men tăng, nhiều dòng điện hơn được tiêu thụ để tạo mô-men, trong khi dòng điện liên quan tới từ hoá vẫn cố định. Hiệu suất ở 75% FLT có thể cao hơn một chút so với ở 100% FLT. Hiệu suất giảm vài phần trăm ở 50% FLT, và giảm thêm vài phần trăm ở 25% FLT. Hiệu suất chỉ trở nên kém dưới 25% FLT. Sự thay đổi hiệu suất theo load được trình bày ở Hình 13.60

Motor cảm ứng thường được chọn quá cỡ để bảo đảm load cơ học của chúng có thể được khởi động và lái trong mọi điều kiện vận hành. Nếu một motor nhiều pha được đặt tải dưới 75% mô-men định mức, nơi hiệu suất đạt đỉnh, hiệu suất chỉ giảm nhẹ cho tới 25% FLT.

### 13.7.3 Bộ hiệu chỉnh power factor Nola

Frank Nola của NASA đã đề xuất một bộ hiệu chỉnh power factor (PFC) như một thiết bị tiết kiệm năng lượng cho motor cảm ứng một pha vào cuối những năm 1970. Nó dựa trên tiền đề rằng một motor cảm ứng chưa đầy tải hiệu suất kém hơn và có power factor thấp hơn so với một motor đầy tải. Do đó, có năng lượng để tiết kiệm ở các motor tải một phần, đặc biệt là motor 1-φ. Năng lượng tiêu thụ để duy trì từ trường stator tương đối cố định so với thay đổi của load. Dù không có gì để tiết kiệm ở một motor đầy tải, điện áp cấp cho một motor tải một phần có thể được giảm để giảm năng lượng cần để duy trì từ trường. Điều này sẽ tăng power factor và hiệu suất. Đây là một khái niệm tốt cho các motor một pha nổi tiếng kém hiệu quả mà nó nhắm tới.

Khái niệm này không áp dụng nhiều cho các motor 3 pha (3-phase) lớn. Do hiệu suất cao của chúng (90%+), không có nhiều năng lượng để tiết kiệm. Hơn nữa, một motor hiệu suất 95% vẫn đạt hiệu suất 94% ở 50% mô-men đầy tải (FLT) và 90% ở 25% FLT. Mức tiết kiệm năng lượng tiềm năng khi đi từ 100% FLT xuống 25% FLT là chênh lệch hiệu suất 95% - 90% = 5%. Đây không phải 5% số watt đầy tải mà là 5% số watt ở load đã giảm. Bộ hiệu chỉnh power factor Nola có thể áp dụng được cho một motor 3 pha (3-phase) chạy không tải phần lớn thời gian (dưới 25% FLT), như máy dập. Thời gian hoàn vốn (pay-back) cho bộ điều khiển điện tử đắt tiền được ước tính là không hấp dẫn với hầu hết ứng dụng. Tuy vậy, nó có thể kinh tế khi là một phần của bộ khởi động motor điện tử hay bộ điều khiển tốc độ. [7]

### 13.7.4 Motor cảm ứng làm alternator

Một motor cảm ứng có thể hoạt động như một alternator nếu nó được kéo bởi một mô-men ở tốc độ lớn hơn 100% tốc độ đồng bộ. (Hình 13.61) Điều này tương ứng với vài % độ trượt “âm”, chẳng hạn độ trượt -1%. Nghĩa là khi ta quay motor nhanh hơn tốc độ đồng bộ, rotor đi trước từ trường quay của stator 1%. Bình thường trong motor nó trễ 1%. Vì rotor cắt từ trường stator theo chiều ngược lại (sớm), rotor cảm ứng một điện áp vào stator, cấp năng lượng điện ngược trở lại lưới power.

![](images/p469_1.png)

Hình 13.61: Mô-men âm biến motor cảm ứng thành máy phát.

Một *induction generator* (máy phát cảm ứng) như vậy phải được kích từ bởi một nguồn power 50 hoặc 60 Hz “đang có điện”. Không thể phát power khi công ty điện lực bị mất điện. Loại alternator này có vẻ không phù hợp làm nguồn power dự phòng. Là một máy phát turbine gió cấp power phụ, nó có ưu điểm là không cần công tắc tự động ngắt khi mất điện để bảo vệ đội sửa chữa. Nó an toàn khi hỏng (fail-safe).

Các hệ thống nhỏ ở xa (lưới power) có thể được làm tự kích từ (self-exciting) bằng cách đặt capacitor song song với các pha stator. Nếu bỏ load, từ dư có thể tạo ra một lượng nhỏ dòng điện. Dòng điện này được phép chạy qua các capacitor mà không tiêu tán power. Khi máy phát được đưa lên tốc độ đầy đủ, dòng điện tăng để cung cấp dòng điện từ hoá cho stator. Có thể đặt load tại thời điểm này. Độ ổn định điện áp kém. Một motor cảm ứng có thể được chuyển thành máy phát tự kích từ (self-excited) bằng cách thêm capacitor.[6]

Quy trình khởi động là đưa turbine gió lên tốc độ ở chế độ motor bằng cách đặt điện áp lưới power bình thường vào stator. Bất kỳ tốc độ turbine nào do gió gây ra vượt quá tốc độ đồng bộ sẽ tạo ra mô-men âm, cấp power ngược trở lại lưới power, làm đảo chiều bình thường của công tơ kilowatt-giờ (kilowatt-hour). Trong khi motor cảm ứng đặt lên lưới power một power factor trễ pha, alternator cảm ứng đặt lên một power factor sớm pha. Máy phát cảm ứng không được dùng rộng rãi trong các nhà máy điện thông thường. Tốc độ của turbine hơi nước kéo máy ổn định và điều khiển được như các alternator đồng bộ yêu cầu. Alternator đồng bộ cũng hiệu suất cao hơn.

Tốc độ của turbine gió khó điều khiển, và chịu sự thay đổi tốc độ gió do các cơn gió giật. Alternator cảm ứng đối phó tốt hơn với các biến động này nhờ độ trượt vốn có. Điều này gây ít ứng suất lên hệ bánh răng và các thành phần cơ khí hơn so với máy phát đồng bộ. Tuy nhiên, mức biến đổi tốc độ cho phép này chỉ khoảng 1%. Do đó, một máy phát cảm ứng nối trực tiếp vào lưới được coi là tốc độ cố định (fixed-speed) trong turbine gió. Xem máy phát cảm ứng nguồn kép (Doubly-fed) để có một alternator tốc độ biến đổi thực sự. Nhiều máy phát hoặc nhiều cuộn dây trên một trục chung có thể được đóng cắt để cung cấp tốc độ cao và thấp nhằm thích ứng với điều kiện gió thay đổi.

### 13.7.5 Khởi động và điều khiển tốc độ motor

Một số motor cảm ứng có thể tiêu thụ trên 1000% dòng điện đầy tải khi khởi động; dù vài trăm phần trăm phổ biến hơn. Motor nhỏ vài kilowatt hoặc nhỏ hơn có thể được khởi động bằng cách nối trực tiếp vào lưới power. Khởi động các motor lớn hơn có thể gây sụt điện áp lưới, ảnh hưởng tới các load khác. Nên thay circuit breaker tiêu chuẩn bằng circuit breaker có định mức khởi động motor (Motor-start) (tương tự cầu chì tác động chậm (slow blow)) để khởi động các motor vài kilowatt. Breaker này chấp nhận quá dòng (over-current) cao trong suốt thời gian khởi động.

Motor trên 50 kW dùng bộ khởi động motor để giảm dòng điện lưới từ hàng trăm phần trăm xuống vài trăm phần trăm dòng điện đầy tải. Một autotransformer làm việc gián đoạn có thể giảm điện áp stator trong một phần của một phút trong khoảng thời gian khởi động, sau đó đặt điện áp lưới đầy đủ như ở Hình 13.62. Đóng các tiếp điểm S đặt điện áp giảm trong khoảng thời gian khởi động. Các tiếp điểm S mở và các tiếp điểm R đóng sau khi khởi động. Điều này giảm dòng điện khởi động xuống, chẳng hạn, 200% dòng điện đầy tải. Vì autotransformer chỉ được dùng trong khoảng thời gian khởi động ngắn, nó có thể có kích cỡ nhỏ hơn đáng kể so với một thiết bị làm việc liên tục.

![](images/p471_1.png)

Hình 13.62: Bộ khởi động motor cảm ứng dùng autotransformer.

**Chạy motor 3 pha (3-phase) bằng điện 1 pha (1-phase)**

Motor ba pha (Three-phase) sẽ chạy bằng điện một pha dễ dàng như motor một pha. Vấn đề duy nhất với cả hai loại motor là khởi động. Đôi khi motor 3 pha (3-phase) được mua để dùng với điện một pha nếu dự kiến sẽ có điện ba pha (three-phase). Định mức power cần lớn hơn 50% so với một motor một pha tương đương để bù cho một cuộn dây không dùng. Điện một pha được đặt vào một cặp cuộn dây đồng thời với một capacitor khởi động nối tiếp với cuộn dây thứ ba. Công tắc khởi động ở Hình 13.63 được mở khi motor đã khởi động. Đôi khi một capacitor nhỏ hơn capacitor khởi động được giữ lại trong khi chạy.

![](images/p471_2.png)

Hình 13.63: Khởi động motor ba pha (three-phase) bằng điện một pha.

Mạch ở Hình 13.63 để chạy motor ba pha (three-phase) bằng điện một pha được biết là *static phase converter* (bộ đổi pha tĩnh) nếu trục motor không mang tải. Hơn nữa, motor hoạt động như một máy phát 3 pha (3-phase). Có thể lấy điện ba pha từ ba cuộn dây stator để cấp cho các thiết bị 3 pha (3-phase) khác. Capacitor cung cấp một pha *tổng hợp* (synthetic) xấp xỉ ở giữa ∠90<sup>o</sup> giữa các cực ∠180<sup>o</sup> của nguồn power một pha để khởi động. Khi chạy, motor tạo ra điện 3-φ xấp xỉ tiêu chuẩn, như trình bày ở Hình 13.63. Matt Isserstedt trình bày một thiết kế hoàn chỉnh để cấp điện cho một xưởng cơ khí tại nhà. [8]

Vì bộ đổi pha tĩnh không có load mô-men, nó có thể được khởi động bằng một capacitor nhỏ hơn

![](images/p472_1.png)

Hình 13.64: Bộ đổi pha tĩnh tự khởi động (Self-starting). Capacitor chạy = 25-30µF mỗi HP. Phỏng theo Hình 7, Hanrahan [9]

đáng kể so với capacitor khởi động thông thường. Nếu nó đủ nhỏ, nó có thể được để lại trong mạch làm capacitor chạy (run-capacitor). Xem Hình 13.64. Tuy nhiên, các capacitor chạy (run-capacitors) nhỏ hơn cho đầu ra điện 3 pha (3-phase) tốt hơn như ở Hình 13.65. Hơn nữa, điều chỉnh các capacitor này để cân bằng các dòng điện đo được ở ba pha sẽ cho máy hiệu quả nhất.[9] Tuy nhiên, cần một capacitor khởi động lớn trong khoảng một giây để khởi động nhanh bộ đổi pha. Hanrahan cung cấp chi tiết chế tạo.[9]

![](images/p472_2.png)

Hình 13.65: Bộ đổi pha tĩnh hiệu quả hơn. Capacitor khởi động = 50-100µF/HP. Capacitor chạy = 12-16µF/HP. Phỏng theo Hình 1, Hanrahan [9]

**Nhiều cuộn kích từ**

Motor cảm ứng có thể chứa nhiều cuộn kích từ, ví dụ một cuộn dây 4 cực (4-pole) và một cuộn dây 8 cực (8-pole) tương ứng với tốc độ đồng bộ 1800 và 900 rpm. Cấp điện cho cuộn kích từ này hay cuộn kia ít phức tạp hơn việc đấu lại các cuộn dây stator ở Hình 13.66.

Nếu cuộn kích từ được chia đoạn với các dây ra được đưa ra ngoài, nó có thể được đấu lại (hoặc đóng cắt) từ 4 cực (4-pole) thành 2 cực (2-pole) như trình bày ở trên cho một motor 2 pha (2-phase). Các đoạn 22.5<sup>o</sup> có thể được đóng cắt thành các đoạn 45<sup>o</sup>. Ở trên chỉ trình bày đi dây cho một pha cho rõ ràng. Do đó, motor cảm ứng của ta có thể chạy ở nhiều tốc độ. Khi chuyển motor 60 Hz ở trên từ 4 cực sang 2 cực, tốc độ đồng bộ tăng từ 1800 rpm lên 3600 rpm. Nếu motor được cấp 50 Hz, tốc độ đồng bộ 4 cực (4-pole) và 2 cực (2-pole) tương ứng sẽ là bao nhiêu?

![](images/p473_1.png)

Hình 13.66: Nhiều cuộn kích từ cho phép thay đổi tốc độ.

N<sub>s</sub> = 120f/P = 120*50/4 = 1500 rpm (4 cực (4-pole))

N<sub>s</sub> = 3000 rpm (2 cực (2-pole))

**Điện áp biến đổi**

Tốc độ của các motor cảm ứng lồng sóc nhỏ cho các ứng dụng như kéo quạt có thể được thay đổi bằng cách giảm điện áp lưới. Điều này làm giảm mô-men xoắn có được cho load, qua đó giảm tốc độ. (Hình 13.67)

![](images/p473_2.png)

Hình 13.67: Điện áp biến đổi điều khiển tốc độ motor cảm ứng.

**Điều khiển tốc độ bằng điện tử**

Điện tử bán dẫn hiện đại làm tăng các lựa chọn điều khiển tốc độ. Bằng cách thay đổi tần số lưới 50 hoặc 60 Hz sang các giá trị cao hơn hoặc thấp hơn, tốc độ đồng bộ của motor có thể được thay đổi. Tuy nhiên, giảm tần số của dòng điện cấp cho motor cũng làm giảm điện kháng X<sub>L</sub>, điều này làm tăng dòng điện stator. Điều này có thể khiến mạch từ stator bão hoà với hậu quả thảm khốc. Trong thực tế, điện áp cấp cho motor cần được giảm khi tần số giảm.

![](images/p474_1.png)

Hình 13.68: Bộ lái tốc độ biến đổi điện tử.

Ngược lại, tần số lái có thể được tăng để tăng tốc độ đồng bộ của motor. Tuy nhiên, điện áp cần được tăng để thắng điện kháng đang tăng, nhằm giữ dòng điện ở giá trị bình thường và duy trì mô-men xoắn. Bộ nghịch lưu (inverter) (Hình 13.68) xấp xỉ sóng sin cấp cho motor bằng các đầu ra điều chế độ rộng xung. Đây là một dạng sóng băm, hoặc on hoặc off, cao hoặc thấp, phần trăm thời gian “on” tương ứng với điện áp sóng sin tức thời.

Một khi điện tử được áp dụng vào điều khiển motor cảm ứng, có nhiều phương pháp điều khiển, từ đơn giản tới phức tạp:

**Tóm tắt: Điều khiển tốc độ**

- *Scaler Control* (điều khiển vô hướng) Phương pháp chi phí thấp mô tả ở trên, chỉ điều khiển điện áp và tần số, không có hồi tiếp.
- *Vector Control* (điều khiển vector) Còn được biết là điều khiển pha vector. Các thành phần tạo từ thông và tạo mô-men của dòng điện stator được đo hoặc ước lượng theo thời gian thực (real-time) để cải thiện đường cong mô-men-tốc độ (torque-speed) của motor. Phương pháp này đòi hỏi tính toán nhiều.
- *Direct Torque Control* (điều khiển mô-men trực tiếp) Một mô hình motor thích nghi phức tạp cho phép điều khiển trực tiếp hơn từ thông và mô-men xoắn mà không cần hồi tiếp. Phương pháp này đáp ứng nhanh với thay đổi load.

**Tóm tắt: Motor cảm ứng nhiều pha Tesla**

- Một *polyphase induction motor* (motor cảm ứng nhiều pha) gồm một cuộn dây nhiều pha đặt trong một stator lá thép và một lồng sóc dẫn điện đặt trong một rotor lá thép.
- Các dòng điện ba pha chạy trong stator tạo ra một từ trường quay, từ trường này cảm ứng một dòng điện, và do đó một từ trường, trong rotor. Mô-men rotor được tạo ra khi rotor trượt chậm hơn một chút so với từ trường quay của stator.
- Không giống motor một pha, motor cảm ứng nhiều pha *tự khởi động* (self-starting).
- *Motor starters* (bộ khởi động motor) giảm thiểu việc đặt tải lên lưới power trong khi cung cấp mô-men khởi động lớn hơn mức cần khi chạy. *Starters* (bộ khởi động) giảm dòng điện lưới chỉ cần cho các motor lớn.
- Motor ba pha sẽ chạy bằng điện một pha, nếu được khởi động.
- *Static phase converter* (bộ đổi pha tĩnh) là một motor ba pha chạy bằng điện một pha không có load trên trục, tạo ra đầu ra 3 pha (3-phase).
- *Multiple field windings* (nhiều cuộn kích từ) có thể được đấu lại để có nhiều tốc độ motor rời rạc bằng cách thay đổi số cực.

### 13.7.6 Motor cảm ứng tuyến tính

Stator dây quấn và rotor lồng sóc của motor cảm ứng có thể được cắt tại chu vi và trải phẳng thành một motor cảm ứng tuyến tính. Chiều chuyển động thẳng được điều khiển bởi trình tự lái các pha stator.

Motor cảm ứng tuyến tính đã được đề xuất làm bộ truyền động cho tàu chở khách tốc độ cao. Tới thời điểm này, motor cảm ứng tuyến tính cùng với hệ thống nâng bằng lực đẩy từ đi kèm, cần cho việc chạy êm, đã quá tốn kém cho mọi thứ trừ các hệ thống thử nghiệm. Tuy nhiên, motor cảm ứng tuyến tính được lên kế hoạch thay thế các hệ thống phóng máy bay kiểu máy phóng chạy bằng hơi nước trên thế hệ tàu sân bay hải quân tiếp theo, CVNX-1, vào năm 2013. Điều này sẽ tăng hiệu suất và giảm bảo trì.[4] [5]

## 13.8 Motor cảm ứng rotor dây quấn

Một motor cảm ứng *wound rotor* (rotor dây quấn) có stator giống motor cảm ứng lồng sóc, nhưng có rotor với các cuộn dây cách điện được đưa ra ngoài qua vành trượt và chổi than. Tuy nhiên, không có power nào được đặt vào vành trượt. Mục đích duy nhất của chúng là cho phép đặt điện trở nối tiếp với các cuộn dây rotor khi khởi động. (Hình 13.69) Điện trở này được ngắn mạch sau khi motor đã khởi động để rotor về điện giống như loại lồng sóc tương ứng.

![](images/p475_1.png)

Hình 13.69: Motor cảm ứng rotor dây quấn.

Tại sao lại đặt điện trở nối tiếp với rotor? Motor cảm ứng lồng sóc tiêu thụ từ 500% tới trên 1000% dòng điện đầy tải (FLC) khi khởi động. Dù đây không phải là vấn đề nghiêm trọng với motor nhỏ, nó là vấn đề với motor lớn (hàng chục kW). Đặt điện trở nối tiếp với các cuộn dây rotor không chỉ giảm dòng điện khởi động, tức dòng điện rotor khoá (LRC), mà còn tăng mô-men khởi động, tức mô-men rotor khoá (LRT). Hình 13.70 cho thấy bằng cách tăng điện trở rotor từ R<sub>0</sub> lên R<sub>1</sub> rồi R<sub>2</sub>, đỉnh mô-men cực đại được dịch sang trái về tốc độ không. Lưu ý rằng đỉnh mô-men này cao hơn nhiều so với mô-men khởi động có được khi không có điện trở rotor (R<sub>0</sub>). Độ trượt tỷ lệ với điện trở rotor, và mô-men kéo ra (pullout) tỷ lệ với độ trượt. Do đó, mô-men cao được tạo ra khi khởi động.

![](images/p476_1.png)

Hình 13.70: Đỉnh mô-men cực đại được dịch về tốc độ không bằng cách tăng điện trở rotor.

Điện trở làm giảm mô-men có được ở tốc độ chạy đầy đủ. Nhưng điện trở đó đã được ngắn mạch vào lúc rotor đã khởi động xong. Rotor bị ngắn mạch hoạt động như rotor lồng sóc. Nhiệt sinh ra khi khởi động phần lớn được tiêu tán bên ngoài motor trong điện trở khởi động. Sự phức tạp và việc bảo trì liên quan tới chổi than và vành trượt là nhược điểm của rotor dây quấn so với rotor lồng sóc đơn giản.

Motor này phù hợp để khởi động các load quán tính lớn. Điện trở khởi động cao làm cho mô-men kéo ra cao có được ở tốc độ không. Để so sánh, rotor lồng sóc chỉ cho mô-men kéo ra (đỉnh) ở 80% tốc độ đồng bộ của nó.

### 13.8.1 Điều khiển tốc độ

Tốc độ motor có thể được thay đổi bằng cách đưa điện trở biến đổi trở lại mạch rotor. Điều này giảm dòng điện rotor và tốc độ. Mô-men khởi động cao có được ở tốc độ không, tức mô-men cực đại đã dịch xuống, không có được ở tốc độ cao. Xem đường cong R<sub>2</sub> tại 90% Ns, Hình 13.71. Các resistor R<sub>0</sub>R<sub>1</sub>R<sub>2</sub>R<sub>3</sub> tăng giá trị từ không. Điện trở cao hơn ở R<sub>3</sub> giảm tốc độ thêm nữa. Độ ổn định tốc độ kém khi load mô-men thay đổi. Kỹ thuật điều khiển tốc độ này chỉ hữu ích trong phạm vi 50% tới 100% tốc độ đầy đủ. Điều khiển tốc độ hoạt động tốt với các load tốc độ biến đổi như thang máy và máy in.

### 13.8.2 Máy phát cảm ứng nguồn kép (Doubly-fed induction generator)

Trước đây ta đã mô tả một motor cảm ứng lồng sóc hoạt động như máy phát nếu được kéo nhanh hơn tốc độ đồng bộ. (Xem Motor cảm ứng làm alternator) Đây là một *singly-fed induction generator* (máy phát cảm ứng nguồn đơn), chỉ có kết nối điện tới các cuộn dây stator. Một motor cảm ứng rotor dây quấn cũng có thể hoạt động như máy phát khi được kéo trên tốc độ đồng bộ. Vì có kết nối tới cả stator lẫn rotor, một máy như vậy được biết là *doubly-fed induction generator* (máy phát cảm ứng nguồn kép) (DFIG).

![](images/p477_1.png)

Hình 13.71: Điện trở rotor điều khiển tốc độ motor cảm ứng rotor dây quấn.

![](images/p477_2.png)

Hình 13.72: Điện trở rotor cho phép máy phát cảm ứng nguồn kép (doubly-fed) chạy vượt tốc (over-speed).

Máy phát cảm ứng nguồn đơn (singly-fed) chỉ có phạm vi độ trượt dùng được 1% khi được kéo bởi mô-men gió thất thường. Vì tốc độ của motor cảm ứng rotor dây quấn có thể được điều khiển trong phạm vi 50-100% bằng cách chèn điện trở vào rotor, ta có thể kỳ vọng điều tương tự ở máy phát cảm ứng nguồn kép (doubly-fed). Không chỉ có thể làm rotor chậm đi 50%, ta còn có thể cho nó chạy vượt tốc 50%. Nghĩa là, ta có thể thay đổi tốc độ của máy phát cảm ứng nguồn kép ±50% so với tốc độ đồng bộ. Trong thực tế, ±30% thực tế hơn.

Nếu máy phát chạy vượt tốc (over-speeds), điện trở đặt trong mạch rotor sẽ hấp thụ năng lượng dư trong khi stator cấp 60 Hz ổn định cho lưới power. (Hình 13.72) Trong trường hợp chạy dưới tốc (under-speed), điện trở âm chèn vào mạch rotor có thể bù phần năng lượng thiếu hụt, vẫn cho phép stator cấp cho lưới power power 60 Hz.

![](images/p478_1.png)

Hình 13.73: Bộ chuyển đổi thu hồi năng lượng từ rotor của máy phát cảm ứng nguồn kép (doubly-fed).

Trong thực tế, điện trở rotor có thể được thay bằng một bộ chuyển đổi (Hình 13.73) hấp thụ power từ rotor, và cấp power vào lưới power thay vì tiêu tán nó. Điều này cải thiện hiệu suất của máy phát.

![](images/p478_2.png)

Hình 13.74: Bộ chuyển đổi mượn năng lượng từ lưới power cho rotor của máy phát cảm ứng nguồn kép, cho phép nó hoạt động tốt dưới tốc độ đồng bộ.

Bộ chuyển đổi có thể “mượn” power từ lưới cho rotor đang chạy dưới tốc (under-speed), rotor chuyển nó sang stator. (Hình 13.74) Power mượn, cùng với năng lượng trục lớn hơn, đi tới stator vốn nối với lưới power. Stator có vẻ như đang cấp 130% power cho lưới. Hãy nhớ rằng rotor “mượn” 30%, để lại cho lưới 100% với DFIG lý thuyết không tổn hao.

**Đặc điểm của motor cảm ứng rotor dây quấn.**

- Mô-men khởi động rất tốt cho các load quán tính lớn.
- Dòng điện khởi động thấp so với motor cảm ứng lồng sóc.
- Tốc độ thay đổi được bằng điện trở trong phạm vi 50% tới 100% tốc độ đầy đủ.
- Bảo trì chổi than và vành trượt nhiều hơn so với motor lồng sóc.
- Phiên bản máy phát của máy rotor dây quấn được biết là *doubly-fed induction generator* (máy phát cảm ứng nguồn kép), một máy tốc độ biến đổi.

## 13.9 Motor cảm ứng một pha (Single-phase)

Một motor ba pha có thể chạy từ một nguồn power một pha. (Hình 13.75) Tuy nhiên, nó sẽ không tự khởi động (self-start). Nó có thể được khởi động bằng tay theo một trong hai chiều, đạt tốc độ trong vài giây. Nó sẽ chỉ tạo ra 2/3 định mức power 3-φ vì một cuộn dây không được dùng.

![](images/p479_1.png)

Hình 13.75: Motor 3-φ chạy bằng điện 1-φ, nhưng không khởi động.

Cuộn dây đơn của motor cảm ứng một pha không tạo ra từ trường quay, mà là một từ trường đập mạch đạt cường độ cực đại tại 0<sup>o</sup> và 180<sup>o</sup> điện. (Hình 13.76)

![](images/p479_2.png)

Hình 13.76: Stator một pha tạo ra một từ trường đập mạch, không quay.

Một cách nhìn khác là cuộn dây đơn được kích thích bởi dòng điện một pha tạo ra hai phasor từ trường quay ngược chiều nhau, trùng nhau hai lần mỗi vòng tại 0<sup>o</sup> (Hình 13.76-a) và 180<sup>o</sup> (hình e). Khi các phasor quay tới 90<sup>o</sup> và -90<sup>o</sup>, chúng triệt tiêu nhau ở hình b. Tại 45<sup>o</sup> và -45<sup>o</sup> (hình c), chúng cộng một phần dọc theo trục +x và triệt tiêu dọc theo trục y. Một tình huống tương tự có ở hình d. Tổng của hai phasor này là một phasor đứng yên trong không gian, nhưng đổi cực tính theo thời gian. Do đó, không có mô-men khởi động nào được tạo ra.

Tuy nhiên, nếu rotor được quay theo chiều thuận ở tốc độ thấp hơn một chút so với tốc độ đồng bộ, nó sẽ tạo ra mô-men cực đại ở độ trượt 10% so với phasor quay thuận. Sẽ tạo ra ít mô-men hơn ở trên hoặc dưới độ trượt 10%. Rotor sẽ thấy độ trượt 200% - 10% so với phasor từ trường quay ngược. Phasor quay ngược tạo ra rất ít mô-men (xem đường cong mô-men theo độ trượt) ngoài một gợn tần số gấp đôi. Do đó, cuộn dây một pha sẽ tạo ra mô-men, một khi rotor đã được khởi động. Nếu rotor được khởi động theo chiều ngược, nó sẽ tạo ra một mô-men lớn tương tự khi tiến gần tốc độ của phasor quay ngược.

Motor cảm ứng một pha có một lồng sóc bằng đồng hoặc nhôm đặt trong một hình trụ lá thép, đặc trưng của motor cảm ứng nhiều pha (poly-phase).

### 13.9.1 Motor capacitor tách pha thường trực (Permanent-split capacitor)

Một cách giải quyết vấn đề một pha là chế tạo một motor 2 pha (2-phase), lấy điện 2 pha (2-phase) từ điện một pha. Điều này cần một motor có hai cuộn dây đặt cách nhau 90<sup>o</sup> điện, được cấp hai pha dòng điện lệch nhau 90<sup>o</sup> về thời gian. Đây được gọi là motor capacitor tách pha thường trực (permanent-split) ở Hình 13.77.

![](images/p480_1.png)

Hình 13.77: Motor cảm ứng capacitor tách pha thường trực (Permanent-split).

Loại motor này bị tăng độ lớn dòng điện và dịch thời gian về phía sau khi motor đạt tốc độ, với xung mô-men ở tốc độ đầy đủ. Giải pháp là giữ capacitor (trở kháng) nhỏ để giảm thiểu tổn hao. Tổn hao nhỏ hơn so với motor cực che (shaded pole). Cấu hình motor này hoạt động tốt tới 1/4 mã lực (200watt), dù thường được áp dụng cho motor nhỏ hơn. Chiều quay của motor dễ dàng được đảo bằng cách chuyển capacitor sang nối tiếp với cuộn dây kia. Loại motor này có thể được chuyển thể để dùng làm servo motor, được mô tả ở chỗ khác trong chương này.

Motor cảm ứng một pha có thể có các cuộn dây đặt trong stator như trình bày ở Hình 13.78 với các motor cỡ lớn hơn. Tuy vậy, các cỡ nhỏ hơn dùng các cuộn dây tập trung với cực lồi, ít phức tạp hơn khi chế tạo.

### 13.9.2 Motor cảm ứng khởi động bằng capacitor (Capacitor-start)

Ở Hình 13.79, có thể dùng một capacitor lớn hơn để khởi động motor cảm ứng một pha qua cuộn dây phụ nếu nó được ngắt ra bởi một công tắc ly tâm khi motor đã đạt

![](images/p481_1.png)

Hình 13.78: Motor cảm ứng một pha với các cuộn dây stator đặt trong rãnh.

tốc độ. Hơn nữa, cuộn dây phụ có thể có nhiều vòng hơn và dây to hơn nhiều so với dùng trong motor tách pha bằng điện trở (split-phase) để hạn chế độ tăng nhiệt quá mức. Kết quả là có nhiều mô-men khởi động hơn cho các load nặng như máy nén điều hoà không khí. Cấu hình motor này hoạt động tốt tới mức nó có sẵn ở các cỡ nhiều mã lực (multi-horsepower) (nhiều kilowatt (multi-kilowatt)).

![](images/p481_2.png)

Hình 13.79: Motor cảm ứng khởi động bằng capacitor (Capacitor-start).

### 13.9.3 Motor cảm ứng chạy bằng capacitor (Capacitor-run)

Một biến thể của motor khởi động bằng capacitor (capacitor-start) (Hình 13.80) là khởi động motor bằng một capacitor tương đối lớn để có mô-men khởi động cao, nhưng để lại một capacitor giá trị nhỏ hơn sau khi khởi động để cải thiện đặc tính chạy mà không tiêu thụ dòng điện quá mức. Độ phức tạp thêm của motor chạy bằng capacitor (capacitor-run) là đáng với các motor cỡ lớn hơn.

Capacitor khởi động motor có thể là một capacitor điện phân không phân cực hai anode (double-anode non-polar), có thể là hai capacitor điện phân phân cực nối tiếp + với + (hoặc - với -). Các capacitor điện phân định mức AC như vậy có tổn hao cao tới mức chỉ có thể dùng cho chế độ làm việc gián đoạn (1 giây bật, 60 giây tắt) như khởi động motor. Capacitor để chạy motor không được có cấu tạo điện phân, mà phải là loại polymer tổn hao thấp hơn.

![](images/p482_1.png)

Hình 13.80: Motor cảm ứng chạy bằng capacitor (Capacitor-run).

### 13.9.4 Motor cảm ứng tách pha bằng điện trở (Resistance split-phase)

Nếu một cuộn dây phụ có ít vòng hơn nhiều, bằng dây nhỏ hơn, được đặt lệch 90<sup>o</sup> điện so với cuộn dây chính, nó có thể khởi động một motor cảm ứng một pha. (Hình 13.81) Với điện cảm thấp hơn và điện trở cao hơn, dòng điện sẽ bị lệch pha ít hơn so với ở cuộn dây chính. Có thể có được độ lệch pha khoảng 30<sup>o</sup>. Cuộn dây này tạo ra mô-men khởi động vừa phải, và được ngắt bởi một công tắc ly tâm ở 3/4 tốc độ đồng bộ. Cách bố trí đơn giản này (không capacitor) phù hợp cho các motor tới 1/3 mã lực (250 watt) kéo các load dễ khởi động.

![](images/p482_2.png)

Hình 13.81: Motor cảm ứng tách pha bằng điện trở (Resistance split-phase).

Motor này có mô-men khởi động lớn hơn motor cực che (phần tiếp theo), nhưng không bằng một motor hai pha chế tạo từ cùng các bộ phận. Mật độ dòng điện trong cuộn dây phụ khi khởi động cao tới mức sự tăng nhiệt nhanh kéo theo không cho phép khởi động lại thường xuyên hoặc dùng cho các load khởi động chậm.

### 13.9.5 Bộ hiệu chỉnh power factor Nola

Frank Nola của NASA đã đề xuất một bộ hiệu chỉnh power factor để cải thiện hiệu suất của motor cảm ứng AC vào giữa những năm 1970. Nó dựa trên tiền đề rằng motor cảm ứng kém hiệu quả khi chưa đầy tải. Sự kém hiệu quả này tương quan với power factor thấp. Power factor nhỏ hơn một là do dòng điện từ hoá mà stator cần. Dòng điện cố định này chiếm tỷ lệ lớn hơn trong tổng dòng điện motor khi load motor giảm. Ở tải nhẹ, không cần toàn bộ dòng điện từ hoá. Có thể giảm nó bằng cách giảm điện áp đặt vào, cải thiện power factor và hiệu suất. Bộ hiệu chỉnh power factor cảm nhận power factor, và giảm điện áp motor, nhờ đó khôi phục power factor cao hơn và giảm tổn hao.

Vì motor một pha (single-phase) kém hiệu quả khoảng 2 tới 4 lần so với motor ba pha (three-phase), có tiềm năng tiết kiệm năng lượng với motor 1-φ. Không có tiết kiệm nào với motor đầy tải vì cần toàn bộ dòng điện từ hoá stator. Không thể giảm điện áp. Nhưng có tiềm năng tiết kiệm từ một motor chưa đầy tải. Một motor danh định 117 VAC được thiết kế để làm việc ở mức cao tới 127 VAC, thấp tới 104 VAC. Điều đó có nghĩa là nó không đầy tải khi vận hành ở trên 104 VAC, ví dụ một tủ lạnh 117 VAC. Bộ điều khiển power factor có thể hạ điện áp lưới xuống 104-110 VAC một cách an toàn. Điện áp lưới ban đầu càng cao, tiềm năng tiết kiệm càng lớn. Tất nhiên, nếu công ty điện lực cấp điện gần 110 VAC hơn, motor sẽ hoạt động hiệu quả hơn mà không cần bất kỳ thiết bị bổ sung (add-on) nào.

Bất kỳ motor cảm ứng một pha nào chạy không tải phần lớn, 25% FLC hoặc thấp hơn, đều là ứng viên cho PFC. Tuy vậy, nó cần vận hành nhiều giờ mỗi năm. Và thời gian chạy không tải càng nhiều, như ở máy cưa gỗ, máy dập hay băng tải, khả năng hoàn vốn bộ điều khiển sau vài năm vận hành càng lớn. Việc hoàn vốn sẽ dễ hơn gấp ba lần so với motor 3-φ hiệu suất cao hơn. Chi phí của PFC không thể thu hồi với một motor chỉ chạy vài giờ mỗi ngày. [7]

**Tóm tắt: Motor cảm ứng một pha (Single-phase)**

- *Single-phase induction motors* (motor cảm ứng một pha) không tự khởi động (self-starting) được nếu không có một cuộn dây stator phụ được lái bởi một dòng điện lệch pha gần 90<sup>o</sup>. Một khi đã khởi động, cuộn dây phụ là tuỳ chọn.
- Cuộn dây phụ của *permanent-split capacitor motor* (motor capacitor tách pha thường trực) có một capacitor nối tiếp với nó khi khởi động và khi chạy.
- *Capacitor-start induction motor* (motor cảm ứng khởi động bằng capacitor (capacitor-start)) chỉ có một capacitor nối tiếp với cuộn dây phụ khi khởi động.
- *Capacitor-run motor* (motor chạy bằng capacitor (capacitor-run)) thường có một capacitor điện phân không phân cực (non-polarized) lớn nối tiếp với cuộn dây phụ để khởi động, rồi một capacitor không điện phân (non-electrolytic) nhỏ hơn khi chạy.
- Cuộn dây phụ của *resistance split-phase motor* (motor tách pha bằng điện trở) tạo ra độ lệch pha so với cuộn dây chính khi khởi động nhờ sự khác biệt về điện trở.

## 13.10 Các motor chuyên dụng khác

### 13.10.1 Motor cảm ứng cực che (Shaded pole)

Một cách dễ dàng để cung cấp mô-men khởi động cho motor một pha là đặt một vòng ngắn mạch vào mỗi cực, lệch 30<sup>o</sup> tới 60<sup>o</sup> so với cuộn dây chính. (Hình 13.82) Thường thì 1/3 cực được bao bởi một dải đồng trần. Các cuộn che này tạo ra một từ thông bị suy giảm, trễ về thời gian, cách 30<sup>o</sup> tới 60<sup>o</sup> so với từ trường chính. Từ thông trễ này, cùng với thành phần chính không bị suy giảm, tạo ra một từ trường quay với mô-men nhỏ để khởi động rotor.

![](images/p484_1.png)

Hình 13.82: Motor cảm ứng cực che (Shaded pole), (a) thiết kế hai cuộn dây, (b) phiên bản một cuộn dây nhỏ hơn.

Mô-men khởi động thấp tới mức motor cực che chỉ được sản xuất ở các cỡ nhỏ, dưới 50 watt. Chi phí thấp và đơn giản khiến motor này phù hợp với quạt nhỏ, máy lưu thông không khí, và các ứng dụng mô-men thấp khác. Tốc độ motor có thể được giảm bằng cách đóng cắt điện kháng nối tiếp để hạn chế dòng điện và mô-men, hoặc bằng cách đóng cắt các điểm ra của cuộn dây motor như ở Hình 13.83.

![](images/p484_2.png)

Hình 13.83: Điều khiển tốc độ motor cực che.

### 13.10.2 Servo motor 2 pha (2-phase)

*Servo motor* thường là một phần của một vòng hồi tiếp chứa các thành phần điện tử, cơ khí và điện. Vòng servo là một phương tiện điều khiển chuyển động của một vật thông qua motor. Một yêu cầu của nhiều hệ thống như vậy là đáp ứng nhanh. Để giảm quán tính làm mất gia tốc, lõi sắt được bỏ khỏi rotor, chỉ để lại một cốc nhôm gắn trên trục quay. (Hình 13.84) Lõi sắt được đặt lại bên trong cốc như một thành phần tĩnh (không quay (non-rotating)) để hoàn tất mạch từ. Ngoài ra, cấu tạo là điển hình của một motor hai pha. Rotor khối lượng thấp có thể tăng tốc nhanh hơn rotor lồng sóc.

Một pha được nối với lưới một pha; pha kia được lái bởi một bộ khuếch đại. Một trong các cuộn dây được lái bởi một dạng sóng lệch pha 90<sup>o</sup>. Ở hình trên, điều này được

![](images/p485_1.png)

Hình 13.84: Servo motor AC 2-φ gia tốc cao.

thực hiện bằng một capacitor nối tiếp trong cuộn dây nối lưới power. Cuộn dây kia được lái bởi một sóng sin biên độ biến đổi để điều khiển tốc độ motor. Pha của dạng sóng có thể đảo (lệch pha 180<sup>o</sup>) để đảo chiều quay motor. Sóng sin biến đổi này là đầu ra của một bộ khuếch đại sai số. Xem phần synchro CT để có ví dụ. Các bề mặt điều khiển của máy bay có thể được định vị bằng servo motor 2-φ 400 Hz.

### 13.10.3 Motor trễ từ (Hysteresis motor)

Nếu rotor lá thép silicon (Si-steel) trễ từ thấp của một motor cảm ứng được thay bằng một hình trụ thép nam châm đã tôi cứng, không rãnh, không cuộn dây, thì trễ từ, tức sự trễ của từ hoá rotor, được tăng cường mạnh. Motor đồng bộ mô-men thấp thu được tạo ra mô-men không đổi từ lúc kẹt tới tốc độ đồng bộ. Do mô-men thấp, motor trễ từ chỉ có ở các cỡ rất nhỏ, và chỉ được dùng cho các ứng dụng tốc độ không đổi như kéo đồng hồ, và trước đây là mâm quay máy hát đĩa.

### 13.10.4 Ly hợp dòng điện xoáy (Eddy current clutch)

Nếu stator của một motor cảm ứng hay motor đồng bộ được lắp để quay độc lập với rotor, ta có một ly hợp dòng điện xoáy. Các cuộn dây được kích thích bằng DC và gắn vào load cơ học. Rotor lồng sóc được gắn vào motor kéo. Motor kéo được khởi động khi không có kích thích DC cho ly hợp. Kích thích DC được điều chỉnh từ không tới giá trị cuối mong muốn, cung cấp một mô-men biến đổi liên tục và trơn tru. Hoạt động của ly hợp dòng điện xoáy tương tự đồng hồ tốc độ ô tô tương tự (analog) kiểu dòng điện xoáy.

**Tóm tắt: Các motor chuyên dụng khác**

- *Shaded pole induction motor* (motor cảm ứng cực che), dùng trong các ứng dụng mô-men thấp dưới 50 watt, tạo ra pha thứ hai từ các vòng ngắn mạch trong stator.
- *Hysteresis motors* (motor trễ từ) là một loại motor đồng bộ nhỏ, mô-men thấp, từng được dùng trong đồng hồ và máy hát đĩa.
- *Eddy current clutch* (ly hợp dòng điện xoáy) cung cấp một mô-men điều chỉnh được.

## 13.11 Motor Selsyn (synchro)

Bình thường, các cuộn dây rotor của motor cảm ứng rotor dây quấn được ngắn mạch sau khi khởi động. Khi khởi động, điện trở có thể được đặt nối tiếp với các cuộn dây rotor để hạn chế dòng điện khởi động. Nếu các cuộn dây này được nối với một điện trở khởi động chung, hai rotor sẽ vẫn đồng bộ khi khởi động. (Hình 13.85) Điều này hữu ích cho máy in và cầu cất, nơi hai motor cần được đồng bộ khi khởi động. Một khi đã khởi động, và các rotor được ngắn mạch, mô-men đồng bộ không còn. Điện trở khi khởi động càng cao, mô-men đồng bộ cho một cặp motor càng cao. Nếu bỏ các điện trở khởi động, nhưng các rotor vẫn mắc song song, sẽ không có mô-men khởi động. Tuy nhiên, có một mô-men đồng bộ đáng kể. Đây là một *selsyn*, viết tắt của “self synchronous” (tự đồng bộ).

![](images/p486_1.png)

Hình 13.85: Khởi động các motor cảm ứng rotor dây quấn từ các resistor chung.

Các rotor có thể đứng yên. Nếu một rotor được quay một góc θ, trục selsyn kia sẽ quay một góc θ. Nếu đặt lực cản lên một selsyn, sẽ cảm nhận được điều này khi cố quay trục kia. Dù có các selsyn nhiều mã lực (multi-horsepower) (nhiều kilowatt (multi-kilowatt)), ứng dụng chính là các thiết bị nhỏ vài watt cho các ứng dụng đo lường – chỉ thị vị trí từ xa.

![](images/p486_2.png)

Hình 13.86: Selsyn không có điện trở khởi động.

Selsyn đo lường không cần resistor khởi động. (Hình 13.86) Chúng không được thiết kế để tự quay. Vì các rotor không bị ngắn mạch cũng không mang tải resistor, không có mô-men khởi động nào được tạo ra. Tuy nhiên, quay tay một trục sẽ tạo ra mất cân bằng trong các dòng điện rotor cho tới khi trục của thiết bị song song đi theo. Lưu ý rằng một nguồn power ba pha chung được đặt vào cả hai stator. Dù ở trên ta trình bày rotor ba pha, một rotor cấp điện một pha là đủ như trình bày ở Hình 13.87.

### 13.11.1 Máy phát - máy thu (Transmitter - receiver)

Các selsyn đo lường nhỏ, còn được biết là *synchros*, dùng các rotor cấp điện AC một pha mắc song song, giữ các stator 3 pha (3-phase) mắc song song, vốn không được cấp điện từ bên ngoài. (Hình 13.87) Synchro hoạt động như transformer quay. Nếu rotor của cả *torque transmitter* (máy phát mô-men) (TX) lẫn *torque receiver* (máy thu mô-men) (RX) ở cùng một góc, pha của các điện áp stator cảm ứng sẽ giống hệt nhau ở cả hai, và không có dòng điện chạy. Nếu một rotor bị lệch so với rotor kia, các điện áp pha stator sẽ khác nhau giữa máy phát và máy thu. Dòng điện stator sẽ chạy, tạo ra mô-men xoắn. Trục máy thu bị gắn theo trục máy phát về điện. Có thể quay trục máy phát hoặc trục máy thu để làm quay thiết bị đối diện.

![](images/p487_1.png)

Hình 13.87: Synchro có rotor cấp điện một pha.

Stator synchro được quấn bằng các cuộn dây 3 pha (3-phase) đưa ra các cực bên ngoài. Cuộn dây rotor đơn của máy phát hay máy thu mô-men được đưa ra qua vành trượt có chổi than. Máy phát và máy thu synchro giống hệt nhau về điện. Tuy nhiên, máy thu synchro có tích hợp giảm chấn quán tính. Máy phát mô-men synchro có thể được thay thế cho máy thu mô-men.

Cảm biến vị trí từ xa là ứng dụng chính của synchro. (Hình 13.88) Ví dụ, một máy phát synchro ghép với antenna radar chỉ thị vị trí antenna trên một bộ chỉ thị trong phòng điều khiển. Một máy phát synchro ghép với chong chóng gió chỉ thị hướng gió tại một bàn điều khiển từ xa. Synchro có sẵn để dùng với nguồn power 240 Vac 50 Hz, 115 Vac 60 Hz, 115 Vac 400 Hz và 26 Vac 400 Hz.

### 13.11.2 Máy phát vi sai - máy thu

*Synchro differential transmitter* (máy phát vi sai synchro) (TDX) có cả rotor lẫn stator ba pha. (Hình 13.89) Máy phát vi sai synchro cộng một đầu vào góc trục với một đầu vào góc điện ở các đầu vào rotor, xuất ra tổng ở các đầu ra stator. Góc điện stator này có thể được hiển thị bằng cách gửi nó tới một RX. Ví dụ, một máy thu synchro hiển thị vị trí của antenna radar so với mũi tàu. Việc cộng hướng la bàn của tàu bằng một máy phát vi sai synchro sẽ hiển thị vị trí antenna trên một RX so với hướng bắc thật, bất kể hướng của tàu. Đảo cặp dây stator S1-S3 giữa TX và TDX sẽ trừ các vị trí góc.

Một antenna radar trên tàu ghép với một máy phát synchro mã hoá góc antenna so với mũi tàu. (Hình 13.90) Ta muốn hiển thị vị trí antenna so với hướng bắc thật. Ta cần cộng hướng của tàu từ một la bàn con quay vào vị trí antenna tương đối so với mũi tàu (bow-relative) để hiển thị góc antenna so với hướng bắc thật. ∠antenna + ∠gyro

![](images/p488_1.png)

Hình 13.88: Ứng dụng synchro: chỉ thị vị trí từ xa.

![](images/p488_2.png)

Hình 13.89: Máy phát vi sai mô-men (TDX).

![](images/p489_1.png)

Hình 13.90: Ứng dụng máy phát vi sai mô-men: cộng góc.

∠antenna-N = ∠antenna + ∠gyro ∠rx = ∠tx + ∠gy

Ví dụ, hướng của tàu là ∠30<sup>o</sup>, vị trí antenna so với mũi tàu là ∠0<sup>o</sup>, ∠antenna-N là:

∠rx = ∠tx + ∠gy ∠30<sup>o</sup> = ∠30<sup>o</sup> + ∠0<sup>o</sup>

Ví dụ, hướng của tàu là ∠30<sup>o</sup>, vị trí antenna so với mũi tàu là ∠15<sup>o</sup>, ∠antenna-N là:

∠45<sup>o</sup> = ∠30<sup>o</sup> + ∠15<sup>o</sup>

**Cộng so với trừ**

Để tham khảo, ta trình bày các sơ đồ đi dây cho phép trừ và cộng góc trục dùng cả TDX (Torque Differential Transmitter, máy phát vi sai mô-men) lẫn TDR (Torque Differential Receiver, máy thu vi sai mô-men). TDX có một đầu vào góc mô-men trên trục, một đầu vào góc điện trên ba đầu nối stator, và một đầu ra góc điện trên ba đầu nối rotor. TDR có các đầu vào góc điện ở cả stator lẫn rotor. Đầu ra góc là một mô-men trên trục TDR. Khác biệt giữa TDX và TDR là TDX là máy phát mô-men còn TDR là máy thu mô-men.

Các đầu vào mô-men ở Hình 13.91 là TX và TDX. Đầu ra mô-men hiệu góc là TR.

Các đầu vào mô-men ở Hình 13.92 là TX và TDX. Đầu ra mô-men tổng góc là TR. Các đầu vào mô-men ở Hình 13.93 là TX<sub>1</sub> và TX<sub>2</sub>. Đầu ra mô-men hiệu góc là TDR.

Các đầu vào mô-men ở Hình 13.94 là TX<sub>1</sub> và TX<sub>2</sub>. Đầu ra mô-men tổng góc là TDR.

![](images/p490_1.png)

Hình 13.91: Phép trừ bằng TDX.

![](images/p490_2.png)

Hình 13.92: Phép cộng bằng TDX.

![](images/p490_3.png)

Hình 13.93: Phép trừ bằng TDR.

![](images/p490_4.png)

Hình 13.94: Phép cộng bằng TDR.

### 13.11.3 Control transformer (transformer điều khiển)

Một biến thể của máy phát synchro là *control transformer* (transformer điều khiển). Nó có ba cuộn dây stator cách đều nhau giống như TX. Rotor của nó được quấn nhiều vòng hơn so với máy phát hay máy thu để nhạy hơn trong việc phát hiện điểm null khi nó được quay, thường là bởi một hệ thống *servo*. Đầu ra rotor của CT (Control Transformer) bằng không khi nó được định hướng vuông góc với vector từ trường stator. Không giống TX hay RX, CT không phát cũng không nhận mô-men. Nó đơn giản là một bộ phát hiện vị trí góc nhạy.

![](images/p491_1.png)

Hình 13.95: Control transformer (CT) phát hiện điểm null của servo.

Ở Hình 13.95, trục của TX được đặt ở vị trí mong muốn của antenna radar. Hệ thống servo sẽ khiến servo motor lái antenna tới vị trí được ra lệnh. CT so sánh vị trí được ra lệnh với vị trí thực tế và báo cho bộ khuếch đại servo lái motor cho tới khi đạt góc được ra lệnh đó.

Khi rotor của control transformer phát hiện điểm null ở 90<sup>o</sup> so với trục của từ trường stator, không có đầu ra rotor. Bất kỳ độ lệch rotor nào cũng tạo ra một điện áp sai số AC tỷ lệ với độ lệch. Một *servo* (Hình 13.96) tìm cách giảm thiểu sai số giữa biến được ra lệnh và biến đo được nhờ hồi tiếp âm. Control transformer so sánh góc trục với góc từ trường stator, do stator TX gửi tới. Khi nó đo được cực tiểu, hay null, servo đã lái antenna và rotor control transformer tới vị trí được ra lệnh. Không có sai số giữa vị trí đo được và vị trí được ra lệnh, không có đầu ra CT, control transformer,

![](images/p492_1.png)

Hình 13.96: Servo dùng CT để cảm nhận điểm null vị trí antenna

nào để khuếch đại. *Servo motor*, một motor 2 pha (2-phase), ngừng quay. Tuy nhiên, bất kỳ sai số nào CT phát hiện được cũng lái bộ khuếch đại, bộ khuếch đại lái motor cho tới khi sai số được giảm thiểu. Điều này tương ứng với việc hệ thống servo đã lái CT ghép với antenna tới khớp với góc được TX ra lệnh.

Servo motor có thể lái một hệ bánh răng giảm tốc và có thể lớn so với các synchro TX và CT. Tuy nhiên, hiệu suất kém của servo motor AC giới hạn chúng ở các load nhỏ hơn. Chúng cũng khó điều khiển vì là các thiết bị tốc độ không đổi. Tuy nhiên, chúng có thể được điều khiển ở mức độ nào đó bằng cách thay đổi điện áp cấp cho một pha trong khi pha kia dùng điện áp lưới. Các load nặng được lái hiệu quả hơn bằng servo motor DC lớn.

Các ứng dụng trên máy bay dùng các linh kiện 400Hz – TX, CT và servo motor. Kích thước và khối lượng của các linh kiện từ AC tỷ lệ nghịch với tần số. Vì vậy, việc dùng linh kiện 400 Hz cho các ứng dụng máy bay, như di chuyển các bề mặt điều khiển, tiết kiệm kích thước và khối lượng.

### 13.11.4 Resolver

*Resolver* (Hình 13.97) có hai cuộn dây stator đặt lệch 90<sup>o</sup> với nhau, và một cuộn dây rotor đơn được lái bằng dòng điện xoay chiều. Resolver được dùng để chuyển đổi toạ độ cực sang toạ độ chữ nhật. Một đầu vào góc tại trục rotor tạo ra các điện áp tỷ lệ với toạ độ (co-ordinates) chữ nhật sinθ và cosθ trên các cuộn dây stator.

Ví dụ, một hộp đen (black-box) bên trong radar mã hoá khoảng cách tới mục tiêu thành một điện áp sóng sin tỷ lệ V, với góc phương vị là một góc trục. Hãy chuyển sang toạ độ (co-ordinates) X và Y. Sóng sin được đưa vào rotor của một resolver. Trục góc phương vị được ghép với trục resolver. Các toạ độ (X, Y) có được trên các cuộn dây stator của resolver:

X=V(cos(∠bearing))

Y=V(sin(∠bearing))

Các toạ độ Descartes (X, Y) có thể được vẽ trên màn hình bản đồ.

![](images/p493_1.png)

Hình 13.97: Resolver chuyển góc trục thành sin và cosin của góc.

Một TX (máy phát mô-men) có thể được chuyển thể để làm resolver. (Hình 13.98)

![](images/p493_2.png)

Hình 13.98: Scott-T chuyển 3-φ thành 2-φ, cho phép TX thực hiện chức năng resolver.

Có thể lấy ra các thành phần góc vuông pha (quadrature) giống resolver (resolver-like) từ một máy phát synchro bằng cách dùng một transformer *Scott-T*. Ba đầu ra TX, 3 pha (3-phases), được một transformer *Scott-T* xử lý thành một cặp thành phần vuông pha. Xem Scott-T ở chương 9 để biết chi tiết.

Cũng có một phiên bản tuyến tính của resolver được biết là inductosyn. Phiên bản quay của *inductosyn* có độ phân giải mịn hơn resolver.

**Tóm tắt: Motor Selsyn (synchro)**

- *Synchro*, còn được biết là *selsyn*, là một transformer quay dùng để truyền mô-men trục.
- TX, *torque transmitter* (máy phát mô-men), nhận một đầu vào mô-men tại trục để truyền đi trên các đầu ra điện ba pha (three-phase).
- RX, *torque receiver* (máy thu mô-men), nhận một biểu diễn điện ba pha (three-phase) của một đầu vào góc để chuyển thành đầu ra mô-men tại trục của nó. Do đó, TX truyền một mô-men từ một trục đầu vào tới một trục đầu ra RX ở xa.
- TDX, *torque differential transmitter* (máy phát vi sai mô-men), cộng một đầu vào góc điện với một đầu vào góc trục, tạo ra một đầu ra góc điện
- TDR, *torque differential receiver* (máy thu vi sai mô-men), cộng hai đầu vào góc điện, tạo ra một đầu ra góc trục
- CT, *control transformer* (transformer điều khiển), phát hiện điểm null khi rotor được đặt vuông góc với đầu vào góc stator. CT thường là một thành phần của một hệ servo – hồi tiếp.
- *Resolver* xuất ra một biểu diễn vuông pha sin(θ) và cos(θ) của đầu vào góc trục thay vì một đầu ra ba pha (three-phase).
- Đầu ra ba pha (three-phase) của TX được chuyển thành đầu ra kiểu resolver bằng một *Scott-T transformer* (transformer Scott-T).

## 13.12 Motor cổ góp AC

Công việc đầu tiên của Charles Proteus Steinmetz sau khi tới Mỹ là nghiên cứu các vấn đề gặp phải khi thiết kế phiên bản dòng điện xoay chiều của motor cổ góp có chổi than. Tình hình tệ tới mức không thể thiết kế motor trước khi chế tạo thực tế. Thành công hay thất bại của một thiết kế motor không được biết cho tới khi nó thực sự được chế tạo với chi phí lớn và được thử nghiệm. Ông đã xây dựng các định luật về *hysteresis* (trễ từ) khi tìm giải pháp. Trễ từ là sự trễ của cường độ từ trường so với lực từ hoá. Điều này tạo ra một tổn hao không có ở từ tính DC. Các hợp kim trễ từ thấp và việc chia hợp kim thành các *laminations* (lá thép) mỏng cách điện đã cho phép thiết kế chính xác motor cổ góp AC trước khi chế tạo.

Motor cổ góp AC, giống motor DC tương đương, có mô-men khởi động cao hơn và tốc độ cao hơn motor cảm ứng AC. Motor nối tiếp hoạt động ở tốc độ cao hơn nhiều so với tốc độ đồng bộ của motor AC thông thường. Motor cổ góp AC có thể là một pha (single-phase) hoặc nhiều pha (poly-phase). Phiên bản AC một pha (single-phase) bị xung mô-men ở tần số gấp đôi tần số lưới, không có ở motor nhiều pha (poly-phase). Vì motor cổ góp có thể hoạt động ở tốc độ cao hơn nhiều so với motor cảm ứng, nó có thể xuất ra nhiều power hơn một motor cảm ứng cùng cỡ. Tuy nhiên, motor cổ góp không ít bảo trì bằng motor cảm ứng, do mòn chổi than và cổ góp.

### 13.12.1 Motor nối tiếp một pha

Nếu một motor DC nối tiếp có cuộn kích từ lá thép được nối vào AC, điện kháng trễ pha của cuộn kích từ sẽ làm giảm đáng kể dòng điện kích từ. Dù một motor như vậy sẽ quay, hoạt động chỉ ở mức tạm được. Khi khởi động, các cuộn dây phần ứng nối với các phiến cổ góp bị chổi than ngắn mạch trông giống như các vòng transformer bị ngắn mạch đối với cuộn kích từ. Điều này dẫn tới hồ quang và tia lửa đáng kể ở chổi than khi phần ứng bắt đầu quay. Điều này ít là vấn đề hơn khi tốc độ tăng, vì hồ quang và tia lửa được chia sẻ giữa các phiến cổ góp. Điện kháng trễ pha và chổi than phóng hồ quang chỉ chấp nhận được ở các motor AC nối tiếp không bù rất nhỏ chạy ở tốc độ cao. Các motor AC nối tiếp nhỏ hơn máy khoan cầm tay và máy trộn nhà bếp có thể không bù. (Hình 13.99)

![](images/p495_1.png)

Hình 13.99: Motor AC nối tiếp không bù.

### 13.12.2 Motor nối tiếp có bù

Hồ quang và tia lửa được giảm bớt bằng cách đặt một *compensating winding* (cuộn bù) trong stator, nối tiếp với phần ứng, được bố trí sao cho sức từ động (mmf) của nó triệt tiêu mmf AC của phần ứng. (Hình 13.100) Khe hở không khí của motor nhỏ hơn và ít vòng kích từ hơn làm giảm điện kháng trễ pha nối tiếp với phần ứng, cải thiện power factor. Mọi motor cổ góp AC trừ loại rất nhỏ đều dùng cuộn bù. Các motor lớn cỡ như motor dùng trong máy trộn nhà bếp, hoặc lớn hơn, dùng cuộn dây stator có bù.

![](images/p495_2.png)

Hình 13.100: Motor AC nối tiếp có bù.

### 13.12.3 Motor vạn năng (Universal motor)

Có thể thiết kế các *universal motors* (motor vạn năng) nhỏ (dưới 300 watt) chạy được bằng cả DC lẫn AC. Các motor vạn năng rất nhỏ có thể không bù. Các motor vạn năng lớn hơn, tốc độ cao hơn dùng cuộn bù. Một motor sẽ chạy chậm hơn trên AC so với DC do điện kháng gặp phải với AC. Tuy nhiên, các đỉnh của sóng sin làm bão hoà mạch từ, làm giảm tổng từ thông xuống dưới giá trị DC, làm tăng tốc độ của motor “nối tiếp”. Do đó, các hiệu ứng bù trừ nhau cho ra tốc độ gần như không đổi từ DC tới 60 Hz. Các thiết bị nhỏ chạy bằng lưới điện, như máy khoan, máy hút bụi và máy trộn, cần 3000 tới 10,000 rpm, dùng motor vạn năng. Tuy vậy, sự phát triển của bộ chỉnh lưu bán dẫn và nam châm vĩnh cửu rẻ tiền đang khiến motor DC nam châm vĩnh cửu trở thành một phương án thay thế khả thi.

### 13.12.4 Motor đẩy (Repulsion motor)

Một motor đẩy (Hình 13.101) gồm một cuộn kích từ nối trực tiếp với điện áp lưới AC và một cặp chổi than ngắn mạch lệch 15<sup>o</sup> tới 25<sup>o</sup> so với trục kích từ. Cuộn kích từ cảm ứng một dòng điện vào phần ứng ngắn mạch, có từ trường chống lại từ trường của các cuộn kích từ. Tốc độ có thể được điều khiển bằng cách xoay chổi than so với trục kích từ. Motor này có khả năng chuyển mạch rất tốt dưới tốc độ đồng bộ, kém trên tốc độ đồng bộ. Dòng điện khởi động thấp tạo ra mô-men khởi động cao.

![](images/p496_1.png)

Hình 13.101: Motor AC đẩy (Repulsion).

### 13.12.5 Motor cảm ứng khởi động kiểu đẩy (Repulsion start)

Khi một motor cảm ứng kéo một load khó khởi động như máy nén, có thể tận dụng mô-men khởi động cao của motor đẩy. Các cuộn dây rotor của motor cảm ứng được đưa ra các phiến cổ góp để khởi động bằng một cặp chổi than ngắn mạch. Gần tốc độ chạy, một công tắc ly tâm ngắn mạch toàn bộ các phiến cổ góp, cho hiệu quả của một rotor lồng sóc. Chổi than cũng có thể được nâng lên để kéo dài tuổi thọ chổi than. Mô-men khởi động bằng 300% tới 600% giá trị ở tốc độ đầy đủ, so với dưới 200% ở motor cảm ứng thuần.

**Tóm tắt: Motor cổ góp AC**

- *Single phase series motor* (motor nối tiếp một pha) là một nỗ lực chế tạo motor giống motor DC cổ góp. Motor thu được chỉ thực tế ở các cỡ nhỏ nhất.
- Việc thêm một cuộn bù cho ra *compensated series motor* (motor nối tiếp có bù), khắc phục được tia lửa quá mức ở cổ góp. Hầu hết motor cổ góp AC thuộc loại này. Ở tốc độ cao, motor này cung cấp nhiều power hơn một motor cảm ứng cùng cỡ (same-size), nhưng không phải là không cần bảo trì.
- Có thể chế tạo các motor thiết bị nhỏ chạy bằng AC hoặc DC. Loại này được biết là *universal motor* (motor vạn năng).
- Lưới AC được nối trực tiếp vào stator của *repulsion motor* (motor đẩy) với cổ góp bị chổi than ngắn mạch.
- Các chổi than ngắn mạch có thể nâng lên được có thể khởi động một motor cảm ứng rotor dây quấn. Loại này được biết là *repulsion start induction motor* (motor cảm ứng khởi động kiểu đẩy).

## Tài liệu tham khảo

[1] “American Superconductor achieves full power of 5MW Ship motor”, tại `www.spacedaily.com/news/energy-tech-04zzn.html`

[2] “Linear motor applications guide”, (Aerotech, Inc., Pittsburg, PA) `www.aerotech.com/products/PDF/LMAppGuide.pdf`opt txt

[3] “Linear motor outperforms steam-piston catapults”, Design News, `www.designnews.com/index.asp?layout=article&articleid=CA151563&cfd=1`

[4] “Future Aircraft Carrier - CVF, Navy Matters”, `http://navy-matters.beedall.com/cvf3-2.htm`

[5] Bill Schweber, “Electronics poised to replace steam-powered aircraft launch system”, EDN, (4/11/2002). `www.edn.com/article/CA207108.html?pubdate=04%2F11%2F2002`

[6] “Operating 60 cycle motors as generators”, Red Rock Energy `www.redrok.com/cimtext.pdf`

[7] “Energy Saver systems for Induction motors”, M Photonics Ltd, P.O. Box 13 076, Christchurch, New Zealand tại `http://www.lmphotonics.com/energy.htm`

[8] Matt Isserstedt“Building an Auto-Start Rotary Three Phase Converter”, May 2008, tại `http://www.metalwebnews.com/howto/phase-converter/phase-converter.html`

[9] Jim Hanrahan“Building a Phase Converter”, December 1995, tại `http://www.metalwebnews.com/howto/ph-conv/ph-conv.html`
