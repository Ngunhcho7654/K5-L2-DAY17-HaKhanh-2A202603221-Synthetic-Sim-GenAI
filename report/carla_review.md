# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bầu trời xám kiểu chập tối và mặt đường có vệt bóng ẩm, nhưng gần như không thấy hạt mưa rơi dù S-01 đặt mưa 42 và sương 12. Xe buýt Fuso Rosa (`bus #1`) đậu quay ngang 90 độ chắn cả hai chiều đường và đè lên vạch vàng đôi; bánh trước bên phải đổ bóng yếu nên trông hơi hổng khỏi mặt nhựa. Người đi bộ (`person #3`) mặc bộ đồ màu be đi lộ toàn thân trước hông xe, quay mặt sang trái, hoàn toàn không bị che. Đoạn phố cạnh tòa chung cư đỏ cam bên trái trống trơn, sai lệch lớn với yêu cầu tối đa 40 xe và 20 người.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`, 579x242 px) bám sát thân xe; gương chiếu hậu nhô ra bên phải đẩy cạnh phải box rộng thêm một khoảng trống nhỏ. `person #3` (`vis=1.00`, 42x128 px) khớp khít. 14 đối tượng ẩn trong `objects.json` (`bbox_xywh=null`) đã được bỏ qua đúng.
- Cần cải thiện kịch bản: Xoay xe buýt chạy song song làn đường (lệch tối đa 15 độ) để hết kiểu chắn vuông góc. Đặt người đi bộ xuất phát từ mép đầu hoặc đuôi xe buýt để tạo pha bị che khuất. Nâng `precipitation` lên khoảng 60 đến 75 cho thấy rõ vệt mưa, đồng thời cho thêm ô tô lưu thông ở làn đối diện trong tầm nhìn camera.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ảnh bị lỗi xuyên vật thể (clipping) nặng. Xe buýt nằm ngang từ dải phân cách bên trái sang sát bức tường bê tông bên phải, thân xe đâm xuyên qua thân một cây xanh trên dải phân cách làm tán lá mọc ngay giữa cửa sổ đuôi xe. Mặt đường phản chiếu ánh đèn đường nhưng không rõ mưa rơi hay sương mù. `person #3` lặp lại đúng nhân vật mặc đồ màu be ở ảnh 01, đi lộ hoàn toàn sát bánh trước xe buýt. Không thấy ô tô con hay người đi bộ nào khác dù metadata ghi 39 đối tượng bị che phía sau.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.94`, 659x271 px) tự trừ phần thân và tán cây xuyên qua kính xe, trong khi box vẫn bao nguyên chiều dài xe. `person #3` (`vis=1.00`, 48x145 px) ôm sát người. Dù pixel nhãn đúng theo hình render, toàn bộ ảnh này nên loại khỏi tập huấn luyện vì lỗi xe xuyên cây.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) khi sinh xe buýt và khóa vị trí spawn vào waypoint trong lòng đường để xe khỏi leo lên dải phân cách hay xuyên cây. Đổi ngẫu nhiên mẫu nhân vật (`walker.pedestrian.*`) giữa các frame để tránh lặp lại mãi một người mặc đồ màu be.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có cột đèn đường hai bên, đèn tín hiệu đỏ phía góc phải và cụm nhà trắng ở hậu cảnh. Mặt đường ẩm bóng đèn; soi kỹ góc dưới trái chỉ thấy lác đác vài vệt mưa mảnh rất mờ, sương mù hầu như không nhận ra. Xe buýt nằm chắn ngang ngay giữa vạch vàng đôi mà không bật đèn pha hay xi nhan. `person #3` vẫn là nhân vật bộ đồ màu be quen thuộc, đi bộ về bên trái trước thân xe buýt, lộ hết toàn thân. Cả ngã tư rộng không có thêm xe cộ hay người đi bộ nào.
- Nhận xét nhãn: Hai nhãn duy nhất là `bus #1` (`vis=0.99`, 569x240 px) và `person #3` (`vis=1.00`, 40x120 px) đều ôm sát đối tượng, không sót vật thể nào trong ảnh.
- Cần cải thiện kịch bản: Tại ngã tư, bố trí thêm 2 đến 4 ô tô dừng hoặc rẽ ở các nhánh đường giao nhau cho sát mật độ S-01. Đặt xe buýt theo hướng di chuyển qua giao lộ và cho người đi bộ bước ra từ sau đầu xe lúc xe đang dừng đèn đỏ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ánh sáng tối hơn ba frame đầu, bối cảnh cùng dãy tường đá xám và dải phân cách như ảnh 02 nhưng lùi ra phía nhánh rẽ. Xe buýt vẫn đậu ngang đường, đuôi xe leo lên dải phân cách trái và bị một thân cây đứng sát trước đuôi che mất mép trái. `person #3` (nhân vật đồ màu be) đứng trên mép dải phân cách ngay trước bánh sau, phần đầu tối gần tiệp vào dải sơn đen chữ CARLA. Ở góc phải có chiếc xe con màu đỏ sẫm (`car #16`) bật đèn chạy lên dốc, gần với yêu cầu có xe khác trên bản đồ. Mưa vẫn không hiện rõ trên nền trời.
- Nhận xét nhãn: Cạnh trái box `bus #1` (`vis=0.93`, 533x230 px) dừng ngay mép thân cây che đuôi xe, sát phần lộ ra. `person #3` (`vis=1.00`, 44x123 px) và `car #16` (`vis=1.00`, 129x39 px) đều có mask và box chuẩn xác, kích thước đủ rõ để giữ cả ba.
- Cần cải thiện kịch bản: Đẩy xe buýt vào đúng lòng đường để đuôi xe khỏi leo lên dải phân cách và dính vào hàng cây. Tăng nhẹ đèn pha xe camera hoặc đổi màu áo người đi bộ cho phần đầu và thân người tách khỏi dải đen trên hông xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera đứng quá gần xe buýt (thân xe rộng 713 px, chiếm gần nửa khung hình) trên đoạn phố cạnh quảng trường lát gạch có các chậu hoa bên phải. Bánh trước xe buýt leo sát lên gờ vỉa hè lát gạch, mũi xe suýt đụng chậu hoa, còn đuôi xe nhô sang mép trái. `person #3` đứng ngay vạch vàng đôi trước giữa thân xe buýt, quay mặt sang phải, không bị che. Phía sau đầu xe buýt có một ki-ốt màu đỏ trên quảng trường (vật tĩnh của bản đồ Town03). Dưới gầm xe buýt hắt vệt đèn phanh đỏ của một chiếc xe con bị che gần hết phía sau. Không thấy hạt mưa rơi.
- Nhận xét nhãn: Hai vật chính `bus #1` (`vis=0.99`, 713x316 px) và `person #3` (`vis=1.00`, 46x156 px) bám sát; ki-ốt đỏ phía sau không gắn nhãn xe là đúng. Riêng `car #4` (`bbox=[444, 295, 77, 5]`, `vis=0.01`, chỉ 55 pixel) chỉ là một thanh mỏng cao 5 px lấp ló dưới gầm xe buýt, mắt thường không nhận ra là ô tô. Cần lọc bỏ `car #4` theo ngưỡng visibility và chiều cao tối thiểu.
- Cần cải thiện kịch bản: Lùi khoảng cách từ camera tới xe buýt về đúng mức 10 đến 12 m, căn xe nằm gọn trong lòng đường và áp dụng lọc tự động bỏ các box có `visibility < 0.1` hoặc chiều cao dưới 12 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khung cảnh tối trên đoạn đường cong sát tường bê tông bên trái và căn nhà mái đỏ có hàng rào gỗ bên phải. Góc trái mặt đường có vũng nước phản chiếu ánh đèn đường, nhưng trên không trung không thấy mưa rơi hay sương mù. Xe buýt đặt chắn vuông góc đè qua vạch đứt, đầu xe áp sát lề phải trước hàng rào. `person #3` lặp lại đúng mẫu người mặc đồ màu be, bước sang phải lộ hoàn toàn trước hông xe. Không có chiếc xe con nào xuất hiện dù metadata ghi nhận 10 đối tượng ẩn.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`, 628x255 px) cùng `person #3` (`vis=1.00`, 44x138 px) khớp sát phần nhìn thấy, không thiếu nhãn vật nào.
- Cần cải thiện kịch bản: Xoay xe buýt chạy bám theo đường cong làn xe để hết chắn ngang lòng đường, bổ sung xe di chuyển cùng hướng trên làn trái và dời người đi bộ sang vùng mép đầu xe để có ca bị che một phần.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đoạn đường hai chiều có dải phân cách rộng bên trái và tòa chung cư gạch đỏ bên phải (cùng mẫu kiến trúc tòa nhà ở ảnh 01). Mặt đường hơi ẩm mờ, không rõ hạt mưa. Xe buýt đậu ngang chắn kín hai làn, đuôi xe chồm hẳn ra dải phân cách bên trái. Làn trái có một chiếc sedan xanh đậm (`car #12`) đang đi qua và bật đèn hậu; dưới gầm giữa thân xe buýt lòi ra phần cản và bánh của một chiếc ô tô khác (`car #7`) hắt ánh đèn phanh đỏ xuống đường. `person #3` tiếp tục đi lộ toàn thân ở ngay giữa phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, 207x71 px, bị cắt nhẹ đầu xe ở mép trái ảnh) đều bám sát và rõ nét, nên giữ cả ba. Với `car #7` (`bbox=[428, 283, 82, 18]`, `vis=0.18`, 885 pixel), đối tượng chỉ lộ phần gầm và mép lốp dẹt dưới bụng xe buýt, rất khó nhận diện là ô tô nếu tách khỏi ngữ cảnh; nên lọc bỏ bằng ngưỡng `min_visible >= 0.20` hoặc đánh dấu khuất nặng.
- Cần cải thiện kịch bản: Kéo xe buýt ra khỏi dải phân cách và xoay dọc theo làn xe, đồng thời đặt chiếc xe con phía sau lệch sang làn bên cạnh để tránh bị che tới 82% dưới gầm xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh bị sinh nhầm vào trong đường hầm có trần bê tông thấp, trụ vuông lớn bên trái và tường gạch men trắng sáng bên phải. Xe buýt bị kẹt vuông góc kín mít giữa trụ bê tông và tường hầm, gần như không thể xảy ra ngoài thực tế. Mặt nhựa bên trong hầm có mái che nhưng vẫn bóng loáng như ngoài trời mưa to, còn bầu trời đêm và hạt mưa của S-01 hoàn toàn biến mất. `person #3` đứng lộ hoàn toàn sát đuôi xe. Dưới gầm đuôi xe buýt hắt ánh đèn đỏ và một mẩu nhỏ của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám đúng hình dáng. Riêng `car #2` (`bbox=[240, 286, 38, 9]`, `vis=0.03`, chỉ 185 pixel) chỉ là một khe mảnh cao 9 px sát gầm sau xe buýt và chồng lấn với chân người đi bộ, không nhìn ra hình thù xe nên bắt buộc lọc bỏ. Khung hình đường hầm này cũng nên loại khỏi tập dữ liệu do sai bối cảnh và kẹt xe phi vật lý.
- Cần cải thiện kịch bản: Bỏ toàn bộ waypoint nằm trong đường hầm (dùng raycast kiểm tra phía trên camera để tránh vùng có trần che), chỉ sinh S-01 trên đường ngoài trời đủ rộng cho xe buýt không bị kẹt giữa tường và trụ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ảnh khá sáng, đặt trước dãy nhà tường gạch trắng gắn nhiều cục nóng điều hòa bên phải. Mặt đường bóng ẩm ở góc dưới trái nhưng không có vệt mưa rơi rõ hay sương mù. Xe buýt chắn vuông góc giữa đường, mũi xe dí sát mép vỉa hè phải. `person #3` (cùng mẫu nhân vật bộ đồ màu be) đi sang phải ngay trước cửa lên xuống của xe buýt, lộ 100%. Xung quanh vắng hoàn toàn xe cộ và người đi bộ khác (6 đối tượng còn lại trong metadata đều bị che hết).
- Nhận xét nhãn: Cả `bus #1` (`vis=0.99`, 614x275 px) và `person #3` (`vis=1.00`, 43x133 px) đều khớp sát vật thể, không sót đối tượng nhìn thấy.
- Cần cải thiện kịch bản: Chỉnh xe buýt đỗ sát lề phải theo đúng chiều lưu thông để mũi xe khỏi hướng thẳng vào vỉa hè, tăng thêm 2 đến 3 ô tô chạy ở làn trái và thêm người đứng chờ trên vỉa hè phải.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu nhà ngoại ô khá tối tại một khúc cua cong có nhà gỗ và bãi cỏ xanh bên phải. Xe buýt đặt chắn ngang khúc cua làm bánh trước bên phải và phần mũi xe leo hẳn ra ngoài mép nhựa lên bãi cỏ xanh. Nửa dưới ảnh lộ rõ vết gấp hình tam giác giả trên lưới mặt đường và bóng đổ. Mưa rơi và sương mù không rõ rệt. `person #3` đi ngang trước bánh sau xe buýt, phần đầu tối hòa vào nền sơn đen quanh chữ CARLA. Ngoài hai đối tượng này không có phương tiện nào khác.
- Nhận xét nhãn: `person #3` (`vis=1.00`, 45x129 px) và `bus #1` (`vis=0.98`, 604x255 px) có box và mask bám sát. Tuy vậy phần đầu người đi bộ có độ tương phản rất thấp với thân xe phía sau nên khó phân biệt đường viền trên ảnh RGB.
- Cần cải thiện kịch bản: Kiểm tra cả 4 bánh xe buýt nằm trong ranh giới mặt nhựa khi spawn ở khúc cua để xe không leo lên bãi cỏ, đổi màu trang phục người đi bộ sang tông tách nền hơn và tăng mật độ mưa cho khớp S-01.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai chiều sát tường gạch đỏ và hàng cây bên phải. Nửa dưới khung hình hiện rất rõ lỗi chia ô vuông lặp đều trên bề mặt nhựa phản chiếu của CARLA, làm mặt đường trông giả. Ánh sáng ở mức trung bình, hầu như không thấy hạt mưa hay sương mù. Xe buýt nằm ngang đè vạch liền mép phải với đầu xe chạm sát dải cỏ lề đường. `person #3` đi quay mặt sang trái ngay giữa đường trước thân xe, lộ toàn thân. Cả ảnh chỉ có đúng 2 vật thể (metadata tổng cũng chỉ có 3), quá thưa so với S-01.
- Nhận xét nhãn: Không sót vật thể nào; `bus #1` (`vis=0.99`, 544x239 px) và `person #3` (`vis=1.00`, 38x115 px) đều có mask và box ôm gọn.
- Cần cải thiện kịch bản: Giảm lỗi tiling ô vuông trên vật liệu mặt đường ướt (tăng độ nhám hoặc tắt bản đồ phản xạ phân giải thấp), xoay xe buýt theo chiều đường và tăng mật độ xe lưu thông trên đoạn đường ngoại vi này.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Ánh sáng khá sáng trước dãy chung cư màu be có cửa cuốn gara bên phải, mặt đường vẫn thấy vệt chia ô vuông mờ. Xe buýt đậu sát camera (rộng 680 px) chắn ngang cả hai chiều đường và vạch vàng đôi, mũi xe sát vỉa hè. `person #3` đứng ngay trước bánh sau xe buýt, quay sang trái, đầu và cổ gần trùng màu đen của vùng chữ CARLA. Không thấy mưa rơi hay sương mù, đường vắng hoàn toàn dù metadata liệt kê 34 đối tượng bị che phía sau thân xe.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 680x302 px) và `person #3` (`vis=1.00`, 52x146 px) có mask và box chính xác theo phần nhìn thấy.
- Cần cải thiện kịch bản: Đẩy khoảng cách camera ra 12 đến 14 m và đặt xe buýt lệch sang lề phải theo chiều chạy để thân xe không bịt kín tầm nhìn ra các xe phía sau. Thay đổi mẫu người đi bộ và màu áo để tăng độ tách nền.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại tuyến đường tối có dải phân cách trái và tường đá xám lớn bên phải như ảnh 02 và 04. Quanh cụm đèn đường phía trên bên trái có lớp quầng sương mờ nhẹ, nhưng hạt mưa rơi vẫn không thấy rõ. Vì xe buýt đậu vuông góc ép sát tường, đèn pha xe chiếu một quầng sáng trắng chói gắt thẳng vào vách tường đá bên phải, trong khi đuôi xe nhô sang dải phân cách trái. `person #3` đi lộ hoàn toàn ngay trước mũi tên sơn trắng trên mặt đường. Bên trái đuôi xe buýt ló ra góc đầu một chiếc xe con tối màu bật đèn pha (`car #17`), còn dưới gầm đuôi xe có vệt đèn hậu đỏ và gầm của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát. `car #17` (`bbox=[222, 235, 23, 29]`, `vis=0.27`, 410 pixel) dù chỉ ló phần đầu bên trái đuôi xe buýt nhưng vẫn thấy rõ đèn pha và mũi xe, có thể giữ cho nhóm ca che khuất một phần. Ngược lại, `car #2` (`bbox=[256, 284, 80, 6]`, `vis=0.03`, 144 pixel) chỉ là một dải mỏng cao 6 px dưới gầm đuôi xe, mắt thường không nhận ra là ô tô nên cần lọc bỏ.
- Cần cải thiện kịch bản: Xoay xe buýt chạy song song lòng đường để đèn pha rọi dọc mặt đường, bỏ kiểu chiếu chói vào tường đá, đồng thời tránh lấy mẫu dày đặc nhiều frame trên cùng đoạn tường đá này.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần trùng khớp với ảnh 04 (`1ec8b76a.png`), vẫn là ngã ba cạnh tường đá xám bên phải, dải phân cách trái có cột đèn và chiếc xe con màu đỏ (`car #14`) đang chạy về bên phải, chỉ khác vị trí camera tiến gần thêm một đoạn và không còn thân cây ở góc trái. Ánh sáng tối, mặt đường loáng đèn nhưng không rõ vệt mưa. Xe buýt nằm ngang với đuôi xe chồm hẳn lên dải phân cách sát cột đèn. `person #3` đi ngang lộ toàn thân trước thân xe buýt.
- Nhận xét nhãn: Cả ba đối tượng `bus #1` (`vis=0.99`, 615x263 px), `person #3` (`vis=1.00`, 48x140 px) và `car #14` (`vis=0.97`, 181x59 px, cắt nhẹ phần mũi xe ở rìa phải ảnh) đều bám sát và rõ nét, nên giữ đủ.
- Cần cải thiện kịch bản: Tăng khoảng cách tối thiểu giữa các vị trí chụp trên bản đồ Town03 (hoặc thêm Town05, Town10HD) để loại bỏ các cặp ảnh gần trùng góc nhìn như ảnh 04 và ảnh 14. Đặt xe buýt nằm gọn trong lòng đường để đuôi xe khỏi trèo lên dải phân cách.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Thêm một frame lặp lại chính đoạn tường đá xám và dải phân cách trái đã xuất hiện ở các ảnh 02, 04, 13 và 14. Bố cục rất gần ảnh 02 nhưng không bị cây đâm xuyên; đổi lại bánh sau xe buýt bị lún phẳng phần đáy lốp do chồm lên gờ đá dải phân cách. Đầu xe buýt áp sát chân tường bên phải, mặt đường có độ bóng ẩm nhưng không rõ hạt mưa rơi. `person #3` đi sát đầu xe buýt bên phải, lộ toàn thân. Dù metadata ghi 41 đối tượng ẩn, toàn ảnh chỉ thấy xe buýt và một người đi bộ.
- Nhận xét nhãn: Đáy bánh sau `bus #1` (`vis=0.98`, 564x230 px) bị gờ dải phân cách cắt phẳng nên mask và box dừng ngay mép gờ; `person #3` (`vis=1.00`, 38x122 px) khớp sát. Không thiếu vật thể nào trong khung hình.
- Cần cải thiện kịch bản: Ràng buộc không lấy quá 1 đến 2 frame trên cùng một đoạn đường của Town03, chỉnh vị trí spawn cho bánh xe buýt khỏi lún vào gờ dải phân cách và mở góc xe buýt để các xe phía sau lộ ra trong tầm nhìn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khúc phố hẹp có dãy nhà tường gạch bên trái và vỉa hè công viên trồng hàng rào cây, ghế gỗ, thùng rác nghiêng bên phải. Mặt đường bóng đèn dưới gầm xe nhưng không rõ mưa rơi hay sương mù. Xe buýt chắn ngang hết chiều rộng hai làn đường, mũi xe hướng thẳng vào vỉa hè phải. `person #3` đứng sát bánh trước xe buýt, quay mặt sang phải. Ảnh có thêm người đi bộ thứ hai (`person #7`, cô gái mặc áo xanh quần đen đứng trên vỉa hè phải), nhưng dáng đứng khá cứng kiểu nhân vật game và hàng rào phía sau bị chiếu sáng gắt. Không có xe con nào trong ảnh.
- Nhận xét nhãn: Ba nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`, 53x187 px) đều bám sát, nên giữ đủ. Gương chiếu hậu bên phải của xe buýt kéo cạnh phải box `bus #1` chèn chồng sang phần đầu của `person #7`.
- Cần cải thiện kịch bản: Xoay xe buýt chạy song song lề đường để đầu xe không chĩa thẳng vào người đi bộ trên vỉa hè, giữ độ đa dạng nhân vật như `person #7` kèm động tác di chuyển tự nhiên hơn, và thêm ô tô lưu thông ở làn đối diện.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường hai chiều sát tường gạch đỏ bên phải và cầu vượt thép tối phía xa bên trái, gần trùng khu vực ảnh 11. Mặt đường bên dưới lộ rõ các mảng ô vuông phản chiếu lặp đều của texture CARLA. Không thấy mưa rơi rõ rệt hay sương mù. Xe buýt đặt khá gần camera (656x298 px), nằm ngang đè vạch vàng đôi, mũi xe chạm mép lề phải. `person #3` bước sang trái ngay trước bánh sau, lộ toàn thân. Toàn cảnh trống trơn không có ô tô hay người đi bộ nào khác (tổng metadata chỉ có 3 đối tượng).
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 656x298 px) và `person #3` (`vis=1.00`, 53x148 px) có mask và box ôm sát, không sót đối tượng nhìn thấy.
- Cần cải thiện kịch bản: Giữ khoảng cách camera từ 11 đến 14 m để xe buýt khỏi chiếm quá lớn diện tích ảnh, xoay xe buýt chạy dọc làn, xử lý lỗi chia ô vuông trên mặt đường ướt và bổ sung xe cộ ở làn đối diện.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường hai làn có mũi tên sơn rẽ trái, vỉa hè lát gạch bên trái và hàng rào gỗ trắng thấp bên phải. Xe buýt đứng quá gần camera (726x292 px, chiếm gần trọn bề ngang ảnh), chắn ngang từ mép vỉa hè trái sang sát hàng rào gỗ phải, đuôi xe chồm hẳn lên vỉa hè trái. Mặt đường phản chiếu ánh sáng mờ và có vài vệt loang nhưng hầu như không thấy hạt mưa rơi. `person #3` đi lộ hoàn toàn ngay giữa làn xe trước thân xe buýt. Dù có 26 đối tượng ẩn trong metadata, thân xe buýt quá sát và quay ngang đã che sạch phần đường phía sau.
- Nhận xét nhãn: Độ khớp của `bus #1` (`vis=0.99`, 726x292 px) và `person #3` (`vis=1.00`, 52x163 px) đều sát vật thể, không phát sinh box thừa.
- Cần cải thiện kịch bản: Tăng khoảng cách từ camera tới xe buýt về đúng 10 đến 12 m theo S-01, đặt xe dọc làn đường để không chồm lên vỉa hè và không che kín tầm nhìn phía sau, đồng thời đặt người đi bộ ló ra một phần từ mép đầu xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đêm tương đối tối có đèn giao thông đỏ ở góc trên bên phải và góc trên bên trái, phía sau là hai tòa nhà gạch sáng đèn cửa sổ. Mặt đường góc phải có mảng nước phản chiếu ánh sáng, nhưng không thấy hạt mưa rơi hay sương mù. Xe buýt nằm chắn ngang ngay trên vạch dừng ngã tư, qua cửa kính xe còn thấy hai chấm đèn tín hiệu xanh phía bên kia đường. `person #3` đứng nghiêng khá thẳng ngay trước giữa thân xe, lộ toàn thân. Không có chiếc xe con hay người đi bộ nào khác tại ngã tư.
- Nhận xét nhãn: `person #3` (`vis=1.00`, 27x126 px, hẹp bề ngang do dáng đứng nghiêng) và `bus #1` (`vis=0.99`, 582x237 px) đều bám khít. Không thiếu vật thể nào trong ảnh.
- Cần cải thiện kịch bản: Cho xe buýt đi hoặc rẽ đúng chiều theo đèn tín hiệu ở ngã tư, bố trí thêm 3 đến 5 ô tô dừng chờ đèn đỏ ở làn đối diện và cho người đi bộ sang đường trên vạch kẻ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới gầm cầu vượt có dầm thép vàng bên trên, trụ bê tông tròn lớn và nhà gạch bên phải. Gương chiếu hậu bên phải của xe buýt đâm sát vào mặt trụ cầu bê tông, mũi xe dí sát chân trụ và chắn kín cả hai làn xe dưới gầm cầu. Dưới gầm cầu có mái che nhưng mặt nhựa vẫn ẩm bóng đều và lộ vệt ô vuông mờ; không thấy mưa rơi rõ. `person #3` đi về bên trái ngay trước bánh trước xe buýt, lộ hoàn toàn. Không có ô tô con hay người khác xuất hiện (14 đối tượng ẩn trong metadata bị thân xe che hết).
- Nhận xét nhãn: Mask `bus #1` (`vis=0.99`, 594x258 px) vẫn tách gọn phần gương chiếu hậu sát trụ bê tông; `person #3` (`vis=1.00`, 41x128 px) khớp sát.
- Cần cải thiện kịch bản: Thêm khoảng đệm va chạm tối thiểu 1 m quanh trụ cầu và vật cản lề đường để gương và mũi xe không chạm trụ bê tông, xoay xe buýt chạy song song tuyến dưới gầm cầu và bổ sung xe cộ ở làn bên trái.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng gần cầu vượt thép cũ ở hậu cảnh, đèn tín hiệu đỏ bên phải và ánh sáng đều. Mặt đường có bóng phản xạ và chút vệt ô vuông lặp lại, nhưng không thấy hạt mưa rơi rõ hay sương mù. Xe buýt chắn ngang vạch vàng đôi giữa giao lộ. Bên trái sát đuôi xe buýt có chiếc sedan xanh đậm (`car #4`) bật đèn pha sáng, lộ rõ phần đầu và nửa thân trước (bị xe buýt che khoảng 42%). `person #3` bước sang phải ở làn trái trước đuôi xe buýt, lộ 100%.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, 129x77 px, thấy rõ đèn pha và mũi xe nên giữ làm mẫu che khuất một phần) đều bám sát. Lỗi nhãn nặng nằm ở `car #2` (`bbox=[307, 294, 6, 2]`, diện tích 12 px², chỉ 9 pixel, `vis=0.001`) kẹp bé xíu ngay khe giữa ống chân `person #3` và bánh sau xe buýt, hoàn toàn vô hình trên ảnh RGB. Phải lọc bỏ `car #2`.
- Cần cải thiện kịch bản: Lọc hậu xử lý loại các nhãn có `visibility < 0.05` hoặc diện tích dưới 150 px² trước khi xuất bộ nhãn. Xoay xe buýt theo chiều rẽ tự nhiên qua ngã tư và cho người đi bộ bị xe buýt che một phần lúc mới bước ra.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lặp lại lỗi sinh ảnh trong đường hầm giống ảnh 08, lần này camera lệch sang phải nên trụ bê tông lớn bên trái đâm xuyên và che mất phần đuôi xe buýt (đuôi xe lún hẳn vào vách trụ). Trong hầm kín hoàn toàn không có mưa rơi hay bầu trời chập tối theo kịch bản S-01. `person #3` đi ngang lộ hoàn toàn ngay trước cửa xe buýt. Không có phương tiện hay người đi bộ nào khác nhìn thấy (19 đối tượng bị che khuất hoàn toàn trong metadata).
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.86`, 552x249 px) cắt đúng theo cạnh chéo của trụ bê tông nên box dừng tại x=230, sát phần xe còn lộ ra; `person #3` (`vis=1.00`, 44x137 px) ôm khít. Dù không có box nhiễu nhỏ, khung hình này sai bối cảnh hầm kín và lỗi đuôi xe đâm trụ bê tông nên cần loại khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Loại toàn bộ waypoint trong đường hầm khỏi vùng chọn kịch bản S-01 và bật kiểm tra va chạm với kết cấu tường, trụ bê tông trước khi lưu frame.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Frame sáng nhất trong 30 ảnh review (`lum=110.4`), chụp dưới gầm cầu vượt thép gần dãy cửa kính xanh nhạt bên phải và ghế gỗ công viên bên trái. Nguồn sáng gầm cầu quá mạnh làm khung cảnh giống lúc xế chiều hơn là mặt trời -8 độ và đêm mưa của S-01; không thấy mưa rơi rõ dù nền nhựa bên trái có bóng ẩm. Bánh trước bên phải của xe buýt trèo thẳng lên vỉa hè và bị lún bẹt phần đáy lốp vào mép đá, còn đuôi xe bên trái thò sát vỉa hè trái. `person #3` đi giữa lòng đường lộ toàn thân, xung quanh không có ô tô nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 683x282 px) cắt thẳng mép dưới bánh trước theo mặt vỉa hè bị lún; `person #3` (`vis=1.00`, 49x153 px) ôm sát người. Không sót đối tượng nào.
- Cần cải thiện kịch bản: Căn xe buýt chạy dọc lòng đường để bánh xe khỏi trèo và lún vào vỉa hè phải. Kiểm soát phơi sáng camera hoặc độ sáng đèn dưới gầm cầu nhằm giữ nhất quán bối cảnh chập tối của S-01, đồng thời thêm xe lưu thông ở làn bên trái.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nặng nhất trong cả lô 30 ảnh. Khung cảnh nằm trong đoạn cong tối của đường hầm có hàng cột bê tông lớn. Xe buýt bị spawn đâm xuyên thẳng qua chính giữa một trụ bê tông khổng lồ, cắt đôi thân xe thành hai mảnh tách rời bên trái và bên phải trụ. Tệ hơn, `person #3` đứng áp ngay sát mặt tối của trụ bê tông nên gần như chìm hẳn vào bóng đen, mắt thường rất khó nhận ra trên ảnh RGB. Trong hầm cũng không có mưa rơi và hoàn toàn vắng xe cộ.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.66`, 628x274 px) tách hai mảnh quanh cột bê tông nhưng hộp bao gộp luôn cả khối cột lớn ở giữa; `person #3` (`vis=1.00`, 53x150 px) khoanh đúng vị trí người dù ảnh gốc quá tối không rõ nét. Cả ảnh và nhãn của frame này đều hỏng vật lý, bắt buộc loại khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Chặn sinh dữ liệu trong đường hầm, kích hoạt kiểm tra va chạm nghiêm ngặt cho cả xe buýt lẫn người đi bộ trước khi chụp, và thêm bước kiểm tra độ sáng tối thiểu trên vùng box người đi bộ để loại các frame nhân vật bị tối đen hoàn toàn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ rất tối (`lum=40.0`) có vạch kẻ người đi bộ trắng lớn cắt ngang tiền cảnh và đảo cỏ bên phải. Độ tối và vạch sang đường phù hợp với kịch bản đêm mưa S-01 hơn đa số frame khác, nền xa bên phải hơi có sương mờ và mặt đường ẩm bóng, nhưng vệt mưa rơi trên không trung vẫn gần như không thấy. Xe buýt đậu chắn ngang ngay sau vạch sang đường. `person #3` đi trên vạch kẻ trước hông xe nhưng bị tối hòa vào sọc đen thân xe. Phía sau đầu xe buýt bên phải có chiếc ô tô đỏ (`car #6`) bật đèn pha sáng, lộ phần đầu và bánh trước (`vis=0.46`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, 57x36 px, thấy rõ mũi xe đỏ và luồng đèn pha nên giữ làm ca che khuất một phần) đều khớp sát. Tuy nhiên xuất hiện một chấm nhãn nhiễu cực nhỏ `car #2` (`bbox=[294, 283, 3, 3]`, diện tích 9 px², chỉ 7 pixel, `vis=0.002`) dính ngay mép trái bánh sau xe buýt, mắt thường không thấy gì. Phải lọc bỏ `car #2`.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc diện tích và visibility khi xuất nhãn để loại các điểm nhiễu 3x3 px như `car #2`. Bật đèn xe buýt và tăng nhẹ ánh sáng đèn đường ở giao lộ tối cho thân người đi bộ tách khỏi nền xe, đồng thời xoay xe buýt theo chiều rẽ hợp lý qua giao lộ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cùng đoạn đường dưới gầm cầu vượt thép như ảnh 20 (`a126bc19.png`), chỉ xoay góc máy mở sang trái để thấy tuyến đường chạy sâu dưới hàng trụ cầu; bên phải vẫn là căn nhà gạch với lớp kính họa tiết mờ lạ. Ánh sáng khá sáng, nửa dưới ảnh lộ rõ lỗi ô vuông phản chiếu trên mặt đường nhựa, hạt mưa không thấy rõ. Xe buýt nằm chắn ngang vạch vàng đôi, mũi xe áp sát lề vỉa hè phải. `person #3` bước sang trái giữa lòng đường trước thân xe, lộ hoàn toàn. Rất xa phía trái dưới gầm cầu có một đốm nhỏ mờ của `car #4` gần như không phân biệt được bằng mắt thường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám sát chính xác. Riêng `car #4` (`bbox=[113, 230, 9, 4]`, diện tích 36 px², chỉ 27 pixel) có `vis=1.00` vì không bị vật gì che nhưng ở quá xa nên chỉ còn là vệt mờ 9x4 px. Ca này cho thấy bộ lọc chỉ dựa vào `visibility` sẽ bỏ lọt vật quá nhỏ; cần lọc bỏ `car #4` theo ngưỡng `min_area_px2`.
- Cần cải thiện kịch bản: Lọc đồng thời theo diện tích tối thiểu (bỏ box dưới 200 px² hoặc chiều cao dưới 12 px) và `min_visible`. Giãn khoảng cách lấy mẫu để tránh lặp bối cảnh gầm cầu vượt với ảnh 20 và xoay xe buýt đúng làn chạy.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Frame tối nhất trong 30 ảnh (`lum=30.7`), đặt tại lối dốc cửa đường hầm kẹp giữa mảng tường bê tông tối đen bên trái chiếm một phần ba khung hình và vách tường đá bên phải. Xe buýt nằm chắn ngang lối dốc, đuôi xe đâm xuyên sâu vào bức tường bê tông bên trái (mất 20% thân xe) còn đầu xe sát tường phải. `person #3` đứng sát mảng tối gần đuôi xe và bức tường trái nên gần như hòa đen vào bánh sau, chỉ hắt chút ánh sáng dưới mũi giày. Mặt đường ẩm đen, không rõ hạt mưa và không có xe cộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.80`, 492x243 px) cắt thẳng theo mép tường bên trái, bám đúng phần lộ ra; `person #3` (`vis=1.00`, 29x131 px) khoanh đúng vị trí dù mắt thường khó tách đường nét nhân vật trong bóng tối. Ảnh lỗi xuyên tường nặng và quá tối nên cần loại khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bỏ các đoạn dốc cửa hầm kẹp tường hẹp khỏi danh sách vị trí spawn, bật kiểm tra va chạm hai đầu xe buýt với tường và tăng ánh sáng đèn pha xe camera để vùng người đi bộ đủ sáng nhận diện được.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố đô thị sáng rõ trước mặt tiền tòa chung cư màu be có cửa cuốn gara bên phải (lặp lại đúng khu vực tòa nhà ở ảnh 12). Mặt đường có vệt đèn phản chiếu nhẹ nhưng không thấy hạt mưa rơi hay sương mù. Xe buýt nằm ngang đè vạch vàng đôi, mũi xe sát vỉa hè. `person #3` đi ngay trước đầu xe buýt, quay mặt sang phải, lộ toàn thân. Ảnh có thêm người đi bộ thứ hai (`person #29`, nam mặc sơ mi kẻ caro và quần bò xanh đứng quay lưng trên vỉa hè phải gần rìa ảnh). Tuy nhiên vẫn không có chiếc ô tô con nào hiển thị dù metadata ghi 35 đối tượng ẩn.
- Nhận xét nhãn: Ba nhãn `bus #1` (`vis=0.98`, 670x274 px), `person #3` (`vis=1.00`, 53x152 px) và `person #29` (`vis=1.00`, 40x92 px) đều ôm sát và đủ rõ để giữ cả ba.
- Cần cải thiện kịch bản: Xoay xe buýt chạy dọc theo làn để mở tầm nhìn ra các phương tiện phía sau đang bị che kín, hạn chế chụp lặp lại cùng mặt tiền chung cư với ảnh 12 và giữ sự đa dạng nhân vật như `person #29` kèm tư thế di chuyển tự nhiên hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đầu dải phân cách bên trái, cột đèn tín hiệu bật đèn vàng phía xa trái và một cột đèn trắng đứng ngay sát đầu xe buýt bên phải. Mặt nhựa hơi ẩm bóng nhẹ, hầu như không thấy hạt mưa rơi hay sương mù. Xe buýt đậu chắn ngang hai làn ngay vạch dừng, bánh trước sát mép vỉa hè và gương chiếu hậu phải chạm sát vào thân cột đèn trắng. `person #3` đi quay mặt sang phải ngay trước bánh sau xe buýt, phần đầu tối trùng nền logo CARLA. Qua kính cửa sổ xe buýt thấy lờ mờ vài chấm đèn hậu đỏ, còn lại không có ô tô con nào nhìn thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 598x245 px) và `person #3` (`vis=1.00`, 40x131 px) ôm sát vật thể; phần gương chiếu hậu sát cột đèn vẫn tách mask chính xác.
- Cần cải thiện kịch bản: Đặt khoảng hở tối thiểu giữa xe buýt và cột đèn giao thông, xoay xe buýt đỗ đúng chiều làn chờ đèn, bổ sung thêm ô tô ở các làn đối diện và tăng rõ hiệu ứng mưa rơi.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ 6 lặp lại đoạn đường có dải phân cách bên trái và bức tường đá xám cao bên phải (cùng đoạn với các ảnh 02, 04, 13, 14 và 15). Giống ảnh 13, xe buýt đỗ ngang đường khiến đèn pha chiếu quầng sáng trắng chói thẳng vào tường đá bên phải, còn đuôi xe thò sang mép dải phân cách trái. Mặt nhựa xám đục, nhìn kỹ góc dưới trái chỉ có vài vệt mưa mờ mảnh rất khó thấy. `person #3` đi lộ hoàn toàn ngay trước cửa xe buýt. Dưới gầm đuôi xe buýt bên trái ló ra hai mép bánh xe và chút ánh đèn hậu đỏ của `car #2` bị che tới 90,6%.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật thể. Còn `car #2` (`bbox=[295, 278, 81, 11]`, `vis=0.09`, 428 pixel) chỉ lộ một dải hẹp cao 11 px dưới gầm đuôi xe buýt, không nhận ra hình dạng ô tô nên cần lọc bỏ theo ngưỡng `min_visible >= 0.15` đến `0.20` hoặc ngưỡng chiều cao tối thiểu.
- Cần cải thiện kịch bản: Phân bổ đều vị trí lấy mẫu trên nhiều tuyến phố để hết lặp dày trên đoạn tường đá, xoay xe buýt chạy song song đường để đèn pha khỏi chiếu thẳng vào tường và lọc tự động các nhãn xe bị che trên 90% dưới gầm xe khác.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Cả 30/30 ảnh đều đặt duy nhất một mẫu xe buýt Mitsubishi Fuso Rosa quay vuông góc chắn ngang toàn bộ lòng đường. Cách bố trí này gây ra hàng loạt lỗi va chạm vật lý nặng như xe đâm xuyên thân cây (`097fbf54.png`), xuyên đôi trụ bê tông trong hầm (`ba18d40f.png`), xuyên tường dốc hầm (`aa16401a.png`, `dc597ecd.png`), chồm hoặc lún bánh lên vỉa hè và bãi cỏ (10 ảnh), và 3 ảnh bị spawn ngay trong đường hầm kín làm sai hẳn bối cảnh đêm mưa ngoài trời.
  2. Mục tiêu che khuất và mật độ giao thông của S-01 đều không đạt. Toàn bộ 30/30 ảnh chỉ lặp lại đúng một mẫu nhân vật `person #3` mặc bộ đồ màu be đi lộ thiên 100% (`vis` từ `0.999` đến `1.000`) ngay trước hông xe buýt, không có frame nào người bị xe buýt che một phần. Ngoài ra, 19/30 ảnh chỉ có đúng 2 vật thể (`bus #1` và `person #3`), chỉ 2 ảnh có thêm người đi bộ thứ hai (`8a6f0943.png`, `e04b23dc.png`) và chỉ 6 ảnh có ô tô con nhìn rõ (`vis >= 0.25`), quá thấp so với yêu cầu tối đa 40 xe và 20 người.
  3. Thời tiết lệch S-01 và bộ nhãn chứa nhiều box nhiễu quá nhỏ hoặc bị che gần hết. Mặt đường chỉ bóng ướt (nhiều frame lộ lỗi chia ô vuông lặp lại như `5b7d2bfe.png`, `8ebd5b5d.png`, `d5f2d73a.png`), còn hạt mưa và sương mù hầu như vô hình. Có 7 nhãn `car` nhiễu cần lọc bỏ vì chỉ lộ 7 đến 428 pixel dưới gầm xe buýt (`vis` từ `0.001` đến `0.094` ở `2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`) hoặc ở quá xa như `car #4` kích thước 9x4 px ở `d5f2d73a.png`, chưa kể ca cận biên `car #7` (`vis=0.183`) ở `3c3a5540.png`.
