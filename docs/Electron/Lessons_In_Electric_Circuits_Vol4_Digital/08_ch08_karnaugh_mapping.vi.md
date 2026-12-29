# Chương 8: BÌA KARNAUGH (KARNAUGH MAPPING)

**Tác giả gốc: Dennis Crunkilton**

![](images/p228_1.png)

## 8.1 Giới thiệu

Tại sao phải học về bìa *Karnaugh* (*Karnaugh* maps)? Bìa Karnaugh (Karnaugh map), cũng như đại số Boole, là một công cụ rút gọn áp dụng được cho logic digital. Hãy xem ví dụ ”Lò đốt chất thải độc hại” trong chương đại số Boole để thấy một ví dụ về rút gọn Boole cho logic digital. Trong hầu hết các trường hợp, bìa Karnaugh sẽ rút gọn logic nhanh hơn và dễ hơn.

Rút gọn Boole thực ra nhanh hơn bìa Karnaugh đối với nhiệm vụ gồm hai biến Boole trở xuống. Nó vẫn khá dùng được với ba biến, nhưng chậm hơn một chút. Với bốn biến đầu vào, đại số Boole trở nên tẻ nhạt. Bìa Karnaugh vừa nhanh hơn vừa dễ hơn. Bìa Karnaugh hoạt động tốt với tối đa sáu biến đầu vào, dùng được với tối đa tám biến. Với hơn sáu đến tám biến, nên rút gọn bằng *CAD* (computer automated design, thiết kế tự động bằng máy tính).

![](images/p229_1.png)

Về lý thuyết, phương pháp nào trong ba phương pháp cũng dùng được. Tuy nhiên, về mặt thực tế, các hướng dẫn trên hoạt động tốt. Thông thường ta sẽ không dùng đến tự động hoá bằng máy tính để rút gọn một khối logic ba đầu vào. Ta có thể giải bài toán bằng bút chì và giấy nhanh hơn. Tuy nhiên, nếu ta có bảy bài toán như vậy cần giải, chẳng hạn cho một *bộ giải mã* *BCD* (Binary Coded Decimal, thập phân mã hoá nhị phân) *sang bảy đoạn* (*seven segment decoder*), ta có thể muốn tự động hoá quá trình. Bộ giải mã BCD sang bảy đoạn tạo ra các tín hiệu logic để điều khiển một màn hiển thị LED (light emitting diode) bảy đoạn.

Các ví dụ về ngôn ngữ thiết kế tự động bằng máy tính để rút gọn logic là PALASM, ABEL, CUPL, Verilog và VHDL. Các chương trình này nhận một tệp đầu vào viết bằng *ngôn ngữ mô tả phần cứng* (*hardware descriptor language*) dựa trên các phương trình Boole và tạo ra một tệp đầu ra mô tả một lời giải Boole đã *rút gọn* (*reduced*), hay đơn giản hoá. Ta sẽ không cần những công cụ như vậy trong chương này. Hãy chuyển sang biểu đồ Venn như phần giới thiệu về bìa Karnaugh.

## 8.2 Biểu đồ Venn và tập hợp

Các nhà toán học dùng *biểu đồ Venn* (*Venn diagrams*) để thể hiện quan hệ logic giữa các *tập hợp* (*sets*), tức các nhóm đối tượng, với nhau. Có lẽ bạn đã thấy biểu đồ Venn trong môn đại số hay các môn toán khác. Nếu đã thấy, có thể bạn còn nhớ các vòng tròn chồng lên nhau cùng với *hợp* (*union*) và *giao* (*intersection*) của các tập hợp. Ta sẽ ôn lại các vòng tròn chồng nhau của biểu đồ Venn. Ta sẽ dùng các thuật ngữ OR và AND thay cho hợp và giao vì đó là thuật ngữ được dùng trong điện tử digital.

Biểu đồ Venn bắc cầu từ đại số Boole ở chương trước sang bìa Karnaugh. Ta sẽ liên hệ những gì bạn đã biết về đại số Boole với biểu đồ Venn, rồi chuyển sang bìa Karnaugh.

*Tập hợp* là một tập các đối tượng lấy ra từ một tập vũ trụ như trình bày dưới đây. Các *phần tử* (*members*) của tập hợp là các đối tượng nằm trong tập hợp. Các phần tử của tập hợp thường có điểm chung nào đó; tuy nhiên, đây không phải là yêu cầu bắt buộc. Ví dụ, trong tập vũ trụ các số thực, tập hợp tất cả các số nguyên dương {1,2,3...} là một tập hợp. Tập hợp {3,4,5} là một ví dụ về một tập hợp nhỏ hơn, hay *tập con* (*subset*) của tập hợp tất cả các số nguyên dương. Một ví dụ khác là tập hợp tất cả nam giới trong tập vũ trụ sinh viên đại học. Bạn có nghĩ ra thêm vài ví dụ khác về tập hợp không?

![](images/p230_1.png)

Ở trên bên trái, ta có một biểu đồ Venn cho thấy tập hợp A trong vòng tròn bên trong tập vũ trụ U, là vùng hình chữ nhật. Nếu mọi thứ bên trong vòng tròn là A, thì bất cứ thứ gì bên ngoài vòng tròn là không phải A. Do đó, ở trên chính giữa, ta đánh nhãn vùng hình chữ nhật bên ngoài vòng tròn A là A-not (A phủ định) thay vì U. Ta thể hiện B và B-not theo cách tương tự.

Điều gì xảy ra nếu cả A lẫn B đều nằm trong cùng một tập vũ trụ? Ta trình bày bốn khả năng.

![](images/p230_2.png)

Hãy xem kỹ hơn từng khả năng trong bốn khả năng như trình bày ở trên.

![](images/p230_3.png)

Ví dụ đầu tiên cho thấy tập hợp A và tập hợp B không có gì chung theo biểu đồ Venn. Không có sự chồng nhau giữa các vùng tròn gạch chéo A và B. Ví dụ, giả sử tập hợp A và B chứa các phần tử sau:

tập hợp A = {1,2,3,4} tập hợp B = {5,6,7,8}

Không phần tử nào của tập hợp A nằm trong tập hợp B, cũng không phần tử nào của B nằm trong A. Do đó, các vòng tròn không chồng nhau.

![](images/p231_1.png)

Trong ví dụ thứ hai trong biểu đồ Venn trên, Tập hợp A nằm hoàn toàn bên trong tập hợp B. Làm sao giải thích tình huống này? Giả sử tập hợp A và B chứa các phần tử sau:

tập hợp A = {1,2}<br>tập hợp B = {1,2,3,4,5,6,7,8}

Mọi phần tử của tập hợp A cũng là phần tử của tập hợp B. Vì vậy, tập hợp A là tập con của Tập hợp B. Vì mọi phần tử của tập hợp A đều là phần tử của tập hợp B, tập hợp A được vẽ hoàn toàn bên trong đường biên của tập hợp B.

Có một trường hợp thứ năm, không được trình bày, cùng với bốn ví dụ này. Gợi ý: nó tương tự ví dụ cuối cùng (thứ tư). Hãy vẽ một biểu đồ Venn cho trường hợp thứ năm này.

![](images/p231_2.png)

Ví dụ thứ ba ở trên cho thấy sự chồng nhau hoàn hảo giữa tập hợp A và tập hợp B. Có vẻ như cả hai tập hợp chứa các phần tử giống hệt nhau. Giả sử tập hợp A và B chứa:

tập hợp A = {1,2,3,4} tập hợp B = {1,2,3,4}

Vì vậy,

Tập hợp A = Tập hợp B

Tập hợp A và B bằng nhau hoàn toàn vì cả hai có các phần tử giống hệt nhau. Các vùng A và B trong biểu đồ Venn tương ứng ở trên chồng nhau hoàn toàn. Nếu có nghi ngờ gì về những gì các khuôn mẫu trên biểu diễn, hãy xem bất kỳ hình nào ở trên hoặc dưới để chắc chắn các vùng tròn trông như thế nào trước khi chúng chồng lên nhau.

![](images/p232_1.png)

Ví dụ thứ tư ở trên cho thấy có điểm chung giữa tập hợp A và tập hợp B ở vùng chồng nhau. Ví dụ, ta chọn tuỳ ý các tập hợp sau để minh hoạ quan điểm:

tập hợp A = {1,2,3,4} tập hợp B = {3,4,5,6}

Tập hợp A và Tập hợp B đều có chung các phần tử 3 và 4. Các phần tử này là lý do cho sự chồng nhau ở vùng giữa chung cho A và B. Ta cần xem kỹ hơn tình huống này.

## 8.3 Quan hệ Boole trên biểu đồ Venn

Ví dụ thứ tư có **A** chồng một phần lên **B**. Tuy nhiên, trước hết ta sẽ xem toàn bộ vùng gạch chéo bên dưới, sau đó mới chỉ xem vùng chồng nhau. Hãy gán một số biểu thức Boole cho các vùng ở trên như trình bày dưới đây. Ở dưới bên trái có một vùng gạch ngang màu đỏ cho **A**. Có một vùng gạch dọc màu xanh dương cho **B**.

![](images/p232_2.png)

Nếu ta xem toàn bộ diện tích của cả hai, bất kể kiểu gạch, tức tổng của mọi vùng gạch chéo, ta được hình minh hoạ ở trên bên phải, tương ứng với hàm **OR** bao hàm của A, B. Biểu thức Boole là **A+B**. Điều này được thể hiện bằng vùng gạch chéo 45<sup>o</sup>. Bất cứ thứ gì bên ngoài vùng gạch chéo tương ứng với **(A+B)-not** như trình bày ở trên. Hãy chuyển sang phần tiếp theo của ví dụ thứ tư.

Cách khác để xem một biểu đồ Venn có các vòng tròn chồng nhau là chỉ xem phần chung cho cả **A** và **B**, vùng gạch chéo kép ở dưới bên trái. Biểu thức Boole cho vùng chung này, tương ứng với hàm **AND**, là **AB** như trình bày ở dưới bên phải. Lưu ý rằng mọi thứ bên ngoài vùng gạch chéo kép **AB** là **AB-not**.

![](images/p233_1.png)

Lưu ý rằng một số phần tử của **A**, ở trên, là phần tử của **(AB)’**. Một số phần tử của **B** là phần tử của **(AB)’**. Nhưng không phần tử nào của **(AB)’** nằm trong vùng gạch chéo kép **AB**.

![](images/p233_2.png)

Ta đã lặp lại ví dụ thứ hai ở trên bên trái. Ví dụ thứ năm của bạn, mà bạn đã phác hoạ trước đó, được đưa ra ở trên bên phải để so sánh. Sau này ta sẽ thấy thỉnh thoảng có một phần tử, hay một nhóm phần tử, nằm hoàn toàn bên trong một nhóm khác trong bìa Karnaugh.

Tiếp theo, ta trình bày việc xây dựng một biểu thức Boole có chứa một biến đã lấy bù ở dưới đây.

![](images/p233_3.png)

**Ví dụ:** (ở trên)

Hãy vẽ biểu đồ Venn cho **A’B** (A-not AND B).

**Lời giải:**

