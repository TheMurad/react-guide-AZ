# ⚛️ React Guide  

React öyrənənlər üçün "handbook" və lazımlı linklər -- 12.12.2025 (YENİLƏNMİR)    
## Mündəricat

  - [Rəsmi Sənədlər (Official Docs)](https://www.google.com/search?q=%23r%C9%99smi-s%C9%99n%C9%99dl%C9%99r-official-docs)
  - [İlkin Biliklər (Prerequisites)](https://www.google.com/search?q=%23ilkin-bilikl%C9%99r-prerequisites)
  - [Öyrənmə Platformaları və Kurslar](https://www.google.com/search?q=%23%C3%B6yr%C9%99nm%C9%99-platformalar%C4%B1-v%C9%99-kurslar)
  - [State İdarəetməsi (State Management)](https://www.google.com/search?q=%23state-idar%C9%99etm%C9%99si-state-management)
  - [Məlumatların Çəkilməsi (Data Fetching)](https://www.google.com/search?q=%23m%C9%99lumatlar%C4%B1n-%C3%A7%C9%99kilm%C9%99si-data-fetching)
  - [Yönləndirmə (Routing)](https://www.google.com/search?q=%23y%C3%B6nl%C9%99ndirm%C9%99-routing)
  - [Dizayn və UI Kitabxanaları](https://www.google.com/search?q=%23dizayn-v%C9%99-ui-kitabxanalar%C4%B1)
  - [Formlarla İş (Forms)](https://www.google.com/search?q=%23formlarla-i%C5%9F-forms)
  - [React Framework-ləri (SSR/SSG)](https://www.google.com/search?q=%23react-framework-l%C9%99ri-ssrssg)
  - [Testləşdirmə (Testing)](https://www.google.com/search?q=%23testl%C9%99%C5%9Fdirm%C9%99-testing)
  - [Faydalı Youtube Kanalları](https://www.google.com/search?q=%23faydal%C4%B1-youtube-kanallar%C4%B1)

-----

## Rəsmi Sənədlər (Official Docs)

React öyrənməyə başlamaq üçün ən etibarlı mənbə rəsmi dokumentasiyalardır.

  * [React.dev (Yeni Sənədlər)](https://react.dev/) - **Mütləq oxunmalıdır.** React komandası tərəfindən yenilənmiş, "Hooks" və funksional komponentlərə əsaslanan rəsmi bələdçi. Çox interaktivdir.
  * [Legacy React Docs](https://legacy.reactjs.org/) - Köhnə sənədlər. Əgər köhnə layihələrdə "Class Components" ilə işləyirsinizsə, bura baxa bilərsiniz.

## İlkin Biliklər (Prerequisites) 

React-a başlamazdan əvvəl JavaScript bilikləriniz olmalıdır.

  * [JavaScript.info](https://javascript.info/) - JS dilini dərinliyinə qədər öyrənmək üçün ən yaxşı resurs.
  * [MDN Web Docs - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) - Browser texnologiyaları üçün ensiklopediya.
  * [ES6+ Features](https://www.w3schools.com/js/js_es6.asp) - React-də tez-tez istifadə olunan `Arrow functions`, `Destructuring`, `Map/Filter` kimi mövzuları buradan təkrarlayın.

## Öyrənmə Platformaları və Kurslar

Strukturlaşdırılmış təhsil almaq istəyənlər üçün.

  * [Full Stack Open (Helsinki Universiteti)](https://fullstackopen.com/en/) - **Tövsiyə olunur.** React, Redux, Node.js və GraphQL öyrənmək üçün dünyanın ən yaxşı pulsuz açıq qaynaqlı kurslarından biri.
  * [FreeCodeCamp - React Course](https://www.google.com/search?q=https://www.freecodecamp.org/learn/front-end-development-libraries/%23react) - Praktiki tapşırıqlarla öyrənmək üçün əla platforma.
  * [Epic React by Kent C. Dodds](https://epicreact.dev/) - Peşəkar səviyyəyə çatmaq istəyənlər üçün (Ödənişli olsa da, bloqundakı məqalələr pulsuzdur).
  * [React Patterns](https://reactpatterns.com/) - React-də istifadə olunan dizayn şablonları və best-practice-lər.

## State İdarəetməsi (State Management)

Tətbiq böyüdükcə məlumatların idarə olunması çətinləşir. Bu kitabxanalar işinizi asanlaşdırır.

  * [Zustand](https://github.com/pmndrs/zustand) - Hal-hazırda ən populyar, sadə və yüngül state meneceri. Redux-dan daha sadədir.
  * [Redux Toolkit (RTK)](https://redux-toolkit.js.org/) - Sənaye standartı. Böyük korporativ layihələr üçün ən çox tələb olunan kitabxana.
  * [Context API](https://react.dev/learn/passing-data-deeply-with-context) - React-in öz daxili həlli. Kiçik və orta layihələr üçün əlavə kitabxanaya ehtiyac yoxdur.
  * [Jotai](https://jotai.org/) - Atomik state yanaşması üçün (daha çox performans yönümlü).

## Məlumatların Çəkilməsi (Data Fetching)

API-dən məlumat çəkmək və keşləmək (caching) üçün.

  * [TanStack Query (React Query)](https://tanstack.com/query/latest) - **Mütləq öyrənilməlidir.** Server state-ini idarə etmək, avtomatik yeniləmə və keşləmə üçün ən güclü alət.
  * [SWR](https://swr.vercel.app/) - Vercel tərəfindən hazırlanmış, yüngül və sürətli məlumat çəkmə kitabxanası.
  * [Axios](https://axios-http.com/) - Standart `fetch` əvəzinə daha rahat HTTP sorğuları göndərmək üçün.

## Yönləndirmə (Routing)

Tək səhifəlik tətbiqlərdə (SPA) səhifələr arası keçid üçün.

  * [React Router](https://reactrouter.com/) - React ekosisteminin ən qədim və standart router kitabxanası (v6 versiyası çox güclüdür).
  * [TanStack Router](https://tanstack.com/router/latest) - Typescript dəstəyi çox güclü olan, yeni nəsil və daha performanslı router.

## Dizayn və UI Kitabxanaları

CSS yazmaqla vaxt itirməmək və hazır komponentlər üçün.

  * [Tailwind CSS](https://tailwindcss.com/) - **Sənaye standartı.** Klass adları ilə sürətli dizayn yığmaq üçün ən populyar framework.
  * [Shadcn/ui](https://ui.shadcn.com/) - Hal-hazırda ən trend olan kitabxana. Hazır komponentləri kodunuza kopyalayıb istədiyiniz kimi dəyişə bilərsiniz (Tailwind üzərində qurulub).
  * [Material UI (MUI)](https://mui.com/) - Google-un Material Design sisteminə əsaslanan hazır komponentlər toplusu.
  * [Framer Motion](https://www.framer.com/motion/) - React tətbiqlərində peşəkar animasiyalar yaratmaq üçün ən güclü kitabxana.

## Formlarla İş (Forms)

İstifadəçidən məlumat almaq və validasiya (yoxlama) etmək üçün.

  * [React Hook Form](https://react-hook-form.com/) - Performanslı və az kodla mürəkkəb formlar yaratmaq üçün ən yaxşı seçim.
  * [Zod](https://zod.dev/) - Form validasiyası (doğrulama) üçün şema əsaslı mükəmməl kitabxana (React Hook Form ilə əla işləyir).
  * [Formik](https://formik.org/) - Daha köhnə, lakin hələ də çox istifadə olunan alternativ.

## React Framework-ləri (SSR/SSG)

Sadə React-dən daha fazlası lazım olduqda (SEO və Performans üçün).

  * [Next.js](https://nextjs.org/) - React dünyasının ən populyar framework-ü. Server-Side Rendering (SSR) və Static Site Generation (SSG) üçün bir nömrədir.
  * [Remix](https://remix.run/) - React Router komandası tərəfindən yaradılmış, veb standartlarına çox bağlı olan framework.
  * [Vite](https://vitejs.dev/) - Framework deyil, amma React layihəsi yaratmaq üçün ən sürətli alətdir (`create-react-app` artıq məsləhət görülmür, Vite istifadə edin).

## Testləşdirmə (Testing)

Yazdığınız kodun düzgün işlədiyindən əmin olmaq üçün.

  * [Vitest](https://vitest.dev/) - Vite əsaslı layihələr üçün çox sürətli Unit test aləti.
  * [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) - Komponentləri istifadəçi gözü ilə test etmək üçün standart kitabxana.
  * [Playwright](https://playwright.dev/) - E2E (End-to-End) testlər üçün müasir və güclü alət.

## Faydalı Youtube Kanalları

Videolarla öyrənməyi sevənlər üçün seçilmiş kanallar.

  * **İngiliscə:**
      * [Jack Herrington](https://www.youtube.com/@jherr) - Qabaqcıl React mövzuları və yeni texnologiyalar haqqında dərin təhlillər.
      * [Web Dev Simplified](https://www.youtube.com/@WebDevSimplified) - Qısa və konkret izahlarla mürəkkəb mövzuları sadələşdirir.
      * [Traversy Media](https://www.youtube.com/@TraversyMedia) - Böyük layihələrin sıfırdan yığılması (Tutorials).
  * **Türkcə:**
      * [Mehmet Seven](https://www.youtube.com/@MehmetSeven) - Frontend dünyası haqqında ətraflı dərslər.
      * [Adem Ilter](https://www.youtube.com/@AdemIlter) - Praktiki kodlama və sənaye təcrübələri.
      * [Protokol](https://www.google.com/search?q=https://www.youtube.com/%40protokol) - Frontend və React haqqında podkastlar və söhbətlər.

-----

**Qeyd:** Bu siyahı daim yenilənən texnologiyalara əsasən seçilmişdir. React öyrənərkən əzbərləmək əvəzinə, "niyə" və "necə" suallarına cavab axtarmağınız tövsiyə olunur. Uğurlar\!
