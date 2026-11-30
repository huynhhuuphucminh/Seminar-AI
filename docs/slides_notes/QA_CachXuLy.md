# Câu hỏi kiểu "Làm sao để…? Ưu, nhược của từng cách?"

> Soạn từ bản PDF hai bài trong `references/`: Kennedy & Eberhart (1995, tr. 1942–1948) và Poli, Kennedy & Blackwell (2007, ghi theo số mục). Mỗi câu: **các cách** (theo bài báo), **ưu / nhược** (nhận xét của nhóm, khi nói nên mở đầu "in our view"), và **Say** (câu trả lời mẫu).
>
> Bổ sung cho `QA_ChuanBi.md` và `QA_LuaChonTacGia.md`. Câu nào nhóm chưa thử thì nói rõ "we did not test this".

---

## 1. Làm sao tránh hội tụ sớm (premature convergence)?

| Cách | Nguồn | Ưu | Nhược |
|---|---|---|---|
| Cân bằng lực pbest/gbest | K&E tr. 1945 | Không tốn gì thêm | Chỉ biết "gần bằng nhau" từ quan sát |
| Tăng số hạt | Poli 2.2, chú thích 4 | Phủ nhiều lưu vực hơn | Mỗi vòng tốn thêm lượt đánh giá |
| Topology thưa (lbest, von Neumann) | Poli 3.1 | Thông tin lan chậm, ít bị hút hơn | Hội tụ chậm; không tốt nhất trên mọi hàm |
| Kiểm soát đa dạng: hạt đẩy nhau, "va chạm", tái định vị khi quá gần | Poli 4.5 (Løvbjerg; Blackwell & Bentley; Krink et al.; Xie et al.) | Trực tiếp chống co cụm | Thêm tham số; làm chậm tinh chỉnh |
| Khởi tạo lại một phần đàn khi đàn co cụm | Poli 4.2, 5.1 (van den Bergh đề xuất thêm ngẫu nhiên và restart) | Đơn giản, thoát được lưu vực | Tốn lượt; mất thông tin của hạt bị rải lại |

- Say: *Keep diversity. Balance the two pulls, use more particles or a sparser topology so information spreads slowly, or add diversity control such as repulsion between particles or restarting part of the swarm when it collapses. Each costs something: slower convergence, extra evaluations or extra parameters, and none guarantees the global optimum.*

## 2. Làm sao chặn vận tốc bùng nổ?

| Cách | Nguồn | Ưu | Nhược |
|---|---|---|---|
| v_max: kẹp từng tọa độ | Poli 2.1–2.2 | Đơn giản, chắc chắn chặn được | Giá trị tốt tùy bài, không có quy tắc; chỉ "chặt" dao động nên quỹ đạo không hội tụ |
| Trọng số quán tính ω < 1 | Poli 2.3 (Shi & Eberhart) | Hãm trơn như ma sát; một tham số điều khiển khám phá/khai thác | Giá trị ổn định phụ thuộc c₁, c₂ |
| Hệ số co χ | Poli 2.4, 5.1 (Clerc & Kennedy) | Có cơ sở lý thuyết, hội tụ không cần v_max | Phân tích dựa trên mô hình đơn giản; hội tụ chưa chắc về tối ưu toàn cục |
| ω hoặc χ kèm V_max = X_max | Poli 2.4 | Lưới an toàn, không phải chỉnh | Thêm một chi tiết cài đặt (nhóm dùng cách này) |

- Say: *The original fix was v_max, which is simple but problem-specific and only clips the oscillations. The inertia weight and the constriction factor damp the motion smoothly, and constriction comes with a stability analysis. In practice people combine them with a wide v_max equal to the domain range, which is what we did.*

## 3. Làm sao điều chỉnh khám phá/khai thác theo thời gian?

