# LAB 03 — Banking Data Pipeline Dependency Optimization | Instructor Guide

**Modül:** M03 — Directed Acyclic Graph & DAG Dynamic Programming  
**Notebook:** `lab03_dag_dependency_optimization.ipynb`  
**Örnek sınıf bütçesi:** 90 dakika (25 teori/modeling + 50 Guided Hands-On + 15 Engineering Discussion); katı sınır değildir. v2.2 Quality-First yaklaşımı.

## 1. Business Scenario ve öğrenme hedefleri

Bir bankanın günlük batch pipeline'ı transaction extraction, validation, risk feature generation, AML indicator preparation, quality checks ve rapor yayınlama adımlarından oluşur. Her task'ın sentetik duration değeri ve tamamlanması gereken predecessor'ları vardır. Amaç dependency'leri doğru modellemek, mümkün olan en erken bitişi hesaplamak ve darboğazları belirlemektir.

Katılımcı:
- Data Pipeline'ı DAG olarak modelleyebilmeli.
- Kahn's Algorithm ile Topological Sort ve Cycle Detection gerçekleştirebilmeli.
- DAG DP ile earliest start/finish, makespan ve bir Critical Path hesaplayabilmeli.
- Dependency değişiklikleri ve downstream impact sonuçlarını yorumlayabilmeli.
- Edge-weighted DAG üzerinde minimum/maximum cost, unreachable state ve path reconstruction hesaplayabilmeli.
- DFS reverse postorder ve path counting recurrence'larını inceleyebilmeli.

## 2. Teori ve Mathematical Modeling — Core


Task duration d(v) pozitif integer dakika, edge u→v ise finish-to-start dependency'dir. Bütün task'ların tamamlanması gerekir; bir task'ın tüm predecessor'ları tamamlanmadan başlamasına izin verilmez. Worker sayısı sınırsız, duration deterministik, transfer/queue delay sıfır ve retry yok kabul edilir. Bu koşullarda earliest execution schedule optimum makespan sağlar; sınırlı worker varsa Critical Path yalnızca bir lower bound olabilir.

Kahn's Algorithm, in-degree=0 olan task'ları Queue'ya alır. Her çıkarılan task successor'larının in-degree değerini azaltır. Bütün vertex'ler işlenemiyorsa graph cycle içerir ve geçerli Topological Order yoktur. Birden fazla Topological Order bulunabilir; sıra gerçek parallel execution timeline değildir.

**State:** ES(v) earliest start, EF(v) earliest finish.  
**Base case:** predecessor olmayan task için ES(v)=0.  
**Transition:** ES(v)=max(EF(u): u∈Pred(v)), EF(v)=ES(v)+d(v).  
**Makespan:** max(EF(v)); boş graph için 0.  
**Reconstruction:** her state için maksimum predecessor finish'i üreten parent tutulur. En geç biten task'tan geriye doğru yürünür. Eşit uzunluklu birden fazla Critical Path olabilir; implementasyon bunlardan birini döndürür.

## 3. Guided Hands-On — Core

Notebook'u temiz kernel ile sırayla çalıştırın; katılımcılara kodu baştan yazdırmayın.

| Notebook bölümü | Instructor Action |
|---|---|
| 1–2 | 7 task ve 7 dependency'yi gösterin; T07'nin iki predecessor'ını açıklayın. |
| 3–4 | Queue üzerinden T01 ve T02'yi işleyin; T03 ve T04'ün ikisinin de hazır olduğunu gösterin. |
| 5–7 | Earliest Schedule tablosunu hesaplayın; Critical Path ve Gantt Chart üzerinde paralel execution'ı inceleyin. |
| 8 | T03 ve T04 hata durumunda downstream impact kümelerini karşılaştırın. |
| 9 | Duration ve yeni dependency senaryolarını çalıştırın; Critical Path değişimini yorumlayın. |
| 10 | Bağımsız reference, cycle rejection ve edge case kontrollerini inceleyin. |

