NIGHT DRIVE 3D - PWA PACKAGE

Is folder mein game ko free HTTPS hosting par publish karne ke liye files hain.

FILES:
- index.html: game
- manifest.webmanifest: installable PWA details
- service-worker.js: basic app-shell cache
- icons/: app icons

FREE HOSTING (GitHub Pages):
1. GitHub par sign in karo. New repository banao, naam NightDrive3D rakho.
2. Repository ko Public rakhna hoga for GitHub Free Pages. Dhyan rahe: public repository ka code sab dekh sakte hain. Ismein password ya personal information mat daalna.
3. Is ZIP ko extract karo. Is folder ke ANDAR ki saari files/folders (index.html, manifest.webmanifest, service-worker.js, icons) repository ke root mein upload karo. Folder ko ek aur folder ke andar mat rakho.
4. Commit changes karo.
5. Repository Settings > Pages kholo.
6. Build and deployment mein Deploy from a branch select karo.
7. Branch: main aur folder: /(root) select karke Save karo.
8. Kuch minute wait karo. Pages tumhe HTTPS website address dega.

APK:
1. Website URL ko PWABuilder mein paste karo.
2. Package for stores > Android > Generate Package chuno.
3. Testing ke liye APK package download karo. PWABuilder ka current flow options ke hisaab se APK/AAB/ZIP de sakta hai.

NOTES:
- 3D engine Three.js CDN se load hota hai, isliye game ko pehli baar load karne ke liye internet chahiye.
- Service worker sirf app shell ko cache karta hai; isse full offline 3D gameplay guaranteed nahi hai.
- GitHub Pages par public hosting hoti hai. Personal information ya secret files upload mat karo.
