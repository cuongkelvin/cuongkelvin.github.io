# Chương 3: AN TOÀN ĐIỆN

## 3.1 Tầm quan trọng của an toàn điện

Với bài học này, tôi hy vọng tránh được một sai lầm thường gặp trong các sách giáo khoa điện tử là bỏ qua hoặc không trình bày đủ chi tiết chủ đề an toàn điện. Tôi giả định rằng bất kỳ ai đọc cuốn sách này đều ít nhiều quan tâm tới việc thực sự làm việc với điện, và vì thế chủ đề an toàn là cực kỳ quan trọng. Những tác giả, biên tập viên và nhà xuất bản không đưa chủ đề này vào các sách nhập môn của họ đang tước đi của người đọc những thông tin cứu mạng (life-saving).

Là một giảng viên điện tử công nghiệp, tôi dành trọn một tuần cùng sinh viên ôn lại các khía cạnh lý thuyết và thực hành của an toàn điện. Chính những cuốn sách giáo khoa mà tôi thấy thiếu rõ ràng về kỹ thuật cũng là những cuốn tôi thấy thiếu nội dung về an toàn điện, vì thế có chương này. Việc đặt nó sau hai chương đầu là có chủ ý: để các khái niệm về an toàn điện dễ hiểu nhất, cần có một số kiến thức nền tảng về điện.

Một lợi ích khác của việc đưa vào một bài học chi tiết về an toàn điện là bối cảnh thực tế mà nó tạo ra cho các khái niệm cơ bản về điện áp, dòng điện, điện trở và thiết kế mạch. Một chủ đề kỹ thuật càng được làm cho gần gũi thì người học càng có khả năng chú ý và hiểu. Và còn gì gần gũi hơn việc áp dụng vào sự an toàn của chính bạn? Ngoài ra, với điện năng hiện diện hằng ngày trong cuộc sống hiện đại, hầu như ai cũng có thể liên hệ được với các minh hoạ đưa ra trong một bài học như vậy. Bạn đã bao giờ thắc mắc tại sao chim không bị điện giật khi đậu trên đường dây điện chưa? Hãy đọc tiếp để biết!

## 3.2 Tác động sinh lý của điện

Phần lớn chúng ta đã từng trải qua một dạng ”điện giật” nào đó, khi điện khiến cơ thể ta bị đau hoặc chấn thương. Nếu may mắn, trải nghiệm đó chỉ giới hạn ở cảm giác tê rần hoặc giật đau do tĩnh điện tích tụ phóng qua cơ thể. Khi ta làm việc quanh các mạch điện có khả năng cấp power lớn cho load, điện giật trở thành một vấn đề nghiêm trọng hơn nhiều, và đau là hậu quả ít quan trọng nhất của điện giật.

Khi dòng điện được dẫn qua một vật liệu, mọi sự cản trở dòng electron đó (điện trở) đều dẫn tới sự tiêu tán năng lượng, thường dưới dạng nhiệt. Đây là tác động cơ bản nhất và dễ hiểu nhất (easy-to-understand) của điện lên mô sống: dòng điện làm nó nóng lên. Nếu lượng nhiệt sinh ra đủ lớn, mô có thể bị bỏng. Về mặt sinh lý, tác động này giống như tổn thương do ngọn lửa trần hay nguồn nhiệt độ cao (high-temperature) khác gây ra, ngoại trừ việc điện có khả năng làm bỏng mô ở sâu dưới da nạn nhân, thậm chí làm bỏng cả các cơ quan nội tạng.

Một tác động khác của dòng điện lên cơ thể, có lẽ là quan trọng nhất về mặt nguy hiểm, liên quan tới hệ thần kinh. Khi nói ”hệ thần kinh”, ý tôi là mạng lưới các tế bào đặc biệt trong cơ thể gọi là ”tế bào thần kinh” hay ”neuron”, chúng xử lý và dẫn vô số tín hiệu chịu trách nhiệm điều tiết nhiều chức năng của cơ thể. Não, tuỷ sống và các cơ quan cảm giác/vận động trong cơ thể cùng hoạt động để cho phép nó cảm nhận, cử động, phản ứng, suy nghĩ và ghi nhớ.

Các tế bào thần kinh liên lạc với nhau bằng cách hoạt động như các ”bộ chuyển đổi” (”transducers”): tạo ra tín hiệu điện (điện áp và dòng điện rất nhỏ) để đáp ứng với đầu vào là một số hợp chất hoá học gọi là *chất dẫn truyền thần kinh* (neurotransmitter), và giải phóng chất dẫn truyền thần kinh khi bị kích thích bởi tín hiệu điện. Nếu dòng điện đủ lớn được dẫn qua một sinh vật sống (người hay loài khác), tác động của nó sẽ là lấn át các xung điện nhỏ bé do neuron tạo ra bình thường, làm quá tải hệ thần kinh và ngăn cả tín hiệu phản xạ lẫn tín hiệu tự chủ kích hoạt cơ. Các cơ bị một dòng điện bên ngoài (điện giật) kích hoạt sẽ co lại một cách không tự chủ, và nạn nhân không thể làm gì được.

Vấn đề này đặc biệt nguy hiểm nếu nạn nhân chạm vào một conductor có điện bằng tay. Các cơ cẳng tay chịu trách nhiệm gập ngón tay có xu hướng phát triển hơn các cơ chịu trách nhiệm duỗi ngón tay, nên nếu cả hai nhóm cơ cùng cố co lại do dòng điện dẫn qua cánh tay người đó, các cơ ”gập” sẽ thắng, siết các ngón tay thành nắm đấm. Nếu conductor đưa dòng điện vào nạn nhân hướng vào lòng bàn tay, động tác siết này sẽ buộc bàn tay nắm chặt lấy dây, do đó làm tình hình tệ hơn vì tạo ra tiếp xúc rất tốt với dây. Nạn nhân sẽ hoàn toàn không thể buông dây ra.

Về mặt y học, trạng thái co cơ không tự chủ này được gọi là *tetanus* (co cứng cơ). Những thợ điện quen với tác động này của điện giật thường nói một nạn nhân điện giật bị bất động là bị ”dính chặt vào mạch” (”froze on the circuit”). Tình trạng co cứng cơ do điện giật (Shock-induced tetanus) chỉ có thể được chấm dứt bằng cách ngắt dòng điện qua nạn nhân.

Ngay cả khi dòng điện đã ngừng, nạn nhân có thể chưa lấy lại được khả năng điều khiển cơ một cách tự chủ trong một thời gian, vì hoá học của chất dẫn truyền thần kinh đã bị xáo trộn. Nguyên lý này đã được áp dụng trong các thiết bị ”súng gây choáng” (”stun gun”) như Taser, hoạt động theo nguyên lý giật nạn nhân trong chốc lát bằng một xung điện áp cao (high-voltage) phát giữa hai điện cực. Một cú giật đặt đúng chỗ (well-placed) có tác dụng làm nạn nhân bất động tạm thời (vài phút).

Tuy nhiên, dòng điện có thể ảnh hưởng tới nhiều thứ hơn chỉ là các cơ xương của nạn nhân bị điện giật. Cơ hoành điều khiển phổi, và tim – bản thân nó cũng là một cơ – cũng có thể bị dòng điện làm ”đông cứng” ở trạng thái co cứng. Ngay cả những dòng điện quá thấp để gây co cứng thường cũng có thể làm rối loạn tín hiệu tế bào thần kinh đủ để tim không thể đập bình thường, đưa tim vào trạng thái gọi là *rung tim* (fibrillation). Tim bị rung thì run rẩy chứ không đập, và không hiệu quả trong việc bơm máu tới các cơ quan sống còn của cơ thể. Trong mọi trường hợp, tử vong do ngạt thở và/hoặc ngừng tim chắc chắn sẽ xảy ra nếu có một dòng điện đủ mạnh chạy qua cơ thể. Trớ trêu thay, nhân viên y tế lại dùng một cú giật dòng điện mạnh đặt ngang ngực nạn nhân để ”khởi động lại” (”jump start”) một quả tim đang rung trở về nhịp đập bình thường.

Chi tiết cuối đó dẫn ta tới một mối nguy khác của điện giật, mối nguy này đặc thù cho hệ thống điện công cộng. Dù phần học ban đầu về mạch điện của ta sẽ tập trung gần như hoàn toàn vào DC (Direct Current, tức điện di chuyển theo một chiều liên tục trong mạch), các hệ thống điện hiện đại dùng dòng điện xoay chiều, hay AC. Các lý do kỹ thuật cho việc ưa chuộng AC hơn DC trong hệ thống điện không liên quan tới thảo luận này, nhưng các mối nguy đặc thù của mỗi loại điện năng lại rất quan trọng đối với chủ đề an toàn.

> AC ảnh hưởng tới cơ thể thế nào phụ thuộc phần lớn vào tần số. AC tần số thấp (Low-frequency) (50- tới 60-Hz) được dùng trong các hộ gia đình ở Mỹ (60 Hz) và châu Âu (50 Hz); nó có thể nguy hiểm hơn AC tần số cao (high-frequency) và nguy hiểm gấp 3 tới 5 lần so với DC cùng điện áp và cường độ dòng điện. AC tần số thấp (Low-frequency) gây co cơ kéo dài (co cứng, tetany), có thể làm bàn tay dính chặt vào nguồn dòng điện, kéo dài thời gian tiếp xúc. DC thường gây ra một lần co giật duy nhất, lần co này thường đẩy nạn nhân ra khỏi nguồn dòng điện. [1]

Bản chất xoay chiều của AC có xu hướng mạnh hơn trong việc đẩy các neuron tạo nhịp của tim vào trạng thái rung tim, trong khi DC có xu hướng chỉ làm tim đứng yên. Một khi dòng điện giật đã ngừng, một quả tim bị ”đông cứng” có cơ hội lấy lại nhịp đập bình thường cao hơn một quả tim đang rung. Đây là lý do thiết bị ”khử rung tim” (”defibrillating”) mà nhân viên cấp cứu dùng có tác dụng: cú giật dòng điện do máy khử rung cung cấp là DC, nó làm ngừng rung tim và cho tim cơ hội hồi phục.

Trong cả hai trường hợp, dòng điện đủ lớn để gây ra cử động cơ không tự chủ đều nguy hiểm và phải tránh bằng mọi giá. Trong mục tiếp theo, ta sẽ xem các dòng điện như vậy thường đi vào và đi ra khỏi cơ thể thế nào, và xem xét các biện pháp phòng ngừa những tình huống như vậy.

- **ÔN TẬP:**
- Dòng điện có khả năng gây bỏng sâu và nặng trong cơ thể do power tiêu tán trên điện trở của cơ thể.
- *Tetanus* (co cứng cơ) là trạng thái các cơ co lại không tự chủ do dòng điện bên ngoài đi qua cơ thể. Khi sự co không tự chủ của các cơ điều khiển ngón tay khiến nạn nhân không thể buông một conductor có điện, người ta nói nạn nhân bị ”dính chặt vào mạch” (”froze on the circuit”).
- Cơ hoành (phổi) và cơ tim cũng bị dòng điện ảnh hưởng tương tự. Ngay cả những dòng điện quá nhỏ để gây co cứng cơ cũng có thể đủ mạnh để gây nhiễu các neuron tạo nhịp của tim, khiến tim run rẩy thay vì đập mạnh.
- Dòng điện một chiều (DC) dễ gây co cứng cơ hơn dòng điện xoay chiều (AC), khiến DC dễ làm nạn nhân ”dính chặt” hơn trong một tình huống điện giật. Tuy nhiên, AC dễ làm tim nạn nhân bị rung hơn, đây là một tình trạng nguy hiểm hơn đối với nạn nhân sau khi dòng điện giật đã ngừng.

## 3.3 Đường đi của dòng điện giật

Như ta đã học, điện cần một đường hoàn chỉnh (mạch) để chảy liên tục. Đây là lý do cú giật do tĩnh điện chỉ là một cú giật thoáng qua: dòng electron tất yếu chỉ diễn ra ngắn ngủi khi điện tích tĩnh được cân bằng giữa hai vật. Những cú giật có thời gian tự giới hạn (self-limited) như thế này hiếm khi nguy hiểm.

Nếu không có hai điểm tiếp xúc trên cơ thể để dòng điện lần lượt đi vào và đi ra, sẽ không có nguy cơ bị điện giật. Đây là lý do chim có thể đậu an toàn trên đường dây điện cao áp (high-voltage) mà không bị điện giật: chúng chỉ tiếp xúc với mạch tại một điểm.

![](images/p090_1.png)

Để electron chảy qua một conductor, phải có điện áp để thúc đẩy chúng. Điện áp, như bạn hẳn còn nhớ, *luôn mang tính tương đối giữa hai điểm*. Không có cái gọi là điện áp ”trên” hay ”tại” một điểm duy nhất trong mạch, và vì thế con chim chạm vào một điểm duy nhất trong mạch trên không có điện áp nào đặt lên cơ thể để tạo ra dòng điện qua nó. Đúng vậy, dù chúng đậu bằng *hai* chân, cả hai chân đều chạm vào cùng một dây, khiến chúng *chung về điện*. Về mặt điện, cả hai chân của chim chạm vào cùng một điểm, do đó không có điện áp giữa chúng để thúc đẩy dòng điện qua cơ thể chim.

