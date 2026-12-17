# PAC3_Manovich_Reloaded
PAC3 UOC · Dos casos recents d'hibridació del programari amb les ulleres de Manovich: NotebookLM (document → conversa) i vibe coding (llenguatge natural → programa). Assaig en Markdown.

# PAC3 · Manovich Reloaded

**Autor:** Arnau Molano Rimbau · UOC · Desembre de 2026
**Llicència:** [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ca). Pots copiar, adaptar i redistribuir aquest text citant-ne l'autoria i mantenint la mateixa llicència.

---

## `CHANGELOG`: de la v1.0 a la v3.0

Manovich ha publicat dues «versions» de la seva teoria. La **v1.0** és *The Language of New Media* (2001), on explica que els mitjans nous es construeixen sobre principis com la modularitat, la variabilitat o la transcodificació. La **v2.0** és *Software Takes Command* (2013), on afirma que el programari és el motor de la cultura i que els mitjans s'hibriden (Manovich, 2013, p. 161-171). Aquest repositori proposa una **v3.0** amb dos *commits*: dos casos recents que Manovich no va poder incloure.

> **Com llegir-ho.** Cada cas segueix l'estructura d'un projecte de programari: `README` (què és), `INPUT → PROCESS → OUTPUT` (com funciona), `ISSUES` (què falla) i `MERGE` (què en diu Manovich).

**Definició de treball.** Per a Manovich, hibridar no és *multimèdia*. En el multimèdia els mitjans es posen un al costat de l'altre i cadascun conserva la seva interfície. En la hibridació se'n combinen els **llenguatges i tècniques** fins que formen una *gestalt* nova (Manovich, 2013, p. 166-171). Més endavant ho anomena *deep remixability*: es remesclen les tècniques de treball, no només els continguts (Manovich, 2007).

---

## Cas 1 · NotebookLM: quan un document es converteix en conversa

![Esquema del cas 1](img/cas1_notebooklm.svg)

### `README`
El setembre de 2024 Google va afegir a NotebookLM la funció *Audio Overview*. Hi puges documents, diapositives o gràfics i, amb un clic, dues veus d'IA en fan una conversa de tipus *deep dive* (Wang, 2024). Després han arribat opcions per triar la durada, el to i les veus (Wiggers, 2025a) i la possibilitat d'interrompre els «presentadors» amb una pregunta (Wiggers, 2024).

### `INPUT → PROCESS → OUTPUT`
- **Input:** un PDF, uns apunts o un enllaç, és a dir, text escrit.
- **Process:** un model resumeix, tria idees i les reorganitza com a guió de diàleg, i després el converteix en veu.
- **Output:** un fitxer d'àudio que sona com un *podcast*, descarregable i compartible.

### `MERGE`: les ulleres de Manovich
Aquí no tenim un document amb un àudio enganxat al costat, que seria multimèdia. Tenim **tres tradicions hibridades en un sol procés**:
1. el **resum acadèmic**, que condensa un text;
2. el **gènere radiofònic de la tertúlia**, amb rèpliques, bromes i pauses;
3. el **programari de síntesi de veu**.

Cap de les tres sobreviu intacta. El resum ja no és un paràgraf, sinó una conversa, i el *podcast* ja no el produeix una persona amb un micròfon.

També hi ha **transcodificació** en el sentit de Manovich (2005, cap. 1): el contingut es tradueix d'un format a un altre perquè l'ordinador ja el tractava com a dades. Un text es transforma en guió i el guió en so. La mateixa lògica ha arribat també al vídeo, amb els *Video Overviews* (Wiggers, 2025b). Hi ha **variabilitat**: el mateix document pot donar versions diferents segons el to o la durada que triïs. Els mitjans vells tenien una versió fixa; aquí cada oient pot generar la seva.

Hi ha, a més, un canvi de **rol**. El *podcast* clàssic era un producte que algú publicava i molts escoltaven. Aquí és un procés que cadascú executa amb els seus propis materials. Manovich ja deia que el programari converteix els «documents» en «performances» (Manovich, 2013): ja no consumeixes un fitxer acabat, sinó que actives un procés que el genera quan el necessites.

Relaciona amb la **meva PAC2**: igual que la mixtape es convertia en llista, el text es converteix en tertúlia. Allà es perdia l'esforç físic de gravar; aquí es perd l'esforç de llegir.

### `ISSUES`
- **Fidelitat:** Google avisa que els presentadors poden respondre de manera inexacta (Wiggers, 2024). Un resum simpàtic no és un resum veraç.
- **Autoria:** la «conversa» sembla espontània, però ningú no l'ha parlat. Qui n'és l'autor?
- **Cultura participativa:** el mateix pas que facilita la comprensió també facilita deixar de llegir la font.
- **Aplicació a l'estudi:** per a un estudiant de la UOC és útil com a primera passada d'un tema, però no substitueix llegir l'original i contrastar-lo.

---

## Cas 2 · *Vibe coding*: programar en llenguatge natural

![Esquema del cas 2](img/cas2_vibecoding.svg)

### `README`
El 2 de febrer de 2025 Andrej Karpathy va descriure a X un «nou tipus de programació» en què et deixes anar «a les sensacions» i t'oblides que el codi existeix. El terme va fer fortuna i el novembre de 2025 Collins el va triar paraula de l'any, definint-lo com l'ús de la intel·ligència artificial, guiada amb llenguatge natural, per ajudar a escriure codi (Kolirin, 2025).

