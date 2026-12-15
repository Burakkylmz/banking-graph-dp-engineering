# LAB 10 — Advanced Graph DP & Performance Engineering | Instructor Guide

## 1. Learning objectives & adaptive delivery

Katılımcı functional graph üzerinde cycle discovery ve reverse tree state propagation gerçekleştirebilmeli, eşdeğer algoritmalar için güvenli benchmark tasarlayabilmeli, weighted tree path için cumulative DP state ve LCA kullanabilmeli, farklı initial cost'lu multi-source DAG DP çözümünü bağımsız referanslarla doğrulayabilmelidir.

Training Plan v2.2 M10: örnek 100 dk (25 dk modeling, 60 dk guided hands-on, 15 dk engineering discussion). Sınıf süresi materyal sınırı değildir.

| Priority | Notebook section | Instructor flow |
|---|---|---|
| Core L3–L4 | 1–4 | Functional graph, peeling, cycle state, reverse tree propagation, oracle ve topology experiment |
| Core L4 | 5–7 | Tek benchmark: linear DP vs repeated walks, correctness prerequisite, ayrı timing/memory, state count |
| Extended L3–L4 | 8–9 | Weighted tree cumulative DP, LCA, direct path oracle ve edge repricing |
| Extended L3–L4 | 10–11 | Multi-source DAG, signed edge, source-to-source relaxation, winning source/path, offset reference |
| Optional | 12–13 | Binary lifting, distributed processing discussion |

Core önceliklidir; Extended materyal tam ve çalıştırılabilir olarak teslim edilir. Sınıf provasında katılımcının state'i tahmin etmesi, parametre değişikliği yapması ve sonucu doğrulaması değerlendirilir.

## 2. Core — Functional graph & cycle + tree DP

Business scenario: synthetic deterministic transaction processing state routing. Her state tam bir successor'a sahiptir (outdegree=1). Model gerçek transaction route, müşteri verisi veya finansal risk içermez. Bir başlangıçtan ilk tekrar oluşana kadar görülen distinct vertex sayısı objective'tir. Her weak component bir directed cycle ve ona yönelen reverse in-tree'lerden oluşur.

Baseline successor: [1,2,0,1,3,3,6,6,7,8]. Cycles: 0→1→2→0 ve 6→6. 4 ve 5, 3'e; 9, 8 ve 7 üzerinden 6'ya yönelir.

1. Reverse adjacency ve indegree oluştur; indegree=0 node'ları queue ile peel et. Kalan node'lar cycle vertex'leridir.
2. Her cycle'ı successor yönünde bir kez dolaş; L=cycle length, id=min cycle node. Her cycle vertex için (count,distance,length,id)=(L,0,L,id).
3. Bütün cycle vertex'leri reverse traversal seed olarak kullan. Atanmamış predecessor u için count[u]=1+count[successor[u]], distance[u]=1+distance[successor[u]], length/id aynıdır. Atanmış vertex tekrar işlenmez.

| Vertex | Count | Cycle distance | Cycle length | Cycle ID |
|---:|---:|---:|---:|---:|
| 0 | 3 | 0 | 3 | 0 |
| 1 | 3 | 0 | 3 | 0 |
| 2 | 3 | 0 | 3 | 0 |
| 3 | 4 | 1 | 3 | 0 |
| 4 | 5 | 2 | 3 | 0 |
| 5 | 5 | 2 | 3 | 0 |
| 6 | 1 | 0 | 1 | 6 |
| 7 | 2 | 1 | 1 | 6 |
| 8 | 3 | 2 | 1 | 6 |
| 9 | 4 | 3 | 1 | 6 |

Independent oracle her başlangıçtan visited-index dictionary ile ilk tekrarın yerini bulur. Count=len(seen), distance=seen[repeated], length=count-distance. Cycle ID tekrar eden suffix'teki minimum node'dur. DP recurrence'ı veya peel order'ı kullanmaz.