Điều này có thể khiến người ta tin rằng không thể bị điện giật nếu chỉ chạm vào một dây duy nhất. Giống như chim, nếu ta đảm bảo mỗi lần chỉ chạm vào một dây, ta sẽ an toàn, đúng không? Không may, điều đó không đúng. Khác với chim, con người thường đứng trên mặt đất khi chạm vào một dây ”có điện”. Nhiều khi, một phía của hệ thống điện được cố ý nối với earth ground (đất), nên người chạm vào một dây duy nhất thực ra đang tạo tiếp xúc giữa hai điểm trong mạch (dây và earth ground):

![](images/p091_1.png)

Ký hiệu ground là bộ ba vạch ngang có độ rộng giảm dần đặt ở góc dưới bên trái (lower-left) của mạch trong hình, và cả ở chân người đang bị điện giật. Trong thực tế, ground của hệ thống điện gồm một loại conductor kim loại nào đó chôn sâu dưới đất để tiếp xúc tối đa với đất. Conductor đó được nối về điện với một điểm nối thích hợp trên mạch bằng dây dày. Kết nối ground của nạn nhân là qua bàn chân, đang chạm vào đất.

Tới đây, người học thường nảy ra một vài câu hỏi:

- Nếu sự có mặt của một điểm ground trong mạch tạo ra một điểm tiếp xúc dễ dàng khiến ai đó bị điện giật, tại sao lại có nó trong mạch? Chẳng phải một mạch không có ground (ground-less) sẽ an toàn hơn sao?
- Người bị điện giật có lẽ không đi chân trần (bare-footed). Nếu cao su và vải là vật liệu cách điện, vậy tại sao giày của họ không bảo vệ họ bằng cách ngăn không cho mạch hình thành?
- *Đất* có thể là một conductor tốt đến mức nào? Nếu bạn có thể bị điện giật do dòng điện qua đất, sao không dùng đất làm conductor trong các mạch điện lực?

Để trả lời câu hỏi thứ nhất, sự có mặt của một điểm ”nối đất” (”grounding”) có chủ ý trong mạch điện nhằm đảm bảo rằng một phía của mạch *là* an toàn khi tiếp xúc. Hãy để ý rằng nếu nạn nhân trong sơ đồ trên chạm vào phía dưới của resistor, sẽ không có gì xảy ra dù chân họ vẫn chạm đất:

![](images/p092_1.png)

Vì phía dưới của mạch được nối chắc chắn với ground qua điểm nối đất ở góc dưới bên trái (lower-left) của mạch, conductor phía dưới của mạch trở nên *chung về điện* với earth ground. Vì không thể có điện áp giữa các điểm chung về điện, sẽ không có điện áp nào đặt lên người chạm vào dây phía dưới, và họ sẽ không bị điện giật. Cũng vì lý do đó, dây nối mạch với cọc/tấm nối đất thường để trần (không có lớp cách điện), để bất kỳ vật kim loại nào nó cọ vào cũng sẽ chung về điện với đất tương tự.

Nối đất mạch đảm bảo rằng ít nhất một điểm trong mạch sẽ an toàn khi chạm vào. Nhưng nếu để mạch hoàn toàn không nối đất thì sao? Chẳng phải điều đó sẽ khiến bất kỳ ai chạm vào chỉ một dây cũng an toàn như con chim đậu trên chỉ một dây sao? Về lý tưởng thì đúng. Về thực tế thì không. Hãy quan sát điều gì xảy ra khi hoàn toàn không có ground:

![](images/p092_2.png)

Dù chân người đó vẫn chạm đất, bất kỳ điểm đơn lẻ nào trong mạch cũng sẽ an toàn khi chạm vào. Vì không có đường hoàn chỉnh (mạch) nào được tạo thành qua cơ thể người từ phía dưới của nguồn điện áp lên phía trên, không có cách nào để dòng điện hình thành qua người đó. Tuy nhiên, mọi thứ có thể thay đổi khi có một điểm chạm đất ngẫu nhiên, như một cành cây chạm vào đường dây điện và tạo kết nối với earth ground:

![](images/p093_1.png)

Một kết nối ngẫu nhiên như vậy giữa một conductor của hệ thống điện và đất (ground) được gọi là *ground fault* (sự cố chạm đất). Ground fault có thể do nhiều nguyên nhân, bao gồm bụi bẩn tích tụ trên các sứ cách điện của đường dây điện (khi trời mưa tạo ra một đường nước bẩn (dirty-water) cho dòng điện đi từ conductor sang cột điện, rồi xuống đất), nước ngầm thấm vào các conductor của đường dây điện chôn ngầm, và chim đậu trên đường dây điện, dùng cánh bắc cầu giữa dây và cột. Với nhiều nguyên nhân gây ground fault như vậy, chúng thường khó dự đoán. Trong trường hợp cây cối, không ai có thể đảm bảo cành cây có thể chạm vào *dây nào*. Nếu một cái cây cọ vào dây phía trên trong mạch, nó sẽ khiến dây phía trên an toàn khi chạm và dây phía dưới trở nên nguy hiểm – đúng ngược lại với tình huống trước khi cây chạm vào dây phía dưới:

![](images/p094_1.png)

Khi một cành cây chạm vào dây phía trên, dây đó trở thành conductor được nối đất trong mạch, chung về điện với earth ground. Do đó, không có điện áp giữa dây đó và ground, nhưng có toàn bộ điện áp (cao) giữa dây phía dưới và ground. Như đã đề cập, cành cây chỉ là một nguồn tiềm năng gây ground fault trong hệ thống điện. Hãy xét một hệ thống điện không nối đất, không có cây nào chạm vào, nhưng lần này có *hai* người, mỗi người chạm vào một dây:

![](images/p094_2.png)

Khi mỗi người đứng trên mặt đất, chạm vào các điểm khác nhau trong mạch, một đường cho dòng điện giật được tạo thành qua một người, qua đất, và qua người kia. Dù mỗi người đều nghĩ mình an toàn vì chỉ chạm vào một điểm trong mạch, hành động kết hợp của họ tạo ra một tình huống chết người. Thực chất, một người đóng vai trò ground fault khiến người kia gặp nguy hiểm. Đây chính là lý do các hệ thống điện không nối đất nguy hiểm: điện áp giữa bất kỳ điểm nào trong mạch và ground (đất) là không thể dự đoán, vì một ground fault có thể xuất hiện tại bất kỳ điểm nào trong mạch vào bất kỳ lúc nào. Nhân vật duy nhất được đảm bảo an toàn trong các tình huống này là con chim, vì nó hoàn toàn không có kết nối nào với earth ground! Bằng cách nối chắc chắn một điểm được chỉ định trong mạch với earth ground (”nối đất” mạch), ít nhất có thể đảm bảo an toàn tại một điểm đó. Như vậy đảm bảo an toàn hơn so với hoàn toàn không có kết nối ground.

Để trả lời câu hỏi thứ hai, giày đế cao su (rubber-soled) quả thực *có* tạo ra một mức cách điện nào đó giúp bảo vệ người đi khỏi việc dẫn dòng điện giật qua bàn chân. Tuy nhiên, phần lớn các kiểu giày thông thường không được thiết kế để ”an toàn” về điện, đế của chúng quá mỏng và không đúng chất liệu. Ngoài ra, bất kỳ độ ẩm, bụi bẩn hay muối dẫn điện nào từ mồ hôi trên bề mặt hoặc thấm qua đế giày cũng sẽ làm suy giảm chút giá trị cách điện ít ỏi mà đôi giày vốn có. Có những loại giày được làm riêng cho công việc điện nguy hiểm, cũng như những tấm thảm cao su dày để đứng lên khi làm việc với mạch có điện, nhưng những trang bị đặc biệt này phải ở trong tình trạng hoàn toàn sạch, khô thì mới hiệu quả. Chỉ cần nói rằng giày dép thông thường không đủ để đảm bảo bảo vệ khỏi điện giật từ hệ thống điện.

Nghiên cứu về điện trở tiếp xúc giữa các bộ phận cơ thể người và các điểm tiếp xúc (như mặt đất) cho thấy một dải số liệu rộng (xem cuối chương để biết thông tin về nguồn của dữ liệu này):

- Tiếp xúc bằng tay hoặc chân, cách điện bằng cao su: điển hình 20 MΩ.
- Tiếp xúc bằng chân qua đế giày da (khô): 100 kΩ tới 500 kΩ
- Tiếp xúc bằng chân qua đế giày da (ướt): 5 kΩ tới 20 kΩ

Như bạn thấy, không chỉ cao su là vật liệu cách điện tốt hơn nhiều so với da, mà sự có mặt của nước trong một chất xốp như da còn làm giảm điện trở *rất nhiều*.

Để trả lời câu hỏi thứ ba, đất không phải là conductor tốt lắm (ít nhất là khi khô!). Nó là conductor quá kém để duy trì dòng điện liên tục cấp nguồn cho một load. Tuy nhiên, như ta sẽ thấy ở mục tiếp theo, chỉ cần rất ít dòng điện là đủ để làm bị thương hoặc giết chết một con người, nên ngay cả độ dẫn điện kém của đất cũng đủ để tạo ra đường cho dòng điện chết người khi có đủ điện áp, như thường thấy trong các hệ thống điện.

Một số bề mặt nền đất cách điện tốt hơn các bề mặt khác. Ví dụ, nhựa đường, vốn có gốc dầu (oil-based), có điện trở lớn hơn nhiều so với phần lớn các dạng đất hoặc đá. Ngược lại, bê tông có xu hướng có điện trở khá thấp do hàm lượng nước và chất điện phân (hoá chất dẫn điện) vốn có của nó.

- **ÔN TẬP:**
- Điện giật chỉ có thể xảy ra khi có tiếp xúc giữa hai điểm của một mạch; khi điện áp được đặt lên cơ thể nạn nhân.
- Các mạch điện lực thường có một điểm được chỉ định ”nối đất”: được nối chắc chắn với các cọc hoặc tấm kim loại chôn dưới đất để đảm bảo một phía của mạch luôn ở thế ground (điện áp bằng không giữa điểm đó và earth ground).
- *Ground fault* (sự cố chạm đất) là một kết nối ngẫu nhiên giữa một conductor của mạch và đất (ground).
- Các loại giày và thảm cách điện đặc biệt được làm ra để bảo vệ con người khỏi điện giật do dẫn điện qua đất, nhưng ngay cả những trang bị này cũng phải ở trong tình trạng sạch, khô thì mới hiệu quả. Giày dép thông thường không đủ tốt để bảo vệ khỏi điện giật bằng cách cách điện người mang với đất.
- Dù đất là conductor kém, nó vẫn có thể dẫn đủ dòng điện để làm bị thương hoặc giết chết một con người.

## 3.4 Ohm’s Law (lại nữa!)

Một câu thường nghe khi nói về an toàn điện đại loại như sau: ”*Không phải điện áp giết người, mà là dòng điện!*” Dù câu này có phần đúng, còn nhiều điều cần hiểu về nguy cơ điện giật hơn câu châm ngôn đơn giản này. Nếu điện áp không gây nguy hiểm, sẽ chẳng ai in và treo các biển báo ghi: **NGUY HIỂM – ĐIỆN ÁP CAO!**

Nguyên tắc ”dòng điện giết người” về cơ bản là đúng. Chính dòng điện làm bỏng mô, làm cứng cơ và làm tim rung. Tuy nhiên, dòng điện không tự nhiên mà có: phải có điện áp để thúc đẩy electron chảy qua nạn nhân. Cơ thể người cũng có điện trở đối với dòng điện, điều này phải được tính tới.

Lấy Ohm’s Law cho điện áp, dòng điện và điện trở, và biểu diễn nó theo dòng điện với điện áp và điện trở cho trước, ta có phương trình này:

![](images/p096_1.png)

Lượng dòng điện qua cơ thể bằng lượng điện áp đặt giữa hai điểm trên cơ thể đó, chia cho điện trở mà cơ thể tạo ra giữa hai điểm đó. Hiển nhiên, càng có nhiều điện áp để làm electron chảy, chúng càng dễ chảy qua bất kỳ lượng điện trở cho trước nào. Vì thế mới có sự nguy hiểm của điện áp cao: điện áp cao nghĩa là có khả năng có lượng dòng điện lớn qua cơ thể bạn, điều sẽ làm bạn bị thương hoặc chết. Ngược lại, cơ thể càng có điện trở lớn đối với dòng điện, electron càng chảy chậm với bất kỳ lượng điện áp cho trước nào. Chính xác bao nhiêu điện áp là nguy hiểm phụ thuộc vào tổng điện trở trong mạch cản trở dòng electron là bao nhiêu.

Điện trở cơ thể không phải là một đại lượng cố định. Nó thay đổi theo từng người và theo từng thời điểm. Thậm chí có một kỹ thuật đo mỡ cơ thể dựa trên phép đo điện trở giữa ngón chân và ngón tay của một người. Tỷ lệ mỡ cơ thể khác nhau tạo ra điện trở khác nhau: đó chỉ là một biến số ảnh hưởng tới điện trở của cơ thể người. Để kỹ thuật này hoạt động chính xác, người được đo phải điều chỉnh lượng nước uống trong vài giờ trước khi đo, cho thấy độ ngậm nước của cơ thể là một yếu tố khác ảnh hưởng tới điện trở của cơ thể.

Điện trở cơ thể cũng thay đổi tuỳ theo cách tiếp xúc với da: từ tay sang tay (hand-to-hand), từ tay sang chân (hand-to-foot), từ chân sang chân (foot-to-foot), từ bàn tay tới khuỷu tay (hand-to-elbow), v.v.? Mồ hôi, vốn giàu muối và khoáng chất, là một conductor điện tuyệt vời đối với một chất lỏng. Máu cũng vậy, với hàm lượng hoá chất dẫn điện cao tương tự. Do đó, việc chạm vào dây bằng bàn tay đẫm mồ hôi hay vết thương hở sẽ có điện trở đối với dòng điện nhỏ hơn nhiều so với tiếp xúc bằng làn da sạch, khô.

