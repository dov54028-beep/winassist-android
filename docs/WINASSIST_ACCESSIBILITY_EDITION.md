# WinAssist Accessibility Edition

## Mục tiêu

Xây dựng một lớp accessibility-first để Android TalkBack có thể điều hướng giao diện Windows bằng focus, vuốt, nhãn, Enter/click và trạng thái control. Nhánh này giữ engine Wine/Box64/XServer hiện có; không viết lại CPU emulator hoặc Windows compatibility layer.

## Kiến trúc mới

```text
Windows application
        |
        | 1. semantic source
        v
Wine accessibility bridge / X metadata adapter / optional OCR fallback
        |
        v
SemanticTreeStore
        |
        +-- stable node IDs
        +-- parent/child order
        +-- role, name, text, state, bounds
        +-- actions: focus, click, enter, set text, scroll
        |
        v
AndroidAccessibilityAdapter
        |
        v
Android AccessibilityNodeProvider / ExploreByTouchHelper-compatible host
        |
        v
TalkBack
        |
        v
ActionDispatcher -> XServer/Wine input and control events
```

## Quy tắc quan trọng

- Không biến một `GLSurfaceView` thành một node duy nhất rồi tuyên bố đã đọc được UI Windows.
- Không tạo nhãn giả cho node không có metadata. Node không có tên phải bị loại hoặc được đánh dấu rõ là vùng không có nhãn.
- ID node phải ổn định trong suốt vòng đời control; không dùng thứ tự snapshot làm ID.
- Thứ tự TalkBack phải dựa trên cây parent/child và thứ tự spatial ổn định.
- `ACTION_ACCESSIBILITY_FOCUS` và `ACTION_CLEAR_ACCESSIBILITY_FOCUS` do Android framework quản lý; adapter chỉ xử lý action khi framework gửi xuống.
- Double-tap vào control có action semantic phải gọi `ActionDispatcher`; không mặc định click tâm cửa sổ.
- Ứng dụng canvas/game không expose semantic tree phải được báo là giới hạn, không được tuyên bố đọc toàn bộ.

## Các lớp dự kiến

### Semantic model

- `AccessibilityRole`: WINDOW, BUTTON, CHECKBOX, EDIT_TEXT, MENU, LIST, LIST_ITEM, DIALOG, TEXT, IMAGE, UNKNOWN.
- `SemanticNode`: ID ổn định, parent ID, role, name, text, state flags, bounds và action mask.
- `SemanticTreeStore`: snapshot bất biến, lookup node, diff subtree và focused node.

### Nguồn dữ liệu

1. `WineAccessibilitySource`: mục tiêu chính, lấy MSAA/UI Automation/IAccessible khi Wine expose được.
2. `XWindowMetadataSource`: fallback cho WM_NAME, WM_CLASS, hierarchy và geometry.
3. `OcrSurfaceSource`: tùy chọn về sau cho pixel-only UI; không coi OCR là control tree đáng tin tuyệt đối.

### Android adapter

- Host Android phải dùng virtual descendants theo API chuẩn, ưu tiên `ExploreByTouchHelper`/AndroidX nếu dependency phù hợp.
- Không để `TouchpadView`, input overlay hoặc canvas host chiếm accessibility focus khi TalkBack bật.
- Phải phát subtree content-change event khi cửa sổ/control thay đổi.
- Node phải có bounds, class role, text/content description, focus state và action phù hợp.

### Action dispatcher

- Focus: focus node semantic trong Wine/X.
- Activate: Enter hoặc control-specific action.
- Pointer fallback: chỉ dùng khi node không có semantic activate action.
- Text: gửi text/key events hoặc setter phù hợp, không giả lập click.
- Scroll/navigation: gửi wheel, PageUp/PageDown, Arrow hoặc control pattern tương ứng.

## Giai đoạn triển khai

### Giai đoạn 1 — Tách kiến trúc

- Tạo semantic model và store độc lập khỏi XServerView.
- Đưa X Window provider cũ thành một source adapter, không làm model chính.
- Xác định lifecycle, diff và stable IDs.

### Giai đoạn 2 — Android virtual tree chuẩn

- Chọn và tích hợp adapter virtual descendants chuẩn.
- Kiểm tra TalkBack thấy host, focus node, swipe next/previous và double-tap.
- Có test instrumentation hoặc log rõ ràng cho từng action.

### Giai đoạn 3 — Wine semantic source

- Xác định API accessibility Wine hiện expose.
- Bổ sung bridge native/protocol cho role, name, text, state, focus, bounds và actions.
- Không coi WM_NAME/WM_CLASS là text control đầy đủ.

### Giai đoạn 4 — Fallback và kiểm thử

- X Window metadata fallback.
- OCR tùy chọn cho pixel-only UI.
- Kiểm thử Android 10 thật với Win32, .NET, Chromium, dialog, text field, menu, canvas và game.

## Tiêu chí không phát hành

Không phát hành APK Accessibility Edition nếu chưa chứng minh trên thiết bị Android 10 thật rằng:

- TalkBack không bị lớp phủ chuột chiếm focus.
- Vuốt trái/phải chuyển được giữa các node semantic.
- TalkBack đọc được nhãn role + tên.
- Double-tap gửi action đúng control.
- Focus thay đổi được phản ánh ngược vào cửa sổ Windows.
- Các giới hạn của ứng dụng canvas được hiển thị rõ.

Build CI thành công hoặc DEX có tên class không được xem là bằng chứng TalkBack hoạt động thực tế.
