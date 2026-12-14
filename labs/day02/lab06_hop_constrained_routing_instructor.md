# LAB 06 — Graph State DP & Hop-Constrained Optimization | Instructor Guide

**Modül:** M06 — Graph State DP & Hop-Constrained Optimization  
**Notebook:** `lab06_hop_constrained_routing.ipynb`  
**Örnek sınıf bütçesi:** 65 dk (20/35/10); esnek teslimat tahmini, materyal kapsam sınırı değildir. Training Plan v2.2.

## 1. Learning objectives ve delivery plan

Katılımcı node-based distance'ın hangi durumda yetersiz olduğunu açıklayabilmeli; Node–Hop state ve layered graph tasarlayabilmeli; exact-hop ile at-most K ayrımını kurabilmeli; state-based reconstruction ve independent oracle ile doğruluğu kontrol edebilmelidir.

| Priority | Notebook | Instructor action |
|---|---|---|
| Core L4 | 1–2 | Business scenario, graph ve node-only counterexample |
| Core L4 / L3 | 3–4 | State, base case, transition, exact/at-most, reconstruction |
| Core L3–L4 | 5–7 | Layered graph, heatmap, bounded walk enumeration |
| Core / Optional | 8 | K=0, unreachable, tie; optional signed cycle |
| Extended L2 | 9–10 | Memoization; Node–Cost resource vs. cost objective |
| Core / Extended | 11–12 | Complexity, state expansion ve production limitations |

Core önce işlenir. Extended örnekler tam çalıştırılabilir; canlı eğitimde yetişmezse bağımsız çalışma için teslim edilir. Katılımcıya önce beklenen state'i hesaplatın, sonra execution ve oracle ile kontrol edin. Materyal teslimi öğrenme kazanımının gerçekleştiği anlamına gelmez.

## 2. Business scenario ve model

Simple directed graph; 6 vertex, 8 edge; fee (kuruş) additive integer. S ödeme kaynağı, T hedef, X izole node, A/B/C sentetik aracı node'lar. Baseline fee pozitif, A↔B cycle maliyeti 3. Hop bir directed edge geçişidir; aracı kurum sayısı değildir. Walk repeated vertex içerebilir, simple path gereksinimi bu modelin parçası değildir. Gerçek ödeme authorization, settlement, liquidity ve tekrar ziyaret yasağı ayrıca modellenmelidir.

| Edge | Fee |
|---|---:|
| S→A | 8 |
| S→B | 1 |
| B→A | 1 |
| A→T | 1 |
| S→T | 15 |
| A→C | 1 |
| C→T | 1 |
| A→B | 2 |

Unconstrained Dijkstra (NetworkX reference): S→B→A→T fee 3, 3 hops. K=2 için bu infeasible. A'ya iki hop ile fee 2, bir hop ile fee 8; yalnızca en ucuz A state'i tutulursa T'ye devam edecek hop kalmaz ve optimum S→A→T (fee 9) kaybedilir. Bu nedenle cost tek başına dominance kriteri değildir; kalan resource da önemlidir.

## 3. Core — State, recurrence ve reconstruction

DP[k,v] = S'den v'ye tam k edge ile minimum walk cost. DP[0,S]=0, DP[0,v≠S]=+∞. Her layer önceki layer'dan hesaplanır:

DP[k,v] = min over (u,v) in E of (DP[k−1,u]+w(u,v)).

No incoming feasible transition ise +∞. Aynı layer içinde update yapılmaz; aksi halde tek pass birden çok hop kullanabilir. Bu nedenle LAB 05'teki in-place Bellman-Ford pass'inden farklıdır. Induction: k-edge walk, k−1-edge prefix ve son edge'den oluşur; optimum prefix'i tutmak yeterlidir, çünkü gelecek feasibility node ve kullanılan hop ile belirlenir. Parent[k,v] bir önceki layer'daki predecessor'dır. Reconstruction k azaltarak sonlanır; repeated original vertex kabul edilir. Tie durumunda strict improvement ile ilk parent, at-most seçiminde en az hop tercih edilir.

| Exact hops k | S | A | B | C | T | X |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | ∞ | 8 | 1 | ∞ | 15 | ∞ |
| 2 | ∞ | 2 | 10 | 9 | 9 | ∞ |
| 3 | ∞ | 11 | 4 | 3 | 3 | ∞ |
| 4 | ∞ | 5 | 13 | 12 | 4 | ∞ |
| 5 | ∞ | 14 | 7 | 6 | 6 | ∞ |

**Worked transition:** DP[2,A]=DP[1,B]+1=2. DP[2,T]=DP[1,A]+1=9. DP[3,T]=min(DP[2,A]+1,DP[2,C]+1,DP[2,S]+15)=3. DP[4,T]=4, ancak at-most 4 sonucu 3'tür. T'den outgoing edge olmadığı için aynı route'u ekstra hop ile doldurmak mümkün değildir.

| Hop cap K | Exact-K fee | At-most-K fee | Selected walk |
|---:|---:|---:|---|
| 0 | ∞ | ∞ | None |
| 1 | 15 | 15 | S→T |
| 2 | 9 | 9 | S→A→T |
| 3 | 3 | 3 | S→B→A→T |
| 4 | 4 | 3 | S→B→A→T |
| 5 | 6 | 3 | S→B→A→T |

At-most K minimumu 0..K üzerinden alınır; monoton nonincreasing, exact-hop cost ise monoton değildir. Infeasible sonuç (∞, None, None). K=0 source'a ulaşma maliyeti 0 ve walk [S]; diğer node'lar unreachable. X her layer'da ∞.

## 4. Layered graph ve visual walkthrough

