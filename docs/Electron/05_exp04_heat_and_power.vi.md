# Thí nghiệm 4: Nhiệt và công suất

Điện có thể tạo ra nhiệt. Bạn biết điều này hẳn là đúng, vì có máy nước nóng điện, bếp điện và máy sấy tóc điện. Ngoài ra, khi pin 9V làm cháy LED, có lẽ đó là vì LED trở nên quá nóng.

Có lẽ? Một lần nữa tôi phải chốt điều này bằng các con số.

**Bạn sẽ cần:**

- Pin Nine-volt (1).

- Resistor, 15 ohm, brown-green-black (1).

- Fuse ống, đường kính 5mm, định mức 1A (1).

- Fuse ống, đường kính 5mm, định mức 3A (1).

- Test lead (1 đỏ, 1 đen).

- Multimeter (1).

## Làm resistor quá nóng

Nối resistor 15-ohm với pin như trong Hình 4-1. Nhưng đừng để lâu! Bạn sẽ thấy resistor nóng lên khá nhanh.

![](images/fig060.png)

*Hình 4-1. Nếu bạn đặt 9 volt lên một resistor 15-ohm, nó sẽ nhanh chóng nóng lên.*

Lưu ý quan trọng: Đừng thử việc này với pin lớn hơn. Chắc chắn đừng thử với pin lithium dùng cho máy tính xách tay, dụng cụ điện cầm tay, điện thoại và các thiết bị di động khác. Pin lithium có thể hoạt động rất tệ, như trong Hình 4-2.

![](images/fig061.png)

*Hình 4-2. Đây là lý do nghịch dại với pin lithium là một ý tồi.*

Nghịch với ắc quy lead-acid cũng là một ý tồi. Hãy nhớ rằng ắc quy ô tô có thể cấp đủ dòng điện để hàn dính hai miếng kim loại vào nhau. Bất kỳ ai từng làm rơi cờ lê ngang qua hai cực ắc quy ô tô đều biết điều này—giả sử họ sống sót sau trải nghiệm đó. Đây là lý do ắc quy ô tô được bán kèm một nắp nhựa đậy cực dương. Xem Hình 4-3.

Pin alkaline 9V trong thí nghiệm này không thể cấp nhiều dòng điện, nên nghịch với nó sẽ an toàn.

Giờ bạn đã xác lập được rằng các electron đi qua một điện trở quả thật tạo ra nhiệt, tôi muốn tính xem bao nhiêu. Việc này đòi hỏi làm việc với watt.

PS. Đừng quên tháo resistor 15-ohm đó ra!

## Nhiệt độ, nhiệt và công suất

Nhiệt độ là một thuộc tính của vật thể, giống như kích thước hay trọng lượng của nó.

Nhiệt là sự truyền năng lượng nhiệt từ nơi này sang nơi khác. Việc này có thể bằng dẫn nhiệt, đối lưu hoặc bức xạ, và được đo bằng joule, viết tắt là **J**. Nếu bạn thấy nóng khi ngồi trước đống lửa trại, các joule năng lượng nhiệt đã được truyền từ đống lửa sang bạn vì nhiệt độ của nó cao hơn của bạn.

Công suất được định nghĩa là tốc độ truyền nhiệt, và được đo bằng watt. Một watt tương đương 1 joule mỗi giây.

Watt có thể được định nghĩa khác đi khi làm việc với điện:

```
watts = volts * amps
```

Tuy nhiên, chữ P thường được dùng để biểu diễn công suất, nên bạn có thể thấy công thức này:

```
P = V * I
```

![](images/fig062.png)

*Hình 4-3. Nghịch dại với ắc quy ô tô là một ý tồi. Làm rơi cờ lê ngang qua hai cực còn tồi hơn nữa.*

Khi resistor 15-ohm nóng lên, bạn có thể cảm nhận nó bằng ngón tay. Thực ra, bạn đang cảm nhận sự truyền nhiệt vào ngón tay, và nó xảy ra càng nhanh thì càng đau. Ngoài ra, điện tạo nhiệt bên trong một linh kiện càng nhanh thì linh kiện càng ít có cơ hội toả nhiệt ra môi trường xung quanh. Do đó, tốc độ truyền nhiệt là quan trọng, và watt là đơn vị chúng ta dùng để biểu thị nó.

## Quy đổi watt

Trước watt có thể đặt chữ “m” viết thường (lower-case), nghĩa là “milli,” giống như volt:

```
1W = 1,000mW
```

Vì các nhà máy điện, hệ thống điện mặt trời và trang trại điện gió làm việc với những con số lớn hơn nhiều, bạn cũng có thể thấy nhắc đến kilowatt (dùng chữ k lower-case):

```
1kW = 1,000W = 1,000,000mW
```

