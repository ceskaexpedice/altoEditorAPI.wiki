## Obecné ##
Konfigurace aplikace se dá rozdělit na 3 bloky.
* Aplikace
* Instance napojených Krameriů
* Konfigurace nástoje PERO

Ukázka minimální konfigurace je dostupná [zde](https://github.com/ceskaexpedice/altoEditorAPI/blob/master/src/main/resources/cz/inovatika/altoEditor/server/application.conf)
Ukázka maximální možné konfigurace dostupní [zde](https://github.com/ceskaexpedice/altoEditorAPI/blob/master/src/main/resources/cz/inovatika/altoEditor/server/application-maximal.conf)

## Aplikace ##

### Property application.version ###
* Udává verzi aplikace
* Není nutné doplňovat, definuje sama aplikace na základě verze
```properties
application.version=1.3
```

### Property application.port ###
* Definuje port, na kterém aplikace poběží
* Není nutné definovat, defaultní hodnota je `8080`
```properties

```

### Property application.jdbc.driver ###
* Definuje driver databáze, na které běží aplikace
* Defaultní hodnota `org.postgresql.Driver`
* Zatím jediný podporovaný driver databáze

### Property application.jdbc.url ###
* Definuje url adresu k běžící databázi
* **NENÍ DEFAULTNÍ HODNOTA**

### Property application.jdbc.username ###
* Definuje uživatele databáze
* **NENÍ DEFAULTNÍ HODNOTA**

### Property application.jdbc.password ###
* Definuje heslo uživatele databáze
* **NENÍ DEFAULTNÍ HODNOTA**

### Property application.jdbc.poolSize ###
* Definuje maximální počet otevřených připojení do databáze
* Defaultní hodnota `10`

### Property application.objectStore.pattern ###
* Definuje strukturu objectStore
* Defaultní hodnota je xx (což představuje jednoúrovňové zanoření)

### Property application.objectStore.path ###
* Definuje cestu k objectStoru
* Defaultní umístění je `$USER_HOME/objectStore`

### Property application.dataStreamStore.pattern ###
* Definuje strukturu dataStreamStoru
* Defaultní hodnota je xx (což představuje jednoúrovňové zanoření)

### Property application.dataStreamStore.path ###
* Definuje cestu k dataStreamStore
* Defaultní umístění je `$USER_HOME/dataStreamStore`

### Property application.pero.path ###
* Definuje cestu k dočasnému uložišti dat pro generování z PERA
* Defaultní umístění je `$USER_HOME/pero

### Property application.permission.editor ###
* Definuje oprávnění uživatele, které uživatel musí být, aby mohl editovat ALTO a OCR u stran
* Návrhem je hodnota `altoEditor`
* **NENÍ DEFAULTNÍ HODNOTA**

### Property application.permission.curator ###
* Definuje oprávnění uživatele, které uživatel musí být, aby mohl schvalovat editace změn a posílat data zpět do Krameria
* Návrhem je hodnota `kramerius_curator`
* **NENÍ DEFAULTNÍ HODNOTA**

### Property application.keycloak.url ###
* Definuje adresu, na které běží keycloak, proti kterému se dotazy autorizují
* **NENÍ DEFAULTNÍ HODNOTA**

### Property application.keycloak.userInfoUrl ###
* Definuje endpoint krameria, proti kterému se dotazy autorizují
* Defaultní umístění je `/search/api/client/v7.0/user`

## Napojené instance systémů Kramerius ##
### Property krameriusInstances ###
* Definuje seznam napojených instancí systémů Kramerius, oddělených čárkou
* Návrhem jedné hodnoty je `k7`, na kterou se odkazuji v následující konfiguraci
* **NENÍ DEFAULTNÍ HODNOTA**

### Property krameriusInstance.k7.title ###
* Definuje popisek instance systému Krameria
* **NENÍ DEFAULTNÍ HODNOTA**

### Property krameriusInstance.k7.version ###
* Definuje verzi napojené instance systému Krameria
* Defaultní hodnota je verze `7`

### Property krameriusInstance.k7.type ###
* Definuje typ napojené instance systému Krameria
* Možné hodnoty `test` nebo `prod`
* **NENÍ DEFAULTNÍ HODNOTA**

### Property krameriusInstance.k7.url ###
* Definuje adresu, na které běží systém Kramerius
* **NENÍ DEFAULTNÍ HODNOTA**

### Property krameriusInstance.k7.urlDownloadFoxml ###
* Definuje endopoint Krameria, ze kterého se stahují FOXML soubory
* Defaultní hodnota `/search/api/client/v7.0/items/`

### Property krameriusInstance.k7.urlUploadStream ###
* Definuje endopoint Krameria, kam se posílají upravené Datastreamy
* Defaultní hodnota `/search/api/admin/v7.0/items/'

### Property krameriusInstance.k7.urlModelInfo ###
* Definuje endopoint Krameria, ze kterého se stáhnou základní informace o objektu
* Defaultní hodnota `/search/api/client/v7.0/search`

### Property krameriusInstance.k7.urlImage ###
* Definuje endopoint Krameria, ze kterého se stahují obrázky
* Defaultní hodnota `/search/iiif/`

## Konfigurace PERA ##

### Property processor.pero.exec ###
* Definuje umístění spustitelného souboru `python`
* Předpokládaný hodnota `python3`
* **NENÍ DEFAULTNÍ HODNOTA**

### Property processor.pero.arg ###
* Definuje cestu k soubouru pero-ocr.py, který zajišťuje komunikaci s systémem PERO VUT a slouží ke generování ALTO a OCR
* **NENÍ DEFAULTNÍ HODNOTA**

### Property processor.pero.key ###
* Definuje token, pro generování ALTO a OCR pomocí systémyu PERO
* **NENÍ DEFAULTNÍ HODNOTA**

### Property processor.pero.timeout ###
* Definuje dobu čekání v milisekundách, jak dlouho čeká systém na odpověď ze systému PERO
* Defaulní hodnota `180000`