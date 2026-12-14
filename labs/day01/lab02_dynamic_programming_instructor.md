# LAB 02 — Banking Technology Investment Optimization | Instructor Guide

**Modül:** M02 — Dynamic Programming Foundations & State Modeling  
**Notebook:** `lab02_dynamic_programming.ipynb`  
**Süre:** 80 dakika (25 teori/modeling + 40 Guided Hands-On + 15 Engineering Discussion).

## 1. Business Scenario ve öğrenme hedefleri

Bir bankanın teknoloji yönetimi, 10 milyon TRY yatırım bütçesi ile altı aday projeden bir portföy oluşturacaktır. Her proje bütün olarak seçilir veya seçilmez; cost ve business value score değerleri sentetiktir.

Katılımcıların hedefi:
- Optimization problem'ini state, transition, base case ve constraint ile modellemek.
- Optimal substructure ve overlapping subproblems kavramlarını açıklamak.
- Brute Force, Greedy, Memoization ve Tabulation yaklaşımlarını karşılaştırmak.
- DP Table'dan optimal proje seçimini yeniden oluşturmak.
- State space ve pseudo-polynomial complexity etkilerini değerlendirmek.

## 2. Teori ve Mathematical Modeling — 25 dk

| Süre | İçerik |
|---:|---|
| 5 dk | Business Scenario, objective function ve budget constraint |
| 7 dk | 0/1 Knapsack, state, transition, base case |
| 7 dk | Optimal substructure, overlapping subproblems, Memoization ve Tabulation |
| 6 dk | Brute Force, Greedy sınırlılığı ve reconstruction |

Her proje için x_i ∈ {0,1}, cost c_i pozitif integer, value v_i negatif olmayan integer kabul edilir. Amaç Σ v_i x_i değerini maksimize etmek; constraint Σ c_i x_i ≤ B. Cost birimi 1 milyon TRY, budget B=10. Score toplamsaldır, parasal ROI değildir. Projeler bağımsız kabul edilir; dependency, minimum harcama zorunluluğu, risk, likidite ve çok dönemli planlama kapsam dışıdır.

