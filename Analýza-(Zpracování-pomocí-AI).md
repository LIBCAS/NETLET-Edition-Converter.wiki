Dialog slouži k analýze dopisu pomocí nástrojů umělé inteligence (chatGPT, Lindat translator, Lindat NameTag)

![image](https://github.com/user-attachments/assets/e4f1befa-fe94-46bb-ba8a-877f7cdb04d0)


  * Lze vybrat vychozí model pro analýzu dopisu pomocí chatGPT:
    - gpt-3.5-turbo: levnější a rychlejší model, ale zpracovává jen z textu
    - gpt-4o: dražší a pomalejší model, ale lze posílat text i obrázek 

Informace o ceně openAI: [https://openai.com/api/pricing/](https://openai.com/api/pricing/)


Pin: Při analyze se může stát, že nová hodnota pole vrácená AI je horší než předchozí, již uložená. Při aktivaci "pinu" hodnota danného pole zůstavá před uložením nezměněna . 

Dotaz se skládá ze čtyř částí:
1. Uživatelský dotaz nastavený v dialogu
2. Dotaz nastavený v konfiguraci aplikace pro definici některých pojmů
  > "Oslovení je na začátku dopisu. Incipit a explicit musí být v originálním jazyce. Definice incipitu – první věta či větný celek textu dokumentu, bez úvodního pozdravu a oslovení, cca. 10 slov. Definice explicitu – poslední věta či větný celek textu dokumentu, před rozloučením, bez závěrečného pozdravu a podpisu, cca. 10 slov"
3. Dotaz nastaven v konfiguraci aplikace pro definici polí vrácených v odpovědi.
Datum musí byt v ISO formátu.
Salutation is at the letter begining.

Definice JSON formátu:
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

4. Obsah dopisu jako text nebo obrázky 