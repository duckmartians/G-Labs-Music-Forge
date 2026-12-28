<h1 align="center">G-Labs Music Forge: Tách nhạc không lời, stems, MIDI, sheet nhạc</h1>

<p align="center"><b>Biến một bài hát thành nhạc không lời, stems, MIDI giai điệu, hợp âm và sheet nhạc - xử lý hoàn toàn trên máy bạn.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-setup.exe"><img alt="G-Labs Music Forge: Tải về Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-arm64.dmg"><img alt="G-Labs Music Forge: Tải về Mac Apple Silicon" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-intel.dmg"><img alt="G-Labs Music Forge: Tải về Mac Intel" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/music-forge/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/music-forge/"><img alt="G-Labs Music Forge - Tách nhạc không lời, stems, MIDI, sheet nhạc" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Ứng dụng miễn phí biến một bài hát thành nhạc không lời, stems, MIDI giai điệu, hợp âm/tông/tempo và sheet nhạc phát được. Phân tích offline trên máy, không cần tài khoản.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/music-forge](https://duckspace.net/music-forge/)**

---

## Bắt đầu

### Tải về

Tải bản mới nhất từ **[Releases](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest)**, rồi chọn tệp theo đúng máy:

| Máy của bạn | Tải tệp | Ghi chú |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [`G-Labs-Music-Forge-setup.exe`](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-setup.exe) | Bộ cài. Engine chạy bằng CPU, không cần card đồ hoạ |
| 🍎 **Mac chip Apple (M1/M2/M3/M4)** | [`G-Labs-Music-Forge-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-arm64.dmg) | Tách stem được tăng tốc GPU |
| 🍎 **Mac chip Intel** | [`G-Labs-Music-Forge-mac-intel.dmg`](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-intel.dmg) | Mac đời cũ (trước 2020), tách stem bằng CPU |

> Không rõ máy Mac dùng chip gì? Mở menu Apple → **About This Mac**: có dòng **Chip** ghi "Apple M…" thì tải bản **arm64**, có dòng **Processor** ghi "Intel…" thì tải bản **intel**. Bản arm64 sẽ không mở được trên máy Intel.

### Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`G-Labs-Music-Forge-setup.exe`** vừa tải.
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Làm theo trình cài đặt. Bạn có thể đổi thư mục cài nếu muốn.
4. Mở ứng dụng từ **Start Menu** hoặc lối tắt trên **Desktop**.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo biểu tượng G-Labs Music Forge thả vào thư mục Applications**.
2. Vào **Applications**, **bấm chuột phải** (hoặc giữ Control rồi bấm) lên **G-Labs Music Forge** → chọn **Open** → bấm **Open** lần nữa ở hộp xác nhận. *(Ứng dụng chưa được Apple ký nên phải mở kiểu này ở **lần đầu**; những lần sau mở bình thường như mọi ứng dụng.)*
3. Nếu macOS báo **"bị hỏng / không thể mở"** hoặc không thấy nút Open, mở **Terminal** và dán lệnh sau rồi Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Music Forge.app"
   ```
   Sau đó mở lại ứng dụng.

</details>

### Các bước đầu tiên

1. **Thả bài hát vào** - Kéo thả hoặc bấm để chọn một hay nhiều tệp: MP3, WAV, M4A, FLAC… hoặc MIDI.
2. **Chọn thứ cần trích** - Bật những mục cần: nhạc không lời &amp; vocal, giai điệu → MIDI, hợp âm/tông/tempo, sheet nhạc; chọn nguồn chép sheet và độ chi tiết rồi bấm Bắt đầu xử lý.
3. **Mở kết quả** - Nghe từng stem, xem hợp âm chạy theo nhạc, phát sheet, hoặc mở thư mục kết quả để kéo tệp vào DAW.

---

## Tính năng

Dành cho quy trình làm nhạc AI: giữ phần nhạc bạn ưng, bỏ phần lời chưa ưng và lấy "ADN âm nhạc" của bài để viết tiếp.

### Tách stem &amp; nhạc không lời

Tách vocal, trống, bass và nhạc cụ khác bằng Demucs. Bản nhạc không lời được tạo bằng cách trừ vocal khỏi bản gốc nên phần nhạc giữ nguyên chất lượng; bật "Giữ đủ các stem" nếu cần thêm cả trống, bass và nhạc cụ khác.

<img alt="G-Labs Music Forge: Tách stem &amp; nhạc không lời" src="docs/screenshots/vi/listen.webp" width="760">

### Giai điệu → MIDI

Chép giai điệu hát thành một bè lead (`melody.mid`) bằng basic-pitch. Bộ lọc theo năng lượng giọng hát chặn phần tiếng nhạc còn sót sau khi tách, tránh sinh nốt "ma" ở đoạn không ai hát.

<img alt="G-Labs Music Forge: Giai điệu → MIDI" src="docs/screenshots/vi/midi.webp" width="760">

### Nguồn chép sheet &amp; độ chi tiết

Chọn nguồn chép: Tự động, Vocal, Nhạc hoặc Cả bài; độ chi tiết nốt Gọn / Chuẩn / Chi tiết giúp cân giữa luyến láy và độ dễ đọc.

<img alt="G-Labs Music Forge: Nguồn chép sheet &amp; độ chi tiết" src="docs/screenshots/vi/main.webp" width="760">

### Hợp âm, tông &amp; tempo

Vòng hợp âm theo từng nhịp, kèm tông và tempo. Phát cùng nhạc không lời: hợp âm đang vang sẽ sáng lên, bấm hợp âm bất kỳ để nhảy đến đúng đoạn đó.

<img alt="G-Labs Music Forge: Hợp âm, tông &amp; tempo" src="docs/screenshots/vi/chords.webp" width="760">

### Sheet nhạc tự chơi

MusicXML hiển thị ngay trong ứng dụng. Bấm phát là piano chơi đúng từng nốt trên sheet, nốt đang phát sáng lên và trang tự cuộn theo; chỉnh tốc độ 0,5-1,5× mà vẫn giữ nguyên cao độ, có zoom.

<img alt="G-Labs Music Forge: Sheet nhạc tự chơi" src="docs/screenshots/vi/sheet.webp" width="760">

### Hàng chờ nhiều bài

Thêm nhiều tệp một lượt rồi Bắt đầu xử lý / Tạm dừng (bài đang chạy làm nốt) / Dừng hẳn. Có thể tick thêm mục cần trích rồi chạy lại bài đã xong, hoặc kéo khung chọn nhiều hàng để chạy lại cả loạt.

<img alt="G-Labs Music Forge: Hàng chờ nhiều bài" src="docs/screenshots/vi/queue.webp" width="760">

### Kết quả sẵn cho DAW

Mỗi bài một thư mục: MP3 nhạc không lời và stems, `melody.mid`, `sheet.mid` đã quantize, `sheet.musicxml`, `chords.json` và bản piano nghe thử. Mặc định lưu ở `Documents/G-Labs Music Forge`.

<img alt="G-Labs Music Forge: Kết quả sẵn cho DAW" src="docs/screenshots/vi/files.webp" width="760">

### Nhập MIDI có sẵn

Thả tệp `.mid` vào để ứng dụng dựng sheet nhạc và bản piano nghe thử từ chính MIDI đó, không cần tách stem.

<img alt="G-Labs Music Forge: Nhập MIDI có sẵn" src="docs/screenshots/vi/own-midi.webp" width="760">

---

## Miễn phí

Không gói, không mã bản quyền, không đăng nhập. Mô hình tách stem và chép giai điệu cùng FFmpeg đã đóng gói sẵn trong bộ cài, nên phân tích chạy được ngay cả khi không có mạng.

- Không giới hạn số bài
- Phân tích offline trên máy
- Không cần cài Python hay FFmpeg
- Tự kiểm tra và cài bản mới từ GitHub ngay trong ứng dụng

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Hệ điều hành** | Windows 64-bit (x64) · macOS Apple Silicon · macOS Intel |
| **Đã kèm sẵn** | Mô hình AI (Demucs, basic-pitch) và FFmpeg - không cần cài thêm gì |
| **Tăng tốc** | Mac Apple Silicon tách stem bằng GPU (MPS); Windows và Mac Intel chạy bằng CPU |
| **Mạng** | Không cần cho việc phân tích; chỉ dùng để kiểm tra bản cập nhật |
| **Ngôn ngữ** | English, Tiếng Việt, 简体中文, Español, Русский, العربية |
| **Phiên bản** | [Xem bản mới nhất trên GitHub](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest) · ứng dụng tự cập nhật |
| **Lưu ý khi cài** | Bản macOS chưa ký: lần đầu chuột phải vào ứng dụng → *Open*, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/G-Labs Music Forge.app"`. |

---

## Nơi lưu dữ liệu

| Gì | macOS | Windows |
|---|---|---|
| Kết quả (mỗi bài một thư mục `<tên bài>_<thời điểm>`) | `~/Documents/G-Labs Music Forge` | `%USERPROFILE%\Documents\G-Labs Music Forge` |
| Cài đặt (`settings.json`) | `~/Library/Application Support/G-Labs Music Forge` | `%APPDATA%\G-Labs Music Forge` |

Đổi thư mục kết quả ở **Cài đặt → Thư mục kết quả**.

---

## Khắc phục sự cố

**"Không tìm thấy engine phân tích - hãy cài lại ứng dụng"** - engine đi kèm bị thiếu hoặc hỏng. Tải bản mới nhất từ [Releases](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest) và cài lại.

**Sheet quá nhiều nốt / rối** - chọn độ chi tiết **Gọn**, hoặc thử nguồn chép khác (ví dụ **Vocal**), rồi bấm ↻ để chạy lại bài.

**Tách stem chậm trên Windows** - trên Windows engine chạy bằng CPU; chỉ Mac Apple Silicon được tăng tốc GPU.

**Windows hiện bảng "Windows protected your PC"** - bộ cài đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo ứng dụng bị hỏng / không mở được** - ứng dụng chưa được Apple ký. Chuột phải → **Open** ở lần đầu, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/G-Labs Music Forge.app"`.

**Bản cập nhật không cài được** - tải bản mới nhất thủ công từ [Releases](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest).

> Bạn chịu trách nhiệm về quyền sử dụng bài hát mình xử lý và cách dùng kết quả.

---

## Câu hỏi thường gặp

**Có mất phí không?**<br>
Không. Music Forge miễn phí, không có gói trả phí, không cần tài khoản hay mã bản quyền.

**Có cần Internet không?**<br>
Không cho việc phân tích - mô hình AI và FFmpeg đã nằm trong bộ cài. Ứng dụng chỉ dùng mạng để kiểm tra bản mới trên GitHub.

**Bài hát của tôi có bị tải lên đâu không?**<br>
Không. Mọi bước giải mã, tách stem, chép giai điệu, nhận hợp âm đều chạy trên máy bạn; kết quả lưu ở `Documents/G-Labs Music Forge` (đổi được trong Cài đặt). Xem thêm [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**Sheet nhạc có chính xác 100% không?**<br>
Không. Bản chép được làm ở mức phác thảo - hãy xem như bản nháp để chỉnh tiếp. Đoạn rap thường chép ra rất dày nốt; khi đó nên chọn độ chi tiết "Gọn".

**Xuất ra những định dạng nào?**<br>
MP3 (nhạc không lời, vocal, stems), MIDI (`melody.mid`, `sheet.mid`), MusicXML (`sheet.musicxml`) và `chords.json`.

**Mac Intel dùng được không?**<br>
Được, từ bản 1.0.5. Chọn đúng tệp **intel** khi tải; tách stem chậm hơn máy Apple Silicon vì chạy bằng CPU.

**Máy Windows có cần card đồ hoạ không?**<br>
Không. Trên Windows engine chạy bằng CPU; chỉ Mac Apple Silicon được tăng tốc GPU.

**Tôi có được dùng nhạc đã tách cho video của mình?**<br>
Music Forge chỉ xử lý tệp bạn đưa vào. Quyền sử dụng bài hát gốc và các phần tách ra vẫn thuộc chủ sở hữu bản quyền - hãy chỉ dùng nhạc bạn có quyền.

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng

---

## Công cụ khác

- [G-Labs Voice Studio](https://duckspace.net/voice-studio/)
- [G-Labs Video Downloader](https://duckspace.net/video-downloader/)
- [Suno Downloader](https://duckspace.net/suno-downloader/)
- [G-Labs Story Machine](https://duckspace.net/story-machine/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Bạn tự chịu trách nhiệm về bản quyền của bài hát đưa vào xử lý và cách dùng kết quả. Demucs (Meta) và basic-pitch (Spotify) là dự án mã nguồn mở của chủ sở hữu tương ứng; G-Labs Music Forge không liên kết hay được họ bảo trợ.</sub>