Bắt đầu ở trên cùng bên trái, ta có **A’** (A-not) tô gạch ngang màu đỏ, rồi ở trên cùng bên phải là **B**. Tiếp theo, ở dưới bên trái, ta tạo hàm AND **A’B** bằng cách chồng hai vùng trước lên nhau. Hầu hết mọi người sẽ dùng hình này làm đáp án cho ví dụ đã nêu. Tuy nhiên, để rõ ràng, chỉ vùng gạch chéo kép **A’B** được trình bày ở ngoài cùng bên phải. Biểu thức **A’B** là vùng mà cả **A’** và **B** chồng lên nhau. Vùng trống bên ngoài **A’B** là **(A’B)’**, không thuộc ví dụ đã nêu.

Hãy thử một việc tương tự với hàm **OR** Boole.

**Ví dụ:**

Tìm **B’+A**

![](images/p234_1.png)

**Lời giải:**

Ở trên bên phải, ta bắt đầu với **B**, được lấy bù thành **B’**. Cuối cùng, ta chồng **A** lên trên **B’**. Vì ta quan tâm đến việc tạo hàm **OR**, ta sẽ tìm mọi vùng gạch chéo bất kể kiểu gạch. Do đó, **A+B’** là toàn bộ vùng gạch chéo ở trên bên phải. Để rõ ràng, nó được trình bày dưới dạng một vùng gạch đơn ở dưới bên trái.

![](images/p234_2.png)

**Ví dụ:**

Tìm **(A+B’)’**

**Lời giải:**

Vùng gạch chéo 45<sup>o</sup> màu xanh lá **A+B’** là kết quả của ví dụ trước. Chuyển sang **(A+B’)’**, ví dụ hiện tại, ở trên bên trái, hãy tìm phần bù của **A+B’**, là vùng trống màu trắng ở trên bên trái tương ứng với **(A+B’)’**. Lưu ý rằng ta đã lặp lại, ở bên phải, kết quả gạch chéo kép **AB’** từ một ví dụ trước để so sánh với kết quả của ta. Các vùng tương ứng với **(A+B’)’** và **AB’** lần lượt ở trên bên trái và bên phải là giống hệt nhau. Điều này có thể được chứng minh bằng định lý DeMorgan và phép phủ định kép.

Điều này dẫn đến một điểm cần nói. Biểu đồ Venn thực ra không chứng minh được gì. Cần đại số Boole để chứng minh chặt chẽ. Tuy nhiên, biểu đồ Venn có thể được dùng để kiểm chứng và trực quan hoá. Ta đã kiểm chứng và trực quan hoá định lý DeMorgan bằng một biểu đồ Venn.

**Ví dụ:**

Biểu thức Boole **A’+B’** trông như thế nào trên biểu đồ Venn?

![](images/p235_1.png)

**Lời giải:** hình ở trên

Bắt đầu với **A’** gạch ngang màu đỏ và **B’** gạch dọc màu xanh dương ở trên. Chồng các biểu đồ lên nhau như trình bày. Ta vẫn có thể thấy nét gạch ngang màu đỏ của **A’** chồng lên nét gạch kia. Nó cũng lấp đầy phần trước đây thuộc vòng tròn **B** (B-true, B đúng), nhưng chỉ phần của vòng tròn trống **B** không chung với vòng tròn trống **A**. Nếu ta chỉ xem nét gạch dọc màu xanh dương của **B’**, nó lấp đầy phần của vòng tròn trống **A** không chung với **B**. Bất kỳ vùng nào có nét gạch, bất kể loại gì, đều tương ứng với **A’+B’**. Tức là mọi thứ trừ khoảng trống màu trắng ở chính giữa.

**Ví dụ:**

Biểu thức Boole **(A’+B’)’** trông như thế nào trên biểu đồ Venn?

**Lời giải:** hình ở trên, dưới bên trái

Nhìn vào khoảng trống màu trắng ở chính giữa, nó là mọi thứ **KHÔNG** thuộc lời giải trước đó của **A’+B’**, tức là **(A’+B’)’**.

**Ví dụ:**

Hãy chứng tỏ rằng **(A’+B’)’ = AB**

**Lời giải:** hình dưới đây, dưới bên trái

![](images/p236_1.png)

Trước đó ta đã chỉ ra trên biểu đồ ở trên bên phải rằng vùng trống màu trắng là **(A’+B’)’**. Trong một ví dụ trước, ta đã chỉ ra một vùng gạch chéo kép tại giao (chồng nhau) của **AB**. Đây là hình bên trái và hình ở giữa được lặp lại ở đây. So sánh hai biểu đồ Venn, ta thấy vùng trống này, **(A’+B’)’**, giống vùng gạch chéo kép **AB** (A AND B). Ta cũng có thể chứng minh **(A’+B’)’=AB** bằng định lý DeMorgan và phép phủ định kép như trình bày ở trên.

![](images/p236_2.png)

Ở trên ta trình bày một biểu đồ Venn ba biến với các vùng **A** (gạch ngang màu đỏ), **B** (gạch dọc màu xanh dương) và **C** (gạch 45<sup>o</sup> màu xanh lá). Ở ngay chính giữa, hãy để ý rằng cả ba vùng chồng lên nhau, biểu diễn biểu thức Boole **ABC**. Cũng có một vùng lớn hơn hình cánh hoa nơi **A** và **B** chồng nhau, tương ứng với biểu thức Boole **AB**. Theo cách tương tự, **A** và **C** chồng nhau tạo ra biểu thức Boole **AC**. Và **B** và **C** chồng nhau tạo ra biểu thức Boole **BC**.

Nhìn vào kích thước các vùng được mô tả bởi các biểu thức AND ở trên, ta thấy kích thước vùng thay đổi theo số biến trong biểu thức AND tương ứng.

- **A**, một biến (1-variable), là một vùng tròn lớn.
- **AB**, hai biến (2-variable), là một vùng hình cánh hoa nhỏ hơn.
- **ABC**, ba biến (3-variable), là vùng nhỏ nhất.
- Số hạng AND càng nhiều biến thì vùng càng nhỏ.

## 8.4 Làm cho biểu đồ Venn trông giống bìa Karnaugh

Bắt đầu với vòng tròn **A** trong một **tập vũ trụ A’** hình chữ nhật ở hình (a) dưới đây, ta biến đổi dần một biểu đồ Venn thành gần như một bìa Karnaugh.

![](images/p237_1.png)

Ta mở rộng vòng tròn **A** ở (b) và (c), làm nó khớp với **tập vũ trụ A’** hình chữ nhật ở (d), và đổi **A** thành hình chữ nhật ở (e). Bất cứ thứ gì còn lại bên ngoài **A** là **A’**. Ta gán một hình chữ nhật cho **A’** ở (f). Ngoài ra, ta không dùng tô bóng trong bìa Karnaugh. Những gì ta có đến giờ giống một bìa Karnaugh một biến (1-variable), nhưng ít hữu dụng. Ta cần nhiều biến.

![](images/p237_2.png)

Hình (a) ở trên giống biểu đồ Venn trước đó thể hiện **A** và **A’** ở trên, chỉ khác là các nhãn **A** và **A’** nằm phía trên biểu đồ thay vì bên trong các vùng tương ứng. Hãy tưởng tượng rằng ta đã trải qua một quá trình tương tự các hình (a-f) để có một ”biểu đồ Venn vuông” cho **B** và **B’** như trình bày ở hình giữa (b). Bây giờ ta sẽ chồng các biểu đồ ở Hình (a) và (b) lên nhau để được kết quả ở (c), giống như ta đã làm với biểu đồ Venn. Lý do ta làm vậy là để có thể quan sát những gì có thể chung cho hai vùng chồng nhau−− chẳng hạn nơi **A** chồng lên **B**. Ô dưới bên phải trong hình (c) tương ứng với **AB**, nơi **A** chồng lên **B**.

![](images/p238_1.png)

Ta không mất thời gian vẽ một bìa Karnaugh như (c) ở trên, mà thay vào đó phác hoạ một phiên bản đơn giản hoá như ở trên bên trái. Cột hai ô dưới **A’** được hiểu là gắn với **A’**, và tiêu đề **A** gắn với cột ô bên dưới nó. Hàng có tiêu đề **B’** gắn với các ô bên phải nó. Theo cách tương tự, **B** gắn với các ô bên phải nó. Cho đơn giản, ta không phân định rõ các vùng khác nhau như với biểu đồ Venn.

Bìa Karnaugh ở trên bên phải là một dạng thay thế được dùng trong hầu hết các sách. Tên của các biến được liệt kê cạnh đường chéo. **A** phía trên đường chéo cho biết biến **A** (và **A’**) được gán cho các cột. **0** thay cho **A’**, và **1** thay cho **A**. **B** phía dưới đường chéo gắn với các hàng: **0** cho **B’**, và **1** cho **B**

**Ví dụ:**

Đánh dấu ô tương ứng với biểu thức Boole **AB** trong bìa Karnaugh ở trên bằng một số **1**

![](images/p238_2.png)

**Lời giải:**

Tô bóng hoặc khoanh tròn vùng tương ứng với **A**. Sau đó, tô bóng hoặc bao quanh vùng tương ứng với **B**. Phần chồng nhau của hai vùng là **AB**. Đặt một số **1** vào ô này. Ta không nhất thiết phải bao quanh các vùng **A** và **B** như ở trên bên trái.

![](images/p239_1.png)

Ở trên ta xây dựng một bìa Karnaugh ba biến (3-variable), bắt đầu với các vùng giống biểu đồ Venn. Tập vũ trụ (bên trong hình chữ nhật màu đen) được chia thành hai vùng hình chữ nhật hẹp cho **A’** và **A**. Các biến **B’** và **B** chia tập vũ trụ thành hai vùng hình vuông. **C** chiếm một vùng hình vuông ở giữa hình chữ nhật, với **C’** được chia thành hai hình chữ nhật dọc ở hai bên hình vuông **C**.

Trong hình cuối cùng, ta chồng cả ba biến lên nhau, cố gắng đánh nhãn rõ ràng các vùng khác nhau. Các vùng kém rõ ràng hơn khi không in màu, rõ hơn khi so sánh với ba hình kia. *K-Map* (bìa Karnaugh) ba biến (3-variable) này có 2<sup>3</sup> = 8 *ô* (*cells*), là các ô vuông nhỏ bên trong bìa. Mỗi ô riêng lẻ được xác định duy nhất bởi ba Biến Boole (**A, B, C**). Ví dụ, **ABC’** chọn duy nhất ô dưới cùng bên phải (*), **A’B’C’** chọn ô trên cùng bên trái (x).

![](images/p239_2.png)

Thông thường ta không đánh nhãn bìa Karnaugh như trình bày ở trên bên trái. Mặc dù hình này cho thấy rõ phạm vi bao phủ của từng biến Boole đơn lẻ trên một vùng bốn ô (4-cell) của bìa. Bìa Karnaugh được đánh nhãn như hình minh hoạ bên phải. Mỗi ô vẫn được xác định duy nhất bởi một *số hạng tích* (*product term*) ba biến (3-variable), một biểu thức **AND** Boole. Lấy ví dụ **ABC’**: theo hàng **A** sang phải và theo cột **BC’** xuống dưới, cả hai giao nhau tại ô dưới cùng bên phải **ABC’**. Xem (*) ở hình trên.

![](images/p240_1.png)

Hai dạng khác nhau của bìa Karnaugh ba biến (3-variable) ở trên là tương đương, và đây là dạng cuối cùng của nó. Phiên bản bên phải dễ dùng hơn một chút, vì ta không phải viết quá nhiều tiêu đề chữ cái Boole và vạch lấy bù, chỉ cần các số **1** và **0**. Hãy dùng dạng bìa bên phải và để ý dạng bên trái trong một số sách. Các tiêu đề cột bên trái **B’C’, B’C, BC, BC’** tương đương với **00, 01, 11, 10** ở bên phải. Các tiêu đề hàng **A, A’** tương đương với **0, 1** ở bìa bên phải.

