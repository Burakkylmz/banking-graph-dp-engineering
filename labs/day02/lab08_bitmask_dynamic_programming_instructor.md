# LAB 08 — Bitmask DP, Hamiltonian Path & ATM Cash Replenishment | Instructor Guide

## 1. Learning objectives ve delivery plan

Katılımcı, visited set'i bitmask ile temsil edebilmeli; state ve recurrence tasarlayabilmeli; Hamiltonian Path ve TSP objective'lerini ayırabilmeli; exact çözümü permutation oracle ile doğrulayıp heuristic ve exponential complexity trade-off'unu yorumlayabilmelidir.

Training Plan v2.2: M08 için örnek 90 dk (25 dk modeling, 50 dk guided hands-on, 15 dk discussion). Süreler esnek teslimat tahminidir, materyal kapsam sınırı değildir.

| Priority | Notebook section | Instructor flow |
|---|---|---|
| Core L3–L4 | 1–2 | ATM graph, fixed depot, bitwise membership/add/remove |
| Core L4 | 3–5 | State sufficiency, recurrence, computation order, reconstruction, heatmap |
| Core L3–L4 | 6–8 | Nearest Neighbor, exact karşılaştırma, bağımsız permutation oracle |
| Core L3 | 9–10 | Eksik edge, feasible/infeasible Hamiltonian Path, boundary/tie |
| Extended L3–L4 | 11–12 | ATM count, state growth, median runtime ve complexity |
| Optional | 13 | Yeni edge/coordinate deneyi ve bağımsız validation |

Core bölümü tamamlanmadan benchmark'a geçmeyin. Extended bölüm sınıfta yetişmezse katılımcıya Notebook, beklenen sonuçlar ve bağımsız çalışma görevi teslim edilir. Teslim edilen materyal tek başına öğrenme kazanımı değildir.

## 2. Business scenario & assumptions

Tek araç sabit depodan başlar; bütün ATM'ler bir kez ziyaret edilir. Closed tour depoya dönüşü gerektirir; open path gerektirmez. Vertex 0 depo, 1..n ATM. Baseline complete symmetric graph, sentetik grid üzerinde Manhattan distance ile üretilir; birim soyut cost'tur (TRY, km veya dakika değildir). Sparse örnekte yönlü maliyet kullanılır; `None` eksik edge, 0 geçerli maliyettir. Self-loop kullanılmaz.

Model, araç kapasitesi, ATM nakit ihtiyacı, time window, trafik, güvenlik ve multi-vehicle kısıtlarını modellemez. Üretim lojistiği için VRP veya farklı optimization modelleri gerekebilir.

## 3. Core — Bitmask & state modeling

n ATM için n bit gerekir; depo mask'e dahil değildir. Örneğin n=4, mask 0101 = ATM01 ve ATM03. `1 << (v-1)` ilgili bit; AND membership, OR insertion, AND NOT removal. Aynı visited set'e farklı sıra ile ulaşılabilir, ancak future cost son vertex'e bağlı olduğundan yalnız mask yeterli değildir.

```text
D[0,0] = 0
D[M,v] = minimum open-path cost from depot visiting exactly M, ending at v
D[M ∪ {w},w] = min(D[M ∪ {w},w], D[M,v] + c(v,w))
                if w ∉ M and edge (v,w) exists
F = (1 << n) - 1
Hamiltonian Path = min_v D[F,v]
TSP = min_v (D[F,v] + c(v,0))   for existing return edges
```

Infeasible state: dictionary'de bulunmaz; kavramsal değeri +∞. Transition her seferinde yeni bit eklediğinden integer mask kesin büyür. Daha önce ziyaret edilmiş ATM'ye geçilmez. Tüm feasible prefix'lerin en düşük maliyetlisi aynı (M,v) state'inde saklanabilir, çünkü sonraki seçenekler geçmiş ziyaret sırasına değil M ve v'ye bağlıdır. Bu optimal substructure için iş modeli varsayımıdır. Parent state reconstruction mask ve endpoint bilgisini taşır; full mask'teki endpoint seçimi objective'e göre farklı olabilir. Tie durumunda herhangi bir optimum kabul edilir. Boş ATM kümesi için (0,[0]) sözleşmesi uygulanır.

Heatmap'te satır binary mask, sütun endpoint; gri infeasible, mavi finite cost, turuncu çerçeve optimal TSP endpoint'ini gösterir. Hücreye dönüş maliyeti eklenmediğini vurgulayın. Örnek: mask 0101 içinde ATM02 endpoint olamaz. Katılımcıdan bir state transition'ı elle hesaplamasını isteyin.

## 4. Core — Exact vs. heuristic

Nearest Neighbor her adım en ucuz ziyaret edilmemiş komşuyu seçer. Tie ID ile deterministik çözülür. Local greedy seçim global optimum garantilemez. Sparse graph'ta feasible tur olsa da heuristic dead-end'e düşebilir. Bu implementasyon approximation guarantee iddia etmez.

### Baseline — Expected Results

| Metric | Expected |
|---|---:|
| ATM count | 4 |
| Depot dahil vertex | 5 |
| Full mask | 1111 |
| Minimum open Hamiltonian Path cost | 12 |
| Minimum closed TSP cost | 16 |
| Nearest Neighbor closed tour cost | 20 |
| Absolute gap | 4 |
| Relative gap (optimal > 0) | 25% |
| Finite DP state count (initial dahil) | 33 |

