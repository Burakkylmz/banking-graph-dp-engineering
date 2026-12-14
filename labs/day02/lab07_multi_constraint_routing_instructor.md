# LAB 07 — Multi-Dimensional State DP & Resource-Constrained Paths | Instructor Guide

**Modül:** M07 — Multi-Dimensional State DP & Resource-Constrained Paths  
**Notebook:** `lab07_multi_constraint_routing.ipynb`  
**Örnek sınıf bütçesi:** 95 dk (25/50/20); esnek teslimat tahmini, materyal kapsam sınırı değildir. Training Plan v2.2.

## 1. Learning objectives ve delivery plan

Katılımcı Node–Hop–Risk state tasarlayabilmeli; dense/sparse exact representation ve dominance pruning farkını açıklayabilmeli; at-most optimumun hangi koşullarda korunduğunu bağımsız oracle ile kontrol edebilmeli; yeni constraint dimension'ın memory ve time maliyetini değerlendirebilmelidir.

| Priority | Notebook | Instructor action |
|---|---|---|
| Core L4 | 1–4 | Policy filter, state, recurrence, base case, reconstruction ve heatmap |
| Core L3–L4 | 5–7 | Dominance, Pareto, sparse exact, pruning ve state-count görselleri |
| Core L4 | 8–10 | Independent enumeration, tüm cap çiftleri, budget/policy ve boundary tests |
| Extended L2 | 11 | Latency dimension; mevcut dominance neden yeterli değil? |
| Extended L4 | 12–13 | State explosion, pseudo-polynomial complexity ve engineering trade-offs |

Core önceliklidir. Extended içerik tam çalıştırılabilir; yetişmezse bağımsız çalışma için teslim edilir. 95 dk katı materyal sınırı değildir. Katılımcıya önce feasible state ve dominance kararını tahmin ettirin, sonra execution ve oracle ile doğrulatın.

## 2. Business scenario, assumptions & policy

S ödeme kaynağı, T hedef, A/B/C sentetik aracı node'lar, X izole vertex. Simple directed graph: 6 vertex, 10 channel, 9 policy-allowed edge. Fee integer objective (sentetik minor currency units), risk ayrık nonnegative additive score, latency additive integer ms. Risk gerçek bankacılık PD, EL, kredi veya AML risk modeli değildir. H=4, R=6. Walk repeated vertex içerebilir. Policy yalnız edge-local static boolean; route geçmişine bağlı policy için gerekli geçmiş state'e eklenmelidir.

| Channel | Fee | Risk | Latency | Allowed |
|---|---:|---:|---:|---:|
| S→A | 6 | 2 | 2 | Yes |
| S→B | 1 | 2 | 7 | Yes |
| B→A | 3 | 2 | 5 | Yes |
| A→T | 2 | 1 | 2 | Yes |
| S→C | 4 | 2 | 1 | Yes |
| C→A | 4 | 3 | 1 | Yes |
| C→T | 8 | 1 | 1 | Yes |
| B→T | 8 | 1 | 3 | Yes |
| A→B | 1 | 1 | 1 | Yes |
| S→T | 1 | 0 | 1 | No |

Filter before DP; forbidden edge'in fee düşük olsa da feasible route değildir. Policy-off yalnız sentetik counterfactual; gerçek bir policy'yi devre dışı bırakma önerisi değildir.

## 3. Core — Dense exact state ve recurrence

DP[h,r,v] = S'den v'ye tam h edge ve r risk unit ile minimum toplam fee. DP[0,0,S]=0; diğerleri ∞. Allowed edge (u,v,c,q) için recurrence DP[h,r,v] = min(DP[h−1,r−q,u]+c), q≤r. Risk nonnegative integer olduğu için r>R prefix daha sonra feasible olamaz. h her transition'da artar; cycle olsa bile layered state graph acyclic. Her update bir önceki layer'dan gelir. Induction: optimum walk'ın son edge'i çıkarıldığında aynı prefix state için optimum fee tutmak yeterlidir; future feasibility node ve kaynak tüketimiyle belirlenir.