**State:** DP[i,b], ilk i proje ile b bütçede maksimum toplam value.  
**Base case:** DP[0,b]=0 ve DP[i,0]=0 (cost'lar pozitif).  
**Transition:** cost > b ise Skip; aksi durumda max(DP[i−1,b], v_i + DP[i−1,b−c_i]).  
Önceki satır kullanımı bir projenin yalnızca bir defa seçilmesini sağlar. Aynı satırı yanlış kullanmak unbounded knapsack davranışına yol açabilir.

Optimal substructure: optimal portföyün Take veya Skip kararından kalan alt problem optimal çözülmelidir. Overlapping subproblems: farklı karar yolları aynı (i,b) state'ine gelebilir; Memoization tekrar hesaplamayı önler. Tabulation tüm state'leri bottom-up doldurur.

## 3. Guided Hands-On — 40 dk

Notebook'u temiz kernel ile sırayla çalıştırın. Katılımcılara implementasyonu baştan yazdırmak yerine state ve karar adımlarını yorumlatın.

| Süre | Notebook bölümü | Instructor Action |
|---:|---|---|
| 5 dk | 1–2 | Dataset ve budget constraint'i tanıtın; score'un gerçek ROI olmadığını açıklayın. |
| 6 dk | 3–4 | 64 subset'i ve Greedy counterexample'ı gösterin. |
| 8 dk | 5–6 | Memoization cache sonuçlarını ve DP Table doldurma sırasını inceleyin. |
| 7 dk | 7–8 | Reconstruction ve heatmap üzerinde Take/Skip kararlarını takip edin. |
| 8 dk | 9 | Budget sensitivity ve project count deneylerini çalıştırın. |
| 6 dk | 10–12 | Assertion, edge case ve complexity tablosunu yorumlayın. |

### Baseline — Expected Results

| Kontrol | Beklenen |
|---|---|
| Proje sayısı | 6 |
| Budget | 10 milyon TRY |
| Brute Force subset sayısı | 64 |
| Optimal value (Brute Force / Memoization / Tabulation) | 23 |
| Optimal projeler | P02, P03 |
| Optimal cost | 10 milyon TRY |
| Kalan budget | 0 |
| Greedy projeler (ratio) | P01, P04 |
| Greedy value | 22 |
| Optimality gap (score farkı) | 1 |
| DP Table boyutu | 7 × 11 = 77 cells |

Greedy, P01'i ratio=2,5 ile ilk seçer; kalan 4 bütçede P04'ü alır (15+7=22). P02 ve P03 birlikte 23 sağlar. Fractional Knapsack için ratio sıralaması farklı bir problem altında optimal olabilir, 0/1 Knapsack için garanti vermez.

Heatmap'te sütunlar budget, satırlar değerlendirilen proje sayısıdır. Turuncu çizgiyi son state (6,10) üzerinden geriye takip edin. Take kararı bütçeyi azaltır; Skip kararı bütçeyi korur. Equal-value tie durumunda Skip seçilir; başka bir optimal portföy de bulunabilir.

### Controlled Experiments

**EXP-01 — Budget sensitivity:** Projeleri sabit tutun, budget 0–16 aralığında optimal ve Greedy value'yu karşılaştırın. Optimal value bütçe arttıkça azalmaz; integer seçim nedeniyle basamaklıdır. Greedy için monotonluk veya optimality garantisi yoktur.

**EXP-02 — Project count:** Budget=10 iken 6, 10, 14 proje için Brute Force subset sayılarını (64, 1.024, 16.384) ve DP Table cell sayılarını (77, 121, 165) karşılaştırın. Memoization cache misses yalnızca ziyaret edilen unique state'leri, table cells tüm oluşturulan state'leri temsil eder. Bu sayılar doğrudan runtime veya memory ölçümü değildir; deneyde süre karşılaştırması yerine büyüme davranışı gösterilir.

**OPTIONAL:** Section 1'de budget değerini 5 veya 15 yapıp tüm Notebook'u çalıştırın. Genel doğrulama ve sabit baseline assertion'ları farklı bütçeleri birbirinden bağımsız kontrol eder.

## 4. Engineering Discussion — 15 dk

- **5 dk — Algorithm Selection:** Brute Force küçük problemde independent correctness oracle; Greedy hızlı heuristic; DP discrete budget ve additive objective altında exact çözüm sağlar. Tie durumunda value ve feasibility karşılaştırılır, tek bir seçim sırası zorunlu tutulmaz.
- **5 dk — Complexity:** Brute Force burada her subset'in toplamını yeniden hesapladığı için O(n·2^n) time; Top-Down ve Bottom-Up DP O(n·B) time. Memoization cache ve recursive call stack, Tabulation O(n·B) table alanı kullanır. Reconstruction O(n). Value-only 1D DP O(B) alanla mümkün olsa da reconstruction ek bilgi ister; bu LAB'da 2D Table tercih edilir.
- **5 dk — Production Limitations:** Bütçeyi doğrudan kuruş gibi çok küçük birimle ifade etmek state space'i aşırı büyütebilir. Pseudo-polynomial, input'un bit uzunluğuna değil B'nin sayısal büyüklüğüne bağlıdır. Discretization çözümü etkileyebilir. Gerçek projelerde bağımlılık, belirsiz fayda ve risk için farklı modeller gerekebilir; sentetik score finansal tavsiye değildir.

## 5. Instructor Verification

- Restart Kernel and Run All ile bütün hücreleri doğrulayın.
- Baseline optimal value 23, Greedy value 22, 7 × 11 DP Table beklenir.
- 0–16 budget, empty input, overweight ve tie doğrulamalarının tamamı geçmelidir.
- Heatmap ve budget sensitivity görsellerini Local ve Docker ortamlarında kontrol edin.
- Ders provasında 25/40/15 dakika planına uyumu değerlendirin.