Bir optimal tour DEPOT→ATM01→ATM02→ATM04→ATM03→DEPOT, cost 16. Reverse tour da optimumdur. Heuristic tour DEPOT→ATM01→ATM02→ATM03→ATM04→DEPOT, cost 20. Optimum reconstruction farklı tie seçebilir. Grafikte ziyaret sırası oklarla izlenir; koordinat bağlantıları gerçek yol geometrisi değildir.

## 5. Core — Independent validation & sparse graph

Permutation oracle fixed depot ile bütün ATM sıralarını enumerate eder, mevcut edge'lerin maliyetini toplar; closed objective için dönüşü ekler. DP recurrence veya parent tablosunu kullanmaz. Route validation başlangıç, bitiş, tam ve benzersiz ziyaret, edge feasibility ve cost eşitliğini kontrol eder. Tie'da rota birebir eşleşmesi aranmaz.

| Fixture | Open path | Closed tour |
|---|---:|---:|
| Baseline complete graph | 12 | 16 |
| Sparse directed | 7 (0→1→2→3) | +∞ |
| Blocked ATM03 | +∞ | +∞ |
| Depot only | 0 | 0 |
| Single ATM | 3 | 7 |
| Zero-cost tie | 0 | 0 |
| Heuristic dead-end fixture | 4 | 5 |

Sparse örnekte ATM03→DEPOT edge'i yoktur: Hamiltonian Path feasible, TSP infeasible. ATM03'e gelen iki edge'i kaldırınca open path de infeasible olur. Heuristic dead-end fixture'da nearest neighbor 0→1 ile başlar ve ATM02'ye geçemez; 0→2→1→0 cost 5 feasible tour'dur. +∞, model altında feasible çözüm yok demektir; heuristic başarısızlığı tek başına infeasibility kanıtı değildir.

## 6. Extended — Controlled experiments & performance

- ATM count: 4, 6, 8, 10. Coordinate prefix'i aynı deterministik dataset'ten alınır; oracle küçük workload'larda (4,6) çalışır. Daha büyük workload'larda route feasibility ve heuristic upper bound kontrolü, optimumun bağımsız kanıtı değildir.
- Her workload'da exact state sayısı ve objective/gap gözlenir. Tahmin edin, çalıştırın, doğrulayın. 4 ATM'de 33, 6'da 193, 8'de 1025, 10'da 5121 finite state beklenir.
- Runtime: `timeit.repeat`, 3 tekrar, number=1, median ms; cost matrix setup ve oracle ölçüm dışında, DP state/parent üretimi ve reconstruction ölçüm içinde. Heuristic aynı matrix'i kullanır. Bu sınıf içi küçük benchmark istatistiksel kapasite garantisi değildir; donanım ve ortamı kaydedin.
- Optional: ATM koordinatı veya directed edge değiştirin; 6 ATM veya daha küçük input ile bağımsız oracle kullanın. 15/20/25 ATM state tablosu yalnız analitik hesap, gerçek allocation değildir.

## 7. Engineering analysis & production limitations

| Algorithm | Time | Extra space (input matrix hariç) |
|---|---|---|
| Held-Karp | O(n²·2ⁿ) | O(n·2ⁿ) state ve parent |
| Nearest Neighbor | O(n²) | O(n) |
| Permutation oracle | O(n·n!) | O(n) |

Complete graph'ta finite state sayısı 1+n·2^(n−1) (n≥1). Dictionary infeasible state'leri saklamaz, ama mask iteration tüm mask'leri ziyaret eder. State count, byte/RAM değildir; Python object overhead ve cost matrix O(n²) ayrıca değerlendirilir. 100 ATM için bu exact algoritmayı çalıştırmayın: üstel state growth, memory ve runtime nedeniyle uygun değildir. Heuristic, approximation veya solver değerlendirmesi gerekir; her heuristic için kalite garantisi yoktur.

Discussion: (1) Neden (mask,v) yeterli, yalnız mask yetersiz? (2) Time window veya kalan araç kapasitesi eklenirse state nasıl değişir? (3) Hangi objective gap kabul edilebilir? (4) Nearest Neighbor hangi koşulda dead-end olur?

## 8. Instructor verification

- Clean kernel: hedef Python 3.14 ve locked environment ile Notebook'u çalıştırın; assertion sonuçlarını ve gerçek süreleri kaydedin.
- Heatmap: mask ve endpoint label'larını, infeasible gray state'leri ve optimal endpoint çerçevesini kontrol edin.
- Route visualization: iki turun visitation sequence ve cost başlıklarını kontrol edin.
- Deney: state count değerlerini analitik formülle; runtime ölçümünü ilgili ortam çıktılarıyla karşılaştırın. Benchmark sayıları önceden vaat edilmez.
- Docker: aynı source'u mevcut container içinde nbclient ile çalıştırın.
- Eğitim provasında katılımcının state transition tahmini, değişiklik ve doğrulama görevlerini tamamlamasını değerlendirin.

Bu dokümandaki sayılar deterministic fixture için expected values'dur. Runtime, visual inspection, Docker ve teaching rehearsal ayrı quality gate'lerdir. Notebook baseline ve değişiklik sonuçları çalıştırılmadan PASS olarak raporlanmaz.
