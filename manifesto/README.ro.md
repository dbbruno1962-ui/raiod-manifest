[English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Română** · [Polski](README.pl.md)

> **Starea traducerii:** traducere completă a versiunii 0.2; se solicită revizuire tehnică de către un vorbitor nativ. Până atunci, [textul italian](README.it.md) este referința.

# R.AI.O.D.
**Research AI Open Source Developers**  
*Inteligență distribuită · Cunoaștere partajată · Sursă deschisă*

## Manifest și foaie de parcurs preliminară — v0.2

### Viziunea
R.AI.O.D. propune o inițiativă comunitară deschisă și non-profit care studiază dacă se poate construi o infrastructură AI distribuită folosind resurse informatice existente. Calculatoare neutilizate, stații de lucru, servere mici și dispozitive eterogene ar putea contribui voluntar, păstrând controlul local asupra resurselor și datelor.

Scopul nu este imitarea unui centru de date comercial și nici promisiunea unei „AI globale”, ci testarea, prin experimente reproductibile, a unei arhitecturi bazate pe calcul distribuit, cunoaștere partajată și—numai dacă se dovedește sustenabilă—învățare cooperativă. Ipotezele, prototipurile și rezultatele verificate rămân distincte. Securitatea, confidențialitatea, energia, guvernanța și utilitatea trebuie măsurate.

### Strategia C — dezvoltare paralelă minimă
Versiunea 0.2 dezvoltă împreună două componente inseparabile:

1. Un **worker minim** care execută doar sarcini limitate, declarate și reproductibile, cu consimțământ revocabil, control local și limite explicite pentru CPU, memorie, stocare, rețea și timp.
2. Un **registru verificabil al sarcinilor** care consemnează identitatea, specificația, intrările, versiunea software, atribuirea, starea, ieșirile, dovezile verificării și timpii, fără date personale inutile.

Fără registru, rezultatele workerului ar fi greu de auditat; fără worker, registrul ar rămâne teoretic. Dezvoltarea lor comună permite testarea timpurie a fiabilității, provenienței și reproductibilității. Un coordonator ușor poate atribui sarcini, dar nu trebuie să dețină date locale sau să devină un punct de încredere nedocumentat.

### Primul experiment verificabil
Primul obiectiv nu este rularea sau antrenarea modelelor mari. Trebuie demonstrat că câteva noduri eterogene pot finaliza o sarcină inofensivă și independentă, se pot opri și relua, pot produce rezultate identificabile și pot permite verificare independentă. Specificația, hash-urile artefactelor, versiunile și rezultatul verificării trebuie înregistrate. Jurnalele trebuie minimizate și să nu conțină secrete sau date personale.

## Foaie de parcurs

### Faza 0 — Interes și inventar voluntar
- Publicarea manifestului și colectarea expresiilor de interes fără obligații.
- Inventarierea anonimă sau pseudonimă a hardware-ului, competențelor, conectivității, disponibilității și energiei.
- Definirea metricilor, modelului de amenințări, regulilor inițiale de guvernanță și criteriilor de oprire.

**Rezultat așteptat:** imagine realistă a resurselor și protocol experimental revizuibil.

### Faza 1 — Worker minim și registru verificabil
- Specificarea protocolului, formatului sarcinilor și stărilor registrului.
- Construirea workerului și coordonatorului experimental cu izolare și limite.
- Gestionarea întreruperilor, duplicării controlate, nodurilor offline și rezultatelor invalide.
- Verificarea independentă a ieșirilor și măsurarea performanței, rețelei și energiei.

**Rezultat așteptat:** dovadă reproductibilă că un grup mic de calculatoare poate colabora controlabil.

### Faza 2 — Rețea distribuită voluntară
- Admiterea controlată a nodurilor la distanță prin comunicații autentificate și criptate.
- Planificarea după capacitate, disponibilitate și preferințe locale.
- Aplicarea izolării, actualizărilor verificabile, revocării și răspunsului la incidente.
- Studierea nodurilor nesigure, rezultatelor false și indisponibilității.

**Rezultat așteptat:** rețea experimentală cu participanți intermitenți, fără pierderea controlului local sau a verificabilității.

### Faza 3 — Memorie și cunoaștere cooperativă
- Păstrarea memoriei local și partajarea cunoașterii numai explicit și voluntar.
- Înregistrarea provenienței, consimțământului, versiunilor, dovezilor și condițiilor de reutilizare.
- Validarea și deduplicarea contribuțiilor, cu corectare sau revocare unde este cazul.
- Evaluarea integrării cu modele și instrumente AI deschise.

**Rezultat așteptat:** bază cooperativă de cunoaștere fără centralizarea automată a datelor private.

### Faza 4 — Cercetare privind învățarea distribuită
- Evaluarea învățării federate și a tehnicilor compatibile cu hardware-ul disponibil.
- Studierea agregării, sincronizării, atacurilor, confidențialității și protecției contribuțiilor.
- Compararea beneficiilor măsurate cu costurile energetice, de calcul și rețea.

**Rezultat așteptat:** dovezi experimentale privind forme utile și sustenabile de învățare cooperativă.

Finalizarea unei faze nu garantează fezabilitatea următoarei. Fiecare fază se poate încheia cu un rezultat negativ documentat.

## Cerințe orientative pentru workerul inițial

| Resursă | Minim experimental | Recomandat |
|---|---|---|
| CPU | x86-64 sau ARM64, 2 nuclee | 4+ nuclee |
| RAM | 2 GB | 8 GB sau mai mult |
| Spațiu liber | 5 GB | 20 GB sau mai mult |
| Sistem | Linux pe 64 de biți | Linux actualizat |
| Rețea | conexiune de ieșire | conexiune stabilă |
| GPU | nu este necesar | opțional |
| Disponibilitate | ocazională | câteva ore pe zi |

Pragurile vizează sarcini inițiale ușoare și independente, nu modele lingvistice mari. Testele le pot modifica; și hardware-ul inferior poate fi declarat pentru roluri viitoare de suport.

## Principii fundamentale
1. Participare liberă, informată și revocabilă.
2. Cod, protocoale și decizii documentate deschis; licențele explicite urmează să fie alese.
3. Proprietate și control local asupra resurselor.
4. Minimizarea datelor și nicio colectare automată de date personale.
5. Securitate prin proiectare, izolare, proveniență și verificare independentă.
6. Reutilizarea hardware-ului numai când are sens tehnic și energetic.
7. Documentație publică, metrici clare și proceduri reproductibile.
8. Nicio dependență obligatorie de un singur furnizor comercial de AI.
9. Guvernanță transparentă, contestabilă și rezistentă la concentrarea puterii.
10. Niciun rezultat sau beneficiu pretins fără dovezi proporționale.

## Invitație
Sunt binevenite persoanele interesate de cercetare, dezvoltare, securitate, traducere, guvernanță, experimentare și evaluare critică. În această etapă nu se solicită investiții, donații de hardware sau instalări.

**Câte resurse și competențe am putea reuni voluntar pentru a verifica această idee?**

*R.AI.O.D. — De la puterea de calcul neutilizată la inteligența partajată.*
