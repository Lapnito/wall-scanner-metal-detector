# MetalHunt: omezení

Spravuje vývojář (lapnito.cz s.r.o.). Ověřeno v obchodech 2026-11-27.

## Co MetalHunt nenajde?

MetalHunt nenajde zlato, stříbro, měď, hliník ani mosaz. Magnetometr telefonu reaguje jen na feromagnetické materiály: železo, ocel a nikl. Podle popisu na Google Play žádná aplikace na žádném telefonu ostatní kovy najít neumí.

## Najde MetalHunt dřevěné trámy?

Samotné dřevo ne. README vysvětluje, že dřevo není magnetické, takže dřevěný trám se projeví jen díky ocelovým hřebíkům, šroubům nebo spojovacím prvkům v něm.

## Měří MetalHunt, jak hluboko něco je?

Ne. MetalHunt měří sílu magnetického pole, ne hloubku. Silný signál může pocházet z malého předmětu těsně pod povrchem i z velkého, který je hlouběji.

## Je MetalHunt bezpečnostní zařízení?

Ne. Podle popisu na Google Play MetalHunt není zdravotnický ani bezpečnostní prostředek, a stojí tam: před vrtáním vždy ověřte výsledek pořádným detektorem profilů.

## Můžu s MetalHunt zjistit, jestli je drát pod napětím?

Ne. Měděný drát není feromagnetický a samotné README říká, že měření EMF je jen přibližné a nenahrazuje pořádnou zkoušečku napětí. Na jakoukoli práci s elektřinou použijte zkoušečku napětí.

## Kdy není měření v MetalHunt spolehlivé?

- Před kalibrací. Dokud aplikace osmičku nepotvrdí, může měření ukázat nález i na prázdném stole.
- Ve Wall Map při nerovnoměrném tempu. Wall Map je v betaverzi a dělí řádky podle času, ne podle vzdálenosti.
- S magnetickým obalem telefonu nebo s magnetem poblíž telefonu. Podle README to senzor zahltí a aplikace zobrazí varování o zahlcení.
- U nerezové oceli. README ji uvádí jako detekovatelnou jen někdy, podle druhu oceli.
- Na některých telefonech s Androidem. Podle README se přesnost magnetometru mezi zařízeními s Androidem liší.

## Jak číst výsledky EMF Inspector?

EMF Inspector ukazuje naměřenou hodnotu magnetického pole vedle typického zveřejněného rozsahu pro daný spotřebič. Je to srovnání, ne posouzení vlivu na zdraví; MetalHunt není zdravotnický prostředek.

## Kdy je lepší použít jiný nástroj?

- Před vrtáním: pořádný detektor profilů, jak říká popis v obchodě.
- Na zlato, stříbro nebo jiné neželezné kovy: README odkazuje na detektor kovů s pulzní indukcí.
- Na vodiče pod napětím: zkoušečku napětí.

Co aplikace skutečně umí, popisují [funkce](features.md).
