# NETLET-Edition-Converter

Software NETLET Edition Converter je jedním z hlavních výstupů projektu NETLET (https://netlet.lib.cas.cz/). 

Umožní vytváření strukturovaných metadat z tištěných edic korespondence vybraných osobností a jejich následné využití pro uložení v databázi. Zdrojem mohou být data v textových formátech PDF i data získaná skenováním tištěných edic, kde bude využito OCR k získání plných textů. Logické části budou rozpoznány a členěny do požadované struktury.

  Pro zpracovani textu aplikace pouziva interni a externi nastroje:
  - Pro OCR zpracovani: PERO [https://pero-ocr.fit.vutbr.cz/](https://pero-ocr.fit.vutbr.cz/)
  - Pro analyzu obsahu umelou inteligenci: openAI [https://platform.openai.com/docs/overview](https://platform.openai.com/docs/overview)
  - Pro urceni jazyků open source JAVA knihovnu "language-detector" [https://github.com/optimaize/language-detector](https://github.com/optimaize/language-detector)
  - Pro preklad: [https://lindat.mff.cuni.cz/services/translation](https://lindat.mff.cuni.cz/services/translation) 
  - Pro ziskani klicova slova: NameTag 3 [https://ufal.mff.cuni.cz/nametag/3](https://ufal.mff.cuni.cz/nametag/3)
  - Pro ulozeni, indexaci a nasledne hledani: SOLR [https://solr.apache.org/](https://solr.apache.org/)

  Aplikace bezi v JAVA kontaineru tomcat. Webove rozhrani je implementovan pomoci framework Angular

##Stručný popis

  NETLET-Edition-Converter umoznuje nahravat zdigitalizovanou korespondence v podobe PDF.

  Nasledne aplikace generuje obrazky z kazde strane. Pomoci nastroje PERO generuje ALTO xml soubory kazde strany. Tyto udaje jsou indexovane do SOLRu.
  Uzivatel muze nasledne zpracovat soubory. Lze v obrazku vybrat oblasti, ktere definujou dopis. Tyto oblasty lze primo posilat do konkretnich pole metadat, nebo poslat textove nebo jako obrazek do nastroje openAI. Pomoci modelu gpt-3.5-turbo (pro texty) nebo gpt-4o (pro texty a obrazky) aplikace predvyplni nektere pole (odesilatel, prijemce, datum, misto, incipit, explicit...) a generuje abstract dopisu v cestine a anglictine. 
Nasledne probiha sparovani detekovanych hodnot poli proti HIKO db.

  Vsechna pole jsou rucne editovaltelna.

  Vygenerovane metadata lze poslat do HIKO db.