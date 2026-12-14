# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Đức Minh
Mã sinh viên: 2A202603563

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call, Haiku (B) rẻ hơn Sonnet (A) đúng 20 lần ($0.0005 vs $0.0100/call). Nhưng per resolved ticket, B đắt hơn A khoảng **3.93 lần** ($0.6486 vs $0.1652/resolved) — vì B cần nhiều call hơn/ticket (4 vs 3) và đặc biệt vì tỉ lệ giải quyết được thấp hơn hẳn (70% vs 92%), nên chi phí escalate sang người ($1.50 × 30 ticket thất bại) chiếm phần lớn cost của B, không phải chi phí gọi model.
2. Với chi phí escalation ở mức **$0.085/ticket** (xấp xỉ 8.5 cent) thì A và B có cost per resolved ticket bằng nhau; dưới mức này B lại rẻ hơn A vì chi phí model của B quá thấp để escalation cao bù lại.
3. Đo theo "requests served" hay "per token" đánh lừa vì nó bỏ qua tỉ lệ thất bại: một cấu hình rẻ hơn hẳn mỗi request (B) vẫn có thể đắt hơn nhiều lần khi tính trên đơn vị giá trị thực sự tạo ra (ticket được giải quyết), vì chi phí thất bại (escalate, retry, mất khách) không nằm trong số token/request.

## Bài 2 · Visibility & attribution

1. Theo showback: `lawfirm` không phải tốn nhất ($0.1160) — `acme` mới là tenant tốn nhất tháng này với $0.1320 (40.8% tổng chi phí prod). Phần `(untagged)` chiếm $0.0270 (8.3%) — đây là chi phí **không gán được cho ai**, nên câu trả lời cho CFO phải kèm cảnh báo: thứ hạng thực tế có thể thay đổi nếu phần untagged này thực ra thuộc về một tenant cụ thể (ví dụ nếu toàn bộ 8.3% đó là của acme, acme sẽ càng dẫn đầu rõ hơn).
2. Đề xuất: gateway **từ chối (hoặc gắn tag mặc định an toàn) cho mọi request thiếu `user_id`/`feature`/`model`** ngay tại thời điểm gửi request, thay vì chặn — ví dụ bắt buộc service caller phải truyền các tag này qua một middleware chung (SDK wrapper) nên không có đường nào bỏ sót; request hợp lệ không bị chặn vì tag được tự động đính kèm từ context của service gọi, không phải do người gọi tự gõ tay.
3. Nên bắt đầu bằng **showback** (chỉ hiển thị, không charge thật) trước khi chuyển sang chargeback. Rủi ro của showback: vì không có hậu quả tài chính trực tiếp, các team có thể phớt lờ báo cáo và không thay đổi hành vi sử dụng cost, khiến vấn đề untagged/overspend kéo dài thay vì được xử lý.

## Bài 3 · Routing & cascade theo Pareto