Dense NumPy array shape=(H+1,R+1,V), ∞ sentinel; küçük integer fee değerleri float64 ile exact temsil edilebilir, production currency için hassasiyet/overflow ayrıca tasarlanır. Python parent dictionary yalnız finite improvements için tutulur. State-based reconstruction her adımda h'yi azaltır. At-most optimum 0≤h≤H ve 0≤r≤R state'leri üzerinden min fee; tie halinde daha az hop, sonra daha az risk. Infeasible (None,∞), walk None.

**Worked transition:** S→A: state (1,2,A), fee 6. S→B→A: (2,4,A), fee 4. İlk state daha az resource, ikinci daha düşük fee; ikisi de gerekli. A→T ile (2,3,T) fee 8 ve (3,5,T) fee 6. Baseline optimum S→B→A→T, fee 6, risk 5, hop 3, latency 14 ms. T için exact-state heatmap bu trade-off'u gösterir.

## 4. Core — Dominance & sparse DP

Aynı vertex v'de a=(h_a,r_a,v,c_a), b=(h_b,r_b,v,c_b). a, b'yi domine eder ancak h_a≤h_b, r_a≤r_b, c_a≤c_b ve en az biri strict ise. Training Plan örneğinde A=(hop 2,risk 3,cost 10), B=(3,5,15), C=(3,4,8); A dominates B, A ve C incomparable. Farklı vertex'lerde bu kıyas geçerli değildir.

**Proof sketch:** b'den başlayan herhangi bir feasible suffix aynı statik edge/policy seçenekleriyle a'dan da izlenebilir. Additive resource ve aynı suffix nedeniyle a'nın toplam hop/risk/fee değeri b'den fazla olmaz; at-most bütçe altında b'yi saklamak optimum değer için gerekli değildir. Exact-hop veya exact-risk hedefi, path-history policy, simple path requirement veya ek unmodeled constraint varsa bu kanıt uygulanmaz. Örneğin latency budget eklenirse latency de dominance karşılaştırmasına dahil edilmelidir.

Sparse exact layer dictionary (r,v)→fee, yalnız reachable state'ler; same exact state için strict fee improvement. Dominance pruning seçeneğinde previous retained label'lar expand edilir, adaylar exact state bazında merge edilir, her layer'da vertex ve risk sıralı taranır. Aynı vertex'teki önceki hop layer label'ları ve mevcut layer'da daha düşük riskli retained label'lar kontrol edilir. Daha sonra gelen label önceki daha düşük hop veya riskli label'ı domine edemez; eşit state merge edilmiştir. Bu nedenle eski parent'lar silinmez. Retained labels ve parent history reconstruction için yeterli. Pruned dictionary bütün exact states'i saklamaz.

A vertex için (1,2,fee 6) ve (2,4,fee 4) nondominated; (2,5,fee 8) ve (3,5,fee 10) dominated. Pareto scatter fee/risk düzleminde hop annotation gösterir; dominance üç metric üzerinden hesaplanır, 2D projeksiyon tek başına yeterli değildir.

## 5. Expected baseline results & state count

| H | R | Minimum fee | Walk |
|---:|---:|---:|---|
| 4 | 6 | 6 | S→B→A→T |
| 2 | 3 | 8 | S→A→T |
| 2 | 2 | ∞ | None |
| 3 | 3 | 8 | S→A→T |
| 3 | 5 | 6 | S→B→A→T |
| 4 | 4 | 8 | S→A→T |

| Hop layer | Dense slots | Exact sparse labels | Retained labels |
|---:|---:|---:|---:|
| 0 | 42 | 1 | 1 |
| 1 | 42 | 3 | 3 |
| 2 | 42 | 4 | 2 |
| 3 | 42 | 6 | 1 |
| 4 | 42 | 2 | 0 |
| Total | 210 | 16 | 7 |

Dense 210 slots, finite exact 16; 194 infeasible slots. Exact sparse stores 16 finite labels; pruning retains 7 (9 fewer than exact, 56.25% reduction in stored labels). Dense numeric array buffer 1680 bytes, excludes parent map and overhead. Sparse Python dictionary/tuple overhead differs; these counts do NOT demonstrate 56.25% RAM or runtime savings. Per-layer candidate counts are after exact-state merge and before pruning; not identical to full sparse layer sizes when earlier pruning prevents expansions.

