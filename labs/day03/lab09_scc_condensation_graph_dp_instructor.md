# LAB 09 — Cyclic Graphs, SCC & Condensation Graph DP | Instructor Guide

## 1. Learning objectives ve delivery plan

Katılımcı strong ve weak connectivity farkını açıklayabilmeli, Kosaraju ile SCC çıkarabilmeli, condensation graph'ı oluşturup DAG DP ile component-level objective çözebilmeli ve sonuçları bağımsız oracle ile doğrulayabilmelidir. Tarjan, reachability ve exposure aggregation ilişkisini de inceleyebilmelidir.

Training Plan v2.2 M09: 75 dk örnek sınıf akışı (20 dk modeling, 45 dk guided hands-on, 10 dk discussion). Bu değerler esnektir; Extended içerik aynı kalite standardına sahiptir.

| Priority | Notebook section | Instructor flow |
|---|---|---|
| Core L3–L4 | 1–3 | Directed connectivity, DFS finish order, transpose, maximal SCC |
| Core L4 | 4–6 | Compression, DAG invariant, component weight, recurrence, path reconstruction, graph visualization |
| Core L3–L4 | 7, 9, 11 | Independent oracle, topology değişikliği ve boundary validation |
| Extended L3 | 8 | Component reachability, exposure aggregation ve double counting |
| Extended L2 | 10–11 | Tarjan index, lowlink, active stack, SCC root ve cross-check |
| Optional | 9, 12 | Yeni edge değişikliği ve engineering discussion |

Core path objective için component weight tanımı gerekli olduğundan temel aggregation §4'te işlenir; ayrıntılı downstream exposure analizi Extended §8'dedir. Core önce; Extended yetişmezse tamamlanmış Notebook ve bu guide bağımsız çalışma olarak teslim edilir. Teslimat öğrenme kazanımı garantisi değildir.

## 2. Business scenario & mathematical model

Sentetik AML transaction network: A–H hesapları vertex, gözlenen transfer ilişkisi directed edge. Edge, zaman sırasını, transfer tutarını veya fraud olasılığını temsil etmez. Exposure, hesabın bağımsız sentetik TRY tutarıdır; her hesap yalnız bir kez sayılır. Gerçek müşteri verisi kullanılmaz.

| Account | A | B | C | D | E | F | G | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Exposure (TRY) | 100 | 120 | 80 | 200 | 150 | 90 | 220 | 50 |

Strong connectivity: u→v ve v→u directed path'leri mevcut. SCC bu özellikte maximal vertex kümesidir. Weak connectivity: edge yönleri yok sayıldığında aynı connected component. H izole; singleton SCC için self-loop zorunlu değildir (length-zero path).

SCC, cyclic transaction ilişkilerini araştırmak için aday analitik yapıdır; tek başına fraud, suç, müşteri riski veya AML alarmı değildir.

## 3. Core — Kosaraju & SCC compression

1. Original graph üzerinde DFS, her node'un bütün descendant ziyaretleri bittikten sonra finish list'e eklenmesi.
2. Transpose: bütün edge yönlerini ters çevirin.
3. Reverse finish order ile transpose DFS başlatın; her yeni DFS bir SCC verir.

Condensation graph, SCC'leri tek vertex yapar. Eğer bu component graph'ta directed cycle olsaydı cycle üzerindeki bütün component'ler birbirine karşılıklı erişilebilir olurdu; bu maximal SCC tanımıyla çelişir. Dolayısıyla condensation bir DAG'dır. Component ID olarak en küçük account ID seçilir; bu ID risk sıralaması değildir. Internal edge'ler silinir; aynı SCC çifti arasındaki bağlantılar set ile tekilleştirilir. Her distinct account exposure bir kez toplanır.

### Baseline — Expected results

| Metric | Expected |
|---|---|
| Original vertices / edges | 8 / 10 |
| Weak components | 2 |
| SCC partition | {A,B,C}, {D,E}, {F}, {G}, {H} |
| Condensation vertices / edges | 5 / 4 |
| Component edges | A→D, A→G, D→F, G→F |
| Component weights A,D,F,G,H | 300, 350, 90, 220, 50 |
| Total exposure | 1,010 TRY |

C→D ve C→E aynı component bağlantısına dönüşür. Original graph ile condensation graph görsellerinde aynı renk SCC üyeliğini gösterir; yeşil edge'ler optimum component path'i vurgular.

## 4. Core — Component-level DAG DP

Objective: condensation DAG üzerinde herhangi bir component'ten başlayıp bir directed path boyunca ziyaret edilen component'lerin toplam exposure'unu maksimize et. Bu bir component-level objective'dir; path üzerindeki hesapların tek simple account-level path ile ziyaret edildiğini iddia etmez.

```text
w(C) = sum(exposure[v] for v in members(C))
DP[C] = w(C) + max(0, max(DP[P] for P in Pred(C)))
Answer = max_C DP[C]
```

