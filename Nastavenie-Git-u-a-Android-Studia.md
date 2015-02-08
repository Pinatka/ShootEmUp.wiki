## GitHub + Android Studio

1. Na disku si vytvoríme zložku kde chceme mať namapovaný repozitár z GitHubu
1. Spustíme Android Studio
1. Configure => Settings => Version Control => GitHub
1. Vyplníme prihlasovacie údaje a stlačíme Test
1. Ak prešlo všetko v poriadku tak sa prepneme do Configure => Settings => Version Control => Git
1. Ak je vyplnená path tak stlačíme len test. Ak nie tak vypníme lokáciu tam kde sme si nainštalovali Git for Windows "C:\Program Files (x86)\Git\cmd\git.exe" a skúsime test.
1. Nastavíme si heslo
1. Šípka späť
1. Check out project form Version Control => GitHub
1. Vcs Repository URL = https://github.com/3MGames/ShootEmUp.git
1. Parent directory si zvolíme zložku z kroku 1
1. Open an existing Android Project
1. Vybereme zložku z kroku 1¨a otvoríme požadovaný projekt
1. V Android Studiu - VCS -> Enable version Control Integration -> Git
1. VCS -> Commit changes -> Commit & Push

---
## GitHub Only
1. Vytvoríme si zložku kde chceme mať namapovaný GitHub
1. Spustíme GitHub(aplikáciu)
1. Prihlásime sa
1. Dáme continue a pri výbere repozitára dáme Skip
1. Na ľavo hore klikneme na +
1. Prepneme na "kartu" Clone
1. Vybereme 3MGames/ShootEmUp a potvrdíme
1. Otvorí sa nám okno kde vybereme zložku ktorú sme si vytvorili v kroku 1
1. Potvrdíme.

---
---TROUBLESHOOTING---

Píše niečo s JDK a system variables a pod
-Ovládacie panely, systém, rozšírené systémové nastavenia, premenné prostredia, pridáme požadované systémové premenné napr. - JAVA_HOME = C:\Program Files\Java\jdk1.8.0_31 , PATH += C:\Program Files\Java\jdk1.8.0_31\bin