Đo điện trở bằng một meter nhạy, tôi đo được khoảng 1 triệu ohm điện trở (1 MΩ) giữa hai bàn tay của mình, khi kẹp các que đo (probe) kim loại của meter giữa các ngón tay. Meter chỉ điện trở nhỏ hơn khi tôi bóp chặt que đo và lớn hơn khi tôi cầm lỏng. Ngồi đây bên máy tính, gõ những dòng này, tay tôi sạch và khô. Nếu tôi đang làm việc trong một môi trường công nghiệp nóng nực, bẩn thỉu, điện trở giữa hai tay tôi có lẽ sẽ nhỏ hơn nhiều, ít cản trở dòng điện chết người hơn, và nguy cơ điện giật lớn hơn.

Nhưng bao nhiêu dòng điện thì có hại? Câu trả lời cho câu hỏi đó cũng phụ thuộc vào nhiều yếu tố. Hoá học cơ thể của từng người có ảnh hưởng đáng kể tới việc dòng điện tác động lên người đó thế nào. Một số người rất nhạy cảm với dòng điện, bị co cơ không tự chủ khi bị giật bởi tĩnh điện. Những người khác có thể tạo ra những tia lửa lớn khi phóng tĩnh điện mà hầu như không cảm thấy gì, nói gì đến bị co thắt cơ. Bất chấp những khác biệt này, các hướng dẫn gần đúng đã được xây dựng qua các thử nghiệm cho thấy chỉ cần rất ít dòng điện là đủ để gây ra tác động có hại (một lần nữa, xem cuối chương để biết thông tin về nguồn của dữ liệu này). Mọi số liệu dòng điện được cho bằng milliamp (một milliamp bằng 1/1000 amp):

```
BODILY EFFECT     DIRECT CURRENT (DC)    60 Hz AC     10 kHz AC
---------------------------------------------------------------
Slight sensation     Men = 1.0 mA         0.4 mA        7 mA
felt at hand(s)    Women = 0.6 mA         0.3 mA        5 mA
---------------------------------------------------------------
Threshold of         Men = 5.2 mA         1.1 mA       12 mA
perception         Women = 3.5 mA         0.7 mA        8 mA
---------------------------------------------------------------
Painful, but          Men = 62 mA           9 mA       55 mA
voluntary muscle    Women = 41 mA           6 mA       37 mA
control maintained
---------------------------------------------------------------
Painful, unable       Men = 76 mA          16 mA       75 mA
to let go of wires  Women = 51 mA        10.5 mA       50 mA
---------------------------------------------------------------
Severe pain,          Men = 90 mA          23 mA       94 mA
difficulty          Women = 60 mA          15 mA       63 mA
breathing
---------------------------------------------------------------
Possible heart        Men = 500 mA        100 mA
fibrillation        Women = 500 mA        100 mA
after 3 seconds
---------------------------------------------------------------
```

”Hz” là đơn vị *Hertz*, thước đo tốc độ đảo chiều của dòng điện xoay chiều, còn được gọi là *tần số* (frequency). Vậy, cột số liệu ghi ”60 Hz AC” chỉ dòng điện đảo chiều với tần số 60 chu kỳ (1 chu kỳ = khoảng thời gian electron chảy theo một chiều, rồi theo chiều kia) mỗi giây. Cột cuối, ghi ”10 kHz AC,” chỉ dòng điện xoay chiều hoàn thành mười nghìn (10,000) chu kỳ qua lại (back-and-forth) trong mỗi giây.

Hãy nhớ rằng các số liệu này chỉ gần đúng, vì những người có hoá học cơ thể khác nhau có thể phản ứng khác nhau. Có ý kiến cho rằng một dòng điện xuyên ngực (across-the-chest) chỉ 17 milliamp AC là đủ để gây rung tim ở người trong một số điều kiện nhất định. Phần lớn dữ liệu của ta về rung tim do kích thích đến từ thử nghiệm trên động vật. Hiển nhiên, việc thực hiện các thử nghiệm gây rung thất trên người là không thực tế, nên dữ liệu có được còn sơ sài. À, và trong trường hợp bạn thắc mắc, tôi không hiểu tại sao phụ nữ lại có xu hướng nhạy cảm với dòng điện hơn nam giới!

Giả sử tôi đặt hai tay lên các cực của một nguồn điện áp AC 60 Hz (60 chu kỳ, hay 60 lần đảo chiều qua lại (back-and-forth), mỗi giây). Với tình trạng da sạch, khô này, cần bao nhiêu điện áp để tạo ra dòng điện 20 milliamp (đủ để khiến tôi không thể buông nguồn điện áp ra)? Ta có thể dùng Ohm’s Law (E=IR) để xác định điều này:

E = IR

E = (20 mA)(1 MΩ)

E = 20,000 volt, tức 20 kV

Hãy nhớ rằng đây là tình huống ”tốt nhất” (da sạch, khô) xét về mặt an toàn điện, và con số điện áp này là lượng cần thiết để gây co cứng cơ. Cần ít hơn nhiều để gây ra một cú giật đau đớn! Cũng hãy nhớ rằng tác động sinh lý của một lượng dòng điện cụ thể có thể khác nhau đáng kể giữa người này với người khác, và các phép tính này *chỉ là ước lượng sơ bộ*.

Khi rảy nước lên ngón tay để mô phỏng mồ hôi, tôi đo được điện trở từ tay sang tay (hand-to-hand) chỉ 17,000 ohm (17 kΩ). Hãy nhớ đây chỉ là khi một ngón tay của mỗi bàn tay chạm vào một sợi dây kim loại mảnh. Tính lại điện áp cần để gây ra dòng điện 20 milliamp, ta được con số này:

E = IR

E = (20 mA)(17 kΩ)

E = 340 volt

Trong điều kiện thực tế này, chỉ cần một thế 340 volt từ tay này sang tay kia của tôi là đủ để gây ra dòng điện 20 milliamp. Tuy nhiên, vẫn có thể bị một cú giật chết người với điện áp nhỏ hơn thế. Nếu điện trở cơ thể thấp hơn nhiều, thêm vào đó là tiếp xúc qua một chiếc nhẫn (một vòng vàng ôm quanh ngón tay tạo ra một điểm tiếp xúc *tuyệt vời* cho điện giật) hoặc tiếp xúc toàn bộ với một vật kim loại lớn như một ống kim loại hay tay cầm kim loại của một dụng cụ, điện trở cơ thể có thể giảm xuống thấp tới 1,000 ohm (1 kΩ), khiến một điện áp còn thấp hơn nữa cũng có thể gây nguy hiểm:

E = IR E = (20 mA)(1 kΩ)

E = 20 volt

Hãy để ý rằng trong điều kiện này, 20 volt là đủ để tạo ra dòng điện 20 milliamp qua một người: đủ để gây co cứng cơ. Hãy nhớ rằng, có ý kiến cho rằng một dòng điện chỉ 17 milliamp có thể gây rung thất (tim). Với điện trở từ tay sang tay (hand-to-hand) 1000 Ω, chỉ cần 17 volt là đủ để tạo ra tình trạng nguy hiểm này:

E = IR

E = (17 mA)(1 kΩ)

E = 17 volt

Mười bảy volt không phải là nhiều đối với các hệ thống điện. Đành rằng đây là một tình huống ”xấu nhất” (”worst-case”) với điện áp AC 60 Hz và độ dẫn điện cơ thể rất tốt, nhưng nó cho thấy một điện áp nhỏ đến mức nào cũng có thể gây ra mối đe doạ nghiêm trọng trong một số điều kiện nhất định.

Các điều kiện cần để tạo ra điện trở cơ thể 1,000 Ω cũng không nhất thiết phải cực đoan như đã trình bày (da đẫm mồ hôi, tiếp xúc qua nhẫn vàng). Điện trở cơ thể có thể giảm khi có điện áp đặt vào (đặc biệt nếu co cứng cơ khiến nạn nhân nắm chặt conductor hơn), nên với điện áp không đổi, cú giật có thể tăng mức độ nghiêm trọng sau lần tiếp xúc ban đầu. Thứ bắt đầu là một cú giật nhẹ – chỉ đủ để làm nạn nhân ”dính chặt” không thể buông ra – có thể leo thang thành thứ đủ nghiêm trọng để giết chết họ khi điện trở cơ thể giảm và dòng điện tăng tương ứng.

Nghiên cứu đã đưa ra một bộ số liệu gần đúng về điện trở của các điểm tiếp xúc trên cơ thể người trong các điều kiện khác nhau (xem cuối chương để biết thông tin về nguồn của dữ liệu này):

- Dây chạm bằng ngón tay: 40,000 Ω tới 1,000,000 Ω khi khô, 4,000 Ω tới 15,000 Ω khi ướt.
- Dây nắm bằng bàn tay: 15,000 Ω tới 50,000 Ω khi khô, 3,000 Ω tới 5,000 Ω khi ướt.
- Kìm kim loại cầm bằng tay: 5,000 Ω tới 10,000 Ω khi khô, 1,000 Ω tới 3,000 Ω khi ướt.
- Tiếp xúc bằng lòng bàn tay: 3,000 Ω tới 8,000 Ω khi khô, 1,000 Ω tới 2,000 Ω khi ướt.
- Ống kim loại 1.5 inch nắm bằng một tay: 1,000 Ω tới 3,000 Ω khi khô, 500 Ω tới 1,500 Ω khi ướt.
- Ống kim loại 1.5 inch nắm bằng hai tay: 500 Ω tới 1,500 Ω khi khô, 250 Ω tới 750 Ω khi ướt.
- Bàn tay nhúng trong chất lỏng dẫn điện: 200 Ω tới 500 Ω.
- Bàn chân nhúng trong chất lỏng dẫn điện: 100 Ω tới 300 Ω.

Hãy để ý các giá trị điện trở của hai trường hợp liên quan tới ống kim loại 1.5 inch. Điện trở đo được khi hai tay nắm ống đúng bằng một nửa (one-half) điện trở khi một tay nắm ống.

![](images/p100_1.png)

Với hai tay, diện tích tiếp xúc của cơ thể lớn gấp đôi so với một tay. Đây là một bài học quan trọng cần nắm: điện trở giữa bất kỳ hai vật tiếp xúc nào giảm khi diện tích tiếp xúc tăng, khi mọi yếu tố khác như nhau. Với hai tay nắm ống, electron có hai đường *song song* để chảy từ ống vào cơ thể (hoặc ngược lại, vice-versa).

![](images/p100_2.png)

Như ta sẽ thấy ở một chương sau, các đường mạch *song song* luôn cho điện trở tổng nhỏ hơn bất kỳ đường đơn lẻ nào xét riêng.

Trong công nghiệp, 30 volt thường được coi là giá trị ngưỡng thận trọng cho điện áp nguy hiểm. Người cẩn thận nên coi mọi điện áp trên 30 volt là đe doạ, không dựa vào điện trở cơ thể bình thường để bảo vệ khỏi điện giật. Dù vậy, việc giữ tay sạch và khô, và tháo hết trang sức kim loại khi làm việc quanh điện vẫn là ý tưởng rất hay. Ngay cả quanh các điện áp thấp hơn, trang sức kim loại cũng có thể gây nguy hiểm vì dẫn đủ dòng điện để làm bỏng da nếu chạm vào giữa hai điểm của mạch. Đặc biệt, nhẫn kim loại đã gây bỏng không ít ngón tay khi bắc cầu giữa các điểm trong một mạch điện áp thấp, dòng điện cao (low-voltage, high-current).

Ngoài ra, các điện áp thấp hơn 30 cũng có thể nguy hiểm nếu chúng đủ để gây ra cảm giác khó chịu, điều có thể khiến bạn giật nảy người và vô tình chạm vào một điện áp cao hơn hay một mối nguy nào khác. Tôi nhớ có lần làm việc với một chiếc ô tô vào một ngày hè nóng nực. Tôi mặc quần đùi, chân trần chạm vào cản xe mạ chrome khi tôi siết các mối nối pin. Khi tôi chạm cờ lê kim loại vào phía dương (không nối đất) của pin 12 volt, tôi cảm thấy tê rần tại điểm chân chạm vào cản xe. Sự kết hợp giữa tiếp xúc chắc chắn với kim loại và làn da đẫm mồ hôi khiến tôi có thể cảm thấy điện giật chỉ với 12 volt thế điện.

May mắn là không có gì tệ xảy ra, nhưng nếu động cơ đang chạy và tôi cảm thấy cú giật ở tay thay vì ở chân, tôi có thể đã giật tay theo phản xạ vào đường quay của quạt, hoặc làm rơi cờ lê kim loại bắc ngang hai cực pin (tạo ra lượng dòng điện *lớn* qua cờ lê kèm theo rất nhiều tia lửa). Điều này minh hoạ một bài học quan trọng khác về an toàn điện: chính dòng điện có thể là nguyên nhân gián tiếp gây thương tích bằng cách khiến bạn giật mình hoặc co giật các bộ phận cơ thể vào chỗ nguy hiểm.

Đường đi của dòng điện qua cơ thể người ảnh hưởng tới mức độ nguy hại của nó. Dòng điện sẽ ảnh hưởng tới bất kỳ cơ nào trên đường đi của nó, và vì cơ tim và cơ phổi (cơ hoành) có lẽ là quan trọng nhất cho sự sống còn, các đường giật đi xuyên qua ngực là nguy hiểm nhất. Điều này khiến đường dòng điện giật từ tay sang tay (hand-to-hand) là một kiểu gây thương tích và tử vong rất dễ xảy ra.

