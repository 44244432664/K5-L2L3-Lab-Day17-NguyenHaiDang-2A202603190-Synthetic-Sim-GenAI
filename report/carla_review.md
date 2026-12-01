# Report review lô ảnh CARLA

Kịch bản của lô: [S-01 trong SCENARIO.md](../SCENARIO.md). Review đủ 30 ảnh RGB và ảnh [nhãn mô phỏng](../labels_carla/README.md), đối chiếu `labels_carla/objects.json`, instance mask và class mask; không dùng nhãn cũ `data/class_pack/road/qc/v1.json`.

Box được đánh giá theo **phần nhìn thấy**. Box giao nhau không tự động là lỗi: người đứng trước xe buýt vẫn có box nằm trong box xe buýt, còn mask xe buýt cần loại phần người che. `bbox_xywh: null`, 0 pixel và visibility 0 là đối tượng không nhìn thấy, không phải một box bị bỏ sót. Visibility cũng không đo độ sáng hoặc độ dễ nhận diện. Các đề xuất giữ/lọc dưới đây phục vụ lần xuất dữ liệu huấn luyện sau; giữ nguyên bộ nhãn nguồn.

Các nhận xét về mưa, tiếp xúc mặt đường và che khuất dựa trên ảnh. Không suy ra chính xác khoảng cách 10–12 m, góc mặt trời, seed, số actor toàn bản đồ hay chuyển động chỉ từ một ảnh tĩnh. Mức “tối đa 40 xe, 20 người” trong S-01 không có nghĩa từng ảnh phải thấy đủ số đó.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời xám tối, đường có vùng phản sáng; xe buýt nằm ngang giữa đường, người áo nâu hiện trọn thân trước nửa phải thân xe. Nhà cao tầng đỏ bên trái và nhà trắng bên phải tạo nền khá sáng. Đúng bố cục xe buýt và người phía trước của S-01, nhưng chưa thấy ca người vừa ló khỏi xe; hạt mưa không rõ.
- Nhận xét nhãn: Box/mask `bus #1` và `person #3` bám hình xe, đầu và chân người; visibility lần lượt 0.986 và 1.000. Giữ cả hai, không lọc người chỉ vì box chồng box xe buýt. Các xe có box null không thể coi là xe nhìn thấy bị thiếu nhãn; chưa thấy vật rõ nào khác cần thêm box.
- Cần cải thiện kịch bản: Dịch điểm xuất phát người về phía khuất sau đầu xe, lấy thêm các mốc visibility khoảng 0.2, 0.5 và 1.0 thay vì chỉ lúc đã ra giữa đường; thử mưa 42/70 để kiểm tra dấu hiệu mưa trên nền sáng này.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hẹp sát tường đá bên phải, cây bên trái che một phần cửa sổ và thân sau xe buýt; người đi trước bánh trước phía phải. Đèn đường và mặt đường ướt phản sáng rõ hơn ảnh 01, song chưa thấy mưa rơi rõ. S-01 đạt bố cục cơ bản, còn xe buýt chắn từ vỉa hè trái gần sang tường phải khiến vị trí dừng cần xem lại.
- Nhận xét nhãn: Mask xe buýt chừa phần cây che, visibility 0.938; box bao vùng xe còn thấy là hợp lý. Người có box 48×145 px, visibility 1.000, đủ lớn để giữ; thân tối không đồng nghĩa bị che. Chưa thấy thêm người hoặc xe rõ ràng ngoài hai nhãn này.
- Cần cải thiện kịch bản: Chọn đoạn đường rộng hơn hoặc đổi yaw xe buýt từ gần 90° xuống khoảng 60–75° so với hướng camera, kiểm tra khoảng hở với tường và vỉa hè; giữ một số frame có cây che để thử khả năng nhận diện.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt ngang tại giao lộ rộng, nhiều cột đèn, nhà trắng phía sau; người đứng trước vùng giữa xe gần vạch vàng. Trời chập tối và đường phản sáng phù hợp một phần S-01, nhưng không có giao thông nhìn thấy đi kèm và người gần như hoàn toàn lộ ra. Bóng tiếp xúc bánh xe với đường khá yếu, tạo cảm giác xe nổi nhẹ.
- Nhận xét nhãn: Hai box bám sát xe buýt và người 40×120 px; visibility xe 0.987, người 0.999. Mask tách được chân người khỏi nền đường và thân xe. Giữ hai đối tượng; không có bằng chứng nhìn thấy một xe con phía trước trong frame này.
- Cần cải thiện kịch bản: Cho xe con chạy qua nhánh giao lộ để có thêm mẫu `car`, đồng thời kiểm tra cao độ bánh xe và chờ xe ổn định vật lý trước khi chụp; ghi thêm frame người còn khuất ở mép xe.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây lớn bên trái che đuôi xe buýt; người ở sát vỉa hè trái, xe con đỏ hiện rõ trên đường nhánh bên phải. Đèn sáng trên tường, mặt đường có phản chiếu. Có đủ ba lớp của S-01 nhưng người đang gần đuôi xe trong ảnh, chưa thể hiện rõ việc bất ngờ xuất hiện từ sau đầu xe.
- Nhận xét nhãn: `bus #1` visibility 0.926, mask tránh cây và người; `person #3` visibility 1.000, `car #16` 129×39 px và visibility 1.000. Ba box ôm phần nhìn thấy, giữ cả ba; xe con thấp theo phối cảnh không phải lý do lọc. Chưa thấy đối tượng rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ xe con ở đường nhánh để tạo xung đột giao thông, nhưng chuyển đường đi người từ phía khuất đầu xe sang lòng đường; thay vị trí camera lệch trái/phải khoảng 0.5 m để biến thiên mức cây che.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, gần phủ chiều ngang đường; bánh trước nằm gần vỉa hè phải có chậu hoa, người áo nâu ở giữa làn. Đèn và đường ẩm thấy rõ, mưa rơi còn khó nhận ra. Đúng người trước xe buýt của S-01, nhưng khoảng hở dưới bánh và bóng tiếp xúc khiến tư thế xe trông thiếu tự nhiên.
- Nhận xét nhãn: Box/mask xe buýt và người 46×156 px bám vật, giữ lại. `car #4` chỉ còn dải 77×5 px dưới thân xe, visibility 0.012: box nhỏ là đúng vùng lộ ra, không nên nới thành toàn xe; đề xuất lọc khỏi tập phát hiện thông thường. Chưa thấy xe rõ nào khác thiếu box.
- Cần cải thiện kịch bản: Đặt lại transform xe để cả bốn bánh tiếp xúc mặt đường và không trèo vỉa hè; dịch xe con sang ngang 1–2 m để tăng phần nhìn thấy thay vì chỉ để lại một dải 5 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang đoạn đường cong trước nhà trắng mái đỏ và hàng rào; người ở nửa phải xe, hiện cả đầu và chân. Nền tối hơn nhưng thân xe vẫn sáng, đường ẩm có ánh đèn; chưa thấy mưa mạnh. S-01 đạt xe buýt chắn tầm nhìn nhưng người chính đã lộ hoàn toàn, khung hình khá vắng.
- Nhận xét nhãn: `bus #1` visibility 0.985 và `person #3` 44×138 px, visibility 1.000; box xe bao cả gương, mask người tách được khỏi xe và nền tối. Giữ cả hai; không thêm box cho những actor chỉ tồn tại trong metadata mà không có pixel nhìn thấy.
- Cần cải thiện kịch bản: Thêm người thứ hai đi từ phía sau đầu xe trong đoạn cong, chụp trước và sau khi lộ thân; thử tốc độ đi bộ 0.8 và 1.5 m/s để tránh lặp đúng một tư thế.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt nằm ngang cạnh nhà đỏ, người chính ở giữa đường; một xe mui trần xanh bị cắt ở biên trái, một phần xe khác lộ dưới gầm buýt. Mặt đường ướt và trời tối phù hợp S-01; tình huống nhiều xe tốt hơn ảnh 06 nhưng người vẫn hoàn toàn lộ ra.
- Nhận xét nhãn: Giữ xe buýt, người 38×119 px và `car #12` 207×71 px, visibility 0.935 dù xe bị cắt ở mép trái; box đã dừng đúng biên ảnh. `car #7` chỉ 82×18 px, visibility 0.183, nên lọc khỏi tập thông thường hoặc tách ca che khuất nặng. Mask xe con dưới gầm không phải mask rò của xe buýt.
- Cần cải thiện kịch bản: Dịch camera hoặc quỹ đạo xe trái để có cặp ảnh xe cắt biên/đủ thân; dịch xe dưới gầm ra khỏi vùng che để thu thêm visibility 0.3–0.7, đồng thời chụp người tại mép buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh dưới hầm/cầu có đèn trắng rất sáng và cột lớn bên trái; xe buýt gần chắn hết đường hẹp, người áo nâu ở phía trái bánh sau. Nền đường bóng ướt, nhưng mái che khiến ảnh này không chứng minh được mưa trực tiếp. Có bố cục S-01, ánh sáng nhân tạo chi phối và vị trí buýt sát tường phải cần kiểm tra.
- Nhận xét nhãn: Xe buýt visibility 0.986 và người 49×138 px, visibility 1.000, box/mask bám phần nhìn thấy; giữ cả hai. `car #2` 38×9 px, visibility 0.031, là mảnh xe dưới đuôi buýt, nên lọc khi xuất tập thông thường. Cột không che người trong frame này; không đánh dấu người bị che chỉ vì gần cột.
- Cần cải thiện kịch bản: Tách nhóm dưới mái che khỏi nhóm ngoài trời mưa, bổ sung frame ở cửa hầm; điều chỉnh vị trí buýt cách tường tối thiểu khoảng 0.5 m và tránh đặt ngang kín toàn lòng đường.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt ngang trước nhà trắng nhiều cửa sổ, bên phải có cột gạch; người ở nửa phải xe, đang đặt chân gần vạch làn. Đường sáng và bóng, bầu trời tối, mưa rơi không rõ. S-01 đúng về người trước xe nhưng thiếu xe con nhìn thấy và thiếu pha người còn bị che; bánh xe trông ít gắn với bóng mặt đường.
- Nhận xét nhãn: Hai box bao xe buýt và người 43×133 px, visibility tương ứng 0.988 và 1.000; mask không tô sang cột gạch hoặc nhà. Giữ cả hai, chưa thấy vật rõ cần bổ sung; không suy ra thiếu xe chỉ vì kịch bản có yêu cầu xe khác.
- Cần cải thiện kịch bản: Thêm xe con trong nhánh đường trái và đổi thời điểm chụp khi nó còn nhìn thấy; kiểm tra bánh xe, bật mô phỏng ổn định trước chụp, và giảm phơi sáng một mức để thử độ khó ban đêm.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Bối cảnh đường cong khu dân cư, nhà thấp và cây tối; xe buýt đặt ngang qua khúc cong, người ở phía bánh sau bên trái. Đèn xe rọi về phía phải, đường chỉ có phản sáng nhẹ. Phù hợp bố cục S-01 nhưng mưa yếu về mặt thị giác, giao thông vắng; bóng xe và bánh trước có cảm giác không tiếp xúc đường rõ.
- Nhận xét nhãn: `bus #1` visibility 0.980 và `person #3` 45×129 px, visibility 1.000; mask/box tách thân người khỏi bánh xe dù hai box chồng nhau. Giữ hai đối tượng; chưa thấy người hay xe rõ nào khác bị bỏ nhãn.
- Cần cải thiện kịch bản: Chọn điểm dừng buýt trên đoạn phẳng trước khúc cong, điều chỉnh cao độ theo mặt đường; lấy thêm người từ sau xe ở cả hướng trái và phải để tránh chỉ một hướng băng đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng cạnh tường gạch, đèn đường và một cây lá vàng; xe buýt ngang, người nhỏ hơn đứng trước nửa phải xe. Có phản sáng ướt trên đường, không thấy hạt mưa rõ. S-01 có cặp xe buýt/người nhưng người không bị che, không có xe con hiện ra và nền khá trống.
- Nhận xét nhãn: Người 38×115 px, visibility 1.000, vẫn đủ kích thước để giữ; xe buýt visibility 0.989, box bao cả gương và mask tránh người. Bản ghi còn lại không có vùng nhìn thấy, không tạo box tưởng tượng. Chưa thấy thiếu nhãn trên vật rõ trong ảnh.
- Cần cải thiện kịch bản: Bổ sung một xe con đi ngược chiều và nhóm người 2–3 người ở vỉa hè; thay blueprint người chính bằng người có vóc dáng và trang phục khác, giữ một phần mẫu cùng nền để so sánh.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt lớn chiếm gần hết đường giữa các dãy nhà nhiều tầng; người ở trước bánh sau phía trái, có phản sáng mạnh ở vạch vàng. Trời tối nhưng thân xe rất sáng, hạt mưa không rõ. Đạt bố cục chắn ngang của S-01, song xe buýt vẫn có tư thế khá giống các ảnh khác và không có người vừa ló ra.
- Nhận xét nhãn: Giữ xe buýt visibility 0.978 và người 52×146 px, visibility 1.000. Mask bám đường viền tóc, chân người và bánh xe; box người chồng vùng bánh sau nhưng người ở phía trước nên không phải nhãn sai. Chưa phát hiện vật rõ bị thiếu box.
- Cần cải thiện kịch bản: Tạo ba mức cự ly xe buýt khoảng 8/12/16 m và yaw 60/75/90° thay vì chỉ thay nền; kết hợp thời điểm người ở mép trái thân xe để tạo nhiều tỷ lệ che khuất.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt ngang sát tường đá phải, vệt đèn tròn rất sáng trên tường; người giữa đường, một phần xe ở mép trái đuôi buýt và một dải xe dưới gầm. Đường có phản sáng và nền tối phù hợp S-01, nhưng người vẫn lộ toàn thân; bố trí xe buýt sát tường hạn chế đường băng qua.
- Nhận xét nhãn: Giữ xe buýt visibility 0.989 và người 36×113 px, visibility 1.000. `car #2` 80×6 px, visibility 0.028 nên lọc. `car #17` 23×29 px vượt khoảng 20 px mỗi chiều nhưng visibility chỉ 0.265, chỉ giữ trong nhóm che khuất có rà soát; không coi đây là một xe hoàn chỉnh dễ học. Các mảnh xe đều đã có nhãn.
- Cần cải thiện kịch bản: Dịch buýt ra khỏi tường và dịch xe phía trái thêm 1–2 m để tạo các mẫu lộ 30–70%; giảm độ chói đèn trên tường hoặc đổi góc đèn nhằm tránh điểm sáng lấn át người.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cùng dạng nền tường đá và nhà thấp như ảnh 04, xe con đỏ lớn ở biên phải, người ở trước nửa trái buýt. Đèn chiếu sáng đường ẩm; không thấy mưa rõ. Có đủ ba lớp và giao thông cắt ngang của S-01, nhưng cảnh và người chính lặp lại, người chưa bị che.
- Nhận xét nhãn: Giữ `bus #1` visibility 0.987, `person #3` 48×140 px, visibility 1.000 và `car #14` 181×59 px, visibility 0.968. Box xe con kết thúc tại x=959 vì xe ra ngoài biên phải; không kéo box ra ngoài ảnh. Mask phân biệt xe con với vùng đèn trên đường, chưa thấy thiếu nhãn rõ.
- Cần cải thiện kịch bản: Lấy chuỗi xe đỏ trước/trong/sau khi vào biên ảnh, đồng thời thay blueprint người và vị trí băng đường; đổi một phần seed sau khi lưu cấu hình gốc 1729 để tăng đa dạng.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn ngang đường hẹp có tường đá phải và vỉa hè nhô bên trái; người gần bánh trước, sát mép đầu xe bên phải ảnh. Mặt đường bóng dưới đèn, trời tối nhưng chưa thấy mưa rõ. Đây là vị trí người gần mép xe hợp S-01 hơn ảnh người ở giữa thân, tuy nhiên người vẫn lộ gần trọn vẹn.
- Nhận xét nhãn: Người 38×122 px, visibility 0.999, box ôm cả đầu và chân; xe buýt visibility 0.981, mask tránh người. Giữ cả hai; người đứng trước bánh không có nghĩa bánh che người. Chưa thấy xe hoặc người khác rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ bố cục này nhưng chụp sớm hơn khi người còn ở phía khuất đầu buýt, đặt các mốc lộ 20/50/100%; thêm biến thể băng đường sang hướng ngược lại và tránh đặt buýt lấn vỉa hè trái.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt ngang cạnh khu dân cư có ghế, hàng cây và thùng rác; người chính trước bánh trước, thêm một người áo xanh đứng trên vỉa hè phải. Đường ướt phản sáng, nền tối nhưng cả hai người khá rõ. S-01 có thêm người phụ, tuy nhiên người phụ nằm ngoài mép xe và không tạo ca khuất sau buýt.
- Nhận xét nhãn: Hai người đều được gán: `person #3` 48×145 px, visibility 0.999 và `person #7` 53×187 px, visibility 1.000; xe buýt visibility 0.978. Box/mask bám tóc, tay, chân, không nhầm thùng rác với người; giữ cả ba đối tượng. Chưa thấy người rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Cho người áo xanh bước từ vỉa hè vào vùng khuất đầu xe rồi mới xuất hiện, thay thời gian xuất phát lệch người chính 0.5–1.5 giây; bổ sung nhiều vóc dáng và trang phục thay vì chỉ một người phụ đứng yên.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buýt gần ngang đường cạnh tường gạch và mái ngói; người ở phía bánh sau, sát vạch vàng, đường có mảng phản sáng khá lớn bên trái. Trời tối phù hợp S-01 nhưng không có hạt mưa rõ hoặc xe con nhìn thấy; người lại lộ toàn thân. Bóng dưới xe yếu so với khoảng sáng quanh bánh.
- Nhận xét nhãn: Giữ xe buýt visibility 0.984 và người 53×148 px, visibility 1.000. Box người sát tóc và giày, mask xe không lấn vào người; box chồng vùng bánh sau là phù hợp thứ tự che. Chưa phát hiện vật nhìn thấy rõ nào thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra tiếp xúc bánh/đường, rồi thay tuyến người từ phía khuất đầu buýt; thử mưa 70 và mặt đường ướt cao hơn ở ngoài mái che để tạo dấu hiệu mưa rõ hơn các mảng bóng hiện tại.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất lớn, đầu xe ở bên phải gần hàng rào trắng và cây xanh; người chính trước thân xe, phía dưới có mũi tên rẽ trên mặt đường. Đèn làm đường bóng và sáng, chưa thấy mưa mạnh. Đúng bố cục S-01 nhưng cảnh giao thông trống và thiếu che khuất người, tư thế buýt bắc ngang gần hai vỉa hè khá gượng.
- Nhận xét nhãn: Box/mask xe buýt visibility 0.986 và người 52×163 px, visibility 1.000, bao sát phần nhìn thấy. Giữ hai đối tượng; kích thước người lớn giúp rà rõ đường viền tay và hai chân. Hàng rào, cây không phải đối tượng cần box trong ba lớp.
- Cần cải thiện kịch bản: Giảm yaw buýt xuống khoảng 60° để có cách đỗ tự nhiên hơn, cho người tiến từ phía khuất ra trước đầu xe; thêm xe con ở làn còn lại và lấy cả frame xe con chưa bị buýt che.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ rộng với nhiều đèn tín hiệu đỏ và dãy nhà gạch; người hiện nghiêng khá hẹp trước giữa buýt. Đường ướt phản sáng đèn, trời tối, phù hợp phần đêm/đường ướt của S-01. Giao lộ lại vắng, người không bị buýt che nên chưa thể hiện ca hiếm đột ngột xuất hiện.
- Nhận xét nhãn: Người có box hẹp 27×126 px nhưng visibility 1.000, phù hợp dáng nghiêng; giữ, không nới chiều ngang hoặc lọc vì nhầm với che khuất. Xe buýt visibility 0.988, mask/box bám xe và chừa người. Không thấy thêm đối tượng rõ cần bổ sung.
- Cần cải thiện kịch bản: Thêm quỹ đạo băng chéo 30–45° và người quay mặt/hướng đi khác để đa dạng hình dạng; cho xe con dừng tại đèn đỏ trong tầm camera, vẫn giữ một phần cảnh vắng làm đối chứng.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Buýt ngang dưới kết cấu cầu trên cao, cột tròn ở bên phải và nhà sát hai bên; người trước nửa phải xe. Mặt đường phản sáng mạnh, dầm cầu sáng hơn bầu trời. Có người trước buýt đúng S-01 nhưng mái che làm dấu hiệu mưa không rõ, không có người phụ khuất sau xe.
- Nhận xét nhãn: Giữ `bus #1` visibility 0.986 và `person #3` 41×128 px, visibility 1.000. Cột nằm cạnh đầu buýt, không che người; mask xe chừa phần người đứng trước. Hai box phù hợp phần nhìn thấy, chưa thấy thiếu nhãn rõ.
- Cần cải thiện kịch bản: Chạy cùng bố cục ở dưới cầu và ngoài mép cầu để so sánh ánh sáng/mưa; dịch buýt cách cột tối thiểu khoảng 0.5 m, thêm chuỗi người đi từ sau đầu xe ra vùng được đèn chiếu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con tối màu ló ở bên trái đuôi buýt, đèn pha hắt lên đường; người chính đứng phía trái, trước bánh sau. Bối cảnh gần cầu trên cao/giao lộ, trời tối và đường ướt phù hợp S-01. Có xe khác tương tác nhưng người vẫn hoàn toàn lộ; buýt chiếm gần kín đường.
- Nhận xét nhãn: Giữ xe buýt visibility 0.985, người 54×154 px, visibility 1.000 và `car #4` 129×77 px, visibility 0.580: phần xe còn thấy đủ rõ dù bị buýt che. `car #2` chỉ 6×2 px, visibility 0.001, nên lọc; nhãn overlay làm tròn 0.00 không có nghĩa bản ghi này hoàn toàn không còn pixel. Không nới box mảnh này thành toàn xe.
- Cần cải thiện kịch bản: Dịch xe con trái theo các bước khoảng 1 m để lấy visibility 0.3/0.6/1.0, đồng thời lấy frame người xuất hiện ở mép buýt; giảm số mẫu chỉ khác nền nhưng cùng bố cục buýt ngang/người rõ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm sáng đèn, cột lớn tiền cảnh trái che một phần đuôi buýt, người đứng trước bánh trước ở vùng sáng hơn. Đường tối và bóng, không thấy mưa trực tiếp do mái che. S-01 có người trước buýt, nhưng che khuất chính rơi vào xe buýt chứ không phải người.
- Nhận xét nhãn: Xe buýt visibility 0.862; mask loại cột tiền cảnh, box vẫn bao các phần xe còn thấy là đúng. Người 44×137 px, visibility 1.000, hiện đủ tay chân, giữ cả hai đối tượng. Không tô bù phần buýt sau cột và không gọi phần xe mất sau cột là thiếu mask.
- Cần cải thiện kịch bản: Đổi thời điểm người đi ngang mép cột để có cặp người bị che và đã lộ, đồng thời giữ một nhóm người chỉ bị buýt che; chuyển một phần lượt chạy ra cửa hầm để kiểm tra mưa ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt lớn chắn ngang dưới cầu có dầm vàng, bên phải là nhà gạch/cửa kính, bên trái có ghế và cây bụi. Người áo nâu giữa làn, mặt đường phản sáng mạnh. Đạt bố cục S-01 nhưng cảnh dưới mái che và khá sáng, thiếu dấu hiệu mưa rơi, thiếu xe con nhìn thấy và người khuất.
- Nhận xét nhãn: Box/mask xe buýt visibility 0.984 và người 49×153 px, visibility 1.000 bám vật; giữ cả hai. Các hình ghế/cột nhìn qua kính buýt không phải người đứng ngoài bị bỏ nhãn; chưa có bằng chứng rõ về đối tượng cần thêm box.
- Cần cải thiện kịch bản: Đổi vị trí dừng từ dưới dầm ra khoảng trống cạnh cầu, giữ cự ly camera tương tự để so sánh; thay blueprint/trang phục người và thêm xe con ở làn bên, kiểm tra tiếp xúc bánh xe trước chụp.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm rất lớn ở giữa ảnh chia xe buýt thành hai phần, người tối gần như thành bóng đen trước mặt cột; đường hầm uốn cong bên phải có đèn và phản chiếu. Đây là ca khó về ánh sáng/che xe trong S-01, nhưng người nằm trước cột chứ không bị cột che, và không thấy mưa trực tiếp.
- Nhận xét nhãn: `bus #1` visibility 0.660, mask tách thành các vùng hai bên cột; box 628×274 px bao khoảng giữa có cột là hợp lý với box bao vùng nhìn thấy. `person #3` 53×150 px, visibility 1.000: giữ làm ca người tối, không lọc vì nhầm độ tối với che khuất. Mask vẫn có đủ hình người; chưa thấy vật rõ thiếu nhãn.
- Cần cải thiện kịch bản: Tăng phơi sáng thử khoảng +0.5 đến +1 EV hoặc thêm đèn xe để có cặp sáng/tối, giữ cả bản khó; dịch camera ngang khoảng 1 m để thay mức cột che buýt và cho người thực sự đi từ phía sau cột/xe ra.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch qua đường, buýt ngang phía sau vạch; người tối ở gần đầu buýt bên phải, một xe đỏ chỉ lộ phần đầu bên phải xe buýt. Đường ướt và nền tối rõ hơn nhiều ảnh, phù hợp S-01; người vẫn không bị che, chưa thấy hạt mưa đủ rõ để xác nhận mức mưa 42.
- Nhận xét nhãn: Giữ xe buýt visibility 0.987, người 33×117 px, visibility 1.000 và `car #6` 57×36 px, visibility 0.457 vì phần xe lộ còn nhận ra. `car #2` chỉ 3×3 px, visibility 0.002, nên lọc khỏi tập thông thường; overlay làm tròn thành 0.00. Box/mask bám phần nhìn thấy, không mở rộng qua vùng buýt che.
- Cần cải thiện kịch bản: Cho người băng theo vạch qua đường từ phía khuất đầu xe, thêm biến thể mặc áo tối/sáng; dịch xe đỏ thêm 1 m sang phải để có cặp che một phần/đủ thân dưới cùng ánh sáng.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt chắn ngang dưới cầu với dầm vàng kéo dài về trái; người giữa đường trước bánh sau, nhà và tường gạch ở bên phải. Đường sáng bóng, trời tối ở phần không có mái. Đúng bố cục người/buýt của S-01 nhưng lại lặp cảnh dưới cầu, người rõ và xe khác chỉ rất xa.
- Nhận xét nhãn: Giữ xe buýt visibility 0.987 và người 48×146 px, visibility 1.000; box/mask bám vật. `car #4` ở xa bên trái chỉ 9×4 px dù visibility 1.000, nên lọc vì quá nhỏ; đây là ví dụ visibility cao vẫn không đủ để giữ mọi box. Chưa thấy xe gần hoặc người khác rõ bị thiếu nhãn.
- Cần cải thiện kịch bản: Đưa quỹ đạo xe con xa lại gần để box đạt ít nhất khoảng 20 px mỗi chiều, thu thêm xe ở 20–40 m; chuyển một phần lượt chạy ra ngoài mái cầu và thay thời điểm chụp người ở mép buýt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường hẹp giữa tường tối bên trái và tường sáng bên phải; góc tường trái che đuôi buýt, người áo nâu rất tối ngay trước vùng đuôi xe. Đường ướt phản sáng, độ tương phản người thấp. S-01 có xe buýt chắn tầm nhìn, nhưng người vẫn lộ toàn thân, che khuất thực tế rơi vào xe buýt.
- Nhận xét nhãn: Xe buýt visibility 0.797, mask không phủ bức tường trái, box bao phần xe còn thấy. Người có box hẹp 29×131 px và visibility 1.000, giữ làm mẫu tối; không suy ra visibility thấp từ việc khó nhìn bằng mắt. Chưa thấy đối tượng rõ nào khác thiếu nhãn.
- Cần cải thiện kịch bản: Dời camera ra khỏi góc tường 0.5–1 m để có biến thể mức che buýt, tạo thêm người ở bên phải đầu xe với các mức che thực sự; giữ một số ảnh tối nhưng bổ sung cặp phơi sáng +0.5 EV để kiểm tra khả năng nhận diện.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt lớn ngang đường giữa các nhà nhiều tầng; người chính sát đầu xe bên phải, thêm người áo kẻ đứng trên vỉa hè phải ở xa hơn. Mặt đường ướt phản sáng, trời tối nhưng người tương đối rõ. S-01 có người phụ, tuy nhiên cả hai đều lộ, người phụ không nằm sau xe buýt.
- Nhận xét nhãn: `person #3` 53×152 px, visibility 1.000 và `person #29` 40×92 px, visibility 0.999 đều được gán đầy đủ; xe buýt visibility 0.980. Giữ cả ba, người xa vẫn đủ kích thước. Mask/box tách được người phụ khỏi nền cửa tối, không thấy thiếu người rõ.
- Cần cải thiện kịch bản: Cho người áo kẻ đi từ vỉa hè vào phía khuất đầu buýt, lệch thời gian xuất hiện người chính khoảng 1 giây; giữ một số frame hai người lộ cùng lúc và thêm frame một người còn bị xe che.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Buýt ngang trước giao lộ có nhiều đèn tín hiệu, cột trắng bên phải; người áo nâu ở phía bánh sau, đường có những mảng phản sáng như ô vuông khá đều. Có trời tối/đường ướt của S-01 nhưng hiệu ứng phản chiếu hơi nhân tạo, người chưa bị che và giao thông nhìn thấy rất ít.
- Nhận xét nhãn: Giữ xe buýt visibility 0.982 và người 40×131 px, visibility 1.000. Người hơi nhòe ở RGB nhưng mask/box vẫn bao đúng vùng nhìn thấy; nhòe không phải che khuất. Không có thêm xe rõ ngoài buýt để kết luận thiếu nhãn.
- Cần cải thiện kịch bản: Thay mức ướt và vũng nước giữa các lượt, thử giảm motion blur để có cặp nhòe/rõ, cho xe con dừng gần đèn tín hiệu và chụp người khi còn ở phía khuất xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt ngang trên đường hẹp sát tường đá phải, vệt đèn tròn trên tường rất mạnh; người ở trước nửa phải xe, một dải xe con lộ dưới đuôi buýt. Có đường ẩm và trời tối đúng một phần S-01, nhưng nền lặp nhiều ảnh 13/15 và người chính vẫn hoàn toàn lộ.
- Nhận xét nhãn: Box/mask xe buýt visibility 0.985 và người 38×117 px, visibility 1.000 bám phần nhìn thấy, giữ lại. `car #2` chỉ 81×11 px, visibility 0.094, nên lọc khỏi tập thông thường hoặc dành riêng để rà ca che nặng; không kéo box qua phần bị buýt che. Dải xe đã có nhãn, chưa thấy thiếu vật rõ.
- Cần cải thiện kịch bản: Đổi điểm dừng khỏi sát tường và đổi hướng đèn để giảm vùng chói; dịch xe con sang trái khoảng 1–2 m cho lộ đủ thân hơn, rồi chụp người ở các mốc trước/trong/sau khi ra khỏi đầu buýt.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:** (1) Lô có xe buýt chắn ngang và người ở phía trước nhưng thiếu đúng pha người bị buýt che rồi ló ra: cả 30 người chính `#3` có visibility 0.999–1.000. Hai người phụ chỉ xuất hiện ở ảnh 16 và 28, cũng gần như thấy toàn bộ. (2) Tất cả ảnh dùng buýt trắng/xanh rất lớn, gần ngang camera và người chính áo nâu giống nhau; nhiều nền tường đá, hầm và cầu lặp lại. Một số vị trí xe sát cột/tường/vỉa hè hoặc bóng tiếp xúc bánh yếu khiến bố trí kém tự nhiên. (3) Có đường bóng ướt và trời tối/chập tối, nhưng mưa rơi không nổi bật; nhóm dưới mái che sáng đèn chưa đại diện tốt cho đêm mưa ngoài trời. Phần lớn frame chỉ có hai đối tượng chính nhìn thấy, còn nhiều nhãn `car` chỉ là mảnh nhỏ, nên độ đa dạng giao thông hữu ích còn thấp. Điều này không chứng minh số actor toàn bản đồ vi phạm mức tối đa của S-01.