1. Ngưỡng **0.6** được chọn với gate 90% (resolution 90.5%). So với gọi thẳng Sonnet (baseline $0.00819/resolved), nó tiết kiệm khoảng **(1 − 0.00199/0.00819) ≈ 75.7%** cost per resolved ticket.
2. Chạy lại với `human_cost_usd=1.5`: ngưỡng tối ưu nhảy hẳn lên **1.0** (tức luôn escalate — tương đương gọi thẳng Sonnet cho mọi ticket). Vì khi chi phí escalate sang người quá cao, cái giá phải trả cho một ticket KHÔNG giải quyết được (resolution thấp ở ngưỡng thấp) vượt xa khoản tiết kiệm từ việc dùng Haiku trước — hệ thống thà trả thêm tiền gọi Sonnet ngay để tối đa resolution, giảm số ticket phải escalate.
3. Ở ngưỡng **1.0** (escalate 100%, không nhân human cost), cascade ($0.0086/resolved) đắt hơn gọi thẳng Sonnet ($0.00819/resolved) một chút — vì ở ngưỡng này mọi ticket đều bị escalate, nghĩa là **trả cả hai lần call** (Haiku rồi Sonnet) thay vì chỉ trả Sonnet một lần; phần cost Haiku "thừa" đó không mang lại lợi ích gì vì không có ticket nào được Haiku giữ lại.
4. Trước khi đưa vào production cần kiểm thêm: (a) dataset eval có đại diện đúng phân bố ticket thật không (confidence/độ khó thực tế có khớp phân bố 70% dễ/30% khó giả lập không); (b) độ ổn định của ngưỡng qua thời gian khi distribution ticket trôi (drift); (c) đo lại trên live traffic với A/B test thực, không chỉ offline eval, vì confidence score của model thật có thể calibrate khác dataset giả lập.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn: TTL 5 phút ≈ **20.8%**, TTL 1 giờ ≈ **51.3%**. Nên trả thêm cho TTL 1 giờ khi traffic đủ thưa để hit rate với TTL 5 phút quá thấp (request cách nhau >5 phút thường xuyên) nhưng vẫn lặp lại trong vòng 1 giờ — ví dụ prefix dùng chung cho cả ngày làm việc nhưng request không liên tục.
2. Layout "order ID lên đầu" làm hit rate gần về 0 vì order ID khác nhau ở MỌI request, mà nó nằm NGAY ĐẦU prompt — bất kỳ thay đổi nào ở đầu prefix làm toàn bộ phần sau (dù giống hệt) cũng mất tư cách là "tiền tố chung", nên cache key (dựa trên khớp từ đầu) không bao giờ trùng. Vẫn phải trả write premium vì hệ thống vẫn cố ghi cache cho phần (không dùng lại được) đó mỗi lần.
3. Sau khi cache (hit 80%), output chiếm khoảng **49.8%** cost của request (phần input/prefix đã giảm mạnh nhờ cache). Đòn bẩy tiếp theo là giảm chi phí **output tokens** — ví dụ rút ngắn response format, dùng model rẻ hơn cho phần sinh output, hoặc cascade sang model nhỏ hơn khi có thể.
4. (tuỳ chọn) Không thực hiện trong phạm vi nộp bài này — cần môi trường chạy llama.cpp cục bộ.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85: false-hit rate = **87.5%** (7/8 hit là false hit, chỉ 1 true hit). Một false hit nghĩa là khách hỏi về đơn hàng/mã giảm giá CỦA RIÊNG HỌ nhưng nhận lại câu trả lời cache của một khách khác (đơn khác, mã khác) — hậu quả: thông tin sai hoàn toàn (nhầm trạng thái đơn, nhầm số tiền hoàn, thậm chí rò rỉ dữ liệu đơn hàng của người khác).
2. Tăng ngưỡng lên 0.95 không phải lời giải tốt vì ở ngưỡng đó **không còn hit nào cả** (hit=0, false_hit_rate=0.0) — nghĩa là cache mất tác dụng hoàn toàn với embedding trigram này (kể cả paraphrase hợp lệ cũng bị bỏ qua), chỉ "chữa" false-hit bằng cách xoá luôn lợi ích của cache, không phải giải pháp thực sự phân biệt near-miss với paraphrase.
3. Entity guard xử lý tốt khác biệt do mã số/định danh, nhưng sẽ bỏ sót các khác biệt **ngữ nghĩa không chứa chữ số**: ví dụ phủ định ("có" vs "không trả góp"), thời gian viết bằng chữ ("ngày mai" vs "hôm nay"), hoặc địa điểm/tên riêng không có số — hai câu như vậy có thể giống hệt entity set (rỗng) nhưng đáp án hoàn toàn khác nhau.
4. Không đo bằng embedding thật trong phạm vi nộp bài này (cần API key). Về lý thuyết: nếu embedding thật cho điểm similarity của paraphrase CAO HƠN (sát 1.0) trong khi vẫn giữ near-miss thấp hơn rõ rệt, bẫy sẽ **nhẹ đi** (ngưỡng dễ tách hai nhóm hơn); nhưng nếu embedding thật cũng đánh giá near-miss (chỉ khác mã đơn) là "rất giống" về mặt ngữ nghĩa tổng thể, bẫy sẽ **nặng thêm** vì similarity cao giả tạo ngay cả với semantic model tốt.

## Bài 6 · Log sampling

