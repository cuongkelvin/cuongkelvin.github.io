# Chương 7: ĐẠI SỐ BOOLE (BOOLEAN ALGEBRA)

*0 + 0 = 0*<br>*0 + 1 = 1*<br>*1 + 0 = 1*<br>*1 + 1 = 1*<br>**Quy tắc cộng cho các đại lượng Boole**

”Toto ơi, chị nghĩ chúng ta không còn ở Kansas nữa rồi!”<br>**Dorothy, trong The Wizard of Oz**

## 7.1 Giới thiệu

Các quy tắc toán học dựa trên những giới hạn định nghĩa mà ta đặt cho các đại lượng số cụ thể đang xét. Khi ta nói 1 + 1 = 2 hay 3 + 4 = 7, ta ngầm định dùng các đại lượng số nguyên: cùng loại số mà tất cả chúng ta đã học đếm ở bậc tiểu học. Những gì hầu hết mọi người coi là các quy tắc số học hiển nhiên (self-evident) – đúng mọi lúc và cho mọi mục đích – thực ra phụ thuộc vào việc ta định nghĩa một con số là gì.

Chẳng hạn, khi tính toán các đại lượng trong mạch AC, ta thấy các đại lượng số ”thực” vốn đã phục vụ ta rất tốt trong phân tích mạch DC lại không đủ để biểu diễn các đại lượng AC. Ta biết rằng các điện áp cộng lại khi mắc nối tiếp, nhưng ta cũng biết rằng có thể mắc một nguồn AC 3 volt (3-volt) nối tiếp với một nguồn AC 4 volt (4-volt) và có tổng điện áp là 5 volt (3 + 4 = 5)! Điều này có nghĩa là các quy tắc số học bất khả xâm phạm và hiển nhiên (self-evident) đã bị vi phạm? Không, nó chỉ có nghĩa là các quy tắc của số ”thực” không áp dụng cho những loại đại lượng gặp trong mạch AC, nơi mỗi biến đều có cả độ lớn lẫn pha. Do đó, ta phải dùng một loại đại lượng số, hay đối tượng, khác cho mạch AC (số *phức* thay vì số *thực*), và cùng với hệ thống số khác này là một bộ quy tắc khác cho ta biết chúng liên hệ với nhau thế nào.

Một biểu thức như ”3 + 4 = 5” là vô nghĩa trong phạm vi và định nghĩa của số thực, nhưng nó lại hoàn toàn phù hợp trong phạm vi và định nghĩa của số phức (hãy nghĩ tới một tam giác vuông có cạnh đối và cạnh kề là 3 và 4, với cạnh huyền là 5). Vì số phức có hai chiều (two-dimensional), chúng có thể ”cộng” với nhau theo lượng giác, điều mà các số ”thực” một chiều (single-dimension) không làm được.

Logic rất giống toán học ở khía cạnh này: cái gọi là (so-called) ”Định luật” của logic phụ thuộc vào cách ta định nghĩa một mệnh đề là gì. Nhà triết học Hy Lạp Aristotle đã đặt nền móng cho một hệ thống logic chỉ dựa trên hai loại mệnh đề: đúng và sai. Định nghĩa chân lý hai trị (bivalent), tức hai chế độ (two-mode), của ông dẫn đến bốn định luật nền tảng của logic: Luật Đồng nhất (A là A); Luật Không mâu thuẫn (Non-contradiction) (A không phải là không-A (non-A)); Luật Bài trung (hoặc A hoặc không-A (non-A)); và Luật Suy diễn Hợp lý. Cái gọi là (so-called) Định luật này hoạt động trong phạm vi logic nơi một mệnh đề bị giới hạn ở một trong hai giá trị có thể có, nhưng có thể không áp dụng trong những trường hợp mệnh đề có thể mang các giá trị khác ngoài ”đúng” hay ”sai”. Thực tế, nhiều công trình đã và đang được thực hiện về logic ”đa trị” (”multivalued”), hay logic *mờ* (*fuzzy*), nơi mệnh đề có thể đúng hay sai *ở một mức độ hạn chế*. Trong một hệ thống logic như vậy, các ”Định luật” như Luật Bài trung đơn giản là không áp dụng, vì chúng được xây dựng trên giả định hai trị. Tương tự, nhiều tiền đề vốn vi phạm Luật Không mâu thuẫn (Non-contradiction) trong logic Aristotle lại có giá trị trong logic ”mờ”. Một lần nữa, những giới hạn định nghĩa của các giá trị mệnh đề quyết định các Định luật mô tả chức năng và quan hệ của chúng.

Nhà toán học người Anh George Boole (1815-1864) đã tìm cách đưa hệ thống logic của Aristotle về dạng ký hiệu. Năm 1854, Boole viết một chuyên luận về chủ đề này, nhan đề *An Investigation of the Laws of Thought, on Which Are Founded the Mathematical Theories of Logic and Probabilities* (Khảo cứu về các Định luật của Tư duy, nền tảng của các Lý thuyết Toán học về Logic và Xác suất), trong đó hệ thống hoá một số quy tắc quan hệ giữa các đại lượng toán học bị giới hạn ở một trong hai giá trị có thể có: đúng hoặc sai, 1 hoặc 0. Hệ thống toán học của ông được biết đến với tên đại số Boole.

Mọi phép toán số học thực hiện với các đại lượng Boole chỉ có một trong hai kết quả có thể có: 1 hoặc 0. Không có thứ gì như ”2”, ”-1” hay ”1/2” trong thế giới Boole. Đó là một thế giới mà mọi khả năng khác đều không hợp lệ theo quy định. Như người ta có thể đoán, đây không phải loại toán bạn muốn dùng khi cân đối sổ séc hay tính dòng điện qua một resistor. Tuy nhiên, Claude Shannon, người nổi tiếng ở MIT, đã nhận ra cách đại số Boole có thể được áp dụng cho các mạch bật-tắt (on-and-off), nơi mọi tín hiệu được đặc trưng hoặc là ”cao” (1) hoặc là ”thấp” (0). Luận văn năm 1938 của ông, nhan đề *A Symbolic Analysis of Relay and Switching Circuits* (Phân tích ký hiệu các mạch relay và chuyển mạch), đã đưa công trình lý thuyết của Boole vào sử dụng theo cách mà Boole không bao giờ có thể tưởng tượng được, mang lại cho ta một công cụ toán học mạnh mẽ để thiết kế và phân tích mạch digital.

Trong chương này, bạn sẽ thấy nhiều điểm tương đồng giữa đại số Boole và đại số ”thông thường”, loại đại số liên quan đến cái gọi là (so-called) số thực. Chỉ cần nhớ rằng hệ thống số định nghĩa đại số Boole bị giới hạn nghiêm ngặt về phạm vi, và mỗi biến Boole chỉ có thể có một trong hai giá trị: 1 hoặc 0. Do đó, các ”Định luật” của đại số Boole thường khác với các ”Định luật” của đại số số thực (real-number), làm cho những phát biểu như 1 + 1 = 1 trở nên khả thi, điều thường bị coi là vô lý. Một khi bạn hiểu tiền đề rằng mọi đại lượng trong đại số Boole đều bị giới hạn ở hai khả năng 1 và 0, cùng nguyên lý triết học chung rằng các Định luật phụ thuộc vào định nghĩa định lượng, thì sự ”vô lý” của đại số Boole sẽ biến mất.

