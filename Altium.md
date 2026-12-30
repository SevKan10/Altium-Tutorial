# Sổ tay thiết kế mạch với Altium: schematic và PCB

30 thg 12, 2026 ·

## 1. Quy trình làm một board

Mọi board, dù 1, 2 hay 4 lớp, đều đi qua 8 bước sau. Bước 5 quyết định phần lớn chất lượng, nên dành nhiều thời gian nhất cho nó.

1. **Lên yêu cầu**: điện áp vào, dòng tiêu thụ, cổng kết nối, kích thước hộp.
2. **Chọn linh kiện** và đọc mục *Typical Application*, *Layout Guidelines* trong datasheet.
3. **Vẽ schematic**, đánh số linh kiện, chạy Validate đến khi hết lỗi.
4. **Gán footprint**, chuyển sang PCB, vẽ viền board và nhập rule.
5. **Xếp linh kiện** theo khối: cổng nối và lỗ ốc trước, rồi IC, rồi tụ sát IC.
6. **Đi dây**: nguồn và tín hiệu nhạy trước, tín hiệu thường sau, phủ GND cuối cùng.
7. **Kiểm tra**: chạy DRC, xem 3D, in giấy tỉ lệ 1:1 và đặt linh kiện thật lên thử.
8. **Xuất Gerber và file khoan**, mở lại bằng phần mềm xem Gerber rồi mới đặt mạch.

## 2. Vẽ schematic

Schematic tốt là bản vẽ mà người khác đọc hiểu được, không chỉ là bản vẽ nối đúng.

### Các lệnh trong menu Place

Phím tắt dạng `P, N` nghĩa là nhấn P, thả ra, rồi nhấn N.

| Lệnh | Phím tắt | Dùng để |
| --- | --- | --- |
| Part | P, P | Đặt linh kiện từ thư viện |
| Wire | Ctrl+W | Nối dây điện giữa các chân |
| Power Port | P, O | Đặt ký hiệu nguồn và GND |
| Net Label | P, N | Đặt tên dây; hai dây trùng tên trong một sheet là nối với nhau |
| Port | P, R | Đưa tín hiệu sang sheet khác |
| Off Sheet Connector | P, C | Nối các sheet ngang hàng, ít dùng hơn Port |
| Sheet Symbol | P, S | Khối đại diện cho một sheet con |
| Sheet Entry | P, A | Chân vào/ra của Sheet Symbol, trùng tên với Port trong sheet con |
| Bus | P, B | Gom nhóm dây cùng loại, ví dụ `D[0..7]` |
| Bus Entry | P, U | Đoạn chéo nối dây lẻ vào Bus |
| Harness | menu Place | Gom dây khác loại thành một bó, ví dụ SDA + SCL + INT |
| Directives → No ERC | menu Place | Dấu X báo chân cố ý bỏ trống |
| Directives → Blanket | menu Place | Khoanh vùng để gán chung thiết lập, ví dụ Net Class |
| Text String, Text Frame, Note | menu Place | Ghi chú, không có tác dụng điện |
| Drawing Tools | menu Place | Vẽ khung, đường, chèn ảnh, không có tác dụng điện |

Hai lỗi người mới hay gặp:

- Dùng **Line** trong Drawing Tools để nối mạch. Line không dẫn điện, phải dùng **Wire**.
- Dùng **Text String** để đặt tên dây. Phải dùng **Net Label**, và điểm neo của nhãn phải chạm vào dây.

### Thao tác khi đang đặt linh kiện

| Phím | Tác dụng |
| --- | --- |
| Tab | Dừng lại để sửa thuộc tính trước khi đặt |
| Space | Xoay 90° |
| X hoặc Y | Lật ngang hoặc lật dọc |
| G | Đổi bước lưới |
| F11 | Mở hoặc đóng bảng Properties |

### Quy tắc trình bày

- Tín hiệu đi từ trái sang phải. Nguồn dương ở trên, GND ở dưới.
- Chia khung theo khối: nguồn, vi điều khiển, driver, cổng nối. Khung vẽ bằng Rectangle, chỉ để nhìn.
- Đặt tên net theo chức năng: `UART_TX`, `MOTOR_EN`, `VBAT_SENSE`.
- Tên nguồn thống nhất toàn project: chọn `+5V` hoặc `5V`, không dùng lẫn.
- Dùng Net Label thay cho dây dài chằng chịt. Tránh nối 4 dây tại một điểm, tách thành hai ngã ba.
- Giữ linh kiện và dây trên lưới 100mil để dây bắt đúng chân.
- Ngõ vào CMOS không dùng nối GND hoặc VCC. Ngõ ra không dùng để hở và đặt No ERC.
- Ghi rõ giá trị và điện áp: `10uF/25V`, không chỉ ghi `10uF`.

### Đánh số, kiểm tra, chuyển sang PCB

1. **Tools → Annotation → Annotate Schematics**: đánh số R1, C1, U1 tự động.
2. **Project → Validate PCB Project**: kiểm tra lỗi, xem kết quả ở bảng Messages.
3. **Tools → Annotation → Number Schematic Sheets**: đánh số trang.
4. **Design → Update PCB Document**: đưa linh kiện và net sang PCB.

### Khung tên và template

Bấm vào chỗ trống trên sheet, mở Properties (F11), tab **Parameters**, rồi điền:

| Ô trên khung | Tham số |
| --- | --- |
| Page Contents | `Title` |
| Drawn By | `DrawnBy` |
| Email | `Email` |
| Revision | `Revision` |
| Bảng Revision, dòng 1 | `Rev1`, `Rev1_Desc`, `Rev1_Date` |
| Dòng bản quyền | `Copyright` |

Tên project, tên file và ngày tự hiện. Khi áp template vào sheet mới, chọn **Just this document** và **Replace all matching parameters**. Với sheet đã điền thông tin, chọn **Add new parameters that exist in the template only** để không bị ghi đè.

## 3. Kích thước dây, via và khoảng cách

Dây tín hiệu chọn theo khả năng gia công, dây nguồn chọn theo dòng điện.

### Dây theo mục đích

| Loại dây | Độ rộng nên dùng | Lưu ý |
| --- | --- | --- |
| Tín hiệu số thường (GPIO, UART, I2C) | 0.2-0.3mm | Mạch tự ủi: từ 0.5mm |
| Tín hiệu analog, cảm biến | 0.25-0.3mm | Đi xa cuộn cảm, dây động cơ và dây clock |
| Thạch anh, clock | 0.2-0.25mm | Ngắn, có GND liền bên dưới |
| USB D+ / D- | Tính theo trở kháng 90Ω | Đi thành cặp, dài gần bằng nhau, phụ thuộc cấu tạo lớp của xưởng |
| Chân nguồn của IC nhỏ | 0.3-0.5mm | Có thể thu nhỏ ở đoạn ngắn sát chân |
| Nguồn chính, động cơ | Theo bảng dòng điện bên dưới | Dòng lớn thì dùng Polygon |
| GND | Phủ đồng cả vùng | Không đi GND bằng dây mảnh nếu tránh được |

### Dây nguồn theo dòng điện

Hai cột tối thiểu tính theo công thức IPC-2221, đồng 1oz (35µm), dây nóng hơn môi trường 10°C. Cột cuối là mức nên dùng cho lớp ngoài, đã cộng dự phòng.

| Dòng điện | Tối thiểu, lớp ngoài | Tối thiểu, lớp trong | Nên dùng, lớp ngoài |
| --- | --- | --- | --- |
| 0.5A | 0.12mm | 0.30mm | 0.3mm |
| 1A | 0.30mm | 0.78mm | 0.5mm |
| 2A | 0.78mm | 2.0mm | 1.0mm |
| 3A | 1.4mm | 3.6mm | 2.0mm |
| 5A | 2.8mm | 7.2mm | 3.5mm hoặc Polygon |

Dây dài còn gây sụt áp, nên hãy cho dây nguồn to và ngắn nhất có thể.

### Dây nguồn theo điện áp và dòng điện

Dòng điện quyết định dây **nóng** bao nhiêu. Điện áp quyết định hai việc khác: phần trăm **sụt áp** trên dây và **khoảng cách** tới dây bên cạnh. Điện áp càng thấp, dây càng phải to, vì mất 0.1V ở đường 3.3V là 3%, còn ở đường 12V chưa tới 1%.

Bảng này cho độ rộng nên dùng ở lớp ngoài, đồng 1oz, dây dài 100mm, sụt áp không quá 2% và đủ mát:

| Dòng điện | 3.3V | Pin 3.7V | 5V | 12V | 24V, 48V |
| --- | --- | --- | --- | --- | --- |
| 0.5A | 0.4mm | 0.4mm | 0.3mm | 0.3mm | 0.3mm |
| 1A | 0.8mm | 0.7mm | 0.5mm | 0.5mm | 0.5mm |
| 2A | 1.5mm | 1.4mm | 1.0mm | 1.0mm | 1.0mm |
| 3A | 2.3mm | 2.0mm | 2.0mm | 2.0mm | 2.0mm |
| 5A | 3.8mm hoặc Polygon | 3.5mm hoặc Polygon | 3.5mm hoặc Polygon | 3.5mm hoặc Polygon | 3.5mm hoặc Polygon |

- Dây ngắn hơn 100mm thì đường 3.3V và 3.7V có thể nhỏ lại, nhưng không nhỏ hơn cột 12V.
- Dây dài gấp đôi thì sụt áp gấp đôi, cần tính lại bằng công thức bên dưới.
- Bảng tính cho một chiều đi, với đường về là mặt GND phủ rộng. Nếu GND cũng là dây mảnh thì sụt áp tăng khoảng gấp đôi.

Công thức sụt áp cho đồng 1oz, chiều dài và độ rộng cùng đơn vị mm:

```latex
U_{sut} \approx I \times 0.0005 \times \frac{L}{W}
```

Ví dụ đường 3.3V, 1A, dài 100mm, rộng 0.5mm: sụt khoảng 0.1V, chỉ còn 3.2V. Tăng dây lên 1mm thì sụt còn 0.05V.

#### Cùng công suất, điện áp cao dùng dây nhỏ hơn

Với tải 10W:

| Điện áp | Dòng điện | Độ rộng nên dùng |
| --- | --- | --- |
| 3.3V | 3.0A | 2.3mm |
| 5V | 2.0A | 1.0mm |
| 12V | 0.83A | 0.5mm |
| 24V | 0.42A | 0.3mm |

