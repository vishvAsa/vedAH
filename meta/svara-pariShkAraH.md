+++
title = "स्वर-परिष्कारः"
unicode_script = "devanagari"
+++

अत्र विश्वास-जालस्थाने यान्त्रिक-पदपाठ-द्वारा स्वर-परिष्कृतानां तथा नवीन-यन्त्र-स्वर-युक्तानां वैदिक-ग्रन्थानां तालिका दीयते । स्वर-नियम-सुधारणे (`accenting` कौशल-संशोधने) एते सर्वे ग्रन्थाः तदाश्रिताः स्वर-कोशाश्च (`.babylon`) यथायोग्यं परीक्षणीयाः संशोधनीयाश्च (`doc-curation accent stats`) ।

## स्वर-परिष्कार-भाजः

मूलतः सस्वरेषु किन्तु मुद्रण-दोष-सन्दिग्ध-स्वर-युक्तेषु ग्रन्थेषु `पद-पाठः (यान्त्रिकः - N/P व्यत्यस्त-स्वराः)` द्वारा कृतस्य स्वर-परिष्कारस्य साङ्ख्यिकम् (आश्रित-`js_include`-पुनरावृत्तिं वर्जयित्वा; औसत-पद-संशोधनांशः = `ΣN / ΣP`):

| ग्रन्थः | स्थलम् (Repo / Path) | परीक्षित-मन्त्राः (व्यत्यस्ताः) | व्यत्यस्त-पदानि / कुल-पदानि | औसत-संशोधनांशः | स्वर-कोशः (`.babylon`) |
|---|---|---:|---:|---:|---|
| **तैत्तिरीयारण्यकम् (TA)** | `vedAH_yajuH/{content,static}/taittirIyam/sArasvata-vibhAgaH/AraNyakam/` | 1,631 (772) | 3,037 / 14,458 | **21.01%** | न (सन्दिग्ध-स्वरात्) |
| **वैखानस-मन्त्रसंहिता** | `vedAH_yajuH/content/taittirIyam/sUtram/vaikhAnasaH/mantra-saMhitA/sarva-prastutiH/` | 4,894 (3,206) | 9,071 / 51,234 | **17.71%** | न |
| **शाकल-खिलम्** | `vedAH_Rk/content/shAkalam/khilam/sarva-prastutiH/` | 507 (307) | 660 / 8,095 | **8.15%** | न |
| **काण्व-शतपथ-ब्राह्मणम् (ŚB-K)** | `vedAH_yajuH/{content,static}/vAjasaneyam/kANvam/` | 15,282 (7,682) | 14,789 / 275,317 | **5.37%** | आम् (`SB-K`) |
| **एकाग्निकाण्डम् (EK)** | `vedAH_yajuH/{content,static}/taittirIyam/sUtram/ApastambaH/gRhyam/ekAgnikANDam/` | 488 (179) | 291 / 5,800 | **5.02%** | न |
| **आश्वलायनी-अधिकमन्त्राः** | `vedAH_Rk/content/AshvalAyanI/shAkala-bhedaH/adhika-mantrAH/sarva-prastutiH/` | 212 (105) | 149 / 3,159 | **4.72%** | न |
| **काठक-संहिता (KS)** | `vedAH_yajuH/{content,static}/kAThakam/kaTha-kapiShTalAH/saMhitA/` | 2,399 (500) | 715 / 35,137 | **2.03%** | आम् (`KS`, सस्वरांशाः एव) |
| **माध्यन्दिन-शतपथ-ब्राह्मणम् (ŚB-M)** | `vedAH_yajuH/{content,static}/vAjasaneyam/mAdhyandinam/` | 21,954 (2,099) | 2,795 / 281,094 | **0.99%** | आम् (`SB-M`) |
| **मैत्रायणी-संहिता (MS)** | `vedAH_yajuH/{content,static}/maitrAyaNIyam/saMhitA/` | 23,449 (737) | 766 / 128,829 | **0.59%** | आम् (`MS`, सस्वरांशाः एव) |

- *टिप्पनी*: एतेषां शाखा-विशिष्टाः (`पद-पाठः (यान्त्रिकः - <शाखा>)`) पाठाः `vedAH_Rk`, `vedAH`, `vedAH_yajuH` इत्येतेषां साझेषु `static/.../sarvASh_TIkAH/` सञ्चिकासु अपि आश्रिताः सन्ति; तेऽपि उपरि स्व-स्व-शाखायां गणिताः ।

## स्वर-योग-भाजः

मूलतः अस्वरेषु ग्रन्थेषु वा अंशेषु पाणिनीय-व्याकरणेन वैदिक-कोश-प्रयोगैश्च नवीन-यन्त्र-स्वरेण (`विश्वास-प्रस्तुतिः ... (यन्त्र-स्वरः)` + `पद-पाठः (यान्त्रिकः)`) योजिताः पाठाः (एतेषां प्रामाणिक-स्वर-कोशाः न निर्मीयन्ते):

| ग्रन्थः | स्थलम् (Repo / Path) | यन्त्र-स्वर-मन्त्राः | कुल-पदानि |
|---|---|---:|---:|
| **पैप्पलाद-संहिता (AV-P)** | `vedAH/{content,static}/atharva/paippalAdam/` (+ साझाश्रित-`पैप्पलादम्`-पाठाः) | 8,911 | 122,004 |
| **काठक-संहिता (KS)** | `vedAH_yajuH/{content,static}/kAThakam/kaTha-kapiShTalAH/saMhitA/` | 5,680 | 88,405 |
| **वैखानस-मन्त्रसंहिता** | `vedAH_yajuH/content/taittirIyam/sUtram/vaikhAnasaH/mantra-saMhitA/sarva-prastutiH/` | 61 | 359 |
| **अथर्व-कल्पजाः (पवित्रं शतधारम्)** | `vedAH/content/atharva/paippalAdam/paddhatiH/mantrAH/kalpajAH_pavitraM_shatadhAram.md` | 24 | 312 |
| **काण्व-शतपथ-ब्राह्मणम् (ŚB-K)** | `vedAH_yajuH/{content,static}/vAjasaneyam/kANvam/` | 5 | 249 |
| **बौधायन-गृह्य-मन्त्रादि (आयुष्य-घृत-सूक्तम्)** | `vedAH_yajuH/content/taittirIyam/sUtram/baudhAyanaH/gRhyam/mantrAdi/AyuShya-ghRta-sUktam__yo_brahmA.md` | 8 | 147 |
| **मैत्रायणी-संहिता (MS)** | `vedAH_yajuH/{content,static}/maitrAyaNIyam/saMhitA/` | 9 | 12 |
| **माध्यन्दिन-शतपथ-ब्राह्मणम् (ŚB-M)** | `vedAH_yajuH/{content,static}/vAjasaneyam/mAdhyandinam/` | 3 | 11 |
| **तैत्तिरीय-ब्राह्मणम् (TB)** | `vedAH*/` | 4 | 7 |
| **तैत्तिरीयारण्यकम् (TA)** | `vedAH_yajuH/{content,static}/taittirIyam/sArasvata-vibhAgaH/AraNyakam/` | 2 | 3 |
