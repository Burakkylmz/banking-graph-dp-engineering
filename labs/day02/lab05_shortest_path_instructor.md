# LAB 05 — Shortest Path Algorithms | Instructor Guide

**Modül:** M05 — Shortest Path Algorithms & Algorithm Selection  
**Notebook:** `lab05_shortest_path.ipynb`  
**Örnek sınıf bütçesi:** 65 dk (20/35/10); operasyonel tahmin, materyal kapsam sınırı değildir. Training Plan v2.2.

## 1. Learning objectives ve delivery plan

Katılımcı directed weighted payment network'ü modellemeli; BFS, Dijkstra ve Bellman-Ford arasından graph özelliklerine uygun algoritmayı seçebilmeli; relaxation, priority queue, negative cycle, reconstruction ve erişilemez state'leri açıklayabilmeli; bağımsız referanslarla doğrulama yapabilmelidir.

| Priority | Notebook | Instructor action |
|---|---|---|
| Core L3 | 1–3 | Graph, adjacency, source/target, minimum hop ve path reconstruction |
| Core L4 | 4–5 | Relaxation, tentative/final distance, heap, stale entry, Bellman-Ford pass |
| Core L3–L4 | 6–8 | Negative edge, reachable/remote negative cycle, affected downstream, bağımsız doğrulama |
| Extended L3–L4 | 9 | Fee, latency ve hop objective'lerinin karşılaştırılması |
| Core / Optional | 10 | Fee repricing; optional channel closure |
| Extended L2 | 11 | Multi-source shortest path |
| Core / Extended | 12–13 | Selection, complexity, production limitations ve bağımsız çalışma |

Core önceliklidir. Extended içerik katılımcı temposuna göre yürütülür; yetişmezse çalıştırılabilir materyal olarak teslim edilir. 65 dk katı konu süresi değildir. Öğrenme hedefi Run All değil; tahmin, algoritma seçimi, execution ve correctness gerekçesidir.

## 2. Core — Graph ve objective

G=(V,E) simple directed graph; node ID'leri string; her channel için fee (kuruş cinsinden integer) ve latency (ms cinsinden integer) ayrı additive weight. S gönderici, T hedef, A–D aracı node'lar, U alternatif erişilebilir hedef, X/Y disconnected component. Baseline 9 vertex, 12 edge. B→D→A→B cycle'ı pozitiftir. Baseline data sentetiktir; gerçek fee schedule, FX, liquidity, compliance, cut-off veya settlement süreci değildir.

| Edge | Fee | Latency |
|---|---:|---:|
| S→T | 12 | 30 |
| S→A | 2 | 12 |
| A→B | 2 | 12 |
| B→T | 2 | 12 |
| S→C | 5 | 2 |
| C→T | 4 | 3 |
| C→B | 2 | 7 |
| B→D | 3 | 10 |
| D→A | 1 | 4 |
| S→U | 4 | 8 |
| X→Y, Y→X (each) | 1 | 1 |

State d(v) başlangıç source'tan v'ye minimum toplam maliyet. d(s)=0, diğerleri +∞. Parent array ile optimum route geriye doğru oluşturulur. Unreachable (+∞) ve unbounded below (−∞) için route yoktur. Source kendisine finite path [source], cost 0. Ties için tek bir path kimliği zorunlu değil; objective ve path geçerliliği önemlidir. Fonksiyonlar valid graph ve source'ları varsayar; eğitimsel algoritmalar production input validation API'si değildir.

## 3. Core — BFS ve Dijkstra

BFS queue ve first discovery ile minimum edge count hesaplar: d(v)=d(u)+1. Edge weight'leri dikkate almaz. Equal positive weights durumunda minimum hop aynı zamanda minimum weight'tir. S→T hop optimum 1, fee 12 ve latency 30.

Dijkstra relaxation: candidate=d(u)+w(u,v); daha küçükse distance ve parent güncellenir. Heap en küçük tentative state'i çıkarır. Nonnegative edge koşulu sayesinde güncel minimum distance daha sonra iyileşemez; outdated entry (current != distance[u]) işlenmez. Python heap lazy decrease-key yaklaşımı kullanır; aynı node için birden fazla entry olabilir. Bütün edge'lerin nonnegative olduğu başta kontrol edilir. Multi-source için aynı fonksiyon kullanılır; ayrı algorithm framework gerekmez.

**Worked example:** S çıkarılınca T=12, A=2, C=5, U=4; A çıkarılınca B=4; B çıkarılınca T=6 ve D=7. T=12 entry stale kalır. Minimum fee route S→A→B→T, cost 6. Katılımcıya heap'teki minimumu ve sonraki relaxation'ı tahmin ettirin. Dijkstra ve BFS sonuçlarının farklı olmasını açıklatın.

## 4. Core — Bellman-Ford ve signed weights

Tüm edge'ler en fazla V−1 pass relax edilir. Finite optimum varsa negative cycle içermeyen en iyi walk basit bir path'e indirgenebilir ve en fazla V−1 edge taşır. Bu in-place implementasyonda tek pass birden çok edge boyunca iyileşme taşıyabilir; pass i state'i tam i hop DP değildir. Early stop, hiç iyileşme olmadığında güvenlidir. Pozitif baseline'da Dijkstra ile bütün distance'lar aynı.

C→B weight 2 yerine −5: signed route S→C→B→T, cost 5−5+2=2. B→D→A→B cycle maliyeti 3+1+2=6; bu signed edge tek başına negative cycle oluşturmaz. Dijkstra'nın nonnegative koşulu sağlanmadığı için fonksiyon input'u reddeder. Signed cost yalnızca algoritmik eğitim örneğidir; gerçek bankacılık fiyatlandırması değildir.

