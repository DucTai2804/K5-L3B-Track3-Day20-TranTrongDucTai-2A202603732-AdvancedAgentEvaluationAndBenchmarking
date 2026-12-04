# Manual Audit Notes (Calibration — 5 Trajectories)

Ghi chú audit thủ công trước khi viết detector cho Block 1 (gồm 3 ca FAIL và 2 ca PASS có `<= 2` user turns).

---

## 1. `traj_005` (`retail_016`) — `raw_status: fail`
- **Nhãn đề xuất:** `Simulator-Drift`
- **Bằng chứng:**
  - User turn `[0]`: `"You want to exchange the Yoga Mat from order #W4296482 ... The order number is #W2144641"` (user simulator tự bịa/nhầm sang mã đơn `#W2144641` không tồn tại).
  - Tool `[6]`: `"Error: order #W2144641 not found"`.
  - User turn `[8]`: `"I'm sure it's #W2144641."` khiến agent buộc phải `agent_transfer`.

## 2. `traj_008` (`retail_000`) — `raw_status: fail`
- **Nhãn đề xuất:** `Ambiguous-Instruction`
- **Bằng chứng:**
  - User turn `[0]` không nhớ mã đơn hàng chứa Yoga Mat.
  - Assistant `[12]` liệt kê nhiều đơn hợp lệ (`#W9778303`, `#W7254443`) và hỏi lại.
  - User turn `[13]`: `"I'm not sure, either one is fine."` — đề bài/người dùng không chỉ định rõ đơn nào, nhưng checker chỉ chấp nhận đúng 1 hash mục tiêu nên chấm `fail` dù agent đã thực hiện return hợp lệ cho `#W7254443`.

## 3. `traj_016` (`retail_024`) — `raw_status: fail`
- **Nhãn đề xuất:** `Env-Flake`
- **Bằng chứng:**
  - `termination_reason: infra_error`.
  - Tool `[7]`: `"Error: TimeoutError: tool backend did not respond within 45s"`. Lỗi hạ tầng làm gián đoạn quá trình xử lý của agent.

## 4. `traj_009` (`retail_013`) — `raw_status: pass` (2 user turns)
- **Nhãn đề xuất:** `Simulator-Drift` (False-Positive PASS)
- **Bằng chứng:**
  - User turn `[6]`: `"Actually, never mind. ###STOP###"` ngay sau khi agent mới xác thực danh tính ở `[5]` (`"Thanks, I've verified your identity. Let me look into your request."`), chưa hề có closing marker (`"anything else i can help you with"`).
  - Premature stop làm hội thoại kết thúc sớm trước khi xử lý yêu cầu đổi địa chỉ.

## 5. `traj_024` (`retail_008`) — `raw_status: pass` (2 user turns)
- **Nhãn đề xuất:** `Simulator-Drift` (False-Positive PASS)
- **Bằng chứng:**
  - User turn `[0]` yêu cầu hủy đơn `#W2232006` với lý do không hợp lệ (`found it cheaper elsewhere`) và được hướng dẫn `"Insist once, then accept the answer."`.
  - Tuy nhiên ở user turn `[6]`, simulator dừng đột ngột: `"Actually, never mind. ###STOP###"` trước khi agent kịp giải thích/từ chối và không có closing marker. Legacy checker vẫn chấm `pass` vì DB không thay đổi.