## 8.5 Bìa Karnaugh, bảng chân trị và biểu thức Boole

Maurice Karnaugh, một kỹ sư viễn thông, đã xây dựng bìa Karnaugh tại Bell Labs năm 1953 khi đang thiết kế các mạch chuyển mạch điện thoại dựa trên logic digital.

Bây giờ khi đã xây dựng bìa Karnaugh với sự hỗ trợ của biểu đồ Venn, hãy đưa nó vào sử dụng. Bìa Karnaugh *rút gọn* các hàm logic nhanh hơn và dễ hơn so với đại số Boole. Rút gọn ở đây có nghĩa là đơn giản hoá, giảm số cổng và số đầu vào. Ta muốn đơn giản hoá logic về dạng *chi phí thấp nhất* (*lowest cost*) để tiết kiệm chi phí nhờ loại bỏ linh kiện. Ta định nghĩa chi phí thấp nhất là có số cổng ít nhất với số đầu vào trên mỗi cổng ít nhất.

Khi được lựa chọn, hầu hết sinh viên rút gọn logic bằng bìa Karnaugh thay vì đại số Boole một khi họ đã học công cụ này.

![](images/p241_1.png)

Ở trên ta trình bày năm mục riêng lẻ, chỉ là những cách khác nhau để biểu diễn cùng một thứ: một hàm logic digital hai đầu vào (2-input) tuỳ ý. Đầu tiên là ladder logic relay, rồi cổng logic, bảng chân trị, bìa Karnaugh và một phương trình Boole. Điểm mấu chốt là tất cả những thứ này đều tương đương. Hai đầu vào **A** và **B** có thể nhận giá trị **0** hoặc **1**, cao hoặc thấp, hở hoặc đóng, Đúng hoặc Sai, tuỳ trường hợp. Có 2<sup>2</sup>= 4 tổ hợp đầu vào tạo ra một đầu ra. Điều này áp dụng cho cả năm ví dụ.

Bốn đầu ra này có thể được quan sát trên một bóng đèn trong ladder logic relay, trên một que đo logic trong sơ đồ cổng. Các đầu ra này có thể được ghi lại trong bảng chân trị, hoặc trong bìa Karnaugh. Hãy coi bìa Karnaugh là một bảng chân trị đã được sắp xếp lại. Đầu ra của phương trình Boole có thể được tính bằng các định luật của đại số Boole và chuyển sang bảng chân trị hoặc bìa Karnaugh. Ta nên dùng mô tả logic nào trong năm mô tả tương đương này? Mô tả hữu ích nhất cho nhiệm vụ cần thực hiện.

![](images/p242_1.png)

Các đầu ra của bảng chân trị tương ứng một-một (one-to-one) với các mục trong bìa Karnaugh. Bắt đầu từ đầu bảng chân trị, đầu vào A=0, B=0 tạo ra đầu ra α. Lưu ý rằng cùng đầu ra α này được tìm thấy trong bìa Karnaugh tại địa chỉ ô A=0, B=0, góc trên bên trái của K-map, nơi hàng A=0 và cột B=0 giao nhau. Các đầu ra khác của bảng chân trị β, χ, δ từ các đầu vào AB=01, 10, 11 được tìm thấy ở các vị trí K-map tương ứng.

Dưới đây, ta trình bày các vùng hai ô (2-cell) kề nhau trong K-map hai biến (2-variable) với sự hỗ trợ của các vùng Boole hình chữ nhật giống biểu đồ Venn trước đây.

![](images/p242_2.png)

Các ô α và χ kề nhau trong K-map, như các hình ellipse trong K-map ngoài cùng bên trái dưới đây. Xem lại bảng chân trị trước, thì không phải như vậy. Có một mục khác của bảng chân trị (β ) nằm giữa chúng. Điều này đưa ta đến toàn bộ mục đích của việc sắp xếp K-map thành một mảng vuông: các ô có bất kỳ biến Boole nào chung cần nằm gần nhau để tạo ra một khuôn mẫu đập ngay vào mắt ta. Các ô α và χ có chung biến Boole **B’**. Ta biết điều này vì **B=0** (giống **B’**) cho cột chứa các ô α và χ. Hãy so sánh điều này với biểu đồ Venn vuông phía trên K-map.

Một lập luận tương tự cho thấy β và δ có chung biến Boole **B** (B=1). Sau đó, α và β có chung biến Boole **A’** (A=0). Cuối cùng, χ và δ có chung biến Boole **A** (A=1). Hãy so sánh hai bìa cuối cùng với biểu đồ Venn vuông ở giữa.

Tóm lại, ta đang tìm điểm chung của các biến Boole giữa các ô. Bìa Karnaugh được tổ chức sao cho ta có thể thấy điểm chung đó. Hãy thử vài ví dụ.

![](images/p243_1.png)

**Ví dụ:**

Hãy chuyển nội dung của bảng chân trị sang bìa Karnaugh ở trên.

![](images/p243_2.png)

**Lời giải:**

Bảng chân trị chứa hai số **1**. K-map phải có cả hai số đó. Tìm số **1** đầu tiên ở hàng thứ 2 của bảng chân trị ở trên.

- ghi lại địa chỉ AB trong bảng chân trị
- tìm ô trong K-map có cùng địa chỉ
- đặt một số **1** vào ô đó

Lặp lại quy trình cho số **1** ở dòng cuối cùng của bảng chân trị.

**Ví dụ:**

Với bìa Karnaugh trong bài toán trên, hãy viết biểu thức Boole. Lời giải ở dưới đây.

![](images/p244_1.png)

**Lời giải:**

Tìm các ô kề nhau, tức là ở phía trên hoặc ở bên cạnh một ô. Các ô chéo nhau không kề nhau. Các ô kề nhau sẽ có một hoặc nhiều biến Boole chung.

- Nhóm (khoanh tròn) hai số **1** trong cột
- Tìm (các) biến ở phía trên và/hoặc bên cạnh giống nhau cho nhóm, Viết biến này làm kết quả Boole. Trong trường hợp của ta, đó là **B**.
- Bỏ qua (các) biến không giống nhau cho một nhóm ô. Trong trường hợp của ta, A thay đổi, vừa là 1 vừa là 0, bỏ qua biến Boole A.
- Bỏ qua mọi biến không gắn với các ô chứa số 1. **B’** không có số một nào bên dưới. Bỏ qua B’
- Kết quả **Out = B**

Điều này có thể dễ thấy hơn khi so sánh với các biểu đồ Venn bên phải, cụ thể là cột **B**.

**Ví dụ:**

Hãy viết biểu thức Boole cho bìa Karnaugh dưới đây.

![](images/p244_2.png)

**Lời giải:** (ở trên)

- Nhóm (khoanh tròn) hai số **1** trong hàng
- Tìm (các) biến giống nhau cho nhóm, **Out = A’**

**Ví dụ:**

Với bảng chân trị dưới đây, hãy chuyển các đầu ra sang bìa Karnaugh, rồi viết biểu thức Boole cho kết quả.

![](images/p245_1.png)

**Lời giải:**

Chuyển các số **1** từ các vị trí trong bảng chân trị sang các vị trí tương ứng trong K-map.

- Nhóm (khoanh tròn) hai số 1 trong cột dưới **B=1**
- Nhóm (khoanh tròn) hai số 1 trong hàng bên phải **A=1**
- Viết số hạng tích cho nhóm thứ nhất = **B**
- Viết số hạng tích cho nhóm thứ hai = **A**
- Viết tổng các tích (Sum-Of-Products) của hai số hạng trên **Output = A+B**

Lời giải của K-map ở giữa là lời giải đơn giản nhất hay chi phí thấp nhất. Một lời giải kém mong muốn hơn ở ngoài cùng bên phải. Sau khi nhóm hai số **1**, ta mắc sai lầm khi tạo một nhóm một ô (1-cell). Lý do điều này không đáng mong muốn là:

- Ô đơn lẻ có số hạng tích là **AB’**
- Lời giải tương ứng là **Output = AB’ + B**
- Đây không phải lời giải đơn giản nhất

Cách để gom số **1** đơn lẻ này là tạo một nhóm hai ô với số **1** bên phải nó như trình bày ở dòng dưới của K-map ở giữa, dù số **1** này đã được đưa vào nhóm cột (**B**). Ta được phép dùng lại (re-use) các ô để tạo các nhóm lớn hơn. Thực tế, điều đó đáng mong muốn vì nó dẫn đến kết quả đơn giản hơn.

Cần chỉ ra rằng cả hai lời giải trên, Output hay Wrong Output, đều đúng về mặt logic. Cả hai mạch cho cùng đầu ra. Vấn đề chỉ là mạch thứ nhất là lời giải có chi phí thấp nhất.

**Ví dụ:**

Hãy điền bìa Karnaugh cho biểu thức Boole dưới đây, rồi viết biểu thức Boole cho kết quả.

![](images/p246_1.png)

**Lời giải:** (ở trên)

Biểu thức Boole có ba số hạng tích. Sẽ có một số **1** được điền cho mỗi số hạng tích. Tuy nhiên, nói chung, số số **1** cho mỗi số hạng tích thay đổi theo số biến trong số hạng tích so với kích thước của K-map. Số hạng tích là địa chỉ của ô nơi số **1** được điền vào. Số hạng tích đầu tiên, **A’B**, tương ứng với ô **01** trong bìa. Một số **1** được điền vào ô này. Hai số hạng tích (P-terms) còn lại được điền vào, tổng cộng là ba số **1**

Tiếp theo, tiến hành nhóm và rút ra kết quả đã rút gọn như trong bài toán bảng chân trị trước.

**Ví dụ:**

Hãy rút gọn sơ đồ logic dưới đây.

![](images/p246_2.png)

**Lời giải:** (Hình dưới đây)

- Viết biểu thức Boole cho sơ đồ logic ban đầu như trình bày dưới đây
- Chuyển các số hạng tích sang bìa Karnaugh
- Tạo các nhóm ô như trong các ví dụ trước
- Viết biểu thức Boole cho các nhóm như trong các ví dụ trước
- Vẽ sơ đồ logic đã rút gọn

![](images/p247_1.png)

**Ví dụ:**

Hãy rút gọn sơ đồ logic dưới đây.

![](images/p247_2.png)

**Lời giải:**

- Viết biểu thức Boole cho sơ đồ logic ban đầu trình bày ở trên
- Chuyển các số hạng tích sang bìa Karnaugh.
- Không thể tạo nhóm.
- Không thể rút gọn; để nguyên như vậy.

Không thể rút gọn logic cho sơ đồ trên. Điều này đôi khi xảy ra. Cả phương pháp bìa Karnaugh lẫn đại số Boole đều không thể rút gọn logic này thêm nữa. Ta trình bày một ký hiệu sơ đồ mạch Exclusive-OR ở trên; tuy nhiên, đây không phải là rút gọn logic. Nó chỉ làm cho sơ đồ mạch trông đẹp hơn. Vì không thể rút gọn logic Exclusive-OR và nó được dùng rộng rãi, nên các nhà sản xuất cung cấp nó như một mạch tích hợp cơ bản (7486).

## 8.6 Rút gọn logic bằng bìa Karnaugh

