# Sadeleştirme Notu — Vardiya Planlama Notebook'ları

Oluşturma: **2 Aralık 2026**. Kurumsal notebook incelenerek çıkarıldı; kitle ve gold aynı tabandan geldiği için
1. ve 3. gruptakiler büyük ihtimalle onlarda da var (silmeden önce her notebook'ta ayrıca kontrol edilecek).
**Henüz hiçbir şey silinmedi.** Kullanıcı: "henüz silme, bil diye söyledim". Temizlik ayrı bir oturumda, onayla.

**Kullanıcının kopyasında zaten olmayanlar:** `[TEŞHİS ...]` hücrelerinin hepsi, `[DEBUG] - TEMMUZ GEÇMİŞİ VERİ DENETİMİ`,
`[RAPOR] - W31 ...` gibi Temmuz'a özel hücreler. Bunlar sadece ajanın kopyasında; kullanıcıya silinecek diye listelenmez.
"TEMMUZ GEÇMİŞİ" adı tarihsel: içerik her ay **önceki ayın** son günleri.

---

## 1) Gerçekten ölü — modele etkisi yok, silmek risksiz

| Ne | Nerede | Kanıt |
|---|---|---|
| `exception` değişkeni | `[HÜCRE 9]` | agent × gün BoolVar (~14.000), hiçbir kısıtta / objective'de yok. **Modeli büyütüyor** — silmenin somut faydası var |
| `telafi_week` | `[HÜCRE 10]` | agent × hafta BoolVar, hiçbir yerde kullanılmıyor |
| `overtime_week` + `ikinci_mesai_aylik` + `[HÜCRE] - ADİL MESAİ DAĞITIMI / İKİNCİ MESAİ TAKİBİ` | `[HÜCRE 10]`, o hücre, OBJECTIVE | `overtime_week` `x`'e hiç bağlanmamış (serbest) -> "ayda max 1 mesai haftası" kısıtı boş; `IKINCI_MESAI_W` = 0. Üçü birlikte silinir |
| OBJECTIVE `weekly_under` / `weekly_over` blokları | `[HÜCRE] - OBJECTIVE` | üreten hücre hiç yazılmamış, `if` hiç True olmuyor |
| OBJECTIVE `daily_excess_over` bloğu | `[HÜCRE] - OBJECTIVE` | üreten hücre yok |
| `ing_bos = {}` | `[KISIT] - İNGİLİZCE` | eski 7/24 kuralından kalma |

**CONFIG'de okunmayan parametreler:** `WEEKLY_UNDER_W`, `WEEKLY_OVER_W`, `SKIP_WEEKLY_TARGET_FOR_PARTIAL_WEEKS`,
`DAILY_EXCESS_SOFT_LIMIT`, `DAILY_EXCESS_OVER_W`, `OVERTIME_W` (sadece print), `IKINCI_MESAI_W`,
`TAKIM_VARDIYA_DENGE_HAFTA_SONU_DAHIL`, `W31_EKSIK_OFF_W`, `HAFTALIK_OFF_KOTASI` (sadece Temmuz debug hücrelerinde; kullanıcıda o hücreler yok).
Not: `MIN_REST_HOURS` ölü DEĞİL (`MIN_REST_MINUTES` üzerinden okunuyor).

## 2) Kurumsalda kapalı bayrakla duran kurallar — karar kullanıcıda

Kurumsalda kısıt kurmuyorlar ama hücre çalışıyor:

| Hücre | Bayrak |
|---|---|
| `[KISIT] - GECE NÖBETİ: LOKASYON ROTASYONU` | `ENABLE_GECE_NOBET = False` |
| `[KISIT] - TAKIM VARDİYA GEÇMİŞ DENGESİ` + `[HÜCRE 3D]` SQL | `ENABLE_TAKIM_VARDIYA_DENGE = False` |
| `[KISIT] - MESAİYE KALAMAZ: HAFTA SONU + YAN YANA OFF` | `ENABLE_MK_HAFTA_SONU_KURALI = False` |
| `[KISIT] - KRİTİK GÜNLERDE OFF` | `ENABLE_KRITIK_GUN_KURALI = False` |
| `[HÜCRE 3G]` gece/kıdem oranı SQL | gece nöbeti ve ingilizce kapalı -> okunmuyor |

Asıl maliyet: 3D ve 3G her run'da boşuna SQL çekiyor. Silmek kurumsalı sadeleştirir ama kitleden ayırır (ortak taban
ilkesi, kural aktarımı zorlaşır). Uyuyan anahtarlar (`ENABLE_PARTIAL_WEEK_FAZLA_TAVANI`, `SARKAN_KISI_SAPMA_W`,
INFEASIBLE kaçış bayrakları, `ARIFE_MESAI_W` / `RESMI_TATIL_MESAI_W` = 0) SİLİNMEZ — açılınca geri gelirler.

## 3) Başka kuralın gölgesinde — ÖLÇMEDEN silinmez

| Ne | Durum |
|---|---|
| `[KISIT] - AY GEÇİŞİ: SARKAN HAFTADA BASE SÜREKLİLİĞİ (SOFT)` + `SARKAN_BASE_SAPMA_W` | `SARKAN_DEVIR_HARD` herkesi zaten bağlıyor; muhtemelen boş. Devir notuna göre kullanıcıda bu hücre yok — teyit edilecek |
| Fazla atamayı cezalandıran 5 mekanizma | `EXCESS_GECE_AKSAM_W`, `EXCESS_NORMAL_W`, `EXCESS_MOLA_DESTEK_W`, `OVER_BUFFER_W`, fazla atama üst limiti — hepsi gerekli mi? |

