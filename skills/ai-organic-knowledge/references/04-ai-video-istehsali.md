# AI ilə video istehsalı

## Prinsiplər

1. **Keyfiyyət referansdan başlayır.** Bulanıq referans bulanıq video verir. Yalnız kəskin, yaxşı işıqlı şəkillərdən istifadə et.
2. **Məhsul şəklini hər dəfə əlavə et.** Əks halda model başqa məhsul uydurur. Real ölçüsünü də yaz ki, kliplər arasında dəyişməsin.
3. **Dəqiq rəy ver.** "Pisdir" yox, "ikinci saniyədə əl məhsulun önünü bağlayır" yaz.
4. **Bir dəfə həll et, şablon kimi saxla.** Hazır şablonlarla video vaxtı bəzi mentorlarda 2–3 saatdan 20–40 dəqiqəyə düşüb.
5. **Naməlum yer qoyma.** AI-dən aydın olmayan şeyləri əvvəlcə soruşmasını istə.

## İş axını A. Sıfırdan video

1. **Məhsul materialı:** real məhsulun təmiz, keyfiyyətli, müxtəlif bucaqlı şəkilləri və işləmə videosu.
2. **Avatar və məkan:** alıcıya uyğun yaş, geyim və ev. Yaxşı işıqlı, təbii görünən nümunələr seç. Narıncı işıqlı və süni görünənləri at. Real insanların şəklini icazəsiz istifadə etmə.
3. **İlk kadr:** avatar + məkan + məhsul. Kadrı bəyənəndən sonra videoya keç, bu kredit qənaət edir.
4. **Klip təsviri:** kim, harada, nə edir, nə vaxt danışır, kamera necə hərəkət edir, neçə saniyədir.
5. **Hazırla, yoxla, düzəlt.**
6. **Montaj et.**

### Yaxşı klip təsviri

> Handheld iPhone perspective, vertical 9:16, natural store light. A woman in her 40s pushes a cart, notices the shelf, gasps and drops her drink. Right after it falls, the camera pans quickly to the right and shows the product from @image1 on the shelf, front side visible. One continuous shot, 4 seconds.

### Prompt üçün yoxlama siyahısı

- Kamera hündürlüyü, bucağı, başlanğıcı və sonu.
- Hərəkətlərin sırası və vaxtı.
- Üz ifadəsi və baxış istiqaməti.
- Məhsulun kadrdakı yeri və ölçüsü.
- Məkan, saat və işıq.
- Hər referansın vəzifəsi: hansı şəkil məhsuldur, hansı məkandır.
- Uzunluq və format.
- Səs və danışıq varsa, dəqiq cümlə.

## İş axını B. İşləyən konsepti uyğunlaşdırmaq

Məqsəd başqasının videosunu çoxaltmaq yox, onun strukturunu öz məhsulun və materiallarınla yenidən qurmaqdır.

1. Referansı kliplərə böl: uzunluq, bucaq, hərəkət, səs, mətn.
2. Niyə işlədiyini tap: şok, maraq, mübahisə, yoxsa məhsulun özü?
3. **Dəyişən siyahısı yaz:** avatar, məkan, məhsul, geyim, mətn, musiqi.
4. Üsul seç:

| Üsul | Nə edir | Nə vaxt |
|---|---|---|
| Hərəkət köçürmə | Hərəkəti götürür, səhnəni yenidən qurur | Yeni avatar və məkan lazım olanda |
| Obyekt dəyişmə | Səhnəni saxlayır, seçilən əşyanı dəyişir | Öz videonun başqa variantını hazırlayanda |
| Yalnız məhsul şəkli ilə | Klipi təsvirdən yenidən qurur | Daha fərqli və təbii nəticə istəyəndə |

5. Yeni məhsula uyğun hərəkət istə. Hər məhsul eyni tutulmur və istifadə olunmur.
6. Yalnız fonu dəyişmək çox vaxt "orijinal deyil" kimi qiymətləndirilə bilər. Avatar, bucaq, məhsul və hərəkəti də fərqləndir.

**Pis nəticələrin çoxu qeyri-dəqiq promptdan gəlir.** Hər dəyişəni ayrıca adlandır.

## Model və ayarlar

