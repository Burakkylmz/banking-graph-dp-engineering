# DEMO 01 — Graph-Based Banking Feature Engineering & Recommendation Scoring | Instructor Guide

## 1. Learning objectives & delivery

Katılımcı raw transaction event'lerinden point-in-time account feature dataset'i üretmeli, graph projection ile event count farkını açıklamalı, temporal leakage riskini belirlemeli ve üç adımlı candidate generation/DP scoring uygulamasını bağımsız oracle ile doğrulamalıdır.

Training Plan v2.2 M11: 55 dk örnek teslimat (10 dk modeling, 35 dk guided demo/hands-on, 10 dk discussion); süre materyal sınırı değildir.

| Priority | Notebook section | Instructor flow |
|---|---|---|
| Core L3 | 1–4 | Event/availability time, window, directed projection, features, raw oracle |
| Core L3 | 5–6 | Visualization, temporal leakage ve cutoff experiment |
| Core L3 | 7–11 | Bipartite ownership, candidate generation, layered DP, ranking, oracle ve affinity experiment |
| Extended L2–L3 | 3, 5, 12 | SCC features, lineage/dependency impact ve engineering trade-offs |
| Optional | 12 | Yeni cutoff/affinity ve bağımsız doğrulama |

Core önce; Extended materyal hazır olarak teslim edilir. İki graph modeli bağımsızdır; transaction account ID'leri recommendation customer ID'leriyle eşleştirilmez. Eğitim provası teknik doğrulamadan ayrıdır.

## 2. Business scenario & temporal model

Bir bankanın geçmiş tarihli account feature snapshot'ı simüle edilir. A–F sentetik hesapları cutoff öncesinde bilinen sabit universe; yeni hesap açılış zamanı kapsam dışı. Transaction ID unique, amount positive TRY, event_at/available_at UTC, availability event'ten önce olamaz. Gerçek müşteri, işlem, label veya gizli veri yoktur.

Cutoff 2026-06-01 00:00 UTC; window [2026-05-02, 2026-06-01). Hem event_at < cutoff hem available_at < cutoff gerekir. Tam cutoff'taki kayıt sonraki snapshot'a aittir. T01 alt sınırda dahil, T08 alt sınır öncesi hariç, T09 tam cutoff'ta hariç, T10 gelecekte, T11 event window içinde fakat June 2'ye kadar erişilemez. Event-time filtre tek başına yeterli değildir. Fixture immutable kayıtlar varsayar; correction/revision için production bitemporal as-of semantics gerekir.

Raw event'lerden directed simple graph oluşturulur; aynı ordered account pair count ve amount ile aggregate edilir. Isolated F korunur. Baseline T01–T07, 7 raw events, 6 distinct directed edges, total amount 360 TRY. A→B count=2, amount=140; E→E self-loop.

## 3. Feature definitions & expected results

| Feature | Definition |
|---|---|
| in_degree / out_degree | Unique predecessor/successor; self-loop her yönde bir |
| weighted_in_degree / weighted_out_degree | Incoming/outgoing aggregated transfer amount |
| unique_counterparty_count | Union of predecessors/successors, self excluded |
| two_hop_reachable_count | Directed distance 1 or 2, distinct vertices, self excluded |
| scc_size | Maximal mutually reachable group size; isolated singleton=1 |
| is_cyclic_component | SCC size>1 veya singleton self-loop |
| transaction_count_30d | Raw incident event count; self-loop tek event |
| transaction_volume_30d | Raw incident amount sum; self-loop bir kez |

| Account | In | Out | W-in | W-out | Counterparties | Two-hop | SCC | Cyclic | Tx count | Tx volume |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|
| A | 1 | 1 | 30 | 140 | 2 | 3 | 3 | True | 3 | 170 |
| B | 1 | 2 | 140 | 130 | 3 | 4 | 3 | True | 4 | 270 |
| C | 1 | 1 | 70 | 30 | 2 | 2 | 3 | True | 2 | 100 |
| D | 1 | 1 | 60 | 50 | 2 | 1 | 1 | False | 2 | 110 |
| E | 2 | 1 | 60 | 10 | 1 | 0 | 1 | True | 2 | 60 |
| F | 0 | 0 | 0 | 0 | 0 | 0 | 1 | False | 0 | 0 |

SCC hazır NetworkX output üzerinden gösterilir; LAB 09 yeniden implement edilmez. Cyclic SCC fraud kanıtı değildir. Raw oracle projection ve NetworkX'ten bağımsız adjacency sets ve mutual reachability closure kullanır. Her account ve feature karşılaştırılır. Incident volume hesaplar arasında toplanırsa normal transfer iki hesapta görünür; global transaction volume değildir. Baseline toplam incoming ve outgoing weight ayrı ayrı 360 TRY, toplam incident volume 710 TRY'dir.

