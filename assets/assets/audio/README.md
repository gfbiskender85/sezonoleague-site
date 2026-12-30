# assets/audio — SEZONO ses paketi (Faz 2, 2026-10-04 · Faz 3, 2026-10-05 · açılış v2, 2026-10-05)

Kaynak: ElevenLabs üretimi (İskender, 2026-10-04) — prompt kartları
https://claude.ai/artifact/E3Q8MPD36PHqBZkvZRPoVy. Ham WAV'lar İskender'in
masaüstünde (`~/Desktop/sezono sesler/`); bu klasördekiler işlenmiş çıktıdır.
Yeniden üretim: `python3 tool/audio/build_audio.py assets/audio` (ffmpeg 9 +
numpy/scipy; kaynak yolları betiğin başında).

Biçim: **AAC .m4a** (iOS OGG çalmaz), 44,1 kHz, Apple AAC kodlayıcı (`aac_at`).
Kural belgesi: `docs/rules/HIS_TITRESIM_SES.md`.

## İşlem

- **Arayüz (D1–D8):** mono · baş sessizliği kırpıldı (eşik −50 dBFS **ya da**
  tepeden −30 dB, hangisi yüksekse — D1'in önünde −44 dB'lik gürültü vardı,
  mutlak −50 eşiği onu "ses" sayıp tıkı 0,2 sn geciktiriyordu) · süre tavanı
  (D1 0,25 · D2–D5a 0,5 · D6/D7 0,9 sn; D8 tek tık 0,15 sn) · sonda 30 ms fade
  (kesimde enerji varsa 80 ms) · **RMS hizalı** −20 dBFS (D8 −26), tepe tavanı
  −3 dBTP. Kısa seslerde LUFS anlamsız (0,4 sn'lik ölçüm penceresinden kısa).
- **Anlar (E):** −16 LUFS, 4× aşırı örnekli limiter ile gerçek tepe ≤ −3 dBTP
  (kaynakta E3a/E4a/E5/E6a tepe 0 dBFS'yi aşıyordu). L/R korelasyonu > 0,95
  olanlar mono'ya indirildi (fark yok, yarı boyut). E2'nin 1,9 sn baş sessizliği
  kırpıldı; E3c 14 sn → 3,8 sn (ilk uzun düdük + 0,8 sn fade). E2 limiter
  tavanında −20 LUFS'ta kaldı (alçak frekanslı darbe; K-ağırlığı alçağı kısar).
- **Motif:** Golden Bright Horizons 36,0–40,0 sn (bir cümle = iki ölçü, ~120 BPM),
  sıfır geçişte kesim, sonda 0,6 sn sönüm.
- **Bildirim:** motifin ilk iki notası (36,00–36,47 sn) + üstel yankı kuyruğu
  (doğal sönüm; müzik sürekli olduğu için kesim noktasında kendi sönümü yok).
  0,84 sn.
- **Açılış kısa v2 (1,5 sn):** tek projektör vuruşu (D2 ham dosyası 0,40–1,20
  sn, motiften 4 dB alçak) 0,08 sn'de (`kTekProjektor.yanma`) + motifin ilk iki
  notası + yankı 0,30 sn'de (kilidin patlama anı); sonda 0,3 sn sönüş.
- **Tören:** Golden Bright 36,0–43,0 sn (iki cümle), sonda 1 sn fade. Üretilen
  2 sn'lik E7 KULLANILMADI.
- **Açılış uzun v2 (5,3 sn) — GEÇİCİ KURGU:** açılış v2 panosunun A deneme
  kurgusu (`scratchpad/acilis/v2/ses.py` üretimi `acilis_v2_A.wav`, 5,6 sn):
  stüdyo çınlaması 0,20 (D5a) · C3 uğultu 1,00 · dört projektör vuruşu
  1,42 / 1,77 / 2,12 / 2,47 (D2 «gong») · Lights parıltı 1,30 · şut 3,60
  (football striking + Decisive Strike vurgusu) · tribün patlaması 4,18 ·
  Glory coşku 4,25 · motif 4,20. Sahneyle hizalı: ses kancası 0'da (öteleme
  YOK), kilit 5,0'da oturur, uçuş 5,3'te biter → 5,3 sn'ye kesildi, son 0,4 sn
  sönüş, −16 LUFS, limiter. **B3/B4/B5/B6 yeni üretim gelince kurgu
  yenilenecek** (projektör «gong»u · şut · tribün patlaması · stüdyo çınlaması
  için ayrı ElevenLabs kartları; şimdiki vuruşlar arayüz/maç kaynaklarından
  ödünç). Eski 3,5 sn'lik C3 + B1 kurgusu emekli (B1 ışık vuruşları artık
  kullanılmıyor).