### `INPUT → PROCESS → OUTPUT`
- **Input:** una frase en llenguatge natural: «fes-me una aplicació que...».
- **Process:** un assistent d'IA genera codi, la persona l'executa, comprova què passa i ho corregeix amb noves instruccions.
- **Output:** un programa funcional, de vegades sense que el seu autor hagi llegit tot el codi.

### `MERGE`: les ulleres de Manovich
Manovich defensa que l'ordinador és un **metamitjà**: una màquina que simula altres mitjans i n'inventa de nous (Manovich, 2013). Aquí el metamitjà **es simula a si mateix**. El programari ajuda a escriure programari, i el llenguatge de programació, que era estricte i formal, s'**hibrida amb la conversa**. Karpathy ja ho havia dit el 2023: «The hottest new programming language is English» (citat a O'Toole, 2025).

La hibridació és **profunda**: es barregen la *tècnica* del programador (estructurar, depurar, provar) amb la de l'editor de textos i la del diàleg. Ja no escrius codi línia a línia, sinó que el dirigeixes, com un director amb el seu equip.

Encaixa també amb la **modularitat** (Manovich, 2005, cap. 1): el programa és un conjunt de peces que es poden substituir, i ara es regeneren amb una frase. I connecta amb el **crowdsourcing** de l'enunciat. El programari es va fer gran perquè els programadors compartien, reutilitzaven i adaptaven fragments de codi en repositoris com GitHub. Es pot interpretar el *vibe coding* com l'extensió d'aquesta pràctica: ja no copies un fragment d'un repositori, sinó que el demanes en una frase i l'assistent te'l prepara. La cultura del codi compartit s'automatitza.

Hi ha també una hibridació **de rols**. Qui programa fa alhora de dissenyador (descriu què vol), de client (prova el resultat) i de revisor (decideix què es queda). Abans eren feines separades, ara conviuen en una sola persona davant d'una pantalla.

### `ISSUES`
- **Comprensió:** si «oblides que el codi existeix», qui el pot mantenir o revisar quan falla?
- **Seguretat i qualitat:** un programa que funciona no és necessàriament un programa fiable.
- **Desigualtat:** democratitza l'accés, però també pot convertir moltes persones en usuàries d'una caixa negra.
- **Ofici:** si el programari el genera una màquina, què queda de l'aprenentatge de programar? Com passava amb la mixtape, es guanya comoditat i es perd una part de l'esforç que feia aprendre.

---

## Conclusió: `git commit -m "v3.0"`

Els dos casos mostren que **el software continua prenent el comandament**, però ara el comanda el llenguatge natural. Un document es converteix en conversa i una conversa es converteix en programa. Si Manovich reescrivís els seus llibres, probablement no els publicaria com un llibre tancat, sinó com un repositori obert, amb versions, *forks* i col·laboradors, tal com aquest. **Pull requests benvingudes.**

---

## Bibliografia

- Kolirin, L. (2025). «'Vibe coding' named Collins Dictionary's Word of the Year». *CNN Business*. <https://tech.yahoo.com/ai/articles/vibe-coding-named-collins-dictionary-162607160.html> [consulta: 17 de desembre de 2026].
- Manovich, L. (2005). *El lenguaje de los nuevos medios de comunicación: la imagen en la era digital*. Barcelona: Paidós.
- Manovich, L. (2007). «Deep remixability». *Artifact*, vol. 1, núm. 2. <https://doi.org/10.1080/17493460701206751>
- Manovich, L. (2013). *Software takes command: extending the language of new media*. Nova York: Bloomsbury Academic. <https://library.oapen.org/bitstream/20.500.12657/58738/1/9781623566722.pdf> [consulta: 17 de desembre de 2026].
- O'Toole, G. (2025). «Word: vibecoding, vibe coding». *American Dialect Society mailing list (ADS-L)*, 3 de març. <https://listserv.linguistlist.org/pipermail/ads-l/2025-March/166588.html>
- Wang, B. (2024). «NotebookLM now lets you listen to a conversation about your sources». *Google, The Keyword*, 11 de setembre. <https://blog.google/technology/ai/notebooklm-audio-overviews/>
- Wiggers, K. (2024). «Google's NotebookLM now lets you talk to its AI podcast hosts». *TechCrunch*. <https://techcrunch.com/?p=2931086>
- Wiggers, K. (2025a). «Google's NotebookLM now lets you customize the tone of its AI podcasts». *TechCrunch*, 3 de setembre. <https://techcrunch.com/2025/09/03/googles-notebooklm-now-lets-you-customize-the-tone-of-its-ai-podcasts>
- Wiggers, K. (2025b). «Google's NotebookLM is getting Video Overviews». *TechCrunch*, 20 de maig. <https://techcrunch.com/2025/05/20/googles-notebooklm-is-getting-video-overviews>

> **Nota d'autoria.** Els dos casos i la seva anàlisi són de l'autor. Les dades sobre NotebookLM i el *vibe coding* provenen de les fonts citades. No s'ha reutilitzat cap cas d'un company o companya.