Cần hiểu rõ rằng số Boole không giống số *nhị phân*. Trong khi số Boole biểu diễn một hệ thống toán học hoàn toàn khác với số thực, nhị phân chẳng là gì khác ngoài một *ký hiệu* thay thế cho số thực. Hai thứ này thường bị nhầm lẫn vì cả toán Boole lẫn ký hiệu nhị phân đều dùng cùng hai ký số: 1 và 0. Điểm khác biệt là các đại lượng Boole bị giới hạn ở một bit duy nhất (1 hoặc 0), trong khi số nhị phân có thể gồm nhiều bit cộng lại theo dạng có trọng số theo vị trí (place-weighted) để thành một giá trị có kích thước hữu hạn bất kỳ. Số nhị phân 10011<sub>2</sub> (”mười chín”) không có chỗ trong thế giới Boole, cũng như số thập phân 2<sub>10</sub> (”hai”) hay số bát phân 32<sub>8</sub> (”hai mươi sáu” (”twenty-six”)).

## 7.2 Số học Boole

Hãy bắt đầu khám phá đại số Boole bằng cách cộng các con số với nhau:

![](images/p184_1.png)

Ba tổng đầu tiên hoàn toàn hợp lý với bất kỳ ai quen với phép cộng sơ đẳng. Tuy nhiên, tổng cuối cùng rất có thể là nguyên nhân gây nhầm lẫn nhiều hơn bất kỳ phát biểu đơn lẻ nào khác trong điện tử digital, vì nó có vẻ trái với các nguyên lý cơ bản của toán học. Ừ thì, nó *có* mâu thuẫn với các nguyên lý cộng của số thực, nhưng không mâu thuẫn với số Boole. Hãy nhớ rằng trong thế giới đại số Boole, chỉ có hai giá trị có thể có cho bất kỳ đại lượng nào và cho bất kỳ phép toán số học nào: 1 hoặc 0. Không có thứ gì như ”2” trong phạm vi các giá trị Boole. Vì tổng ”1 + 1” chắc chắn không phải là 0, theo phép loại trừ nó phải là 1.

Cộng nhiều hay ít số hạng với nhau cũng không quan trọng. Hãy xét các tổng sau:

![](images/p184_2.png)

Hãy nhìn kỹ các tổng hai số hạng (two-term) trong tập phương trình đầu tiên. Khuôn mẫu đó có quen thuộc với bạn không? Đáng lẽ phải quen! Đó chính là khuôn mẫu các số 1 và 0 như thấy trong bảng chân trị của cổng OR. Nói cách khác, phép cộng Boole tương ứng với chức năng logic của cổng ”OR”, cũng như với các tiếp điểm switch song song:

![](images/p185_1.png)

Không có phép trừ trong lĩnh vực toán Boole. Phép trừ ngụ ý sự tồn tại của số âm: 5 - 3 giống như 5 + (-3), và trong đại số Boole, đại lượng âm bị cấm. Cũng không có phép chia trong toán Boole, vì phép chia thực ra chẳng là gì khác ngoài phép trừ lặp, giống như phép nhân là phép cộng lặp.

Phép nhân hợp lệ trong đại số Boole, và may thay nó giống như trong đại số số thực (real-number): bất cứ thứ gì nhân với 0 đều bằng 0, và bất cứ thứ gì nhân với 1 đều không đổi:

![](images/p185_2.png)

Tập phương trình này cũng sẽ trông quen thuộc với bạn: đó chính là khuôn mẫu thấy trong bảng chân trị của cổng AND. Nói cách khác, phép nhân Boole tương ứng với chức năng logic của cổng ”AND”, cũng như với các tiếp điểm switch nối tiếp:

![](images/p186_1.png)

Giống đại số ”thông thường”, đại số Boole dùng các chữ cái để ký hiệu biến. Tuy nhiên, không như đại số ”thông thường”, biến Boole luôn là chữ IN HOA, không bao giờ là chữ thường (lower-case). Vì chúng chỉ được phép mang một trong hai giá trị có thể có, 1 hoặc 0, nên mỗi biến đều có một *phần bù* (*complement*): giá trị ngược với giá trị của nó. Ví dụ, nếu biến ”A” có giá trị 0, thì phần bù của A có giá trị 1. Ký hiệu Boole dùng một vạch ngang phía trên ký tự biến để biểu thị phép lấy bù, như thế này:

![](images/p186_2.png)

Ở dạng viết, phần bù của ”A” được ký hiệu là ”A-not” hoặc ”A-bar” (A gạch ngang). Đôi khi người ta dùng ký hiệu ”phẩy” (”prime”) để biểu diễn phép lấy bù. Ví dụ, A’ sẽ là phần bù của A, giống như dùng ký hiệu phẩy để biểu thị phép lấy đạo hàm trong giải tích thay vì ký hiệu phân số d/dt. Tuy nhiên, thường thì ký hiệu ”vạch ngang” (”bar”) được dùng rộng rãi hơn ký hiệu ”phẩy”, vì những lý do sẽ trở nên rõ ràng hơn ở phần sau của chương này.

Phép lấy bù Boole có dạng tương đương là cổng NOT, hay một tiếp điểm switch hay relay thường đóng (normally-closed):

![](images/p187_1.png)

Định nghĩa cơ bản của các đại lượng Boole đã dẫn đến các quy tắc đơn giản của phép cộng và phép nhân, và đã loại cả phép trừ lẫn phép chia ra khỏi danh sách các phép toán số học hợp lệ. Ta đã có một hệ ký hiệu để biểu thị biến Boole và phần bù của chúng. Trong mục tiếp theo, ta sẽ tiến hành xây dựng các đồng nhất thức Boole.

- **ÔN TẬP:**
- Phép cộng Boole tương đương với chức năng logic *OR*, cũng như các tiếp điểm switch *song song*.
- Phép nhân Boole tương đương với chức năng logic *AND*, cũng như các tiếp điểm switch *nối tiếp*.
- Phép lấy bù Boole tương đương với chức năng logic *NOT*, cũng như các tiếp điểm relay *thường đóng* (*normally-closed*).

## 7.3 Các đồng nhất thức đại số Boole

Trong toán học, *đồng nhất thức* (*identity*) là một phát biểu đúng với mọi giá trị có thể có của biến hay các biến của nó. Đồng nhất thức đại số x + 0 = x cho ta biết rằng bất cứ thứ gì (x) cộng với không cũng bằng chính ”thứ” ban đầu, bất kể ”thứ” đó (x) có giá trị gì. Giống đại số thông thường, đại số Boole có những đồng nhất thức riêng dựa trên các trạng thái hai trị của biến Boole.

Đồng nhất thức Boole đầu tiên là tổng của bất cứ thứ gì với không cũng bằng chính ”thứ” ban đầu. Đồng nhất thức này không khác gì đồng nhất thức tương đương trong đại số số thực (real-number):

![](images/p187_2.png)

Bất kể giá trị của A là gì, đầu ra sẽ luôn giống như vậy: khi A=1, đầu ra cũng sẽ là 1; khi A=0, đầu ra cũng sẽ là 0.

