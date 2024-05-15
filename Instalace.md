Instalace
Aplikace běží pod tomcatem a vyuziva SOLR.

Tomcat:
Aplikace je nakonfigurována tak, aby běžela jako ROOT webapp v tomcatu. Nasazení aplikace můžeme provést 2 způsoby:

zkopírujeme obsah souboru ROOT.war do adresáře webapps/ROOT umístěném v instalaci tomcatu
stopneme tomcat, zkopírujeme soubor ROOT.war do adresáře webapps, smažeme adresář webapps/ROOT a nastartujeme znovu tomcat. Soubor ROOT.war se automaticky rozbalí a vytvoří adresář webapps/ROOT


Dále je potřeba nainstalovat solr (http://lucene.apache.org/solr/), min verze 9.2.1
Následně zkopírujeme obsah adresáře https://github.com/LIBCAS/NETLET-Edition-Converter/tree/main/solr do adresáře solr_home