| Cách | Nguồn | Ưu | Nhược |
|---|---|---|---|
| ω cố định | Poli 2.3 | Dễ, dễ tái lập | Một mức cho cả quá trình |
| ω giảm dần (0.9 → 0.4) | Poli 2.3 | Khám phá trước, tinh chỉnh sau | Phải chọn lịch trình; phụ thuộc số vòng |
| ω điều chỉnh bằng hệ mờ (fuzzy) | Poli 2.3 (Eberhart & Shi 2000) | Báo cáo cải thiện đáng kể | Phức tạp, thêm luật phải thiết kế |
| ω ngẫu nhiên U(0.5, 1) | Poli 2.3, 4.2 | Không cần đoán nên khám phá hay khai thác; hợp bài thay đổi theo thời gian | Hành vi kém dự đoán |
| ω tăng dần | Poli 2.3 (Zheng et al. 2003) | Có báo cáo kết quả tốt | Ngược trực giác; ít được kiểm chứng |

- Say: *The simplest is a constant ω, as we used. A common alternative is to decrease ω from about 0.9 to 0.4 so the swarm explores first and refines later; others adapt ω with fuzzy rules or draw it at random. The more adaptive the scheme, the more design choices it adds.*

## 4. Làm sao chọn topology?

| Topology | Ưu | Nhược |
|---|---|---|
| gbest | Nhanh, đơn giản | Dễ bị cực tiểu địa phương hút |
| lbest vòng | Nhóm con tìm nhiều vùng, ít bị kẹt | Chậm |
| von Neumann (4 hàng xóm) | Trung bình tốt nhất trong nghiên cứu Kennedy & Mendes 2002 | Vẫn không tốt nhất mọi hàm |
| Động: lbest rồi mở dần tới gbest (Suganthan) | Khám phá trước, khai thác sau | Thêm lịch trình |
| FIPS (hạt bị kéo bởi mọi hàng xóm) | Tìm nghiệm trong ít vòng hơn khi tham số tốt | Phụ thuộc topology nhiều hơn |

- Nguồn: Poli 2.5, 3.1, 3.2; chú thích 4 (dày hợp bài một cực trị, thưa hợp bài nhiều cực trị).
- Say: *There is no single best topology. gbest is fast and suits unimodal problems; sparser ones such as a ring or a von Neumann grid are slower but less easily trapped, which suits multimodal problems. Some methods start sparse and connect more over time.*

## 5. Làm sao dùng PSO cho bài toán rời rạc hoặc nhị phân?

- Cách (Poli 4.1):
  - **Binary PSO** (Kennedy & Eberhart 1997): vận tốc qua hàm sigmoid thành xác suất bit bằng 1. Ưu: thay đổi rất ít so với PSO thường; trong nghiên cứu Kennedy & Spears 1998, nó là thuật toán duy nhất tìm được tối ưu toàn cục ở mọi lần chạy. Nhược: "vận tốc" không còn nghĩa hình học.
  - Các cách khác: dùng vị trí làm xác suất chọn đặc trưng, hoặc mã hóa gián tiếp (angle modulation).
  - Bài tổ hợp (TSP, lịch trình): khái niệm vận tốc và hướng "không có mở rộng tự nhiên"; tác giả nói còn quá sớm để biết PSO có cạnh tranh được không.
- Say: *For bit strings, binary PSO passes the velocity through a sigmoid to get the probability of a one, which keeps the algorithm almost unchanged. For permutations such as the travelling salesman problem, velocity and direction have no natural meaning, and the review says it is too early to tell whether PSO can compete there.*

## 6. Làm sao xử lý khi hàm mục tiêu thay đổi theo thời gian?

- Vấn đề: trí nhớ pbest, gbest trở nên lỗi thời (Poli 4.2).
- Các cách:
  - Không đổi gì: PSO vẫn theo được cực trị di chuyển chậm. Ưu: miễn phí. Nhược: không đủ khi thay đổi mạnh.
  - ω ngẫu nhiên 0.5–1.0. Ưu: đơn giản.
  - **Phát hiện thay đổi** (đánh giá lại best cũ) rồi **phản ứng**: đặt lại trí nhớ, hoặc rải lại cả đàn. Ưu: thích ứng nhanh. Nhược: tốn thêm lượt đánh giá; rải lại thì mất thông tin.
  - **Giữ đa dạng suốt quá trình**: hạt đẩy nhau, "charged swarm" (hạt mang điện quay quanh lõi). Ưu: luôn sẵn sàng. Nhược: kém tinh chỉnh hơn.
  - **Nhiều đàn** đặt ở nhiều đỉnh, có quy tắc loại trừ để các đàn không tranh cùng đỉnh. Hiệu quả khi đỉnh thấp có thể bất ngờ trở thành cao nhất. Nhược: phức tạp, nhiều tham số.