Để đề phòng tình huống như vậy, nên chỉ dùng một tay khi làm việc với các mạch có điện ở điện áp nguy hiểm, cho tay kia vào túi để không vô tình chạm vào thứ gì. Tất nhiên, làm việc với mạch khi nó không được cấp điện *luôn luôn* an toàn hơn, nhưng điều này không phải lúc nào cũng thực tế hay khả thi. Với công việc làm bằng một tay (one-handed), tay phải thường được ưu tiên hơn tay trái vì hai lý do: phần lớn mọi người thuận tay phải (right-handed) (do đó phối hợp tốt hơn khi làm việc), và tim thường nằm lệch về bên trái so với giữa khoang ngực.

Với những người thuận tay trái (left-handed), lời khuyên này có thể không phải là tốt nhất. Nếu người đó phối hợp tay phải không đủ tốt, họ có thể tự đặt mình vào nguy hiểm lớn hơn khi dùng tay mà họ kém thoải mái nhất, dù dòng điện giật qua tay đó có thể gây nguy hiểm cho tim hơn. Mức nguy hiểm tương đối giữa bị giật qua tay này hay tay kia có lẽ nhỏ hơn mức nguy hiểm khi làm việc với sự phối hợp kém tối ưu, nên việc chọn làm việc bằng tay nào tốt nhất là để mỗi người tự quyết.

Biện pháp bảo vệ tốt nhất khỏi điện giật từ một mạch có điện là điện trở, và có thể thêm điện trở cho cơ thể bằng cách dùng dụng cụ cách điện, găng tay, ủng và các trang bị khác. Dòng điện trong mạch là hàm của điện áp có sẵn chia cho *tổng* điện trở trên đường đi của dòng chảy. Như ta sẽ tìm hiểu chi tiết hơn ở phần sau của cuốn sách này, các điện trở có tác dụng cộng dồn khi chúng xếp chồng lên nhau sao cho chỉ có một đường cho electron chảy:

![](images/p101_1.png)

Giờ ta sẽ xem một mạch tương đương cho một người đeo găng tay và đi ủng cách điện:

![](images/p102_1.png)

Vì dòng điện phải đi qua ủng *và* cơ thể *và* găng tay để hoàn thành mạch trở về pin, tổng kết hợp (*tổng*) của các điện trở này cản trở dòng electron ở mức lớn hơn bất kỳ điện trở nào xét riêng lẻ.

An toàn là một trong những lý do dây điện thường được bọc lớp cách điện bằng nhựa hoặc cao su: để tăng mạnh lượng điện trở giữa conductor và bất kỳ ai hay bất kỳ thứ gì có thể chạm vào nó. Không may, việc bọc các conductor của đường dây điện bằng đủ lớp cách điện để đảm bảo an toàn khi vô tình chạm phải sẽ đắt đến mức không thể chấp nhận, nên an toàn được duy trì bằng cách đặt các đường dây đó đủ xa tầm với để không ai có thể vô tình chạm vào.

- **ÔN TẬP:**
- Tác hại đối với cơ thể là hàm của lượng dòng điện giật. Điện áp càng cao càng cho phép tạo ra dòng điện cao hơn, nguy hiểm hơn. Điện trở cản trở dòng điện, khiến điện trở cao trở thành một biện pháp bảo vệ tốt khỏi điện giật.
- Mọi điện áp trên 30 nói chung được coi là có khả năng gây ra dòng điện giật nguy hiểm.
- Đeo trang sức kim loại chắc chắn là điều không nên khi làm việc quanh mạch điện. Nhẫn, dây đồng hồ, dây chuyền, vòng tay và các đồ trang sức tương tự tạo tiếp xúc điện rất tốt với cơ thể bạn, và bản thân chúng có thể dẫn đủ dòng điện để gây bỏng da, ngay cả với điện áp thấp.
- Điện áp thấp vẫn có thể nguy hiểm ngay cả khi chúng quá thấp để trực tiếp gây thương tích do điện giật. Chúng có thể đủ để làm nạn nhân giật mình, khiến họ giật lùi lại và chạm vào thứ gì đó nguy hiểm hơn ở gần đó.
- Khi cần làm việc với một mạch ”có điện”, tốt nhất là làm bằng một tay để tránh một đường dòng điện giật chết người từ tay sang tay (hand-to-hand) (qua ngực).

## 3.5 Thực hành an toàn

Nếu có thể, hãy ngắt điện của mạch trước khi làm bất kỳ việc gì trên nó. Bạn phải cô lập mọi nguồn năng lượng có hại trước khi một hệ thống có thể được coi là an toàn để làm việc. Trong công nghiệp, việc cô lập một mạch, thiết bị hay hệ thống ở trạng thái này thường được gọi là đưa nó vào *Trạng thái Năng lượng Bằng không* (Zero Energy State). Tất nhiên, trọng tâm của bài học này là an toàn điện. Tuy nhiên, nhiều nguyên tắc này cũng áp dụng cho các hệ thống không dùng điện (non-electrical).

Cô lập một thứ ở Zero Energy State nghĩa là loại bỏ khỏi nó mọi dạng thế năng hay năng lượng tích trữ, bao gồm nhưng không giới hạn ở:

- Điện áp nguy hiểm
- Áp lực lò xo
- Áp suất thuỷ lực (chất lỏng)
- Áp suất khí nén (không khí)
- Vật nặng treo lơ lửng
- Năng lượng hoá học (chất dễ cháy hoặc các chất phản ứng khác)
- Năng lượng hạt nhân (chất phóng xạ hoặc chất phân hạch)

Điện áp, do chính bản chất của nó, là một biểu hiện của thế năng. Trong chương đầu, tôi thậm chí đã dùng chất lỏng ở trên cao làm phép so sánh cho thế năng của điện áp, có khả năng (tiềm năng) tạo ra dòng điện (dòng chảy), nhưng không nhất thiết hiện thực hoá tiềm năng đó cho tới khi một đường thích hợp cho dòng chảy được thiết lập, và sức cản dòng chảy được vượt qua. Một cặp dây có điện áp cao giữa chúng trông hay nghe đều không có vẻ nguy hiểm, dù chúng chứa đủ thế năng giữa chúng để đẩy một lượng dòng điện chết người qua cơ thể bạn. Dù điện áp đó hiện không làm gì, nó có tiềm năng làm, và tiềm năng đó phải được trung hoà trước khi việc chạm vật lý vào các dây đó là an toàn.

Mọi mạch được thiết kế đúng cách đều có cơ cấu switch ”cách ly” (”disconnect”) để cô lập điện áp khỏi mạch. Đôi khi các ”disconnect” này đảm nhận hai mục đích là tự động mở khi quá dòng, khi đó ta gọi chúng là ”circuit breaker” (cầu dao tự động). Những lúc khác, các switch cách ly chỉ là những thiết bị vận hành hoàn toàn bằng tay (manually-operated) không có chức năng tự động. Trong cả hai trường hợp, chúng có ở đó để bảo vệ bạn và phải được dùng đúng cách. Xin lưu ý rằng thiết bị cách ly phải tách riêng với switch thường dùng để bật và tắt thiết bị. Nó là một switch an toàn, chỉ được dùng để cô lập hệ thống ở Zero Energy State:

![](images/p103_1.png)

Khi disconnect switch ở vị trí ”mở” như hình (không thông mạch), mạch bị đứt và sẽ không có dòng điện. Sẽ có điện áp bằng không trên load, và toàn bộ điện áp của nguồn sẽ rơi trên các tiếp điểm hở của disconnect switch. Hãy để ý rằng không cần disconnect switch ở conductor phía dưới của mạch. Vì phía đó của mạch được nối chắc chắn với đất (ground), nó chung về điện với đất và tốt nhất là để nguyên như vậy. Để an toàn tối đa cho nhân viên làm việc trên load của mạch này, có thể tạo một kết nối ground tạm thời ở phía trên của load, để đảm bảo không bao giờ có điện áp nào có thể rơi trên load:

![](images/p104_1.png)

Với kết nối ground tạm thời đã lắp, cả hai phía của dây load đều được nối với ground, đảm bảo Zero Energy State tại load.

Vì kết nối ground ở cả hai phía của load tương đương về điện với việc nối tắt (short-circuiting) qua load bằng một sợi dây, đó là một cách khác để đạt được cùng mục tiêu an toàn tối đa:

![](images/p104_2.png)

Dù theo cách nào, cả hai phía của load sẽ chung về điện với đất, không cho phép có điện áp (thế năng) giữa bất kỳ phía nào của load và nền đất người ta đứng. Kỹ thuật nối đất tạm thời các conductor trong một hệ thống điện đã ngắt điện (de-energized) này rất phổ biến trong công việc bảo trì trên các hệ thống phân phối điện cao áp.

Một lợi ích nữa của biện pháp phòng ngừa này là bảo vệ khỏi khả năng disconnect switch bị đóng (bật ”on” để sự thông mạch được thiết lập) trong khi người ta vẫn đang chạm vào load. Dây tạm thời nối qua load sẽ tạo ra ngắn mạch (short-circuit) khi disconnect switch được đóng, lập tức làm nhảy bất kỳ thiết bị bảo vệ quá dòng nào (circuit breaker hay fuse) trong mạch, thiết bị này sẽ ngắt điện trở lại. Disconnect switch rất có thể bị hư hại nếu điều này xảy ra, nhưng những người làm việc tại load vẫn được giữ an toàn.

Ở đây nên nhắc rằng các thiết bị quá dòng không nhằm bảo vệ khỏi điện giật. Đúng hơn, chúng tồn tại chỉ để bảo vệ conductor khỏi quá nhiệt do dòng điện quá mức. Các dây nối tắt tạm thời vừa mô tả quả thực sẽ làm mọi thiết bị quá dòng trong mạch ”nhảy” nếu disconnect switch bị đóng, nhưng hãy nhận thức rằng bảo vệ khỏi điện giật không phải là chức năng dự kiến của các thiết bị đó. Chức năng chính của chúng chỉ được tận dụng cho mục đích bảo vệ người làm việc khi có dây nối tắt.

Vì hiển nhiên việc có thể khoá mọi thiết bị cách ly ở vị trí mở (off) và đảm bảo chúng giữ nguyên như vậy trong khi đang làm việc trên mạch là quan trọng, cần thiết lập một hệ thống an toàn có cấu trúc. Hệ thống như vậy được dùng phổ biến trong công nghiệp và được gọi là *Lock-out/Tag-out* (khoá và treo thẻ).

Một quy trình lock-out/tag-out hoạt động như sau: mọi cá nhân làm việc trên một mạch đã cô lập đều có ổ khoá móc hoặc khoá số riêng, họ khoá vào cần điều khiển của thiết bị cách ly trước khi làm việc trên hệ thống. Ngoài ra, họ phải điền và ký vào một thẻ treo trên ổ khoá của mình, mô tả bản chất và thời gian của công việc họ định thực hiện trên hệ thống. Nếu có nhiều nguồn năng lượng cần ”khoá” (nhiều disconnect, cả nguồn năng lượng điện và cơ cần cô lập, v.v.), người làm việc phải dùng bao nhiêu ổ khoá của mình tuỳ theo cần thiết để cô lập nguồn khỏi hệ thống trước khi bắt đầu làm việc. Bằng cách này, hệ thống được duy trì ở Zero Energy State cho tới khi chiếc khoá cuối cùng được tháo khỏi mọi thiết bị cách ly và ngắt, và điều đó có nghĩa là tới người làm việc cuối cùng cũng đồng ý bằng cách tháo khoá của chính mình. Nếu có quyết định cấp điện lại (re-energize) cho hệ thống và (các) khoá của một người vẫn còn đó sau khi mọi người có mặt đã tháo khoá của họ, (các) thẻ sẽ cho thấy người đó là ai và họ đang làm gì.

Ngay cả khi đã có một chương trình an toàn lock-out/tag-out tốt, vẫn cần sự cẩn trọng và các biện pháp phòng ngừa theo lẽ thường (common-sense). Điều này đặc biệt đúng trong môi trường công nghiệp nơi có thể có nhiều người cùng làm việc trên một thiết bị hay hệ thống cùng lúc. Một số người trong đó có thể không biết về quy trình lock-out/tag-out đúng, hoặc biết nhưng quá chủ quan để tuân theo. Đừng cho rằng mọi người đều đã tuân theo các quy tắc an toàn!

Sau khi một hệ thống điện đã được khoá và treo thẻ bằng khoá riêng của bạn, bạn phải kiểm tra lại (double-check) để xem điện áp có thực sự đã được cô lập về trạng thái bằng không hay chưa. Một cách để kiểm tra là xem máy (hoặc bất cứ thứ gì đang được làm việc) có khởi động hay không nếu switch hay nút *Start* được kích hoạt. Nếu nó khởi động, bạn biết rằng mình chưa cô lập thành công nguồn điện khỏi nó.

Ngoài ra, bạn phải *luôn luôn* kiểm tra sự có mặt của điện áp nguy hiểm bằng một thiết bị đo trước khi thực sự chạm vào bất kỳ conductor nào trong mạch. Để an toàn nhất, bạn nên làm theo quy trình kiểm tra, sử dụng, rồi kiểm tra meter như sau:

- Kiểm tra xem meter của bạn có chỉ đúng trên một nguồn điện áp đã biết không.
- Dùng meter để kiểm tra mạch đã khoá (locked-out) xem có điện áp nguy hiểm nào không.
- Kiểm tra meter thêm một lần nữa trên một nguồn điện áp đã biết để xem nó vẫn chỉ đúng như mong đợi.