Đồng nhất thức tiếp theo chắc chắn *khác* với bất kỳ đồng nhất thức nào thấy trong đại số thông thường. Ở đây ta phát hiện rằng tổng của bất cứ thứ gì với một là một:

![](images/p188_1.png)

Bất kể giá trị của A là gì, tổng của A và 1 sẽ luôn là 1. Theo một nghĩa nào đó, tín hiệu ”1” *lấn át* tác động của A lên mạch logic, để đầu ra cố định ở mức logic 1.

Tiếp theo, ta xem xét tác động của việc cộng A với A, điều này giống như nối cả hai đầu vào của một cổng OR với nhau và kích chúng bằng cùng một tín hiệu:

![](images/p188_2.png)

Trong đại số số thực (real-number), tổng của hai biến giống nhau bằng hai lần giá trị của biến ban đầu (x + x = 2x), nhưng hãy nhớ rằng không có khái niệm ”2” trong thế giới toán Boole, chỉ có 1 và 0, nên ta không thể nói A + A = 2A. Do đó, khi ta cộng một đại lượng Boole với chính nó, tổng bằng đại lượng ban đầu: 0 + 0 = 0, và 1 + 1 = 1.

Đưa khái niệm phép lấy bù riêng có của Boole vào một đồng nhất thức cộng, ta thấy một hiệu ứng thú vị. Vì giữa một biến bất kỳ và phần bù của nó phải có một giá trị ”1”, và vì tổng của bất kỳ đại lượng Boole nào với 1 là 1, nên tổng của một biến với phần bù của nó phải bằng 1:

![](images/p188_3.png)

Cũng như có bốn đồng nhất thức cộng Boole (A+0, A+1, A+A và A+A’), cũng có bốn đồng nhất thức nhân: Ax0, Ax1, AxA và AxA’. Trong số này, hai đồng nhất thức đầu không khác gì các biểu thức tương đương trong đại số thông thường:

![](images/p189_1.png)

Đồng nhất thức nhân thứ ba biểu thị kết quả của một đại lượng Boole nhân với chính nó. Trong đại số thông thường, tích của một biến với chính nó là *bình phương* của biến đó (3 x 3 = 3<sup>2</sup> = 9). Tuy nhiên, khái niệm ”bình phương” ngụ ý đại lượng 2, vốn không có nghĩa trong đại số Boole, nên ta không thể nói A x A = A<sup>2</sup>. Thay vào đó, ta thấy rằng tích của một đại lượng Boole với chính nó là đại lượng ban đầu, vì 0 x 0 = 0 và 1 x 1 = 1:

![](images/p189_2.png)

Đồng nhất thức nhân thứ tư không có tương đương trong đại số thông thường vì nó dùng phần bù của một biến, một khái niệm riêng có của toán Boole. Vì giữa một biến bất kỳ và phần bù của nó phải có một giá trị ”0”, và vì tích của bất kỳ đại lượng Boole nào với 0 là 0, nên tích của một biến với phần bù của nó phải bằng 0:

![](images/p189_3.png)

Tóm lại, ta có bốn đồng nhất thức Boole cơ bản cho phép cộng và bốn cho phép nhân:

![](images/p189_4.png)

Một đồng nhất thức khác liên quan đến phép lấy bù là *bù kép* (*double complement*): một biến bị đảo hai lần. Lấy bù một biến hai lần (hay một số chẵn lần bất kỳ) cho ra giá trị Boole ban đầu. Điều này tương tự như phép đổi dấu (nhân với -1) trong đại số số thực (real-number): một số chẵn lần đổi dấu triệt tiêu nhau để lại giá trị ban đầu:

![](images/p190_1.png)

## 7.4 Các tính chất đại số Boole

Một loại đồng nhất thức toán học khác, gọi là ”tính chất” hay ”định luật”, mô tả cách các biến khác nhau liên hệ với nhau trong một hệ thống số. Một trong các tính chất này được gọi là *tính giao hoán* (*commutative property*), và nó áp dụng như nhau cho phép cộng và phép nhân. Về bản chất, tính giao hoán cho ta biết rằng ta có thể đảo thứ tự các biến được cộng với nhau hoặc nhân với nhau mà không làm thay đổi tính đúng của biểu thức:

![](images/p190_2.png)

![](images/p191_1.png)

Cùng với tính giao hoán của phép cộng và phép nhân, ta có *tính kết hợp* (*associative property*), cũng áp dụng tốt như nhau cho phép cộng và phép nhân. Tính chất này cho ta biết rằng ta có thể kết hợp các nhóm biến được cộng hoặc nhân với nhau bằng dấu ngoặc đơn mà không làm thay đổi tính đúng của phương trình.

![](images/p191_2.png)

![](images/p192_1.png)

Cuối cùng, ta có *tính phân phối* (*distributive property*), minh hoạ cách khai triển một biểu thức Boole tạo bởi tích của một tổng, và theo chiều ngược lại cho ta thấy cách đặt các số hạng làm thừa số chung ra khỏi các tổng các tích (sums-of-products) Boole:

![](images/p192_2.png)

Tóm lại, đây là ba tính chất cơ bản: giao hoán, kết hợp và phân phối.

![](images/p193_1.png)

## 7.5 Các quy tắc rút gọn Boole

Đại số Boole được dùng thực tế nhất trong việc rút gọn mạch logic. Nếu ta chuyển chức năng của một mạch logic sang dạng ký hiệu (Boole), và áp dụng những quy tắc đại số nhất định cho phương trình thu được để giảm số số hạng và/hoặc số phép toán số học, phương trình đã rút gọn có thể được chuyển ngược lại sang dạng mạch để có một mạch logic thực hiện cùng chức năng với ít linh kiện hơn. Nếu đạt được chức năng tương đương với ít linh kiện hơn, kết quả sẽ là độ tin cậy tăng lên và chi phí sản xuất giảm xuống.

Với mục đích đó, mục này trình bày một số quy tắc của đại số Boole dùng để rút gọn biểu thức về dạng đơn giản nhất. Các đồng nhất thức và tính chất đã ôn lại trong chương này rất hữu ích trong việc rút gọn Boole, và phần lớn giống với nhiều đồng nhất thức và tính chất của đại số ”thông thường”. Tuy nhiên, các quy tắc trình bày trong mục này đều riêng có của toán Boole.

![](images/p193_2.png)

Quy tắc này có thể được chứng minh bằng ký hiệu bằng cách đặt ”A” làm thừa số chung của hai số hạng, rồi áp dụng các quy tắc A + 1 = 1 và 1A = A để đạt kết quả cuối cùng:

![](images/p194_1.png)

Hãy để ý cách quy tắc A + 1 = 1 đã được dùng để rút gọn số hạng (B + 1) thành 1. Khi một quy tắc như ”A + 1 = 1” được biểu thị bằng chữ ”A”, điều đó không có nghĩa là nó chỉ áp dụng cho các biểu thức chứa ”A”. Thứ mà ”A” đại diện trong một quy tắc như A + 1 = 1 là *bất kỳ* biến Boole hay tập hợp biến nào. Đây có lẽ là khái niệm khó nắm nhất với người mới học trong việc rút gọn Boole: áp dụng các đồng nhất thức, tính chất và quy tắc chuẩn hoá cho những biểu thức không ở dạng chuẩn.

