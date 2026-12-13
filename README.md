# เว็บฟอนต์ภาษาไทย

[![เวอร์ชันล่าสุด](https://img.shields.io/github/v/tag/lazywasabi/thai-web-fonts?sort=semver&label=version)](https://github.com/lazywasabi/thai-web-fonts/releases) [![จำนวนการใช้รายเดือนบน jsDelivr](https://img.shields.io/jsdelivr/gh/hm/lazywasabi/thai-web-fonts?color=ff5627)](https://www.jsdelivr.com/package/gh/lazywasabi/thai-web-fonts)

รวมเว็บฟอนต์ภาษาไทย สำหรับใช้งานผ่าน CDN

- ดูข้อมูลและวิธีใช้งาน ตัวอย่างฟอนต์ และ CSS พร้อมใช้ได้บนเว็บไซต์ [**thaiwebfonts.pages.dev**](https://thaiwebfonts.pages.dev)
- ทุกฟอนต์ใช้งานเชิงพาณิชย์ได้ การใช้งานฟอนต์ต้องไม่ละเมิดสัญญาอนุญาตของแต่ละฟอนต์ ดูสัญญาอนุญาตของทุกฟอนต์ได้ในรายชื่อด้านล่าง

## การใช้งาน

### ใช้งานผ่าน CDN

ใช้ [jsDelivr](https://www.jsdelivr.com/package/gh/lazywasabi/thai-web-fonts) เพื่อใช้งานฟอนต์ผ่าน CDN ดูรายชื่อฟอนต์ทั้งหมดพร้อมคัดลอกลิงก์ CDN ได้ที่[หน้านี้](https://www.jsdelivr.com/package/gh/lazywasabi/thai-web-fonts?tab=files)

ไฟล์ฟอนต์:

```
https://cdn.jsdelivr.net/gh/lazywasabi/thai-web-fonts@7/fonts/ชื่อฟอนต์/ชื่อไฟล์.woff2
```

ไฟล์ CSS:

```
https://cdn.jsdelivr.net/gh/lazywasabi/thai-web-fonts@7/fonts/ชื่อฟอนต์/ชื่อฟอนต์.css
```

ตัวอย่างการใช้งาน:

```css
@font-face {
  font-family: 'Noto Sans Thai';
  src: url('https://cdn.jsdelivr.net/gh/lazywasabi/thai-web-fonts@7/fonts/NotoSansThai/NotoSansThai-Regular.woff2')
    format('woff2');
  font-style: normal;
  font-weight: normal;
  font-display: swap;
}
```

### การกำหนดเลขเวอร์ชัน

ผมไม่แนะนำให้ลบเลขเวอร์ชันออกจาก URL หรือใช้ `@latest` เพราะในกรณีที่มีการเปลี่ยนแปลงรูปแบบไฟล์ URL เดิมจะยังคงสามารถใช้งานได้ตามปกติ โดยสามารถตัดเลขเวอร์ชัน 2 หลักท้ายออก และใช้เลขเวอร์ชันหลักแรกอย่างเดียวได้ตามตัวอย่างด้านบน

## รายชื่อฟอนต์

### [Anakotmai](fonts/Anakotmai)

ไทยเฟซ: https://thaifaces.com/specimen/anakotmai/  
เว็บไซต์: https://futureforwardparty.org/?page_id=1242  
สัญญาอนุญาต: [Public Domain](https://futureforwardparty.org/?page_id=1242)

### [Anuphan](fonts/Anuphan)

ไทยเฟซ: https://thaifaces.com/specimen/anuphan/  
เว็บไซต์: https://www.cadsondemak.com/medias/read/design-like-a-bilingual-ibm-plex-thai  
ซอร์สโค้ด: https://github.com/cadsondemak/Anuphan  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Anuphan/blob/master/OFL.txt)

### [Athiti](fonts/Athiti)

ไทยเฟซ: https://thaifaces.com/specimen/athiti/  
เว็บไซต์: https://cadsondemak.github.io/athiti/  
ซอร์สโค้ด: https://github.com/cadsondemak/athiti  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/athiti/blob/master/OFL)

### [Bai Jamjuree](fonts/BaiJamjuree)

ไทยเฟซ: https://thaifaces.com/specimen/bai-jamjuree/  
เว็บไซต์: https://cadsondemak.github.io/Bai-Jamjuree/  
ซอร์สโค้ด: https://github.com/cadsondemak/Bai-Jamjuree  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Bai-Jamjuree/blob/master/OFL.txt)

### [Boon](fonts/Boon)

ไทยเฟซ: https://thaifaces.com/specimen/boon/  
เว็บไซต์: https://fontuni.com/boon/  
ซอร์สโค้ด: https://github.com/fontuni/boon  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/fontuni/boon/blob/master/OFL.txt)

### [BoonJot](fonts/BoonJot)

ไทยเฟซ: https://thaifaces.com/specimen/boonjot/  
เว็บไซต์: https://fontuni.com/boonjot/  
ซอร์สโค้ด: https://github.com/fontuni/boonjot  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/fontuni/boonjot/blob/master/OFL.txt)

### [BoonTook](fonts/BoonTook)

ไทยเฟซ: https://thaifaces.com/specimen/boontook/  
เว็บไซต์: https://fontuni.com/boontook/  
ซอร์สโค้ด: https://github.com/fontuni/boontook  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/fontuni/boontook/blob/master/OFL.txt)

### [BoonTook Mon](fonts/BoonTookMon)

ไทยเฟซ: https://thaifaces.com/specimen/boontook-mon/  
เว็บไซต์: https://fontuni.com/boontook/  
ซอร์สโค้ด: https://github.com/fontuni/boontook  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/fontuni/boontook/blob/master/OFL.txt)

### [Chakra Petch](fonts/ChakraPetch)

ไทยเฟซ: https://thaifaces.com/specimen/chakra-petch/  
เว็บไซต์: https://cadsondemak.github.io/Chakra-Petch/  
ซอร์สโค้ด: https://github.com/cadsondemak/Chakra-Petch  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Chakra-Petch/blob/master/OFL.txt)

### [Charm](fonts/Charm)

ไทยเฟซ: https://thaifaces.com/specimen/charm/  
เว็บไซต์: https://cadsondemak.github.io/Charm/  
ซอร์สโค้ด: https://github.com/cadsondemak/Charm  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Charm/blob/master/OFL.txt)

### [Charmonman](fonts/Charmonman)

ไทยเฟซ: https://thaifaces.com/specimen/charmonman/  
เว็บไซต์: https://cadsondemak.github.io/Charmonman/  
ซอร์สโค้ด: https://github.com/cadsondemak/Charmonman  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Charmonman/blob/master/OFL.txt)

### [Chonburi](fonts/Chonburi)

ไทยเฟซ: https://thaifaces.com/specimen/chonburi/  
เว็บไซต์: https://cadsondemak.github.io/chonburi/  
ซอร์สโค้ด: https://github.com/cadsondemak/chonburi  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/chonburi/blob/master/OFL.txt)

### [Chulabhorn Likit Display](fonts/ChulabhornLikitDisplay)

ไทยเฟซ: https://thaifaces.com/specimen/chulabhorn-likit-display/  
เว็บไซต์: https://www.cra.ac.th/th/download_fonts  
สัญญาอนุญาต: SIL Open Font License, version 1.1 (อ้างอิงจาก[คัดสรร ดีมาก](https://www.cadsondemak.com/medias/read/cra-point-of-view))

### [Chulabhorn Likit Text](fonts/ChulabhornLikitText)

ไทยเฟซ: https://thaifaces.com/specimen/chulabhorn-likit-text/  
เว็บไซต์: https://www.cra.ac.th/th/download_fonts  
สัญญาอนุญาต: SIL Open Font License, version 1.1 (อ้างอิงจาก[คัดสรร ดีมาก](https://www.cadsondemak.com/medias/read/cra-point-of-view))

### [Droid Sans Thai](fonts/DroidSansThai)

ไทยเฟซ: https://thaifaces.com/specimen/droid-sans-thai/  
สัญญาอนุญาต: [Apache License, version 2.0](https://fonts.gstatic.com/ea/droidsansthai/v4/LICENSE.txt)

### [Fahkwang](fonts/Fahkwang)

ไทยเฟซ: https://thaifaces.com/specimen/fahkwang/  
เว็บไซต์: https://cadsondemak.github.io/Fah-Kwang/  
ซอร์สโค้ด: https://github.com/cadsondemak/Fah-Kwang  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Fah-Kwang/blob/master/OFL.txt)

### [Garuda](fonts/Garuda)

ไทยเฟซ: https://thaifaces.com/specimen/garuda/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Google Sans Thai](fonts/GoogleSansThai)

ไทยเฟซ: https://thaifaces.com/specimen/google-sans/  
เว็บไซต์: https://fonts.google.com/specimen/Google+Sans?preview.script=Thai  
ซอร์สโค้ด: https://github.com/googlefonts/googlesans  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/googlefonts/googlesans/blob/main/OFL.txt)

### [Google Sans Thai Loopless](fonts/GoogleSansThaiLoopless)

ซอร์สโค้ด: https://github.com/googlefonts/googlesans-thai-loopless  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/google/fonts/blob/main/ofl/googlesansthailoopless/OFL.txt)

### [IBM Plex Sans Thai](fonts/IBMPlexSansThai)

ตัวอย่างและทดลองพิมพ์: https://thaiwebfonts.pages.dev/fonts/ibm-plex-sans-thai/  
เว็บไซต์: https://www.ibm.com/plex/  
ซอร์สโค้ด: https://github.com/IBM/plex  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/IBM/plex/blob/master/LICENSE.txt)

### [IBM Plex Sans Thai Looped](fonts/IBMPlexSansThaiLooped)

ตัวอย่างและทดลองพิมพ์: https://thaiwebfonts.pages.dev/fonts/ibm-plex-sans-thai-looped/  
เว็บไซต์: https://www.ibm.com/plex/  
ซอร์สโค้ด: https://github.com/IBM/plex  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/IBM/plex/blob/master/LICENSE.txt)

### [Itim](fonts/Itim)

ไทยเฟซ: https://thaifaces.com/specimen/itim/  
เว็บไซต์: https://cadsondemak.github.io/itim/  
ซอร์สโค้ด: https://github.com/cadsondemak/itim  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/itim/blob/master/OFL.txt)

### [K2D](fonts/K2D)

ไทยเฟซ: https://thaifaces.com/specimen/k2d/  
เว็บไซต์: https://cadsondemak.github.io/K2D/  
ซอร์สโค้ด: https://github.com/cadsondemak/K2D  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/K2D/blob/master/OFL.txt)

### [Kanit](fonts/Kanit)

ไทยเฟซ: https://thaifaces.com/specimen/kanit/  
เว็บไซต์: https://cadsondemak.github.io/kanit/  
ซอร์สโค้ด: https://github.com/cadsondemak/kanit  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/kanit/blob/master/OFL.txt)

### [Kinnari](fonts/Kinnari)

ไทยเฟซ: https://thaifaces.com/specimen/kinnari/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Kodchasan](fonts/Kodchasan)

ไทยเฟซ: https://thaifaces.com/specimen/kodchasan/  
เว็บไซต์: https://cadsondemak.github.io/Kodchasan/  
ซอร์สโค้ด: https://github.com/cadsondemak/Kodchasan  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Kodchasan/blob/master/OFL.txt)

### [KoHo](fonts/KoHo)

ไทยเฟซ: https://thaifaces.com/specimen/koho/  
เว็บไซต์: https://cadsondemak.github.io/Koho/  
ซอร์สโค้ด: https://github.com/cadsondemak/Koho  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Koho/blob/master/OFL.txt)

### [Krub](fonts/Krub)

ไทยเฟซ: https://thaifaces.com/specimen/krub/  
เว็บไซต์: https://cadsondemak.github.io/Krub/  
ซอร์สโค้ด: https://github.com/cadsondemak/Krub  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Krub/blob/master/OFL.txt)

### [LINE Seed Sans TH](fonts/LINESeedSansTH)

ไทยเฟซ: https://thaifaces.com/specimen/line-seed-sans-th/  
เว็บไซต์: https://seed.line.me/index_th.html  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](fonts/LINESeedSansTH/LICENSE.txt)

### [Loma](fonts/Loma)

ไทยเฟซ: https://thaifaces.com/specimen/loma/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Maitree](fonts/Maitree)

ไทยเฟซ: https://thaifaces.com/specimen/maitree/  
เว็บไซต์: https://cadsondemak.github.io/maitree/  
ซอร์สโค้ด: https://github.com/cadsondemak/maitree  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/maitree/blob/master/OFL.txt)

### [Mali](fonts/Mali)

ไทยเฟซ: https://thaifaces.com/specimen/mali/  
เว็บไซต์: https://cadsondemak.github.io/Mali/  
ซอร์สโค้ด: https://github.com/cadsondemak/Mali  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Mali/blob/master/OFL.txt)

### [Mitr](fonts/Mitr)

ไทยเฟซ: https://thaifaces.com/specimen/mitr/  
เว็บไซต์: https://cadsondemak.github.io/mitr/  
ซอร์สโค้ด: https://github.com/cadsondemak/mitr  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/mitr/blob/master/OFL)

### [Niramit](fonts/Niramit)

ไทยเฟซ: https://thaifaces.com/specimen/niramit/  
เว็บไซต์: https://cadsondemak.github.io/Niramit/  
ซอร์สโค้ด: https://github.com/cadsondemak/Niramit  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Niramit/blob/master/OFL.txt)

### [Norasi](fonts/Norasi)

ไทยเฟซ: https://thaifaces.com/specimen/norasi/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Noto Sans Thai](fonts/NotoSansThai)

ไทยเฟซ: https://thaifaces.com/specimen/noto-sans-thai/  
เว็บไซต์: https://fonts.google.com/noto/specimen/Noto+Sans+Thai  
ซอร์สโค้ด: https://github.com/notofonts/thai  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/notofonts/thai/blob/main/OFL.txt)

### [Noto Sans Thai Looped](fonts/NotoSansThaiLooped)

ไทยเฟซ: https://thaifaces.com/specimen/noto-sans-thai-looped/  
เว็บไซต์: https://fonts.google.com/noto/specimen/Noto+Sans+Thai+Looped  
ซอร์สโค้ด: https://github.com/notofonts/thai  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/notofonts/thai/blob/main/OFL.txt)

### [Noto Serif Thai](fonts/NotoSerifThai)

ไทยเฟซ: https://thaifaces.com/specimen/noto-serif-thai/  
เว็บไซต์: https://fonts.google.com/noto/specimen/Noto+Serif+Thai  
ซอร์สโค้ด: https://github.com/notofonts/thai  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/notofonts/thai/blob/main/OFL.txt)

### [Pattaya](fonts/Pattaya)

ไทยเฟซ: https://thaifaces.com/specimen/pattaya/  
เว็บไซต์: https://cadsondemak.github.io/pattaya/  
ซอร์สโค้ด: https://github.com/cadsondemak/pattaya  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/pattaya/blob/master/OFL.txt)

### [Pridi](fonts/Pridi)

ไทยเฟซ: https://thaifaces.com/specimen/pridi/  
เว็บไซต์: https://cadsondemak.github.io/pridi/  
ซอร์สโค้ด: https://github.com/cadsondemak/pridi  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/pridi/blob/master/OFL)

### [Prompt](fonts/Prompt)

ไทยเฟซ: https://thaifaces.com/specimen/prompt/  
เว็บไซต์: https://cadsondemak.github.io/prompt/  
ซอร์สโค้ด: https://github.com/cadsondemak/prompt  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/prompt/blob/master/OFL.txt)

### [Purisa](fonts/Purisa)

ไทยเฟซ: https://thaifaces.com/specimen/purisa/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Sarabun](fonts/Sarabun)

ไทยเฟซ: https://thaifaces.com/specimen/sarabun/  
เว็บไซต์: https://cadsondemak.github.io/Sarabun/  
ซอร์สโค้ด: https://github.com/cadsondemak/sarabun  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Sarabun/blob/master/OFL.txt)

### [Sawasdee](fonts/Sawasdee)

ไทยเฟซ: https://thaifaces.com/specimen/sawasdee/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Sriracha](fonts/Sriracha)

ไทยเฟซ: https://thaifaces.com/specimen/sriracha/  
เว็บไซต์: https://cadsondemak.github.io/sriracha/  
ซอร์สโค้ด: https://github.com/cadsondemak/sriracha  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/sriracha/blob/master/OFL.txt)

### [Srisakdi](fonts/Srisakdi)

ไทยเฟซ: https://thaifaces.com/specimen/srisakdi/  
เว็บไซต์: https://cadsondemak.github.io/Srisakdi/  
ซอร์สโค้ด: https://github.com/cadsondemak/Srisakdi  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Srisakdi/blob/master/OFL.txt)

### [Taviraj](fonts/Taviraj)

ไทยเฟซ: https://thaifaces.com/specimen/taviraj/  
เว็บไซต์: https://cadsondemak.github.io/taviraj/  
ซอร์สโค้ด: https://github.com/cadsondemak/taviraj  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/taviraj/blob/master/OFL.txt)

### [Thasadith](fonts/Thasadith)

ไทยเฟซ: https://thaifaces.com/specimen/thasadith/  
เว็บไซต์: https://cadsondemak.github.io/Thasadith/  
ซอร์สโค้ด: https://github.com/cadsondemak/Thasadith  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/Thasadith/blob/master/OFL.txt)

### [Tlwg Typewriter](fonts/TlwgTypewriter)

ไทยเฟซ: https://thaifaces.com/specimen/tlwg-typewriter/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Tlwg Typist](fonts/TlwgTypist)

ไทยเฟซ: https://thaifaces.com/specimen/tlwg-typist/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)

### [Trirong](fonts/Trirong)

ไทยเฟซ: https://thaifaces.com/specimen/trirong/  
เว็บไซต์: https://cadsondemak.github.io/trirong/  
ซอร์สโค้ด: https://github.com/cadsondemak/trirong  
สัญญาอนุญาต: [SIL Open Font License, version 1.1](https://github.com/cadsondemak/trirong/blob/master/OFL.txt)

### [Umpush](fonts/Umpush)

ไทยเฟซ: https://thaifaces.com/specimen/umpush/  
เว็บไซต์: https://linux.thai.net/projects/fonts-tlwg  
ซอร์สโค้ด: https://github.com/tlwg/fonts-tlwg  
สัญญาอนุญาต: [GNU General Public License, version 2](https://github.com/tlwg/fonts-tlwg/blob/master/COPYING)
