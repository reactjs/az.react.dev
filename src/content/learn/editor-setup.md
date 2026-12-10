---
title: Redaktorun Quraşdırılması
---

<Intro>

Düzgün tənzimlənmiş redaktor kodu oxumağı daha aydın, yazmağı isə daha sürətli edə bilər. Hətta kodu yazarkən baqları tutmağınıza da kömək edə bilər! Əgər redaktoru ilk dəfə quraşdırırsınızsa və ya mövcud redaktorunuzu təkmilləşdirmək istəyirsinizsə, bir neçə tövsiyəmiz var.

</Intro>

<YouWillLearn>

* Ən populyar redaktorların hansılar olduğunu
* Kodunuzu avtomatik olaraq necə formatlayacağınızı

</YouWillLearn>

## Redaktorunuz {/*your-editor*/}

[VS Code](https://code.visualstudio.com/) bu gün istifadə olunan ən populyar redaktorlardan biridir. Onun geniş genişlənmə bazarı var və GitHub kimi populyar xidmətlərlə yaxşı inteqrasiya olunur. Aşağıda sadalanan xüsusiyyətlərin əksəriyyətini VS Code-a genişlənmə kimi əlavə etmək mümkündür ki, bu da onu çox rahat tənzimlənən edir!

React icmasında istifadə olunan digər populyar mətn redaktorlarına aşağıdakılar daxildir:

* [WebStorm](https://www.jetbrains.com/webstorm/) xüsusi olaraq JavaScript üçün hazırlanmış inteqrasiya olunmuş inkişaf mühitidir (IDE).
* [Sublime Text](https://www.sublimetext.com/) daxili olaraq JSX və TypeScript dəstəyinə, [sintaksis işıqlandırmasına](https://stackoverflow.com/a/70960574/458193) və avtomatik tamamlama funksiyasına malikdir.
* [Vim](https://www.vim.org/) istənilən növ mətnin yaradılmasını və dəyişdirilməsini çox səmərəli etmək üçün qurulmuş, yüksək səviyyədə tənzimlənə bilən mətn redaktorudur. Əksər UNIX sistemlərində və Apple OS X-də "vi" adı ilə daxili olaraq gəlir.

## Tövsiyə olunan mətn redaktoru xüsusiyyətləri {/*recommended-text-editor-features*/}

Bəzi redaktorlarda bu xüsusiyyətlər daxili olaraq mövcuddur, digərlərində isə genişlənmə əlavə etmək tələb oluna bilər. Əmin olmaq üçün seçdiyiniz redaktorun hansı dəstəyi təqdim etdiyini yoxlayın!

### Linting {/*linting*/}

Kod linterləri kodu yazarkən oradakı problemləri tapır və onları erkən mərhələdə düzəltməyə kömək edir. [ESLint](https://eslint.org/) JavaScript üçün populyar, açıq mənbəli linterdir.

* [ESLint-i React üçün tövsiyə olunan konfiqurasiya ilə quraşdırın](https://www.npmjs.com/package/eslint-config-react-app) ([Node quraşdırıldığına](https://nodejs.org/en/download/current/) əmin olun!)
* [ESLint-i rəsmi genişlənmə ilə VSCode-a inteqrasiya edin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

**Layihəniz üçün bütün [`eslint-plugin-react-hooks`](https://www.npmjs.com/package/eslint-plugin-react-hooks) qaydalarını aktivləşdirdiyinizə əmin olun.** Onlar çox vacibdir və ən ciddi baqları erkən mərhələdə tutur. Tövsiyə olunan [`eslint-config-react-app`](https://www.npmjs.com/package/eslint-config-react-app) konfiqurasiyası artıq bu qaydaları ehtiva edir.

### Formatlama {/*formatting*/}

Kodunuzu başqa bir töhfəçi ilə paylaşarkən istəyəcəyiniz ən son şey [tablar və boşluqlar](https://www.google.com/search?q=tabs+vs+spaces) mövzusunda mübahisəyə girməkdir! Xoşbəxtlikdən, [Prettier](https://prettier.io/) kodunuzu əvvəlcədən təyin edilmiş, tənzimlənə bilən qaydalara uyğun yenidən formatlayaraq səliqəyə salacaq. Prettier-i işə saldıqda bütün tablarınız boşluqlara çevriləcək — həmçinin abzaslarınız, dırnaq işarələriniz və s. konfiqurasiyaya uyğunlaşdırılacaq. İdeal quraşdırmada Prettier faylı yadda saxladığınız zaman avtomatik işə düşərək bu düzəlişləri sizin üçün dərhal edəcək.

Aşağıdakı addımları izləyərək VSCode-da [Prettier genişlənməsini](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) quraşdıra bilərsiniz:

1. VS Code-u açın
2. Quick Open-dan istifadə edin (Ctrl/Cmd+P basın)
3. `ext install esbenp.prettier-vscode` əmrini yapışdırın
4. Enter basın

#### Yadda saxlayarkən formatlama {/*formatting-on-save*/}

İdeal halda kodunuzu hər dəfə yadda saxlayanda formatlamalısınız. VS Code-da bunun üçün ayarlar mövcuddur!

1. VS Code-da `CTRL/CMD + SHIFT + P` basın.
2. "settings" yazın
3. Enter basın
4. Axtarış panelinə "format on save" yazın
5. "format on save" seçiminin işarələndiyinə əmin olun!

> Əgər ESLint konfiqurasiyanızda formatlama qaydaları varsa, onlar Prettier ilə ziddiyyət təşkil edə bilər. ESLint-in *yalnız* məntiqi səhvləri tutmaq üçün istifadə olunması üçün [`eslint-config-prettier`](https://github.com/prettier/eslint-config-prettier) istifadə edərək ESLint konfiqurasiyanızdakı bütün formatlama qaydalarını deaktiv etməyi tövsiyə edirik. Əgər pull request merge edilməzdən əvvəl faylların formatlandığını məcburi etmək istəyirsinizsə, davamlı inteqrasiya (CI) üçün [`prettier --check`](https://prettier.io/docs/en/cli.html#--check) əmrindən istifadə edin.