- **Tình huống còn thiếu:** Người vừa lộ đầu/nửa thân khỏi đầu hoặc đuôi buýt; người thứ hai thực sự còn khuất sau xe; trẻ em, người cao tuổi và nhiều trang phục/vóc dáng; xe con nhìn rõ ở nhiều cự ly thay vì mảnh dưới gầm; buýt đỗ chéo tự nhiên hoặc dọc lề; ngoài trời có mưa rõ, đêm ít đèn, sương/ngược sáng và dòng giao thông đông. Bối cảnh Việt Nam với ngõ hẹp, mật độ xe hai bánh, nhà phố và biển hiệu cũng chưa được thể hiện rõ, nên là hướng bù của phần ảnh AI.

- **Đề xuất kịch bản cho lần chạy sau:** Giữ một nhóm đối chứng theo cấu hình S-01 (Town03, seed 1729, mặt trời −8°, mưa 42, mây 66, sương 12, camera 960×540/FOV 90°). Với các nhóm bổ sung, thử yaw buýt 60/75/90° và cự ly 8/12/16 m; chọn vị trí trên mặt đường có kiểm tra va chạm, tiếp xúc bánh và khoảng hở với cột/tường. Đặt đường đi người bắt đầu sau xe và lấy frame theo visibility khoảng 0.2/0.5/1.0 ở cả hai hướng, tốc độ 0.8/1.5 m/s, nhiều blueprint; có nhóm hai người xuất hiện lệch nhau 0.5–1.5 giây. So sánh mưa 42/70, mặt trời −8°/−15°, sương 12/40 và phơi sáng chênh ±0.5 EV ở ngoài trời/cửa hầm/dưới cầu. Thêm xe con vào vùng camera ở nhiều cự ly và một nhóm giao thông đông trong mức tối đa 40 xe, 20 người; đổi seed và vị trí sau khi lưu nhóm đối chứng. Các giá trị mới là đề xuất thử nghiệm, cần xem ảnh pilot trước khi sinh cả lô; ghi lại cấu hình thực tế và thời điểm chụp.

