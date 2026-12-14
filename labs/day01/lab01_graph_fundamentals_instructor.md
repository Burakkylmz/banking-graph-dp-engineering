# LAB 01 — Banking Transaction Network Modeling | Instructor Guide

**Modül:** M01 — Graph Data Structures & Engineering Fundamentals  
**Notebook:** `lab01_graph_fundamentals.ipynb`  
**Süre:** 80 dakika (25 teori/modeling + 40 Guided Hands-On + 15 Engineering Discussion).

## 1. Business Scenario ve öğrenme hedefleri

Bir bankanın sentetik transfer kayıtları üzerinden hesaplar arası bağlantıları inceleyen bir ekip, doğrudan ve dolaylı ilişkileri sorgulamak için uygun bir graph representation seçmelidir. Amaç fraud tespiti değil, network modelleme ve algoritma seçimidir.

Eğitim sonunda katılımcı:
- Transaction-level kayıtları Weighted Directed Graph olarak modelleyebilmeli.
- Adjacency List ve Adjacency Matrix üzerinde lookup, neighbor query ve traversal maliyetlerini açıklayabilmeli.
- BFS ile hop distance, DFS ile reachability hesaplayabilmeli.
- Vertex count ve density değişiminin memory ve runtime üzerindeki etkisini ölçüp yorumlayabilmeli.

## 2. Teori ve Mathematical Modeling — 25 dk

| Süre | İçerik |
|---:|---|
| 5 dk | Business Scenario, vertex, directed edge, weight, neighbor ve path |
| 5 dk | Weighted/unweighted, directed/undirected, cyclic/acyclic, in-degree/out-degree |
| 8 dk | Adjacency List ve Matrix, density, Big O |
| 7 dk | BFS Queue, DFS Stack, Visited Set ve hop distance |

Graph G=(V,E) olarak tanımlanır. V sentetik hesaplar, E pozitif transfer ilişkileridir. Weight w(u,v), aynı yönlü source-target çiftindeki transferlerin kuruş cinsinden toplamıdır. Ters yönlü transfer ayrı edge'dir. Transaction count ile edge count farklıdır. İşlem yapmayan hesaplar vertex olarak tutulur. Model self-loop içermez; matrix'teki 0 edge yokluğu anlamına gelir. Sıfır veya negatif weight içeren başka bir model için ayrı presence representation gerekebilir.

Directed, self-loop içermeyen graph için density = |E| / (|V|(|V|-1)). Baseline ağ cyclic'tir (B → D → F → B), ancak G → H bileşeni ve I isolated vertex'i de bulunur. Bileşenler weak connectivity bağlamında ayrıdır; SCC kavramı LAB 09'da işlenecektir. BFS minimum edge sayısını hesaplar, weighted minimum cost'u hesaplamaz. DFS order komşu sırasına bağlıdır; reachability kümesi değişmez.

## 3. Guided Hands-On — 40 dk

Notebook'u temiz kernel ile sırayla çalıştırın. Katılımcılara kodu baştan yazdırmayın; input, çıktı ve temel algoritma adımlarını inceletin.

| Süre | Notebook bölümü | Instructor Action |
|---:|---|---|
| 5 dk | 1–2 | 9 transferin neden 8 edge oluşturduğunu sorun; duplicate aggregation gösterin. |
| 8 dk | 3–4 | Dictionary ve NumPy matrix'i karşılaştırın; A→B lookup, A neighbor, B degree sorgularını yürütün. |
| 5 dk | 5 | Graph yönlerini, B-D-F cycle'ını, G-H bağlantısını ve I hesabını işaret edin. |
| 7 dk | 6–8 | BFS queue ile hop katmanlarını ve DFS stack ile discovery order'ı açıklayın; hop görselini inceleyin. |
| 5 dk | 9 | Bağımsız NetworkX referansı, aggregate weight, isolated ve disconnected davranışını doğrulayın. |
| 10 dk | 10–11 | Önce tahmin alın, sonra workload'ları çalıştırıp runtime ve memory sonuçlarını yorumlayın. |

### Baseline — Expected Results

