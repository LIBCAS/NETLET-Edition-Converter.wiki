# NETLET-Edition-Converter

Software NETLET Edition Converter je jedním z hlavních výstupů projektu NETLET (https://netlet.lib.cas.cz/). 

Cílem je umožnit vytváření strukturovaných metadat z tištěných edic korespondence vybraných osobností a jejich následné využití pro uložení v databázi. Zdrojem mohou být data v textových formátech PDF i data získaná skenováním tištěných edic, kde je využito OCR k získání plných textů. 

**Stručný popis**

NETLET Edition Converter umožňuje nahrávat digitalizovanou korespondenci ve formátu PDF. Aplikace generuje obrázky z každé stránky, používá nástroj PERO pro generování ALTO XML souborů pro každou stránku a tyto údaje indexuje do SOLRu. Uživatel může zpracovávat soubory, vybírat oblasti v obrázcích definující dopisy a posílat je do konkrétních polí metadat, nebo jako textové/obrázkové vstupy do openAI. Modely (např. GPT-3.5-turbo a GPT-4o) pak předvyplňují pole jako odesílatel, příjemce, datum, místo, incipit, explicit a generují abstrakt dopisu v češtině i angličtině. Logické části jsou rozpoznány a členěny do požadované struktury.

Všechna pole jsou ručně editovatelná a vygenerovaná metadata lze odeslat do databáze [HIKO](https://github.com/LIBCAS/hiko/wiki/HIKO-software-pro-evidenci-historick%C3%A9-korespondence).

Aplikace zcela nově přistupuje k využití tištěných edic historické korespondence společně s nejnovějšími na nástroji na strojové zpracovaní textu a včetně využití umělé inteligence k analýze obsahu. Unikátní je zejména propojení všech nástrojů do komplexního workflow, které zajistí převod z tištěného textu až do strukturované formy v databázi. Takové řešení nebylo dosud k dispozici a významně urychlí zpracovaní velkých souborů historické korespondence včetně analýzy diskutovaných témat.

**Používané nástroje pro zpracování textu:**
* OCR zpracování: PERO (pero-ocr.fit.vutbr.cz)
* Analýza obsahu umělou inteligencí: openAI ([platform.openai.com](https://platform.openai.com/docs/overview))
* Rozpoznání jazyka: open-source JAVA knihovna "language-detector" ([GitHub](https://github.com/optimaize/language-detector))
* Překlad: [lindat.mff.cuni.cz](https://lindat.mff.cuni.cz/services/translation)
* Získání klíčových slov: NameTag 3 ([ufal.mff.cuni.cz](https://ufal.mff.cuni.cz/nametag/3))
* Uložení, indexace a následné hledání: SOLR ([solr.apache.org](https://solr.apache.org/))

**Používané technologie pro vyvoj aplikace:**

Aplikace běží v JAVA kontejneru Tomcat. Webové rozhraní je implementováno pomocí frameworku Angular.

  * Backend aplikace je implementován v JAVA. Minimální požadovaná verze je JDK11.
  * Jako úložiště dat aplikace používá [Apache SOLR](https://solr.apache.org/). SOLR umožňuje rychlou indexaci obsahu a vyhledávání.
  * Klient je implementován pomocí frameworku [Angular](https://angular.dev/).

Software NETLET Edition Converter je jedním z hlavních výstupů projektu NETLET (https://netlet.lib.cas.cz/), který byl podpořen z programu NAKI III Ministerstva kultury ČR pod identifikačním kódem: DH23P03OVV052.