Vì vậy hãy dẫn điện áp cao đi xa, rồi hạ áp ngay gần tải. Ví dụ đưa 12V tới gần ESP32 rồi mới đặt nguồn 3.3V ở đó.

#### Khoảng cách nên chừa theo điện áp

| Đường nguồn | Khoảng cách tới net khác | Thường gặp ở |
| --- | --- | --- |
| 3.3V, 3.7V, 5V | 0.2mm | Vi điều khiển, cảm biến, USB, pin |
| 12V | 0.25-0.3mm | Quạt, LED dây, relay, xe máy |
| 24V | 0.5mm | Động cơ bước, thiết bị công nghiệp |
| 48V | 0.6mm trở lên | Pin xe điện, PoE |

Mức này áp dụng cho board có lớp phủ xanh, trong nhà, khô ráo. Board ngoài trời hoặc gắn trên xe thì chừa rộng hơn.

#### Đặt rule trong Altium

1. Tạo Net Class cho từng đường: `PWR_3V3`, `PWR_5V`, `PWR_12V`, `PWR_24V`.
2. Vào **Design → Rules → Routing → Width**, tạo một rule cho mỗi class theo bảng trên.
3. Vào **Electrical → Clearance**, tạo rule riêng cho `PWR_24V` trở lên.
4. Kéo các rule này lên trên rule chung `All`.

### Via

| Dùng cho | Lỗ / đường kính ngoài | Số lượng |
| --- | --- | --- |
| Tín hiệu | 0.3 / 0.6mm | 1 |
| Nguồn, GND của IC | 0.3 / 0.6mm | 1-2 via cho mỗi chân |
| Dòng lớn | 0.4 / 0.8mm trở lên | Ước lượng 0.5-1A mỗi via, nên đặt dư |
| Tản nhiệt dưới IC | 0.3mm | 4-9 via, nối xuống mặt GND |

### Khoảng cách

| Trường hợp | Giá trị nên dùng |
| --- | --- |
| Dây với dây, mạch điện áp thấp | 0.2mm |
| Phủ đồng với dây, pad | 0.25-0.3mm |
| Đồng với mép board | 0.5mm |
| Net 24-48V với net khác | 0.5mm trở lên |
| Mạch tự ủi | 0.5mm |

⚠️ **Điện 220V nguy hiểm chết người.** Khoảng cách phải theo tiêu chuẩn an toàn, giữa phần 220V và phần điện áp thấp thường từ 6-8mm trở lên. Khi mới học, hãy dùng adapter hoặc module nguồn có sẵn, không tự vẽ phần 220V.

### Giới hạn của xưởng