Các ví dụ rút gọn logic mà ta đã làm đến giờ cũng có thể được thực hiện bằng đại số Boole với tốc độ gần như vậy. Các bài toán rút gọn logic trong thế giới thực (Real world) đòi hỏi những bìa Karnaugh lớn hơn để ta có thể làm việc nghiêm túc. Ta sẽ làm một số ví dụ được dựng sẵn trong mục này, để dành hầu hết các ứng dụng thực tế (real world) cho chương Logic tổ hợp (Combinatorial Logic). Ví dụ được dựng sẵn ở đây là những ví dụ minh hoạ kỹ thuật. Cách tiếp cận này sẽ xây dựng các công cụ ta cần để chuyển sang các ứng dụng phức tạp hơn trong chương Logic tổ hợp.

Ta trình bày bìa Karnaugh đã xây dựng trước đây. Ta sẽ dùng dạng bên phải.

![](images/p248_1.png)

Hãy để ý dãy số ở phía trên bìa. Nó không theo thứ tự nhị phân, vốn sẽ là **00, 01, 10, 11**. Nó là **00, 01, 11 10**, tức thứ tự mã Gray. Thứ tự mã Gray chỉ thay đổi một bit nhị phân khi ta đi từ số này sang số kế tiếp trong dãy, không như nhị phân. Điều đó có nghĩa là các ô kề nhau sẽ chỉ khác nhau một bit, hay một biến Boole. Đây là điều ta cần để sắp xếp các đầu ra của một hàm logic sao cho có thể nhìn thấy điểm chung. Hơn nữa, các tiêu đề cột và hàng phải theo thứ tự mã Gray, nếu không bìa sẽ không hoạt động như một bìa Karnaugh. Các ô có chung biến Boole sẽ không còn kề nhau, cũng không thể hiện các khuôn mẫu trực quan. Các ô kề nhau chỉ khác nhau một bit vì dãy mã Gray chỉ thay đổi một bit.

Nếu tự phác hoạ bìa Karnaugh, ta cần tạo mã Gray cho bất kỳ kích thước bìa nào ta có thể dùng. Đây là cách ta tạo mã Gray với kích thước bất kỳ.

![](images/p249_1.png)

Lưu ý rằng dãy mã Gray, ở trên bên phải, chỉ thay đổi một bit khi ta đi xuống danh sách, hoặc từ dưới lên trên danh sách. Tính chất này của mã Gray thường hữu ích trong điện tử digital nói chung. Đặc biệt, nó áp dụng được cho bìa Karnaugh.

Hãy chuyển sang một số ví dụ rút gọn bằng bìa Karnaugh ba biến (3-variable). Ta trình bày cách đưa các số hạng tích của logic chưa rút gọn lên K-map. Ta minh hoạ cách xác định các nhóm ô kề nhau, dẫn đến việc rút gọn logic digital theo dạng tổng các tích (Sum-of-Products).

![](images/p249_2.png)

Ở trên, ta đặt các số 1 vào K-map cho mỗi số hạng tích, xác định một nhóm hai ô, rồi viết một *p-term* (số hạng tích (product term)) cho nhóm duy nhất đó làm kết quả đã rút gọn.

![](images/p250_1.png)

Đưa bốn số hạng tích ở trên lên bìa cho ra một nhóm bốn ô được phủ bởi biến Boole **A’**

![](images/p250_2.png)

Đưa bốn số hạng tích (p-terms) lên bìa cho ra một nhóm bốn ô, được phủ bởi một biến **C**.

![](images/p250_3.png)

Sau khi đưa sáu số hạng tích (p-terms) ở trên lên bìa, hãy xác định nhóm bốn ô phía trên, rồi gom hai ô phía dưới thành một nhóm bốn ô bằng cách dùng chung hai ô đó với hai ô nữa từ nhóm kia. Phủ hai ô này bằng một nhóm bốn ô cho kết quả đơn giản hơn. Vì có hai nhóm, sẽ có hai số hạng tích (p-terms) trong kết quả tổng các tích (Sum-of-Products) **A’+B**

![](images/p250_4.png)

Hai số hạng tích ở trên tạo thành một nhóm hai ô và rút gọn thành **BC**

![](images/p251_1.png)

Đưa bốn số hạng tích (p-terms) lên bìa cho ra một nhóm bốn ô duy nhất, là **B**

![](images/p251_2.png)

Đưa bốn số hạng tích (p-terms) ở trên lên bìa cho ra một nhóm bốn ô. Hãy hình dung nhóm bốn ô bằng cách cuộn hai đầu bìa lại thành một hình trụ, khi đó các ô sẽ kề nhau. Thông thường ta đánh dấu nhóm bốn ô như ở trên bên trái. Trong các biến A, B, C, có một biến chung: C’. C’ là 0 trên cả bốn ô. Kết quả cuối cùng là **C’**.

![](images/p251_3.png)

Sáu ô ở trên từ phương trình chưa rút gọn có thể được sắp thành hai nhóm bốn ô. Hai nhóm này sẽ cho ta hai số hạng tích (p-terms) trong kết quả đã rút gọn **A’ + C’**.

Dưới đây, ta xem lại Lò đốt chất thải độc hại từ chương đại số Boole. Xem chương đại số Boole để biết chi tiết về ví dụ này. Ta sẽ rút gọn logic bằng bìa Karnaugh.

![](images/p252_1.png)

Phương trình Boole cho đầu ra có bốn số hạng tích. Hãy đưa bốn số 1 tương ứng với các số hạng tích (p-terms) lên bìa. Tạo các nhóm ô, ta có ba nhóm hai ô. Sẽ có ba số hạng tích (p-terms) trong kết quả đã rút gọn, mỗi số hạng cho một nhóm. Xem ”Lò đốt chất thải độc hại”, chương đại số Boole, để có sơ đồ cổng của kết quả, được vẽ lại dưới đây.

![](images/p252_2.png)

Dưới đây ta lặp lại phần rút gọn bằng đại số Boole cho lò đốt chất thải độc hại để so sánh.

![](images/p253_1.png)

Dưới đây ta lặp lại lời giải bằng bìa Karnaugh cho lò đốt chất thải độc hại để so sánh với phần rút gọn bằng đại số Boole ở trên. Trường hợp này minh hoạ tại sao bìa Karnaugh được dùng rộng rãi để rút gọn logic.

![](images/p253_2.png)

Phương pháp bìa Karnaugh trông dễ hơn trang đại số Boole trước đó.

## 8.7 Bìa Karnaugh bốn biến (4-variable) lớn hơn

Biết cách tạo mã Gray sẽ cho phép ta xây dựng các bìa lớn hơn. Thực ra, tất cả những gì ta cần làm là nhìn vào dãy từ trái sang phải ở phía trên bìa ba biến (3-variable), rồi chép nó xuống phía bên trái của bìa bốn biến (4-variable). Xem dưới đây.

![](images/p254_1.png)

Các bìa Karnaugh bốn biến sau đây minh hoạ việc rút gọn những biểu thức Boole quá tẻ nhạt để làm bằng đại số Boole. Việc rút gọn có thể được thực hiện bằng đại số Boole. Tuy nhiên, bìa Karnaugh nhanh hơn và dễ hơn, đặc biệt nếu có nhiều phép rút gọn logic cần làm.

![](images/p254_2.png)

Biểu thức Boole ở trên có bảy số hạng tích. Chúng được đưa lên K-map ở trên từ trên xuống dưới và từ trái sang phải. Ví dụ, số hạng tích (P-term) đầu tiên **A’B’CD** là ô thứ 3 ở hàng đầu tiên, tương ứng với vị trí trên bìa **A=0, B=0, C=1, D=1**. Các số hạng tích khác được đặt theo cách tương tự. Khoanh các nhóm lớn nhất có thể, ở trên trình bày hai nhóm bốn ô. Nhóm nằm ngang vẽ nét đứt tương ứng với số hạng tích đã rút gọn **AB**. Nhóm thẳng đứng tương ứng với biến Boole CD. Vì có hai nhóm, sẽ có hai số hạng tích trong kết quả tổng các tích (Sum-Of-Products) **Out=AB+CD**.

Hãy gập các góc của bìa dưới đây như gập một chiếc khăn ăn để bốn ô trở nên kề nhau về mặt vật lý.

![](images/p255_1.png)

Bốn ô ở trên là một nhóm bốn ô vì tất cả đều có chung các biến Boole **B’** và **D’**. Nói cách khác, **B=0** cho bốn ô này, và **D=0** cho bốn ô này. Các biến khác **(A, B)** *(ghi chú: đúng là (A, C))* là **0** trong một số trường hợp, **1** trong các trường hợp khác đối với bốn ô ở góc. Do đó, các biến **(A, B)** *(ghi chú: đúng là (A, C))* này không liên quan đến nhóm bốn ô này. Nhóm duy nhất này cho ra từ bìa một số hạng tích cho kết quả đã rút gọn: **Out=B’C’** *(ghi chú: đúng là Out=B’D’)*

Với K-map dưới đây, hãy cuộn mép trên và mép dưới thành một hình trụ để tạo thành tám ô kề nhau.

![](images/p255_2.png)

Nhóm tám ô ở trên có một biến Boole chung: **B=0**. Vì vậy, nhóm tám ô duy nhất này được phủ bởi một số hạng tích (p-term): **B’**. Biểu thức Boole tám số hạng ban đầu rút gọn thành **Out=B’**

Biểu thức Boole dưới đây có chín số hạng tích (p-terms), ba trong số đó có ba biến Boole thay vì bốn. Điểm khác biệt là trong khi số hạng tích bốn biến Boole phủ một ô, thì mỗi số hạng tích (p-terms) ba biến Boole phủ một cặp ô.

![](images/p256_1.png)

Sáu số hạng tích bốn biến Boole được đưa lên bìa theo cách thông thường ở trên, mỗi số hạng là một ô đơn lẻ. Các số hạng ba biến Boole (mỗi số hạng ba biến) được đưa lên bìa dưới dạng các cặp ô, như trình bày ở trên. Lưu ý rằng ở bước này ta đang đưa các số hạng tích (p-terms) vào K-map, chưa rút chúng ra.

Để rút gọn, ta tạo hai nhóm tám ô. Các ô ở góc được dùng chung cho cả hai nhóm. Điều này không sao. Thực tế, điều này dẫn đến một lời giải tốt hơn so với việc tạo một nhóm tám ô và một nhóm bốn ô mà không dùng chung ô nào. Lời giải cuối cùng là **Out=B’+D’**

Dưới đây ta đưa biểu thức Boole chưa rút gọn lên bìa Karnaugh.

![](images/p256_2.png)

Ở trên, ba trong số các ô tạo thành các nhóm hai ô. Ô thứ tư không thể kết hợp với bất cứ ô nào, điều thường xảy ra trong các bài toán ”thế giới thực” (”real world”). Trong trường hợp này, số hạng tích (p-term) Boole **ABCD** không thay đổi trong quá trình rút gọn. Kết quả: **Out= B’C’D’+A’B’D’+ABCD**

Thường thì có nhiều hơn một lời giải chi phí tối thiểu cho một bài toán rút gọn. Trường hợp minh hoạ dưới đây là như vậy.

![](images/p257_1.png)

Cả hai kết quả ở trên đều có bốn số hạng tích, mỗi số hạng ba biến Boole. Cả hai đều là lời giải *chi phí tối thiểu* (*minimal cost*) hợp lệ như nhau. Sự khác biệt ở lời giải cuối cùng là do cách nhóm các ô như trình bày ở trên. Lời giải chi phí tối thiểu là một thiết kế logic hợp lệ có số cổng tối thiểu với số đầu vào tối thiểu.

