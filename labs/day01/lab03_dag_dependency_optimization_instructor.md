# LAB 03 — Banking Data Pipeline Dependency Optimization | Instructor Guide

**Modül:** M03 — Directed Acyclic Graph & DAG Dynamic Programming  
**Notebook:** `lab03_dag_dependency_optimization.ipynb`  
**Süre:** 85 dakika (30 teori/modeling + 40 Guided Hands-On + 15 Engineering Discussion).

## 1. Business Scenario ve öğrenme hedefleri

Bir bankanın günlük batch pipeline'ı transaction extraction, validation, risk feature generation, AML indicator preparation, quality checks ve rapor yayınlama adımlarından oluşur. Her task'ın sentetik duration değeri ve tamamlanması gereken predecessor'ları vardır. Amaç dependency'leri doğru modellemek, mümkün olan en erken bitişi hesaplamak ve darboğazları belirlemektir.

Katılımcı:
- Data Pipeline'ı DAG olarak modelleyebilmeli.
- Kahn's Algorithm ile Topological Sort ve Cycle Detection gerçekleştirebilmeli.
- DAG DP ile earliest start/finish, makespan ve bir Critical Path hesaplayabilmeli.
- Dependency değişiklikleri ve downstream impact sonuçlarını yorumlayabilmeli.

## 2. Teori ve Mathematical Modeling — 30 dk

| Süre | İçerik |
|---:|---|
| 7 dk | Business Scenario, directed dependency, DAG, predecessor/successor |
| 8 dk | In-degree, Queue, Kahn's Algorithm, Cycle Detection |
| 10 dk | DAG DP state, transition, Critical Path ve makespan |
| 5 dk | Paralel execution ve downstream impact |

Task duration d(v) pozitif integer dakika, edge u→v ise finish-to-start dependency'dir. Bütün task'ların tamamlanması gerekir; bir task'ın tüm predecessor'ları tamamlanmadan başlamasına izin verilmez. Worker sayısı sınırsız, duration deterministik, transfer/queue delay sıfır ve retry yok kabul edilir. Bu koşullarda earliest execution schedule optimum makespan sağlar; sınırlı worker varsa Critical Path yalnızca bir lower bound olabilir.

Kahn's Algorithm, in-degree=0 olan task'ları Queue'ya alır. Her çıkarılan task successor'larının in-degree değerini azaltır. Bütün vertex'ler işlenemiyorsa graph cycle içerir ve geçerli Topological Order yoktur. Birden fazla Topological Order bulunabilir; sıra gerçek parallel execution timeline değildir.

**State:** ES(v) earliest start, EF(v) earliest finish.  
**Base case:** predecessor olmayan task için ES(v)=0.  
**Transition:** ES(v)=max(EF(u): u∈Pred(v)), EF(v)=ES(v)+d(v).  
**Makespan:** max(EF(v)); boş graph için 0.  
**Reconstruction:** her state için maksimum predecessor finish'i üreten parent tutulur. En geç biten task'tan geriye doğru yürünür. Eşit uzunluklu birden fazla Critical Path olabilir; implementasyon bunlardan birini döndürür.

## 3. Guided Hands-On — 40 dk

Notebook'u temiz kernel ile sırayla çalıştırın; katılımcılara kodu baştan yazdırmayın.

| Süre | Notebook bölümü | Instructor Action |
|---:|---|---|
| 5 dk | 1–2 | 7 task ve 7 dependency'yi gösterin; T07'nin iki predecessor'ını açıklayın. |
| 7 dk | 3–4 | Queue üzerinden T01 ve T02'yi işleyin; T03 ve T04'ün ikisinin de hazır olduğunu gösterin. |
| 8 dk | 5–7 | Earliest Schedule tablosunu hesaplayın; Critical Path ve Gantt Chart üzerinde paralel execution'ı inceleyin. |
| 5 dk | 8 | T03 ve T04 hata durumunda downstream impact kümelerini karşılaştırın. |
| 8 dk | 9 | Duration ve yeni dependency senaryolarını çalıştırın; Critical Path değişimini yorumlayın. |
| 7 dk | 10–12 | Bağımsız reference, cycle rejection, edge case ve complexity tablosunu inceleyin. |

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

## 4. Engineering Discussion — 15 dk

- **5 dk — Scheduling:** Topological Sort geçerli dependency order verir; tek başına gerçek scheduling değildir. Critical Path'i kısaltmak makespan'i azaltabilir, ancak paralel path'lerden biri yeni darboğaz olabilir. Sınırlı worker, concurrency quota, network ve storage contention ayrı resource constraints gerektirir.
- **5 dk — Correctness & Complexity:** Kahn's Algorithm ve DAG DP O(V+E) time; graph storage O(V+E), ek state/queue O(V). NetworkX root-to-sink path enumeration yalnızca küçük sentetik graph için reference olarak kullanılır; path sayısı üstel büyüyebilir. Tie varsa path kimliğine değil toplam duration ve geçerliliğe bakın.
- **5 dk — Data Lineage:** Dependency graph üzerinden downstream impact analizi, bir upstream task'ın olası etkisini gösterir. Gerçek lineage için dataset/column-level dependency, version, retry ve orchestration metadata gerekir. Graph database veya distributed scheduler implementasyonu bu LAB kapsamında değildir.

## 5. Instructor Verification

- Restart Kernel and Run All ile tüm hücreleri çalıştırın.
- Baseline makespan 55 dk, iki deney için 60 dk beklenir.
- Topological Order dependency'lerle uyumlu olmalı; cycle rejection, disconnected ve empty graph testleri geçmelidir.
- DAG ve Gantt Chart okunabilir olmalıdır. Local ve Docker execution sonuçlarını ayrı doğrulayın.
- Eğitim provasında 30/40/15 dakika planına uyumu değerlendirin.