Dù điều này có vẻ thừa thãi hay thậm chí đa nghi, đây là một kỹ thuật đã được chứng minh để phòng tránh điện giật. Có lần meter của tôi không chỉ điện áp khi lẽ ra phải chỉ trong lúc tôi kiểm tra một mạch xem nó đã ”chết” chưa. Nếu tôi không dùng cách khác để kiểm tra sự có mặt của điện áp, có lẽ tôi đã không còn sống hôm nay để viết những dòng này. Luôn có khả năng meter đo điện áp của bạn bị hỏng đúng lúc bạn cần nó để kiểm tra một tình trạng nguy hiểm. Làm theo các bước này sẽ giúp đảm bảo bạn không bao giờ bị một meter hỏng đánh lừa vào một tình huống chết người.

Cuối cùng, người thợ điện sẽ tới một điểm trong quy trình kiểm tra an toàn mà ở đó việc thực sự chạm vào (các) conductor được coi là an toàn. Hãy nhớ rằng sau khi đã thực hiện mọi bước phòng ngừa, vẫn có khả năng (dù rất khó xảy ra) có điện áp nguy hiểm. Một biện pháp phòng ngừa cuối cùng cần thực hiện tại điểm này là chạm thoáng qua vào (các) conductor *bằng mu bàn tay* trước khi nắm lấy nó hoặc một dụng cụ kim loại đang tiếp xúc với nó. Tại sao? Nếu vì lý do nào đó vẫn còn điện áp giữa conductor đó và earth ground, cử động ngón tay do phản ứng điện giật (siết thành nắm đấm) sẽ *làm đứt* tiếp xúc với conductor. Xin lưu ý rằng đây hoàn toàn là bước *cuối cùng* mà bất kỳ người thợ điện nào nên làm trước khi bắt đầu làm việc trên một hệ thống điện, và *không bao giờ* được dùng như một phương pháp thay thế để kiểm tra điện áp nguy hiểm. Nếu bạn có lý do để nghi ngờ độ tin cậy của meter, hãy dùng một meter khác để có ”ý kiến thứ hai”.

- **ÔN TẬP:**
- *Zero Energy State* (Trạng thái Năng lượng Bằng không): Khi một mạch, thiết bị hay hệ thống đã được cô lập sao cho không còn thế năng nào có thể gây hại cho người làm việc trên nó.
- Trong một hệ thống điện được thiết kế đúng cách, phải có các thiết bị disconnect switch để có thể sẵn sàng đưa về Zero Energy State một cách thuận tiện.
- Có thể nối các dây nối đất hoặc nối tắt tạm thời vào một load đang được bảo trì để bảo vệ thêm cho nhân viên làm việc trên load đó.
- *Lock-out/Tag-out* hoạt động như sau: khi làm việc trên một hệ thống ở Zero Energy State, người làm việc đặt một ổ khoá móc hoặc khoá số riêng lên mọi thiết bị cách ly năng lượng liên quan tới nhiệm vụ của họ trên hệ thống đó. Ngoài ra, một thẻ được treo trên mỗi ổ khoá đó, mô tả bản chất và thời gian của công việc cần làm, và ai đang làm.
- Luôn xác minh bằng thiết bị đo rằng một mạch đã được cô lập ở Zero Energy State sau khi ”khoá” nó. Hãy chắc chắn kiểm tra meter trước và sau khi kiểm tra mạch để xác minh nó đang hoạt động đúng.
- Khi tới lúc thực sự chạm vào (các) conductor của một hệ thống điện được cho là đã chết, hãy chạm trước bằng mu của một bàn tay, để nếu xảy ra điện giật, phản ứng của cơ sẽ kéo các ngón tay ra khỏi conductor.

## 3.6 Ứng cứu khẩn cấp

Bất chấp các quy trình lock-out/tag-out và việc nhắc đi nhắc lại các quy tắc an toàn điện trong công nghiệp, tai nạn vẫn xảy ra. Trong đại đa số trường hợp, những tai nạn này là kết quả của việc không tuân theo quy trình an toàn đúng. Nhưng dù xảy ra thế nào, chúng vẫn xảy ra, và bất kỳ ai làm việc quanh các hệ thống điện cũng nên biết cần làm gì cho một nạn nhân bị điện giật.

Nếu bạn thấy ai đó nằm bất tỉnh hoặc ”dính chặt vào mạch”, việc đầu tiên cần làm là ngắt điện bằng cách mở disconnect switch hoặc circuit breaker thích hợp. Nếu ai đó chạm vào một người khác đang bị điện giật, có thể có đủ điện áp rơi trên cơ thể nạn nhân để giật cả người định cứu (would-be rescuer), do đó làm ”dính chặt” hai người thay vì một. Đừng làm anh hùng. Electron không tôn trọng chủ nghĩa anh hùng. Hãy đảm bảo tình huống an toàn để bạn bước vào, nếu không bạn *sẽ* là nạn nhân tiếp theo, và chẳng ai được lợi gì từ nỗ lực của bạn.

Một vấn đề với quy tắc này là có thể không biết nguồn điện ở đâu, hoặc không dễ tìm thấy kịp thời để cứu nạn nhân bị điện giật. Nếu hơi thở và nhịp tim của nạn nhân bị dòng điện làm tê liệt, thời gian sống sót của họ rất hạn chế. Nếu dòng điện giật đủ lớn, thịt và các cơ quan nội tạng của họ có thể nhanh chóng bị nướng chín bởi power mà dòng điện tiêu tán khi chạy qua cơ thể họ.

Nếu không thể tìm thấy disconnect switch đủ nhanh, có thể gỡ nạn nhân khỏi mạch mà họ đang bị dính chặt bằng cách bẩy hoặc đánh bật họ ra bằng một tấm ván gỗ khô hoặc một đoạn ống luồn dây không bằng kim loại, những vật dụng thường thấy ở các công trường xây dựng công nghiệp. Một vật khác có thể dùng để kéo an toàn một nạn nhân bị ”dính chặt” ra khỏi tiếp xúc với nguồn điện là một dây điện nối dài. Bằng cách vòng dây quanh thân người và dùng nó như một sợi thừng để kéo họ ra khỏi mạch, có thể làm tuột tay họ khỏi (các) conductor. Hãy nhớ rằng nạn nhân sẽ đang nắm chặt conductor bằng toàn bộ sức lực, nên kéo họ ra có lẽ sẽ không dễ!

Một khi nạn nhân đã được tách an toàn khỏi nguồn điện, các mối quan tâm y tế trước mắt đối với nạn nhân là hô hấp và tuần hoàn (hơi thở và mạch). Nếu người cứu hộ được đào tạo về CPR, họ nên làm theo các bước thích hợp là kiểm tra hơi thở và mạch, rồi tiến hành CPR khi cần để giữ cho cơ thể nạn nhân không bị thiếu oxy. Quy tắc tối thượng của CPR là *tiếp tục làm* cho tới khi có nhân viên đủ chuyên môn tới thay.

Nếu nạn nhân còn tỉnh, tốt nhất là cho họ nằm yên cho tới khi nhân viên ứng cứu khẩn cấp có chuyên môn tới hiện trường. Có khả năng nạn nhân rơi vào trạng thái sốc sinh lý – một tình trạng tuần hoàn máu không đủ, khác với điện giật – nên họ cần được giữ ấm và thoải mái nhất có thể. Một cú điện giật không đủ để làm ngừng tim ngay lập tức vẫn có thể đủ mạnh để gây loạn nhịp tim hoặc đau tim tới vài giờ sau, nên nạn nhân cần chú ý kỹ tới tình trạng của chính mình sau sự cố, tốt nhất là có người theo dõi.

- **ÔN TẬP:**
- Một người đang bị điện giật cần được tách khỏi nguồn điện. Hãy tìm switch/breaker cách ly và tắt nó. Hoặc, nếu không tìm thấy thiết bị cách ly, có thể bẩy hoặc kéo nạn nhân ra khỏi mạch bằng một vật cách điện như tấm ván gỗ khô, đoạn ống luồn dây không bằng kim loại, hoặc dây điện bọc cao su.
- Nạn nhân cần được ứng cứu y tế ngay lập tức: kiểm tra hơi thở và mạch, rồi tiến hành CPR khi cần để duy trì oxy.
- Nếu nạn nhân vẫn còn tỉnh sau khi bị điện giật, họ cần được theo dõi sát và chăm sóc cho tới khi nhân viên ứng cứu khẩn cấp được đào tạo tới nơi. Có nguy cơ sốc sinh lý, nên hãy giữ nạn nhân ấm và thoải mái.
- Nạn nhân điện giật có thể bị vấn đề về tim tới vài giờ sau khi bị giật. Nguy hiểm của điện giật không kết thúc sau khi được chăm sóc y tế ngay lập tức.

## 3.7 Các nguồn nguy hiểm thường gặp

Tất nhiên có nguy cơ điện giật khi trực tiếp làm việc bằng tay trên một hệ thống điện. Tuy nhiên, nguy cơ điện giật tồn tại ở nhiều nơi khác, do điện năng được dùng rộng rãi trong cuộc sống của chúng ta.

Như ta đã thấy, điện trở của da và cơ thể có liên quan rất nhiều tới mức nguy hiểm tương đối của mạch điện. Điện trở cơ thể càng cao, khả năng có dòng điện gây hại từ một lượng điện áp cho trước càng thấp. Ngược lại, điện trở cơ thể càng thấp, khả năng bị thương khi có điện áp đặt vào càng cao.

Cách dễ nhất để làm giảm điện trở da là làm ướt nó. Do đó, chạm vào thiết bị điện khi tay ướt, chân ướt, hoặc đặc biệt khi đẫm mồ hôi (nước muối là conductor điện tốt hơn nhiều so với nước ngọt) là nguy hiểm. Trong nhà, phòng tắm là một trong những nơi dễ xảy ra việc người ướt chạm vào đồ điện, nên nguy cơ điện giật là một mối đe doạ rõ ràng ở đó. Một thiết kế phòng tắm tốt sẽ đặt ổ cắm điện xa bồn tắm, vòi sen và bồn rửa để hạn chế việc dùng đồ điện ở gần. Điện thoại cắm vào ổ trên tường cũng là nguồn điện áp nguy hiểm (điện áp hở mạch là 48 volt DC, và tín hiệu chuông là 150 volt AC – hãy nhớ rằng mọi điện áp trên 30 đều được coi là có thể nguy hiểm!). Các thiết bị như điện thoại và radio tuyệt đối không bao giờ được dùng khi đang ngồi trong bồn tắm. Ngay cả các thiết bị chạy pin (battery-powered) cũng nên tránh. Một số thiết bị chạy pin (battery-operated) dùng mạch tăng điện áp (voltage-increasing) có khả năng tạo ra các thế điện gây chết người.

Bể bơi là một nguồn rắc rối khác, vì người ta thường dùng radio và các đồ điện khác ở gần. National Electrical Code yêu cầu lắp đặt các ổ cắm phát hiện điện giật (shock-detecting) đặc biệt gọi là Ground-Fault Current Interrupting (GFI hay GFCI) ở các khu vực ẩm ướt và ngoài trời để giúp ngăn ngừa sự cố điện giật. Thêm về các thiết bị này ở một mục sau của chương này. Các thiết bị đặc biệt này chắc chắn đã cứu nhiều mạng người, nhưng chúng không thể thay thế cho lẽ thường và sự phòng ngừa cẩn trọng. Cũng như với súng, ”chốt an toàn” tốt nhất là một người sử dụng hiểu biết và tận tâm.

Dây điện nối dài, được dùng rất phổ biến ở nhà và trong công nghiệp, cũng là nguồn nguy hiểm tiềm tàng. Mọi dây điện cần được kiểm tra định kỳ xem lớp cách điện có bị trầy xước hay nứt không, và sửa chữa ngay lập tức. Một cách chắc chắn để loại một dây hỏng khỏi sử dụng là rút nó khỏi ổ cắm, rồi cắt phích cắm đó (phích ”đực”) bằng một chiếc kìm cắt cạnh (side-cutting) để đảm bảo không ai có thể dùng nó cho tới khi được sửa. Điều này quan trọng ở các công trường, nơi nhiều người dùng chung thiết bị, và không phải ai ở đó cũng biết về các mối nguy.

Bất kỳ dụng cụ điện cầm tay nào có dấu hiệu sự cố điện cũng cần được bảo trì ngay. Tôi đã nghe nhiều câu chuyện kinh hoàng về những người tiếp tục làm việc với dụng cụ cầm tay thỉnh thoảng lại giật họ. Hãy nhớ, *điện có thể giết người*, và cái chết do nó gây ra có thể rất khủng khiếp. Giống như dây nối dài, một dụng cụ điện hỏng có thể được loại khỏi sử dụng bằng cách rút điện và cắt phích cắm ở đầu dây.

Đường dây điện bị đứt rơi là một nguồn nguy cơ điện giật hiển nhiên và phải tránh bằng mọi giá. Điện áp giữa các đường dây điện hoặc giữa một đường dây điện và earth ground thường rất cao (2400 volt là một trong những điện áp thấp nhất dùng trong các hệ thống phân phối điện dân dụng). Nếu một đường dây điện bị đứt và conductor kim loại rơi xuống đất, hậu quả trước mắt thường là hồ quang cực lớn (sinh ra tia lửa), thường đủ để làm bật những mảng bê tông hay nhựa đường khỏi mặt đường, và tiếng nổ không kém súng trường hay súng săn. Tiếp xúc trực tiếp với một đường dây điện bị đứt rơi gần như chắc chắn gây tử vong, nhưng còn những mối nguy khác không hiển nhiên như vậy.

