# THE BROKEN — Chapter 2: The Hallway (bộ thoại lồng tiếng AI)

Bộ tài nguyên thoại cho Chapter 2 của game horror first-person **THE BROKEN**. Toàn bộ câu thoại được sinh bằng AI TTS (giọng mẫu z-ai), sau đó xử lý hậu kỳ bằng ffmpeg theo đúng **Bảng 8** trong tài liệu kịch bản lồng tiếng của dự án.

## Cấu trúc repo

| Đường dẫn | Mô tả |
| --- | --- |
| `voice1.mp3` | Thoại intro Chapter 1 ("Hey, Bod, wake up") |
| `chapter2/manifest.json` | Metadata đầy đủ của 21 câu thoại: vai, giọng, tốc độ TTS, câu chữ EN/VI, thời lượng, công thức FX |
| `chapter2/samples/` | 4 mẫu đại diện cho 4 nhóm giọng (nén 32–48 kbps để xem nhanh) |

Bộ đầy đủ 21 file MP3 320 kbps (khoảng 3.5 MB) đóng gói cùng game tại `game/public/audio/chapter2/`. Với công thức tái tạo ở cuối file này, có thể sinh lại toàn bộ bộ file với tham số giống hệt 100%.

## Cast giọng — chọn bằng đo F0 thực tế

Chất giọng được xác định bằng phân tích autocorrelation F0 trên các mẫu thử, không đoán theo tên:

| Vai | Giọng TTS | F0 median | Ghi chú diễn xuất |
| --- | --- | --- | --- |
| BOD (độc thoại nội tâm) | `xiaochen` | 124 Hz — nam duy nhất | Trầm, mệt mỏi, dần tỉnh ngộ; pitch −1 semitone |
| THE VOICE (May, em gái) | `tongtong` | 258 Hz — nữ, ấm áp | Ba câu = ba khoảng cách gần dần: qua tường, xuyên giấc mơ, đời thực |
| CAM-01 (ký ức vườn) | `chuichui` | 261 Hz — trẻ trung | Vui vẻ trong veo; pitch +1 semitone |
| CAM-02 (người bạn) | `douji` | 273 Hz | Gấp gáp; câu bị cắt đột ngột bằng tiếng tĩnh điện |
| CAM-03 (y tá) | `kazi` | 216 Hz — trầm nhất nhóm nữ | Đều đều, buồn; pitch −1.5 semitone |
| WHISPER (lớp nền) | `xiaochen` | pitch −3 semitone | Nhân đôi track, pan lệch 60% trái/phải |

## Danh sách 21 câu thoại

Chi tiết đầy đủ (câu EN, nghĩa VI, tốc độ, thời lượng, FX từng file) nằm trong [`chapter2/manifest.json`](chapter2/manifest.json). Tóm tắt theo vai:

- **BOD** (9 câu, voice2_bod_01 → 09): từ "The box is empty" đến "Okay. Wake up." — vòng lặp nhận thức của Bod trong hành lang.
- **THE VOICE** (3 câu, voice2_the_01 → 03): "Bod? Are you there?" → chỉ đường → "He is waking up. Nurse — he is waking up!" — twist của chương.
- **CAM** (3 câu, voice2_cam_01 → 03): ba mảnh ký ức found footage — vườn nắng, cây cầu ngập, phòng bệnh ngày thứ 41.
- **WHISPER** (3 câu × 2 take, voice2_whisper_01/01b → 03/03b): "Not yet / Behind you / Wake up" — lớp nền thì thầm phát ngẫu nhiên.

## Mẫu nghe nhanh (chapter2/samples)

| File | Nhóm | Bitrate |
| --- | --- | --- |
| `voice2_bod_02.mp3` | BOD | 48 kbps mono |
| `voice2_the_01.mp3` | THE VOICE | 48 kbps mono |
| `voice2_cam_01.mp3` | CAM | 32 kbps mono (chất lofi cố ý) |
| `voice2_whisper_03.mp3` | WHISPER | 48 kbps stereo |

## Công thức hậu kỳ theo vai (ffmpeg, đã áp dụng cho bản 320 kbps)

Chuỗi lọc áp sau khi trim im lặng cuối file (silenceremove qua areverse), trước khi pad 0.3 s hai đầu và peak-normalize:

```
BOD      asetrate=22653,aresample=48000,atempo=1.05946,   # pitch -1 st
         lowpass=f=8000,aecho=0.6:0.3:60:0.15,            # lowpass + reverb phòng nhỏ 15%
         acompressor=threshold=-18dB:ratio=2:attack=20:release=250   # target peak -3 dB (bod_01/07/09: -6 dB)

THE-01   highpass=f=300,lowpass=f=2000,                   # band-pass xuyên tường
         aecho=0.7:0.5:120|250:0.30|0.22                  # reverb lớn 30%, target peak -9 dB

THE-02   highpass=f=200,lowpass=f=4000,                   # band-pass xuyên giấc mơ
         aecho=0.65:0.4:90:0.20                           # reverb 20%, target peak -3 dB

THE-03   (không hiệu ứng — giọng đời thực)                # target peak -3 dB

CAM      asetrate=<theo vai>,aresample=48000,atempo=<bù>, # cam_01 +1 st (25427), cam_03 -1.5 st (21996)
         aresample=8000,aresample=48000,                  # hạ về 8 kHz rồi trả về = chất lofi
         [mix] amix với anoisesrc amplitude=0.0316        # nhiễu trắng -30 dB
         cam_02: nối thêm static burst 0.12 s (anoisesrc amplitude=0.1) cắt câu

WHISPER  lowpass=f=6000 trên track gốc, pan 0.9/0.3;
         track 2 asetrate=20182,atempo=1.1892 (pitch -3 st), pan 0.3/0.9;
         amix normalize=0, stereo, target peak -9 dB
```

Xuất cuối: MP3 320 kbps, 48 kHz, mono (WHISPER stereo).

## Tái tạo toàn bộ bộ file

1. Sinh raw WAV cho từng câu: `z-ai tts -i "<câu thoại>" -o out.wav -v <giọng> -s <tốc độ> -f wav` — tốc độ và câu chữ cho từng file nằm trong `manifest.json`.
2. Áp chuỗi lọc theo vai ở trên bằng ffmpeg.
3. Trim im lặng cuối, pad 0.3 s hai đầu, peak-normalize về đỉnh mục tiêu, xuất MP3 320 kbps mono 48 kHz.

Lưu ý rate limit: dịch vụ TTS trả 429 khi gọi liên tục — chèn sleep 12 s giữa các file và retry 30 s khi gặp lỗi.

## Dùng trong engine

AudioManager trong game đã có API voice2 nạp theo yêu cầu từ `/audio/chapter2/`:

```ts
audio.playVoice2('voice2_bod_01.mp3');        // volume mặc định 0.9
audio.playVoice2('voice2_the_01.mp3', 0.75);  // volume riêng cho câu đó
audio.stopVoice2();
audio.setVoice2Volume(0.6);
```

Bản demo tự động mute cả lớp voice2 khi người chơi bật/tắt âm thanh (toggleMute).

## Bản quyền

Toàn bộ repo phát hành theo LICENSE (MPL 2.0) của repo. File âm thanh sinh bằng AI TTS từ câu thoại tự viết của dự án THE BROKEN, không sao chép nội dung bên ngoài.