- **Açılış v3 (2026-11-03, 12,0 sn + kısa 3,0 sn):** onaylı v3 panosunun ses vuruşları tablosu birebir
  (`tool/audio/build_acilis_v3.py`; kaynaklar `~/Downloads/ACILIS_V3_GORSELLER/ses/`, 8 yeni SFX ElevenLabs/Magnafic):
  şalter «klak» + uğultu 0,40 · sodyum cızırtısı 0,88 · GAMES tıkları 1,55+ (D8 `ui_kaydirici`) · whoosh 2,60 ·
  şehir gecesi fonu 3,0–6,3 · dört kule gongu 3,6 / 4,0 / 4,4 / 4,8 (eski `acilis.m4a` 1,40–1,77 dilimi) ·
  tribün uğultusu 5,0–6,4 (`fon_tribun_cosku`) · projektör dalgası 6,25 · top sekmeleri 7,30 / 7,52 · düdük 7,75
  (`an_baslama`) · şut 7,85 (eski kurgu 3,55–4,18 dilimi) · tribün patlaması 8,50 · motif 8,55 (`motif`) · altı harf
  darbesi 9,30+0,09·i · glint çınlaması 10,50 (`ui_perde`) · sönüş 11,6–12,0. −16 LUFS, limiter 0,85, AAC 56 kbps
  (bütçe). Kısa hâl: gong 0,25 · motif 0,45 · darbeler 0,90+ · çınlama 2,00 · sönüş. Ham WAV arşivi Desktop'ta
  iCloud'da bulutta kaldığı için kaynak olarak paketteki m4a'lar kullanıldı. v2 geçici kurgusu EMEKLİ.
- **Fon:** 60 sn → 56 sn kesintisiz döngü (son 4 sn ile ilk 4 sn eşit güçlü
  çapraz geçiş — döngü noktasında örnek düzeyinde süreklilik). Ofis −30 LUFS,
  maç günü −28 LUFS; uygulamada ayrıca kanal sesi 0,35. Stereo **64 kbps**
  (96 kbps'te paket 1,82 MB'a çıkıyordu; −30 LUFS'luk pad'de fark duyulmaz).
- **Faz 3 — ofis fonu iki katman:** C1a pad −30 LUFS + C1c atmosfer
  (`Dusk_in_the_Empty_Office`, uzak saha sesleri) −34 LUFS — önce karışım, sonra
  tek döngü geçişi (iki katman aynı noktada çapraz geçer); tek dosya `fon_ofis`.
- **Faz 3 — tribün döngüleri (maç odası):** C3a sakin · C3b baskı · C3c coşku,
  30 sn → 27 sn kesintisiz döngü. Ölçülen ham dikiş farkı 13–16 dB → son 3 sn ↔
  ilk 3 sn eşit güçlü çapraz geçiş; kodlanmış dosyada dikiş 0–1,4 dB. Üçü de
  −26 LUFS (şiddet farkı karakterden — seviye sıçraması geçişte pompalardı),
  stereo 64 kbps. C3d (`Stadium_Breath_and_Roar`) pakete GİRMEDİ.
- **Faz 3 — anlar:** E4a gol 4 sn −16 LUFS stereo (L/R korelasyonu 0,11);
  E4b rakip gol kaynak −31 → −20 LUFS (gol sesinden 4 dB alçak); E6b
  antrenman bitti: tepe +0,1 dBFS, baş 0,26 sn sessizlik kırpıldı, 2 sn'ye
  kesildi, 0,6 sn sönüş, limiter (L/R 0,94 → stereo).
- **Faz 3 — açılış ışıkları:** B1 (`Lights_of_the_Arena`) ~90 ms arayla ~20
  vuruşluk bir «tunk» dizisi; bütünü dört projektörle örtüşmüyordu. Dört
  belirgin vuruş (B1 0,53 · 0,645 · 0,74 · 0,965 sn, giderek güçlenen) −5 ms ..
  +85 ms kesildi, 0,35 sn yankı kuyruğuyla projektörlerin yanma anlarına
  (0,30 · 0,58 · 0,86 · 1,14 sn — `kDortProjektor.yanma`; ses kancası tam hâlde
  0,8 sn ötelendiği için ses saati = sahne saati) konuldu. Düzey motif başının
  6 dB altı (uğultuyla aynı tavan), bindirme ilk 1,6 sn içinde.

## Ölçümler (kodlanmış .m4a üzerinde, ffmpeg `ebur128`)