Mentorların seçimləri fərqlidir və modellər tez dəyişir. Güncəl modelləri həmişə yoxla.

| Mövzu | Fikirlər | Praktik nəticə |
|---|---|---|
| Şəkil keyfiyyəti | Bəziləri 4K, bəziləri "çox mükəmməl" görünməsin deyə 2K orta keyfiyyət seçir | Kəskin, amma təbii olsun |
| Video modeli | Hook və danışıq üçün güclü model, sadə kliplər üçün ucuz model | Kreditini hook-a xərclə |
| İlk kadr | Bəziləri mütləq hazırlayır, bəziləri avatar və məkanı birbaşa video modelinə verir | Hər ikisini bir klipdə müqayisə et |
| Dəqiqlik | 1080p, 720p və ya 480p + böyütmə | Telefonda baxıb fərqi yoxla |
| Klip uzunluğu | Çox vaxt 2–4 saniyə, 3-2-1 kimi səhnələr daha uzun | Hərəkət bitən kimi kəs |

**Təbii görünüş üçün:** iPhone çəkilişi, bulanıq fon yox, kino işığı yox, soyuq və ya təbii işıq, yüngül əl titrəməsi.

## Keyfiyyət yoxlaması

**Hook**
- [ ] İlk kadrda nəsə baş verir?
- [ ] Səssiz baxanda da aydındır?

**Məhsul**
- [ ] Forma, rəng, ölçü və detallar referansla eynidir?
- [ ] Müştəriyə gedəcək məhsulla eynidir?
- [ ] Göstərilən funksiya realdır?

**Davamlılıq**
- [ ] Avatar, geyim, heyvan və məkan kliplər arasında eynidir?
- [ ] Hadisələrin sırası məntiqlidir?

**Gerçəklik**
- [ ] Əl, üz, ağız və diş normaldır?
- [ ] Arxadakı insanlar və yazılar pozulmayıb?
- [ ] Reaksiya inandırıcıdır?

**Montaj**
- [ ] Boş an yoxdur?
- [ ] Yazı oxunur və düymələrin altında qalmır?

**Nə qədər mükəmməl olsun?** Hook və məhsulun dəqiqliyində tələbkar ol. Kiçik fon qüsurlarına görə günlərlə gecikmə.

Reaksiya zəifdirsə, həmin davranışın real nümunəsini tap və hərəkət referansı kimi istifadə et.

## Montaj

- CapCut və ya oxşar proqram kifayətdir.
- Klipləri musiqinin vurğusuna görə kəs.
- Yazını standart platforma üslubunda, oxunaqlı qoy.
- Kiçik səhvi kəsmək, güzgüləmək və ya qısa yaxınlaşdırma ilə gizlətmək olar.

## Sürəti artırmaq

- **Konsept kitabxanası:** hər konsept üçün struktur, prompt, uzunluq və dərslər.
- **Material lövhəsi:** avatarlar, məkanlar, məhsul şəkilləri, hook mətnləri, səslər.
- **Rəy qeydi:** təkrarlanan səhvləri yaz və növbəti promptlara qayda kimi əlavə et.
- **Paralel iş:** bir klip hazırlanarkən növbətinin təsvirini yaz.
- **Rollar:** AI söhbətlərini ayır: məhsul araşdırması, konsept, prompt, keyfiyyət yoxlaması.
- Çoxlu avatar × çoxlu məkan üsulu ilə kütləvi video çıxarmaq mümkündür, amma bir-birinə çox oxşayan videolar spam sayıla bilər.

## Xərc

- Əvvəl şəkil, sonra video. Səhvi ucuz mərhələdə tap.
- Yalnız problemli klipi yenidən hazırla.
- Uğursuz nəticədə eyni promptu təkrarlama, əvvəl səbəbi tap.
- Yüksək həcmdə AI xərci aylıq minlərlə dollar ola bilər. Onu mənfəət hesabına daxil et.

## Sərhədlər

- AI aləti marka, personaj və ya real şəxsə görə imtina edirsə, bunu xəbərdarlıq kimi qəbul et və orijinal dizayna keç.
- Agentə kompüterə tam nəzarətsiz giriş vermə, icazələri məhdudlaşdır.