Các giá trị trung gian cho milliwatt, watt và kilowatt được cho trong Hình 4-4.

Dàn âm thanh stereo được định mức bằng watt. Bóng đèn và LED cũng được định mức bằng watt.

![](images/fig063.png)

*Hình 4-4. Bảng quy đổi các đơn vị công suất.*

## Nguồn gốc của wattage

James Watt, trong Hình 4-5, được biết đến là người phát minh ra động cơ hơi nước. Sinh năm 1736 ở Scotland, ông lập một xưởng nhỏ trong Đại học Glasgow, nơi ông vật lộn để hoàn thiện một thiết kế hiệu quả dùng hơi nước đẩy piston trong xi lanh. Các vấn đề tài chính và trình độ gia công kim loại còn thô sơ đã làm chậm các ứng dụng thực tế cho đến năm 1776.

Việc James Watt phát triển động lực hơi nước đã tạo điều kiện cho cách mạng công nghiệp, và dù gặp khó khăn trong việc xin bằng sáng chế (thời đó chỉ có thể được cấp bằng một đạo luật của quốc hội), ông và người cộng sự kinh doanh cuối cùng đã kiếm được rất nhiều tiền từ các sáng kiến của ông. Dù ông sống trước các nhà tiên phong về điện, tên ông chỉ được đặt cho đơn vị cơ bản của công suất điện vào năm 1889 (70 năm sau khi ông mất).

![](images/fig064.png)

*Hình 4-5. James Watt.*

## Tại sao lưỡi của bạn không nóng lên?

Giờ bạn đã biết “what’s watt,” bạn có thể tính truyền nhiệt rất dễ. Có lẽ bạn nghĩ rằng khi chạm pin vào lưỡi, lưỡi bạn không nóng lên—nhưng thực ra là có, chỉ một tí xíu thôi.

“Tí xíu” là bao nhiêu? Vì `watts` = `volts` * `amps`, ta phải bắt đầu bằng việc tính xem bao nhiêu amp đã chạy qua lưỡi bạn. Tôi sẽ dùng Định luật Ohm cho việc đó. Bạn có thể xem lại sổ tay để biết mình thực sự đã đo được bao nhiêu, nhưng hãy giả sử lưỡi bạn có điện trở 50,000 ohm khi bạn đặt 9 volt lên nó. Bạn không biết dòng điện, nhưng muốn biết nó, nên bạn dùng dạng này của Định luật Ohm:

```
I = V / R
```

Và do đó:

```
I = 9 / 50,000 = 0.00018 amps
```

Giờ bạn có thể tìm watt bằng cách nhân hiệu điện thế với dòng điện:

```
W = V * I
```

So, `W = 9` * `0.00018 = 0.00162`

Con số đó bằng bao nhiêu milliwatt? Dời dấu thập phân sang phải ba chỗ, và đáp số là `1.62mW`. Đó là một lượng rất nhỏ. Điện trở cao của lưỡi đã hạn chế số electron mỗi giây, từ đó hạn chế lượng nhiệt chúng có thể tạo ra. Vì vậy bạn không cảm thấy gì (ngoài cảm giác tê, vốn chỉ là dây thần kinh của bạn bị điện kích thích).

## Tại sao resistor lại nóng lên?

Các resistor bạn đang dùng được định mức chịu tối đa một phần tư (one-quarter) watt. Bạn có thể mua resistor chịu công suất lớn hơn, nhưng với các dự án còn lại trong cuốn sách này thì không cần.

Tôi tự hỏi—thí nghiệm vừa rồi với resistor 15-ohm có đẩy nó đi quá xa một chút không?

Một lần nữa, hãy bắt đầu bằng việc dùng Định luật Ohm để tính dòng điện. Bạn đặt một resistor 15-ohm lên hai cực pin 9V, vậy:

```
I = V / R
```

Do đó, `I = 9` / `15 = 0.6 amps`.

Giờ bạn đã biết dòng điện, bạn có thể tính watt:

```
W = V * I = 9 * 0.6 = 5.4 watts.
```

Trời đất! Một phần tư (One-quarter) watt là 0.25 watt, vậy bạn đã đặt lên resistor công suất gấp hơn 20 lần mức nó được thiết kế để chịu. Đây là lý do tôi bảo bạn đừng nối nó lâu. Hèn gì nó nóng lên!

## Dùng fuse

Các công thức tôi đưa ra đơn giản tuyệt vời, nhưng chúng có giới hạn. Giả sử bạn đặt một đoạn dây thẳng ngang qua hai cực pin 9V, và dây có điện trở rất nhỏ, có lẽ 0.01 ohm. Về lý thuyết, Định luật Ohm nói rằng pin sẽ đẩy 900 amp qua nó, và khi nhân với 9 volt, công suất sẽ là 8,100 watt. Gần đủ để cấp điện cho cả một ngôi nhà. Bạn có thể ngắt nhà mình khỏi lưới điện và chỉ cần đấu một viên pin 9V vào tủ cầu dao không?

