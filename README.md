# Banking Graph & DP Engineering

**Graph-Based Problem Solving & Optimization Engineering for Banking**

Bankacılık senaryoları üzerinden Graph Algorithms, Dynamic Programming (DP) ve optimizasyon mühendisliğini ele alan üç günlük Guided Hands-On eğitim projesidir.

Amaç, algoritmaları ezberlemek değil; iş problemlerini matematiksel olarak modellemek, doğru algoritmayı seçmek, sonuçları doğrulamak ve performans ile ölçeklenebilirlik arasındaki trade-off'ları değerlendirmektir.

> Geliştirme devam ediyor. Aşağıdaki LAB, Demo ve Capstone listesi planlanan eğitim kapsamını gösterir. Notebook bağlantıları, materyaller hazırlandıkça eklenecektir.

## Öğrenme hedefleri

- Bankacılık problemlerini graph, state, transition ve constraint modellerine dönüştürmek.
- Graph representation, traversal, shortest path, DAG ve SCC algoritmalarını değerlendirmek.
- Knapsack, Tree DP, Hop-Constrained DP, Multi-Dimensional DP ve Bitmask DP ile optimizasyon problemleri çözmek.
- Algoritmik doğruluğu bağımsız referans çözümler ve edge case testleriyle kontrol etmek.
- Time Complexity, Space Complexity, State Space Complexity ve benchmark sonuçlarını yorumlamak.
- Graph-Based Feature Engineering ve point-in-time correctness yaklaşımını anlamak.

## Hedef kitle ve ön koşullar

Eğitim, Senior ve Lead seviyesindeki Data Engineer, Machine Learning Engineer, Data Scientist ve ilgili teknik uzmanlara yöneliktir.

Python koleksiyonları, fonksiyonlar, temel veri yapıları, Big O ve Jupyter Notebook bilgisi önerilir. Önceden Graph Theory veya Dynamic Programming uzmanlığı gerekmez.

## Technology Stack

| Teknoloji | Kullanım amacı |
|---|---|
| Python 3.14, uv | Algoritma geliştirme ve dependency management |
| JupyterLab, IPykernel | Guided Hands-On çalışma ortamı |
| NetworkX | Graph modeling ve bağımsız referans doğrulama |
| NumPy, Pandas | Matrix, DP state ve tabular data işlemleri |
| Matplotlib | Graph, state ve performans görselleştirmeleri |
| pytest, nbclient, nbformat, Ruff | Geliştirme ve doğrulama araçları |
| Docker, Docker Compose | Alternatif çalışma ortamı |

Algoritmaların temel implementasyonları Pure Python ile hazırlanır. Dependency sürümleri `uv.lock` ile yönetilir.

## Kurulum ve çalıştırma

Repository erişimi olan katılımcılar projeyi aşağıdaki komutlarla indirebilir:

```bash
git clone https://github.com/Burakkylmz/banking-graph-dp-engineering.git
cd banking-graph-dp-engineering
```

Aşağıdaki iki çalışma yönteminden yalnızca birini seçmek yeterlidir.

### Option A — Local Environment

Git ve uv kurulu olmalıdır. Python 3.14, uv aracılığıyla kurulabilir.

```bash
uv python install 3.14
uv sync --locked
uv run jupyter lab
```

Terminalde gösterilen JupyterLab bağlantısını tarayıcıda açın. Çalışmayı bitirmek için terminalde Ctrl+C kullanın.

### Option B — Docker Environment

Docker Engine ve Docker Compose (Windows/macOS için Docker Desktop) çalışır durumda olmalıdır. Host üzerinde ayrıca Python veya uv kurulması gerekmez.

```bash
docker compose up --build -d
docker compose logs jupyter
```

Tarayıcıda `http://127.0.0.1:8888/lab` adresini açın ve loglarda gösterilen Jupyter token'ını kullanarak giriş yapın. Token'ı başkalarıyla paylaşmayın.