- **Đánh giá nhãn và hướng dùng dữ liệu:** 30 ảnh có 533 bản ghi đối tượng: 76 có pixel nhìn thấy (30 `bus`, 32 `person`, 14 `car`), 457 bản ghi có box null/0 pixel. Đối chiếu số học toàn bộ 30 cặp mask cho thấy box và `visible_pixels` khớp instance mask, class mask khớp lớp của từng instance; đây là kiểm tra tính nhất quán, không tự chứng minh mọi ranh giới đều hoàn hảo trên RGB. Qua các ảnh đã xem, chưa phát hiện một đối tượng ngoài xe nhìn thấy rõ mà thiếu nhãn; không kết luận về người sau kính buýt hoặc vùng không nhận ra. Có 8 box `car` có ít nhất một chiều dưới 20 px; đề xuất loại chúng khỏi tập phát hiện thông thường, còn `car #17` ảnh 13 (23×29 px, visibility 0.265) cần quyết định riêng trong nhóm che nặng. Giữ người tối ở ảnh 24/27 và xe bị che một phần nhưng còn đủ hình dạng; không áp dụng lọc visibility một cách máy móc. Chưa sửa/xóa nhãn nguồn. Không thể xác nhận cự ly, seed, số actor hay diễn biến băng đường nếu thiếu log/chuỗi thời gian tương ứng.