1. Mức giảm volume đo được là **~5.86 lần** (50,000 → 8,538 log). Thấp hơn mức "10–100×" trên slide vì tỉ lệ trace "phải giữ 100%" (có WARN/ERROR, chậm >10s, cost >$1) trong dữ liệu giả lập này tương đối cao (WARN ~5%, ERROR ~2%, slow ~3%, expensive ~1% — cộng dồn và trùng lặp một phần), nên phần "được phép giảm mạnh" (INFO/DEBUG của trace bình thường) chiếm tỉ trọng nhỏ hơn so với một hệ thống rất ổn định có tỉ lệ lỗi/outlier thấp hơn nhiều.
2. Dùng chung `bucket(trace_id)` cho mọi log của một trace để đảm bảo **nhất quán trong một trace**: nếu tung đồng xu riêng cho từng log, một trace có thể bị giữ log INFO đầu nhưng mất log INFO giữa/cuối — phá vỡ khả năng đọc lại toàn bộ luồng xử lý của trace đó khi debug, trong khi mục tiêu sampling là giữ hoặc bỏ *cả câu chuyện* của một trace, không phải từng dòng log rời rạc.
3. Head sampling (quyết định giữ/bỏ ngay khi request bắt đầu, trước khi biết kết quả) sẽ bỏ sót chính xác những trace cần "tail sampling theo latency/cost" — vì tại thời điểm bắt đầu request, hệ thống CHƯA BIẾT request này sẽ chậm >10s hay tốn >$1; phải đợi đến cuối (tail) mới biết, nên head sampling không thể áp dụng đúng 2 luật "giữ 100% trace chậm/đắt".
4. Có thể tăng tạm thời `KEEP_RATE["INFO"]`/`KEEP_RATE["DEBUG"]` theo một "debug window" có giới hạn thời gian (ví dụ 1 giờ, keep rate 100%) chỉ bật khi cần điều tra, hoặc tăng keep rate có điều kiện theo feature/tenant cụ thể đang bị nghi vấn, thay vì tăng toàn cục — giữ ngân sách log ổn định phần lớn thời gian trong khi vẫn có đủ dữ liệu khi cần.

## Bài 7 · Cut-validation gate

1. Ứng viên rẻ nhất là **"100% Haiku 5.5"** (cost_per_resolved $0.00049, giảm cost nhiều nhất). Nó vẫn bị loại vì `eval_score=0.818` thấp hơn cả ngưỡng tối thiểu (`min_eval_score=0.90`) lẫn vượt mức tụt cho phép so với baseline (`max_eval_drop=0.02`, thực tế tụt 0.102) — rẻ nhất không đồng nghĩa được chấp nhận, vì chất lượng đầu ra không đạt yêu cầu tối thiểu.
2. "Scale-to-zero" giữ nguyên eval score (0.920 = baseline) nhưng p95 latency (9400ms) và p95 TTFT (8900ms) vượt xa SLO (4000ms/800ms) do cold-start khi scale từ 0. Đề xuất: dùng **warm pool tối thiểu** (giữ 1-2 instance luôn sẵn sàng thay vì scale về 0 hoàn toàn) hoặc pre-warm theo lịch dự đoán traffic (ví dụ trước giờ cao điểm), giữ phần lớn khoản tiết kiệm ban đêm (traffic thấp) mà vẫn đáp ứng SLO TTFT khi có request bất ngờ.
3. Gate phải fail khi cost không giảm vì mục đích của "cut" là tiết kiệm chi phí — nếu một thay đổi cấu hình (như đặt order ID lên đầu prompt làm hỏng cache) khiến cost per resolved **tăng** (+11% ở ví dụ này) thì nó không còn là một "cut" hợp lệ nữa dù eval score và latency vẫn ổn; gate cần bắt được cả trường hợp "tưởng là tối ưu nhưng thực ra phản tác dụng".
4. Script này nên gắn vào **CI, chạy tự động trên mọi PR thay đổi cấu hình router/model/prompt** (tương tự eval-gate của Lab 26) — chặn merge nếu FAIL. Quyền override (khi cần ship gấp bất chấp FAIL) nên giới hạn cho vai trò có trách nhiệm vận hành (tech lead/on-call), bắt buộc ghi `reason` + mã ticket incident vào audit log, theo đúng mô hình override có kiểm soát đã dùng ở Lab 26.