## 6. Independent correctness validation & experiments

Independent enumeration lists every bounded walk directly using allowed edges; no DP recurrence or dominance. Baseline 19 walks including zero-hop prefix; 16 exact states. Oracle minimum grouped by (h,r,v). Dense finite map and sparse exact map must match the oracle, all reconstructed walks must match endpoint, hop, risk and fee. For every vertex, h=0..4, r=0..6 (210 queries), pruned and dense at-most fees must equal direct oracle minimum. Retained labels must match the nondominated exact labels for this fixture. Exact-state equality is deliberately NOT asserted for pruned representation.

Core: vary H/R using table; policy counterfactual allows direct S→T fee 1 (risk 0, hop 1) vs enforced policy fee 6. X unreachable, source zero-hop cost 0. Tiny fixture with zero-risk/zero-fee cycle and equal-state paths verifies zero budget, strict tie handling, bounded repeated walks and dominance with equal fee/risk but fewer hops. Optional: modify edge fixture or budget in separate cell; recompute models and oracle. Enumeration is exponential in hop cap and branching; small teaching fixture only.

## 7. Extended — Latency dimension

A further discrete latency budget T would require DP[h,r,t,v] with transition subtracting risk and latency increments. Baseline pruned labels cannot be reused for this extra constraint unless dominance also accounts for latency. Here original independent bounded walks are filtered by latency only as a small runnable demonstration; no 4D dense implementation.

| Latency cap | Expected fee | Selected walk |
|---:|---:|---|
| 1 ms | ∞ | None |
| 3 ms | 12 | S→C→T |
| 4 ms | 8 | S→A→T |
| 14 ms | 6 | S→B→A→T |

Example at A: S→B→A costs 4, risk 4, hops 2, latency 12; S→C→A costs 8, risk 5, hops 2, latency 2, dominated in three metrics but potentially useful when latency is considered. A strict latency budget can change the best route. State dimension choices must follow actual constraints. H=4,R=6,T=14,V=6: 210 dense slots become 3150 slots with latency.

## 8. Engineering trade-offs & complexity

Dense initialization/state storage O((H+1)(R+1)V); H layers each scan R+1 risk indices and E allowed edges, total O((H+1)(R+1)V+H(R+1)E). Pseudo-polynomial in numeric H and R; doubling a resource budget can grow state counts even if input encoding grows only logarithmically. Extra dimension multiplies by T+1. Rolling layers save value-only memory, full reconstruction needs trace history or recomputation. Do not allocate the illustrative large 4D arrays.

Sparse exact: Q = inspected outgoing transitions over reachable previous-layer labels; L = total exact finite labels; dictionary operations expected O(1). Time O(H+V+E+Q+L), memory O(H+V+E+L) including adjacency, history and layer counts. H accounts for empty-layer iterations and the counts table. Pruned: P = total distinct candidate labels over generated layers before pruning (after exact merge), Q = inspected transitions in pruned search. Sorting bounded by O(P log(P+1)), naive same-vertex history scans bounded by O(P²); time O(H+V+E+Q+P log(P+1)+P²), memory O(H+V+E+P). This deliberately simple pruning may be slower than dense/sparse exact on some workloads. Retained label count is not a bound on total generated transitions or observed speedup. Query extraction scans supplied state map O(L) or O(retained labels); reconstruction O(H+1) output. Complexity table excludes oracle and visualization. For scalable search, indexing/Pareto skyline data structures or alternative resource-constrained algorithms may help, but no framework or production optimization is implemented here.

## 9. Verification & scope boundary

Four figures: policy graph, target heatmap, per-layer state counts, vertex A Pareto projection. Clean kernel / Run All, independent reference assertions and visual review required. Local locked environment and Docker execution are separate gates. Classroom rehearsal and learner readiness checks remain separate. Real payment constraints can include non-additive risks, capacity, regulatory history, multigraph channels, dynamic latency, liquidity and authorization. This fixture is not a production routing or financial risk system.