Notebook değişiklikleri repository dizinine bind mount üzerinden kaydedilir. Çalışmayı bitirdiğinizde:

```bash
docker compose down
```

> İlk dependency kurulumu veya Docker build işlemi için gerekli package registry ve container registry erişimleri sağlanmalıdır. Kurumsal ortamlarda kurulum ve erişim izinlerini eğitimden önce kontrol edin.

## Eğitim programı

**Süre:** 3 gün, 09:30–16:30; molalar hariç toplam 16 saat 15 dakika (975 dakika).

| Gün | Modül | LAB / Demo / Capstone | Konu | Süre (dk) |
|---|---|---|---|---:|
| 1 | M01 | [LAB 01 — Banking Transaction Network Modeling](labs/day01/lab01_graph_fundamentals.ipynb) · [Instructor Guide](labs/day01/lab01_graph_fundamentals_instructor.md) | Graph representation, BFS, DFS | 80 |
| 1 | M02 | [LAB 02 — Banking Technology Investment Optimization](labs/day01/lab02_dynamic_programming.ipynb) · [Instructor Guide](labs/day01/lab02_dynamic_programming_instructor.md) | 0/1 Knapsack, Memoization, Tabulation | 80 |
| 1 | M03 | LAB 03 — Banking Data Pipeline Dependency Optimization | DAG, Topological Sort, Critical Path | 85 |
| 1 | M04 | LAB 04 — Hierarchical Credit Risk Aggregation | Tree DP, Risk Aggregation | 80 |
| 2 | M05 | LAB 05 — Financial Payment Network Optimization | BFS, Dijkstra, Bellman-Ford | 75 |
| 2 | M06 | LAB 06 — Hop-Constrained Payment Routing | Graph State DP | 75 |
| 2 | M07 | LAB 07 — Multi-Constraint Payment Routing | Multi-Dimensional DP, Dominance Pruning | 95 |
| 2 | M08 | LAB 08 — ATM Cash Replenishment Optimization | Bitmask DP, Held-Karp | 80 |
| 3 | M09 | LAB 09 — AML Transaction Network Analysis | SCC, Condensation Graph | 75 |
| 3 | M10 | LAB 10 — Graph & DP Performance Benchmarking | Runtime, Memory, Scalability | 85 |
| 3 | M11 | DEMO 01 — Graph-Based Banking Feature Engineering | Graph Features, Temporal Leakage | 45 |
| 3 | M12 | CAPSTONE 01 — Banking Graph Intelligence & Optimization Engine | Integrated Graph Analytics & Routing | 120 |
| | | **Toplam** | **10 LAB + 1 Demo + 1 Capstone** | **975** |

Süreler teori, uygulama ve mühendislik tartışmalarının toplamıdır.

## LAB kullanım yaklaşımı

Notebook'lar `labs/day01/`, `labs/day02/` ve `labs/day03/` dizinlerinde gün bazlı olarak hazırlanacaktır. Her Notebook kendi Business Scenario, Mathematical Modeling, Implementation, Visualization, Controlled Experiments ve Correctness Validation içeriğini taşıyacaktır.

Eğitim sırasında ilgili Notebook'u açın, hücreleri sırayla çalıştırın, deney parametrelerini değiştirin ve sonuçları yorumlayın. Önceki Notebook'ların çalıştırılmış olması gerekmeyecektir.

## Data Policy ve kapsam sınırları

Yalnızca sentetik bankacılık verileri kullanılacaktır. Gerçek müşteri bilgileri, işlem kayıtları, hesap numaraları veya kurumlara ait gizli veriler kullanılmamalıdır.

Risk, maliyet, işlem süresi ve diğer model parametreleri eğitim amaçlıdır. Sonuçlar gerçek finansal karar, regülasyon uyumluluğu veya AML tespiti için doğrulanmış değildir. Proje bir production banking application, başlangıç seviyesi Python eğitimi veya GNN/model training framework'ü değildir.
