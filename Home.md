## SonarQube Measurement Framework

### Navod na spustenie

1. Skompilovat plugin (mvn clean package -f "cesta k framework.pom")
2. Skopirovat framework_{verzia}.jar do /sonarqube-6.3/extensions/plugins
3. Spustit Sonarqube (/sonarqube-6.3/bin/...)
4. Aktivovat pravidlo framework vo webovom rozhrani SQ. Je treba sa prihlasit. Defaultne prihlasovacie udaje su admin:admin

Pri analyze sa pouziju 4 tabulky:
* Components - komponenta reprezentujuca metodu, alebo triedu. Je prepojena s danou komponentou SQ (FILE)
* Metrics - ta uz je vytvorena v SQ. Do nej sa pridaju metriky, ktore sa maju pocitat
* Recent Measures - ulozi merania pre komponenty. Zaznamy s tejto tabulky sa viazu k poslednemu merani. Nove meranie tabulku vyprazdni a udaje presunie do tabulky Measures
* Measures - zaznamy vsetkych merani  

### API a 
Udaje z databazy su ulozene v triedach implementujucich rozhranie IComponent. Kazda komponenta si vytiahne z databazy merania, ktore sa k nej viazu.

Pristup ku komponentam je cez metodu ComponentFactory.getComponents().

### Co este nefunguje

* Tabulka Components este nie je prepojena s komponentami SQ, senzor Java pluginu to neumoznuje, zistujem moznosti ako to obijst
* ComponentFactory.getComponents() vracia vsetky komponenty (nie je to ale problem, vzdy sa totiz tykaju posledneho merania)
* podpora ostatnych jazykov (zatial len java)
* API nie je dostupne v inych pluginoch (nenasiel som tu moznost o ktorej Klara hovorila)