Chẳng hạn, biểu thức Boole ABC + 1 cũng rút gọn thành 1 nhờ đồng nhất thức ”A + 1 = 1”. Trong trường hợp này, ta nhận ra rằng số hạng ”A” trong dạng chuẩn của đồng nhất thức có thể đại diện cho toàn bộ số hạng ”ABC” trong biểu thức ban đầu.

Quy tắc tiếp theo trông giống quy tắc đầu tiên trình bày trong mục này, nhưng thực ra khá khác và đòi hỏi một cách chứng minh khéo léo hơn:

![](images/p194_2.png)

![](images/p195_1.png)

Hãy để ý cách quy tắc vừa rồi (A + AB = A) được dùng để ”bỏ rút gọn” (”un-simplify”) số hạng ”A” đầu tiên trong biểu thức, đổi ”A” thành ”A + AB”. Mặc dù điều này có vẻ là một bước lùi, nó chắc chắn đã giúp rút gọn biểu thức thành một thứ đơn giản hơn! Đôi khi trong toán học, ta phải đi những bước ”lùi” để đạt được lời giải tinh tế nhất. Biết khi nào nên đi một bước như vậy và khi nào không là một phần của nghệ thuật (art-form) đại số, giống như một chiến thắng trong ván cờ vua hầu như luôn đòi hỏi những sự hy sinh có tính toán.

Một quy tắc khác liên quan đến việc rút gọn một biểu thức tích các tổng (product-of-sums):

![](images/p195_2.png)

Và cách chứng minh tương ứng:

![](images/p196_1.png)

Tóm lại, đây là ba quy tắc rút gọn Boole mới được trình bày trong mục này:

![](images/p196_2.png)

## 7.6 Các ví dụ rút gọn mạch

Hãy bắt đầu với một mạch cổng bán dẫn cần rút gọn. Các tín hiệu đầu vào ”A”, ”B” và ”C” được giả định là đến từ switch, cảm biến, hoặc có thể từ các mạch cổng khác. Các tín hiệu này bắt nguồn từ đâu không quan trọng trong nhiệm vụ rút gọn cổng.

![](images/p196_3.png)

Bước đầu tiên trong việc rút gọn phải là viết một biểu thức Boole cho mạch này. Việc này dễ dàng thực hiện từng bước nếu ta bắt đầu bằng cách viết các biểu thức con (sub-expressions) ở đầu ra của mỗi cổng, tương ứng với các tín hiệu đầu vào của mỗi cổng. Hãy nhớ rằng cổng OR tương đương với phép cộng Boole, còn cổng AND tương đương với phép nhân Boole. Ví dụ, tôi sẽ viết các biểu thức con (sub-expressions) ở đầu ra của ba cổng đầu tiên:

![](images/p197_1.png)

. . . rồi một biểu thức con (sub-expression) khác cho cổng tiếp theo:

![](images/p197_2.png)

Cuối cùng, ta thấy đầu ra (”Q”) bằng biểu thức AB + BC(B + C):

![](images/p197_3.png)

Bây giờ khi đã có một biểu thức Boole để làm việc, ta cần áp dụng các quy tắc của đại số Boole để rút gọn biểu thức về dạng đơn giản nhất (đơn giản nhất được định nghĩa là cần ít cổng nhất để triển khai):

![](images/p198_1.png)

Biểu thức cuối cùng, B(A + C), đơn giản hơn nhiều so với biểu thức ban đầu, nhưng thực hiện cùng chức năng. Nếu muốn kiểm chứng điều này, bạn có thể lập bảng chân trị cho cả hai biểu thức và xác định trạng thái của Q (đầu ra của mạch) cho cả tám tổ hợp trạng thái logic (logic-state) của A, B và C, cho cả hai mạch. Hai bảng chân trị phải giống hệt nhau.

Bây giờ, ta phải tạo sơ đồ mạch từ biểu thức Boole này. Để làm vậy, hãy tính biểu thức theo đúng thứ tự thực hiện phép toán (nhân trước cộng, các phép toán trong ngoặc đơn trước mọi thứ khác), và vẽ cổng cho mỗi bước. Hãy nhớ lại rằng cổng OR tương đương với phép cộng Boole, còn cổng AND tương đương với phép nhân Boole. Trong trường hợp này, ta sẽ bắt đầu với biểu thức con (sub-expression) ”A + C”, là một cổng OR:

![](images/p198_2.png)

Bước tiếp theo trong việc tính biểu thức ”B(A + C)” là nhân (cổng AND) tín hiệu B với đầu ra của cổng trước (A + C):

![](images/p198_3.png)

Rõ ràng, mạch này đơn giản hơn nhiều so với mạch ban đầu, chỉ có hai cổng logic thay vì năm. Việc giảm linh kiện như vậy dẫn đến tốc độ hoạt động cao hơn (ít thời gian trễ hơn từ lúc tín hiệu đầu vào chuyển đổi đến lúc tín hiệu đầu ra chuyển đổi), tiêu thụ power ít hơn, chi phí thấp hơn và độ tin cậy cao hơn.

Các mạch relay cơ điện, vốn thường chậm hơn, tiêu thụ nhiều power điện hơn để hoạt động, đắt hơn và có tuổi thọ trung bình ngắn hơn so với các mạch bán dẫn tương ứng, được hưởng lợi rất nhiều từ việc rút gọn Boole. Hãy xét một mạch ví dụ:

![](images/p199_1.png)

Như trước, bước đầu tiên trong việc rút gọn mạch này về dạng đơn giản nhất phải là lập một biểu thức Boole từ sơ đồ mạch. Cách dễ nhất mà tôi tìm được để làm việc này là theo cùng các bước mà tôi thường theo để rút gọn một mạng resistor nối tiếp-song song (series-parallel) về một điện trở tổng duy nhất. Ví dụ, hãy xem mạng resistor sau, với các resistor được bố trí theo cùng kiểu kết nối như các tiếp điểm relay trong mạch trước, và công thức điện trở tổng tương ứng:

![](images/p199_2.png)

Hãy nhớ rằng tiếp điểm song song tương đương với phép cộng Boole, còn tiếp điểm nối tiếp tương đương với phép nhân Boole. Hãy viết một biểu thức Boole cho mạch tiếp điểm relay này, theo cùng thứ tự ưu tiên mà bạn sẽ theo khi rút gọn một mạng resistor nối tiếp-song song (series-parallel) về một điện trở tổng. Có thể hữu ích nếu viết một biểu thức con (sub-expression) Boole ở bên trái mỗi ”bậc thang” của ladder, để giúp sắp xếp việc viết biểu thức (expression-writing):

![](images/p200_1.png)

Bây giờ khi đã có một biểu thức Boole để làm việc, ta cần áp dụng các quy tắc của đại số Boole để rút gọn biểu thức về dạng đơn giản nhất (đơn giản nhất được định nghĩa là cần ít tiếp điểm relay nhất để triển khai):

![](images/p200_2.png)

Những người có đầu óc toán học hơn sẽ thấy rằng hai bước dùng quy tắc ”A + AB = A” có thể được gộp thành một bước duy nhất, vì quy tắc có thể mở rộng thành: ”A + AB + AC + AD + . . . = A”