### Baseline — Expected Results

| Task | Duration (dk) | ES | EF |
|---|---:|---:|---:|
| T01 | 10 | 0 | 10 |
| T02 | 5 | 10 | 15 |
| T03 | 15 | 15 | 30 |
| T04 | 20 | 15 | 35 |
| T05 | 12 | 30 | 42 |
| T06 | 8 | 42 | 50 |
| T07 | 5 | 50 | 55 |

- Critical Path: T01 → T02 → T03 → T05 → T06 → T07.
- Makespan: 55 dk; tüm duration'ların toplamı 75 dk. Aradaki 20 dk fark, baseline modeldeki paralel çalışmadan kaynaklanır.
- Alternatif path T01 → T02 → T04 → T07 toplam 40 dk'dır. T04, baseline durumda T07'nin başlangıcını geciktirmeden 15 dk daha sürebilir.
- T03 downstream impact: T05, T06, T07; T04 downstream impact: T07. Bu küme olası dependency etkisini gösterir, gerçek production failure durumunu veya veri bozulmasını kanıtlamaz.

### Controlled Experiments

| Scenario | Makespan (dk) | Critical Path |
|---|---:|---|
| Baseline | 55 | T01 → T02 → T03 → T05 → T06 → T07 |
| EXP-01: T04 duration = 40 | 60 | T01 → T02 → T04 → T07 |
| EXP-02: T04 → T05 dependency | 60 | T01 → T02 → T04 → T05 → T06 → T07 |

EXP-01'de AML task'ı 20 dk uzar ancak makespan yalnızca 5 dk artar. EXP-02'de task duration'ları değişmez; ek dependency T05'in başlamasını 5 dk geciktirir. İki senaryonun toplam süresi eşit olsa da Critical Path farklıdır.

Optional failure demo: T07 → T01 edge'i eklenince cycle oluşur; Kahn's Algorithm bunu reddeder. Notebook validation hücresinde bu durum zaten kontrollü olarak çalıştırılır.

## 4. Quality-First — DAG DP Extensions

| Priority | Section | Learning task |
|---|---|---|
| Core (L3) | 11 | Minimum/maximum edge-cost, signed edge ve path reconstruction; state tablosunu yorumlama |
| Extended (L2) | 12 | DFS reverse postorder, Kahn ile geçerli order karşılaştırması ve cycle rejection |
| Extended (L2) | 13 | Source-to-target path counting ve dependency değişikliği |
| Core / Extended | 14–16 | İlgili uygulamanın bağımsız doğrulaması, complexity ve engineering trade-off |
| Optional | 11–14 | Bir edge cost'u değiştirip yeni optimumu tahmin etme; kaynak veya hedef değişikliği; ek küçük tie örneği |

### Edge-weighted DAG — Core

Pipeline'daki task duration (node ağırlığı) ile lineage route'un soyut edge maliyeti farklı modellerdir. İlkinde tüm dependency'ler tamamlanır; ikincisinde tek path seçilir. Source T01, target T07. State D(v) source'tan v'ye minimum toplam maliyet; base D(source)=0, diğerleri +∞. Reachable predecessor için relaxation: D(v)=min(D(v),D(u)+w(u,v)). Parent ile route reconstruction yapılır; erişilemez hedef için boş path döner. DAG'da topological order nedeniyle negative edge güvenlidir, negative cycle olamaz. Maximum edge cost için bütün edge cost'lar ters işaretlenerek aynı minimum DP uygulanır; reachable optimumun işareti geri çevrilir.

| Scenario | Expected cost | Expected route |
|---|---:|---|
| Minimum baseline | 10 | T01 → T02 → T04 → T07 |
| T03 → T05 cost = -4 | 5 | T01 → T02 → T03 → T05 → T06 → T07 |
| Maximum original cost | 11 | T01 → T02 → T03 → T05 → T06 → T07 |