- Say: *Memories become stale when the function changes. One can detect the change by re-evaluating old bests and then reset or re-scatter the swarm, keep diversity all the time with repelling or charged particles, or use several swarms on different peaks. They trade speed of adaptation against extra evaluations and complexity.*

## 7. Làm sao xử lý hàm có nhiễu?

- Cách (Poli 4.3):
  - PSO thường vẫn hiệu quả khi có nhiễu Gauss; có lúc nhiễu còn **giúp tránh** cực tiểu địa phương (Parsopoulos & Vrahatis 2001). Ưu: không cần sửa. Nhược: kết quả best có thể là "may mắn nhờ nhiễu".
  - Đánh giá một nghiệm nhiều lần rồi gộp lại (Pugh et al. 2005): tốt hơn hẳn bản gốc. Nhược: tốn nhiều lượt đánh giá.
- Say: *PSO stays fairly robust to noise, and noise can even help it escape local optima. When it matters, evaluating the same solution several times and averaging gives better results, at the cost of more evaluations.*

## 8. Làm sao kết hợp PSO với phương pháp khác (hybrid)?

- Các ví dụ (Poli 4.4):
  - Chọn lọc như thuật toán tiến hóa: hạt tốt được nhân bản, hạt kém bị loại (Angeline 1998).
  - Tiến hóa luôn tham số χ, φ₁, φ₂ theo chiến lược tiến hóa (Miranda & Fonseca).
  - "Breeding" lai ghép hạt (Løvbjerg 2001): khả quan nhưng không vượt hẳn PSO hay GA.
  - Chuyển PSO sang GA giữa chừng (Robinson et al. 2002): PSO tìm vùng tốt, GA tinh chỉnh; bản PSO-GA tốt nhất.
  - LifeCycle: hạt tự chuyển giữa PSO, GA và leo đồi khi 50 vòng không cải thiện.
  - Chia việc: một số hạt làm tìm kiếm cục bộ (Vesterstrøm): cải thiện bài một cực trị, không cải thiện rõ bài nhiều cực trị.
- Ưu: tận dụng điểm mạnh từng phương pháp (PSO khám phá vùng, phương pháp khác tinh chỉnh).
- Nhược: thêm tham số và quyết định thiết kế; kết quả không đồng đều giữa các bài.
- Liên hệ: bài pin mặt trời (Alshareef 2019) cũng là hybrid PSO + perturb-and-observe.
- Say: *Hybrids borrow selection, breeding or mutation from evolutionary algorithms, or switch between PSO and another method. A typical finding is that PSO is good at locating the best region and the other method at refining it. The downside is more design choices, and improvements are not consistent across problems.*

## 9. Làm sao bỏ được việc chỉnh tham số (PSO tự thích nghi)?

- Cách (Poli 4.4, 7.4): Clerc thích nghi cùng lúc χ, số hạt và số hàng xóm (TRIBES): hạt kém tự xóa, hạt tốt sinh bản sao, cấu trúc đàn tự đổi.
- Ưu: không phải chỉnh theo từng bài.
- Nhược: tác giả tổng quan nói các sơ đồ tự thích nghi "would be very high" về số lượt đánh giá; chưa rõ có đạt được hiệu quả, dễ dùng và đơn giản cùng lúc không.
- Say: *Self-adapting schemes such as Clerc's TRIBES change the population and neighbourhoods during the run, so no tuning is needed. The review warns that such schemes can need very many evaluations, and a truly parameter-free PSO is still an open goal.*