Her component başlangıç olabilir; DP başlangıç değeri w(C). Kahn topological ordering ile predecessor tamamlanmadan successor işlenmez. Relaxation candidate = DP[u]+w(v). Strict iyileşmede parent güncellenir. Tie durumunda geçerli optimum yeterlidir. Empty graph için 0 ve boş path. Model non-negative account exposure varsayar.

| Component | Weight | Expected DP |
|---|---:|---:|
| A | 300 | 300 |
| D | 350 | 650 |
| G | 220 | 520 |
| F | 90 | 740 |
| H | 50 | 50 |

Optimal path A→D→F, 740 TRY. Alternatif A→G→F, 610 TRY. Tüm exposure 1,010 TRY; optimum path toplamı bununla aynı olmak zorunda değildir. Bu tutar beklenen kayıp, transfer hacmi veya fraud score değildir.

## 5. Correctness & controlled experiments

NetworkX SCC partition'ı component ID/order'dan bağımsız set olarak karşılaştırılır. NetworkX condensation mapping'i projected edge ve component weight doğrulamasında kullanılır. Küçük DAG'da her source-target simple path ve singleton adayları enumerate edilerek her endpoint DP optimumu kontrol edilir; parent path edge feasibility, uniqueness ve objective ayrıca doğrulanır. Topological order invariant kontrol edilir. Oracle production algoritması değildir.

| Scenario | SCC | Condensation edges | Maximum path exposure |
|---|---:|---:|---:|
| Baseline | 5 | 4 | 740 |
| Remove C→A | 7 | 6 | 740 |
| Add F→A | 2 | 0 | 960 |

İlk değişiklik A,B,C'yi singleton SCC'lere ayırır; ikincisi A–G hesaplarını bir SCC'de birleştirir, H izole kalır. Toplam exposure değişmez. Katılımcı sonuçları çalıştırmadan tahmin eder; bar charts üzerinden karşılaştırır. SCC sayısının değişmesi objective'in her zaman aynı yönde değişeceği anlamına gelmez. Optional: bir edge'i değiştiren ayrı hücre ekleyip validate_model çalıştırın; baseline korunur.

Boundary fixtures: empty graph, isolated zero-weight account, singleton self-loop, single multi-node SCC, zero-weight source ve eşit maksimum path. Tarjan demo aynı partition'larla karşılaştırılır.

## 6. Extended — Component reachability & exposure

Bir component'in dışındaki reachable account'lar downstream SCC üyelerinin union'ıdır. Reachability set kullanır; diamond graph'ta ortak downstream component iki kez toplanmaz. Baseline A'dan D,G,F SCC'leri erişilebilir; 4 dış hesap ve 660 TRY external exposure. A'nın kendi 300 TRY tutarı dahil değildir. Orijinal graph'taki her üye hesabın descendants set'i, kendi component üyeleri çıkarıldıktan sonra aynı dış hesap setiyle eşit olmalıdır.

## 7. Extended — Tarjan Algorithm (L2)

Discovery index ilk ziyaret sırasını, lowlink active DFS stack ile ilişkili en küçük erişilebilir index'i taşır. Unvisited child için recursion sonrası child lowlink, active visited neighbor için discovery index kullanılır. Stack'ten çıkarılmış node'lara giden edge lowlink güncellemez. low[u]==index[u] olduğunda u'ya kadar pop edilen node'lar bir SCC oluşturur. Notebook'taki index/lowlink tablosunu Kosaraju partition ile karşılaştırın. İki yöntemin partition order'ı aynı olmak zorunda değildir.

## 8. Engineering analysis & verification

| Algorithm | Time | Space (graph dahil) |
|---|---|---|
| Kosaraju | O(V+E) | O(V+E), transpose ve DFS stack dahil |
| Tarjan | O(V+E) | O(V+E), index/lowlink/stack dahil |
| Condensation | O(V+E) | O(V+E) |
| Topological DAG DP | O(C+L) | O(C+L) |
| Single-source component reachability | O(C+L) | O(C+L) |

C component count, L distinct component edges. Hash-map/set işlemleri average-case; deterministic display sorting ve oracle maliyetleri hariçtir. Tüm component'ler için reachability traversal O(C(C+L)); account expansion ve NetworkX doğrulaması ayrıca maliyetlidir. Recursive DFS uzun chain'lerde recursion limit riski taşır; production için iterative veya uygun graph engine değerlendirilir. SCC compression reachability'yi korur ancak iç path maliyetini siler; genel weighted shortest path eşdeğerliği garanti edilmez. Temporal order, edge weights, account-level risk ve gerçek AML modelleme kapsam dışıdır.

Instructor verification: hedef Python 3.14 locked environment clean kernel, tüm assertions, two figures (original/condensation graph ve experiment comparison), controlled experiments ve Docker execution çıktıları ayrı incelenir. Bu guide'daki sayılar expected synthetic results; runtime veya eğitim provası sonucu değildir.
