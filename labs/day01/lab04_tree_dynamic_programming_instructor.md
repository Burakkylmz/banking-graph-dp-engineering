# LAB 04 — Tree Dynamic Programming | Instructor Guide

**Modül:** M04 — Tree Dynamic Programming, Hierarchical Risk Aggregation & Rerooting DP  
**Notebook:** `lab04_tree_dynamic_programming.ipynb`  
**Örnek sınıf bütçesi:** 95 dk (25/55/15); operasyonel tahmin, materyal derinliğine sınır değildir. Training Plan v2.2.

## 1. Learning objectives ve delivery plan

Katılımcılar tree'yi root ederek traversal order oluşturabilmeli; subtree state ile kredi riski toplulaştırabilmeli; rerooting recurrence ile bütün merkez adaylarını değerlendirebilmeli; diameter, MIS ve dependency-constrained knapsack problemlerini modelleyip doğrulayabilmelidir.

| Priority | Notebook | Instructor action |
|---|---|---|
| Core L3–L4 | 1–4 | Root, children, preorder/reverse preorder; exact risk numerators, double counting ve independent oracle |
| Core L4 | 5–6 | Subtree size/downward distance, top-down transition, root tie, BFS oracle ve ek branch |
| Extended L3 | 7–9 | Diameter ve MIS state'leri, reconstruction, chain/star/singleton doğrulaması |
| Extended L3–L4 | 10–13 | Tree knapsack exact-cost state, sibling merge, reconstruction, bağımsız subset oracle |
| Core / Extended | 14–16 | İlgili complexity ve sınırlar; optional bağımsız deney |

Core sırasıyla işlenir. Extended materyal aynı kalite standardını karşılar; sınıfta tamamlanamazsa katılımcılar beklenen sonuçları kullanarak sonradan çalışır. Canlı kapsam ayrı kaydedilir. Sadece Run All yapmak Guided Hands-On değildir: önce state veya sonuç tahmini alın, sonra hesaplayıp doğrulayın.

## 2. Core — Rooted tree & hierarchical credit risk aggregation

Model connected simple undirected tree olarak girilir ve belirlenen root üzerinden yönlendirilir. Risk hiyerarşisinde root BANK ve leaf portföyler ayrık kabul edilir. Root veya duplicate vertex, self-loop, duplicate edge, edge count, cycle ve connectivity kontrolleri bulunmaktadır. Empty tree desteklenmez; singleton tree geçerlidir. Reverse preorder child'ları parent'tan önce işler (geçerli bottom-up order; canonical DFS postorder ile aynı sıra olmak zorunda değildir).

EAD integer TRY; PD ve LGD basis points (10,000 bps = %100). State S(u)=(EAD toplamı, EAD×PD_bps toplamı, EAD×PD_bps×LGD_bps toplamı, leaf count). Leaf state doğrudan kayıttan, internal state child toplamından elde edilir. EL=üçüncü bileşen/10^8; exposure-weighted PD (%)=ikinci bileşen/EAD/100. EAD sıfırsa weighted PD undefined (None). Yuvarlama state içinde değil gösterimde yapılır; sentetik model gerçek düzenleyici hesaplama veya risk engine değildir. Bir müşteri birden fazla leaf'te tekrar ediyorsa doğru tree topology tek başına double counting'i çözmez.

| Portfolio | EAD (TRY) | PD (%) | LGD (%) | EL (TRY) |
|---|---:|---:|---:|---:|
| LARGE | 4,000,000 | 2 | 40 | 32,000 |
| SME | 2,500,000 | 4 | 45 | 45,000 |
| LOANS | 2,000,000 | 3 | 50 | 30,000 |
| CARDS | 1,500,000 | 5 | 60 | 45,000 |
| BANK | 10,000,000 | 3.15 (weighted) | — | 152,000 |

Root state = (10000000, 3150000000, 15200000000000, 4).
CORP exposure 6.5M, EL 77,000; RETAIL exposure 3.5M, EL 75,000. Tüm subtree state'lerini toplamak bu örnekte her leaf'i üç kez sayar: 30M EAD ve 456,000 EL; hiyerarşi derinliği farklı olduğunda katsayı eşit olmak zorunda değildir.