| Dosya | Kaynak | Süre sn | Kanal | LUFS | RMS dBFS | Tepe dBTP | kbps | KB |
|---|---|---|---|---|---|---|---|---|
| `ui_secim.m4a` | D1_select.wav | 0,26 | mono | — | −23,9 | −4,2 | 64 | 2,9 |
| `ui_onay.m4a` | D2_confirm.wav | 0,30 | mono | — | −20,0 | −8,1 | 64 | 3,1 |
| `ui_uyari.m4a` | D3_warn.wav | 0,51 | mono | −31,2 | −20,0 | −7,5 | 64 | 4,4 |
| `ui_kart.m4a` | D4_kart.wav | 0,49 | mono | −21,2 | −20,0 | −3,0 | 64 | 5,1 |
| `ui_para.m4a` | D6_para.wav | 0,91 | mono | −24,4 | −22,6 | −3,0 | 64 | 8,5 |
| `an_cekic.m4a` | E2_cekic.wav | 1,04 | mono | −20,1 | −8,4 | −4,3 | 64 | 8,9 |
| `an_baslama.m4a` | E3a_baslama.wav | 2,02 | stereo | −16,1 | −22,0 | −12,3 | 96 | 23,9 |
| `an_devre.m4a` | E3b_devre.wav | 2,02 | stereo | −16,0 | −21,5 | −12,7 | 96 | 24,3 |
| `an_bitis.m4a` | E3c_bitis.wav | 3,78 | stereo | −16,1 | −21,8 | −11,0 | 96 | 48,6 |
| `an_gol.m4a` | E4a_gol.wav | 4,02 | stereo | −16,1 | −19,4 | −6,4 | 96 | 47,6 |
| `an_rakip_gol.m4a` | E4b_rakip_gol.wav | 3,02 | stereo | −20,1 | −23,1 | −7,3 | 96 | 35,9 |
| `an_kart.m4a` | E5_kart.wav | 2,02 | stereo | −16,1 | −19,1 | −9,0 | 96 | 26,8 |
| `an_antrenman_basla.m4a` | E6a_antr_basla.wav | 2,67 | mono | −16,0 | −15,4 | −7,4 | 64 | 20,7 |
| `an_antrenman_bitti.m4a` | E6b_antr_bitti.wav | 2,02 | stereo | −16,2 | −21,8 | −11,6 | 96 | 25,9 |
| `an_kotu_haber.m4a` | E9_kotu_haber.wav | 3,00 | mono | −16,0 | −14,2 | −5,1 | 64 | 22,8 |
| `an_imza.m4a` | E1_imza.wav | 0,91 | mono | −17,1 | −17,9 | −3,3 | 64 | 8,7 |
| `bildirim.m4a` | Golden_Bright… 36,00–36,47 sn + yankı | 0,84 | stereo | −18,0 | −19,5 | −8,9 | 96 | 10,1 |
| `acilis_kisa.m4a` | v3 kısa kurgu: gong @0,25 + motif @0,45 (2,4 sn) + 6 harf darbesi @0,90+ + çınlama @2,00 | 3,00 | stereo | −16,0 | — | −6,0 | 48 | 17,8 |
| `toren.m4a` | Golden_Bright… 36,0–43,0 sn | 7,01 | stereo | −16,1 | −18,6 | −5,6 | 96 | 82,5 |
| `acilis.m4a` | v3 kurgusu (`tool/audio/build_acilis_v3.py`): 8 yeni SFX + gong/şut dilimi + motif + tribün, 0–12,0 sn, son 0,4 sn sönüş | 12,00 | stereo | −16,0 | — | −1,5 | 56 | 84,4 |
| `fon_ofis.m4a` | C1a ofis pad −30 + C1c atmosfer −34 (döngü) | 56,01 | stereo | −29,7 | −32,0 | −15,4 | 64 | 456,9 |
| `fon_macgunu.m4a` | C2a_macgunu.wav (döngü) | 56,01 | stereo | −28,2 | −30,1 | −9,0 | 64 | 459,7 |
| `fon_tribun_sakin.m4a` | C3a_tribun_sakin.wav (döngü) | 27,00 | stereo | −26,3 | −26,8 | −7,7 | 64 | 221,3 |
| `fon_tribun_baski.m4a` | C3b_tribun_baski.wav (döngü) | 27,00 | stereo | −26,2 | −29,0 | −13,1 | 64 | 218,2 |
| `fon_tribun_cosku.m4a` | C3c_tribun_coskU.wav (döngü) | 27,00 | stereo | −26,2 | −29,4 | −14,6 | 64 | 232,8 |

**Toplam: 2.215.400 bayt ≈ 2,11 MB** (Faz 2: 1,33 MB; Faz 3 tribün ×3 ≈ 672 KB
+ uzun gol/rakip gol; açılış v2 +33 KB). `test/ses_test.dart` bekçisi 2.200 KB'ı aşınca kırılır —
tribün döngüleri zaten en düşük stereo hızda (64 kbps); fazlası ayrı karar.

## Kaynak → hedef eşlemesi