## 10. Có cần vận tốc không? (bare-bones PSO)

- Cách (Poli 4.6): Kennedy (2003) bỏ vận tốc, lấy vị trí mới theo phân phối Gauss với tâm (pbest + gbest)/2 và độ lệch |pbest − gbest|. Sau đó dùng phân phối Lévy (đuôi dày hơn).
- Ưu: đơn giản hơn; giúp hiểu vai trò của chuyển động. Bản Lévy với α = 1.4 tái tạo được hành vi PSO chuẩn.
- Nhược: bản Gauss kém hiệu quả ở một số bài. Bài giải thích PSO thật có "đuôi dày" (thỉnh thoảng nhảy xa), giúp thoát vị trí kém.
- Liên hệ bài 1995: bản kéo về điểm giữa pbest và gbest thì hội tụ về đó dù không phải tối ưu; bản bare-bones vẫn giữ ngẫu nhiên nên khác.
- Say: *Bare-bones PSO drops the velocity and samples the new position around the midpoint of pbest and gbest. It is simpler and works on some problems, but the Gaussian version is weaker on others; the occasional long jumps of real PSO, its fat tails, seem to help it leave poor regions.*

## 11. Hạt ra khỏi miền tìm kiếm thì xử lý thế nào?

- Cách (Poli 7.2): không đánh giá hạt đó; kéo về biên; khởi tạo lại. Tác giả nói còn tranh cãi, chưa biết cách nào tốt nhất.
- Ưu/nhược:
  - Kéo về biên (nhóm dùng): đơn giản, không tốn lượt; nhưng hạt dồn ở biên (5.12 trong ví dụ 5 hạt) và có thể thiên lệch nếu tối ưu nằm ở biên.
  - Không đánh giá: hạt tự bay về nhờ lực kéo; nhưng mất lượt hoặc vòng.
  - Khởi tạo lại: thêm đa dạng; nhưng mất thông tin.
- Say: *The review lists three options with no agreed winner: skip evaluating the particle, move it to the boundary, or re-initialise it. We clip to the boundary because it is simple, which is why some particles sit at 5.12 in our example.*

## 12. Làm sao khởi tạo và tránh "thiên lệch về gốc tọa độ"?

- Bài (Poli 7.1): có tranh cãi về việc PSO dễ hơn khi tối ưu ở gần gốc, và xu hướng hội tụ vào vùng khởi tạo nếu vùng này nhỏ hơn miền tìm kiếm.
- Cách kiểm tra: dịch hàm để tối ưu lệch tâm; khởi tạo ở một vùng không chứa tối ưu.
- Ưu: phép thử công bằng hơn. Nhược: thêm thí nghiệm.
- Liên hệ nhóm: cả Sphere và Rastrigin của nhóm có tối ưu đúng ở tâm, đây là giới hạn đã ghi.
- Say: *Poli et al. mention a possible bias towards optima near the origin and towards the initialisation region. The fair test is to shift the function or initialise away from the optimum. Both our functions have their optimum at the centre, so we list this as a limitation.*

## 13. Đàn chậm lại khi gần tối ưu thì sao?

- Bài (Poli 7.1): đàn có thể chậm lại khi tiến tới tối ưu từ một phía, di chuyển như một khối dọc theo gradient; các sơ đồ đa dạng (Sect. 4.5) chỉ giảm được một phần.
- Cách: giữ đa dạng; kết hợp tìm kiếm cục bộ ở cuối; dùng ω thấp dần để tinh chỉnh.
- Say: *The swarm can slow down when it approaches an optimum from one side and moves as one body. Diversity schemes only partly help; switching to a local method or lowering ω at the end are common remedies.*

## 14. Làm sao phân tích PSO bằng lý thuyết?