- Tình huống còn thiếu:
  - Người đi bộ thực sự bị xe buýt che khuất một phần (lộ khoảng 20% đến 70% cơ thể khi vừa ló ra từ đầu hoặc đuôi xe buýt).
  - Người đi bộ đa dạng về vóc dáng và trang phục: trẻ em (thấp, dễ bị khuất sau xe), người cao tuổi, người cầm ô hoặc mặc áo mưa vào đêm mưa.
  - Xe buýt ở các góc nhìn thực tế (dừng đón khách sát lề phải cùng chiều camera, đang rẽ ở giao lộ, chạy ngược chiều) và nhiều mẫu xe buýt, xe khách khác nhau.
  - Bối cảnh giao thông đông đúc và đường phố kiểu Việt Nam: giờ tan tầm nhiều phương tiện hỗn hợp, ngõ hẹp có ô tô đỗ hai bên, xe hai bánh đi xen kẽ, sương mù dày, ngược sáng đèn pha hoặc mặt trời thấp, mưa lớn có vệt nước rõ trên kính lái.
- Đề xuất kịch bản cho lần chạy sau:
  - Mở rộng sang nhiều bản đồ đô thị (`Town03`, `Town05`, `Town10HD`), loại toàn bộ waypoint trong đường hầm hoặc đường hẹp (kiểm tra raycast trần và khoảng trống hai bên), bật kiểm tra va chạm cho toàn bộ hộp bao xe buýt và giãn cách các điểm chụp tối thiểu 30 đến 50 m để tránh lặp một đoạn tường đá tới 6 lần.
  - Đặt xe buýt dừng sát lề phải đúng chiều làn (góc lệch 0 đến 20 độ), khoảng cách từ camera đến xe dao động từ 8 đến 18 m, dùng nhiều mẫu xe buýt và màu sơn khác nhau.
  - Ghi chuỗi frame liên tiếp người đi bộ bước ra từ sau xe buýt với `visibility` trải đều từ 0.25 đến 1.00, lấy ngẫu nhiên từ toàn bộ tập `walker.pedestrian.*` (kể cả trẻ em) và bố trí 5 đến 10 xe con cùng nhiều người đi bộ xuất hiện thực sự trong góc nhìn FOV 90 độ của camera.
  - Thử nhiều dải ánh sáng (chập tối -8 độ, đêm có đèn đường, ban ngày u ám, ngược sáng) kết hợp nâng `precipitation` lên 60 đến 85, `precipitation_deposits` lên 50 đến 70 và `fog_density` lên 25 đến 45, có thể phủ thêm lớp vệt mưa trên kính lái nếu bản render CARLA chưa thấy rõ hạt mưa.
  - Lọc hậu xử lý khi xuất nhãn: bỏ mọi box có `visibility < 0.15` hoặc diện tích dưới `225 px²` (cạnh dưới 15 px), đồng thời loại các frame quá tối làm người đi bộ chìm hẳn vào nền.