Khi một đường dây chạm đất, dòng điện chạy giữa conductor bị đứt rơi đó và điểm nối đất gần nhất trong hệ thống, do đó tạo thành một mạch:

![](images/p109_1.png)

Đất, là một conductor (dù chỉ là conductor kém), sẽ dẫn dòng điện giữa đường dây bị đứt rơi và điểm ground gần nhất của hệ thống, vốn sẽ là một loại conductor nào đó chôn dưới đất để tiếp xúc tốt. Vì đất là conductor điện kém hơn nhiều so với các cáp kim loại căng dọc các cột điện, sẽ có điện áp rơi đáng kể giữa điểm cáp tiếp xúc với đất và conductor nối đất, và rất ít điện áp rơi dọc theo chiều dài cáp (các số liệu sau chỉ *rất* gần đúng):

![](images/p109_2.png)

Nếu khoảng cách giữa hai điểm tiếp xúc đất (cáp đứt rơi và ground của hệ thống) nhỏ, sẽ có điện áp rơi đáng kể dọc theo những khoảng cách ngắn giữa hai điểm. Do đó, một người đứng trên mặt đất giữa hai điểm đó sẽ có nguy cơ bị điện giật do hứng một điện áp giữa hai bàn chân!

![](images/p110_1.png)

Một lần nữa, các số liệu điện áp này rất gần đúng, nhưng chúng giúp minh hoạ một mối nguy tiềm tàng: một người có thể trở thành nạn nhân điện giật từ một đường dây điện bị đứt rơi mà thậm chí không cần chạm vào đường dây đó!

Một biện pháp phòng ngừa thực tế mà một người có thể làm nếu thấy một đường dây điện đang rơi xuống đất là chỉ tiếp xúc với mặt đất tại một điểm, hoặc bằng cách chạy đi (khi bạn chạy, tại mỗi thời điểm chỉ có một chân chạm đất), hoặc nếu không có chỗ nào để chạy, bằng cách đứng một chân. Hiển nhiên, nếu có chỗ an toàn hơn để chạy tới, chạy là lựa chọn tốt nhất. Bằng cách loại bỏ hai điểm tiếp xúc với mặt đất, sẽ không có khả năng điện áp chết người được đặt lên cơ thể qua hai chân.

- **ÔN TẬP:**
- Điều kiện ẩm ướt làm tăng nguy cơ điện giật do làm giảm điện trở da.
- Hãy thay ngay các dây nối dài và dụng cụ điện cầm tay bị mòn hoặc hỏng. Bạn có thể ngăn việc vô tình dùng một dây hay dụng cụ hỏng bằng cách cắt phích đực khỏi dây (tất nhiên là khi nó đã được rút khỏi ổ cắm).
- Đường dây điện rất nguy hiểm và phải tránh bằng mọi giá. Nếu bạn thấy một đường dây sắp chạm đất, hãy đứng một chân hoặc chạy (chỉ một chân chạm đất) để tránh bị giật bởi điện áp rơi trên mặt đất giữa đường dây và điểm ground của hệ thống.

## 3.8 Thiết kế mạch an toàn

Như ta đã thấy, một hệ thống điện không có kết nối chắc chắn với earth ground là không thể dự đoán xét về mặt an toàn: không có cách nào đảm bảo sẽ có bao nhiêu điện áp giữa bất kỳ điểm nào trong mạch và earth ground. Bằng cách nối đất một phía của nguồn điện áp của hệ thống điện, ít nhất có thể đảm bảo một điểm trong mạch chung về điện với đất và do đó không gây nguy cơ điện giật. Trong một hệ thống điện hai dây (two-wire) đơn giản, conductor nối với ground được gọi là dây *trung tính* (neutral), và conductor kia được gọi là dây *nóng* (hot), còn được gọi là dây *live* hay dây *active* (dây pha):

![](images/p111_1.png)

Xét về nguồn điện áp và load, việc nối đất hoàn toàn không tạo ra khác biệt nào. Nó tồn tại thuần tuý vì an toàn cho con người, bằng cách đảm bảo ít nhất một điểm trong mạch sẽ an toàn khi chạm vào (điện áp bằng không so với ground). Phía ”Hot” (nóng) của mạch, được đặt tên theo nguy cơ điện giật tiềm tàng của nó, sẽ nguy hiểm khi chạm vào trừ khi điện áp được cô lập bằng cách cách ly đúng cách khỏi nguồn (lý tưởng nhất là dùng một quy trình lock-out/tag-out có hệ thống).

Cần hiểu sự chênh lệch nguy hiểm này giữa hai conductor trong một mạch điện đơn giản. Loạt hình minh hoạ sau dựa trên các hệ thống dây điện gia đình thông thường (dùng nguồn điện áp DC thay vì AC cho đơn giản).

Nếu ta xem một đồ điện gia dụng đơn giản như máy nướng bánh mì có vỏ kim loại dẫn điện, ta có thể thấy rằng sẽ không có nguy cơ điện giật khi nó hoạt động bình thường. Các dây dẫn điện tới phần tử nung của máy nướng bánh mì được cách điện bằng cao su hoặc nhựa để không chạm vào vỏ kim loại (và chạm vào nhau).

![](images/p111_2.png)

Tuy nhiên, nếu một trong các dây bên trong máy nướng bánh mì vô tình chạm vào vỏ kim loại, vỏ sẽ trở nên chung về điện với dây, và chạm vào vỏ sẽ nguy hiểm không kém chạm vào dây trần. Việc này có gây nguy cơ điện giật hay không phụ thuộc vào dây *nào* vô tình chạm vào:

![](images/p112_1.png)

Nếu dây ”hot” chạm vào vỏ, nó đặt người dùng máy nướng bánh mì vào nguy hiểm. Ngược lại, nếu dây trung tính chạm vào vỏ, sẽ không có nguy cơ điện giật:

![](images/p112_2.png)

Để giúp đảm bảo sự cố thứ nhất ít khả năng xảy ra hơn sự cố thứ hai, các kỹ sư cố thiết kế đồ điện sao cho giảm thiểu khả năng conductor hot chạm vào vỏ. Tất nhiên, lý tưởng nhất là bạn không muốn dây nào vô tình chạm vào vỏ dẫn điện của đồ điện, nhưng thường có những cách thiết kế bố trí các bộ phận để làm cho việc vô tình chạm vỏ ít khả năng xảy ra với một dây hơn so với dây kia. Tuy nhiên, biện pháp phòng ngừa này chỉ hiệu quả nếu có thể đảm bảo cực tính của phích cắm điện. Nếu phích cắm có thể cắm ngược, thì conductor dễ chạm vào vỏ hơn rất có thể lại là dây ”hot”:

![](images/p112_3.png)

Các đồ điện được thiết kế theo cách này thường đi kèm phích cắm ”phân cực”, một chân của phích hơi hẹp hơn chân kia. Ổ cắm điện cũng được thiết kế như vậy, một khe hẹp hơn khe kia. Do đó, phích cắm không thể cắm ”ngược”, và có thể đảm bảo nhận diện đúng các conductor bên trong đồ điện. Hãy nhớ rằng điều này hoàn toàn không ảnh hưởng gì tới chức năng cơ bản của đồ điện: nó hoàn toàn chỉ vì sự an toàn của người dùng.

Một số kỹ sư giải quyết vấn đề an toàn đơn giản bằng cách làm vỏ ngoài của đồ điện không dẫn điện. Những đồ điện như vậy được gọi là *cách điện kép* (double-insulated), vì vỏ cách điện đóng vai trò lớp cách điện thứ hai bên ngoài lớp cách điện của chính các conductor. Nếu một dây bên trong đồ điện vô tình chạm vào vỏ, không có nguy hiểm nào cho người dùng đồ điện.

Các kỹ sư khác xử lý vấn đề an toàn bằng cách giữ vỏ dẫn điện, nhưng dùng một conductor thứ ba để nối chắc chắn vỏ đó với ground:

![](images/p113_1.png)

Chân thứ ba trên dây điện tạo kết nối điện trực tiếp từ vỏ đồ điện tới earth ground, khiến hai điểm chung về điện với nhau. Nếu chúng chung về điện, thì không thể có điện áp nào rơi giữa chúng. Ít nhất, đó là cách nó được cho là hoạt động. Nếu conductor hot vô tình chạm vào vỏ kim loại của đồ điện, nó sẽ tạo ra ngắn mạch (short-circuit) trực tiếp về nguồn điện áp qua dây ground, làm nhảy mọi thiết bị bảo vệ quá dòng. Người dùng đồ điện sẽ vẫn an toàn.

Đây là lý do việc không bao giờ cắt chân thứ ba khỏi phích cắm điện khi cố cắm nó vào ổ cắm hai chân (two-prong) lại quan trọng đến vậy. Nếu làm vậy, vỏ đồ điện sẽ không được nối đất để giữ an toàn cho (những) người dùng. Đồ điện vẫn hoạt động bình thường, nhưng nếu có sự cố bên trong khiến dây hot chạm vào vỏ, hậu quả có thể chết người. Nếu *buộc phải* dùng ổ cắm hai chân (two-prong), có thể lắp một bộ chuyển ổ cắm từ hai chân sang ba chân (two- to three-prong) với một dây nối đất gắn vào vít nắp đã nối đất của ổ cắm. Điều này sẽ duy trì sự an toàn của đồ điện có nối đất khi cắm vào loại ổ cắm này.

Tuy nhiên, kỹ thuật an toàn điện không nhất thiết dừng lại ở load. Một biện pháp bảo vệ cuối cùng khỏi điện giật có thể được bố trí ở phía nguồn cấp của mạch thay vì ở chính đồ điện. Biện pháp bảo vệ này được gọi là *phát hiện chạm đất* (ground-fault detection), và nó hoạt động như sau:

![](images/p114_1.png)

Trong một đồ điện hoạt động bình thường (hình trên), dòng điện đo được qua conductor hot phải đúng bằng dòng điện qua conductor trung tính, vì chỉ có một đường cho electron chảy trong mạch. Khi không có sự cố bên trong đồ điện, không có kết nối nào giữa các conductor của mạch và người chạm vào vỏ, và do đó không có điện giật.

Tuy nhiên, nếu dây hot vô tình chạm vào vỏ kim loại, sẽ có dòng điện qua người chạm vào vỏ. Sự có mặt của dòng điện giật sẽ biểu hiện thành một *chênh lệch* dòng điện giữa hai conductor nguồn tại ổ cắm:

![](images/p114_2.png)

Sự chênh lệch dòng điện này giữa conductor ”hot” và ”trung tính” chỉ tồn tại nếu có dòng điện qua kết nối ground, nghĩa là có sự cố trong hệ thống. Do đó, sự chênh lệch dòng điện như vậy có thể được dùng làm cách để *phát hiện* tình trạng sự cố. Nếu một thiết bị được bố trí để đo sự chênh lệch dòng điện này giữa hai conductor nguồn, việc phát hiện mất cân bằng dòng điện có thể được dùng để kích hoạt việc mở một disconnect switch, nhờ đó ngắt điện và ngăn điện giật nghiêm trọng:

![](images/p115_1.png)

Các thiết bị như vậy được gọi là *Ground Fault Current Interruptor*, gọi tắt là GFCI. Bên ngoài Bắc Mỹ, GFCI có nhiều tên gọi khác nhau như safety switch, residual current device (RCD), RCBO hay RCD/MCB nếu kết hợp với một miniature circuit breaker, hoặc earth leakage circuit breaker (ELCB). Chúng đủ nhỏ gọn để tích hợp vào một ổ cắm điện. Các ổ cắm này dễ nhận biết nhờ các nút ”Test” và ”Reset” đặc trưng. Ưu điểm lớn của việc dùng cách tiếp cận này để đảm bảo an toàn là nó hoạt động bất kể thiết kế của đồ điện ra sao. Tất nhiên, dùng một đồ điện cách điện kép (double-insulated) hoặc có nối đất cùng với ổ cắm GFCI còn tốt hơn nữa, nhưng thật yên tâm khi biết rằng có thể làm điều gì đó để cải thiện an toàn vượt ra ngoài thiết kế và tình trạng của đồ điện.

*Arc fault circuit interrupter (AFCI)*, một circuit breaker được thiết kế để ngăn hoả hoạn, được thiết kế để mở khi có ngắn mạch có tính điện trở chập chờn. Ví dụ, một breaker 15 A thông thường được thiết kế để hở mạch nhanh nếu tải vượt xa định mức 15 A, và chậm hơn nếu vượt định mức một chút. Dù điều này lần lượt bảo vệ khỏi ngắn mạch trực tiếp và quá tải vài giây, nó không bảo vệ khỏi hồ quang – tương tự hàn hồ quang (arc-welding). Hồ quang là một load biến thiên rất mạnh, lặp đi lặp lại các đỉnh trên 70 A, hở mạch tại các điểm qua không (zero-crossings) của dòng điện xoay chiều. Dù dòng điện trung bình không đủ để làm nhảy một breaker tiêu chuẩn, nó đủ để gây cháy. Hồ quang này có thể được tạo ra bởi một ngắn mạch kim loại làm cháy đứt kim loại, để lại một plasma khí ion hoá bắn tia, có tính điện trở.

