# PreOp Tracker 3.0 Beta 4 — razvojna verzija

Ovo je razvojna verzija, nije konačna Beta 4.

## Sadržaj
- 18 zapisa vježbi u šest skupina.
- Jednoručno veslanje s girjom ima kompletan set od tri vizuala (početni položaj, završni položaj, anatomija).
- Kalendar podržava prijedlog, potvrdu, preskakanje i pomicanje treninga.
- Ispravljen je povrat preskočenog događaja: uređivanjem se ponovno vraća u status prijedloga; ako se promijeni datum, dobiva status pomaknuto.

## Provjere
- `node --check app.js` prolazi.
- Svi postojeći vizuali navedeni u `app.js` postoje u `assets/atlas/`.
- Ključ lokalnog spremišta ostaje `preop-v1`; ne mijenjati ga kako se ne bi odvojili postojeći podaci korisnika.

## Ograničenja
- Samo 1 od 18 vježbi trenutno ima kompletan set od tri vizuala.
- Ostalih 17 vježbi još nemaju kompletan set od tri vizuala.
- Ova aplikacija bilježi trening i raspored; ne određuje medicinsku sigurnost. Vježbe koristiti samo u skladu s uputama liječnika/fizioterapeuta.
- Prije testiranja na glavnom uređaju izvesti sigurnosnu kopiju iz Postavki.


## Approved exercise catalog update
The previous generated atlas illustrations and photo assets have been removed. The Atlas and standalone gallery now display the exact user-approved composite visual at `assets/approved-exercise-catalog.png`, unchanged and uncropped.
