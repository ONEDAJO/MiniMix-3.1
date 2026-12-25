MiniMix 3.1 DEMO – fristående prototyp
======================================

Detta är en NY demo, INTE originalpaketet MiniMix 3.0.4.
3.0.4 Stable Baseline har inte ändrats.

Körning:
1. Packa upp ZIP-filen på en dator.
2. Kör: python3 -m http.server 8000 (inuti mappen) eller publicera filerna i ett nytt GitHub Pages-repo.
3. Öppna http://localhost:8000 på datorn eller GitHub Pages-adressen på iPhone.
4. Alla filer i detta paket ska ligga på samma nivå i repo-roten.

OBS: Överför INTE filerna till samma repo/rot som din frysta 3.0.4 om du vill behålla den orörd.
Enbart öppning av index.html lokalt fungerar i många webbläsare, men PWA/manifest och vissa ljudfunktioner kräver HTTPS eller localhost.

Innehåll:
- Siffror: hör siffran, utan att den visas i frågan.
- Smart nivå och lokal repetition av svåra uppgifter.
- Mer naturligt formulerad talmotor med hastighet 0,85.
- Djurläten som röstimiterade läten, djurgrupper, antal-övningar.
- Statistik och inställningar i För vuxna.
- English: Colors, Animals, Numbers, Words, Listen, Missing Letter och Mix.
- Svenska Djur, Bokstäver, Färger, Räkna, Läsa och Blanda allt.
- Förändrad respons, visuella belöningar och layout för iPhone 16 Pro.

Begränsningar:
- Svensk/engelsk talsyntes avgörs av rösterna på enheten; ingen ny inspelad premiumröst ingår.
- Djurläten är imitationer som läses av talsyntesen, inte riktiga ljudklipp.
- Stats och repetition sparas i denna webbläsares localStorage. Ingen server/inloggning finns.
- Installationen är inte fälttestad på en verklig iPhone 16 Pro; testa i Safari och som hemskärmsapp före produktionsanvändning.
- 3.1 är en prototyp, inte en officiell verifierad ersättare för 3.0.4.