**Experiment:** SME PD 400→600 bps: EL +22,500, weighted PD 3.65%; diğer leaf'ler değişmez. RETAIL'e 500,000 TRY, PD 300, LGD 4000 bps NEW leaf: EAD 10.5M, EL 158,000, leaf count 5. Root toplamı bağımsız leaf oracle, her subtree NetworkX descendants ile kontrol edilir. Invalid tree ve zero exposure kontrolleri incelenir.

## 3. Core — Rerooting DP

Risk hiyerarşisi yeniden köklendirilmez. Ayrı unweighted network topology üzerinde node merkezini seçiyoruz; hop distance latency, şube lokasyonu veya gerçek maliyet değildir.

Bottom-up: Size(u)=1+ΣSize(v); Down(u)=Σ(Down(v)+Size(v)). İlk root için Cost(root)=Down(root). Top-down: Cost(v)=Cost(u)+N−2Size(v). Parent'tan child'a root geçince child subtree'deki Size(v) node 1 adım yaklaşır, diğerleri 1 adım uzaklaşır. Her edge her pass'te sabit sayıda işlenir; O(V+E) time ve O(V) state.

| Node | A | B | C | D | E | F | G | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Sum of hops | 14 | 16 | 14 | 22 | 22 | 16 | 22 | 22 |

A ve C optimal, tie geçerlidir. Bu objective graph median (minimum toplam mesafe) problemidir; graph center (minimum maksimum mesafe) ile aynı objective değildir. B için Cost(B)=14+8−2×3=16. C için Cost(C)=14+8−2×4=14. BFS'i her root için ayrı çalıştırmak O(V²) tree time; rerooting iki pass ile bütün adayları hesaplar. Bu fark complexity'dir, ölçülmüş speedup değildir.

**Experiment:** H→I ile branch'i uzatın, merkez değişimini tahmin edin. Başlangıç root'u G seçildiğinde bütün Cost değerleri aynı olmalıdır. Optional weighted modelde her edge'in w ağırlığı sabit, toplamsal ve nonnegative distance olarak tanımlanır; transition Cost(v)=Cost(u)+w(u,v)(N−2Size(v)). Bu extension burada ayrı implementasyon değildir.

## 4. Extended — Tree Diameter

Depth(u) en uzun downward branch uzunluğu (edge sayısı), leaf=0. Her u için en uzun iki child branch tutulur; bunların toplamı u üzerinden geçen en uzun path. Yalnızca iki maksimumu saklamak high-degree node'da sort maliyetini engeller. Endpoint state ile diameter'ın iki ucu bulunur; unique path'in görüntülenmesi için NetworkX shortest_path kullanılır, DP length/endpoint sonucu bağımsız all-pairs BFS ile doğrulanır. Singleton length=0; empty tree root_tree tarafından reddedilir.

Baseline diameter=5 edge (ör. D–B–A–C–F–G); tie varsa farklı endpoint çifti doğru olabilir. Chain (5 nodes) 4, star (5 nodes) 2, singleton 0. O(V+E) time, O(V) state; genel cyclic graph için bu recurrence geçerli değildir.

## 5. Extended — Maximum Independent Set

Take(u)=1+ΣSkip(v); Skip(u)=Σmax(Take(v),Skip(v)); root objective=max(Take,Skip). Leaf take=1, skip=0. Top-down reconstruction'da parent seçiliyse child zorunlu skip; aksi durumda daha büyük state seçilir, tie skip. Bu bir adjacency constraint örneğidir, şube kapatma veya operasyon kararı değildir.

Baseline optimum 5 node (ör. A,D,E,G,H); seçilen küme değişebilir, objective ve bağımsızlık değişmemeli. Chain=3, star=4, singleton=1. Exhaustive subsets ile bağımsız optimum doğrulanır; O(V+E) time ve O(V) state. Genel graph MIS problemi farklıdır.

## 6. Extended — Tree Knapsack

Sentetik teknoloji yatırımları: R core data platform, A risk pipeline, B payment analytics, A1 risk feature, A2 risk monitoring, B1 payment quality. Cost pozitif ayrık integer, value toplamsal ve nonnegative; child seçimi parent seçimini zorunlu kılar. Boş portföy feasible, root seçilmeyebilir. Bu model bağımsız 0/1 knapsack değildir.