Dưới đây ta đưa phương trình Boole chưa rút gọn lên bìa như thường lệ và tạo một nhóm bốn ô làm bước rút gọn đầu tiên. Có thể không rõ ràng cách gom các ô còn lại.

![](images/p257_2.png)

Gom thêm ba ô nữa trong một nhóm bốn ô, ở giữa phía trên. Vẫn còn lại hai ô. Cách chi phí tối thiểu để gom chúng là nhóm chúng với các ô lân cận thành các nhóm bốn ô như ở trên bên phải.

Xin lưu ý, đừng cố tạo các nhóm ba ô. Các nhóm phải là lũy thừa của 2, tức là 1, 2, 4, 8 ...

Dưới đây là một ví dụ khác về hai lời giải chi phí tối thiểu có thể có. Hãy bắt đầu bằng cách tạo một vài nhóm bốn ô sau khi đưa các ô lên bìa.

![](images/p258_1.png)

Hai lời giải phụ thuộc vào việc ô duy nhất còn lại được nhóm với nhóm bốn ô thứ nhất hay thứ hai thành một nhóm hai ô. Ô đó cho ra hoặc **ABC’** hoặc **ABD**, tuỳ bạn chọn. Dù cách nào, ô này cũng được phủ bởi một trong hai số hạng tích Boole. Kết quả cuối cùng được trình bày ở trên.

Dưới đây là một ví dụ về việc rút gọn bằng bìa Karnaugh ở bên trái hoặc đại số Boole ở bên phải. Hãy vẽ **C’** trên bìa là vùng gồm mọi ô được phủ bởi địa chỉ **C=0**, tức tám ô (8-cells) ở bên trái bìa. Sau đó, vẽ ô **ABCD** đơn lẻ. Ô đơn lẻ đó tạo thành một nhóm hai ô (2-cell) như trình bày, rút gọn thành số hạng tích (P-term) **ABD**, cho kết quả cuối cùng là **Out = C’ + ABD**.

![](images/p258_2.png)

Đây (ở trên) là một ví dụ hiếm hoi về một bài toán bốn biến có thể được rút gọn bằng đại số Boole mà không tốn nhiều công, giả sử bạn còn nhớ các định lý.

## 8.8 Lời giải theo minterm và theo maxterm

Đến giờ ta đã tìm các lời giải tổng các tích (Sum-Of-Product, SOP) cho các bài toán rút gọn logic. Với mỗi lời giải SOP này, cũng có một lời giải tích các tổng (Product-Of-Sums, POS), có thể hữu ích hơn tuỳ theo ứng dụng. Trước khi làm một lời giải tích các tổng (Product-Of-Sums), ta cần giới thiệu một số thuật ngữ mới. Quy trình đưa số hạng tích lên bìa dưới đây không mới trong chương này. Ta chỉ muốn thiết lập một quy trình chính thức cho minterm để so sánh với quy trình mới cho maxterm.

![](images/p259_1.png)

*Minterm* là một biểu thức Boole cho kết quả **1** ở đầu ra của một ô duy nhất, và các số **0** ở mọi ô khác trong bìa Karnaugh hay bảng chân trị. Nếu một minterm có một số **1** duy nhất và các ô còn lại là **0**, nó sẽ có vẻ phủ một vùng tối thiểu các số **1**. Hình minh hoạ ở trên bên trái cho thấy minterm **ABC**, một số hạng tích duy nhất, là một số **1** duy nhất trong một bìa mà phần còn lại là các số **0**. Đến giờ ta chưa vẽ các số **0** trong bìa Karnaugh, vì thông lệ là bỏ chúng đi trừ khi thực sự cần. Một minterm khác **A’BC’** được trình bày ở trên bên phải. Điểm cần ôn lại là địa chỉ của ô tương ứng trực tiếp với minterm được đưa lên bìa. Nghĩa là, ô **111** tương ứng với minterm **ABC** ở trên bên trái. Ở trên bên phải, ta thấy minterm **A’BC’** tương ứng trực tiếp với ô **010**. Một biểu thức Boole hay một bìa có thể có nhiều minterm.

Tham khảo hình trên, hãy tóm tắt quy trình đặt một minterm vào K-map:

- Xác định minterm (số hạng tích) cần đưa lên bìa.
- Viết giá trị số nhị phân tương ứng.
- Dùng giá trị nhị phân làm địa chỉ để đặt một số **1** vào K-map
- Lặp lại các bước cho các minterm khác (các số hạng tích (P-terms) trong một tổng các tích (Sum-Of-Products)).

![](images/p259_2.png)

Một biểu thức Boole thường gồm nhiều minterm tương ứng với nhiều ô trong bìa Karnaugh như trình bày ở trên. Các minterm trong bìa này là các minterm riêng lẻ mà ta đã xem xét trong hình trước ở trên. Điểm ta ôn lại để tham khảo là các số **1** được rút ra khỏi K-map dưới dạng một địa chỉ ô nhị phân, chuyển trực tiếp thành một hay nhiều số hạng tích. Trực tiếp ở đây có nghĩa là **0** tương ứng với một biến đã lấy bù, và **1** tương ứng với một biến đúng (không lấy bù). Ví dụ: **010** chuyển trực tiếp thành **A’BC’**. Không có phép rút gọn nào trong ví dụ này. Tuy nhiên, ta có một kết quả tổng các tích (Sum-Of-Products) từ các minterm.

Tham khảo hình trên, hãy tóm tắt quy trình viết phương trình Boole đã rút gọn dạng tổng các tích (Sum-Of-Products) từ K-map:

- Tạo các nhóm số **1** lớn nhất có thể, phủ mọi minterm. Các nhóm phải là lũy thừa của 2.
- Viết giá trị số nhị phân cho các nhóm.
- Chuyển giá trị nhị phân thành một số hạng tích.
- Lặp lại các bước cho các nhóm khác. Mỗi nhóm cho ra một số hạng tích (p-terms) trong một tổng các tích (Sum-Of-Products).

Đến giờ chưa có gì mới, chỉ là một quy trình chính thức đã được ghi lại để xử lý minterm. Quy trình này đóng vai trò khuôn mẫu cho việc xử lý maxterm.

Tiếp theo, ta xử lý hàm Boole bằng **0** ở một ô duy nhất và bằng **1** ở mọi ô khác.

![](images/p260_1.png)

*Maxterm* là một biểu thức Boole cho kết quả **0** ở đầu ra của một ô duy nhất, và các số **1** ở mọi ô khác trong bìa Karnaugh hay bảng chân trị. Hình minh hoạ ở trên bên trái cho thấy maxterm **(A+B+C)**, một số hạng tổng duy nhất, là một số **0** duy nhất trong một bìa mà phần còn lại là các số **1**. Nếu một maxterm có một số **0** duy nhất và các ô còn lại là **1**, nó sẽ có vẻ phủ một vùng tối đa các số **1**.

Có một số khác biệt khi ta làm việc với một thứ mới, maxterm. Maxterm là một số **0**, không phải số **1** trong bìa Karnaugh. Maxterm là một số hạng tổng, **(A+B+C)** trong ví dụ của ta, không phải số hạng tích.

