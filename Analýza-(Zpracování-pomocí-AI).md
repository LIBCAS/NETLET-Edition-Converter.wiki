Dialog slouzi k analýze dopisu pomoci nastroju umele inteligence (chatGPT, Lindat translator, Lindat NameTag)

![image](https://github.com/user-attachments/assets/e4f1befa-fe94-46bb-ba8a-877f7cdb04d0)


  * chatGPT model: Lze vybrat vychozi model pro analyzu dopisu pomoci chatGPT:
    - gpt-3.5-turbo: levnejsi model. Je rychlejsi. Zpracovava jen z textu
    - gpt-4o: drazsi model (kolem 10x). Lze posilat dopys jako obrazek nebo text. Je pomalejsi. 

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