Ờ, chắc là không. Có một giới hạn cho lượng dòng điện mà pin có thể cấp, vì các phản ứng hoá học bên trong nó, vốn tạo ra điện, không thể xảy ra đủ nhanh. Định luật Ohm chỉ đúng khi nguồn dòng điện của bạn ổn định.

Vậy bạn có thể lấy được bao nhiêu công suất từ một viên pin 9V? Bạn có thể đơn giản đặt meter đo amp và nối nó vào pin, nhưng làm vậy có thể không tốt cho meter. Tôi có một kế hoạch khác: Bạn có thể dùng fuse.

Tôi đã đưa ảnh một fuse ở Hình 1-12. Hãy xem lại nếu cần nhớ lại. Đây là *fuse ống* (cartridge fuse), gồm một ống thuỷ tinh nhỏ có nắp kim loại ở mỗi đầu và một sợi dây mảnh chạy dọc ở giữa. Sợi dây được làm từ một hợp kim đặc biệt rất dễ nóng chảy khi có quá nhiều dòng điện chạy qua. Mục đích của fuse là bảo vệ các linh kiện khác trong mạch bằng cách tự cháy trước khi chúng kịp cháy. Việc này được gọi là *đứt fuse* (blowing a fuse).

Các fuse bạn sẽ dùng nên có đường kính 5mm, để bạn có thể kẹp chúng bằng test lead. Hoặc bạn có thể dùng fuse ô tô có những chân nhỏ chìa ra.

Một fuse nên có định mức 1A còn chiếc kia định mức 3A. Trông chúng giống hệt nhau, nhưng nếu nhìn thật kỹ bằng kính lúp, một trong hai nắp đầu của mỗi fuse sẽ có khắc 1A hoặc 3A trên kim loại, có lẽ kèm vài chữ số hoặc chữ cái khác nữa.

Sau khi kiểm tra các fuse, đừng để lẫn chúng! Có lẽ hãy chấm một chấm màu khác nhau lên đầu mỗi chiếc, bằng bút lông.

- Fuse không có cực tính. Bạn có thể lắp nó chiều nào cũng được.

Bắt đầu với fuse 1-amp. Gắn nó vào pin như trong Hình 4-6. Ấn kẹp cá sấu còn tự do vào fuse chỉ trong hai giây. Như vậy là đủ để làm nó chảy. Đừng lo fuse nóng lên; phần tử bên trong fuse sẽ chảy rất nhanh, trước khi bạn kịp cảm thấy nhiệt bên ngoài fuse.

Phiên bản schematic của Hình 4-6 được cho trong Hình 4-7, hình cho thấy nhiều ký hiệu khác nhau được dùng để biểu diễn fuse. Tại sao lại có nhiều như vậy? Tôi thực sự không biết. Thậm chí còn nhiều ký hiệu hơn mà tôi không đưa ra ở đây. Tôi chỉ chọn những ký hiệu có vẻ phổ biến nhất.

Tháo fuse ra khỏi mạch, và nhìn kỹ. (Đừng ghé sát nhìn một fuse vẫn còn dòng điện chạy qua. Đó là một thói quen xấu. Nếu fuse bị quá tải nặng, nó có thể nổ một cách dữ dội hơn.)

![](images/fig065.png)

*Hình 4-6. Cách làm đứt một fuse 1-amp.*

![](images/fig066.png)

*Hình 4-7. Phiên bản schematic của Hình 4-6.*

![](images/fig067.png)

*Hình 4-8. Fuse này đã đứt.*

Bạn có thấy chỗ đứt trên phần tử không? Nó sẽ trông như Hình 4-8. Nếu không thấy chỗ đứt, hãy lặp lại thí nghiệm trong ba giây.

- Fuse không được định mức chính xác. Một số fuse 1-amp có thể cần dòng điện lớn hơn những chiếc khác mới chảy.

Vì bạn đã làm chảy fuse 1-amp, bạn có thể chắc chắn rằng hơn 1 amp đã chạy qua nó—giả sử nó được định mức chính xác. Nhưng hơn bao nhiêu?

Hãy thử fuse 3-amp. Lặp lại thí nghiệm, và lần này để fuse nối trong bốn giây. Tháo fuse ra và kiểm tra. Tôi hy vọng và dự đoán là fuse này không chảy. Nó không chảy, đúng không? Vậy giờ bạn biết dòng điện lớn hơn 1 amp, và nhỏ hơn 3 amp—giả sử các fuse được định mức chính xác. Ngay cả khi chúng không được định mức chính xác, fuse 3-amp chắc chắn phải dễ chảy hơn một fuse 10-amp. Do đó, sẽ an toàn khi đo dòng điện bằng meter, miễn là bạn dùng ổ có nhãn **10A** hoặc **20A**—dù tôi vẫn sẽ giữ fuse 3-amp trong mạch, phòng khi cần.

