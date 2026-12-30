# Quraşdırma təlimatı (Claude Code üçün)

Bu fayl istifadəçinin istəyi ilə `ai-organic-knowledge` skill-ini quran Claude Code üçündür. İstifadəçi ilə onun yazdığı dildə, sadə danış.

## 1. Skill-i yerləşdir

1. Bu repo-nu müvəqqəti qovluğa endir (`git clone --depth 1 https://github.com/cavidmw/claude-workflow`). Git yoxdursa, `https://github.com/cavidmw/claude-workflow/archive/refs/heads/main.zip` faylını endirib aç.
2. `skills/ai-organic-knowledge` qovluğunu istifadəçinin şəxsi skill qovluğuna kopyala:
   - Windows: `%USERPROFILE%\.claude\skills\ai-organic-knowledge`
   - Mac / Linux: `~/.claude/skills/ai-organic-knowledge`
3. Orada eyni adlı qovluq artıq varsa, bu yeniləmədir: istifadəçiyə de və razılığı ilə yalnız bu qovluğun fayllarını əvəz et. Başqa skill-lərə və parametrlərə toxunma.
4. Yoxla: `SKILL.md` birbaşa `ai-organic-knowledge` qovluğunun içindədir və `references` qovluğunda 10 fayl var.

Heç bir proqram, paket və ya API açarı lazım deyil.

## 2. İstifadəçini tanı

`~/.claude/ai-organic-profil.md` artıq varsa, sualları təkrar vermə. Yeniləmək istəyib-istəmədiyini soruş.

Yoxdursa, bu sualları bir-bir və ya kiçik qruplarla ver. İstifadəçi istədiyini keçə bilər:

1. Təcrübən nə qədərdir? (yeni başlayıram / məhsul test etmişəm / satışım var)
2. Hazırda məhsulun var? Varsa, nədir və linki?
3. Hansı ölkəyə satmaq istəyirsən?
4. Hansı platformalarda paylaşırsan? (TikTok, Instagram, Facebook, YouTube) Hesabların hazırdır?
5. Videoları necə hazırlayırsan? (AI alətləri, özün çəkirsən, hələ bilmirəm) Hansı alətlərin var?
6. Aylıq təxmini büdcən nə qədərdir?
7. Gündə neçə saat ayıra bilirsən?
8. Mağazan var? Ödəniş qəbul edə bilirsən?
9. Təchizatçın var?
10. İndi ən çox harada ilişmisən və ilk 30 gündə nəyə çatmaq istəyirsən?

Şifrə, API açarı, kart və ya sənəd məlumatı soruşma və profilə yazma.

## 3. Profili yaz

Cavabları qısa başlıqlarla `~/.claude/ai-organic-profil.md` faylına yaz, tarixi əlavə et. Cavab verilməyən sualı "bilinmir" kimi qeyd et, təxmin yazma. Fayl yalnız istifadəçinin kompüterində qalır.

## 4. Təhvil ver

1. Nəyin hara quraşdırıldığını bir-iki cümlə ilə de.
2. Sistemin necə işlədiyini qısa izah et: istifadəçi adi dildə soruşur, sən uyğun bilik faylını və profili oxuyub cavab verirsən.
3. Profilinə uyğun 3 hazır sual ver ki, dərhal sınasın.
4. Skill-in görünməsi üçün yeni söhbət açmağı xatırlat. Lazım olsa, `/ai-organic-knowledge` ilə çağıra bilər.
5. İstəsə, elə bu söhbətdə `SKILL.md` faylını oxuyub ilk sualına cavab ver.
