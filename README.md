# TForth-on-BareMetal
Türkçe Forth ile BareMetal OS üzerinde deterministik karar çekirdeği — **ürün değil, mimarinin bir katmanı.**

## Vizyon
Günümüzün stokastik ve kara kutu yapay zekâsına alternatif: **deterministik, açıklanabilir ve bare-metal seviyesinden başlayarak birlikte tasarlanmış (co-designed)** bir karar yığını.

1. **TForth:** Zig'in güvenliğiyle güçlendirilmiş, Türkçe anahtar kelimeli Forth varyantı.
2. **BareMetal OS:** Ian Seyler'in yüksek performanslı, öngörülebilir gecikmeli 64-bit exokernel'i.
3. **Deterministik AI Çekirdeği:** CAA (Compositional Agentic Architecture) ilkelerine uygun, kural tabanlı ajanlar.
4. **Küresel Zekâ Ağı (KZA):** "Wolf" (sunucular) ve "Mikorizal Mesh" (uç cihazlar) düğümleri.

## Neden?
Askeriye, tıp, finans ve kritik altyapı için kararlar **izlenebilir, tekrarlanabilir ve denetlenebilir** olmalı. LLM'ler ve GAN'lar bunu tek başına karşılayamaz. Bu proje o boşluğu **kararın çekirdeğinde** doldurmayı hedefler.

## Bu proje ne, ne değil
**Değil:** Satılacak bir işletim sistemi, "sokaktaki adama" bir ürün, Python/Odoo/PostgreSQL çalıştıran bir sunucu.
BareMetal OS'te POSIX yok, sürücü yok denecek kadar az, tek adres uzayı var. Bugünkü Ofis/Pusula yığını orada **çalışmaz**.

**Ne:** Kararın *tekrar üretilebilir çekirdeği* için bir Ar-Ge hattı. Amaç "LLM'i OS'a taşımak" değil; **aynı girdi → aynı çıktı** garantisini donanıma en yakın katmandan kanıtlayabilmek. Ürünün bir parçası değil, ürünün *iddiasının kanıt katmanı*.

## Determinizm merdiveni (bare metal nerede duruyor)
| Katman | Ne verir | Ne vermez |
|---|---|---|
| 1. Uygulama (Python) | Hız, ekosistem, Odoo entegrasyonu | Zamanlama/GC/IO gürültüsü, tam tekrar |
| 2. Kilitli çalışma zamanı (Linux + TForth-DSL) | Adım izi, denetlenebilir kural motoru | Çekirdek düzeyinde gecikme garantisi |
| 3. Öngörülebilir OS (BareMetal OS / türevi) | Sabit gecikme, arka plan gürültüsü yok, bit-bit tekrar | Ekosistem, sürücü, geliştirici hızı |
| 4. Donanım eş tasarımı (FPGA/özel çip) | Fiziksel determinizm | Sermaye, süre, tedarik |

Kural: **ihtiyaç, bir üst katmana çıkmadan çözülmeye çalışılır.** Projenin değeri 3. katmanın *gerçekten* gerektiği yerleri ayıklamasında; sırf 3. katmana çıkmak için çıkmakta değil.

## Somut kullanım yerleri (yapının parçası olarak)
1. **Denetim kanıtı / demo.** Finans, sağlık, kritik altyapı müşterisine "kararınız kara kutu değil" savunması. Forth kelimeleri saf fonksiyon: aynı olay → aynı yevmiye → aynı adım izi. **Fark:** satışta ve denetimde kanıt; R2/SDD "deterministik çekirdek" anlatısını laftan kanıta çevirir.
2. **Mikoriza edge düğümü.** Sensör, PLC, andon, tezgâh başı: öngörülebilir gecikme isteyen, Python çalıştırmak istemeyen uçlar. **Fark:** 1 sn altı tepki hedefinde OS gürültüsünü sıfırlar; assembly tabanı küçük donanımda kalır.
3. **Kendi donanımımıza geçişte referans.** Ofis sunucusu / GPU kutusu geldiğinde "en yalın katman nedir" sorusunun cevabı. **Dikkat:** üretimde doğru araç bu repo değil; Talos/Flatcar + k3s + Tinkerbell/Metal³. Bu repo o kararın *gerekçe laboratuvarı*.

## Fark yaratır mı? Dürüst cevap
- **Evet:** (a) denetlenebilirlik iddiasının kanıtı, (b) uçta gecikme ve ayak izi, (c) "neden Linux değil?" sorusuna ölçülmüş cevap.
- **Hayır:** genel ürün hızı, Odoo/Pusula özellikleri, müşteri kurulum süresi. Bunlar Linux + Python + açık ağırlıklı SLM hattında çözülür.
- **Risk:** sıfırdan OS/çip yoluna sapmak. Pusula'nın ekonomik ön kapısı (IFE) bu fikri `KD-01_SIFIRDAN_OS_CIP_100B_MODEL` kilidiyle **kapsam dışı** sayıyor; "Linux üstünde açık ağırlıklı SLM + deterministik Python çekirdeği" öneriyor. Bu yüzden proje **bütçesiz, zaman kutulu bir spike** olarak yaşar; ürün yoluna girmez.

## Kapılar (her aşamada geçmeli)
- **Anti-pattern:** ham Ethernet, 7nm ASIC/GA144, ZKIP, dalsız canlı çekirdek ezme yok. (Mevcut tasarım: UYGUN.)
- **Ekonomi:** IFE'de ürün olarak sunulmaz; Ar-Ge kaydı olarak kalır.
- **Kanıt:** her aşama QEMU'da çalışan, tekrar üretilebilir bir çıktı vermeden "tamam" sayılmaz.

## Yol haritası (spike disiplini)
1. **Aşama 0 — Kâğıt + QEMU (2 hafta, 0 TL):** `boot.forth` yorumlayıcısının Zig ile minimal hâli; QEMU'da açılış + üç kelime (`yaz`, `oku`, `topla`). Kabul: aynı imaj, iki koşu, **aynı bayt çıktısı**.
2. **Aşama 1 — Türkçe çekirdek:** Türkçe anahtar kelimeler, AIOON desteği, temel donanım kelimeleri. Kabul: bir yevmiye önerisi (borç/alacak) adım adım izlenebilir.
3. **Aşama 2 — Deterministik ajan:** CAA ilkelerine göre kural tabanlı ajan; LLM yalnız *öneri* üretir, karar Forth kelimesinde kesinleşir.
4. **Aşama 3 — Ağ:** Dağıtık görev sıralayıcı, Mikorizal Mesh protokolü. Kabul: iki düğüm, aynı olay, aynı karar.

Üst katmana (donanım eş tasarım) ancak 1–3 ölçülü kanıt verdikten ve ticari bir ihtiyaç çıktıktan sonra bakılır.

## İlk adım: `boot.forth`
Proje, TForth yorumlayıcısı çalışınca ilk yüklenen temel kelimeleri ve açılış mesajını taşıyan `boot.forth` ile başlar. İlk kabul ölçütü kod değil: **aynı imajın iki koşuda aynı çıktıyı vermesi.**

## Karar kaydı
- Ürün değil, mimari kanıt katmanı. (Bu README'nin ana kararı.)
- Ön kapı: IFE `KAPSAM_DIŞI` (KD-01) → ürün yolunda kullanılmaz.
- Anti-pattern denetimi: `UYGUN`.
- Alternatif: Linux + TForth-DSL (`turkce_dsl_derle_ve_kos`) aynı ihtiyacın çoğunu bugün karşılıyor; bu repo, kalan kısmın kanıtı için var.
