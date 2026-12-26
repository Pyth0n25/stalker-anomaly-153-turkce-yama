# S.T.A.L.K.E.R. Anomaly 1.5.3 — Modern Turkce Yama

> **Hakkinda / Seffaflik Notu:** Bu yama, yalnizca S.T.A.L.K.E.R. Anomaly 1.5.3 oyununu Turkce oynamak isteyen bir oyuncunun kendi kullanimi icin **yapay zeka destegiyle** sifirdan olusturdugu kisisel bir calismadir. Herhangi bir ticari amac tasimaz; oyunda goze carpan ceviri veya ifade hatalari zamanla duzeltilebilir.

**Surum:** S.T.A.L.K.E.R. Anomaly 1.5.3 (Tam Uyumlu — 138 / 138 XML Dosyasi, 23.942 Metin Satiri)  
**Kodlama:** Guvenli ASCII Turkce (`s, g, i, o, u, c`) / Windows-1251 — Ek font yamasi gerektirmez, varsayilan oyun fontlarinda bozuk/Kiril karakter cikmaz.  
**Kaynak:** Dogrudan orijinal Anomaly 1.5.3 `configs.db0` Ingilizce metinlerinden sifirdan cevrilmistir (eski 1.5.2 yamasi kullanilmamistir).

---

## Ozellikler

- **Dogal Gunumuz Turkcesi & Stalker Jargonu:** Robotik makine cevirisi yerine gruplara ozgu ses tonuyla (Loner samimi kamp dili, Bandit/Renegade sert sokak argosu, Duty/Ordu askeri disiplin, Freedom rahat/asi, Ecologist akademik, Mercs profesyonel) cevrilmistir.
- **Orijinal Evren ve Grup Adlari:** `Duty`, `Freedom`, `Monolith`, `Mercs`, `Clear Sky`, `Stalker`, `Cordon`, `Garbage`, `Pripyat`, `Bloodsucker`, `Chimera` gibi ikonik isimler korunmustur. Temel terimler tutarlidir (`Bolge`, `Artefakt`, `Anomali`, `Emisyon`, `Zula`, `Dedektor`, `Arma`).
- **%100 Otomatik Dogrulama (0 Hata):** Tum 138 XML dosyasi `validate_xml.ps1` ile gecirilmistir:
  - Birebir `<string id="...">` eslesmesi (eksik, fazla veya tekrarli ID yok)
  - Tum motor yer tutuculari (`%c[...]`, `$$ACTION_...$$`, `%s`, `%d`, `$var`, `\n`, `•`) birebir korunmustur
  - Gecerli XML yapisi (sifir cokme / CTD garantisi)

---

## Kurulum (5 Adim)

1. Oyunun kapali oldugundan emin olun.
2. *(Onerilen)* Oyun klasorunuzdeki mevcut `gamedata` klasorunun bir yedegini alin.
3. Bu klasordeki **`gamedata`** klasorunu kopyalayip **S.T.A.L.K.E.R. Anomaly 1.5.3** ana oyun klasorunuzun (`AnomalyLauncher.exe` dosyasinin bulundugu klasor) icine yapistirin.
   - *"Klasorleri birlestir / dosyalari degistir"* sorusu cikarsa **Evet** deyin.
4. Oyunun dil ayarini **English (Ingilizce)** olarak birakin (yama `gamedata\configs\text\eng` yolunu override eder).
5. Oyunu baslatin — ana menu, envanter, PDA, gorevler, diyaloglar, ansiklopedi ve dinamik haberler Turkce olarak acilacaktir.

> **Mod Organizer 2 (MO2) kullaniyorsaniz:** Bu klasoru dogrudan MO2 icinde yeni bir mod olarak ekleyip etkinlestirebilirsiniz.

## Kaldirma / Geri Alma

Yamayi tamamen kaldirmak icin oyun klasorunuzdeki `gamedata\configs\text` klasorunu silmeniz yeterlidir. Eski kayit (save) dosyalariniz etkilenmez.

---

## Dosya Kapsami Ozeti

- **Cevrilen Dosyalar (134 / 138 XML):**
  - **Arayuz, Menu, Ayarlar, Envanter, PDA, Warfare, Yukleme Ekranlari, Hata Ayiklama ve Emek Listesi:** `ui_st_*.xml`, `st_mm_*.xml`, `st_game_relations.xml`, `st_levels.xml`, `st_land_names.xml`, `st_smart_names.xml`, `st_characters.xml`, `st_addon_companion_quick_menu.xml`, `st_dialog_barter.xml`, `arszi_psy.xml`
  - **Silahlar, Zirhlar, Eklentiler, Yukseltmeler, Artefaktlar, Konteynerler, Muhimmat, Tibbi/Tuketim, Tamir ve Uretim Esyalari:** Tum `st_items_*.xml`, `st_upgrades_desc.xml`
  - **Tum Gorevler, Diyaloglar, Zulalar, Arena, Basarimlar, Altyazilar ve Dinamik PDA Haberleri:** Tum `st_quests_*.xml`, `st_dialogs*.xml`, `st_dialog_manager.xml`, `st_treasures.xml`, `st_dynamic_news.xml`, `st_closecaption*.xml`, `st_subtitles.xml`, `st_achievement.xml`, `st_npc_medkit_cry.xml`, `st_quest_rioc.xml`, `st_task_chimera_scan.xml`, `mlr_addon*.xml`
  - **Tum Ansiklopedi (17 dosya):** Tum `ui_st_encyclopedia*.xml`
  - **Isimler ve Lakaplar:** `st_generate_fnames.xml` (askeri/akademik rutbeler Turkcelestirildi, Slav ozel adlari korundu) ve `st_generate_snames.xml` (801 benzersiz Ingilizce Stalker/Bandit lakabi Turkce lakaplara cevrildi, Slav soyadlari korundu)
- **Degismeden Korunan Dosyalar (4 / 138 XML — Cevrilecek Metin Icermez / Surum Etiketi):**
  - `_color_code.xml` (0 string — yalnizca renk kodu yorumu)
  - `st_quests_pripyat.xml` (0 string — bos sablon)
  - `st_dialogs_katacomb.xml` (0 string — bos sablon)
  - `_game_version.xml` (1 string — `S.T.A.L.K.E.R. Anomaly 1.5.3`)