AFCI chứa mạch điện tử để cảm nhận ngắn mạch có tính điện trở chập chờn này. Nó bảo vệ khỏi cả hồ quang giữa hot với trung tính và giữa hot với ground. AFCI không bảo vệ khỏi nguy cơ điện giật cho người như GFCI. Vì vậy, vẫn cần lắp GFCI cho các mạch nhà bếp, phòng tắm và ngoài trời. Vì AFCI thường nhảy khi khởi động các motor lớn, và nói chung là với các motor có chổi than, U.S. National Electrical code giới hạn việc lắp đặt nó cho các mạch phòng ngủ. Việc dùng AFCI sẽ làm giảm số vụ cháy do điện. Tuy nhiên, việc nhảy phiền toái (nuisance-trips) khi chạy các đồ điện có motor trên các mạch AFCI là một vấn đề.

- **ÔN TẬP:**
- Các hệ thống điện thường có một phía của nguồn điện áp được nối với earth ground để đảm bảo an toàn tại điểm đó.
- Conductor ”được nối đất” trong một hệ thống điện được gọi là conductor *trung tính* (neutral), còn conductor không nối đất được gọi là dây *hot* (nóng).
- Việc nối đất trong hệ thống điện tồn tại vì an toàn cho con người, không phải vì sự vận hành của (các) load.
- An toàn điện của một đồ điện hay load khác có thể được cải thiện bằng kỹ thuật tốt: phích cắm phân cực, cách điện kép, và phích cắm ”nối đất” ba chân (three-prong) đều là những cách tối đa hoá an toàn ở phía load.
- *Ground Fault Current Interruptor* (GFCI) hoạt động bằng cách cảm nhận chênh lệch dòng điện giữa hai conductor cấp điện cho load. Lẽ ra hoàn toàn không có chênh lệch dòng điện nào. Bất kỳ chênh lệch nào cũng có nghĩa là dòng điện phải đang đi vào hoặc đi ra khỏi load bằng một con đường nào đó khác ngoài hai conductor chính, điều không tốt chút nào. Một chênh lệch dòng điện đáng kể sẽ tự động mở một cơ cấu switch cách ly, ngắt điện hoàn toàn.

## 3.9 Sử dụng meter an toàn

Sử dụng meter điện một cách an toàn và hiệu quả có lẽ là kỹ năng quý giá nhất mà một kỹ thuật viên điện tử có thể làm chủ, cả vì sự an toàn của chính họ lẫn vì sự thành thạo trong nghề. Ban đầu việc dùng meter có thể khiến bạn e ngại, khi biết rằng mình đang nối nó vào các mạch có điện có thể chứa các mức điện áp và dòng điện đe doạ tính mạng (life-threatening). Mối lo này không phải vô căn cứ, và luôn tốt nhất là tiến hành thận trọng khi dùng meter. Sự bất cẩn, hơn bất kỳ yếu tố nào khác, là nguyên nhân khiến các kỹ thuật viên có kinh nghiệm gặp tai nạn điện.

Thiết bị đo điện phổ biến nhất là một meter gọi là *multimeter* (đồng hồ vạn năng). Multimeter được gọi như vậy vì chúng có khả năng đo nhiều đại lượng: điện áp, dòng điện, điện trở, và thường nhiều đại lượng khác, một số không thể giải thích ở đây do độ phức tạp của chúng. Trong tay một kỹ thuật viên được đào tạo, multimeter vừa là công cụ làm việc hiệu quả vừa là thiết bị an toàn. Tuy nhiên, trong tay một người thiếu hiểu biết và/hoặc bất cẩn, multimeter có thể trở thành nguồn nguy hiểm khi nối vào một mạch ”có điện”.

Có nhiều nhãn hiệu multimeter khác nhau, mỗi nhà sản xuất làm nhiều model với các bộ tính năng khác nhau. Multimeter trong các hình minh hoạ sau là một thiết kế ”chung chung”, không thuộc riêng nhà sản xuất nào, nhưng đủ tổng quát để dạy các nguyên tắc sử dụng cơ bản:

![](images/p116_1.png)

Bạn sẽ để ý rằng màn hình của meter này thuộc loại ”digital”: hiển thị giá trị số bằng bốn chữ số theo cách tương tự đồng hồ điện tử. Switch chọn xoay (rotary selector switch) (hiện đặt ở vị trí *Off*) có năm vị trí đo khác nhau có thể đặt: hai nấc ”V”, hai nấc ”A”, và một nấc ở giữa có ký hiệu ”móng ngựa” trông ngộ nghĩnh (funny-looking) biểu thị ”điện trở”. Ký hiệu ”móng ngựa” là chữ cái Hy Lạp ”Omega” (Ω), là ký hiệu thông dụng cho đơn vị điện ohm.

Trong hai nấc ”V” và hai nấc ”A”, bạn sẽ để ý rằng mỗi cặp được phân biệt bằng các dấu riêng, hoặc là một cặp vạch ngang (một liền, một đứt), hoặc là một vạch đứt với một đường lượn sóng phía trên. Các vạch song song biểu thị ”DC” còn đường lượn sóng biểu thị ”AC”. Tất nhiên ”V” là viết tắt của ”voltage” (điện áp) còn ”A” là viết tắt của ”amperage” (dòng điện). Bên trong, meter dùng các kỹ thuật khác nhau để đo DC so với đo AC, nên nó đòi hỏi người dùng chọn loại điện áp (V) hay dòng điện (A) cần đo. Dù ta chưa bàn về dòng điện xoay chiều (AC) ở mức chi tiết kỹ thuật nào, sự phân biệt này trong các nấc của meter là điều quan trọng cần ghi nhớ.

Có ba ổ cắm khác nhau trên mặt multimeter để ta cắm *dây đo* (test leads). Dây đo không gì khác hơn là những sợi dây được chuẩn bị đặc biệt (specially-prepared) dùng để nối meter với mạch cần đo. Các dây được bọc lớp cách điện mềm có mã màu (color-coded) (đen hoặc đỏ) để tay người dùng không chạm vào conductor trần, và đầu que đo là những đoạn dây cứng, nhọn:

![](images/p117_1.png)

Dây đo màu đen *luôn luôn* cắm vào ổ màu đen trên multimeter: ổ ghi ”COM” nghĩa là ”common” (chung). Dây đo màu đỏ cắm vào hoặc ổ màu đỏ ghi cho điện áp và điện trở, hoặc ổ màu đỏ ghi cho dòng điện, tuỳ theo đại lượng bạn định đo bằng multimeter.

Để xem cách làm, hãy xem vài ví dụ về meter đang được dùng. Trước tiên, ta sẽ thiết lập meter để đo điện áp DC từ một pin:

![](images/p118_1.png)

Hãy để ý rằng hai dây đo được cắm vào các ổ thích hợp trên meter cho điện áp, và switch chọn đã được đặt ở ”V” DC. Bây giờ, ta sẽ xem một ví dụ dùng multimeter để đo điện áp AC từ ổ cắm điện gia đình (ổ trên tường):

![](images/p118_2.png)

Khác biệt duy nhất trong cách thiết lập meter là vị trí của switch chọn: giờ nó được xoay sang ”V” AC. Vì ta vẫn đo điện áp, các dây đo vẫn cắm ở cùng các ổ. Trong cả hai ví dụ này, điều *bắt buộc* là bạn không được để hai đầu que đo chạm vào nhau trong khi cả hai đang chạm vào các điểm tương ứng trên mạch. Nếu điều này xảy ra, một ngắn mạch (short-circuit) sẽ hình thành, tạo ra tia lửa và có khi cả một quả cầu lửa nếu nguồn điện áp có khả năng cung cấp đủ dòng điện! Hình sau minh hoạ khả năng gây nguy hiểm:

![](images/p119_1.png)

Đây chỉ là một trong những cách meter có thể trở thành nguồn nguy hiểm nếu dùng sai. Đo điện áp có lẽ là chức năng thông dụng nhất của multimeter. Chắc chắn đó là phép đo chính được thực hiện vì mục đích an toàn (một phần của quy trình lock-out/tag-out), và người dùng meter phải hiểu rõ nó. Vì điện áp luôn mang tính tương đối giữa hai điểm, meter *phải* được nối chắc chắn vào hai điểm trong mạch thì mới cho phép đo đáng tin cậy. Điều đó thường có nghĩa là người dùng phải cầm cả hai que đo bằng tay và giữ chúng áp vào các điểm tiếp xúc đúng của nguồn điện áp hay mạch trong khi đo.

Vì đường dòng điện giật từ tay sang tay (hand-to-hand) là nguy hiểm nhất, việc giữ que đo của meter trên hai điểm trong một mạch điện áp cao (high-voltage) theo cách này luôn là một nguy cơ *tiềm tàng*. Nếu lớp cách điện bảo vệ trên que đo bị mòn hoặc nứt, ngón tay người dùng có thể chạm vào conductor của que đo trong lúc đo, gây ra điện giật nặng. Nếu có thể chỉ dùng một tay để cầm que đo, đó là lựa chọn an toàn hơn. Đôi khi có thể ”móc” một đầu que đo vào điểm đo của mạch để có thể buông nó ra và đặt que đo kia vào vị trí, chỉ dùng một tay. Có thể gắn các phụ kiện đầu que đo đặc biệt như kẹp lò xo để hỗ trợ việc này.

Hãy nhớ rằng dây đo của meter là một phần của cả bộ thiết bị, và cần được đối xử với sự cẩn thận và tôn trọng như chính chiếc meter. Nếu bạn cần một phụ kiện đặc biệt cho dây đo, như kẹp lò xo hay đầu que đo đặc biệt khác, hãy tra catalog sản phẩm của nhà sản xuất meter hoặc nhà sản xuất thiết bị đo khác. *Đừng* cố sáng tạo và tự làm que đo, vì bạn có thể tự đặt mình vào nguy hiểm vào lần tới dùng chúng trên một mạch có điện.

Ngoài ra, cần nhớ rằng multimeter digital thường phân biệt tốt giữa phép đo AC và DC, vì chúng được đặt cho loại này hoặc loại kia khi kiểm tra điện áp hay dòng điện. Như ta đã thấy, cả điện áp và dòng điện AC lẫn DC đều có thể gây chết người, nên khi dùng multimeter làm thiết bị kiểm tra an toàn, bạn phải luôn kiểm tra sự có mặt của cả AC và DC, ngay cả khi bạn không nghĩ sẽ tìm thấy cả hai! Ngoài ra, khi kiểm tra sự có mặt của điện áp nguy hiểm, bạn phải chắc chắn kiểm tra *mọi* cặp điểm liên quan.

Ví dụ, giả sử bạn mở một tủ điện và thấy ba conductor lớn cấp điện AC cho một load. Circuit breaker cấp cho các dây này (được cho là) đã được tắt, khoá và treo thẻ. Bạn đã kiểm tra lại (double-checked) sự vắng mặt của điện bằng cách nhấn nút *Start* của load. Không có gì xảy ra, nên giờ bạn chuyển sang giai đoạn thứ ba của việc kiểm tra an toàn: kiểm tra điện áp bằng meter.

Trước tiên, bạn kiểm tra meter trên một nguồn điện áp đã biết để xem nó hoạt động đúng. Bất kỳ ổ cắm điện nào gần đó cũng là một nguồn điện áp AC thuận tiện để thử. Bạn làm vậy và thấy meter chỉ đúng như mong đợi. Tiếp theo, bạn cần kiểm tra điện áp giữa ba dây này trong tủ. Nhưng điện áp được đo giữa *hai* điểm, vậy bạn kiểm tra ở đâu?

![](images/p120_1.png)

Câu trả lời là kiểm tra giữa mọi tổ hợp của ba điểm đó. Như bạn thấy, các điểm được ghi ”A”, ”B” và ”C” trong hình minh hoạ, nên bạn cần lấy multimeter (đặt ở chế độ voltmeter) và kiểm tra giữa các điểm A & B, B & C, và A & C. Nếu bạn thấy có điện áp giữa bất kỳ cặp nào trong đó, mạch không ở Zero Energy State. Nhưng khoan! Hãy nhớ rằng multimeter sẽ không ghi nhận điện áp DC khi nó ở chế độ điện áp AC và ngược lại (vice versa), nên bạn cần kiểm tra ba cặp điểm đó ở *mỗi chế độ*, tổng cộng sáu lần kiểm tra điện áp thì mới đầy đủ!

Tuy nhiên, ngay cả với ngần ấy lần kiểm tra, ta vẫn chưa bao quát hết mọi khả năng. Hãy nhớ rằng điện áp nguy hiểm có thể xuất hiện giữa một dây duy nhất và ground (trong trường hợp này, khung kim loại của tủ sẽ là một điểm tham chiếu ground tốt) trong một hệ thống điện. Vì vậy, để hoàn toàn an toàn, ta không chỉ phải kiểm tra giữa A & B, B & C, và A & C (ở cả hai chế độ AC và DC), mà còn phải kiểm tra giữa A & ground, B & ground, và C & ground (ở cả hai chế độ AC và DC)! Như vậy tổng cộng có tới mười hai lần kiểm tra điện áp cho tình huống tưởng chừng đơn giản chỉ có ba dây này. Rồi tất nhiên, sau khi hoàn thành mọi lần kiểm tra đó, ta cần lấy multimeter và thử lại (re-test) nó trên một nguồn điện áp đã biết như ổ cắm điện để đảm bảo nó vẫn hoạt động tốt.

Dùng multimeter để kiểm tra điện trở là việc đơn giản hơn nhiều. Các dây đo vẫn được cắm ở cùng các ổ như khi kiểm tra điện áp, nhưng cần xoay switch chọn cho tới khi nó chỉ vào ký hiệu điện trở ”móng ngựa”. Khi chạm hai que đo vào hai đầu linh kiện cần đo điện trở, meter sẽ hiển thị đúng điện trở tính bằng ohm:

