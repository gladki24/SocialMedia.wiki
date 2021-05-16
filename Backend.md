http://localhost:8085/social-media/swagger-ui.html -> SWAGGER
http://localhost:8085/social-media/h2-console -> H2 CONSOLE (bez hasła)

Użyłem LIQUIBASE do stworzenia struktury tabel i wrzucenia wstępnych danych, dobrze z tego korzystać bo jak wepniemy potem właściwą bazę to wszystko "samo się zrobi".

Uruchamiać z profilem "integration" to się odpali z H2, runtime będzie dla właściwej bazy potem.

Swagger i H2 są wypuszczone na świat, poza tym trzeba się "zalogować"
Mamy trzy konta, widać je w LIQUI w initializacji tabelki ACCOUNT. 

Żeby dostać token trzeba strzelić do /authenticate, dostaniemy token i potem jego dokładamy do każdego requestu.
Hasło do tokena jest w application.yaml jako jwt.secret

Uruchamiamy jak normalnego spring-boota, java 11

W razie pytań walić śmiało do Dawid D!

*** Uwaga ***
Jakby komuś się projekt nie uruchamiał to to może pomóc:
https://stackoverflow.com/questions/65112406/intellij-idea-mapstruct-java-internal-error-in-the-mapping-processor-java-lang?fbclid=IwAR1vc0j5NzM1zJl5I9S3RXajMwFT7Nt6yzejbvWtDPH7FOET55BaHiSJJ0k
~ Sew