Katılımcılara önce path maliyetlerini elle toplatın, ardından state tablosunu ve signed-cost graph'ı çalıştırın. Edge cost sentetik bir route score'dur, negatif değer bir credit örneğidir; task duration, gerçek banka maliyeti veya cash flow değildir. Dijkstra'nın non-negative weight koşuluyla karşılaştırın. Bellman-Ford bağımsız referans olarak küçük graph'ta kullanılır; DAG DP yerine genel graph çözümü çalıştırmak zorunlu değildir.

### DFS Topological Sort — Extended

State 0=unvisited, 1=active, 2=finished. Active node'a tekrar ulaşılırsa cycle vardır; reverse postorder yalnızca DAG için geçerlidir. Kahn ve DFS aynı sırayı üretmek zorunda değildir. Her edge için rank(u)<rank(v) kontrol edin. Recursive demo O(V+E) time, O(V) auxiliary state/stack; Python recursion limit nedeniyle derin graph'larda iterative yaklaşım veya Kahn tercih edilebilir.

### Path Counting — Extended

C(source)=1, diğer state'ler 0; her u→v edge için C(v)+=C(u). Source'un kendisine empty path 1 kabul edilir. Baseline T01→T07 count=2; T04→T05 eklenirse 3. T03→T04 count=0. Path enumeration yalnızca küçük oracle içindir, count DP path'leri saklamaz. DAG DP O(V+E) arithmetic operations, O(V) state; büyük count'lar için integer bit complexity ek maliyet oluşturur.

### Bağımsız çalışma

Notebook'u baştan çalıştırın ve varsayılan assertion'ları kontrol edin. Yeni deney için baseline hücrelerini değiştirmek yerine ilgili fonksiyonları yeni bir hücrede çağırın; objective, route geçerliliği ve NetworkX reference sonuçlarını karşılaştırın. Orijinal varsayılan dataset'e bağlı assertions baseline için korunur.

## 5. Engineering Discussion

- **Scheduling:** Topological Sort geçerli dependency order verir; tek başına gerçek scheduling değildir. Critical Path'i kısaltmak makespan'i azaltabilir, ancak paralel path'lerden biri yeni darboğaz olabilir. Sınırlı worker, concurrency quota, network ve storage contention ayrı resource constraints gerektirir.
- **Correctness & Complexity:** Kahn's Algorithm ve DAG DP O(V+E) time; graph storage O(V+E), ek state/queue O(V). NetworkX root-to-sink path enumeration yalnızca küçük sentetik graph için reference olarak kullanılır; path sayısı üstel büyüyebilir. Tie varsa path kimliğine değil toplam duration ve geçerliliğe bakın.
- **Data Lineage:** Dependency graph üzerinden downstream impact analizi, bir upstream task'ın olası etkisini gösterir. Gerçek lineage için dataset/column-level dependency, version, retry ve orchestration metadata gerekir. Graph database veya distributed scheduler implementasyonu bu LAB kapsamında değildir.

## 6. Instructor Verification

- Restart Kernel and Run All ile tüm hücreleri çalıştırın.
- Baseline makespan 55 dk, iki deney için 60 dk beklenir.
- Topological Order dependency'lerle uyumlu olmalı; cycle rejection, disconnected ve empty graph testleri geçmelidir.
- Minimum/maximum cost 10/5/11, path count 2/3, DFS cycle rejection ve unreachable kontrolleri geçmelidir.
- DAG, Gantt Chart ve signed edge-cost graph okunabilir olmalıdır. Local ve Docker execution sonuçlarını ayrı doğrulayın.
- Core konuları önceliklendirin, Extended bölümleri katılımcı temposuna göre çalıştırın. Yetişmeyen içerik için bağımsız çalışma yönlendirmesi sağlayın; canlı kapsamı ayrı kaydedin. 90 dakika operasyonel bütçedir, kalite sınırı değildir.