| Kontrol | Beklenen |
|---|---|
| Vertex / transaction / edge | 9 / 9 / 8 |
| Toplam weight | 425.000 kuruş |
| A → B weight | 125.000 kuruş |
| Density | 8/72 ≈ 0,1111 |
| A outgoing neighbors | B, C |
| B in-degree / out-degree | 2 / 1 |
| BFS order (A) | A, B, C, D, E, F |
| Hop distance | A:0, B:1, C:1, D:2, E:2, F:3 |
| En fazla 2 hop (source hariç) | B, C, D, E |
| DFS order (A, mevcut input sırası) | A, B, D, F, C, E |
| A'dan erişilemeyenler | G, H, I |
| G reachability | G, H |
| I reachability | I |

BFS/DFS sırasının farklı olabileceğini, doğrulamada traversal order yerine hop distance ve reachability kullanıldığını vurgulayın.

### Controlled Experiments

- **EXP-01 — Vertex count:** 100 vertex / 5 outgoing edge ile 500 vertex / 25 outgoing edge'i karşılaştırın; density yaklaşık %5, graph boyutu artarken matrix kapasitesinin nasıl değiştiğini tahmin edin.
- **EXP-02 — Density:** 100 vertex için outgoing edge sayısını 5'ten 25'e çıkarın; vertex sayısı değişmezken matrix payload ve list maliyetini karşılaştırın.
- **OPTIONAL — Traversal sensitivity:** Section 6'da source değerini G veya I, max_hops değerini 1 ya da 3 yapın; Section 6–9'u tekrar çalıştırın. Referans kontrolleri seçilen source'a uyarlanır. I için source hariç reachable set boştur.

Workload'lar sabit seed 42 ile üretilir; duplicate edge ve self-loop yoktur. Aynı workload iki representation'a da verilir. Lookup ve neighbor süreleri V adet query içeren batch'in medyan süresidir (tek query süresi değildir); warm-up sonrası beş tekrar, veri üretimi ve çizim ölçüm dışında. Build ölçümü aggregated edge input'tan başlar. Memory ölçümü ayrı yapılır; tracemalloc peak Python tarafından izlenen tahsisleri temsil eder, process RSS değildir ve NumPy native tahsislerinin tamamını garanti etmez. Matrix payload (nbytes) yalnızca elemanların boyutudur. Donanımdan bağımsız kesin süre veya hız sıralaması beklenmez.

## 4. Engineering Discussion — 15 dk

- **5 dk — Representation Selection:** Dictionary tabanlı Adjacency List, beklenen O(1) edge lookup, O(out-degree) neighbor enumeration ve O(V+E) storage sunar; Matrix O(1) lookup, O(V) row scan ve O(V²) storage gerektirir. Dense array'in sabit maliyeti ve memory locality avantaj sağlayabilir; Python dictionary overhead'i vardır.
- **5 dk — Scalability:** 1 milyon vertex için int64 dense matrix 10^12 eleman × 8 byte = 8 TB decimal payload gerektirir. Gerçek allocation yapmayın. Sparse ilişkilerde adjacency list daha makul başlangıçtır; Python object overhead, CSR ve distributed yaklaşımlar ayrı değerlendirilir. Graph database ve distributed implementation kapsam dışıdır.
- **5 dk — Algorithm Selection:** BFS unweighted shortest hop, DFS reachability için uygundur; adjacency list üzerinde worst-case O(V+E). DFS bu implementasyonda visited-on-pop kullanır; tekrar stack'e eklemeler nedeniyle auxiliary stack worst-case O(E) olabilir. BFS auxiliary O(V). Matrix traversal row scan ile worst-case O(V²). Transfer ağı tek başına gerçek money flow kanıtı veya fraud skoru değildir.

## 5. Instructor Verification

- Notebook'u Restart Kernel and Run All ile doğrulayın; Section 9 assertion'ları geçmelidir.
- Section 10'da 3 workload × 2 representation = 6 satır ve equivalence assertion'ları beklenir. Timing ve traced memory değerleri değişkendir.
- Local ve Docker kernel'de çalıştırın; iki görselin okunabilirliğini ve notebook save işlemini kontrol edin.
- Ders provası 25/40/15 dakika bütçesine göre yapılmalıdır. Optional deney süre kalırsa uygulanır.