Đây là mức nhỏ nhất JLCPCB nhận cho đồng 1oz, theo [trang thông số của xưởng](https://jlcpcb.com/capabilities/pcb-capabilities). Đừng thiết kế sát mức này nếu không cần.

| Hạng mục | 1-2 lớp | 4 lớp |
| --- | --- | --- |
| Độ rộng dây / khoảng cách | 0.10 / 0.10mm | 0.09 / 0.09mm |
| Via, lỗ / đường kính ngoài | 0.15 / 0.25mm | 0.15 / 0.25mm |
| Đồng tới mép board (cắt phay) | 0.2mm | 0.2mm |
| Chữ in: nét / chiều cao | 0.15 / 1.0mm | 0.15 / 1.0mm |

## 4. Quy tắc cho từng loại linh kiện

Khi datasheet ghi khác bảng dưới đây, hãy làm theo datasheet.

### IC

- Mỗi chân nguồn có một tụ gốm 100nF, đặt cùng mặt và sát chân nhất có thể, lý tưởng trong 2-3mm.
- Mỗi khối IC thêm một tụ lớn 10µF trở lên.
- Đánh dấu chân 1 trên lớp in và kiểm tra lại footprint với datasheet.
- IC có pad tản nhiệt ở bụng: nối vào net datasheet yêu cầu, thường là GND, và đặt via xuống mặt đồng.
- Không để hở chân Reset, Enable, Boot. Thường kéo lên hoặc xuống bằng 10kΩ.

![Diagram: Tụ 100nF phải nằm sát chân nguồn IC (vị trí đặt tụ lọc · đúng và sai)](images/chart-d2ed502ebfbbc2c7.png)

*The text below describes the image above and may be incomplete or inexact.*

+ Nên: nguồn qua tụ rồi mới vào IC
+ 3V3
+ 100nF
+ via GND
+ VCC · GND
+ Vòng dây ngắn, tụ lọc nhiễu tốt
+ Không nên: tụ ở xa, dây vòng dài
+ 3V3
+ 100nF
+ VCC · GND
+ Dây dài có điện cảm, tụ gần như mất tác dụng
+ VCC — 3V3

### Tụ gốm (tụ pi, tụ 104)

- Không phân cực, lắp chiều nào cũng được. Mã `104` = 100nF, `103` = 10nF, `105` = 1µF.
- Chọn loại X7R hoặc X5R để lọc nguồn, C0G/NP0 cho thạch anh và mạch cần chính xác.
- Chọn điện áp ít nhất gấp 2 lần điện áp làm việc, vì điện dung của X5R/X7R giảm khi có điện áp đặt vào.
- Đừng đặt sát mép board hoặc lỗ ốc, tụ gốm dễ nứt khi board bị uốn.

**Bộ lọc Pi (tụ - cuộn cảm - tụ)** là thứ khác, trùng tên gọi. Nó lọc nhiễu nguồn: đặt ba linh kiện thẳng hàng theo chiều dòng điện, và đừng cho dây ngõ vào chạy gần ngõ ra.

### Tụ hóa

- **Có phân cực, lắp ngược có thể nổ.** Tụ chân cắm: chân dài là cực dương, vạch trên thân là cực âm.
- Chọn điện áp ít nhất gấp 1.5 lần. Ví dụ nguồn 12V dùng tụ 25V, nguồn 24V dùng tụ 50V.
- Đặt ở ngõ vào nguồn và gần tải lớn như động cơ. Tụ hóa đi kèm tụ 100nF, không thay thế được cho nhau.
- Để xa linh kiện nóng, vì nhiệt làm tụ nhanh hỏng.
- Tụ tantalum thì ngược ký hiệu: vạch trên thân là cực **dương**. Chọn điện áp gấp 2 lần.

### Điện trở

| Kích thước | Công suất thường gặp | Dùng cho |
| --- | --- | --- |
| 0603 | 0.1W | Tín hiệu, mạch gọn |
| 0805 | 0.125W | Dễ hàn tay, hợp cho người mới |
| 1206 | 0.25W | Dòng lớn hơn một chút |
| Chân cắm 1/4W | 0.25W | Mạch thử, mạch 1 lớp |

- Tính công suất `P = I² × R` và chỉ dùng tới khoảng 50% mức ghi.
- Giá trị hay gặp: kéo lên/xuống 10kΩ, I2C 4.7kΩ, LED ở 3.3V khoảng 1kΩ.
- Đặt điện trở nối tiếp gần phía phát tín hiệu.
- Điện trở đo dòng: đi hai dây đo riêng từ ngay hai đầu pad.

### Diode, LED và MOSFET

- Đánh dấu cực K (cathode) trên lớp in. Đây là chỗ hàn ngược nhiều nhất.
- Relay, động cơ DC, van điện từ phải có diode dập xung mắc ngược, đặt sát tải hoặc cổng nối.
- Diode chống tĩnh điện (TVS) đặt ngay sau cổng nối, trước khi dây đi vào IC.
- MOSFET: thêm 10-100Ω nối tiếp chân Gate và 10kΩ kéo về GND với loại kênh N. Đi mạch công suất bằng Polygon.

### Nguồn

- **Ổn áp tuyến tính (LM7805, AMS1117)**: nhiệt tỏa ra là `(Vào - Ra) × Dòng`. Từ 12V xuống 5V ở 0.5A là 3.5W, cần tản nhiệt.
- **Nguồn buck**: tụ vào, IC và diode đặt sát nhau. Vùng đồng nút SW giữ nhỏ. Dây hồi tiếp FB đi xa cuộn cảm.
- Với cuộn cảm, chọn dòng bão hòa lớn hơn dòng đỉnh của mạch.

### Thạch anh, module không dây và cổng nối

- **Thạch anh**: đặt sát chân IC, hai tụ tải nằm hai bên, không cho dây khác chạy bên dưới.
- **ESP32 và module có anten**: đặt anten ở mép hoặc nhô ra ngoài board. Nếu không được, Espressif khuyên chừa [ít nhất 15mm quanh anten](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s2/pcb-layout-design.html) không có đồng, dây hay linh kiện.
- **Cổng nối**: đặt ở mép board, ghi tên từng chân lên lớp in, chọn loại chịu đủ dòng.
- **Lỗ ốc M3**: khoan 3.2mm, chừa vùng trống đường kính khoảng 7mm cho đầu ốc.

## 5. PCB layout

Nhập rule trước, xếp linh kiện kỹ, rồi mới đi dây.

### Lệnh hay dùng

Phím tắt có thể khác theo phiên bản. Khi đang đi dây, nhấn **Shift+F1** để xem danh sách đúng với máy bạn, hoặc xem [trang phím tắt PCB của Altium](https://www.altium.com/documentation/altium-designer/shortcut-keys/pcb-editors).

| Phím | Tác dụng |
| --- | --- |
| Ctrl+W | Bắt đầu đi dây |
| Shift+W | Chọn độ rộng dây khi đang đi |
| 3 (khi đang đi dây) | Đổi nguồn độ rộng: tối thiểu, ưu tiên, tối đa |
| `*` ở phím số, hoặc Ctrl+Shift+lăn chuột | Đổi lớp và tự thêm via |
| Shift+Space | Đổi kiểu góc dây |
| Shift+R | Đổi cách xử lý vật cản: đẩy, tránh, bỏ qua |
| Backspace | Xóa góc vừa đi |
| Shift+S | Chỉ xem một lớp |
| Q | Đổi mm và mil |
| G | Đổi bước lưới |
| Ctrl+M | Đo khoảng cách |
| Ctrl+bấm vào dây | Làm sáng cả net |
| P, V | Đặt via |
| P, G | Vẽ Polygon để phủ đồng |
| 2 và 3 (khi không đi dây) | Xem 2D và 3D |

### Các rule cần đặt

Mở **Design → Rules**. Khi một dây khớp nhiều rule cùng loại, Altium dùng rule có ưu tiên cao nhất, nên rule riêng phải nằm trên rule chung.

| Rule | Phạm vi | Giá trị bắt đầu |
| --- | --- | --- |
| Clearance | All | 0.2mm |
| Width | All | nhỏ nhất 0.2, ưu tiên 0.25, lớn nhất 3mm |
| Width\_Power | Net Class nguồn | theo bảng dòng điện ở mục 3 |
| Routing Via Style | All | lỗ 0.3, ngoài 0.6mm |
| Polygon Connect Style | All | Relief Connect, để chân GND dễ hàn |
| Board Outline Clearance | All | 0.5mm |

Cách tạo Net Class từ schematic: vẽ **Blanket** quanh nhóm dây, đặt **Parameter Set** chạm viền khung, thêm Net Class trong Properties, rồi Update PCB.

Nếu không thấy **Design → Rules**, project đang bật Constraint Manager và rule được đặt ở đó.

### Xếp linh kiện

1. Đặt cổng nối, lỗ ốc, nút bấm, anten theo vỏ hộp.
2. Đặt IC chính ở giữa, xoay để dây nối ít cắt nhau.
3. Đặt tụ lọc và thạch anh sát IC.
4. Gom khối nguồn vào một góc, tách khỏi phần analog.
5. Chừa khoảng cách ít nhất 0.5mm giữa linh kiện nhỏ, rộng hơn nếu hàn tay.

### Đi dây

- Thứ tự: nguồn buck và tụ lọc, thạch anh và USB, tín hiệu nhạy, tín hiệu thường, cuối cùng phủ GND.
- Dây ngắn và thẳng, góc 45°. Góc 90° ở tốc độ thấp không làm hỏng mạch, nhưng 45° gọn hơn.
- **Không cho dây tín hiệu chạy ngang khe hở của mặt GND.** Dòng quay về phải đi vòng và gây nhiễu.
- Dây nhanh đổi lớp thì đặt một via GND ngay bên cạnh.
- Không để mảng đồng GND bị cô lập. Rải via nối GND giữa các lớp, cách nhau khoảng 5-10mm.
- Sửa dây xong phải đổ lại đồng: **Tools → Polygon Pours → Repour All**.

### Từ 1 lớp đến 4 lớp

![Diagram: Mỗi lớp tín hiệu nên có mặt GND liền ở gần (cách xếp lớp · board 2 lớp và 4 lớp)](images/chart-4c22de5b10e4650e.png)

*The text below describes the image above and may be incomplete or inexact.*

+ Board 2 lớp
+ Lớp 1: linh kiện, tín hiệu, nguồn
+ lõi cách điện FR-4
+ Lớp 2: GND, ít dây nhất có thể (highlighted)
+ Board 4 lớp
+ Lớp 1: linh kiện, tín hiệu nhanh
+ Lớp 2: GND liền, không cắt (highlighted)
+ Lớp 3: nguồn 3V3, 5V
+ Lớp 4: tín hiệu chậm, phủ GND

| Số lớp | Hợp với | Điểm cần nhớ |
| --- | --- | --- |
| 1 lớp | Mạch nguồn, NE555, relay, tự ủi | Dây từ 0.5mm, chỗ bí dùng dây nhảy hoặc điện trở 0Ω |
| 2 lớp | Board Arduino, ESP32, driver nhỏ | Dây chủ yếu ở lớp trên, lớp dưới dành cho GND |
| 4 lớp | USB nhanh, mạch dày, nhiều nguồn | Lớp GND bên trong liền nguyên, đặt cấu tạo lớp ở **Design → Layer Stack Manager** |

Với board 4 lớp, lớp 4 nằm cạnh lớp nguồn nên không hợp cho tín hiệu nhanh. Nếu cả hai mặt đều có tín hiệu nhanh, dùng cả lớp 2 và lớp 3 làm GND, còn nguồn đi bằng Polygon.

## 6. Kiểm tra và lưu file

### Checklist trước khi đặt mạch

- [ ] Validate schematic không còn lỗi
- [ ] Mỗi chân nguồn IC có tụ 100nF đặt sát chân
- [ ] Tụ hóa, diode, LED, chân 1 của IC có ký hiệu rõ và đúng chiều
- [ ] Footprint đã so với datasheet hoặc linh kiện thật
- [ ] Dây nguồn đủ rộng theo dòng điện
- [ ] Không còn net chưa nối, đã đổ lại đồng
- [ ] DRC không còn lỗi
- [ ] Có tên board, Rev và ngày trên lớp in
- [ ] Đã in giấy tỉ lệ 1:1 và đặt thử linh kiện
- [ ] Đã mở Gerber kiểm tra từng lớp và lỗ khoan

### Quản lý phiên bản

Lên Rev mới khi bản cũ đã đem đi đặt mạch. Chưa đặt thì vẫn là RevA, dù sửa bao nhiêu lần.

```
Ten_Project/
├── Design/              bản đang vẽ, chỉ sửa ở đây
└── Release/             bản đã đặt mạch, không sửa nữa
    ├── RevA_2026-12-30/
    │   ├── Source.zip
    │   ├── Gerber.zip
    │   ├── Schematic.pdf
    │   └── BOM.xlsx
    └── RevB_.../
```

Không đổi tên `.SchDoc` hay `.PcbDoc` theo từng Rev, vì project dễ mất liên kết. Sao lưu cả thư mục lên Google Drive hoặc OneDrive.

## 7. Thiết kế với chip trần

Dùng chip trần nghĩa là bạn tự làm phần mà module đã làm sẵn: nguồn, reset, boot, xung nhịp, flash và anten. Nên bắt đầu bằng **chip không có sóng vô tuyến** như STM32G0 hoặc RP2040, vì mạch RF khó hơn nhiều và cần máy đo chuyên dụng.

![Diagram: Sáu khối cần xét quanh một chip trần (hệ thống tối thiểu của vi điều khiển · 6 khối)](images/chart-28b7ea8bcec974bf.png)

+ Vi điều khiển (highlighted) · STM32, RP2040, ESP32-S3
+ Nguồn 3V3 · 100nF cho mỗi chân nguồn
+ Reset · tụ lọc và nút nhấn
+ Chân chọn boot · đúng mức lúc khởi động
+ Xung nhịp · thạch anh hoặc bộ nội
+ Cổng nạp, gỡ lỗi · SWD, USB hoặc UART
+ Bộ nhớ flash · có sẵn hoặc gắn ngoài
+ Nguồn 3V3 — Vi điều khiển
+ Reset — Vi điều khiển
+ Chân chọn boot — Vi điều khiển
+ Vi điều khiển — Xung nhịp; Cổng nạp, gỡ lỗi; Bộ nhớ flash

### Đọc tài liệu theo thứ tự nào

1. **Datasheet**: sơ đồ chân, điện áp, dòng, kích thước vỏ.
2. **Hardware design guide** của hãng: mạch tối thiểu và cách layout.
3. **Schematic board mẫu** của hãng (Nucleo, DevKit): đối chiếu với mạch của mình.
4. **Errata**: danh sách lỗi của chip mà hãng đã công bố.
5. **Reference manual**: thanh ghi và ngoại vi, dùng khi viết firmware.

### Chip đầu tiên: STM32G0

| Khối | Cách làm |
| --- | --- |
| Nguồn | 100nF và 4.7µF ở cặp chân VDD/VSS, đặt sát chân, theo [AN5096 của ST](https://www.st.com/resource/en/application_note/an5096-getting-started-with-stm32g0-mcus-hardware-development-stmicroelectronics.pdf) |
| Reset (NRST) | 100nF về GND, đưa ra cổng nạp |
| Boot | Trên nhiều chip G0, BOOT0 dùng chung chân PA14 với SWCLK; đừng gắn tải làm sai mức lúc khởi động |
| Xung nhịp | Bộ dao động nội đủ cho bài đầu tiên; thêm thạch anh khi cần chính xác |
| Cổng nạp | Đưa ra 3V3, GND, SWDIO, SWCLK, NRST |
| Ngõ ra | Một LED và một UART để kiểm tra chip còn sống |

### Chip có Wi-Fi: ESP32-S3

Số liệu theo [checklist schematic](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html) và [hướng dẫn layout](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html) của Espressif.

| Khối | Yêu cầu |
| --- | --- |
| Nguồn | 3.3V, cấp được từ 500mA; tụ từ 10µF ở ngõ vào, chống ESD |
| CHIP\_PU | 10kΩ kéo lên và 1µF về GND, không được để hở |
| Thạch anh | 40MHz, sai số trong ±10ppm, cách chân clock ít nhất 2mm, không có via trên dây clock |
| Chân strapping | GPIO0, 3, 45, 46; GPIO0 kéo lên, không gắn tụ lớn |
| USB | GPIO19 là D-, GPIO20 là D+; chừa điện trở nối tiếp 22 hoặc 33Ω gần chip |
| UART0 | 499Ω nối tiếp trên TX |
| Flash | Bắt buộc, chọn chip có flash bên trong để đỡ phải đi dây |
| Dây 3.3V | Dây chính từ 25mil (0.64mm), nhánh VDD3P3 từ 20mil (0.51mm) |
| Pad bụng | Ít nhất 9 via xuống GND |
| Anten | Dây 50Ω, mạch phối hợp CLC sát chip, không có via trên dây RF |
| Số lớp | Nên dùng 4 lớp, lớp 2 là GND liền |

Tụ tải thạch anh tính bằng công thức sau, với C1 và C2 bằng nhau:

```latex
C_1 = C_2 = 2 \times (C_L - C_{stray})
```

C\_L lấy trong datasheet thạch anh, C\_stray là điện dung ký sinh, thường ước lượng 2-5pF. Ví dụ C\_L = 10pF, C\_stray = 3pF thì mỗi tụ là 14pF, chọn 15pF rồi đo lại.

### Module ESP32 có sẵn anten

Đây là loại có vỏ kim loại che chip và một đoạn anten in ngay trên mạch của module. Thạch anh, flash và mạch phối hợp RF đã nằm bên trong, nên bạn chỉ lo nguồn, reset, boot, cổng nạp và vị trí đặt anten.

| Dạng | Bên trong có gì | Anten |
| --- | --- | --- |
| Chip trần (ESP32-S3) | Chỉ có chip, một số mã có flash | Tự thiết kế |
| Chip gộp SiP (ESP32-PICO-D4) | Chip, flash, thạch anh trong một vỏ nhỏ | **Không có**, phải tự thêm |
| Module đuôi thường (WROOM-1, MINI-1) | Chip, flash, thạch anh, mạch RF | Có sẵn anten in |
| Module đuôi U (WROOM-1U, MINI-1U) | Như trên | Có đầu cắm để gắn anten rời |

Chọn đuôi U khi board nằm trong vỏ kim loại, vì vỏ kim loại chặn sóng của anten in.

#### Một số module hay dùng

| Module | Kích thước | Số GPIO | Hợp với |
| --- | --- | --- | --- |
| ESP32-S3-WROOM-1 | 18 × 25.5 × 3.1mm | 36 | Màn hình, camera, cần nhiều chân |
| ESP32-S3-MINI-1 | 15.4 × 20.5 × 2.4mm | 39 | Cần nhiều chân mà board nhỏ |
| ESP32-C6-WROOM-1 | 18 × 25.5 × 3.1mm | 23 | Wi-Fi 6, Zigbee, Thread |
| ESP32-C3-WROOM-02 | 18 × 20 × 3.2mm | 15 | Mạch đơn giản, dễ hàn hơn MINI |
| ESP32-C3-MINI-1 | 13.2 × 16.6 × 2.4mm | 15 | Mạch rất nhỏ |

Kích thước và số chân theo [danh sách module của Espressif](https://www.espressif.com/en/products/modules). Dòng WROOM có chân ở mép, hàn tay được. Dòng MINI có pad nằm dưới bụng, cần khò nhiệt hoặc bếp hàn.

#### Mạch tối thiểu quanh module

- **Nguồn 3.3V**: cấp được từ 500mA, có tụ 10-22µF và 100nF sát chân 3V3.
- **Chân EN**: 10kΩ kéo lên 3.3V, 1µF về GND, thêm nút nhấn reset.
- **Chân boot**: thêm nút nhấn xuống GND. ESP32 và S3 dùng GPIO0, C3 và C6 dùng GPIO9.
- **Cổng nạp**: S3, C3 và C6 nạp thẳng qua USB có sẵn trên chip. ESP32 đời đầu cần mạch USB-UART như CP2102 hoặc CH340.
- **GND**: nối mọi chân GND và pad bụng xuống mặt GND bằng nhiều via.

⚠️ Trên ESP32-S3-WROOM-1 bản có PSRAM Octal (mã có R8 hoặc R16V), GPIO35, 36 và 37 đã dùng cho PSRAM, không được nối việc khác.

#### Đặt module lên board

Làm theo [hướng dẫn của Espressif](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html):

1. Tốt nhất là để phần anten **nhô ra ngoài mép board**.
2. Nếu không nhô ra được, đặt anten sát mép và cắt bỏ phần board ở dưới và hai bên anten.
3. Không đặt module ở giữa board.
4. Dưới anten không có đồng, dây hay linh kiện ở **mọi lớp**. Trong Altium, vẽ **Keepout** cho tất cả các lớp ở vùng này.
5. Phủ GND và rải nhiều via gần khu vực anten, nhưng nằm ngoài vùng cấm.
6. Trong vỏ hộp, chừa ít nhất 15mm quanh anten. Để pin, ốc kim loại, loa và dây nguồn ra xa.
7. Thử tầm sóng khi đã lắp vào vỏ, không chỉ khi board để trần.

### Khi nào nên giữ module

Module Wi-Fi/Bluetooth đã được cân chỉnh anten và thường đã có chứng nhận vô tuyến. Tự làm mạch RF thì phải cân chỉnh bằng máy phân tích mạng (VNA) và chứng nhận lại nếu bán sản phẩm. Với số lượng ít, module thường rẻ và chắc chắn hơn. Tự làm chip trần đáng giá khi cần board nhỏ, số lượng lớn, hoặc để học.

### Hàn và gỡ lỗi

- Bài đầu chọn vỏ LQFP hoặc TSSOP, nhìn thấy chân và sửa bằng mỏ hàn được. QFN cần khò nhiệt, BGA để sau cùng.
- Đặt stencil cùng lúc với PCB nếu có QFN.
- Chừa điểm đo cho mọi đường nguồn, GND, reset và UART.

## 8. Mạch tốc độ cao

Một đường dây là “tốc độ cao” khi nó dài so với **thời gian sườn xung**, không phải khi tần số clock lớn. Sườn xung càng dốc thì dây càng ngắn đã phải tính.

### Khi nào phải tính trở kháng

Tín hiệu đi trong FR-4 khoảng 15cm mỗi nano giây. Quy tắc hay dùng: khi dây dài hơn 1/6 quãng đường tín hiệu đi được trong thời gian sườn xung thì xem là đường truyền.

| Thời gian sườn xung | Chiều dài bắt đầu cần chú ý |
| --- | --- |
| 5ns | 12.5cm |
| 1ns | 2.5cm |
| 0.5ns | 1.25cm |
| 0.2ns | 0.5cm |

### Trở kháng của các giao tiếp hay gặp

| Giao tiếp | Trở kháng | Ghi chú |
| --- | --- | --- |
| Dây RF, anten | 50Ω đơn | Đi lớp ngoài, không via |
| USB 2.0 | 90Ω vi sai | Lệch trong cặp tối đa 50mil (1.27mm), tối đa 4 via mỗi dây |
| USB 3.x | 90Ω vi sai | Tránh stub và via thừa |
| Ethernet 100M/1G | 100Ω vi sai | Từ chip PHY tới biến áp và cổng RJ45 |
| HDMI, LVDS, MIPI | 100Ω vi sai | Cân cả trong cặp lẫn giữa các cặp |
| DDR3 trở lên | Theo hướng dẫn của chip điều khiển | Cân theo từng nhóm byte, nên chép sát thiết kế mẫu |

Số liệu USB 2.0 lấy từ [bảng thông số layout SPRAAR7 của TI](https://ti.com/document-viewer/lit/html/SPRAAR7J/GUID-B0BF20B0-BFB9-4B93-9465-95546688DDF1).

### Cách làm trong Altium

1. Chọn cấu tạo lớp thật của xưởng, nhập vào **Design → Layer Stack Manager**.
2. Mở tab **Impedance**, thêm mức 50Ω, 90Ω, 100Ω. Altium tính ra độ rộng và khe hở của dây.
3. So kết quả với máy tính trở kháng của xưởng, và ghi yêu cầu kiểm soát trở kháng khi đặt mạch.
4. Trong schematic, đặt tên cặp dây kết thúc bằng `_P` và `_N`, rồi gắn directive **Differential Pair**.
5. Tạo rule **Differential Pairs Routing** và **Matched Lengths** cho cặp đó.
6. Đi dây bằng **Route → Interactive Differential Pair Routing**, sau đó chỉnh chiều dài bằng **Interactive Length Tuning**.

### Quy tắc đi dây

- Dây nhanh luôn nằm trên một mặt GND liền, không cắt ngang khe hở.
- Hai dây trong cặp đi song song, đối xứng, đổi lớp cùng một chỗ và có via GND bên cạnh.
- Bù chiều dài ngay gần chỗ gây lệch.
- Để khoảng cách giữa các dây nhanh ít nhất gấp 3 lần độ rộng dây để giảm nhiễu chéo.
- Không để nhánh cụt (stub), kể cả điểm đo nằm lệch khỏi dây.
- Điện trở nối tiếp 22-33Ω đặt sát chân phát giúp giảm dội xung cho clock và SPI nhanh.
- Đặt linh kiện chống ESD sát cổng, dây đi thẳng qua chân của nó.

### Nguồn cho chip nhanh

- Mặt nguồn và mặt GND nằm sát nhau giúp giảm trở kháng nguồn.
- Kết hợp tụ lớn gần khối nguồn với nhiều tụ 100nF và 1µF vỏ nhỏ sát chân chip.
- Mỗi pad GND của tụ có via riêng, dây nối ngắn nhất có thể.
- Kiểm tra trình tự bật nguồn khi chip có nhiều mức điện áp.

### Chống nhiễu EMI

- Vòng dòng điện càng nhỏ thì phát xạ càng ít. Đây là quy tắc quan trọng nhất.
- Giữ nút SW của nguồn buck và dây clock nhỏ, ngắn, xa cổng cáp.
- Rải via GND quanh mép board và lọc nhiễu ở mọi cổng có cáp dài.
- **Không tách GND digital và analog một cách máy móc.** Với phần lớn board, một mặt GND liền kèm bố trí linh kiện theo khu vực cho kết quả tốt hơn.

## 9. Firmware và phần mềm

Kỹ sư phần cứng giỏi phải tự viết được chương trình để chứng minh board của mình chạy đúng. Ngôn ngữ cần nắm chắc nhất là **C**.

### Học theo thứ tự này

| Bước | Nội dung | Biết là đạt khi |
| --- | --- | --- |
| 1. C cho nhúng | Con trỏ, struct, phép toán bit, `volatile` | Tự viết hàm bật/tắt bit thanh ghi |
| 2. Ngoại vi cơ bản | GPIO, timer, PWM, ADC, UART | Nháy LED bằng thanh ghi, không dùng thư viện |
| 3. Giao tiếp | I2C, SPI, CAN | Tự viết driver cảm biến từ datasheet |
| 4. Ngắt và DMA | Ưu tiên ngắt, bộ đệm vòng | Nhận UART liên tục mà không mất dữ liệu |
| 5. RTOS | Task, queue, semaphore (FreeRTOS) | Chia một chương trình thành 3 task chạy ổn định |
| 6. Hệ thống | Bootloader, cập nhật từ xa, tiết kiệm pin, watchdog | Board tự phục hồi khi chương trình bị treo |
| 7. Mở rộng | Embedded Linux hoặc FPGA | Chọn một hướng theo sở thích |

### Bộ công cụ

| Việc | Công cụ |
| --- | --- |
| STM32 | STM32CubeMX, STM32CubeIDE, mạch nạp ST-LINK |
| ESP32 | ESP-IDF, dùng khi đã quen Arduino |
| Gỡ lỗi | Breakpoint và xem biến qua SWD/JTAG, không chỉ `printf` |
| Quản lý mã | Git, dùng cho cả code lẫn file thiết kế |
| Kịch bản trên máy tính | Python: đọc serial, vẽ đồ thị, kiểm tra board tự động |

### Phần cứng và firmware phải làm cùng nhau

- **Chốt sơ đồ chân trước khi layout.** Mở CubeMX hoặc bảng chức năng chân để chắc chắn không có hai ngoại vi giành một chân.
- Đổi chân để đi dây dễ hơn, rồi cập nhật lại firmware và schematic cùng lúc.
- Ghi bảng chân vào project: tên net, số chân, chức năng, mức kích hoạt.
- Đặt điện trở để ngõ ra công suất ở trạng thái **tắt** khi chip đang reset.
- Dành một chân đọc phiên bản phần cứng để một firmware chạy được cho cả RevA và RevB.

## 10. Bật board lần đầu và tìm lỗi

Đừng cắm nguồn ngay khi vừa hàn xong. Làm theo thứ tự dưới đây sẽ tránh cháy cả board vì một chỗ chập.

### Trình tự bật board

1. Soi mối hàn, kiểm tra chiều IC, diode và tụ phân cực.
2. Đo điện trở giữa từng đường nguồn và GND khi chưa cấp điện. Gần 0Ω là có chập.
3. Cấp nguồn bằng bộ nguồn chỉnh được, giới hạn dòng khoảng 50-100mA.
4. Đo từng mức điện áp: 5V, 3.3V, rồi các mức còn lại.
5. Sờ hoặc dùng camera nhiệt tìm linh kiện nóng bất thường. Không sờ mạch có điện áp cao.
6. Kiểm tra reset và xung nhịp, rồi kết nối mạch nạp để đọc ID của chip.
7. Nạp chương trình nháy LED, sau đó thử từng ngoại vi một.
8. Ghi mọi lỗi vào danh sách sửa cho Rev sau.

### Lỗi hay gặp

| Hiện tượng | Kiểm tra trước |
| --- | --- |
| Mạch nạp không thấy chip | Nguồn chip, GND chung, dây SWDIO/SWCLK bị đảo, chân reset bị giữ thấp |
| Chip chạy lúc được lúc không | Tụ lọc, chân boot hoặc reset để hở, sụt nguồn |
| ESP32 reset khi bật Wi-Fi | Nguồn không đủ dòng đỉnh, tụ đầu vào nhỏ |
| I2C không phản hồi | Thiếu điện trở kéo lên, sai địa chỉ, đảo SDA/SCL |
| UART ra ký tự lạ | Sai baud, sai xung nhịp, chưa nối GND chung |
| ADC nhảy số | Nhiễu nguồn, thiếu tụ ở chân ADC, dây đi gần nguồn buck |
| USB không nhận | Đảo D+/D-, cáp chỉ có dây sạc, thiếu điện trở CC ở cổng USB-C |

### Dụng cụ nên có

| Giai đoạn | Dụng cụ |
| --- | --- |
| Bắt đầu | Đồng hồ đo, mỏ hàn chỉnh nhiệt, flux, nhíp, nguồn có giới hạn dòng |
| Trung cấp | Logic analyzer, mạch nạp ST-LINK, máy khò, kính hiển vi |
| Nâng cao | Oscilloscope từ 100MHz, NanoVNA cho anten, tải điện tử |

Khi đo nhiễu nguồn bằng oscilloscope, dùng lò xo GND ngắn ở đầu que đo. Dây kẹp GND dài sẽ tự thu nhiễu và cho kết quả sai.

## 11. Lộ trình dự án

Mỗi dự án chỉ thêm một hoặc hai thứ mới, và chỉ qua dự án sau khi board trước đã chạy thật.

| Dự án | Số lớp | Phần cứng học được | Firmware học được |
| --- | --- | --- | --- |
| 1. Nguồn 12V xuống 5V | 1 | Trọn quy trình, tản nhiệt | Chưa cần |
| 2. Board dùng module ESP32 | 2 | USB, nguồn 3.3V, anten, mặt GND | GPIO, UART, I2C |
| 3. Board STM32G0 chip trần | 2 | Reset, boot, SWD, tụ lọc | Thanh ghi, timer, ngắt |
| 4. Driver động cơ hoặc nguồn buck | 2 | Dòng lớn, tản nhiệt, nhiễu | PWM, ADC, điều khiển PID |
| 5. Board STM32 có USB và CAN | 4 | Xếp lớp, cặp vi sai, chống ESD | DMA, FreeRTOS, USB |
| 6. Board ESP32-S3 chip trần | 4 | Thạch anh, RF 50Ω, đo anten | ESP-IDF, cập nhật từ xa |
| 7. Board có Ethernet hoặc bộ nhớ ngoài | 4-6 | Cân chiều dài, toàn vẹn tín hiệu | Mạng, hiệu năng |
| 8. Board chạy Linux có DDR | 6 trở lên | BGA, DDR, nhiều mức nguồn | Embedded Linux, driver |

### Kiến thức nền nên học song song

- **Mạch điện và điện tử tương tự**: Ohm, Kirchhoff, RC, op-amp, transistor, MOSFET.
- **Trường điện từ cơ bản**: giúp hiểu vì sao dòng quay về và trở kháng quan trọng.
- **Mô phỏng**: LTspice cho mạch nguồn và mạch lọc.
- **Tiếng Anh đọc datasheet**: gần như mọi tài liệu gốc đều bằng tiếng Anh.

### Thói quen giúp tiến bộ nhanh

- Trước khi đặt mạch, nhờ người khác xem lại schematic và layout.
- Mở file thiết kế mẫu của hãng và tự hỏi vì sao họ đặt từng linh kiện ở đó.
- Sau mỗi board, viết nửa trang: lỗi gì, nguyên nhân, Rev sau sửa thế nào.
- Đưa dự án lên GitHub kèm ảnh và schematic. Đây là hồ sơ xin việc tốt nhất cho sinh viên.

## 12. Thực hành: thiết kế board quanh một module

Coi module như một linh kiện SMD lớn đã có sẵn bộ xử lý và sóng vô tuyến. Việc của bạn là cấp nguồn sạch, cho nó khởi động đúng, nạp được chương trình, đặt anten thoáng, rồi nối ra ngoại vi.

Ví dụ dùng **ESP-32S**: 38 chân ở mép, bước chân 1.27mm, kích thước 18 × 25.5mm. Cách làm này dùng lại được cho module khác, xem bảng ở cuối mục.

![Diagram: Bố trí board quanh module, anten nhô ra ngoài mép (bố trí board dùng module · nhìn từ trên, không theo tỉ lệ)](images/chart-0c8d1e5010d080fd.png)

*The text below describes the image above and may be incomplete or inexact.*

+ vùng trống: không đồng, không kim loại
+ anten
+ Module
+ LDO 3.3V
+ tụ
+ USB-UART
+ USB-C
+ Reset
+ Boot
+ Cảm biến
+ Ngõ ra tải
+ board, có mặt GND
+ USB-C → LDO 3.3V (đường nguồn)
+ LDO 3.3V → tụ (đường nguồn)
+ USB-C → USB-UART (đường tín hiệu)
+ USB-UART → Module (đường tín hiệu)
+ Module → Cảm biến (đường tín hiệu)
+ Module → Ngõ ra tải (đường tín hiệu)
+ tụ — Module (đường nguồn)

### Bước 1: Tạo symbol và footprint

1. Tải datasheet của đúng mã module, mở trang *PCB Land Pattern*.
2. Trong Altium, tìm linh kiện ở **Manufacturer Part Search** trước. Nếu không có thì tự vẽ footprint theo datasheet.
3. Chia symbol theo nhóm: nguồn, điều khiển, UART, GPIO. Không cần xếp chân đúng vị trí thật.
4. Vẽ thêm vùng cấm quanh anten ngay trong footprint để board nào cũng có.
5. In footprint tỉ lệ 1:1 và đặt module thật lên thử.

### Bước 2: Vẽ 5 khối trên schematic

| Khối | Linh kiện | Ghi chú |
| --- | --- | --- |
| Nguồn vào | USB-C, hai điện trở 5.1kΩ ở CC1 và CC2, diode chống tĩnh điện | Thiếu điện trở CC thì cáp C-C không cấp điện |
| Ổn áp 3.3V | AMS1117-3.3 hoặc LDO tương đương, tụ vào 10µF, tụ ra 22µF | Cấp được từ 500mA; ở 0.5A nó tỏa khoảng 0.85W nên cần mảng đồng tản nhiệt |
| Module | 10µF và 100nF sát chân 3V3 | Nối mọi chân GND |
| Nạp chương trình | CP2102N hoặc CH340C, hai transistor NPN, 499Ω trên TX | TX của chip này nối RX của chip kia |
| Reset và Boot | EN: 10kΩ lên 3.3V, 1µF về GND, nút nhấn. IO0: 10kΩ lên 3.3V, nút nhấn | Không gắn tụ lớn vào IO0 |

### Chi tiết khối nạp code qua UART

Máy tính chỉ có USB, còn ESP32 đời đầu nạp code qua UART0. Vì vậy cần một chip đổi USB sang UART, và một mạch đưa ESP32 vào chế độ nạp.

![Diagram: TX và RX phải nối chéo giữa CH340C và module (nối CH340C với module ESP-32S · số là số chân)](images/chart-644d3b4d1555e4f2.png)

*The text below describes the image above and may be incomplete or inexact.*

+ USB-C
+ D+ · D-
+ CH340C
+ TXD 2
  + 5 UD+
  + 6 UD-
  + 16 VCC
  + 4 V3
  + 1 GND
  + RXD 3
  + DTR# 13
  + RTS# 14
+ 3V3
+ GND
+ Mạch tự nạp (highlighted) · hai transistor
+ ESP-32S
+ 34 RXD0 (IO3) · 35 TXD0 (IO1) · 3 EN · 25 IO0
+ D+ — TXD 2, TXD 2
+ TXD 2 — GND, 34 RXD0 (IO3)
+ TXD 2 — 34 RXD0 (IO3): 499Ω
+ TXD 2 — Mạch tự nạp, Mạch tự nạp
+ Mạch tự nạp — 34 RXD0 (IO3), 34 RXD0 (IO3)

#### Bảng nối dây

Số chân module theo [datasheet ESP32-WROOM-32](https://documentation.espressif.com/esp32-wroom-32_datasheet_en.pdf). ESP-32S cùng kiểu 38 chân, nhưng hãy đối chiếu lại với tài liệu của nơi bán.

| CH340C | Nối tới | Ghi chú |
| --- | --- | --- |
| 2 TXD | Chân 34 RXD0 của module | Phát nối với thu |
| 3 RXD | Chân 35 TXD0 của module, qua 499Ω | Đặt điện trở sát module |
| 13 DTR# | Mạch tự nạp | Điều khiển IO0 |
| 14 RTS# | Mạch tự nạp | Điều khiển EN |
| 5 UD+, 6 UD- | D+ và D- của USB-C | Nối cả hai cặp chân D+/D- trên cổng USB-C |
| 16 VCC, 4 V3 | 3.3V, thêm tụ 100nF | Nối VCC và V3 với nhau khi dùng 3.3V |
| 1 GND | GND | GND chung với module |
| Các chân còn lại | Để hở, đặt No ERC | CH340C không cần thạch anh |

⚠️ **Cấp CH340C bằng 3.3V, không phải 5V.** Nếu cấp 5V, chân TXD có thể ra mức 5V và làm hỏng chân RXD0 của ESP32, vốn chỉ chịu 3.3V.

#### Điện trở 499Ω có thay được không

Thay được. Dùng **470Ω hoặc 510Ω** là tốt nhất, và mọi giá trị từ 220Ω đến 1kΩ đều chạy ổn. Con số 499Ω chỉ là một giá trị chuẩn của dòng điện trở sai số 1% (E96). Dòng 5% (E24) dễ mua hơn có 470Ω và 510Ω.

Điện trở này có hai tác dụng:

- **Giảm nhiễu**: làm sườn xung bớt dốc nên bớt hài bậc cao gần khối Wi-Fi. Đây là lý do [Espressif khuyên dùng](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html) trên chân TXD0.
- **Hạn dòng**: bảo vệ chân khi lỡ nối nhầm TX với TX, hoặc chập xuống GND.

Thời gian sườn xung trong bảng ước tính với điện dung đường dây 50pF. Một bit dài 8.7µs ở tốc độ 115200 và 1.09µs ở tốc độ 921600.

| Giá trị | Dòng khi chập ở 3.3V | Sườn xung | Đánh giá |
| --- | --- | --- | --- |
| 100Ω | 33mA | 0.01µs | Hạn dòng yếu |
| 220Ω | 15mA | 0.02µs | Dùng được |
| 330Ω | 10mA | 0.04µs | Dùng tốt |
| **470Ω, 510Ω** | 6.5-7mA | 0.05µs | Nên dùng |
| 1kΩ | 3.3mA | 0.11µs | Dùng được, kể cả 921600 khi dây ngắn |
| 2.2kΩ | 1.5mA | 0.24µs | Chạy được ở 115200, ít dự phòng ở 921600 |
| 10kΩ | 0.33mA | 1.1µs | Không dùng, sườn xung dài bằng cả một bit ở 921600 |

Trở quá lớn gây lỗi chủ yếu vì **làm chậm sườn xung**, không phải vì sụt áp: chân RXD gần như không lấy dòng, nên mức điện áp hầu như không đổi. Dây nối càng dài thì điện dung càng lớn, khi đó nên chọn trở nhỏ hơn hoặc giảm tốc độ nạp.

#### Mạch tự nạp

![Diagram: Hai transistor nối chéo để máy tính tự đưa chip vào chế độ nạp (mạch tự nạp · hai transistor NPN)](images/chart-8a62cca79a44d56d.png)

*The text below describes the image above and may be incomplete or inexact.*

+ Reset
+ Boot
+ DTR
+ RTS
+ 10kΩ
+ 10kΩ · 3V3
+ Q1
+ Q2
+ 3V3
+ 10kΩ
+ 10kΩ
+ 1µF
+ GND · GND
+ GND
+ EN
+ IO0
+ Chỗ dây cắt nhau không có chấm tròn là không nối.

| Transistor | Chân B (qua 10kΩ) | Chân E | Chân C |
| --- | --- | --- | --- |
| Q1 | DTR | RTS | EN |
| Q2 | RTS | DTR | IO0 |

Dùng transistor NPN thông dụng như SS8050 hoặc MMBT3904. Cách nối này giống [board DevKitC của Espressif](https://dl.espressif.com/dl/schematics/esp32_devkitc_v4_sch.pdf), và hoạt động theo bảng sau:

| DTR | RTS | EN | IO0 | Kết quả |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | Chạy bình thường |
| 0 | 0 | 1 | 1 | Chạy bình thường |
| 1 | 0 | 0 | 1 | Chip bị reset |
| 0 | 1 | 1 | 0 | Vào chế độ nạp khi EN vừa lên cao |

Tụ 1µF ở EN là bắt buộc nên có: nó làm EN lên chậm hơn, để IO0 kịp xuống thấp trước. Thiếu tụ này, máy tính hay báo không kết nối được, nhất là trên Windows.

#### Vì sao cần hai transistor

- **Tránh chip bị giữ ở reset.** Nhiều phần mềm Serial kéo cả DTR và RTS xuống thấp khi mở cổng. Nếu nối thẳng, EN và IO0 cùng bị kéo thấp và ESP32 không chạy. Với mạch nối chéo, hai tín hiệu bằng nhau thì cả hai transistor đều tắt.
- **Chỉ kéo xuống, không đẩy lên.** Transistor nối EN hoặc IO0 xuống mức thấp, còn điện trở 10kΩ lo việc kéo lên. Nhờ vậy nút Reset và Boot dùng chung dây mà không xung đột.
- **Chân E không nối GND** vì mỗi transistor phải so sánh hai tín hiệu: chỉ dẫn khi chân B cao và chân E thấp.

#### Dùng transistor nào được

Tải ở đây rất nhỏ: điện trở kéo lên chỉ tạo dòng khoảng 0.33mA. Vì vậy gần như mọi transistor **NPN tín hiệu nhỏ** đều dùng được.

| Mã | Vỏ | Dòng tối đa | Vì sao chọn |
| --- | --- | --- | --- |
| **[SS8050](https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/2308231036_MDD-Microdiode-Electronics-SS8050_C431710.pdf)** | SOT-23 | 1.5A | Espressif dùng trên DevKitC, rẻ, dễ mua |
| **[MMBT3904](https://www.farnell.com/datasheets/454047.pdf)** | SOT-23 | 200mA | Rất phổ biến, nhiều hãng sản xuất |
| MMBT2222A, BC847 | SOT-23 | 600mA, 100mA | Thay thế tốt khi hết hai loại trên |
| [BC847BDW1](https://dl.espressif.com/dl/schematics/esp32-h2-devkitm-1_v1.3_schematics.pdf) | SOT-363, hai con trong một vỏ | 100mA | Gọn, Espressif dùng trên board ESP32-H2 |
| [UMH3N](https://static.chipdip.ru/lib/223/DOC012223452.pdf) | SOT-363, hai con trong một vỏ | 100mA | Có sẵn trở 4.7kΩ ở chân B, **bỏ hai điện trở 10kΩ** |
| 2N3904, S8050 | TO-92 chân cắm | 200mA, 500mA | Mạch 1 lớp hoặc cắm testboard |

**Chọn nhanh:** hàn tay thì dùng SS8050 hoặc MMBT3904. Board nhỏ, đặt xưởng hàn thì dùng UMH3N.

#### Loại không nên dùng

| Loại | Lý do |
| --- | --- |
| PNP (SS8550, MMBT3906) | Dẫn ngược chiều logic, mạch không chạy |
| MOSFET 2N7002 | Điện áp mở có thể tới 2.5V, quá sát mức 3.3V. Diode bên trong còn có thể đẩy dòng ngược từ DTR/RTS khi nhấn nút |
| Transistor công suất (TIP41, D882) | To và thừa công suất, không có lợi gì |

#### Vì sao chân B dùng 10kΩ

Dòng vào chân B khoảng 0.26mA:

```latex
I_B = \frac{3.3V - 0.7V}{10k\Omega} \approx 0.26mA
```

Mức này đủ để kéo EN xuống thấp gần như ngay lập tức, kể cả khi có tụ 1µF, mà không làm nặng chân DTR và RTS. Dùng từ 4.7kΩ đến 10kΩ đều được.

#### Lưu ý khi vẽ

- Với vỏ SOT-23, SS8050 và MMBT3904 thường có chân 1 là B, chân 2 là E, chân 3 là C. Vỏ TO-92 xếp chân khác, và BC547 lại ngược với 2N3904, nên luôn xem datasheet.
- Giữ DTR và RTS ở mức 3.3V. Chân B-E của SS8050 chỉ chịu điện áp ngược khoảng 5V, nên mức 5V là sát giới hạn.

#### Nạp bằng tay khi mạch tự nạp không chạy

1. Giữ nút **Boot**, để IO0 ở mức thấp.
2. Nhấn rồi thả nút **Reset**.
3. Thả nút Boot, bấm nạp trên máy tính.
4. Nạp xong, nhấn Reset để chạy chương trình.

Lúc này IO2 phải để hở hoặc ở mức thấp, và IO12 không được kéo lên cao.

#### Chọn kiểu mạch nạp nào

| Kiểu | Cần gì trên board | Hợp với |
| --- | --- | --- |
| Có chip USB-UART | CH340C, hai transistor, cổng USB | Board học tập, cắm cáp là nạp |
| Chỉ để đầu nối | Hàng chân 6 chấu: 3V3, GND, TX, RX, EN, IO0 | Board nhỏ, sản phẩm; dùng mạch nạp rời |
| USB có sẵn trên chip | Cổng USB nối thẳng vào chip | ESP32-S3, C3, C6 |

Với kiểu đầu nối, chọn mạch USB-UART rời có mức tín hiệu **3.3V**. Chỉ cấp nguồn từ một phía để hai nguồn không đấu với nhau.

#### So sánh các chip USB-UART

Mọi chip dưới đây làm cùng một việc. Khác nhau chủ yếu ở vỏ, cách cấp nguồn, và có đủ hai chân DTR, RTS cho mạch tự nạp hay không.

| Chip | Vỏ | Tốc độ tối đa | DTR và RTS | Điểm cần nhớ |
| --- | --- | --- | --- | --- |
| **CH340C** | SOP-16, hàn tay dễ | 2 Mbps | Đủ | Không cần thạch anh, hợp nhất cho người mới |
| CH340G | SOP-16, hàn tay dễ | 2 Mbps | Đủ | Cần thạch anh 12MHz và hai tụ 22pF |
| CH340K | ESSOP-10 | 2 Mbps | Đủ | Nhỏ gọn, không cần thạch anh |
| CH340N | SOP-8 | 2 Mbps | **Chỉ có RTS** | Không làm được mạch tự nạp hai transistor |
| **CP2102N** | QFN20, 24, 28 | 3 Mbps | Đủ (QFN24, 28) | Bản mới thay CP2102, cần cầu chia áp ở VBUS |
| CP2102 | QFN28 | 921600 bps | Đủ | Chip cũ, hãng khuyên dùng CP2102N cho thiết kế mới |
| CP2104 | QFN24 | 2 Mbps | Đủ | Có chân VIO chọn mức tín hiệu |
| CH9102F | QFN24 | 4 Mbps | Đủ | Sơ đồ chân gần giống CP2104, có chân VIO |
| FT232RL | SSOP-28 | 3 Mbps | Đủ | Giá thường cao hơn, cẩn thận hàng giả |

**Chọn nhanh:** hàn tay thì dùng CH340C. Board nhỏ, đặt xưởng hàn thì dùng CP2102N hoặc CH9102F.

#### Bảng số chân để vẽ schematic

| Tín hiệu | CH340C, CH340G | CP2102, CP2102N (QFN28) | CP2104, CH9102F (QFN24) | FT232RL |
| --- | --- | --- | --- | --- |
| TXD (tới RXD0) | 2 | 26 | 21 | 1 |
| RXD (tới TXD0) | 3 | 25 | 20 | 5 |
| DTR | 13 | 28 | 23 | 2 |
| RTS | 14 | 24 | 19 | 3 |
| D+ | 5 | 4 | 3 | 15 |
| D- | 6 | 5 | 4 | 16 |
| GND | 1 | 3 và pad bụng | 2 và pad bụng | 7, 18, 21, 25 |
| Nguồn vào | 16 | 7 | 7 | 20 |
| 3.3V nội | 4 (V3) | 6 (VDD) | 6 | 17 (3V3OUT) |
| Nguồn cho tín hiệu | không có | không có | 5 (VIO) | 4 (VCCIO) |
| Dò USB | không có | 8 (VBUS) | 8 (VBUS) | không có |

Theo datasheet [CH340](https://wiki.kamamilabs.com/images/2/29/CH340DS1.PDF), [CP2102N](https://www.silabs.com/documents/public/data-sheets/cp2102n-datasheet.pdf), [CP2102](https://www.silabs.com/documents/public/data-sheets/CP2102-9.pdf), [CP2104](https://www.silabs.com/documents/public/data-sheets/cp2104.pdf). Cùng một tên chip nhưng khác vỏ thì số chân khác, nên luôn xem đúng mã đặt hàng.

#### Cấp nguồn cho từng loại

| Chip | Chân nguồn vào | Để tín hiệu ra 3.3V |
| --- | --- | --- |
| CH340C, G, K | 3.3V vào VCC | Nối V3 chung với VCC, tụ 100nF |
| CP2102, CP2102N | 5V vào VREGIN (REGIN) | Tín hiệu theo VDD, sẵn 3.3V |
| CP2104 | 5V vào REGIN | Nối VIO với VDD |
| CH9102F | 5V vào VDD5 | Nối VIO với 3.3V của board, V3 có tụ 100nF |
| FT232RL | 5V vào VCC | Nối VCCIO với 3V3OUT, thêm tụ 100nF |

![Diagram: CP2102N lấy 5V từ USB, chân VBUS phải qua cầu chia áp (nối CP2102N với USB-C và module · số là số chân QFN28)](images/chart-bfc8c2110eb5127a.png)

*The text below describes the image above and may be incomplete or inexact.*

+ USB-C
+ 5V · D+ · D-
+ CP2102N (QFN28)
+ 7 VREGIN
  + 8 VBUS
  + 4 D+
  + 5 D-
  + 9 RSTb
  + 3 GND
  + TXD 26
  + RXD 25
  + DTR 28
  + RTS 24
  + VDD 6
+ 22.1kΩ
+ 47.5kΩ
+ GND
+ VDD
+ GND
+ RXD0 của module
+ TXD0 của module, qua 499Ω
+ mạch tự nạp, DTR
+ mạch tự nạp, RTS
+ 3.3V, chỉ nuôi chip này
+ 5V — 7 VREGIN; 7 VREGIN
+ 7 VREGIN — VDD: 1kΩ
+ 7 VREGIN — GND; RXD0 của module; TXD0 của module, qua 499Ω; mạch tự nạp, DTR; mạch tự nạp, RTS; 3.3V, chỉ nuôi chip này

Với CP2102N, thêm tụ 4.7µF và 100nF ở mỗi chân VREGIN và VDD.

⚠️ **Không lấy 3.3V từ chip USB-UART để nuôi ESP32.** Dòng CP210x chỉ ra tối đa 100mA, còn ESP32 cần nguồn từ 500mA. Luôn dùng LDO riêng.

⚠️ **Thay CP2102 bằng CP2102N:** chân trùng nhau, nhưng chân VBUS của CP2102N phải qua cầu chia 22.1kΩ và 47.5kΩ, không nối thẳng 5V như bản cũ.

#### Hai lưu ý khi đổi chip

- Mạch tự nạp hai transistor giữ nguyên cho mọi chip có đủ DTR và RTS.
- Mỗi hãng có driver riêng: CH340 và CH9102 của WCH, CP210x của Silicon Labs, FT232 của FTDI.

#### Cách vẽ trong Altium

1. Đặt CH340C, Q1, Q2 và module lên cùng một sheet, khoanh khung ghi `USB-UART`.
2. Dùng Net Label theo phía của ESP32: `ESP_RXD0`, `ESP_TXD0`, `ESP_EN`, `ESP_IO0`, `USB_DTR`, `USB_RTS`. Tên kiểu này giúp tránh nối nhầm TX với TX.
3. Đặt tên `USB_P` và `USB_N` cho D+ và D-, gắn directive Differential Pair.
4. Thêm điểm đo cho `ESP_TXD0`, `ESP_RXD0`, `ESP_EN` và `ESP_IO0`.
5. Chạy Validate, rồi lấy bút dò lại từng dòng của bảng nối dây.

#### Khi nạp không được

| Báo lỗi hoặc hiện tượng | Kiểm tra |
| --- | --- |
| Máy tính không thấy cổng COM | Driver CH340, cáp chỉ có dây sạc, D+/D- bị đảo |
| Có cổng COM, không kết nối được chip | TX/RX nối nhầm, thiếu tụ ở EN, thử nạp bằng tay |
| Vào được chế độ nạp nhưng hỏng giữa chừng | Nguồn 3.3V yếu, giảm tốc độ nạp xuống 115200 |
| Nạp xong không chạy | IO0 vẫn bị giữ thấp, IO12 bị kéo cao |

Mở Serial Monitor ở tốc độ 115200 rồi nhấn Reset. Thấy `SPI_FAST_FLASH_BOOT` là chip khởi động bình thường, thấy `DOWNLOAD_BOOT` là chip đang ở chế độ nạp.

### Bước 3: Chọn chân cho ngoại vi

Bảng này cho ESP32 đời đầu (ESP-32S, WROOM-32), theo [checklist của Espressif](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html) và datasheet. Dòng S3, C3, C6 có bảng chân khác.

| Chân | Dùng được cho | Lưu ý |
| --- | --- | --- |
| IO4, 13, 14, 16-19, 21-23, 25-27, 32, 33 | Mọi việc | Nên dùng trước; bản có PSRAM thì tránh IO16, 17 |
| IO21, IO22 | I2C (SDA, SCL) | Thêm trở kéo lên 4.7kΩ |
| IO18, 19, 23, 5 | SPI (SCK, MISO, MOSI, CS) | IO5 là chân strapping |
| IO32-39 | Đọc analog (ADC1) | Dùng được khi bật Wi-Fi |
| IO34, 35, 36, 39 | **Chỉ ngõ vào** | Không có trở kéo bên trong |
| IO0, 2, 5, 12, 15 | Hạn chế | Chân strapping, mức lúc khởi động ảnh hưởng boot |
| IO12 | Tránh dùng | Bị kéo lên cao lúc bật nguồn có thể làm chip không khởi động |
| IO6-11 | **Không dùng** | Đã nối với flash bên trong |
| IO1, IO3 | UART nạp chương trình | Để dành |

ADC2 (IO0, 2, 4, 12-15, 25-27) không đọc được khi bật Wi-Fi, nên cảm biến analog phải đặt ở nhóm ADC1.

### Bước 4: Xếp và đi dây

1. Đặt module ở mép trên, anten nhô ra ngoài.
2. Đặt tụ 10µF và 100nF sát chân 3V3, nguồn đi qua tụ rồi mới vào module.
3. Đặt LDO cùng phía với chân 3V3. Dây 3.3V rộng từ 0.6mm, hoặc dùng Polygon.
4. Đặt USB ở mép xa anten. D+ và D- đi thành cặp, ngắn.
5. Đặt tải, relay, động cơ và nguồn buck xa anten nhất có thể.
6. Phủ GND cả hai mặt, rải via dưới thân module, chừa trống vùng anten ở mọi lớp.
7. Để trống ít nhất 2-3mm quanh hàng chân module để đưa mỏ hàn vào.

### Bước 5: Chọn anten in hay anten rời

Loại trong ví dụ có cả anten in lẫn đầu cắm IPEX. Thường **chỉ một trong hai được nối**, chọn bằng vị trí của một điện trở 0Ω cạnh đầu cắm. Vị trí nào ứng với anten nào thì xem tài liệu của nơi bán, vì các hãng làm khác nhau.

- Board trong hộp nhựa: dùng anten in.
- Board trong hộp kim loại hoặc cần đi xa: dùng IPEX và anten rời.
- Không cấp điện phát sóng khi đã chọn IPEX mà chưa cắm anten.

### Bước 6: Hàn và thử

1. Hàn khối nguồn trước, đo đúng 3.3V rồi mới hàn module.
2. Hàn hai chân chéo góc để cố định, kiểm tra thẳng hàng, rồi hàn các chân còn lại.
3. Nối USB, chạy `esptool chip_id`. Đọc được ID là nguồn, reset, boot và UART đều đúng.
4. Nạp chương trình nháy LED, sau đó quét Wi-Fi và so độ mạnh sóng (RSSI) với một board DevKit đặt cùng chỗ.

### Áp dụng cho module khác

Quy trình giữ nguyên, chỉ đổi phần nguồn, cổng nạp và anten.

| Loại module | Ví dụ | Điểm khác cần chú ý |
| --- | --- | --- |
| Wi-Fi/BLE đời mới | ESP32-S3-WROOM-1, ESP32-C3-WROOM-02 | Nạp thẳng qua USB, bỏ được chip USB-UART |
| BLE tiết kiệm pin | Module dùng nRF52840 | Nạp qua SWD, chạy được bằng pin nhỏ |
| LoRa | Ra-02 (SX1278) | Chỉ là khối sóng, cần vi điều khiển riêng nối qua SPI và anten rời |
| 4G | SIM7600, A7670 | Dòng đỉnh khoảng 2A, tụ lớn sát chân nguồn, thêm khe SIM và chống tĩnh điện |
| GPS | NEO-M8N | Anten hướng lên trời, đặt xa nguồn buck và module phát sóng |

Trước khi vẽ với bất kỳ module nào, trả lời đủ 7 câu này từ datasheet:

- [ ] Điện áp nguồn và dòng đỉnh là bao nhiêu?
- [ ] Mức điện áp của chân tín hiệu là 3.3V hay 1.8V?
- [ ] Chân reset và enable cần mạch gì?
- [ ] Chân nào quyết định chế độ khởi động?
- [ ] Nạp chương trình qua cổng nào?
- [ ] Chân nào đã bị dùng bên trong module?
- [ ] Anten nằm ở đâu và cần vùng trống bao nhiêu?

## 13. Chọn LDO và đánh giá năng lượng lúc nghỉ

Với mạch cắm điện, chọn LDO theo dòng tải và độ nóng. Với mạch chạy pin, thông số quyết định là **dòng nghỉ (Iq)**: dòng mà chính LDO tiêu thụ suốt ngày đêm, kể cả khi vi điều khiển đang ngủ.

### Bốn thông số cần xem

| Thông số | Ý nghĩa | Cách dùng |
| --- | --- | --- |
| Dòng ra tối đa | LDO cấp được bao nhiêu | ESP32 dùng Wi-Fi cần từ 500mA |
| Điện áp vào tối đa | Vượt mức này là hỏng | Nguồn 12V không dùng được loại 6V |
| Sụt áp (dropout) | Vào phải cao hơn ra ít nhất bao nhiêu | Pin Li-ion cần loại sụt áp thấp |
| Dòng nghỉ (Iq) | LDO tự tiêu thụ khi không tải | Càng nhỏ càng tốt với mạch chạy pin |

### Bảng phân loại

Xếp từ dòng nghỉ lớn đến nhỏ. Cột cuối là dung lượng pin mất đi mỗi tháng (720 giờ) chỉ vì LDO. Số liệu là giá trị điển hình, xem datasheet của đúng hãng bạn mua.

| Mã | Dòng ra | Vào tối đa | Sụt áp | Dòng nghỉ | Tốn mỗi tháng |
| --- | --- | --- | --- | --- | --- |
| [LM7805](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/6283/L7805.pdf) (ra 5V) | 1.5A | 35V | 2V | 5mA | 3600mAh |
| [AMS1117](https://hirokun.jp/AMS1117.pdf) | 1A | 15V | 1.1-1.3V | 5mA | 3600mAh |
| [AP2112K](https://cdn.sparkfun.com/assets/2/e/d/f/2/AP2112_datasheet.pdf) | 600mA | 6V | 0.25V | 55µA | 40mAh |
| [ME6211](https://static.chipdip.ru/lib/672/DOC012672353.pdf) | 500mA | 6V | 0.1V ở 100mA | khoảng 40µA | 29mAh |
| [HT7833](https://pdf.elecfans.com/HOLTEK/HT7833.html) | 500mA | 8V | 0.5V | 4µA | 2.9mAh |
| [HT7333-A](https://pdf.elecfans.com/HOLTEK/HT7333.html) | 250mA | 12V | 0.09V ở 40mA | 3.5µA | 2.5mAh |
| [RT9080](https://www.richtek.com/assets/product_file/RT9080/DS9080-09.pdf) | 600mA | 5.5V | 0.31V | 2µA | 1.4mAh |
| [MCP1700](https://microchip.com/wwwproducts/en/MCP1700) | 250mA | 6V | 0.18V | 1.6µA | 1.2mAh |
| [TPS7A02](https://www.ti.com/product/TPS7A02) | 200mA | 6V | 0.27V | 0.025µA | 0.02mAh |

Một viên pin 2000mAh nuôi riêng AMS1117 thì chưa đầy 17 ngày là hết, dù mạch không làm gì.

### Chọn loại nào

| Tình huống | Nên dùng | Lý do |
| --- | --- | --- |
| Mạch cắm USB hoặc adapter 5V | AMS1117-3.3 | Rẻ, dễ mua, dòng nghỉ không quan trọng |
| Nguồn 12V hoặc 24V, tải lớn | Nguồn buck, sau đó LDO nếu cần sạch | LDO tỏa nhiệt quá nhiều ở mức chênh này |
| ESP32 chạy pin Li-ion, ngủ nhiều | RT9080 hoặc HT7833 | Đủ dòng cho Wi-Fi, chỉ nghỉ vài µA |
| ESP32 chạy pin, có sạc thường xuyên | AP2112K hoặc ME6211 | Dễ mua, dòng nghỉ chấp nhận được |
| STM32 hoặc cảm biến, không có Wi-Fi | MCP1700, HT7333-A | Nghỉ rất ít; 250mA không đủ cho ESP32 |
| Pin cúc áo, chạy nhiều năm | TPS7A02 hoặc buck TPS62840 | Dòng nghỉ tính bằng nA |

[TPS62840](https://www.ti.com/product/tps62840) là nguồn buck 750mA, nghỉ 60nA, vào 1.8-6.5V. Loại này vừa đủ dòng cho ESP32, vừa nghỉ rất ít, nhưng cần cuộn cảm và khó layout hơn.

⚠️ **Không dùng AMS1117 với một viên pin Li-ion.** Nó cần vào ít nhất khoảng 4.4-4.6V để ra đủ 3.3V, trong khi pin đầy chỉ 4.2V.

### Hai công thức cần nhớ

Hiệu suất của LDO gần bằng tỉ số điện áp ra trên điện áp vào:

```latex
\eta \approx \frac{V_{out}}{V_{in}}
```

Từ 5V xuống 3.3V được khoảng 66%, từ 12V xuống 3.3V chỉ còn khoảng 28%, phần còn lại thành nhiệt.

Dòng trung bình của mạch vừa ngủ vừa thức:

```latex
I_{tb} = \frac{I_{thuc} \cdot t_{thuc} + I_{ngu} \cdot t_{ngu}}{t_{thuc} + t_{ngu}}
```

Thời gian dùng pin (giờ) bằng dung lượng dùng được chia cho dòng trung bình. Nên lấy khoảng 80% dung lượng ghi trên pin.

### ESP32 lúc nghỉ tốn bao nhiêu

| Chip | Light sleep | Deep sleep |
| --- | --- | --- |
| ESP32 | 0.8mA | 10µA |
| ESP32-S3 | 240µA | 7µA |
| ESP32-C3 | 130µA | 5µA |

Số liệu của [Espressif](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/advanced-development/performance/lowpower/lowpower-fundamental.html) và [bảng datasheet ESP32](https://www.arrow.com/en/research-and-events/articles/esp32-power-consumption-can-be-reduced-with-sleep-modes), tính riêng con chip. Khi ngủ, cả mạch tốn bằng chip cộng LDO cộng mọi linh kiện khác.

### Ví dụ: cảm biến Wi-Fi chạy pin 2000mAh

Giả sử dùng ESP32, mỗi lần thức 5 giây ở mức trung bình 120mA để gửi dữ liệu, còn lại deep sleep. Pin dùng được 1600mAh.

| LDO | Dòng khi ngủ | Gửi mỗi 10 phút | Gửi mỗi 1 giờ |
| --- | --- | --- | --- |
| AMS1117 (chỉ để so sánh) | 5.01mA | 11 ngày | 13 ngày |
| AP2112K | 65µA | 63 ngày | 288 ngày |
| RT9080 | 12µA | 66 ngày | 373 ngày |

- Đổi AMS1117 sang loại dòng nghỉ thấp giúp pin lâu hơn khoảng 6 lần ở chu kỳ 10 phút, và hơn 20 lần ở chu kỳ 1 giờ.
- Khi đã dùng LDO tốt, phần tốn nhất là **lúc thức**. Lúc đó nên giảm số lần gửi và rút ngắn thời gian kết nối Wi-Fi.
- Mạch thức càng ít thì dòng nghỉ của LDO càng quan trọng.

### Những chỗ khác âm thầm tốn pin

| Nguồn hao | Tốn khoảng | Cách giảm |
| --- | --- | --- |
| LED báo nguồn, trở 1kΩ | 1.3mA, tức 940mAh mỗi tháng | Bỏ LED, hoặc cho vi điều khiển bật khi cần |
| Cầu chia đo pin 100kΩ + 100kΩ | 21µA ở 4.2V | Tăng trở, hoặc ngắt bằng MOSFET |
| Chip USB-UART | Tùy loại | Cấp nguồn từ USB, rút cáp là tắt |
| Cảm biến, module GPS, màn hình | Vài µA đến vài chục mA | Cấp qua MOSFET kênh P hoặc LDO có chân EN |
| Trở kéo lên khi dây đang ở mức thấp | 0.33mA với 10kΩ | Đặt chân đúng mức trước khi ngủ |

### Phiếu tính năng lượng cho mỗi board

Điền bảng này trước khi chọn pin:

| Khối | Dòng khi thức | Dòng khi ngủ | Ghi chú |
| --- | --- | --- | --- |
| Vi điều khiển |  |  |  |
| LDO (Iq) |  |  |  |
| Cảm biến |  |  |  |
| LED, cầu chia áp |  |  |  |
| **Tổng** |  |  |  |

### Khi vẽ schematic và đo thử

- Chọn LDO có chân **EN** nếu muốn tắt hẳn một khối. AP2112K khi tắt chỉ còn khoảng 0.01µA.
- Chân EN không dùng thì nối lên VIN, không để hở, trừ khi datasheet cho phép.
- Đặt tụ vào và ra đúng loại, đúng giá trị datasheet yêu cầu, sát chân LDO.
- Mỗi mã có sơ đồ chân khác nhau dù cùng vỏ. Với AMS1117 vỏ SOT-223, miếng tản nhiệt nối với **ngõ ra**, không phải GND.
- Chừa một jumper nối tiếp đường pin để đo dòng ngủ bằng đồng hồ ở thang µA. Board DevKit thường ngủ vẫn tốn vài mA vì LED và LDO, nên phải đo trên board của mình.