Original graph cyclic, expanded graph vertex=(k,v), edge=(k,u)→(k+1,v) with weight w. Her edge layer'ı artırdığından DAG. Görsel k=0..3 arası reachable state'leri içerir; inaccessible state'ler heatmap'te gri gösterilir. Her state etiketi d=exact-hop cost. K=2 optimumunu S@0→A@1→T@2 yeşil route üzerinde izleyin; A@2 daha ucuzdur ama T@3'e geçmek cap=2'yi ihlal eder. Orange frame'ler T için exact 2 ve 3 state'lerini karşılaştırır. Parent geçmişi state-specific olmalıdır; tek node parent map yeterli değildir.

## 5. Independent validation & controlled experiments

NetworkX Dijkstra baseline unconstrained oracle; asıl constrained oracle tüm bounded walk'ları enumerate eder. Oracle original edge list'i tarar, DP recurrence veya parent kullanmaz. Bütün k,v state'leri için objective karşılaştırılır; her finite walk başlangıç/target, edge count ve summed cost ile doğrulanır. Unreachable state path=None. Enumeration exponential olabilir, küçük fixture içindir; simple-path enumeration cycle'lı exact-hop model için doğru oracle değildir.

**Core:** K=1,2,3,4,5 karşılaştırmasını yaptırın. K=2 optimumunun neden unconstrained route olmadığını, K=4 exact optimumun at-most optimumdan neden farklı olduğunu açıklatın. Zero-cost cycle ve tie fixture'da t için cost 2, at-most 3 daha az hop olan s→t'yi seçer; exact 2 ile source'a dönmek s→a→s mümkündür.

**Optional signed cycle:** B→A weight 1 yerine −3. A↔B cycle maliyeti −1, S'den reachable ve T'ye çıkış var; unconstrained shortest walk unbounded below. Finite K'da en fazla K edge olduğundan sonlu sayıdaki walk arasından optimum bulunabilir.

| Exact hops | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| Signed fee to T | ∞ | 15 | 9 | −1 | 0 | −2 |

At-most 5 optimum −2, S→B→A→B→A→T. Repeated vertex geçerlidir. Signed örnek gerçek fee, arbitraj veya ödeme fırsatı değildir. Dijkstra signed graph için kullanılmaz. Cycle'ın etkisi K ile sınırlandığından LAB 05'in unbounded-below sonucu burada doğrudan uygulanmaz.

## 6. Extended — Top-Down Memoization

solve(k,v) incoming edges üzerinden recurrence'ı hesaplar. @cache key=(k,v); k=0 base case ve k−1 çağrısı recursion'ı sonlu tutar. İlk solve(3,T) çağrısındaki cache_info ile yalnızca gerekli state'lerin hesaplanabildiğini gösterin. Bütün baseline ve signed state'ler tabulation ile eşit olmalıdır. Worst-case state sayısı aynı; recursion stack O(K+1), Python recursion limit'i nedeniyle büyük K için iterative tabulation tercih edilir. Cache bir graph snapshot'a aittir; graph değişirse yeni closure oluşturulmalıdır.

## 7. Extended — Node–Cost resource state

Önceki modelde fee minimize edilen objective, hop state dimension'dır. Yeni örnekte fee bir budget, hop ise minimize edilen objective. Pozitif integer fee varsayımı ile H[b,v]=tam b harcayarak v'ye minimum hop. H[0,S]=0; diğer state'ler ∞; H[b,v]=min(H[b−w,u]+1) for incoming edge w≤b. b artan sıra ile hesaplanır; zero/negative fee bu basit cost-ordered recurrence için desteklenmez. Bu, LAB 07'nin hop+resource iki boyutlu constraint modelini tekrar etmez; tek resource dimension ve farklı objective gösterir.

| Fee budget | Minimum hops |
|---:|---:|
| 0 | ∞ |
| 3 | 3 |
| 9 | 2 |
| 15 | 1 |

At-most budget için min over b≤B H[b,T]. Independent cross-check: pozitif integer fee ≥1 olduğundan budget B'yi aşmayan walk en fazla B hop içerir; exact-hop DP'nin fee≤cap olan ilk layer'ı aynı sonucu vermelidir. Bu demo reconstruction gerektirmez; state/objective ayrımına odaklanır.

## 8. Complexity, trade-offs ve verification

K+1 layer ve V vertex ile dense state sayısı (K+1)V, state initialization O((K+1)V); K edge scan KE. Toplam O((K+1)V+KE), memory O((K+1)V) distance+parent. Sık kullanılan O(KE) ifadesi initialization maliyetini dışarıda bırakır. At-most K selection O(K+1), reconstruction O(K+1) output. Yalnız objective gerekiyorsa rolling two layers + running minimum O(V) memory; full path için parent geçmişi veya tekrar hesaplama gerekir. Layered graph açıkça materialize edilmek zorunda değildir; görsel yalnız küçük subset. Memoization worst-case benzer time/state, incoming adjacency ve stack maliyeti eklenir. Budget DP O((B+1)V+BE) time, O((B+1)V) space; integer budget büyüdükçe pseudo-polynomial. Bunlar complexity bounds, ölçülmüş speedup değildir.

Clean kernel / Run All ile exact ve at-most tables, all-state oracle, reconstruction, zero-hop/unreachable/tie, signed cycle, memoization ve cost-resource checks geçmelidir. Üç figure (network, layered graph, heatmap) okunabilir olmalıdır. Local locked dependencies, Docker execution ve eğitim provası ayrı doğrulanır. Yeni benchmark, framework veya constraint dimension eklenmez; LAB 07 ve LAB 10 ilgili kapsamı taşır.