![](images/p200_3.png)

Như bạn thấy, mạch đã rút gọn đơn giản hơn nhiều so với mạch ban đầu, nhưng thực hiện cùng chức năng logic:

![](images/p201_1.png)

- **ÔN TẬP:**
- Để chuyển một mạch cổng sang biểu thức Boole, hãy đánh nhãn đầu ra của mỗi cổng bằng một biểu thức con (sub-expression) Boole tương ứng với các tín hiệu đầu vào của cổng, cho đến khi đạt được biểu thức cuối cùng ở cổng cuối cùng.
- Để chuyển một biểu thức Boole sang mạch cổng, hãy tính biểu thức theo thứ tự thực hiện phép toán chuẩn: nhân trước cộng, và các phép toán trong ngoặc đơn trước mọi thứ khác.
- Để chuyển một mạch ladder logic sang biểu thức Boole, hãy đánh nhãn mỗi bậc thang bằng một biểu thức con (sub-expression) Boole tương ứng với các tín hiệu đầu vào của tiếp điểm, cho đến khi đạt được biểu thức cuối cùng ở cuộn dây hay đèn cuối cùng. Để xác định thứ tự tính toán đúng, hãy coi các tiếp điểm như thể chúng là resistor, và như thể bạn đang xác định điện trở tổng của mạng nối tiếp-song song (series-parallel) do chúng tạo thành. Nói cách khác, trước hết hãy tìm các tiếp điểm *trực tiếp* nối tiếp hoặc *trực tiếp* song song với nhau, rồi ”thu gọn” chúng thành các biểu thức con (sub-expressions) Boole tương đương trước khi chuyển sang các tiếp điểm khác.
- Để chuyển một biểu thức Boole sang mạch ladder logic, hãy tính biểu thức theo thứ tự thực hiện phép toán chuẩn: nhân trước cộng, và các phép toán trong ngoặc đơn trước mọi thứ khác.

## 7.7 Hàm Exclusive-OR

Một phần tử vắng mặt rõ rệt trong tập các phép toán Boole là Exclusive-OR. Trong khi hàm OR tương đương với phép cộng Boole, hàm AND với phép nhân Boole, và hàm NOT (bộ đảo) với phép lấy bù Boole, thì không có tương đương Boole trực tiếp nào cho Exclusive-OR. Tuy nhiên, điều đó không ngăn người ta xây dựng một ký hiệu để biểu diễn nó:

![](images/p201_2.png)

Ký hiệu này hiếm khi được dùng trong biểu thức Boole vì các đồng nhất thức, định luật và quy tắc rút gọn liên quan đến phép cộng, phép nhân và phép lấy bù không áp dụng cho nó. Tuy nhiên, có một cách biểu diễn hàm Exclusive-OR theo OR và AND, như đã trình bày trong các chương trước: AB’ + A’B

![](images/p202_1.png)

Là một tương đương Boole, quy tắc này có thể hữu ích trong việc rút gọn một số biểu thức Boole. Bất kỳ biểu thức nào theo dạng AB’ + A’B (hai cổng AND và một cổng OR) đều có thể được thay bằng một cổng Exclusive-OR duy nhất.

## 7.8 Các định lý DeMorgan

Một nhà toán học tên là DeMorgan đã xây dựng một cặp quy tắc quan trọng liên quan đến phép lấy bù nhóm trong đại số Boole. Khi nói phép lấy bù *nhóm*, tôi muốn nói đến phần bù của một nhóm số hạng, được biểu diễn bằng một vạch dài phía trên nhiều hơn một biến.

Hẳn bạn còn nhớ từ chương về cổng logic rằng đảo tất cả các đầu vào của một cổng sẽ đảo chức năng cốt lõi của cổng đó từ AND sang OR, hoặc ngược lại, và cũng đảo đầu ra. Vì vậy, một cổng OR có tất cả các đầu vào bị đảo (một cổng Negative-OR) hoạt động giống như một cổng NAND, và một cổng AND có tất cả các đầu vào bị đảo (một cổng Negative-AND) hoạt động giống như một cổng NOR. Các định lý DeMorgan phát biểu cùng sự tương đương đó theo dạng ”ngược”: đảo đầu ra của bất kỳ cổng nào cho ra cùng chức năng như loại cổng ngược lại (AND so với OR) với các đầu vào bị đảo:

![](images/p203_1.png)

Một vạch dài kéo qua số hạng AB đóng vai trò ký hiệu nhóm, và vì vậy hoàn toàn khác với tích của A và B được đảo riêng rẽ. Nói cách khác, (AB)’ không bằng A’B’. Vì ký hiệu ”phẩy” (’) không thể kéo dài qua hai biến như vạch ngang, ta buộc phải dùng ngoặc đơn để nó áp dụng cho toàn bộ số hạng AB trong câu trước. Tuy nhiên, vạch ngang tự đóng vai trò ký hiệu nhóm khi được kéo dài qua nhiều hơn một biến. Điều này có ảnh hưởng sâu sắc đến cách tính và rút gọn biểu thức Boole, như ta sẽ thấy.

Định lý DeMorgan có thể được hình dung như việc *bẻ* một ký hiệu vạch dài. Khi một vạch dài bị bẻ, phép toán ngay bên dưới chỗ bẻ đổi từ cộng sang nhân, hoặc ngược lại, và các mảnh vạch bị bẻ vẫn nằm trên từng biến riêng lẻ. Để minh hoạ:

![](images/p203_2.png)

Khi có nhiều ”lớp” vạch trong một biểu thức, bạn chỉ có thể bẻ *mỗi lần một vạch*, và nói chung bắt đầu rút gọn bằng cách bẻ vạch dài nhất (trên cùng) trước sẽ dễ hơn. Để minh hoạ, hãy lấy biểu thức (A + (BC)’)’ và rút gọn nó bằng các Định lý DeMorgan:

![](images/p204_1.png)

Theo lời khuyên bẻ vạch dài nhất (trên cùng) trước, tôi sẽ bắt đầu bằng cách bẻ vạch phủ toàn bộ biểu thức làm bước đầu tiên:

![](images/p204_2.png)

Kết quả là mạch ban đầu được rút gọn thành một cổng AND ba đầu vào (three-input) với đầu vào A bị đảo:

![](images/p204_3.png)

Bạn *không bao giờ* nên bẻ nhiều hơn một vạch trong một bước, như minh hoạ ở đây:

![](images/p204_4.png)

Dù có hấp dẫn đến đâu khi muốn tiết kiệm bước và bẻ nhiều hơn một vạch mỗi lần, điều đó thường dẫn đến kết quả sai, nên đừng làm vậy!

Có thể rút gọn đúng biểu thức này bằng cách bẻ vạch ngắn trước, thay vì vạch dài trước:

![](images/p205_1.png)

Kết quả cuối cùng giống nhau, nhưng cần nhiều bước hơn so với cách thứ nhất, nơi vạch dài nhất được bẻ trước. Hãy để ý cách ở bước thứ ba ta đã bẻ vạch dài ở hai chỗ. Đây là một phép toán hợp lệ, và không giống việc bẻ hai vạch trong một bước! Lệnh cấm bẻ nhiều hơn một vạch trong một bước *không* phải là lệnh cấm bẻ một vạch ở nhiều hơn một chỗ. Bẻ ở nhiều hơn một *chỗ* trong một bước là được; bẻ nhiều hơn một *vạch* trong một bước thì không.