F(u,b)=u seçilmişken subtree içinde tam b cost ile en yüksek value. Base F(u,c_u)=v_u, diğerleri −∞. Bir child v için G_v(0)=0 (bütün child subtree skip), G_v(k)=F(v,k) for k>0. Fresh merge tablosu ile F_new(b)=max_{0≤k≤b}(F_old(b−k)+G_v(k)). Aynı child tekrar kullanılamaz. Kökten at-most B için max(0,max_b F(root,b)) alınır. Her child merge için seçilen k saklanır; reconstruction child'ları ters merge sırasıyla izler. Aynı objective değerinde herhangi bir geçerli optimum kabul edilir.

| Project | Parent | Cost | Value |
|---|---|---:|---:|
| R | — | 2 | 3 |
| A | R | 3 | 6 |
| B | R | 2 | 5 |
| A1 | A | 2 | 7 |
| A2 | A | 3 | 8 |
| B1 | B | 2 | 6 |

**Worked merge (B=9):** Root base F(R,2)=3. A subtree için F(A,3)=6, F(A,5)=13, F(A,6)=14, F(A,8)=21. B subtree için F(B,2)=5, F(B,4)=11. A merge sonrası root cost 7 için value=16 (R+A+A1); B merge sırasında k=2 ile root cost 9, value=21. k=4 ile önceki bütçe 5 ve value 9 olduğundan toplam 20. Katılımcıya önce k adaylarını hesaplatın; ardından notebook allocation tablosu ve state heatmap ile doğrulayın. Root ve child infeasible hücrelerinin 0 değil −∞ olduğunu vurgulayın.

| Scenario | Optimum value | Cost |
|---|---:|---:|
| Budget 0 | 0 | 0 |
| Budget 6 | 14 | 6 |
| Budget 9 | 21 | 9 |
| Budget 12 | 29 | 12 |
| Root cost 4, budget 9 | 16 | 9 |

Budget 9 optimum R,A,B,A1; parent constraint ve sibling competition açıkça gösterilir. 0–14 budget için exhaustive subset oracle; cost, reconstructed objective, duplicate ve parent prerequisite kontrolleri. Parent maliyetindeki artış başka bir portföyü optimal yapabilir. Positive cost varsayımı child skip=0 ile selected child state'in ayrımını sağlar. Dense merge O(V·B²+V·B) time (B≥1 için O(V·B²)); O(V·(B+1)) state ve split metadata (toplam child sayısı V−1), root budget seçimi O(B+1), trace reconstruction O(V) time; ikisi birlikte O(V+B+1). Numeric budget büyüdükçe pseudo-polynomial state artışı; gerçek portföy risk, bağımlılık DAG'ı ve belirsiz fayda farklı model gerektirir.

## 7. Engineering discussion & verification

- Tree, DAG'ın özel bir rooted yönlendirmesidir; shared child veya cyclic dependency varsa subtree state'leri toplayarak çözüm garanti edilmez.
- Preorder ve bottom-up order farkını, rerooting'in dış subtree bilgisini, tree knapsack'ta sibling budget split gereksinimini karşılaştırın.
- Rooting, risk, rerooting, diameter ve MIS lineer traversal; tree knapsack budget boyutu nedeniyle daha pahalıdır. Python arbitrary-precision integer arithmetic ve büyük sayılar ek maliyet yaratabilir. Küçük oracle'lar öğretim ve correctness içindir.
- Notebook clean kernel / Run All ile risk, rerooting, diameter, MIS ve knapsack assertion'ları geçmeli; dört figure (risk, rerooting, diameter/MIS paneli, knapsack) okunabilir olmalı.
- Local ve Docker execution, visual review ve eğitim provası ayrı doğrulanır. Opsiyonel deneyi yeni hücrede yapın; baseline expected value assertion'larını değiştirmeyin.
- Başarı ölçütü konu listesi doldurmak değil, modelin açıklanması, tahmin, execution, doğrulama ve engineering gerekçesidir. 95 dk örnek teslimat tahmini; Extended bölümün süresi kaliteyi sınırlamaz.
