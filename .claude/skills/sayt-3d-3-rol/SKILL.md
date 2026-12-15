---
name: sayt-3d-3-rol
description: Biznes uchun bitta sahifali 3D sayt (index.html, Three.js + GSAP CDN) yasash — 3 rol usulida: Dizayner (frontend-design), Animator (threejs-*, gsap-*, choreograph), Tekshiruvchi (brauzerda kompyuter va telefon o'lchamida skrinshot, 3 marta aylantirish). Foydalanuvchi "sayt qil", "3D sayt", "landing", "bir sahifali sayt", "сайт", "3Д сайт" desa yoki biznes nomi + 3D obyekt bersa ishlat.
---

# Claude bilan 3D sayt: 3 ta rol, 1 ta prompt

Manba: "SAYT · Claude + 3 rol" qo'llanmasi. Sayt bitta 3D obyekt atrofida quriladi.

## 0. Kirish ma'lumoti

Foydalanuvchidan 3 narsa kerak (berilmagan bo'lsa — bitta xabarda so'ra, keyin boshqa savol berma):

1. **[BIZNES NOMI VA JOYI]** — masalan: "Samarqanddagi Tandir degan novvoyxona"
2. **[ISH VAQTI, MANZIL, TELEFON]** — saytdagi ma'lumotlar
3. **[OBYEKT TAVSIFI: shakli, rangi, naqshi]** — oddiy shaklli buyum osonroq chiqadi

Obyekt misollari:
- Mobilograf — telefon, skrollda qismlarga ajralib, qayta yig'iladi
- Atir do'koni — qirrali shisha flakon, ichida och sariq suyuqlik, yorug'lik o'tadi
- Zargar — oltin uzuk, bitta ko'k tosh, tosh yorug'likni sindiradi
- Choyxona — ko'k-oq paxta gulli chinni piyola, ichida ko'k choy, ustidan bug'
- Novvoyxona — yumaloq Samarqand noni, yaltiroq tillarang qobig'i, o'rtasida chekich naqshi, ustida qora sedana

## 1. Dizayner

`frontend-design` skillini **nomi bilan** chaqir (chaqirilmasa ishlatilmaydi). Avval qisqa dizayn rejasi tuz:
- shrift;
- 4–6 rang — rangni **obyektning o'zidan** ol;
- har bo'lim joylashuvi;
- bitta esda qoladigan lahza.

Rejani o'zing tasdiqla, foydalanuvchidan so'rama.

## 2. Animator

- `threejs-*` skillari (fundamentals, geometry, materials, lighting, shaders, animation, performance) — 3D obyekt haqiqiy vaqtda (real-time) ishlasin.
- `gsap-*` skillari (gsap-core, gsap-scrolltrigger, gsap-timeline) — skroll animatsiyasi: obyekt skrollda sahifa bo'ylab yurib, boshqa tomonini ham ko'rsatsin.
- `choreograph` skilli — harakatlar tartibi va ketma-ketligi.
- Yozuvlar so'zma-so'z ochilsin.

## 3. Tekshiruvchi

1. Saytni brauzerda och (Playwright, chromium).
2. Kompyuter (1440×900) va telefon (iPhone) o'lchamida **har bo'limini** rasmga ol.
3. Rasmlarni o'zing ko'rib chiq: matnni obyekt yopib qo'ymaganmi (masalan, "Piyola" → "Pivola" bo'lib qolgan holat), AI qilganga o'xshagan joylar, bo'sh/sindirilgan bo'limlar, konsol xatolari.
4. Topganini tuzat.
5. **Kamida 3 marta** shunday aylantir.

Agar `impeccable` skilli o'rnatilgan bo'lsa, AI qilganga o'xshagan joylarni topish uchun uni ham nomi bilan chaqir. O'rnatilmagan bo'lsa — usiz davom et.

## Qoidalar

- Qimmat studiya saytidek ko'rinsin: kam matn, ko'p havo.
- Foydalanuvchi bermagan raqam, mijoz yoki sharhni **o'ylab topma**.
- Savol berma, rejani o'zing tasdiqla (0-qadamdagi ma'lumot yetishmasa bundan mustasno).
- Hammasi bitta `index.html` faylda (Three.js va GSAP CDN orqali), joriy papkaga saqla.
- Telefonda ham silliq ishlasin: kerak bo'lsa telefonda 3D sifatini (pixelRatio, soyalar, segmentlar) pasaytir.

## Agar yaxshi chiqmasa

- **Obyekt xunuk** — foydalanuvchidan aniq nimasi yoqmaganini so'ra ("naqshi yirikroq", "chinni yaltirab tursin"); "chiroyliroq qil" yetarli emas.
- **Sayt bo'sh ochildi** — internetni tekshir (Three.js va GSAP CDN dan yuklanadi), brauzer konsolidagi xatoni topib tuzat.
- **Telefonda sekin** — telefonda 3D sifatini pasaytir, skroll silliq bo'lsin.
- **Tezroq kerak** — ThreeUI kutubxonasidagi tayyor effektlar (tezroq, lekin obyekt yassiroq chiqadi).

## Eslatma

- Natija har safar har xil chiqadi. Topshirishdan oldin foydalanuvchiga saytni telefonda ochib, matn va raqamlarni tekshirishni ayt.
- Hamma skillni birdan o'rnatma — ba'zilari bir-biriga zid (masalan, Taste skilli 3D o'rniga surat ishlatishni aytadi).
- Ish ~15–20 daqiqa oladi va limitni ancha yeydi.