Có thể bạn đang thắc mắc tại sao lại đặt ngoặc đơn quanh biểu thức con (sub-expression) B’ + C’, khi tôi vừa bỏ chúng ở bước tiếp theo. Tôi làm vậy để nhấn mạnh một khía cạnh quan trọng nhưng dễ bị bỏ qua của định lý DeMorgan. Vì vạch dài có chức năng như một ký hiệu nhóm, các biến trước đây được nhóm bởi một vạch đã bị bẻ phải vẫn được nhóm lại, kẻo mất thứ tự ưu tiên đúng (thứ tự thực hiện phép toán). Trong ví dụ này, việc tôi quên đặt ngoặc đơn sau khi bẻ vạch ngắn thực sự không quan trọng, nhưng trong các trường hợp khác thì có thể. Hãy xét ví dụ này, bắt đầu với một biểu thức khác:

![](images/p205_2.png)

![](images/p206_1.png)

Như bạn thấy, việc duy trì cách nhóm được ngầm định bởi các vạch lấy bù cho biểu thức này là cốt yếu để có được đáp số đúng.

Hãy áp dụng các nguyên lý của định lý DeMorgan vào việc rút gọn một mạch cổng:

![](images/p206_2.png)

Như mọi khi, bước đầu tiên trong việc rút gọn mạch này phải là tạo một biểu thức Boole tương đương. Ta có thể làm việc này bằng cách đặt nhãn biểu thức con (sub-expression) ở đầu ra của mỗi cổng, khi các đầu vào đã biết. Đây là bước đầu tiên trong quá trình này:

![](images/p206_3.png)

Tiếp theo, ta có thể đánh nhãn đầu ra của cổng NOR đầu tiên và cổng NAND. Khi làm việc với các cổng có đầu ra đảo (inverted-output), tôi thấy dễ hơn nếu viết biểu thức cho đầu ra của cổng *chưa có* phép đảo cuối cùng, với một mũi tên chỉ tới ngay trước bong bóng đảo. Sau đó, tại dây đi ra khỏi cổng (sau bong bóng), tôi viết biểu thức đầy đủ đã lấy bù. Điều này giúp bảo đảm tôi không quên một vạch lấy bù trong biểu thức con (sub-expression), bằng cách buộc mình tách việc viết biểu thức (expression-writing) thành hai bước:

![](images/p207_1.png)

Cuối cùng, ta viết một biểu thức (hoặc một cặp biểu thức) cho cổng NOR cuối cùng:

![](images/p207_2.png)

Bây giờ, ta rút gọn biểu thức này bằng các đồng nhất thức, tính chất, quy tắc và định lý (De-Morgan) của đại số Boole:

![](images/p208_1.png)

Mạch cổng tương đương cho biểu thức đã được rút gọn nhiều (much-simplified) này như sau:

![](images/p208_2.png)

- **ÔN TẬP**
- Các Định lý DeMorgan mô tả sự tương đương giữa các cổng có đầu vào đảo và các cổng có đầu ra đảo. Nói đơn giản, cổng NAND tương đương với cổng Negative-OR, và cổng NOR tương đương với cổng Negative-AND.
- Khi ”bẻ” một vạch lấy bù trong biểu thức Boole, phép toán ngay bên dưới chỗ bẻ (cộng hoặc nhân) đổi ngược lại, và các mảnh vạch bị bẻ vẫn nằm trên các số hạng tương ứng.
- Thường thì tiếp cận bài toán bằng cách bẻ vạch dài nhất (trên cùng) trước khi bẻ bất kỳ vạch nào bên dưới nó sẽ dễ hơn. Bạn *không bao giờ* được cố bẻ hai vạch trong một bước!
- Vạch lấy bù có chức năng như ký hiệu nhóm. Vì vậy, khi một vạch bị bẻ, các số hạng bên dưới nó phải vẫn được nhóm lại. Có thể đặt ngoặc đơn quanh các số hạng được nhóm này để giúp tránh làm thay đổi thứ tự ưu tiên.

## 7.9 Chuyển bảng chân trị thành biểu thức Boole

Khi thiết kế mạch digital, người thiết kế thường bắt đầu với một bảng chân trị mô tả mạch phải làm gì. Nhiệm vụ thiết kế phần lớn là xác định loại mạch nào sẽ thực hiện chức năng được mô tả trong bảng chân trị. Trong khi một số người có vẻ có khả năng bẩm sinh nhìn vào bảng chân trị và ngay lập tức hình dung ra mạch cổng logic hay mạch logic relay cần thiết cho nhiệm vụ, thì có những kỹ thuật theo quy trình dành cho những người còn lại chúng ta. Ở đây, đại số Boole chứng tỏ sự hữu ích của nó theo cách ấn tượng nhất.

Để minh hoạ phương pháp theo quy trình này, ta nên bắt đầu với một bài toán thiết kế thực tế. Giả sử ta được giao nhiệm vụ thiết kế một mạch phát hiện ngọn lửa cho một lò đốt chất thải độc hại. Sức nóng dữ dội của lửa nhằm trung hoà độc tính của chất thải được đưa vào lò đốt. Những kỹ thuật dựa trên đốt cháy (combustion-based) như vậy thường được dùng để trung hoà chất thải y tế, loại có thể bị nhiễm virus hay vi khuẩn chết người:

![](images/p209_1.png)

Chừng nào ngọn lửa còn được duy trì trong lò đốt, việc phun chất thải vào để trung hoà là an toàn. Tuy nhiên, nếu ngọn lửa bị tắt, sẽ không an toàn khi tiếp tục phun chất thải vào buồng đốt, vì nó sẽ thoát ra ống xả mà chưa được trung hoà (un-neutralized), và gây mối đe doạ sức khoẻ cho bất kỳ ai ở gần ống xả. Thứ ta cần trong hệ thống này là một cách chắc chắn để phát hiện sự có mặt của ngọn lửa, và chỉ cho phép phun chất thải nếu ngọn lửa được hệ thống phát hiện lửa ”xác nhận”.

Có một số công nghệ phát hiện lửa (flame-detection) khác nhau: quang học (phát hiện ánh sáng), nhiệt (phát hiện nhiệt độ cao), và dẫn điện (phát hiện các hạt bị ion hoá trong đường đi của ngọn lửa), mỗi công nghệ có ưu và nhược điểm riêng. Giả sử do mức độ nguy hiểm cao liên quan đến khả năng chất thải chưa trung hoà (un-neutralized) thoát ra ống xả của lò đốt này, người ta quyết định làm cho hệ thống phát hiện lửa có dự phòng (nhiều cảm biến), để hỏng một cảm biến duy nhất không dẫn đến phát thải chất độc ra ống xả. Mỗi cảm biến được trang bị một tiếp điểm thường hở (normally-open) (hở nếu không có lửa, đóng nếu phát hiện lửa) mà ta sẽ dùng để kích các đầu vào của một hệ thống logic:

![](images/p210_1.png)