![](images/p121_1.png)

Một điều rất quan trọng cần nhớ về đo điện trở là chỉ được đo trên các linh kiện *đã ngắt điện* (de-energized)! Khi meter ở chế độ ”điện trở”, nó dùng một pin nhỏ bên trong để tạo ra một dòng điện rất nhỏ qua linh kiện cần đo. Bằng cách cảm nhận việc đẩy dòng điện này qua linh kiện khó đến mức nào, điện trở của linh kiện đó có thể được xác định và hiển thị. Nếu có bất kỳ nguồn điện áp bổ sung nào trong vòng meter-dây đo-linh kiện-dây đo-meter (meter-lead-component-lead-meter) làm hỗ trợ hoặc chống lại dòng điện đo điện trở (resistance-measuring) do meter tạo ra, kết quả đọc sẽ sai. Trong tình huống tệ hơn (worse-case), meter thậm chí có thể bị điện áp bên ngoài làm hỏng.

Chế độ ”điện trở” của multimeter rất hữu ích để xác định sự thông mạch của dây cũng như để đo chính xác điện trở. Khi có kết nối tốt, chắc chắn giữa hai đầu que đo (mô phỏng bằng cách chạm chúng vào nhau), meter chỉ gần như 0 Ω. Nếu bản thân dây đo không có điện trở, nó sẽ chỉ đúng bằng không:

![](images/p121_2.png)

Nếu hai dây đo không chạm vào nhau, hoặc đang chạm vào hai đầu của một sợi dây bị đứt, meter sẽ chỉ điện trở vô cùng (thường bằng cách hiển thị các vạch gạch ngang hoặc chữ viết tắt ”O.L.” nghĩa là ”open loop” (vòng hở)):

![](images/p122_1.png)

Cho tới nay, ứng dụng nguy hiểm và phức tạp nhất của multimeter là đo dòng điện. Lý do khá đơn giản: để meter đo được dòng điện, dòng điện cần đo phải bị buộc đi *qua* meter. Điều này có nghĩa là meter phải được đưa vào làm một phần đường đi của dòng điện trong mạch, chứ không chỉ được nối ra bên cạnh ở đâu đó như khi đo điện áp. Để meter thành một phần đường đi của dòng điện trong mạch, mạch ban đầu phải bị ”cắt” và meter được nối giữa hai điểm của chỗ hở. Để thiết lập meter cho việc này, switch chọn phải chỉ vào ”A” AC hoặc DC và dây đo màu đỏ phải được cắm vào ổ màu đỏ ghi ”A”. Hình minh hoạ sau cho thấy một meter đã sẵn sàng đo dòng điện và một mạch cần đo:

![](images/p122_2.png)

Bây giờ, mạch được cắt ra để chuẩn bị nối meter vào:

![](images/p123_1.png)

Bước tiếp theo là chèn meter nối tiếp (in-line) với mạch bằng cách nối hai đầu que đo vào hai đầu hở của mạch, que đen vào cực âm (-) của pin 9-volt và que đỏ vào đầu dây rời dẫn tới bóng đèn:

![](images/p123_2.png)

Ví dụ này cho thấy một mạch rất an toàn để làm việc. 9 volt hầu như không gây nguy cơ điện giật, nên chẳng có gì đáng sợ khi cắt hở mạch này (mà lại bằng tay không!) và nối meter nối tiếp (in-line) với dòng electron. Tuy nhiên, với các mạch có power cao hơn, đây quả thực có thể là một việc làm nguy hiểm. Ngay cả khi điện áp mạch thấp, dòng điện bình thường có thể đủ cao để tạo ra một tia lửa gây thương tích ngay khoảnh khắc kết nối que đo cuối cùng được thiết lập.

Một nguy cơ tiềm tàng khác của việc dùng multimeter ở chế độ đo dòng điện (current-measuring) (”ammeter”) là quên đưa nó về cấu hình đo điện áp (voltage-measuring) đúng cách trước khi dùng nó đo điện áp. Lý do của việc này là đặc thù của thiết kế và hoạt động của ammeter. Khi đo dòng điện trong mạch bằng cách đặt meter trực tiếp trên đường đi của dòng điện, tốt nhất là meter có ít hoặc không có điện trở đối với dòng electron. Nếu không, bất kỳ điện trở bổ sung nào của meter cũng sẽ cản trở dòng electron và làm thay đổi hoạt động của mạch. Vì vậy, multimeter được thiết kế để có điện trở gần như bằng không ohm giữa hai đầu que đo khi que đỏ được cắm vào ổ ”A” (đo dòng điện, current-measuring) màu đỏ. Ở chế độ đo điện áp (voltage-measuring) (dây đỏ cắm vào ổ ”V” màu đỏ), có nhiều mega-ohms điện trở giữa hai đầu que đo, vì voltmeter được thiết kế để có điện trở gần như vô cùng (để chúng *không* lấy bất kỳ dòng điện đáng kể nào từ mạch cần đo).

Khi chuyển multimeter từ chế độ đo dòng điện sang đo điện áp (current- to voltage-measuring), rất dễ xoay switch chọn từ vị trí ”A” sang ”V” mà quên chuyển tương ứng vị trí phích dây đo màu đỏ từ ”A” sang ”V”. Kết quả – nếu sau đó meter được nối qua một nguồn điện áp đáng kể – sẽ là một ngắn mạch (short-circuit) qua meter!

![](images/p124_1.png)

Để giúp ngăn điều này, phần lớn multimeter có một tính năng cảnh báo, kêu bíp nếu có dây cắm ở ổ ”A” mà switch chọn lại đặt ở ”V”. Tuy nhiên, dù các tính năng như vậy tiện lợi đến đâu, chúng vẫn không thể thay thế cho tư duy tỉnh táo và sự thận trọng khi dùng multimeter.

Mọi multimeter chất lượng tốt (good-quality) đều có fuse bên trong được thiết kế để ”đứt” khi có dòng điện quá mức đi qua, như trong trường hợp minh hoạ ở hình trước. Giống như mọi thiết bị bảo vệ quá dòng, các fuse này chủ yếu được thiết kế để *bảo vệ thiết bị* (ở đây là chính meter) khỏi hư hại quá mức, và chỉ thứ yếu mới để bảo vệ người dùng khỏi tác hại. Có thể dùng multimeter để kiểm tra chính fuse dòng điện của nó bằng cách đặt switch chọn ở vị trí điện trở và tạo kết nối giữa hai ổ màu đỏ như sau:

![](images/p125_1.png)

Một fuse còn tốt sẽ chỉ điện trở rất nhỏ, còn fuse đã đứt sẽ luôn hiển thị ”O.L.” (hoặc bất kỳ cách hiển thị nào mà model multimeter đó dùng để báo không thông mạch). Số ohm thực tế hiển thị cho một fuse còn tốt không quan trọng lắm, miễn là nó là một con số thấp tuỳ ý.

Vậy giờ ta đã thấy cách dùng multimeter để đo điện áp, điện trở và dòng điện, còn gì nữa cần biết không? Rất nhiều! Giá trị và khả năng của thiết bị đo đa năng này sẽ càng rõ khi bạn có thêm kỹ năng và quen dùng nó. Không gì thay thế được việc thực hành thường xuyên với những thiết bị phức tạp như thế này, nên hãy thoải mái thử nghiệm trên các mạch chạy pin (battery-powered) an toàn.

- **ÔN TẬP:**
- Một meter có khả năng kiểm tra điện áp, dòng điện và điện trở được gọi là *multimeter*,
- Vì điện áp luôn mang tính tương đối giữa hai điểm, một meter đo điện áp (voltage-measuring) (”voltmeter”) phải được nối vào hai điểm trong mạch để có kết quả đọc tốt. Hãy cẩn thận không để hai đầu que đo trần chạm vào nhau khi đo điện áp, vì việc này sẽ tạo ra ngắn mạch (short-circuit)!
- Hãy nhớ luôn kiểm tra cả điện áp AC và DC khi dùng multimeter để kiểm tra sự có mặt của điện áp nguy hiểm trên một mạch. Hãy chắc chắn kiểm tra điện áp giữa mọi tổ hợp cặp (pair-combinations) conductor, kể cả giữa từng conductor và ground!
- Khi ở chế độ đo điện áp (voltage-measuring) (”voltmeter”), multimeter có điện trở rất cao giữa các dây đo của nó.
- Đừng bao giờ thử đọc điện trở hay sự thông mạch bằng multimeter trên một mạch đang có điện. Tốt nhất thì kết quả điện trở bạn đọc được từ meter sẽ không chính xác, còn tệ nhất thì meter có thể bị hỏng và bạn có thể bị thương.
- Các meter đo dòng điện (”ammeter”) luôn được nối vào mạch sao cho electron phải chảy *qua* meter.
- Khi ở chế độ đo dòng điện (current-measuring) (”ammeter”), multimeter gần như không có điện trở giữa các dây đo của nó. Điều này nhằm cho phép electron chảy qua meter với ít khó khăn nhất có thể. Nếu không như vậy, meter sẽ thêm điện trở vào mạch, do đó ảnh hưởng tới dòng điện.

## 3.10 Dữ liệu về điện giật

Bảng các dòng điện và các tác động khác nhau lên cơ thể được lấy từ các nguồn trực tuyến (Internet): trang an toàn của Massachusetts Institute of Technology (website: `(http://web.mit.edu/safety)`), và một sổ tay an toàn do Cooper Bussmann, Inc xuất bản (website: `(http://www.bussmann.com)`). Trong sổ tay Bussmann, bảng này được đặt tiêu đề rất thích hợp là *Deleterious Effects of Electric Shock* (Các tác động có hại của điện giật), và được ghi công cho ông Charles F. Dalziel. Tìm hiểu thêm cho thấy Dalziel vừa là một nhà tiên phong khoa học vừa là một chuyên gia có uy tín về tác động của điện lên cơ thể người.

Bảng trong sổ tay Bussmann hơi khác so với bảng có từ MIT: với ngưỡng cảm nhận DC (nam), bảng MIT cho 5.2 mA còn bảng Bussmann cho con số lớn hơn một chút là 6.2 mA. Ngoài ra, với ngưỡng ”không thể buông ra” AC 60 Hz (nam), bảng MIT cho 20 mA còn bảng Bussmann cho con số nhỏ hơn là 16 mA. Vì tôi chưa có được bản gốc nghiên cứu của Dalziel, các số liệu dẫn ở đây là thận trọng: tôi đã ghi các giá trị thấp nhất vào bảng của mình ở những chỗ các nguồn dữ liệu khác nhau.

Tất nhiên, những khác biệt này chỉ mang tính học thuật. Điểm chính ở đây là dòng điện có độ lớn tương đối nhỏ qua cơ thể có thể gây hại, nếu không nói là gây chết người.

Dữ liệu về điện trở của các điểm tiếp xúc trên cơ thể được lấy từ một trang an toàn (tài liệu 16.1) của Lawrence Livermore National Laboratory (website `(http://www-ais.llnl.gov)`), dẫn Ralph H. Lee làm nguồn dữ liệu. Công trình của Lee được liệt kê ở đây trong một tài liệu có tiêu đề ”Human Electrical Sheet,” soạn khi ông là IEEE Fellow tại E.I. duPont de Nemours & Co., và cả trong một bài báo có tiêu đề ”Electrical Safety in Industrial Plants” trên tạp chí *IEEE Spectrum* số tháng 6 năm 1971.

Dành cho những ai tò mò về chuyện rùng rợn, các thí nghiệm của Charles Dalziel tiến hành tại University of California (Berkeley) bắt đầu với một khoản tài trợ của bang để nghiên cứu tác động lên cơ thể của dòng điện dưới mức gây chết (sub-lethal). Phương pháp thử nghiệm của ông như sau: các tình nguyện viên nam và nữ khoẻ mạnh được yêu cầu cầm một sợi dây đồng bằng một tay và đặt tay kia lên một tấm đồng thau tròn. Sau đó một điện áp được đặt giữa sợi dây và tấm đồng thau, khiến electron chảy qua cánh tay và ngực của người thử. Dòng điện được ngắt, rồi tiếp tục lại ở mức cao hơn. Mục tiêu ở đây là xem người thử có thể chịu được bao nhiêu dòng điện mà vẫn giữ tay áp vào tấm đồng thau. Khi đạt tới ngưỡng này, các trợ lý phòng thí nghiệm dùng sức giữ tay người thử tiếp xúc với tấm đồng thau và dòng điện lại được tăng lên. Người thử được yêu cầu buông sợi dây đang cầm, để xem ở mức dòng điện nào thì sự co cơ không tự chủ (tetanus, co cứng cơ) khiến họ không thể làm vậy. Với mỗi người thử, thí nghiệm được tiến hành bằng DC và cả AC ở nhiều tần số khác nhau. Hơn hai chục tình nguyện viên đã được thử nghiệm, và các nghiên cứu sau đó về rung tim được tiến hành trên động vật.

## 3.11 Những người đóng góp

Những người đóng góp cho chương này được liệt kê theo thứ tự thời gian đóng góp, từ gần đây nhất tới đầu tiên. Xem Phụ lục 2 (Contributor List) để biết ngày tháng và thông tin liên hệ.

**Jason Starck** (tháng 6 năm 2000): định dạng tài liệu HTML, giúp ấn bản thứ hai trông đẹp hơn nhiều (better-looking).

## Tài liệu tham khảo

[1] Robert S. Porter, MD, biên tập, “The Merck Manuals Online Medical Library”, “Electrical Injuries,” tại `http://www.merck.com/mmpe/sec21/ch316/ch316b.html`