Controlled experiment: 2→0 yerine 2→6. İlk cycle yok olur ve bütün node'lar 6 cycle'ına ulaşır. Expected counts [4,3,2,4,5,5,1,2,3,4]. Boundary: empty graph, self-loop, one cycle, chain→self-loop, disconnected self-loops ve iki cycle. General directed graph için multiple successor nedeniyle aynı recurrence yeterli değildir. Recursive DFS yerine iterative queue kullanılması bu modelde uzun chain için stack riskini kaldırır.

## 3. Core — Performance Engineering

Tek benchmark family seçildi: n vertex'li chain sonunda length-2 cycle. Functional DP ve repeated-walk oracle aynı n adet (count,distance,length,id) output üretir; comparison eşdeğerdir. LAB 07 dense/sparse/pruning deneyi tekrarlanmaz. Bu seçim functional graph'ın worst-case quadratic repeated traversal maliyetini doğrudan gösterir. Input generation ve correctness check ölçüm dışında. Linear DP'nin reverse adjacency, cycle list ve output üretimi timing içindedir; oracle'nın visited-index dictionary ve output üretimi de dahildir.

| Vertices (= edges) | Output states (each) | DP seed + propagated states | Repeated-walk visits |
|---:|---:|---:|---:|
| 100 | 100 | 100 | 5,051 |
| 400 | 400 | 400 | 80,201 |
| 1200 | 1200 | 1200 | 720,601 |

Repeated-walk visits = sum distinct counts = n(n+1)/2+1. Bunlar analitik sayımlar ve assertion ile doğrulanacak beklenen değerlerdir, ölçülmüş runtime değildir. DP state assignment count tüm edge inspection/CPU operation sayısı değildir. Her iki yöntemin peak auxiliary/output memory order'ı O(n) olsa da constant factor farklı olabilir; linear time çözümün daha az RAM kullanması zorunlu değildir.

Timing: timeit.repeat 3 tekrar, number=1, median ms. Memory: ayrı tracemalloc run, input önceden oluşturulur, output peak okunana kadar tutulur; KiB=bytes/1024. Input allocation, interpreter başlangıcı, bütün process RSS ve native allocations kapsam dışı. Tracing aktifken timing yapılmaz. CPU, Python ve dependency sürümleri kaydedilmelidir. Küçük ölçümlerde noise ve warm-up etkisi vardır; üç tekrar sınıf demonstrasyonudur, production SLA kanıtı değildir. 100/400/1200 seçimi güvenli aday workload'dur; runtime verification sonrasında gerekirse ayarlanır.

| Algorithm | Time | Extra space including output |
|---|---|---|
| Linear functional DP | O(V) | O(V) |
| Repeated walk | O(V²) worst case | O(V) |

Soru: n dört kat artınca repeated-walk visit count nasıl değişiyor? Runtime aynı katsayıyla artmak zorunda mı? Daha hızlı çözüm neden daha yüksek peak allocation gösterebilir?

## 4. Extended — Tree DP + LCA

Ayrı model: synthetic bank service hierarchy. R root; weighted undirected tree ve non-negative link costs. Edge'ler R–A:4, R–B:6, A–C:2, A–D:3, B–E:5, E–F:1. Graph doğrulamasından sonra iterative DFS parent, depth ve cumulative root cost state üretir. D[R]=0; D[v]=D[parent[v]]+w(parent[v],v).

Parent climbing önce depth'i eşitler, sonra iki vertex'i ortak ancestor'a taşır. LCA root path'lerde ortak prefix'in son vertex'idir. Path cost = D[u]+D[v]−2D[LCA(u,v)]. LCA tek başına DP değildir; cumulative aggregate state ile birleşir.

| Pair | LCA | Expected cost |
|---|---|---:|
| C,D | A | 5 |
| C,F | R | 18 |
| A,D | A | 3 |
| E,F | E | 1 |
| D,D | D | 0 |