Nhiệm vụ của ta bây giờ là thiết kế mạch của hệ thống logic để mở van chất thải khi và chỉ khi các cảm biến xác nhận có lửa tốt. Tuy nhiên, trước hết ta phải quyết định hành vi logic của hệ thống điều khiển này nên là gì. Ta có muốn van được mở nếu chỉ một trong ba cảm biến phát hiện lửa không? Có lẽ là không, vì như vậy sẽ làm mất mục đích của việc có nhiều cảm biến. Nếu bất kỳ cảm biến nào bị hỏng theo cách báo sai là có lửa khi không có, một hệ thống logic dựa trên nguyên tắc ”bất kỳ một trong ba cảm biến báo có lửa” sẽ cho cùng đầu ra như một hệ thống một cảm biến (single-sensor) gặp cùng sự cố. Một giải pháp tốt hơn nhiều là thiết kế hệ thống sao cho van được lệnh mở khi và chỉ khi *cả ba cảm biến* đều phát hiện lửa tốt. Bằng cách này, bất kỳ cảm biến hỏng đơn lẻ nào báo sai là có lửa cũng không thể giữ van ở vị trí mở; thay vào đó, cần cả ba cảm biến hỏng theo cùng một cách – một tình huống rất khó xảy ra – thì tình trạng nguy hiểm này mới xảy ra.

Như vậy, bảng chân trị của ta sẽ trông như thế này:

![](images/p211_1.png)

Không cần nhiều suy nghĩ để nhận ra rằng chức năng này có thể được tạo ra bằng một cổng AND ba đầu vào (three-input): đầu ra của mạch sẽ ”cao” khi và chỉ khi đầu vào A *VÀ* đầu vào B *VÀ* đầu vào C đều ”cao”:

![](images/p211_2.png)

Nếu dùng mạch relay, ta có thể tạo chức năng AND này bằng cách nối ba tiếp điểm relay nối tiếp, hoặc đơn giản là nối ba tiếp điểm cảm biến nối tiếp, để cách duy nhất có thể gửi power điện tới mở van chất thải là khi cả ba cảm biến đều báo có lửa:

![](images/p212_1.png)

Mặc dù chiến lược thiết kế này tối đa hoá an toàn, nó làm cho hệ thống rất dễ bị ảnh hưởng bởi các sự cố cảm biến kiểu ngược lại. Giả sử một trong ba cảm biến bị hỏng theo cách báo không có lửa khi thực sự có lửa tốt trong buồng đốt của lò. Sự cố đơn lẻ đó sẽ đóng van chất thải một cách không cần thiết, dẫn đến mất thời gian sản xuất và lãng phí nhiên liệu (duy trì một ngọn lửa không được dùng để đốt chất thải).

Sẽ tốt nếu có một hệ thống logic chấp nhận được loại sự cố này mà không dừng hệ thống một cách không cần thiết, nhưng vẫn có dự phòng cảm biến để duy trì an toàn khi bất kỳ cảm biến đơn lẻ nào bị hỏng ở mức ”cao” (luôn báo có lửa, dù có lửa để phát hiện hay không). Một chiến lược đáp ứng cả hai nhu cầu là logic cảm biến ”hai trong ba”, theo đó van chất thải được mở nếu ít nhất hai trong ba cảm biến báo có lửa tốt. Bảng chân trị cho một hệ thống như vậy sẽ trông như thế này:

![](images/p213_1.png)

Ở đây, không nhất thiết rõ ràng loại mạch logic nào sẽ thoả mãn bảng chân trị. Tuy nhiên, một phương pháp đơn giản để thiết kế mạch như vậy được tìm thấy trong một dạng chuẩn của biểu thức Boole gọi là dạng *tổng các tích* (*Sum-Of-Products*), hay *SOP*. Như bạn có thể đoán, một biểu thức Boole tổng các tích (Sum-Of-Products) đúng theo nghĩa đen là một tập các số hạng Boole được cộng (*lấy tổng*) với nhau, mỗi số hạng là một tổ hợp nhân (*tích*) các biến Boole. Một ví dụ về biểu thức SOP sẽ là thứ như thế này: ABC + BC + DF, tổng của các tích ”ABC”, ”BC” và ”DF”.

Biểu thức tổng các tích (Sum-Of-Products) dễ dàng được tạo ra từ bảng chân trị. Tất cả những gì ta phải làm là xem xét bảng chân trị để tìm các hàng có đầu ra ”cao” (1), và viết một số hạng tích Boole có giá trị bằng 1 với các điều kiện đầu vào đó. Chẳng hạn, ở hàng thứ tư từ trên xuống trong bảng chân trị của hệ thống logic hai trong ba (two-out-of-three) của ta, nơi A=0, B=1 và C=1, số hạng tích sẽ là A’BC, vì số hạng đó sẽ có giá trị 1 khi và chỉ khi A=0, B=1 và C=1:

![](images/p213_2.png)

Ba hàng khác của bảng chân trị có giá trị đầu ra là 1, nên các hàng đó cũng cần các biểu thức tích Boole để biểu diễn chúng:

![](images/p214_1.png)

Cuối cùng, ta nối bốn biểu thức tích Boole này lại với nhau bằng phép cộng, để tạo một biểu thức Boole duy nhất mô tả toàn bộ bảng chân trị:

![](images/p214_2.png)

Bây giờ khi đã có một biểu thức Boole tổng các tích (Sum-Of-Products) cho chức năng của bảng chân trị, ta có thể dễ dàng thiết kế một mạch cổng logic hay mạch logic relay dựa trên biểu thức đó:

![](images/p215_1.png)

![](images/p216_1.png)

Tiếc là cả hai mạch này đều khá phức tạp, và có thể được hưởng lợi từ việc rút gọn. Dùng các kỹ thuật đại số Boole, biểu thức có thể được rút gọn đáng kể:

![](images/p217_1.png)

Nhờ việc rút gọn, giờ đây ta có thể xây dựng các mạch logic đơn giản hơn nhiều thực hiện cùng chức năng, ở dạng cổng hoặc dạng relay:

![](images/p218_1.png)

Mạch nào trong hai mạch này cũng sẽ thực hiện đầy đủ nhiệm vụ vận hành van chất thải của lò đốt dựa trên việc xác nhận ngọn lửa từ hai trong ba cảm biến lửa. Tối thiểu, đây là những gì ta cần để có một hệ thống lò đốt an toàn. Tuy nhiên, ta có thể mở rộng chức năng của hệ thống bằng cách thêm vào mạch logic được thiết kế để phát hiện nếu bất kỳ cảm biến nào không thống nhất với hai cảm biến kia.

Nếu cả ba cảm biến đều hoạt động đúng, chúng phải phát hiện lửa với độ chính xác như nhau. Do đó, chúng phải hoặc cùng báo ”thấp” (000: không có lửa) hoặc cùng báo ”cao” (111: có lửa tốt). Bất kỳ tổ hợp đầu ra nào khác (001, 010, 011, 100, 101 hoặc 110) đều là sự bất đồng giữa các cảm biến, và do đó có thể dùng làm dấu hiệu chỉ báo khả năng hỏng cảm biến. Nếu ta thêm mạch để phát hiện bất kỳ trong sáu điều kiện ”bất đồng cảm biến” này, ta có thể dùng đầu ra của mạch đó để kích hoạt báo động. Người giám sát lò đốt khi đó sẽ cân nhắc giữa việc tiếp tục vận hành với một cảm biến có thể đã hỏng (đầu vào: 011, 101 hoặc 110), hoặc dừng lò đốt để tuyệt đối an toàn. Ngoài ra, nếu lò đốt đã dừng (không có lửa), và một hoặc nhiều cảm biến vẫn báo có lửa (001, 010, 011, 100, 101 hoặc 110) trong khi (các) cảm biến kia báo không có lửa, sẽ biết chắc chắn có vấn đề với cảm biến.