| Kart | ElevenLabs dosyası | Hedef |
|---|---|---|
| D1 | `A_very_soft,_short_t_#4-…` | `ui_secim` (select kanalı) |
| D2 | `A_satisfying,_solid,_#3-…` | `ui_onay` (confirm kanalı) |
| D3 | `Two_quick,_muffled,__#1-…` | `ui_uyari` (warn kanalı) |
| D4 | `A_thick_collectible__#2-…` | `ui_kart` (keşif dosyası açılışı) |
| D5a | `Açılış_A_soft,_short_#4-…` | `ui_perde` (pakette, bağlı DEĞİL) |
| D6 | `A_short,_pleasant_ca_#1-…` | `ui_para` (transfer kapandı · sponsor) |
| D7 | `Two_soft,_rising_not_#1-…` | `ui_bildirim_yedek` (yedek; bildirim motiften) |
| D8 | `An_extremely_short,__#1-…` | `ui_kaydirici` (pakette, bağlı DEĞİL) |
| E1 | `Two_fountain_pen_sig_#4-…` | `an_imza` (kanca — yenileme masası app#1050) |
| E2 | `A_single_decisive_wo_#1-…` | `an_cekic` (müzayede «Hemen Al») |
| E3a/b/c | `A_single_sharp_refer_#1` · `Two_referee_whistle__#2` · `Three_long_referee_w_#4` | `an_baslama` · `an_devre` · `an_bitis` |
| E4a | `The_Decisive_Strike_…` (Faz 3; eski `A_football_striking__#3` emekli) | `an_gol` |
| E4b | `Missed_Opportunity_…` (Faz 3) | `an_rakip_gol` |
| E5 | `A_sharp_referee_whis_#2-…` | `an_kart` (maç kartı) |
| E6a | `A_coach's_whistle_bl_#3` | `an_antrenman_basla` |
| E6b | `End_of_Training_…` (Faz 3; eski `One_long_coach's_whi_#3` emekli) | `an_antrenman_bitti` |
| B1 | `Lights_of_the_Arena_…` (Faz 3) | `acilis` v2 kurgusunda parıltı katmanı (1,30 sn; vuruş D2'den) |
| C1c | `Dusk_in_the_Empty_Office_…` (Faz 3) | `fon_ofis` (atmosfer katmanı) |
| C3a/b/c | `Stadium_Murmur_and_Anticipation_…` · `Stadium_Pressure_Chant_…` · `Stadium_Glory_Loop_…` (Faz 3) | `fon_tribun_sakin` · `fon_tribun_baski` · `fon_tribun_cosku` |
| C3d | `Stadium_Breath_and_Roar_…` | pakete GİRMEDİ (İskender 10-05) |
| — | `Legacy_of_the_Club_…` (60 sn müzik) | **karar bekliyor** — kullanılmadı |
| E8 | `A_short_uplifting_ri_#2-…` | `an_seviye` (kanca — tesis bitti anı yok) |
| E9 | `A_low,_soft,_descend_#1-…` | `an_kotu_haber` (antrenmanda sakatlık) |
| G3/G5 | `Golden_Bright_Horizons_Logo_…` | `motif` · `bildirim` · `acilis_kisa` · `toren` · `acilis` (v2 kurgusunda 4,20 sn) |
| C3 giriş | `secilen/acilis_giris_C3.wav` | `acilis` (v2 kurgusunda uğultu, 1,00 sn) |
| D2 · D5a · E4a · `A_football_striking__#3` · `Large_football_stadi_#2` · `Stadium_Glory_Loop` | ödünç | `acilis` v2 GEÇİCİ kurgusu (gong · çınlama · şut vurgusu · top · tribün patlaması · coşku) + `acilis_kisa` (D2 vuruş) |
| C1a | `Office_at_Dusk_…184258.wav` | `fon_ofis` |
| C2a | `Echoes_of_Match_Day_…` | `fon_macgunu` |
| C1b · C2b | `Office_at_Dusk_… (1)` · `Match_Day_Echoes_…` | yedek — pakete GİRMEDİ |
| C3x/y/z | `Large_football_stadi_#1/#2/#3` | KULLANILMADI (0,5–1 sn; döngü olamaz) |
| E7 | `A_triumphant_7-secon_#3-…` | KULLANILMADI (2 sn geldi; tören Golden Bright'tan) |

## needsRegen — ElevenLabs'tan yeniden üretilecekler

Faz 3'te kapandı: C3 tribün ×3 · E4a gol · E4b rakip gol · E6b antrenman bitti ·
B1 açılış ışıkları · C1 atmosfer katmanı.

| Kart | Sorun | İstenen süre |
|---|---|---|
| E1 imza | 1 sn — kalem sesi kısa | **2,5 sn** (iki imza + kağıt) |
| D5b perde kapanış | hiç yok | **0,4 sn** (D5a'nın tersi) |
| B2 açılış top vuruşu | hiç yok (logo anı) | **0,6 sn** |
| B3 projektör «gong» | D2 arayüz onayından ödünç (açılış v2) | **0,8 sn** (tek, kuru, metalik; ×4 yanma) |
| B4 şut | `A_football_striking__#3` + Decisive Strike karışımı | **1,0 sn** (vuruş + ıslık) |
| B5 tribün patlaması | `Large_football_stadi_#2` (0,5–1 sn) | **1,5 sn** (patlama + sönen coşku) |
| B6 stüdyo çınlaması | D5a perde sesinden ödünç | **1,2 sn** (tek yumuşak çınlama) |

## Karar bekliyor

| Dosya | Durum |
|---|---|
| `Legacy_of_the_Club_2026-10-04T205508.wav` (60 sn müzik) | pakete girmedi; nerede/ne zaman çalacağı İskender'in kararı (fon müzik değil atmosferdir — kural 8) |

## Katalog ve ölü varlık (2026-11-05, D-236 U5)

`tool/audio/katalog.json` — dosya → kanal → kullanım yeri (paketlenmez). Bekçi `test/ses_katalog_test.dart`:
katalogda olmayan dosya pakette olamaz, katalogdaki dosya diskte olmalı, kod kanalı katalogla aynı, toplam boyut tavanı
yalnız düşer. Yeni ses eklemek = dosya + katalog satırı + (varsa) cue.

Silinen ölü varlıklar (hiçbir cue'ya bağlı değildi): `ui_perde`, `ui_kaydirici`, `ui_bildirim_yedek`, `motif`, `an_seviye`
(−76 KB). `acilis_v3` kurgusunun YENİDEN üretimi `ui_perde`/`ui_kaydirici`/`motif` m4a'larını kaynak ister — git geçmişinden
(`git show origin/main~:assets/audio/...` öncesi) alınır; paketteki `acilis*.m4a` zaten bitmiş çıktıdır.

## İmza Gecesi (`imza_gecesi/`, IG-0 2026-11-18)

Kaynak: `~/Downloads/sezono_imza_gecesi/ses/son/` (ElevenLabs, işlenmiş). Anonslarda yalnız yankılı sürüm
pakettedir (`*_kuru` eşleri girmez). Adlar `SES_SISTEMI_FE.md` kural 21 katmanlarıyla yeniden verildi; kod
kaydı `ImzaGecesiCue` (`lib/core/ui/sound_service.dart`), eşleme tablosu `docs/rules/IMZA_GECESI_FE.md`
«Sesler». Açılışta önbelleğe ALINMAZ (yalnız akış başlarken). Toplam ≈ 2.632 KB.

## Maç sesleri (`mac_ses/`, maç yayın rejisi D2 — karar K7-A, 2026-11-25)

Kaynak: `~/Downloads/USM_PROTO/ses_final/` (2026-11-07; 42 hazır mp3 — saha sesleri ElevenLabs, tribün tepkileri Magnafic).
Bu klasördekiler işlenmiş çıktıdır: `python3 tool/audio/build_mac_ses.py <kaynak> assets/audio/mac_ses` (ffmpeg `aac_at` +
numpy / scipy; dosyalar tek tek; yeniden koşunca bayt bayt aynı). Yukarıdaki hatla aynı adımlar: baş sessizliği kırp → düzey
→ tepe sınırı → son kırpma → sönüş → AAC `.m4a`. Kod kaydı `MacSesGrup` (`lib/features/match/mac_ses/mac_ses_kural.dart`);
`SoundCue` DEĞİL — açılışta önbelleğe alınmaz, yalnız maç odasında (bayrak `MAC_SES_D2`) yüklenir. Katalog
`tool/audio/katalog.json` (`mac_ses/<ad>`); bekçiler `test/ses_katalog_test.dart` + `test/mac_ses_d2_varlik_test.dart`.

| Sınıf | Dosya | Düzey hedefi | Tepe | Kanal / hız |
|---|---|---|---|---|
| vuruş (pas, uzun vuruş, şut, kafa, eldiven, kaleci uçuşu, direk, ağ, kayma, düşme) | 26 | ETKİN bölüm −20 (K-ağırlıklı; arayüz yöntemi) | ≤ −3 dBTP, sığmayan indirilir (sınırlayıcı yok) | mono 64 kbps |
| düdük | 5 | −16 LUFS («an» sınıfı) | 4× sınırlayıcı, ≤ −3 dBTP | korelasyon > 0,95 mono 64, değilse stereo 96 |
| tribün tepkisi | 9 | −22 LUFS (kural 1) | 4× sınırlayıcı, ≤ −3 dBTP | stereo 64 kbps |

- Vuruşlarda düzey K-ağırlıklı ölçülür (BS.1770 süzgeci): kaynakların çoğunda enerji 60 Hz'in altında (`uzun_vurus_1` %92,
  `sut_1` %84, `sut_4` %76, `kaleci_ucus_2_kisa` %93) — ağırlıksız RMS duyulan kısmı değil gümlemeyi hizalardı. Tepeye
  sığdırılan beş dosya (`pas_2`, `eldiven_2`, `ag_2`, `kayma_2`, `dusme_2`) hedefin 1,3-3,5 dB altında kaldı; `kafa_3`
  (−22,0) ve `dusme_1` (−21,2) kodlama sonrası ölçümde saptı (çok kısa olay).
- Vuruşlarda son kırpma olayın kendi tepesine göre (−40 dB; `trim_tail_rel`): yükselen zemin ve dosya sonu tıkı (`sut_2`,
  `kafa_1`) dışarıda kalır. Baş sessizliği: `pas_3` 0,78 · `kaleci_ucus_1` 0,29 · `pas_1` / `eldiven_2` 0,20 sn kırpıldı.
- **Pakete GİRMEYEN iki kaynak** (ölçüyle ses taşımıyor): `eldiven_1` — enerjinin %99'u 60 Hz altında, 150 Hz üstü etkin
  düzey −66 dBFS; `eldiven_3` — olay yok, düz gürültü (olay / zemin 14 dB, tepe −39 dBFS; hedefe +39 dB gerekirdi). Eldiven
  grubu tek varyant (`eldiven_2`).
- **Sessiz ama temiz, yükseltildi:** `kafa_1` +31 dB (kaynak tepe −35 dBFS; olay / zemin 48 dB, tayfı `kafa_2` gibi 110-120 Hz
  ağırlıklı), `kafa_3` +20, `pas_4` +14, `dusme_2` +11, `ag_2` +11 dB. Yükseltme sonrası zemin ≤ −56 dBFS.
- **Tek vuruşa kesilen iki kaynak** (`TEK_OLAY`): `kafa_2` (kaynakta 0,08 ve 1,25 sn'de iki eşit vuruş) ve `pas_1` (0,23 ve
  1,28 sn; ilki 11 dB alçak) — yalnız İLK vuruş kaldı, düzey ona göre eşitlendi (0,19 ve 0,28 sn). `kaleci_ucus_1` (0,31 ve
  0,79 sn: uçuş + yere iniş) olduğu gibi.
- **Bilinen (dokunulmadı):** kaynakta kırpılma izi (tam ölçekte örnekler) — tribün tepkilerinde 3-439 örnek (en uzun koşu 10
  örnek), `duduk_kisa_1` 52, `sut_1` 34: düzey indirildi ama kaynaktaki bozulma kalır · kaynak 128 kbps mp3: ikinci kayıplı
  kodlama · hiçbir dosya DİNLENMEDİ (düzey, tepe, süre ölçüyle).
- Paket notu: dosyalar bayraktan bağımsız bütün profillerin paketine girer (+507.206 bayt ≈ 495,3 KB); web'de yalnız
  çalınacağı zaman indirilir. Tavanlar (karar K24-A, 2026-11-25): `kMaxAudioKb` 4.900 → 5.300 KB, `assets/` toplamı 64 → 65 MiB.

### Önce → sonra (kodlanmış dosyada; `ffmpeg ebur128`, etkin düzey betikteki `etkin_duzey`)

Sütunlar: süre sn · LUFS (0,45 sn'den kısa dosyada —) · K-ağırlıklı etkin düzey · tepe dBTP · KB.

| Dosya | Sınıf | Önce (mp3) | Sonra (m4a) | Not |
|---|---|---|---|---|
| `pas_1` | vuruş | 2,00 · −27,9 · −21,9 · −8,6 · 49,0 | 0,28 · — · −20,0 · −6,2 · 3,2 | mono 64; baş −0,20 sn; yalnız ilk vuruş |
| `pas_2` | vuruş | 1,00 · −28,0 · −21,3 · −2,8 · 33,5 | 0,44 · — · −22,3 · −4,1 · 4,3 | mono 64; baş −0,05 sn; tepeye sığdırıldı (-2.4 dB) |
| `pas_3` | vuruş | 2,00 · −23,4 · −16,4 · −5,7 · 49,0 | 0,21 · — · −20,0 · −9,1 · 2,5 | mono 64; baş −0,78 sn |
| `pas_4` | vuruş | 1,00 · −34,8 · −34,3 · −18,1 · 33,5 | 0,91 · −23,5 · −19,8 · −3,8 · 7,5 | mono 64 |
| `uzun_vurus_1` | vuruş | 1,00 · −17,5 · −16,6 · −0,4 · 33,5 | 0,58 · −23,6 · −20,8 · −3,3 · 4,6 | mono 64 |
| `uzun_vurus_2` | vuruş | 1,00 · −14,2 · −13,2 · −0,3 · 33,5 | 0,51 · −22,6 · −20,1 · −6,5 · 4,5 | mono 64 |
| `sut_1` | vuruş | 1,00 · −17,8 · −12,3 · 0,4 · 33,5 | 0,30 · — · −20,1 · −6,7 · 3,2 | mono 64 |
| `sut_2` | vuruş | 1,00 · −17,1 · −11,1 · 0,3 · 33,5 | 0,23 · — · −20,8 · −9,0 · 2,7 | mono 64 |
| `sut_3` | vuruş | 1,00 · −21,4 · −18,2 · −3,0 · 33,5 | 0,42 · — · −20,1 · −5,0 · 3,8 | mono 64 |
| `sut_4` | vuruş | 2,00 · −16,9 · −15,6 · −1,2 · 49,0 | 0,65 · −23,1 · −20,0 · −6,5 · 5,7 | mono 64 |
| `kafa_1` | vuruş | 1,00 · −52,2 · −51,0 · −35,2 · 33,5 | 0,39 · — · −20,2 · −5,1 · 3,9 | mono 64 |
| `kafa_2` | vuruş | 2,00 · −18,1 · −11,4 · −1,1 · 49,0 | 0,19 · — · −20,0 · −9,4 · 2,2 | mono 64; baş −0,08 sn; yalnız ilk vuruş |
| `kafa_3` | vuruş | 1,00 · −41,4 · −39,9 · −24,3 · 33,5 | 0,44 · — · −22,0 · −6,7 · 4,1 | mono 64 |
| `eldiven_1` | vuruş | 0,48 · −53,4 · −56,5 · −32,7 · 25,3 | **pakette YOK** — enerjinin %99'u 60 Hz altında; 150 Hz üstü etkin düzey −66 dBFS (duyulur içerik yok) |  |
| `eldiven_2` | vuruş | 1,00 · −24,4 · −19,9 · −2,5 · 33,5 | 0,39 · — · −21,4 · −4,7 · 4,1 | mono 64; baş −0,20 sn; tepeye sığdırıldı (-1.3 dB) |
| `eldiven_3` | vuruş | 1,00 · −58,2 · −59,1 · −39,0 · 33,5 | **pakette YOK** — olay yok: düz gürültü (olay / zemin 14 dB, tepe −39 dBFS); hedefe +39 dB gerekir |  |
| `kaleci_ucus_1` | vuruş | 2,00 · −24,3 · −17,3 · −1,9 · 49,0 | 1,58 · −30,2 · −20,1 · −4,4 · 13,0 | mono 64; baş −0,29 sn |
| `kaleci_ucus_2_kisa` | vuruş | 0,48 · −23,4 · −21,2 · −4,6 · 25,3 | 0,35 · — · −20,0 · −3,5 · 3,6 | mono 64 |
| `direk_1` | vuruş | 2,00 · −31,3 · −29,9 · −14,2 · 49,0 | 1,37 · −24,3 · −20,2 · −4,4 · 9,8 | mono 64 |
| `direk_2` | vuruş | 3,00 · −25,1 · −22,3 · −6,7 · 64,5 | 1,70 · −25,2 · −20,3 · −5,4 · 12,2 | mono 64 |
| `ag_1` | vuruş | 1,00 · −28,7 · −25,6 · −9,0 · 33,5 | 0,79 · −26,3 · −20,2 · −5,0 · 6,7 | mono 64 |
| `ag_2` | vuruş | 1,00 · −33,6 · −31,8 · −12,8 · 33,5 | 0,28 · — · −21,3 · −4,1 · 3,0 | mono 64; tepeye sığdırıldı (-1.2 dB) |
| `kayma_1` | vuruş | 2,00 · −16,5 · −18,8 · −1,5 · 49,0 | 1,67 · −19,9 · −20,0 · −2,9 · 12,8 | mono 64; baş −0,13 sn |
| `kayma_2` | vuruş | 1,00 · −19,0 · −21,0 · −3,5 · 33,5 | 0,84 · −21,5 · −21,4 · −4,8 · 6,5 | mono 64; tepeye sığdırıldı (-1.3 dB) |
| `kayma_3` | vuruş | 2,00 · −14,7 · −17,6 · −2,4 · 49,0 | 1,83 · −20,0 · −20,0 · −5,1 · 14,4 | mono 64; baş −0,10 sn |
| `dusme_1` | vuruş | 1,00 · −18,1 · −12,2 · 0,5 · 33,5 | 0,51 · −30,1 · −21,2 · −8,7 · 4,8 | mono 64 |
| `dusme_2` | vuruş | 1,00 · −35,8 · −33,2 · −14,1 · 33,5 | 0,70 · −27,1 · −23,5 · −3,9 · 6,1 | mono 64; tepeye sığdırıldı (-2.1 dB) |
| `dusme_3` | vuruş | 2,00 · −17,9 · −16,2 · −0,1 · 49,0 | 1,14 · −25,3 · −20,0 · −3,8 · 9,8 | mono 64; baş −0,12 sn |
| `duduk_kisa_1` | düdük | 2,00 · −4,2 · −6,5 · 1,6 · 49,0 | 2,02 · −16,1 · −18,3 · −10,0 · 21,7 | stereo 96 |
| `duduk_kisa_2` | düdük | 1,00 · −5,9 · −6,4 · 0,0 · 33,5 | 1,02 · −16,1 · −13,6 · −7,0 · 7,8 | mono 64 |
| `duduk_kisa_3` | düdük | 1,00 · −5,3 · −5,9 · −0,2 · 33,5 | 1,02 · −16,0 · −13,5 · −7,9 · 7,7 | mono 64 |
| `duduk_devre_1` | düdük | 2,00 · −3,6 · −6,2 · 0,3 · 49,0 | 1,67 · −16,0 · −15,6 · −9,1 · 13,4 | mono 64 |
| `duduk_devre_2` | düdük | 4,00 · −6,7 · −9,3 · 0,0 · 80,4 | 4,02 · −16,1 · −15,4 · −6,5 · 30,3 | mono 64 |
| `tribun_ooh_1` | tribün | 3,00 · −8,1 · −11,9 · 0,3 · 47,8 | 2,95 · −22,3 · −26,0 · −12,8 · 22,9 | stereo 64 |
| `tribun_ooh_2` | tribün | 3,00 · −7,7 · −11,2 · 0,4 · 47,8 | 3,02 · −22,2 · −25,5 · −12,7 · 22,9 | stereo 64 |
| `tribun_ooh_3` | tribün | 3,00 · −7,8 · −10,3 · 0,8 · 47,8 | 2,93 · −21,9 · −24,6 · −12,9 · 24,6 | stereo 64 |
| `tribun_alkis_1` | tribün | 3,00 · −10,7 · −13,7 · 0,5 · 47,8 | 3,02 · −22,3 · −25,2 · −10,3 · 25,6 | stereo 64 |
| `tribun_alkis_2` | tribün | 3,00 · −12,0 · −15,2 · 0,0 · 47,8 | 2,97 · −22,3 · −25,5 · −9,3 · 27,6 | stereo 64 |
| `tribun_beklenti_1` | tribün | 4,00 · −7,2 · −10,4 · 0,9 · 63,7 | 3,97 · −22,2 · −25,4 · −11,8 · 31,1 | stereo 64 |
| `tribun_beklenti_2` | tribün | 4,00 · −6,4 · −9,7 · 0,9 · 63,7 | 3,85 · −22,3 · −25,7 · −13,3 · 30,8 | stereo 64 |
| `tribun_yuhalama_1` | tribün | 4,00 · −7,5 · −10,7 · 0,8 · 63,7 | 4,02 · −22,5 · −25,5 · −12,3 · 31,1 | stereo 64 |
| `tribun_yuhalama_2` | tribün | 4,00 · −10,3 · −13,1 · 1,1 · 63,7 | 3,97 · −22,2 · −25,0 · −10,2 · 39,1 | stereo 64 |

**Toplam: 42 kaynak 1.875.575 bayt (1.831,6 KB) → 40 dosya 507.206 bayt (495,3 KB).** Sınıf başına: vuruş 158,7 KB · düdük
80,9 KB · tribün tepkisi 255,7 KB. Düzey yayılımı önce → sonra: vuruş (K-etkin) −51,0 … −11,1 → −23,5 … −19,8 · düdük (LUFS)
−6,7 … −3,6 → −16,1 … −16,0 · tribün (LUFS) −12,0 … −6,4 → −22,5 … −21,9. En yüksek tepe +1,6 → −2,9 dBTP.

## Maç seremonisi D7 (2026-11-27) — yeni dosya YOK

Prototipin («SEZONO Maç Gecesi» `dist/s/`) dört seremoni sesi paketteki dosyalarla bayt bayt aynı (`cmp`): `toren.mp4` =
`toren.m4a` · `kalp.mp4` = `imza_gecesi/ort_kalp_atisi.m4a` · `anons_cikis.mp4` = `imza_gecesi/an_anons_cikis_tr.m4a` ·
`an_konfeti.mp4` = `imza_gecesi/an_konfeti.m4a`. Kod kaydı `MacSeremoniKlip` (`lib/features/match/mac_ses/mac_seremoni_ses.dart`)
var olan `SoundCue` / `ImzaGecesiCue` kayıtlarını kullanır; pakete 0 bayt, yeniden kodlama yok. Zaman çizelgesi:
`docs/rules/MAC_YAYIN_REJISI_FE.md` kural 88.
Ek dilim (2026-11-28): ışık gösterisinde `mac_ses/tribun_beklenti_1`, çıkışta `imza_gecesi/trb_cikis`, takım fotoğrafında
`imza_gecesi/an_flas` — yine paketteki dosyalar, 0 bayt.

## SES V2 (`v2/`, 2026-12-02 — bayrak `SES_V2`; `docs/rules/SES_SISTEMI_FE.md` kural 25)

Kaynak: ElevenLabs (SFX v3 + Music v2.5; akış `qy26aNsPDUV8Rpz9iiJz`), hamlar `~/Downloads/SEZONO_SES/ham/` (189 üretim, 128 kbps mp3).
Bu klasördekiler işlenmiş çıktıdır: `python3 tool/audio/build_ses_v2.py` (numpy / scipy + ffmpeg `aac_at`; yardımcılar
`tool/audio/ses_v2/dsp.py`). Kod kaydı: `SoundCue.v2` · `UiSesV2` · `ImzaGecesiCue.v2` · `MatchBed.v2File` (`sound_service.dart`) ·
`kMacSesV2` / `SesV2An` (`mac_ses_v2.dart`) · `MusicDirector.menuTemaV2`. Yalnız bayrak açıkken yüklenir; bayrak web + kapalı-test + mağazada açık
(79 `.m4a`, 3.037 KB + `spiker_zaman.json`). Üretim sırasında dosyalar DİNLENMEDİ — hedefler ölçüyle tutturuldu; **İskender 2026-12-02'de
dinleyip onayladı** («bu sesler daha iyi»). Aday listesi ve yedekler `~/Downloads/SEZONO_SES/03_adaylar.md`. İmza Gecesi teması V2'de `v2/muz_tema`.
Müzik lisansı koşullu (ElevenLabs Music Terms: «Indie Game» eşiği) — `docs/rules/SES_SISTEMI_FE.md` TODO.

| Sınıf | Dosya | Hedef | Kodlama |
|---|---|---|---|
| arayüz (dokunma, seçim, onay, uyarı, geçiş, perde, kart, para, bildirim, başarı) | 16 | K-ağırlıklı etkin −30 (tık) … −19 dB; 250 Hz üstü pay ≥ %75; ≤ −2,5 dBTP | mono 64 kbps |
| anlar + İmza Gecesi / Tek Top (çekiç, kötü haber, imza, top sekmesi, kanat, telefon, ekol ×4, kalp atışı) | 11 | etkin −17 … −23 dB; alt uçlu kaynaklarda harmonik taşıma (180-900 Hz) | mono 64 kbps |
| açılış (`acilis` 12,0 sn · `acilis_kisa` 3,0 sn) | 2 | −16 LUFS, ≤ −2 dBTP; v3 vuruş anları aynen | stereo 96 kbps |
| menü teması (`muz_tema` 44,1 sn) + maç sonu vurguları | 3 | −17 / −15 / −17 LUFS | stereo 96 kbps |
| tribün yatakları (`trb_sakin` 41 sn · `trb_gerilim` 37 sn · `trb_cosku` 32 sn) | 3 | −20 LUFS; 2-6 kHz payı %8 / %13 / %14; dikiş örnek düzeyinde sürekli | stereo 72 kbps |
| tribün tek seferlikleri (gol ×2, yenen gol, ooh ×3, alkış ×2, beklenti ×2, yuhalama ×2, çıkış) | 13 | −18 LUFS (gol −14,5 · çıkış −16) | stereo 64-96 kbps |
| saha sesleri (pas ×4, şut ×3, uzun vuruş ×3, kafa ×2, ağ ×3, direk ×2, eldiven ×2, kaleci uçuşu ×2, kayma ×3, düşme ×3, düdük ×4) | 31 | etkin −18 dB (pas −19), düdük −16 LUFS; 250 Hz üstü pay ≥ %40-80 | mono 64 kbps |

- Tribün: iki farklı üretim eşit güçlü çapraz geçişle tek döngü (2,5 sn), 3 sn pencereli düzleyici (yinelenen yüksek «olay» törpülenir),
  yüksek raf (+5 … +6,5 dB @ 2,2 kHz) + zarf-izleyen «hava» katmanı (5-12 kHz). Ham üretimlerde 6 kHz üstü pay ≈ %0,1 idi.
- Saha sesleri: ham üretimlerin enerjisi 80-250 Hz'de (%60-90); 130 Hz yüksek geçiren + yüksek rafla 250 Hz üstü pay hedefe çekildi.
  `kafa_2` eldiven kaynağından, `pas_2` / `pas_4` şut / uzun vuruş kaynağından türetildi (kendi üretimleri sessiz ya da alt uçta).
- Seçim sesleri ve ekol vurguları yeniden örneklemeyle Re majör akor seslerine perdelendi (Fa♯5 · La5 · Re6; Re4 · Fa♯4 · La4 · Re5).
- `spiker_zaman.json`: `assets/voice/tr` kliplerinin süre + baş / son sessizliği (ms) — `python3 tool/audio/spiker_zaman.py assets/voice/tr assets/audio/v2/spiker_zaman.json`.

## Sahne Dünyası (2026-12-23) — `sahne/`
Dört ortam sesi: `ort_yol` (otobüs içi, 10 sn), `ort_ucus` (kabin, 8 sn), `ort_acik_hava` (rüzgâr ve uzakta kuş, 15 sn), `ort_yagmur` (yağmur, 12 sn). Kayıt ya da ücretli
üretim değildir; `python3 tool/audio/sahne_ortam.py` hesaplar ve kodlar (mono, 24 kHz, 16 kbps; yağmur 24 kbps). Döngünün başı sonuna oturur.
