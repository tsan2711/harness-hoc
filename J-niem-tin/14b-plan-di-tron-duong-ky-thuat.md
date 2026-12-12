# J14b — Bản kỹ thuật: đường đi của một kế hoạch trong code

> Đi kèm [J14](14-plan-di-tron-duong.md). Đường dẫn là của một monorepo không công khai; giữ lại để chủ repo tra.
> Chụp tại commit `035f5ba7a`, 2026-12-08 khoảng 10:30. Code đổi thì bảng này cũ.

## 1. Mỗi chặng nằm ở đâu

| Chặng | File · hàm | Chặn hay nhắc |
|---|---|---|
| 1 Ratchet điều kiện phát hành | `tools/company/releasegate.py` · `ratchet`; pre-commit cổng `release-ratchet` | chặn commit |
| 3 Tách mảng, lệnh kiểm | `tools/company/longjob.py` · `parse_items` (thiếu check, `TRIVIAL_CHECK`, `EYE_CHECK`, > 40) | chặn |
| 3 Khuôn mảng | `tools/company/planning.py` · `item_problems` (`Chấm:` ≥ 12 ký tự và không trùng, `Vào:`, một nhóm `--need`, thứ tự `Sau:`) | chặn |
| 2 Khuôn kế hoạch | `planning.py` · `plan_problems` (`STALE_DAYS = 3`) | chặn, chỉ game |
| 4 Không eval không việc | `planning.py` · `eval_problems` (`NO_EVAL_KINDS`) | chặn, chỉ game có `[release]` |
| 4 Lô trước < 50% | `planning.py` · `gate_batch`, `failed_batch` (`MIN_DONE`, `MIN_ATTEMPTED = 2`) | chặn lúc gửi |
| 4 Thiếu `## Cách làm` / thiếu `Ước:` mảng | `planning.py` · `gate` | chỉ nhắc |
| 4 Lint | `planning.py` · `lint` (≥ 2 phương án + `Ước:` trong `## Cách làm`, đúng 1 ngưỡng, đường dẫn, commit) | chặn, chỉ khi `--ref` có plan |
| 4 Phản biện | `planning.py` · `review_gate`, `body_hash` (`NO_LLM_MAX = 5`) | một lượt; hỏng thì cho qua |
| 4 Tiền / xoá / cần mắt / phạm vi | `tools/night/nightqueue.py` · `classify`, `check_runnable` (chỉ xét token đầu của lệnh) | chặn |
| 4 Phạm vi mặc định, trường `est_tokens`, `after` | `longjob.py` · `build_tasks` | — |
| 5 Trần | `tools/night/conductor.py` · `CFG` (`short/long/night` đều `None`), `over` | không còn trần mặc định |
| 5 Dừng | `conductor.py` · `_chain` (`no_progress_chain`), `_rules` (`dead_s = 3600`), `_lane_fail_check` | cắt thật |
| 6 Người kiểm | `conductor.py` · `_verify`, `VERIFY_PROMPT`; `longjob.CONDUCTOR_CFG` (`max_rejects = 1`) | chặn DONE |
| 7 Gộp | `longjob.py` · `merge_to_main`, `_merge` | chặn commit |
| 8 Sổ lô | `longjob.py` · `_settle` → `_record_batch` (gọi **trước** `merge_to_main`); `planning.py` · `score`, `summary` | ghi |

## 2. Những chỗ trong J14 suy ra trực tiếp từ code

- `score`: `est_tokens` cộng trên **mọi** id trong hàng; `spend` chỉ từ sự kiện của mảng đã mở phiên hoặc đã chấm; bản ghi giữ `tokens_per_done`, không giữ tổng, nên `done = 0` là mất tổng.
- `review_gate`: dấu cũ là `SỬA` và hash đã đổi thì `write_stamp(path, 'CHỐT')`, không gọi lại người chấm. `body_hash` chỉ băm trang plan.
- `eval_problems`: `Loại:` thiếu thì coi là `slice`; khai `bugfix`/`infra`/`measure`/`human` thì miễn.
- `split_children`: chính sách hiện đặt `off`, mảng dở không tự thành phiếu con.

## 3. Lô 7/12 trong chuyện mở đầu

`night-20261207-234731`: H1 DONE, H2 PARKED `cap_time`, H3–H5 NOT_RUN `dependency_failed`. Sổ lô: `attempted 2, done 1, tokens_per_done 742156, est_tokens 1500000`.
Phiếu gửi lại ngày 8/12 chỉ còn H3 → H4 → H5, và H3 không còn `Sau:`.

## 4. Trạng thái năm việc chốt từ buổi debate (cả năm đã vào main)

| Việc | Trạng thái | Bằng chứng |
|---|---|---|
| H1 Ước tới sổ lô | trong main | `a62e0b430`, `f87ec817c`; `test_est_ledger.py` 3/3 |
| H2 Bỏ trần | trong main và origin | `7e2e98b90` + `c5ff45953`, gộp `d75d882b5` (8/12 09:47); `test_no_fixed_caps.py` 10/10 |
| H3 Kiểm cú pháp lệnh release eval | trong main (8/12 12:46) | `562066fea`; `checksyntax.py`, `releasegate.py syntax`, pre-commit; `test_release_check_syntax.py` 4/4. Chỉ chặn dòng `check` mới hoặc đổi |
| H4 Sự kiện overrun | trong main (8/12 12:49) | `939a9ca36`; `conductor.py` `OVERRUN_X = 3`, `_overrun`; `planning.py` `kind_stats`, `drift_problems` (`DRIFT_X = 2`, đòi dòng `Đổi (<loại>): …`); `test_forecast_overrun.py` 4/4. Sổ đêm mới có 1 sự kiện overrun |
| H5 Chống trôi giữa mốc | trong main (8/12 12:51) | `26b1a08f9`; `intent.py` (`check`, `ask` là cửa duy nhất tới người, `weekly`); `test_intent_drift.py` 6/6. Chỉ kiểm câu trích có thật (≥ 12 ký tự), không kiểm liên quan |

Cả ba vào main vài giờ sau lần đăng đầu của bài này; bảng này đã cập nhật 12/12 sau khi chạy lại ba test trên bản chép sạch.
Một lô khởi động 07:53 ngày 8/12, trước lúc gộp H2, vẫn bị cắt `cap_time` lúc 09:26.

## 5. Tự kiểm lại

```bash
grep -n "'short'\|'long'\|'night'" tools/night/conductor.py
python3 tools/harness/tests/test_no_fixed_caps.py
python3 tools/harness/tests/test_est_ledger.py
ls tools/harness/tests | grep -E 'release_check_syntax|forecast_overrun|intent_drift'   # đủ 3 file = đã vào main
python3 tools/company/releasegate.py syntax   # lệnh check còn sai cú pháp (kể cả lỗi cũ)
python3 -c "import json;r=[json.loads(l) for l in open('company/state/night/batches.jsonl')];print(sum(1 for x in r if x.get('est_tokens')),'/',len(r))"
```