Bước đầu tiên trong việc thiết kế mạch phát hiện ”bất đồng cảm biến” này là viết một bảng chân trị mô tả hành vi của nó. Vì ta đã có một bảng chân trị mô tả đầu ra của mạch logic ”có lửa tốt”, ta chỉ cần thêm một cột đầu ra khác vào bảng để biểu diễn mạch thứ hai, và lập một bảng biểu diễn toàn bộ hệ thống logic:

![](images/p219_1.png)

Mặc dù có thể tạo một biểu thức tổng các tích (Sum-Of-Products) cho cột mới này của bảng chân trị, nó sẽ cần sáu số hạng, mỗi số hạng ba biến! Một biểu thức Boole như vậy sẽ cần nhiều bước để rút gọn, với khả năng lớn mắc lỗi đại số:

![](images/p220_1.png)

Một cách thay thế cho việc tạo biểu thức tổng các tích (Sum-Of-Products) để tính đến mọi điều kiện đầu ra ”cao” (1) trong bảng chân trị là tạo một biểu thức *tích các tổng* (*Product-Of-Sums*), hay *POS*, để tính đến mọi điều kiện đầu ra ”thấp” (0) thay vào đó. Vì có ít trường hợp đầu ra ”thấp” hơn nhiều trong cột cuối cùng của bảng chân trị, biểu thức tích các tổng (Product-Of-Sums) thu được sẽ chứa ít số hạng hơn. Như tên gọi gợi ý, biểu thức tích các tổng (Product-Of-Sums) là một tập các số hạng được cộng (*tổng*), rồi được nhân (*tích*) với nhau. Một ví dụ về biểu thức POS sẽ là (A + B)(C + D), tích của các tổng ”A + B” và ”C + D”.

Để bắt đầu, ta xác định những hàng nào trong cột cuối cùng của bảng chân trị có đầu ra ”thấp” (0), và viết một số hạng tổng Boole có giá trị bằng 0 với các điều kiện đầu vào của hàng đó. Chẳng hạn, ở hàng đầu tiên của bảng chân trị, nơi A=0, B=0 và C=0, số hạng tổng sẽ là (A + B + C), vì số hạng đó sẽ có giá trị 0 khi và chỉ khi A=0, B=0 và C=0:

![](images/p221_1.png)

Chỉ có một hàng khác trong cột cuối cùng của bảng chân trị có đầu ra ”thấp” (0), nên tất cả những gì ta cần là thêm một số hạng tổng nữa để hoàn chỉnh biểu thức tích các tổng (Product-Of-Sums). Số hạng tổng cuối cùng này biểu diễn đầu ra 0 cho điều kiện đầu vào A=1, B=1 và C=1. Vì vậy, số hạng phải được viết là (A’ + B’+ C’), vì chỉ tổng của các biến đầu vào đã *lấy bù* mới bằng 0 với riêng điều kiện đó:

![](images/p222_1.png)

Tất nhiên, biểu thức tích các tổng (Product-Of-Sums) hoàn chỉnh là tổ hợp nhân của hai số hạng tổng này:

![](images/p222_2.png)

Trong khi một biểu thức tổng các tích (Sum-Of-Products) có thể được triển khai dưới dạng một tập cổng AND với đầu ra nối vào một cổng OR duy nhất, một biểu thức tích các tổng (Product-Of-Sums) có thể được triển khai dưới dạng một tập cổng OR đưa vào một cổng AND duy nhất:

![](images/p223_1.png)

Tương ứng, trong khi một biểu thức tổng các tích (Sum-Of-Products) có thể được triển khai dưới dạng một tập song song các tiếp điểm relay mắc nối tiếp (series-connected), một biểu thức tích các tổng (Product-Of-Sums) có thể được triển khai dưới dạng một tập nối tiếp các tiếp điểm relay mắc song song (parallel-connected):

![](images/p224_1.png)

Hai mạch trước chỉ biểu diễn các phiên bản khác nhau của mạch logic ”bất đồng cảm biến”, không phải (các) mạch phát hiện ”có lửa tốt”. Toàn bộ hệ thống logic sẽ là sự kết hợp của cả hai mạch ”có lửa tốt” và ”bất đồng cảm biến”, được vẽ trên cùng một sơ đồ.

Được triển khai trong một Programmable Logic Controller (PLC), toàn bộ hệ thống logic có thể trông giống như thế này:

![](images/p225_1.png)

Như bạn thấy, cả hai dạng Boole chuẩn tổng các tích (Sum-Of-Products) và tích các tổng (Products-Of-Sums) đều là những công cụ mạnh mẽ khi áp dụng cho bảng chân trị. Chúng cho phép ta suy ra một biểu thức Boole – và cuối cùng là một mạch logic thực tế – chỉ từ một bảng chân trị, vốn là một bản đặc tả bằng văn bản về những gì ta muốn mạch logic làm. Có thể đi từ một bản đặc tả bằng văn bản tới một mạch thực tế bằng các quy trình đơn giản, tất định có nghĩa là có thể tự động hoá quá trình thiết kế một mạch digital. Nói cách khác, một máy tính có thể được lập trình để thiết kế một mạch logic tuỳ biến từ đặc tả bảng chân trị! Các bước đi từ bảng chân trị tới mạch cuối cùng rõ ràng và trực tiếp đến mức cần rất ít, nếu có, sự sáng tạo hay tư duy độc đáo nào để thực hiện chúng.

- **ÔN TẬP:**
- Biểu thức Boole *tổng các tích* (*Sum-Of-Products*), hay *SOP*, có thể được tạo ra từ bảng chân trị khá dễ dàng, bằng cách xác định những hàng nào của bảng có đầu ra là 1, viết một số hạng tích cho mỗi hàng, và cuối cùng cộng tất cả các số hạng tích lại. Việc này tạo ra một biểu thức Boole biểu diễn toàn bộ bảng chân trị.
- Biểu thức tổng các tích (Sum-Of-Products) rất thích hợp để triển khai dưới dạng một tập cổng AND (tích) đưa vào một cổng OR duy nhất (tổng).
- Biểu thức Boole *tích các tổng* (*Product-Of-Sums*), hay *POS*, cũng có thể được tạo ra từ bảng chân trị khá dễ dàng, bằng cách xác định những hàng nào của bảng có đầu ra là 0, viết một số hạng tổng cho mỗi hàng, và cuối cùng nhân tất cả các số hạng tổng lại. Việc này tạo ra một biểu thức Boole biểu diễn toàn bộ bảng chân trị.
- Biểu thức tích các tổng (Product-Of-Sums) rất thích hợp để triển khai dưới dạng một tập cổng OR (tổng) đưa vào một cổng AND duy nhất (tích).