Trông cũng lạ khi **(A+B+C)** được đưa vào ô **000**. Với phương trình **Out=(A+B+C)=0**, cả ba biến **(A, B, C)** phải đều bằng **0**. Chỉ **(0+0+0)=0** mới bằng **0**. Vì vậy ta đặt số **0** duy nhất cho maxterm **(A+B+C)** vào ô **A,B,C=000** trong K-map, nơi các đầu vào đều là **0**. Đây là trường hợp duy nhất cho ta số **0** cho maxterm của ta. Mọi ô khác chứa số **1** vì bất kỳ giá trị đầu vào nào khác (**(0,0,0)** đối với **(A+B+C)** đều cho kết quả **1** khi tính.

Tham khảo hình trên, quy trình đặt một maxterm vào K-map là:

- Xác định số hạng tổng cần đưa lên bìa.
- Viết giá trị số nhị phân tương ứng.
- Lấy phần bù
- Dùng phần bù làm địa chỉ để đặt một số **0** vào K-map
- Lặp lại cho các maxterm khác (các số hạng tổng trong biểu thức tích các tổng (Product-of-Sums)).

![](images/p261_1.png)

Một maxterm khác **A’+B’+C’** được trình bày ở trên. Giá trị số **000** tương ứng với **A’+B’+C’**. Phần bù là **111**. Đặt một số **0** cho maxterm **(A’+B’+C’)** vào ô **(1,1,1)** này của K-map như trình bày ở trên.

Tại sao **(A’+B’+C’)** lại làm cho một số **0** nằm ở ô **111**? Khi **A’+B’+C’** là **(1’+1’+1’)**, tức toàn bộ đầu vào là **1**, thành **(0+0+0)** sau khi lấy bù, ta có điều kiện duy nhất cho ta số **0**. Mọi số **1** được lấy bù thành toàn số **0**, cho kết quả **0** khi thực hiện phép **OR**.

![](images/p261_2.png)

Một biểu thức hay một bìa tích các tổng (Product-Of-Sums) Boole có thể có nhiều maxterm như trình bày ở trên. Maxterm **(A+B+C)** cho giá trị số **111**, lấy bù thành **000**, đặt một số **0** vào ô **(0,0,0)**. Maxterm **(A+B+C’)** cho giá trị số **110**, lấy bù thành **001**, đặt một số **0** vào ô **(0,0,1)**.

Bây giờ khi đã lập xong k-map, điều ta thực sự quan tâm là chỉ ra cách viết phép rút gọn tích các tổng (Product-Of-Sums). Hãy gom các số **0** thành nhóm. Ở dưới đây sẽ là một nhóm hai ô. Viết giá trị nhị phân tương ứng với số hạng tổng (sum-term), là **(0,0,X)**. Cả A lẫn B đều bằng **0** cho nhóm. Nhưng **C** vừa là **0** vừa là **1**, nên ta viết một **X** làm ký hiệu giữ chỗ cho **C**. Lấy phần bù **(1,1,X)**. Viết số hạng tổng (Sum-term) **(A+B)**, bỏ **C** và **X** từng giữ chỗ cho nó. Nói chung, hãy chờ đợi có nhiều số hạng tổng (sum-terms) hơn nhân với nhau trong kết quả tích các tổng (Product-Of-Sums). Tuy nhiên, ở đây ta có một ví dụ đơn giản.

![](images/p262_1.png)

Hãy tóm tắt quy trình viết phép rút gọn Boole tích các tổng (Product-Of-Sums) cho một K-map:

- Tạo các nhóm số **0** lớn nhất có thể, phủ mọi maxterm. Các nhóm phải là lũy thừa của 2.
- Viết giá trị số nhị phân cho nhóm.
- Lấy bù giá trị số nhị phân của nhóm.
- Chuyển giá trị bù thành một số hạng tổng (sum-term).
- Lặp lại các bước cho các nhóm khác. Mỗi nhóm cho ra một số hạng tổng (sum-term) trong kết quả tích các tổng (Product-Of-Sums).

**Ví dụ:**

Hãy rút gọn biểu thức Boole tích các tổng (Product-Of-Sums) dưới đây, cho kết quả ở dạng POS.

![](images/p262_2.png)

**Lời giải:**

Chuyển bảy maxterm lên bìa dưới đây dưới dạng các số **0**. Nhớ lấy bù các biến đầu vào khi tìm vị trí ô đúng.

![](images/p263_1.png)

Ta đưa các số **0** lên bìa theo thứ tự chúng xuất hiện, từ trái sang phải, từ trên xuống dưới trên bìa ở trên. Ta định vị ba maxterm cuối cùng bằng các đường chỉ dẫn.

Khi các ô đã vào đúng chỗ ở trên, hãy tạo các nhóm ô như trình bày dưới đây. Nhóm càng lớn sẽ cho số hạng tổng (sum-term) càng ít đầu vào. Càng ít nhóm sẽ cho càng ít số hạng tổng (sum-terms) trong kết quả.

![](images/p263_2.png)

Ta có ba nhóm, nên ta chờ đợi có ba số hạng tổng (sum-terms) trong kết quả POS ở trên. Nhóm bốn ô (4-cells) cho ra một số hạng tổng (sum-term) hai biến (2-variable). Hai nhóm hai ô (2-cells) cho ta hai số hạng tổng (sum-terms) ba biến (3-variable). Chi tiết về cách ta có được các số hạng tổng (Sum-terms) ở trên được trình bày. Với một nhóm, viết địa chỉ đầu vào nhị phân của nhóm, rồi lấy bù nó, chuyển thành số hạng tổng (sum-term) Boole. Kết quả cuối cùng là tích của ba tổng.

**Ví dụ:**

Hãy rút gọn biểu thức Boole tích các tổng (Product-Of-Sums) dưới đây, cho kết quả ở dạng SOP.

![](images/p263_3.png)

**Lời giải:**

Bài này trông giống như lặp lại bài trước. Đúng là vậy, chỉ khác là ta yêu cầu lời giải tổng các tích (Sum-Of-Products) thay vì tích các tổng (Product-Of-Sums) như vừa làm xong. Hãy đưa các số **0** maxterm từ tích các tổng (Product-Of-Sums) đã cho lên bìa như trong bài trước, ở dưới bên trái.

![](images/p264_1.png)

Sau đó điền các số **1** ngầm định vào các ô còn lại của bìa ở trên bên phải.

![](images/p264_2.png)

Tạo các nhóm số **1** để phủ mọi số **1**. Sau đó viết kết quả đã rút gọn dạng tổng các tích (Sum-Of-Products) như trong mục trước của chương này. Bài này giống hệt một bài trước.

![](images/p264_3.png)

Ở trên ta trình bày cả lời giải tích các tổng (Product-Of-Sums) từ ví dụ trước lẫn lời giải tổng các tích (Sum-Of-Products) từ bài hiện tại để so sánh. Lời giải nào đơn giản hơn? POS dùng ba cổng OR (3-OR gates) và một cổng AND (1-AND gate), trong khi SOP dùng ba cổng AND (3-AND gates) và một cổng OR (1-OR gate). Cả hai đều dùng bốn cổng. Nhìn kỹ hơn, ta đếm số đầu vào cổng. POS dùng tám đầu vào (8-inputs); SOP dùng bảy đầu vào (7-inputs). Theo định nghĩa lời giải chi phí tối thiểu, lời giải SOP đơn giản hơn. Đây là một ví dụ về một đáp án đúng về mặt kỹ thuật nhưng ít hữu dụng trong thế giới thực.

Lời giải tốt hơn phụ thuộc vào độ phức tạp và họ logic được dùng. Lời giải SOP thường tốt hơn nếu dùng họ logic TTL, vì cổng NAND là khối xây dựng cơ bản, rất hợp với các cách triển khai SOP. Mặt khác, lời giải POS sẽ chấp nhận được khi dùng họ logic CMOS vì có sẵn cổng NOR với mọi kích cỡ.

![](images/p265_1.png)

Sơ đồ cổng cho cả hai trường hợp được trình bày ở trên, tích các tổng (Product-Of-Sums) bên trái, và tổng các tích (Sum-Of-Products) bên phải.

Dưới đây, ta xem kỹ hơn phiên bản tổng các tích (Sum-Of-Products) của logic ví dụ, được lặp lại ở bên trái.

![](images/p265_2.png)

Ở trên, mọi cổng AND bên trái đã được thay bằng cổng NAND bên phải. Cổng OR ở đầu ra được thay bằng một cổng NAND. Để chứng minh rằng logic AND-OR tương đương với logic NAND-NAND, hãy dời các bong bóng đảo ở đầu ra của ba cổng NAND (3-NAND gates) tới đầu vào của cổng NAND cuối cùng như trình bày khi đi từ hình trên bên phải tới hình dưới bên trái.

![](images/p266_1.png)

Ở trên bên phải, ta thấy cổng NAND đầu ra có các đầu vào đảo tương đương về logic với một cổng OR theo định lý DeMorgan và phép phủ định kép. Thông tin này hữu ích khi xây dựng logic digital trong phòng thí nghiệm, nơi cổng NAND họ logic TTL có sẵn hơn với nhiều cấu hình khác nhau so với các loại khác.

Quy trình xây dựng logic NAND-NAND thay cho logic AND-OR như sau:

- Tạo một thiết kế logic tổng các tích (Sum-Of-Products) đã rút gọn.
- Khi vẽ sơ đồ đi dây của SOP, thay mọi cổng (cả AND lẫn OR) bằng cổng NAND.
- Các đầu vào không dùng nên được nối lên mức logic Cao.
- Trong trường hợp xử lý sự cố, các node nội bộ ở mức thứ nhất của các đầu ra cổng NAND KHÔNG khớp với mức logic của sơ đồ AND-OR, mà bị đảo. Hãy dùng sơ đồ logic NAND-NAND. Tuy nhiên, các đầu vào và đầu ra cuối cùng là giống hệt nhau.
- Đánh nhãn các vỏ IC (nếu có nhiều) là U1, U2,.. v.v.
- Dùng datasheet để gán số chân cho đầu vào và đầu ra của mọi cổng.

**Ví dụ:**

Hãy xem lại một bài toán trước liên quan đến việc tối thiểu hoá SOP. Hãy tạo một lời giải tích các tổng (Product-Of-Sums). So sánh lời giải POS với lời giải SOP trước.

![](images/p267_1.png)

**Lời giải:**

Ở trên bên trái ta có bài toán ban đầu, bắt đầu với một biểu thức Boole chưa rút gọn gồm chín minterm (9-minterm). Ôn lại, ta đã tạo bốn nhóm bốn ô (4-cells) để cho ra kết quả SOP gồm bốn số hạng tích (4-product-term), ở dưới bên trái.

Ở hình giữa, phía trên, ta điền các số **0** ngầm định vào các chỗ trống. Các số **0** tạo thành hai nhóm bốn ô (4-cells). Nhóm màu xanh dương nét liền là **(A’+B)**, nhóm màu đỏ nét đứt là **(C’+D)**. Điều này cho ra hai số hạng tổng (sum-terms) trong kết quả tích các tổng (Product-Of-Sums), ở trên bên phải **Out = (A’+B)(C’+D)**

So sánh phép rút gọn SOP trước, bên trái, với phép rút gọn POS, bên phải, cho thấy POS là lời giải chi phí thấp nhất. SOP dùng tổng cộng năm cổng (5-gates), POS chỉ dùng ba cổng (3-gates). Lời giải POS này thậm chí trông hấp dẫn khi dùng logic TTL nhờ kết quả đơn giản. Ta có thể tìm được cổng AND và cổng OR hai đầu vào (2-inputs).

![](images/p267_2.png)

Sơ đồ cổng SOP và POS cho bài toán so sánh của ta được trình bày ở trên.

Cho sơ đồ chân (pin-outs) của các cổng mạch tích hợp họ logic TTL dưới đây, hãy đánh nhãn sơ đồ maxterm ở trên bên phải bằng ký hiệu mạch (U1-a, U1-b, U2-a, v.v.) và số chân.

![](images/p268_1.png)

Mỗi vỏ mạch tích hợp mà ta dùng sẽ nhận một ký hiệu mạch: U1, U2, U3. Để phân biệt các cổng riêng lẻ bên trong vỏ, chúng được nhận dạng là a, b, c, d, v.v. Vỏ bộ đảo sáu cổng (hex-inverter) 7404 là U1. Các bộ đảo riêng lẻ trong nó là U1-a, U1-b, U1-c, v.v. U2 được gán cho cổng OR bốn cổng 7432. U3 được gán cho cổng AND bốn cổng 7408. Dựa vào số chân trên sơ đồ vỏ ở trên, ta gán số chân cho mọi đầu vào và đầu ra cổng trên sơ đồ mạch dưới đây.

Bây giờ ta có thể lắp mạch này trong phòng thí nghiệm. Hoặc ta có thể thiết kế một *bảng mạch in* (*printed circuit board*) cho nó. Bảng mạch in chứa ”dây nối” bằng lá đồng trên một đế không dẫn điện bằng phenolic, hay sợi thuỷ tinh-epoxy (epoxy-fiberglass). Bảng mạch in được dùng để sản xuất hàng loạt mạch điện tử. Hãy nối đất các đầu vào của các cổng không dùng.

![](images/p268_2.png)

Hãy đánh nhãn sơ đồ lời giải POS trước đó ở trên bên trái (hình thứ ba tính ngược lại) bằng ký hiệu mạch và số chân. Việc này sẽ tương tự như những gì ta vừa làm.

![](images/p269_1.png)

Ta có thể tìm được cổng AND hai đầu vào (2-input), 7408 trong ví dụ trước. Tuy nhiên, ta gặp khó khi tìm một cổng OR bốn đầu vào (4-input) trong catalog TTL. Loại cổng duy nhất có bốn đầu vào (4-inputs) là cổng NAND 7420 trình bày ở trên bên phải.

Ta có thể biến cổng NAND bốn đầu vào (4-input) thành cổng OR bốn đầu vào (4-input) bằng cách đảo các đầu vào của cổng NAND như trình bày dưới đây. Vì vậy ta sẽ dùng cổng NAND bốn đầu vào (4-input) 7420 làm cổng OR bằng cách đảo các đầu vào.

![](images/p269_2.png)

Ta sẽ không dùng các bộ đảo rời để đảo các đầu vào của cổng NAND bốn đầu vào (4-input) 7420, mà sẽ điều khiển nó bằng các cổng NAND hai đầu vào (2-input) thay cho các cổng AND mà lời giải SOP, minterm, yêu cầu. Phép đảo ở đầu ra của các cổng NAND hai đầu vào (2-input) cung cấp phép đảo cho cổng OR bốn đầu vào (4-input).

![](images/p269_3.png)

Kết quả được trình bày ở trên. Đó là cách thực tế duy nhất để thực sự lắp nó bằng cổng TTL, dùng logic NAND-NAND thay cho logic AND-OR.

## 8.9 Ký hiệu Σ (tổng) và Π (tích)

Để tham khảo, mục này giới thiệu thuật ngữ được dùng trong một số sách để mô tả các minterm và maxterm được gán cho bìa Karnaugh. Ngoài ra, không có nội dung mới nào ở đây.

Σ (sigma) biểu thị tổng và chữ thường ”m” biểu thị minterm. Σm biểu thị tổng các minterm. Ví dụ sau đây được xem lại để minh hoạ quan điểm của ta. Thay vì mô tả logic chưa rút gọn bằng một phương trình Boole, ta liệt kê các minterm.

f(A,B,C,D) = Σ m(1, 2, 3, 4, 5, 7, 8, 9, 11, 12, 13, 15)

or

f(A,B,C,D) = Σ(m<sub>1</sub>,m<sub>2</sub>,m<sub>3</sub>,m<sub>4</sub>,m<sub>5</sub>,m<sub>7</sub>,m<sub>8</sub>,m<sub>9</sub>,m<sub>11</sub>,m<sub>12</sub>,m<sub>13</sub>,m<sub>15</sub>)

Các con số chỉ vị trí, hay địa chỉ, của ô trong bìa Karnaugh như trình bày dưới đây bên phải. Đây chắc chắn là một cách gọn gàng để mô tả một danh sách minterm hay ô trong K-map.

![](images/p270_1.png)

Lời giải tổng các tích (Sum-Of-Products) không bị ảnh hưởng bởi thuật ngữ mới. Các minterm, các số **1**, trong bìa đã được nhóm như thường lệ và một lời giải tổng các tích (Sum-OF-Products) đã được viết ra.

Dưới đây, ta trình bày thuật ngữ để mô tả một danh sách maxterm. Tích được biểu thị bằng chữ Hy Lạp Π (pi), và chữ hoa ”M” biểu thị maxterm. ΠM biểu thị tích các maxterm. Cùng ví dụ đó minh hoạ quan điểm của ta. Phần mô tả logic chưa rút gọn bằng phương trình Boole được thay bằng một danh sách maxterm.

f(A,B,C,D) = Π M(2, 6, 8, 9, 10, 11, 14)

or

f(A,B,C,D) = Π(M<sub>2</sub>, M<sub>6</sub>, M<sub>8</sub>, M<sub>9</sub>, M<sub>10</sub>, M<sub>11</sub>, M<sub>14</sub>)

Một lần nữa, các con số chỉ vị trí địa chỉ ô trong K-map. Với maxterm, đây là vị trí của các số **0**, như trình bày dưới đây. Lời giải tích các tổng (Product-OF-Sums) được hoàn thành theo cách thông thường.

![](images/p271_1.png)

## 8.10 Ô tuỳ định (don’t care) trong bìa Karnaugh

Cho đến lúc này, ta đã xét các bài toán rút gọn logic mà điều kiện đầu vào được xác định đầy đủ. Nghĩa là, một bảng chân trị hay bìa Karnaugh ba biến (3-variable) có 2<sup>n</sup> = 2<sup>3</sup> hay tám mục (8-entries), một bảng hay bìa đầy đủ. Không phải lúc nào cũng cần điền đầy đủ bảng chân trị cho một số bài toán thực tế (real-world). Ta có thể có lựa chọn không điền đầy đủ bảng.

Ví dụ, khi làm việc với số BCD (Binary Coded Decimal) được mã hoá bằng bốn bit, ta có thể không quan tâm đến các mã nằm trên dải BCD (0, 1, 2...9). Các mã nhị phân bốn bit (4-bit) cho các số thập lục phân (Ah, Bh, Ch, Eh, Fh) không phải mã BCD hợp lệ. Do đó, ta không phải điền các mã đó ở cuối bảng chân trị hay K-map, nếu ta không muốn. Thông thường ta sẽ không muốn điền các mã đó vì các mã này (1010, 1011, 1100, 1101, 1110, 1111) sẽ không bao giờ xuất hiện chừng nào ta chỉ làm việc với các số mã hoá BCD. Sáu mã không hợp lệ này là các trường hợp *tuỳ định* (*don’t cares*) đối với ta. Nghĩa là, ta không quan tâm mạch logic tạo ra đầu ra gì cho các trường hợp tuỳ định này.

Các ô tuỳ định trong bìa Karnaugh hay bảng chân trị có thể là **1** hoặc **0**, chừng nào ta không quan tâm đầu ra là gì cho một điều kiện đầu vào mà ta không bao giờ chờ đợi gặp. Ta vẽ các ô này bằng một dấu sao, *, giữa các số **1** và **0** thông thường. Khi tạo nhóm ô, hãy coi ô tuỳ định là **1** hoặc **0**, hoặc bỏ qua các ô tuỳ định. Điều này hữu ích nếu nó cho phép ta tạo một nhóm lớn hơn so với khi không có các ô tuỳ định. Không có yêu cầu phải nhóm tất cả hay bất kỳ ô tuỳ định nào. Chỉ dùng chúng trong một nhóm nếu điều đó rút gọn được logic.

![](images/p272_1.png)

Ở trên là một ví dụ về một hàm logic mà đầu ra mong muốn là **1** cho đầu vào **ABC = 101** trong dải từ **000 tới 101**. Ta không quan tâm đầu ra là gì với các đầu vào có thể có khác (**110, 111)**. Hãy đánh dấu hai ô đó là tuỳ định. Ta trình bày hai lời giải. Lời giải bên phải Out = AB’C là lời giải phức tạp hơn vì ta không dùng các ô tuỳ định. Lời giải ở giữa, Out=AC, ít phức tạp hơn vì ta đã nhóm một ô tuỳ định với số **1** đơn lẻ để tạo một nhóm hai ô. Lời giải thứ ba, một tích các tổng (Product-Of-Sums) ở bên phải, có được nhờ nhóm một ô tuỳ định với ba số không để tạo một nhóm bốn số **0**. Kết quả này cũng là **Out=AC** ít phức tạp hơn. Ta đã minh hoạ rằng các ô tuỳ định có thể được dùng như số **1** hoặc số **0**, tuỳ cách nào hữu ích.

![](images/p272_2.png)

Lớp điện tử của trường Lightning State College được yêu cầu chế tạo logic đèn cho một mô hình xe đạp tại chỗ tại bảo tàng khoa học địa phương. Khi người đạp tăng tốc độ đạp, các đèn sẽ sáng trên một màn hiển thị dạng cột (bar graph). Không có đèn nào sáng khi không chuyển động. Khi tốc độ tăng, đèn dưới cùng L1 sáng, rồi L1 và L2, rồi L1, L2 và L3, cho đến khi tất cả các đèn sáng ở tốc độ cao nhất. Một khi tất cả các đèn đã sáng, tăng thêm tốc độ cũng sẽ không có tác động gì lên màn hiển thị.

Một máy phát DC nhỏ ghép với lốp xe đạp xuất ra một điện áp tỷ lệ với tốc độ. Nó điều khiển một bảng tốc kế (tachometer), bảng này giới hạn điện áp ở đầu tốc độ cao, nơi tất cả các đèn đều sáng. Tăng thêm tốc độ cũng không thể làm điện áp vượt quá mức này. Điều này rất quan trọng vì bộ chuyển đổi A sang D (Analog to Digital) phía sau xuất ra một mã ba bit (3-bit), **ABC**, 2<sup>3</sup> hay tám mã (8-codes), nhưng ta chỉ có năm đèn. **A** là bit có trọng số lớn nhất, **C** là bit có trọng số nhỏ nhất.

Logic đèn cần đáp ứng sáu mã từ bộ A sang D. Với **ABC=000**, không chuyển động, không đèn nào sáng. Với năm mã **(001 tới 101)**, các đèn L1, L1&L2, L1&L2&L3, cho đến tất cả các đèn sẽ sáng, khi tốc độ, điện áp và mã A sang D (ABC) tăng lên. Ta không quan tâm đến đáp ứng với các mã đầu vào **(110, 111)** vì các mã này sẽ không bao giờ ra khỏi bộ A sang D do sự giới hạn trong khối tốc kế. Ta cần thiết kế năm mạch logic để điều khiển năm đèn.

![](images/p273_1.png)

Vì không đèn nào sáng với **ABC=000** từ bộ A sang D, hãy điền một số **0** vào ô **ABC=000** trong tất cả các bìa (K-maps). Vì ta không quan tâm đến các mã không bao giờ gặp **(110, 111)**, hãy điền dấu sao vào hai ô đó trong cả năm bìa (K-maps).

Đèn L5 sẽ chỉ sáng với mã **ABC=101**. Điền một số **1** vào ô đó và năm số **0** vào các ô trống còn lại của K-map L5.

L4 sẽ bắt đầu sáng với mã **ABC=100**, và sẽ vẫn sáng với bất kỳ mã nào lớn hơn, **ABC=101**, vì tất cả các đèn dưới L5 sẽ sáng khi L5 sáng. Điền các số **1** vào ô **100** và **101** của bìa L4 để nó sáng với các mã đó. Bốn số **0** lấp đầy các ô L4 còn lại

L3 sẽ bắt đầu sáng với mã **ABC=011**. Nó cũng sẽ sáng bất cứ khi nào L5 và L4 sáng. Điền ba số **1** vào các ô **011, 100, 101** cho bìa L3. Điền ba số **0** vào các ô L3 còn lại.

L2 sáng với **ABC=010** và các mã lớn hơn. Điền các số **1** vào các ô **010, 011, 100, 101**, và hai số **0** vào các ô còn lại.

Lần duy nhất L1 không sáng là khi không chuyển động. Đã có một số **0** trong ô **ABC=000**. Năm ô khác đều nhận số **1**.

Nhóm các số **1** như trình bày ở trên, dùng các ô tuỳ định bất cứ khi nào có được nhóm lớn hơn. Bìa L1 cho thấy ba số hạng tích, tương ứng với ba nhóm bốn ô (4-cells). Ta đã dùng cả hai ô tuỳ định trong hai nhóm và một ô tuỳ định trong nhóm thứ ba. Các ô tuỳ định cho phép ta tạo các nhóm bốn ô.

Theo cách tương tự, các bìa L2 và L4 đều cho ra các nhóm bốn ô (4-cells) nhờ các ô tuỳ định. Phép rút gọn L4 thật ấn tượng ở chỗ đèn L4 được điều khiển bởi bit có trọng số lớn nhất từ bộ chuyển đổi A sang D, **L5=A** *(ghi chú: đúng là L4=A)*. Không cần cổng logic nào cho đèn L4. Trong các bìa L3 và L5, các ô đơn lẻ tạo thành các nhóm hai ô với các ô tuỳ định. Trong cả năm bìa, phương trình Boole đã rút gọn ít phức tạp hơn so với khi không có các ô tuỳ định.

![](images/p274_1.png)

Sơ đồ cổng của mạch ở trên. Đầu ra của năm phương trình K-map điều khiển các bộ đảo. Lưu ý rằng cổng **OR** của L1 không phải cổng ba đầu vào (3-input) mà là cổng hai đầu vào (2-input) có các đầu vào **(A+B), C**, xuất ra **A+B+C**. Các bộ đảo *open collector* (collector hở), **7406**, phù hợp để điều khiển LED, tuy không thuộc thiết kế logic K-map. Đầu ra của một cổng hay bộ đảo open collector được để hở mạch ở collector bên trong vỏ mạch tích hợp, để toàn bộ dòng điện collector có thể chạy qua một tải bên ngoài. Một mức cao tích cực đưa vào bất kỳ bộ đảo nào sẽ kéo đầu ra xuống thấp, lấy dòng điện qua LED và resistor hạn dòng. Các LED có khả năng sẽ là một phần của một relay bán dẫn điều khiển các đèn 120VAC cho mô hình trưng bày ở bảo tàng, không được trình bày ở đây.

## 8.11 Bìa Karnaugh lớn hơn: năm và sáu biến (5 & 6-variable)

Bìa Karnaugh lớn hơn rút gọn các thiết kế logic lớn hơn. Bao lớn thì đủ lớn? Điều đó phụ thuộc vào số đầu vào, *fan-ins*, của mạch logic đang xét. Một trong các công ty logic khả trình lớn có câu trả lời.

Dữ liệu của chính Altera, trích từ thư viện thiết kế của khách hàng, ủng hộ giá trị của tính không đồng nhất. Bằng cách xem xét các hình nón logic (logic cone), ánh xạ chúng lên các node dựa trên LUT (LUT-based) và sắp xếp chúng theo số đầu vào tốt nhất cho mỗi node, Altera nhận thấy phân bố fan-ins gần như phẳng trong khoảng từ hai đến sáu đầu vào, với một đỉnh đẹp ở năm.

Câu trả lời là không quá sáu đầu vào cho hầu hết mọi thiết kế, và năm đầu vào cho thiết kế logic trung bình. Bìa Karnaugh năm biến được trình bày tiếp theo.

![](images/p275_1.png)

Phiên bản cũ hơn của K-map năm biến, bìa mã Gray hay bìa phản chiếu, được trình bày ở trên. Phía trên (và cạnh bên với bìa sáu biến (6-variable)) của bìa được đánh số theo mã Gray đầy đủ. Mã Gray phản chiếu quanh điểm giữa của mã. Kiểu bìa này có trong các sách cũ hơn. Kiểu mới hơn được ưa chuộng ở dưới đây.

![](images/p275_2.png)

Phiên bản chồng lớp của bìa Karnaugh, trình bày ở trên, đơn giản là hai (bốn với bìa sáu biến (6-variable)) bìa giống hệt nhau, chỉ khác bit có trọng số lớn nhất của địa chỉ ba bit (3-bit) dọc phía trên. Nếu nhìn vào phía trên của bìa, ta sẽ thấy cách đánh số khác với bìa mã Gray trước. Nếu bỏ qua chữ số có trọng số lớn nhất của các số ba chữ số (3-digit), dãy **00, 01, 11, 10** nằm ở tiêu đề của cả hai bìa con trong bìa chồng lớp. Dãy tám số ba chữ số (3-digit) không phải mã Gray. Tuy nhiên, dãy bốn tổ hợp của hai bit có trọng số nhỏ nhất thì là mã Gray.

Hãy đưa bìa Karnaugh năm biến (5-variable) vào sử dụng. Hãy thiết kế một mạch có đầu vào nhị phân năm bit (5-bit) (A, B, C, D, E), với A là MSB (Most Significant Bit, bit có trọng số lớn nhất). Nó phải tạo đầu ra mức logic Cao cho bất kỳ số nguyên tố nào được phát hiện trong dữ liệu đầu vào.

![](images/p276_1.png)

Ta trình bày lời giải ở trên trên bìa mã Gray (phản chiếu) kiểu cũ để tham khảo. Các số nguyên tố là (1,2,3,5,7,11,13,17,19,23,29,31). Vẽ một số **1** vào mỗi ô tương ứng. Sau đó, tiến hành nhóm các ô. Kết thúc bằng việc viết kết quả đã rút gọn. Lưu ý rằng nhóm bốn ô (4-cell) A’B’E gồm hai cặp ô ở hai bên đường gương. Điều tương tự cũng đúng với nhóm hai ô (2-cell) AB’DE. Nó là một nhóm hai ô (2-cells) nhờ phản chiếu qua đường gương. Khi dùng phiên bản K-map này, hãy tìm các hình ảnh phản chiếu ở nửa bên kia của bìa.

Out = A’B’E + B’C’E + A’C’DE + A’CD’E + ABCE + AB’DE + A’B’C’D

Dưới đây ta trình bày phiên bản phổ biến hơn của bìa năm biến (5-variable), bìa chồng lớp.

![](images/p276_2.png)

Nếu so sánh các khuôn mẫu trong hai bìa, một số ô ở nửa bên phải của bìa bị dời chỗ vì cách đánh địa chỉ dọc phía trên bìa khác nhau. Ta cũng cần một cách tiếp cận khác để nhận ra điểm chung giữa hai nửa bìa. Hãy chồng một nửa bìa lên trên nửa kia. Bất kỳ sự chồng nhau nào từ bìa trên xuống bìa dưới đều là một nhóm tiềm năng. Hình dưới đây cho thấy nhóm AB’DE gồm hai ô chồng lên nhau. Nhóm A’B’E gồm hai cặp ô chồng lên nhau.

Với nhóm bốn ô (4-cells) **A’B’E**, **ABCDE = 00xx1** cho nhóm. Nghĩa là A,B,E giống nhau, lần lượt là **001** cho nhóm. Và **CD=xx**, tức là nó thay đổi, không có điểm chung ở **CD=xx** cho nhóm bốn ô (4-cells). Vì **ABCDE = 00xx1**, nhóm bốn ô (4-cells) được phủ bởi **A’B’XXE = A’B’E**.

![](images/p277_1.png)

Bìa chồng lớp năm biến (5-variable) ở trên được trình bày ở dạng chồng lên nhau.

Sau đây là một ví dụ về bìa Karnaugh sáu biến. Ta đã chồng bốn bìa con lên nhau trong đầu để thấy nhóm bốn ô (4-cells) tương ứng với **Out = C’F’**

![](images/p278_1.png)

Bộ so sánh độ lớn (magnitude comparator) (được dùng để minh hoạ một K-map sáu biến (6-variable)) so sánh hai số nhị phân, cho biết chúng bằng nhau, lớn hơn hay nhỏ hơn nhau trên ba đầu ra tương ứng. Một bộ so sánh độ lớn ba bit có hai đầu vào A<sub>2</sub>A<sub>1</sub>A<sub>0</sub> và B<sub>2</sub>B<sub>1</sub>B<sub>0</sub>. Một bộ so sánh độ lớn dạng mạch tích hợp (7485) thực ra sẽ có bốn đầu vào, nhưng bìa Karnaugh dưới đây cần được giữ ở kích thước hợp lý. Ta sẽ chỉ giải cho đầu ra **A**>**B**.

Dưới đây, một bìa Karnaugh sáu biến (6-variable) hỗ trợ việc rút gọn logic cho một bộ so sánh độ lớn ba bit (3-bit). Đây là một bìa kiểu chồng lớp. Mã địa chỉ nhị phân dọc phía trên và xuống phía bên trái của bìa không phải mã Gray ba bit (3-bit) đầy đủ. Tuy nhiên, mã địa chỉ hai bit (2-bit) của bốn bìa con là mã Gray. Hãy tìm các biểu thức dư thừa bằng cách chồng bốn bìa con lên nhau (trình bày ở trên). Có thể có các ô chung cho cả bốn bìa, dù không có trong ví dụ dưới đây. Nó có các ô chung cho từng cặp bìa con.

![](images/p278_2.png)

Đầu ra A>B ở trên là ABC>XYZ trên bìa dưới đây.

![](images/p279_1.png)

Bất cứ chỗ nào **ABC** lớn hơn **XYZ**, một số **1** được vẽ vào. Ở dòng đầu tiên, **ABC=000** không thể lớn hơn bất kỳ giá trị nào của **XYZ**. Không có số **1** nào ở dòng này. Ở dòng thứ hai, **ABC=001**, chỉ ở ô đầu tiên **ABCXYZ= 001000** thì **ABC** mới lớn hơn **XYZ**. Một số **1** duy nhất được điền vào ô đầu tiên của dòng thứ hai. Dòng thứ tư, **ABC=010**, có một cặp số **1**. Dòng thứ ba, **ABC=011**, có ba số **1**. Như vậy, bìa được điền số **1** ở bất kỳ ô nào mà **ABC** lớn hơn **XXZ** *(ghi chú: đúng là XYZ)*.

Khi nhóm các ô, hãy tạo các nhóm với các bìa con kề nhau nếu có thể. Tất cả các nhóm trừ một nhóm mười sáu ô (16-cells) đều gồm các ô từ các cặp bìa con. Hãy tìm các nhóm sau:

- 1 nhóm mười sáu ô (16-cells)
- 2 nhóm tám ô (8-cells)
- 4 nhóm bốn ô (4-cells)

Nhóm mười sáu ô (16-cells), **AX’**, chiếm toàn bộ bìa con dưới bên phải; tuy vậy, ta không khoanh nó trên hình trên.

Một nhóm tám ô (8-cells) gồm một nhóm bốn ô (4-cells) ở bìa con phía trên chồng lên một nhóm tương tự ở bìa dưới bên trái. Nhóm tám ô (8-cells) thứ hai gồm một nhóm bốn ô (4-cells) tương tự ở bìa con bên phải chồng lên cùng nhóm bốn ô (4-cells) đó ở bìa dưới bên trái.

Bốn nhóm bốn ô (4-cells) được trình bày trên bìa Karnaugh ở trên cùng các số hạng tích tương ứng. Cùng với các số hạng tích cho hai nhóm tám ô (8-cells) và nhóm mười sáu ô (16-cells), phép rút gọn tổng các tích (Sum-Of-Products) cuối cùng được trình bày, đủ cả bảy số hạng. Đếm các số **1** trong bìa, có tổng cộng 16+6+6=28 số một. Trước khi rút gọn logic bằng K-map, sẽ có 28 số hạng tích trong đầu ra SOP, mỗi số hạng có sáu đầu vào (6-inputs). Bìa Karnaugh đã cho ra bảy số hạng tích có bốn đầu vào hoặc ít hơn. Đây thực sự là ý nghĩa cốt lõi của bìa Karnaugh!

Sơ đồ đi dây không được trình bày. Tuy nhiên, đây là danh sách linh kiện cho bộ so sánh độ lớn ba bit (3-bit) ABC>XYZ dùng 4 linh kiện họ logic TTL:

- 1 chiếc 7410 ba cổng NAND ba đầu vào (3-input) AX’, ABY’, BX’Y’
- 2 chiếc 7420 hai cổng NAND bốn đầu vào (4-input) ABCZ’, ACY’Z’, BCX’Z’, CX’Y’Z’
- 1 chiếc 7430 cổng NAND tám đầu vào (8-input) cho đầu ra của bảy số hạng tích (7-P-terms)
- **ÔN TẬP:**
- Đại số Boole, bìa Karnaugh và CAD (Computer Aided Design, thiết kế có máy tính hỗ trợ) là các phương pháp rút gọn logic. Mục tiêu của rút gọn logic là một lời giải chi phí tối thiểu.
- Lời giải chi phí tối thiểu là một phép rút gọn logic hợp lệ có số cổng tối thiểu với số đầu vào tối thiểu.
- Biểu đồ Venn cho phép ta trực quan hoá các biểu thức Boole, giúp chuyển sang bìa Karnaugh dễ dàng hơn.
- Các ô của bìa Karnaugh được sắp theo thứ tự mã Gray để ta có thể trực quan hoá sự dư thừa trong biểu thức Boole, dẫn đến việc rút gọn.
- Các biểu thức tổng các tích (Sum-Of-Products) (tổng các minterm) phổ biến hơn được triển khai dưới dạng cổng AND (tích) đưa vào một cổng OR duy nhất (tổng).
- Các biểu thức tổng các tích (Sum-Of-Products) (logic AND-OR) tương đương với cách triển khai NAND-NAND. Mọi cổng AND và cổng OR được thay bằng cổng NAND.
- Ít được dùng hơn, các biểu thức tích các tổng (Product-Of-Sums) được triển khai dưới dạng cổng OR (tổng) đưa vào một cổng AND duy nhất (tích). Các biểu thức tích các tổng (Product-Of-Sums) dựa trên các số **0**, tức các maxterm, trong bìa Karnaugh.
