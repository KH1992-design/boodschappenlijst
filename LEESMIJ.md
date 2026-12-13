# Boodschappen-app: installatie

Je zet de app in drie stappen online: eerst Firebase (daar wordt de gedeelde lijst bewaard), dan GitHub Pages (daar staat de app zelf) en tot slot de gsm's. Reken op ongeveer 20 minuten, en doe het liefst op een computer. Je gezinsleden hoeven geen account te hebben.

## Inhoud van deze map

| Bestand | Wat het doet |
|---|---|
| `index.html` | De app zelf |
| `config.js` | Hier plak je je Firebase-gegevens (stap 1) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Zorgen dat Android de app als echte app installeert |

---

## Stap 1: Firebase (de gedeelde lijst)

1. Ga naar **https://console.firebase.google.com** en log in met je Google-account.
2. Klik op **Project maken** en noem het bijvoorbeeld `boodschappen`. Google Analytics mag je **uitzetten**.
3. Kies links in het menu **Build → Realtime Database** en klik op **Database maken**.
   - Locatie: **Belgium (europe-west1)**
   - Kies **Starten in vergrendelde modus**
4. Open het tabblad **Regels**, vervang alles door de tekst hieronder en klik op **Publiceren**:

   ```json
   {
     "rules": {
       "gezinnen": {
         "$code": {
           ".read": "$code.length >= 6",
           ".write": "$code.length >= 6"
         }
       }
     }
   }
   ```

   Zo kan alleen wie jullie gezinscode kent (die zit in de gedeelde link) de lijst lezen of aanpassen. Niemand kan een overzicht opvragen van alle lijsten.

5. Klik linksboven op het **tandwiel → Projectinstellingen**. Scroll naar **Je apps** en klik op het webicoon **`</>`**. Geef de app een naam (bv. `boodschappen-web`) en klik op **App registreren**. Firebase Hosting hoef je niet aan te vinken.
6. Je krijgt nu een blok `const firebaseConfig = { ... }` te zien. Open `config.js` in een teksteditor (Kladblok is genoeg) en vervang `window.FIREBASE_CONFIG = null;` door:

   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "...",
     databaseURL: "https://...firebasedatabase.app",
     projectId: "...",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

   Kopieer de waarden letterlijk uit Firebase. **Controleer dat `databaseURL` erbij staat.** Ontbreekt die, dan vind je het adres bovenaan de pagina Realtime Database (het begint met `https://` en eindigt op `firebasedatabase.app`).

> De `apiKey` is geen geheim wachtwoord. Firebase is gemaakt om die in een publieke webpagina te zetten. De bescherming zit in de regels uit punt 4.

## Stap 2: GitHub Pages (de app online zetten)

1. Maak een gratis account aan op **https://github.com** (als je er nog geen hebt).
2. Klik rechtsboven op **+ → New repository**.
   - Naam: `boodschappen`
   - Zet hem op **Public** (met een gratis account werkt GitHub Pages alleen voor publieke repositories)
   - Klik op **Create repository**
3. Klik op de link **uploading an existing file**. Sleep **alle bestanden en de map `icons`** uit deze map naar het venster, met de ingevulde `config.js` erbij. Dit bestand (`LEESMIJ.md`) mag je ook meeslepen. Klik onderaan op **Commit changes**.
4. Ga in je repository naar **Settings → Pages**.
   - Bij *Source*: **Deploy from a branch**
   - Bij *Branch*: **main** en **/ (root)**, daarna **Save**
5. Na 1 à 2 minuten staat bovenaan die pagina je link, bijvoorbeeld:
   **`https://jouwnaam.github.io/boodschappen/`**

## Stap 3: Op de Android-gsm's

1. Open de link in **Chrome** op je eigen gsm.
2. Tik op **⋮ (menu) → App installeren** (of **Toevoegen aan startscherm**). De app staat nu met een eigen icoon tussen je andere apps.
3. Open de app, tik op het **tandwiel** en daarna op **Link delen met gezin**. Stuur die link bijvoorbeeld via WhatsApp naar je gezinsleden.
4. Elk gezinslid opent de link in Chrome en installeert de app op dezelfde manier. Zo zit iedereen op **dezelfde lijst**.

Klopt de koppeling, dan staat er in de instellingen een groen bolletje met **Gesynchroniseerd**.

---

## Zo werkt de app

- **Toevoegen:** typ een product en druk op Enter of op de oranje **+**. Met `2 melk` of `melk x2` voeg je meteen een hoeveelheid toe.
- **Hoeveelheid:** pas die meteen aan met **−** en **+** naast elk product.
- **Alles afvinken:** de knop boven de lijst vinkt alles in één keer af (handig na de winkel). Ook dat kun je ongedaan maken.
- **Schrappen:** met het **kruisje** haal je een product van de lijst zonder het af te vinken. Het telt dan niet mee als aankoop.
- **Misschien bijna op:** de app leert hoe vaak jullie elk product kopen. Is het weer ongeveer zo lang geleden, dan verschijnt het bovenaan met een knop **+ Lijst**. Er zijn telkens 3 producten zichtbaar; zijn het er meer, dan scroll je in het vak. Met het kruisje zeg je "niet nodig", en dan vraagt de app het later opnieuw. Dit werkt vanaf het moment dat een product minstens twee keer is afgevinkt.
- **Vaak gekocht:** producten die je vaak afvinkt, verschijnen bovenaan als knoppen. Eén tik zet ze terug op de lijst. Tijdens het typen krijg je ook suggesties uit eerdere aankopen.
- **Tabblad Alle producten:** hier staat alles wat ooit is ingevoerd, gesorteerd van meest naar minst gekocht. Tik op het bolletje om een product op de lijst te zetten, of tik nog eens om het er weer af te halen. Met het zoekveld vind je snel een product, en met het kruisje verwijder je een product uit deze lijst.
- **Afvinken:** tik op het rondje. Het product wordt doorstreept en verdwijnt na een paar seconden. Tik je per ongeluk, dan zet **Ongedaan maken** het terug.
- **Aanpassen:** tik op de naam van een product om de hoeveelheid of een notitie te wijzigen (bv. "halfvolle"), of om het te verwijderen.
- **Instellingen (tandwiel):** link delen, de lijst *Vaak gekocht* opschonen of de hele lijst leegmaken.

## Later iets aanpassen?

Upload het gewijzigde bestand opnieuw in GitHub (**Add file → Upload files**). Verhoog daarna in `sw.js` het versienummer (`boodschappen-v1` → `boodschappen-v2`), zodat de gsm's de nieuwe versie zeker ophalen.

## Problemen?

| Wat je ziet | Oplossing |
|---|---|
| Er staat "Demo" in de app | `config.js` is nog niet ingevuld, of niet mee geüpload naar GitHub. |
| "Wachten op verbinding…" | `databaseURL` ontbreekt of is fout in `config.js`. |
| "Geen toegang tot de database" | De regels uit stap 1.4 zijn niet gepubliceerd. |
| Een gezinslid ziet een andere lijst | Die persoon heeft de app geopend zonder de gedeelde link. Open de link opnieuw of vul de gezinscode in via het tandwiel → *Andere gezinscode gebruiken*. |