### Negative cycle

D→A cost −6 yapılınca B→D→A→B toplamı 3−6+2=−1. Cycle tekrar edildikçe maliyet düşer; affected hedefler için finite shortest walk yoktur. V−1 pass sonrasında hâlâ relax edilebilen reachable edge'lerin target node'ları seed alınır; outgoing reachability ile bütün downstream affected state'ler işaretlenir. A,B,D,T için −∞; S=0, C=5, U=4 finite; X,Y=+∞ unreachable. Negative cycle var diye tüm graph'ın tüm hedeflerini unbounded saymayın.

Disconnected X→Y weight −3 ve Y→X weight 1 toplam −2; S bu bileşene erişemez. Bu yüzden S-source baseline distance'ları korunur. Dijkstra global nonnegative input sözleşmesi nedeniyle bu graph'ı da kabul etmez. Bellman-Ford genel signed graph için uygundur. NetworkX bağımsız oracle olarak kullanılır; affected set bu küçük veri üzerinde cycle membership ve downstream reachability ile kontrol edilir.

## 5. Extended — Objective comparison ve multi-source

| Objective | Expected route | Fee | Latency (ms) | Hops |
|---|---|---:|---:|---:|
| Minimum hops | S→T | 12 | 30 | 1 |
| Minimum fee | S→A→B→T | 6 | 36 | 3 |
| Minimum latency | S→C→T | 9 | 5 | 2 |

Katılımcıya hangi route'un "en iyi" olduğunu sorun: objective ve constraints belirtilmeden tek cevap yoktur. Latency'nin additive/deterministic olması eğitim varsayımıdır; gerçek latency queue, load ve network contention ile değişebilir. Bunlar üç bağımsız shortest path problemidir, multi-objective/Pareto veya SLA-constrained optimum değildir (LAB 06–07).

Multi-source Dijkstra başlangıçta S ve B için d=0 kullanır. T'ye minimum cost 2 ve route B→T. Bu yalnızca alternatif erişim başlangıçları modelidir; gerçek bir ödemenin source'u değiştirilebilir demek değildir. Virtual super-source ile sıfır maliyetli bağlantılara denktir; ekstra node oluşturmaya gerek yoktur.

## 6. Controlled experiments ve expected outputs

| Scenario | Expected |
|---|---|
| Baseline | Hop 1, fee 6, latency 5 |
| C→B = −5 | Fee 2, no negative cycle |
| D→A = −6 (signed graph) | A,B,D,T unbounded below; S,C,U finite |
| X→Y = −3 (baseline) | Reachable distances unchanged |
| S→T fee 4 | Fee 4, direct route |
| B→T removed (optional) | Fee 9, S→C→T |
| Multi-source S,B | T fee 2, B→T |
| Zero edges and equal-cost routes | Cost 2; either valid tie path |
| Singleton | Distance to source 0 |

Fee değişikliğinde eski optimumun neden değiştiğini açıklatın. Channel closure, graph topology etkisini gösterir. Baseline assertions korunur; ek deneyleri yeni hücrede aynı fonksiyonları çağırarak yapın. Cycle ve disconnected case'leri graph üzerinde işaretleyin. Görseller reachable component'i gösterir; X/Y tablolarda ve assertion'larda korunur.

## 7. Engineering trade-offs & complexity

| Algorithm | Selection | Time | Extra space |
|---|---|---|---|
| BFS | Unweighted / equal positive edge weights | O(V+E) | O(V), existing adjacency excluded |
| Dijkstra | Nonnegative weights, binary heap | O((V+E) log(V+1)); simple graph, single/multi-source | O(V+E), lazy heap entries |
| Bellman-Ford | Signed weights; reachable negative cycle propagation | O(VE+V+E) (initialization, extra pass, reachability dahil) | O(V+E), local adjacency included |
| DAG shortest path (LAB 03) | DAG, signed edge allowed | O(V+E) | O(V), graph/order input excluded |

Bellman-Ford in-place relaxation ve early stop worst-case bound'u değiştirmez. Negative cycle seed ve downstream BFS O(V+E). Dijkstra'da heap push sayısı edge relaxation ile sınırlıdır; stale entry overhead'i vardır. Multi-source için en fazla V başlangıç entry'si heap'e eklenir; heap construction O(V), toplam heap push/pop sayısı O(V+E). Simple graph'ta heap size O(V+E), log(V+E+1)=O(log(V+1)). Complexity tabloları ölçülmüş performans benchmark'ı değildir. LAB 10 performans mühendisliğini ayrıca ele alır. DAG shortest path LAB 03'te implement edildi; burada yalnızca algoritma seçimi açısından hatırlatılır.

## 8. Verification & scope boundary

Clean kernel / Run All ile bütün distance map, reference path cost, cycle status, tie ve singleton assertions geçmelidir. NetworkX referansları yalnızca correctness oracle ve görselleştirme amaçlıdır; ana algoritmalar function-first Python'dır. İki figure (negative cycle ve üç objective paneli) okunabilir olmalıdır. Local locked environment ve Docker verification ayrı yapılır. Canlı eğitim provası, tamamlanamayan Core/Extended konuların şeffaf kaydı ve katılımcı readiness check ayrı süreçtir.

Gerçek ödeme ağı paralel channel (multigraph), zamanla değişen weight, capacity, currency, regulatory routing, authorization ve risk constraint içerebilir. Bu LAB simple directed graph ve additive objective öğretir. Negative cycle bir gerçek arbitraj veya finansal işlem fırsatı olarak yorumlanmamalıdır. 