Lineage: raw records + cutoff → eligible window → aggregated graph → degree, weighted degree, reachability, SCC. Raw window → count/volume. Edge değişikliği endpoint dışındaki SCC ve neighborhood özelliklerini de etkileyebilir. Production lineage için snapshot ID, source version, availability policy ve feature definition version kaydı gerekir; yeni platform kapsam dışı.

## 4. Temporal leakage & cutoff experiment

| Snapshot | Eligible transactions | A incoming | A incident volume |
|---|---|---:|---:|
| Correct June 1 | T01–T07 | 30 | 170 |
| Leaked June 1 | T01–T07, T09–T11 | 920 | 1060 |
| Correct June 4 | T02–T07, T09–T11 | 920 | 960 |

Hatalı projection yalnız lower bound uygular; future T09/T10 ve delayed T11 dahil olur. Correct June 4 lower bound May 5; T01 expire olur, üç yeni eligible event gelir. June 1 snapshot sabit kalmalıdır. Eligible ID assertions, independent raw oracle ve future/late event exclusion kontrol edilir. Katılımcı cutoff'u değiştirerek event inclusion tahmini yapar. Future features geçmiş label/prediction'a eklenirse offline değerlendirme yanıltıcı olabilir; model training olmadığı için gerçek accuracy farkı ölçülmez.

## 5. Recommendation — separate ownership graph

Static as-of snapshot varsayılır. U0 target; U0–U4 customers, P1–P6 products. Edge ownership ilişkisi; affinity non-negative symmetric integer eğitim skoru. Tarihsel ownership reconstruction kapsam dışı, her pair unique. U0 P1(3), P2(2); U1 P1(4), P3(5), P4(2); U2 P2(5), P3(3), P5(4); U3 P1(2), P5(6); U4 P6(1).

Candidate generation: owned product → other customers → their products excluding target-owned. Target second customer layer'dan çıkarılır. Candidate set {P3,P4,P5}; P6 unreachable. Reachability score'dan bağımsızdır.

Layered DAG states (k,v): k=0 target, k=1 owned product, k=2 other customer, k=3 non-owned product. Edge k→k+1; DAG invariant. Initial score=0, unreachable=-∞. DP[k,v]=max(DP[k−1,u]+affinity(u,v)). Parent ile optimum feasible path reconstruct edilir. Objective maximum path, path sayısı veya tüm path score toplamı değildir. Ranking (-score, product ID) deterministik; eşit path score için ilk deterministic transition yeterli.

| Candidate | Score | One optimal path |
|---|---:|---|
| P3 | 12 | U0→P1→U1→P3 |
| P5 | 11 | U0→P1→U3→P5 (U0→P2→U2→P5 de 11) |
| P4 | 9 | U0→P1→U1→P4 |
| P6 | −∞ | Unreachable, ranking dışında |

Oracle raw ownership records üzerinden feasible three-edge path enumeration yapar; DP score, candidate ranking ve returned path doğrulanır.

| Experiment | Expected ranking (product, score) |
|---|---|
| Baseline | P3:12, P5:11, P4:9 |
| U1–P3 affinity 5→1 | P5:11, P3:10, P4:9 |
| U1–P4 affinity 2→4 | P3:12, P4:11, P5:11 |
| U4 target (no shared product) | Empty |

Affinity değişince candidate set sabit, ranking değişebilir; tie ID ile çözülür. P6 −∞ state ranking'e girmez. Bu score ürün uygunluğu, müşteri profilleme, satış olasılığı veya gerçek recommendation quality değildir.

## 6. Engineering analysis & verification

Window filter/projection average-case O(T); SCC O(V+E). Account başına DataFrame incident scan O(VT), bounded traversal worst-case O(V(V+E)); raw oracle small fixtures içindir. Production için groupby preaggregation, bounded neighborhood ve incremental point-in-time snapshots değerlendirilir. Layered graph construction adjacency intersections/sorting içerir; DP traversal O(V_L+E_L), state/parent O(V_L), graph storage O(V_L+E_L), reconstruction O(3R), ranking O(R log R); R reachable product count. Enumeration oracle combinatorial path sayısıyla büyür. Benchmark yapılmaz.

Instructor verification: schema, clean kernel, raw feature oracle, exact cutoff boundary, late event, isolated account, self-loop, repeated edge, historical snapshot, candidate exclusion, unreachable P6, affinity experiment, ties ve empty candidates. Üç figure labels, directed edges, leakage values ve highlighted recommendation path açısından incelenir. Hedef Python 3.14 locked environment ve Docker execution ayrı doğrulanır.

Expected results deterministik sentetik değerlerdir; runtime veya öğretim provası kanıtı değildir. ML training, GNN, embeddings, Node2Vec, production recommendation ve gerçek finansal karar kapsam dışıdır.
