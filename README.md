# Predviđanje mesečne kirije stanova u SAD

Projekat poredi pojedinačne modele i ansamble u predviđanju mesečne kirije (regresija) i ispituje da li podaci o prihodu i kriminalu u gradu poboljšavaju predviđanje kada je lokacija stana već poznata.

## Autori

* Vanja Jovanović, broj indeksa 2337
* Vladan Stanković, broj indeksa 2245

## Sadržaj repozitorijuma

|Fajl|Opis|
|-|-|
|`predvidjanje-kirije.ipynb`|ceo projekat: kod, tabele, grafikoni i diskusija|
|`requirements.txt`|biblioteke i njihove verzije|
|`README.md`|ovo uputstvo|

## Podaci

Izvor: [Apartment rentals merged with socio-economics info (Kaggle)](https://www.kaggle.com/datasets/hieppham1341/apartment-rentals-merged-with-socio-economics-info)

Podaci nisu u repozitorijumu. Preuzmite CSV sa Kaggle-a i sačuvajte ga pod imenom `rentcrime.csv` u istom folderu kao notebook. Originalni fajl ima 108.120 redova i 35 kolona. Čišćenje se radi u samom notebooku.

## Pokretanje

Potreban je Python. Projekat je rađen u verziji 3.15.2.

1. Preuzmite repozitorijum i stavite `rentcrime.csv` u njegov folder.
2. Otvorite terminal u tom folderu i instalirajte biblioteke:

```
   python -m pip install -r requirements.txt
   ```

3. Pokrenite JupyterLab:

```
   python -m jupyter lab
   ```

4. Otvorite `predvidjanje-kirije.ipynb` i izaberite Kernel → Restart Kernel and Run All Cells.

Izvršavanje traje petnaestak minuta ili duže, zavisno od računara. Najduže traju podešavanje hiperparametara i stacking.

## Podešavanja za ponavljanje eksperimenta

* Slučajnost je fiksirana sa `RANDOM_STATE = 42`.
* Posle čišćenja ostaje 83.613 oglasa.
* Podela je po vremenu objave: trening je pre 19. septembra 2019. (76.421 oglas), a test od tog datuma (7.192 oglasa).
* Validacija ima dve vremenske podele, iste za sve modele: provera na februaru 2019. i provera na septembru 2019.
* Glavna metrika je MAE, u američkim dolarima.
* Sa drugim verzijama biblioteka rezultati mogu malo da se razlikuju.

## Glavni rezultati na test skupu

|Model|MAE (USD)|
|-|-|
|Stacking (finalista)|301|
|Ridge (finalista)|442|
|Baseline (medijana)|595|

* Stacking greši 141 USD manje od Ridge modela, uz 95% interval poverenja od 81 do 231 USD.
* U naknadnoj analizi Random Forest ima praktično istu grešku kao stacking (302 prema 301 USD), a obučava se mnogo brže.
* Kada je lokacija poznata, prihod i kriminal ne donose pouzdano poboljšanje najboljim modelima.
* PCA nije opravdan za konačni model.