Yöntem: run sonrası **objective dökümü hücresi** (her ceza kaleminin fiilen ödenen tutarı ve payı; yazılmadı).
Payı 0 olan kalemi kapat, yeniden çalıştır; coverage / kural kontrol değişmiyorsa sil.

## 4) İsimler

"TEMMUZ GEÇMİŞİ" geçen hücre / değişken adları (`[HÜCRE 3B]`, geçmiş işleme hücresi, `[HÜCRE 12]`, `[HÜCRE 15]`,
`TEMMUZ_GECMIS_TABLE` vb.) "ÖNCEKİ AY GEÇMİŞİ" olarak adlandırılmalı. Sadece isim; davranış değişmez.

## Önerilen sıra

1. 1. grup (risksiz, model küçülür) — üç notebook.
2. Objective dökümü hücresi + bir run -> 3. grup kararları.
3. 4. grup isimler.
4. 2. grup için ortak taban kararı.

Ayrıca devir notunda bölüm "7B. ÖLÜ KOD / PARAMETRE TEMİZLİĞİ" (18 Eylül) aynı konunun eski kaydı.

---

## UYGULAMA ADIMLARI — 1. grup (3 Aralık, ofiste; kullanıcı kendi kopyasında yapacak)

Üç notebook'ta (kitle, gold, kurumsal) aynı yerler. Sadece 1. grup; 2-3-4 bu turda YOK.
Kontrol: silinecek isimlerin hiçbiri başka bir hücrede (kural listeleri, KONTROL, EXCEL) geçmiyor — ajan kopyasında grep ile doğrulandı.

0. Notebook'un kopyasını al. Elinde aynı ayarlarla alınmış son run'ın sayıları dursun (kıyas için).
1. `[HÜCRE 9] - CP-SAT MODEL + ANA KARAR DEĞİŞKENLERİ`
   - sil: `# Exception değişkeni` + `exception = {}` + altındaki 3 satırlık `for a in AGENTS: / for ds in PLAN_GUNLER: / exception[(a, ds)] = ...`
   - sil: `print("exception değişkeni:", len(exception))`
2. `[HÜCRE 10] - MESAI / GECE-AKŞAM / TELAFİ DEĞİŞKENLERİ`
   - sil: `overtime_week = {}` bloğu (3 satır döngü + `print("overtime_week değişken sayısı:" ...)`)
   - sil: `ikinci_mesai_aylik = {}` bloğu (3 satır)
   - sil: `telafi_week = {}` bloğu (5 satır döngü + `print("Normal çalışma telafi değişkeni:" ...)`)
   - KALIR: `normalize_time_str`, `night_shift_map`, `night_week` (gece kotası bunları kullanıyor)
3. `[HÜCRE] - ADİL MESAİ DAĞITIMI / İKİNCİ MESAİ TAKİBİ` -> hücrenin TAMAMINI sil
4. `[HÜCRE] - OBJECTIVE`
   - sil: `# İkinci mesai ekstra cezası` + `for a in AGENTS:` + `objective_terms.append(IKINCI_MESAI_W * ikinci_mesai_aylik[a])`
   - sil: `# Haftalık hedef sapma cezası - ÖLÜ BLOK ...` yorumundan `print("WEEKLY OVER W:", WEEKLY_OVER_W)` satırına kadar
   - sil: `# Günlük fazla atama yığılma cezası` + `if "daily_excess_over" ...` bloğu + iki `print("DAILY ...")` satırı
   - sil: en alttaki `print("OVERTIME_W:", OVERTIME_W)`
5. `[KISIT] - İNGİLİZCE ...` (kitle + gold; kurumsala eklediysen orada da) -> sil: `ing_bos = {} ...` satırı
6. `[CONFIG]` (EN SON) - hem sözlükten hem alttaki `X = CONFIG["X"]` atamasından sil:
   `WEEKLY_UNDER_W`, `WEEKLY_OVER_W`, `SKIP_WEEKLY_TARGET_FOR_PARTIAL_WEEKS`, `DAILY_EXCESS_SOFT_LIMIT`,
   `DAILY_EXCESS_OVER_W`, `OVERTIME_W`, `IKINCI_MESAI_W`, `TAKIM_VARDIYA_DENGE_HAFTA_SONU_DAHIL`,
   `W31_EKSIK_OFF_W`, `HAFTALIK_OFF_KOTASI`
   (Hepsi bloklar içinde; blok başlık/son ayraç satırları kalabilir ya da boş kalan blok tümden silinebilir.)
7. Kernel restart + Run All.
   - Beklenen: NameError YOK. Çıkarsa hata veren satır silinmemiş bir referanstır -> o satırı da sil.
   - Değişmesi beklenmeyenler: HARD ihlal 0, coverage eksik, karşılanmayan off_t, ekip off aşımı, ingilizce eksikleri
     (sadece rastgelelik kadar oynar). Objective değeri de aynı ölçekte kalmalı (silinen terimlerin hepsi 0'dı).
   - Değişmesi beklenen: `[HÜCRE 9]`/`[HÜCRE 10]` print'leri azalır; model ~14.000 + ~3x(agent x hafta) değişken küçülür,
     solve biraz hızlanabilir.
8. Bitince ajana söyle -> ajan kendi üç kopyasını aynı şekilde eşitler (kopya senkronu) ve bu bölümü "YAPILDI" diye işaretler.