- Cách (Poli 5): đơn giản hóa thành **một hạt, một chiều, không ngẫu nhiên, trạng thái đình trệ** (pbest, gbest cố định), rồi phân tích trị riêng của hệ tuyến tính (Ozcan & Mohan; Clerc & Kennedy; van den Bergh; Trelea). Kết quả: φ > 4 thì dao động lớn dần, φ < 4 thì dao động bị chặn; điều kiện hội tụ cho ω, c; hạt bị hút về trung bình có trọng số của pbest và gbest.
- Ưu: cho công thức chọn tham số (ví dụ χ), giải thích vì sao cần hãm.
- Nhược: giả định rất mạnh; PSO thật có nhiều hạt tương tác, có trí nhớ thay đổi, có ngẫu nhiên và phụ thuộc hàm mục tiêu, nên kết luận "tend to be approximate" và cần kiểm chứng bằng thực nghiệm. Van den Bergh chỉ ra hạt có thể hội tụ về điểm không phải tối ưu.
- Say: *Theory simplifies PSO to one particle in one dimension, without randomness and with fixed attractors, then studies the eigenvalues of a linear system. That gave rules such as the constriction factor, but the assumptions are strong, so the conclusions are approximate and must be checked empirically; one analysis even shows a particle can converge to a non-optimal point.*

## 15. Làm sao so sánh PSO với thuật toán khác cho công bằng?

- K&E 1995: so với backprop (số epoch, độ chính xác) và với GA trên Schaffer f6 (số lượt đánh giá để đạt một mức).
- Poli Sect. 5 (mô hình thực thi được): thay vì chỉ thử trên hàm chuẩn, Langdon & Poli **tiến hóa ra các bài toán** làm lộ rõ khác biệt giữa PSO và DE, CMA-ES, Newton–Raphson; tìm được bài PSO thắng và bài PSO thua.
- Ưu/nhược:
  - So theo số lượt đánh giá (như K&E với GA, và nhóm): công bằng về chi phí; nhưng bỏ qua thời gian chạy.
  - Bộ hàm chuẩn: dễ tái lập; nhưng có thể vô tình chọn hàm hợp với một thuật toán.
  - Tiến hóa bài toán: cho biết khi nào thuật toán thắng hoặc thua; nhưng bài toán sinh ra có thể không giống bài thực tế.
- Say: *Kennedy and Eberhart compared against backpropagation and against a genetic algorithm by the number of evaluations, which is also our criterion. Poli and colleagues went further and evolved test problems that maximise the difference between optimisers, revealing cases where PSO wins and where it loses. Equal evaluation budgets are fair on cost but ignore run time.*

## 16. (Bài 1995) Làm sao giữ đàn không đi theo một hướng cố định?

- Tác giả (tr. 1943–1944): khớp vận tốc với hàng xóm làm đàn nhanh chóng đi một hướng duy nhất, nên thêm **craziness** (thay đổi ngẫu nhiên vận tốc). Sau đó dùng "roost" và cornfield vector (mục tiêu cần tìm) thì không còn cần craziness.
- Ưu (craziness): trông sống động. Nhược: biến động "wholly artificial", không phục vụ tối ưu.
- Ưu (mục tiêu + trí nhớ): chuyển động có ý nghĩa, đàn tự tìm tới đích.
- Say: *In the first simulation, velocity matching made the flock settle on one direction, so they added random "craziness". Once agents were attracted to remembered good positions, the randomness was no longer needed, because the search itself kept the swarm moving.*

## 17. (Bài 1995) Làm sao chọn hằng số 2?

- Tác giả (tr. 1946): để ngỏ ba hướng: có giá trị tối ưu không, có nên tiến hóa cho từng bài, hay suy ra từ hiểu biết về bài toán.
- Về sau: lý thuyết co (Clerc) cho cách chọn có cơ sở; tham số tiến hóa (Miranda & Fonseca); thích nghi (Clerc).
- Ưu/nhược: hằng số cố định thì đơn giản nhưng không hãm được tốc độ; tiến hóa hoặc thích nghi thì linh hoạt nhưng tốn lượt và phức tạp.
- Say: *The authors left it open: a fixed constant, one evolved per problem, or one derived from knowledge of the problem. Later work did all three: constriction theory gives a principled value, and evolutionary or adaptive schemes tune it during the run at extra cost.*
