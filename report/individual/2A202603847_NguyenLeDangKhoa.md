# Báo cáo cá nhân · Day26 Release gate — NguyenLeDangKhoa-2A202603847

## 1. Thông tin

- Họ tên: Nguyễn Lê Đăng Khoa
- MSSV (trùng `student.yaml`): 2A202603847
- Email: 26ai.khoanld@vinuni.edu.vn
- Link repository: https://github.com/S0ra1n0/K5-Track2-DAY26-NguyenLeDangKhoa-2A202603847-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): `ds-94d18fbfae`
- Hệ điều hành / Python: Intel Core i7-11800H (8 nhân, 16 luồng) · Windows 11 · **3.11.9** (Microsoft Store, `py -3.11`)

## 2. CP1 — Trace agent ADK

- Trace Example 1 (span tool), Example 2 (tên/tag/metadata), Example 3 (span từng agent), Example 4 (score), mỗi trace ghi trace id + ảnh hoặc link:

__Example 1:__ `34170a47425eb8f0e47c687a5a736098` ([submission/evidence/cp1-trace-example1.png](../../submission/evidence/cp1-trace-example1.png))

__Example 2:__ `6c3308fc4f22e4f685f2af57b86990c8` ([submission/evidence/cp1-trace-named-1.png](../../submission/evidence/cp1-trace-named-1.png), [submission/evidence/cp1-trace-named-2.png](../../submission/evidence/cp1-trace-named-2.png))

__Example 3:__ `89e5dfe98516363c7deb5c9e5332f698` ([submission/evidence/cp1-trace-pipeline.png](../../submission/evidence/cp1-trace-pipeline.png))

__Example 4:__ `99afca61db5625f696fa5313fcc55a2c` ([submission/evidence/cp1-trace-score.png](../../submission/evidence/cp1-trace-score.png))

- Vì sao Example 2 phải dùng `run_async()`: `propagate_attributes` gắn tên, tag và metadata vào OpenTelemetry context của thread hoặc task hiện tại. Chỉ span sinh ra trong context đó mới nhận được. `run_async()` chạy agent trong cùng task, nên span của ADK nhận được attributes. `run()` chạy agent ở thread khác, và thread mới bắt đầu với context rỗng, nên attributes bị mất. ADK 2.16 có chép context sang thread để vá, nhưng docstring ghi `run()` chỉ dùng để test. Trace `6c3308fc4f22e4f685f2af57b86990c8` (Example 2, chạy bằng run_async()) có tên hello-agent-request, tag google-adk, cookbook, metadata example: named-trace. [cp1-trace-named-2.png](../../submission/evidence/cp1-trace-named-2.png)

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:417e8368e80dc27a` (`release/registry.json`)

- Trường nào nằm trong digest, trường nào không, vì sao: Trong digest: `model`, `params`, `prompt`, `tools`, vì chúng quyết định hành vi. Ngoài digest: `name`, `description`, `commit_message`, vì chỉ là mô tả. (`PINNED_FIELDS` trong `src/lab/bundle.py`)

- Metric baseline v1 (score và từng field, json_valid, tool_error, p95, cost): score 70.0% · cat 95.0% · pri 40.0% · esc 75.0% · json_valid 100% · tool_error 0% · p95 1052.1 ms · cost $0.000063 (`submission/reports/eval-v1-417e8368.json`)

- Field yếu nhất và 2 trace minh họa (trace id + ticket id + output sai ở đâu): priority 40%. Ví dụ T027 `dee1cd89c6fdf445febb04243072a778` (gold P3, output P1) và T021 `107048cdff3c853f906156b20e77ea5e` (gold P1, output P3). So với prompt v1: prompt chỉ liệt kê P1/P2/P3, không có luật khi nào dùng mức nào.

- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng: temperature 0.2→0.3 làm digest thành `sha256:f749318531a3be89`, khác registry, CLI từ chối chạy. Version bất biến thì rollback mới về đúng thứ đã chạy. ([cp2-edit-v1-after-register.txt](../../submission/evidence/cp2-edit-v1-after-register.txt))

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: lệnh, kết quả, lý do: `python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate submission/reports/eval-v1-limit10.json` (candidate là 10 ticket, tạo bằng `eval --limit 10`) → **INCONCLUSIVE**, lý do `candidate: n=10 < 15`, exit code 2. ([cp3-gate-inconclusive.txt](../../submission/evidence/cp3-gate-inconclusive.txt))
- Lần thử với bundle `scratch/`: lệnh, kết quả, check nào hỏng/đạt: `scratch/v1-temp.yaml` = v1 với temperature 0.2→0.4 (digest `sha256:f7dfcfa415aa7535`). `python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate submission/reports/eval-v1-temp-f7dfcfa4.json` → **PASS**, cả 5 check đạt; score 70.0%→68.3% (escalate 75%→70%), `score_drop` = 0.0167 ≤ 0.02, sát ngưỡng. ([cp3-gate-scratch.txt](../../submission/evidence/cp3-gate-scratch.txt))
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS: FAIL nghĩa là đã đủ bằng chứng và thấy candidate kém hơn; INCONCLUSIVE nghĩa là chưa đủ bằng chứng để kết luận, ở đây chỉ có 10 mẫu trong khi cần 15. Vì vậy INCONCLUSIVE không được coi là PASS. Mẫu nhỏ dễ cho số sai lệch: chỉ trên 10 ticket, score của chính v1 đã là 63.3% thay vì 70%.
- Vì sao `score_drop` so với baseline: lần scratch là ví dụ. Score 68.3% vẫn có vẻ "cao", vậy mà đã tụt 1.67 điểm so với v1. So với baseline thì gate thấy được mức tụt này, ngưỡng tuyệt đối thì không. Nếu tụt quá 2 điểm thì gate sẽ chặn.

## 5. CP4 — Candidate và phát hành

- Bạn sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2:
- Metric v1 → v2 (bảng):

| Metric | v1 | v2 |
|---|---|---|
| score | | |
| category / priority / escalate | | |
| p95 latency | | |
| cost / item | | |

- Đánh đổi cost/latency so với giới hạn trong policy:
- Release `paused` (judge-timeout) và `promoted`: release id, đường dẫn evidence:
- Link PR có check `eval-gate` xanh:
- So sánh trace v1 và v2 trên cùng một ticket (trace id):

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (giờ, sự kiện, release id): hotfix → gate chặn → override → phát hiện regression → rollback:
- **Thay đổi trong hotfix** (`diff` với v2):
- **Nguyên nhân gốc** và chuỗi bằng chứng: trường bị đổi → biểu hiện trong trace (≥ 2 trace id) → check gate hỏng (giá trị so với ngưỡng):
- **Nếu policy chỉ có ngưỡng tuyệt đối**, lỗi này có bị bắt không? (dẫn số):
- **Override:** reason, ticket. Override nên được kiểm soát thế nào:
- **Rollback:** lệnh, thời gian thực hiện, vì sao nhanh hơn rollback code:
- **Phòng ngừa:** bạn sẽ đổi gì trong policy/quy trình:
- Link PR có check `eval-gate` đỏ:

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ:
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất:

## 8. Khó khăn và cách xử lý

- Lỗi đã gặp (log đã che key), nguyên nhân, cách xử lý:

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus):
- Điều bạn học được nhiều nhất:

## 10. Tài liệu tham khảo

- Tài liệu đã dùng:
- Công cụ AI đã dùng, dùng cho phần nào:
