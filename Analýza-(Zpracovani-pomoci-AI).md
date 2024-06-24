Dialog slouzi k analýze dopisu pomoci nastroju umele inteligence (chatGPT, Lindat translator, Lindat NameTag)

![image](https://github.com/LIBCAS/NETLET-Edition-Converter/assets/5946836/a9106b20-e280-4f2f-9fe2-0f710facaa2c)


  * chatGPT model: Lze vybrat vychozi model pro analyzu dopisu pomoci chatGPT:
    - gpt-3.5-turbo: levnejsi model. Je rychlejsi. Zpracovava jen z textu
    - gpt-4o: drazsi model (kolem 10x). Lze posilat dopys jako obrazek nebo text. Je pomalejsi. 

Informace o cene openAI: [https://openai.com/api/pricing/](https://openai.com/api/pricing/)


Pin: pri analyze muze se stat, ze nova hodnota pole vracena AI je horsi nez predchozi, jiz ulozenou. Pri aktivace "pinu" (Zachovat předchozí hodnotu) hodnota danneho pole zustava nezměněna pred ulozenim. 

Dotaz se sklada ze ctyr casti:
1. Uzivatelsky dotaz nastaven v dialogu
2. Dotaz nastaven v konfiguraci aplikaci pro definice nekterych pojmu
  > "Oslovení je na začátku dopisu. Incipit a explicit musi byt v originalnim jazyku. Definice incipitu – první věta či větný celek textu dokumentu, bez úvodního pozdravu a oslovení, cca. 10 slov. Definice explicitu – poslední věta či větný celek textu dokumentu, pred rozloučením, bez závěrečného pozdravu a podpisu, cca. 10 slov"
3. Dotaz nastaven v konfiguraci aplikaci pro definice pole vracenych v odpovedi.
```
        Datum musi byt v ISO format. Salutation is at the letter begining. The JSON format definition is
        {
            salutation: string,
            letter_number: string, 
            letter_title: string, 
            page_number: number, 
            end_page_number: number, 
            abstract_cs: string, 
            abstract_en: string, 
            sender: string, 
            recipient: string, 
            date: Date, 
            location: string, 
            incipit: string, 
            explicit: string, 
            sign_off: string, 
            signature: string, 
            summary: text
        }
```

4. Obsah dopisu jako text nebo obrazky 