<h1 align="center">Cortex</h1>

<p align="center">
  Động cơ suy luận quy phạm Non-LLM ba trị tách trường hợp và cổng biên dịch tĩnh.<br>
  <em>Deterministic three-valued normative Thinking Engine, static compile gate, and decision tier.</em>
</p>

<p align="center">
  <a href="https://github.com/dxsl-org/cortex-engine/releases/latest">Tải bản mới nhất (Releases)</a> ·
  <a href="https://github.com/dxsl-org/haily-agent">Haily</a> ·
  <a href="https://github.com/dxsl-org/tangthu">Tàng thư</a>
</p>

---

Repo này chỉ chứa **bản build thực thi** của Cortex (mục [Releases](https://github.com/dxsl-org/cortex-engine/releases)).
Mã nguồn của Cortex không công khai. Cortex miễn phí cho cá nhân, theo [giấy phép](LICENSE).

[English below](#english)

## Cortex làm được gì

**Suy luận quy phạm tất định, không đoán mò (Non-LLM)**
- Hạt nhân ba trị tách trường hợp (`đúng` / `sai` / `thiếu`) hỗ trợ khoảng số nguyên (`IntDomain`), phép cắt bất đẳng thức (`ge`), giá trị ký hiệu (`scaled`/`shifted`), chuỗi ghi đè (`overrides`), và định vị đúng các dữ kiện còn thiếu trên đường găng (`blockers`).
- Mọi kết luận đều dựng **cây chứng minh** dẫn thẳng tới điểm/khoản văn bản quy phạm ghim sẵn và diễn đạt theo câu mẫu khóa chứng minh.

**Tách rạch ròi quy tắc nháp và quy tắc đã duyệt (`D-30`)**
- Ở chế độ vận hành trực tuyến, quy tắc chưa qua duyệt chuyên môn (`compiled_unreviewed`) không bao giờ xuất kết luận tất yếu (`NECESSARY`) mà hạ xuống kịch bản nháp (`DRAFT`), đồng thời giữ tiền điều kiện hành động ở trạng thái mở (`PRECONDITION_OPEN`).

**Cổng biên dịch tĩnh 7 phép & Tầng quyết định**
- Kiểm tra toàn kho quy tắc trước khi nạp vào kho tri thức (vòng lặp, ghi đè, chồng lấn, quy tắc chết, khoảng hiệu lực hai chiều thời gian).
- Tầng quyết định hỗ trợ cây expectimax, cận dưới đối thủ, ngưỡng đảo thứ hạng tuyến tính và lời khai mức ưu tiên của người dùng (`D-36`).

**Phối hợp 3 cực cục bộ (`Haily` ↔ `Cortex` ↔ `Tàng thư`)**
- Binary Rust đơn tệp (`cortex`), không phụ thuộc Python hay WebView, giao tiếp nội bộ qua Named Pipe / Unix Domain Socket (JSON-RPC 2.0 khung 4-byte LE, không mở cổng mạng TCP).
- Tự nạp lát cắt quy tắc theo thời điểm hiệu lực từ [Tàng thư](https://github.com/dxsl-org/tangthu) (`tangthu.list_rule_slices`) và phục vụ vòng điều phối cứng *Engine-led* của [Haily](https://github.com/dxsl-org/haily-agent).

## Cài đặt & Chạy nhanh

Tải gói nén cho hệ điều hành của bạn tại mục [Releases](https://github.com/dxsl-org/cortex-engine/releases) và giải nén tệp thực thi `cortex`:

| Hệ điều hành | Gói phát hành |
|---|---|
| Windows 10/11 (x64) | [`cortex-0.1.1-windows-x86_64.zip`](https://github.com/dxsl-org/cortex-engine/releases/latest) |

```powershell
# Cài đặt vào thư mục chuẩn %LOCALAPPDATA%\Cortex\ (để Haily & Tàng thư tự nhận diện)
.\install-user.ps1

# Kiểm tra cổng biên dịch 7 phép
cortex check-gate

# Suy luận & kết xuất câu mẫu tiếng Việt khóa chứng minh (thực thi D-30)
cortex answer --goal unlawful --facts '{"asserted_ground":"a","contract_type":"indefinite","notice_days":15}' --render

# Chạy tiến trình nền IPC cục bộ cho Haily và Tàng thư (tự tắt sau 10 phút rảnh nếu kèm --idle-timeout-secs 600)
cortex daemon
```

- **Xác minh mã băm:** mỗi bản phát hành đều đính kèm tệp `SHA256SUMS.txt`. Trên Windows:
  `Get-FileHash .\cortex-0.1.1-windows-x86_64.zip -Algorithm SHA256`

## Giấy phép

Cortex là phần mềm **mã nguồn đóng**, © DXSL. Bạn được dùng **miễn phí cho mục đích cá nhân** (kể cả công việc hằng ngày của chính bạn) trên máy bạn sở hữu hoặc quản lý.
Không được bán, cho thuê, phân phối lại, cung cấp như dịch vụ, dịch ngược hay sửa đổi Cortex.
Dùng cho nhóm, công ty hay tổ chức: liên hệ trước qua `haily@dxsl.org`.

Cortex là công cụ suy luận quy phạm tự động, không phải tư vấn pháp lý chính thức và không thay thế luật sư. Các thành phần mã nguồn mở đi kèm giữ nguyên giấy phép của chúng — xem [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

Toàn văn: [LICENSE](LICENSE).

## Liên hệ

- Góp ý, báo lỗi: [Issues](https://github.com/dxsl-org/cortex-engine/issues) hoặc `haily@dxsl.org`.

---

<a id="english"></a>

## English

This repository hosts the **release binaries** of Cortex only ([Releases](https://github.com/dxsl-org/cortex-engine/releases)).
Cortex's source code is not public. Cortex is free for personal use under its [license](LICENSE).

### What Cortex does

- **Deterministic three-valued normative kernel (Non-LLM):** evaluates `true` / `false` / `missing` over bounded integer regions (`IntDomain`), inequality cuts (`ge`), symbolic quantities (`scaled`/`shifted`), rule overrides, and critical-path missing inputs (`blockers`) with full proof trees and verbatim statutory citations.
- **Strict draft vs. verified separation (`D-30`):** unreviewed rules (`compiled_unreviewed`) never emit `NECESSARY` conclusions online—they downgrade to `DRAFT` and hold action preconditions open (`PRECONDITION_OPEN`) until specialist review (`compiled_verified`).
- **7-check static compile gate & decision tier:** checks rule stores for structural, overlap, override-cycle, dead-rule, and bitemporal validity faults; computes exact expectimax rankings and linear flip thresholds.
- **Standalone single-file binary & local IPC:** zero Python/WebView runtime dependencies; exposes 4-byte length-prefixed JSON-RPC 2.0 over same-user Windows Named Pipe / Unix Domain Socket for [Haily](https://github.com/dxsl-org/haily-agent) and [Tàng thư](https://github.com/dxsl-org/tangthu).

### Install

Download the archive for your OS from [Releases](https://github.com/dxsl-org/cortex-engine/releases), verify its digest against `SHA256SUMS.txt`, and run `.\install-user.ps1` (installs `cortex.exe` to `%LOCALAPPDATA%\Cortex\` for automatic discovery by Haily and Tàng thư, supporting on-demand `cortex daemon --idle-timeout-secs 600`).

### License

Cortex is **closed-source** software, © DXSL. Free for personal use on computers you own or control; no commercial redistribution, hosted service, or reverse engineering without prior written permission (`haily@dxsl.org`). Cortex is an automated reasoning engine and does not constitute formal legal advice. Open-source Rust dependencies retain their own licenses—see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). Full text: [LICENSE](LICENSE).

### Contact

[Issues](https://github.com/dxsl-org/cortex-engine/issues) or `haily@dxsl.org`.