All 49 ordered pairs NetworkX weighted path length ile doğrulanır. Controlled experiment: R–B cost 6→2; C–F cost 18→14. Baseline tree korunur. Görselde D root cost ve yeşil C→F path'i inceleyin. Tree validation/preprocessing O(V), parent climbing O(height), path aggregate lookup O(1) LCA bilindikten sonra; storage O(V). Non-tree graph veya dynamic edge update için farklı yaklaşım gerekir.

Optional binary lifting: levels[k][v]=2^k ancestor, levels[0]=parent. Root kendi parent'ıdır. Depth gap bitleriyle yükselt, büyükten küçüğe farklı ancestor seviyelerini dene. O(V log V) preprocessing/space, O(log V) query. Tüm pair'ler parent climbing sonucu ile karşılaştırılır. Weighted state aynı kalır; LCA hızlandırma ayrı bir trade-off'tur.

## 5. Extended — Multi-Source DAG DP

Ayrı model: synthetic processing cost graph. Vertices S1,S2,X,Y,T,U; U isolated. Edge costs: S1→S2 −4, S1→X 4, S2→X 2, S2→Y 4, X→Y −1, X→T 0, Y→T 1. Signed edge cost additive adjustment'tır; negatif süre veya gerçek ödeme değildir. Source initial cost S1=5, S2=3; diğerleri +∞. Topological order NetworkX'ten, relaxation Pure Python.

D[v]=min(I[v], min(D[u]+w(u,v) for u→v)). Başka source'tan S2'ye cost 1 gelirse initial cost 3 güncellenir. Strict improvement ile parent ve winning source taşınır; tie'da mevcut optimal state korunur. Unreachable: +∞, None source, empty path. DAG'da signed edge mümkündür; Dijkstra ile aynı yöntem değildir.

| Vertex | Expected best | Winning source (baseline) |
|---|---:|---|
| S1 | 5 | S1 |
| S2 | 1 | S1 |
| X | 3 | S1 |
| Y | 2 | S1 |
| T | 3 | S1 |
| U | +∞ | None |

T'ye X→T veya X→Y→T aynı cost ile ulaşılabilir. Oracle her source için NetworkX Bellman-Ford path length, source initial offset ve minimum kullanır; source/path cost ayrı doğrulanır. Tied optimal source/path tek bir rota ile zorlanmaz.

| S1 initial | S2 initial | Expected T cost | Expected winning source |
|---:|---:|---:|---|
| 5 | 3 | 3 | S1 |
| 5 | 1 | 3 | S1 veya S2 (eşit) |
| 5 | 0 | 2 | S2 |

Empty source set ile tüm vertex unreachable. DAG topological sort cyclic input'u reddeder. Time O(V+E) (topological sort dahil), state O(V), graph O(V+E). Bellman-Ford reference maliyeti benchmark dışıdır.

## 6. Instructor verification & scope boundaries

- Notebook schema, clean kernel, functional fixtures, cycle membership/state oracle, changed topology ve benchmark correctness prerequisite.
- Üç figure: functional graph (cycle/branch label ve self-loop), separate runtime/memory axes, weighted tree LCA path.
- Tree all-pairs, changed weight, binary lifting; multi-source initial cost değişimleri, tie, unreachable, signed edges ve source-to-source improvement.
- Hedef Python 3.14 locked environment ve Docker clean-kernel execution ayrı kaydedilir.
- Benchmark repeatability ve güvenli limits gözden geçirilir; teorik state counts ile gerçek ölçüm ayrılır.
- Distributed graph processing yalnız kavramsal: partition, network communication, skew ve data locality. LAB tek process çalışır, distributed framework veya gerçek banking system geliştirmez.

Expected sonuçlar runtime sonucu değildir. Eğitim provası, technical verification ve repository integration ayrı quality gate'lerdir.