Bố trí như trong Hình 4-9, ở trang sau. Lần này bạn phải tuyệt đối chắc chắn rằng lead đỏ cắm vào ổ đánh dấu **10A** hoặc **20A**. Xoay núm để đo amp (có lẽ sẽ có một nấc riêng cho 10A hoặc 20A), chạm nhanh meter probe vào fuse, chỉ đủ lâu để đọc màn hình, và bạn thấy gì? Tôi được 1.6A khi thử.

Nhân tiện, meter không được thiết kế để cho dòng điện lớn chạy qua lâu, kể cả khi dùng ổ **10A** hoặc **20A**. Thông thường chúng có thể chịu dòng điện tối đa trong khoảng 15 giây, sau đó cần một khoảng để nguội (cooling-off) kéo dài nửa giờ (half-hour).

Sau thí nghiệm này, hãy chuyển meter lead đỏ về ổ volts-ohms. Giờ bạn có thể nối meter trực tiếp vào pin để đo điện áp của nó, như bạn đã làm ở Hình 3-13.

Điện áp pin của tôi là 8.73. Trong sổ tay, bạn hẳn đã tích luỹ được cả một chuỗi số đo, nên bạn có thể thấy ảnh hưởng của các thí nghiệm đến điện áp pin. Pin không bền lâu khi bị tải vượt quá giới hạn mà chúng được thiết kế.

![](images/fig068.png)

*Hình 4-9. Tìm xem bạn có thể lấy bao nhiêu dòng điện từ một viên pin 9V.*

## Kết luận về dòng điện

Bạn có thể kết luận gì từ thí nghiệm này?

- Ngay cả một viên pin 9V nhỏ cũng có thể cấp hơn 1 amp. Về lý thuyết, như vậy đủ để thắp sáng 50 LED, nếu chúng được đấu song song.

- Nhưng, cấp dòng điện này trong vài giây sẽ làm cạn pin.

Theo Định luật Ohm, pin *lẽ ra phải* cấp bao nhiêu dòng điện qua fuse? Điều đó phụ thuộc vào điện trở trong mạch. Có thể bạn nghĩ điện trở của meter và fuse gần như bằng không, nhưng thực ra fuse có điện trở lớn hơn một đoạn dây thông thường. Bạn có thể tháo nó ra khỏi mạch và đo bằng meter. Fuse của tôi có điện trở khoảng 0.5 ohm.

Giờ, còn bản thân meter thì sao? Bạn không thể bảo nó đo điện trở của chính nó, nhưng bạn có thể tra trong thông số kỹ thuật. Điện trở trong của meter của tôi khoảng 0.5 ohm khi dùng ổ **10A**.

Ngoài ra, bạn đã dùng vài test lead. Có thể bạn nghĩ điện trở của chúng gần như bằng không, nhưng tôi nghĩ các nhà sản xuất đã tiết kiệm độ dày dây trong test lead trong khoảng 10 năm gần đây. Tôi nối mười lead với nhau và đo được điện trở tổng khoảng 2 ohm. Con số này gồm cả điện trở ở chỗ kẹp cá sấu tiếp xúc. Vậy hai test lead có lẽ có điện trở khoảng 0.4 ohm, hoặc hơn nếu bạn dùng loại dài. Rồi còn có meter lead nữa.

Vì meter, fuse và các lead đều mắc nối tiếp trong thí nghiệm này, bạn đã tải pin với tổng cộng khoảng 1.5 ohm, xê xích chút ít. Vậy, theo Định luật Ohm:

```
I = V / R = 9 / 1.5 = 6 amps
```

Vẫn còn một yếu tố nữa. Ngay cả bản thân pin cũng có điện trở! Theo các nguồn tôi đã kiểm tra, pin alkaline 9V có điện trở trong khoảng 1.5 ohm. Do đó, pin lẽ ra phải cấp 3 amp. Nhưng như tôi đã nói từ đầu, Định luật Ohm không nhất thiết đúng khi bạn ép linh kiện vượt quá giới hạn của chúng.

## Dọn dẹp và tái sử dụng

Bạn có thể vứt fuse đã đứt đi.

Pin có thể vẫn dùng được, tuỳ vào bạn đã để nó nối với fuse bao lâu. Tôi sẽ cất nó để dùng sau nếu điện áp của nó từ 8.7V trở lên, nhưng hãy kiểm tra lại trước khi dùng trong các thí nghiệm sau.

Ở hầu hết các nơi, pin có thể được tái chế. Ở một số nơi, luật có thể bắt buộc bạn tái chế pin.
