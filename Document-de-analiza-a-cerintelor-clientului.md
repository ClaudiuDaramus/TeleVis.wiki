# Scopul aplicației:
Aplicația va crea recomandări personalizate de conținut multimedia și istoric/rezumat de vizionari pentru smart TV.

# Obiectivele aplicației:
* vom cuantifica care sunt preferințele utilizatorului
* o să oferim o listă de show-uri relevante pentru utilizator din care să aleagă
* o să oferim posibilitatea utilizatorului să caute în listă de programe conținuturi multimedia după cerințele date de el (ex: Horror, News, Pop Music, Late Night Talk Show, etc) 
* buton de verificare pentru recomandări mai bune, “Do you enjoy this media?”-style
* un UI funcțional
* posibilitatea de a alege Parent-Mode: va detecta când un cineva se uită la un program dedicat copiilor și va ține cont recomandările pentru astfel de programe pe un cont separat pentru copii
* oferirea posibilității de a face un cont pentru păstrarea datelor (istoric, recomandări, etc)

# Roluri și responsabilități:
* ## Utilizator autentificat
* ### să se autentifice în aplicație prin contul lui de TeleVis
* aplicația trebuie să permită autentificare prin email
* aplicația trebuie să prezinte un feed de activități interesante pentru user
* aplicația trebuie să arate un istoric și rezumat despre utilizare
* aplicația trebuie să ofere un search pe conținutul multimedia care este disponibil în ziua aceea
* ### interacționează cu mesajele apărute pe ecran (pentru a primi recomandări mai precise)
* aplicația trebuie să ia feedback ocazional din utilizare
* ## Utilizator neautentificat
* aceleași drepturi ca un utilizator autentificat (pentru început), numai că o să aibă riscul ca oricând să-și piardă datele stocate pe televizor
* ## Administrator
* ### Mentenanță a resurselor proiectului
* aplicația trebuie să mențină datele utilizatorului
* aplicația trebuie să creeze utilizatori

# Grupul țintă
Orice consumator de televiziune. De exemplu, există așteptarea ca un copil să aibe recomandări pentru desene animate și ca un iubitor de muzica populară să aibe recomandări de muzica populară, dar poate și de documentare istorice despre zona de unde provine muzica populară, pe lângă mai mult conținut de muzică.


# Cerințe tehnice necesare:
1. Expune un Rest API HTTP – documentat folosind Open API (Swagger)
2. Expune un API MQTT – documentat folosind AsyncAPI
3. Aplicația să aibă minim 5 funcționalități – puteți să vă gândiți la ele ca sell points ale aplicației. Depinde de aplicația pe care v-ați propus să o faceți, dar chestii de genul o funcționalitate e scăderea, o altă funcționalitate e adunarea, nu înseamnă chiar că sunt diferite
4. Tot ce faceți să se găsească într-un singur repo.
5. Toate funcționalitățile și/sau toate endpoints au unit teste asociate. 
6. Documentația de analiză este up to date 
7. Documentația de utilizare reflectă aplicația reală 
8. Să prelucreze date reale (fie că accesează un alt api pentru a prelua date, fie că descărcați un set de date pe care îl dați apoi aplicației) 
9. Utilizarea unui tool de testare automată (gen RESTler) pentru a identifica buguri. 
10. Integration tests 
11. Coverage al testelor de 80%


# User stories:

* Drept un client, vreau să mă pot autentifica în aplicație, pentru a avea aceleași date indiferent de dispozitivul folosit.
* Drept un client, vreau să pot primi recomandări de conținut multimedia.
* Drept un client, vreau să pot vedea un istoric cu conținutul multimedia vizionat anterior.
* Drept un client, vreau să pot cauta conținut multimedia după nume sau tip.
* Drept un client, vreau să pot menționa în mod direct dacă îmi place sau nu conținutul multimedia vizualizat.
* Drept un client, vreau să pot sa selectez manual ce genuri de conținut multimedia doresc să îmi fie și să nu îmi fie recomandate.
* Drept parinte, vreau ca recomandarile mele sa nu fie influentate de istoricul copilului/copiilor meu/mei
* Drept un administrator, vreau să pot modifica și șterge datele utilizatorilor.

# Cerințe tehnice pentru proiect:
* ## User experience
* guest mode dar cu funcționalități limitate
* posibilitatea de creare user, modificare a datelor lor și ștergere a user-ului
* logare in aplicație
* crearea de feed personalizat pentru user
* prezentare metrici de consum de multimedia
* opțiune de chestionar de îmbunătățire a preferințelor pentru conținut multimedia
* setări de whitelist și blacklist pentru conținut multimedia
* opțiune multi-user cu profil diferit
* feedback tip pop-up pentru ce ai văzut/la ce te uiți 
* search manual de conținut multimedia pe grila de programe
* ## Colectarea de date
* preia datele de utilizare de la device 
* preia grila de canale
* de la device
* din surse externe
* preia feedback de la user
* ia date despre conținutul multimedia din surse externe
* ## Procesarea datelor pe server
* Django Project setup
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe filme si seriale
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe muzica
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe emisiuni
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe documentare
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe stiri
* crearea de metrici de consum de multimedia
* parsarea și utilizarea datelor de la sursele externe
* schimbarea datelor user-ului
* testare pe code base
* ## Stocarea datelor într-o bază de date
* locală
* pe server (pe cont)

# Cerinte functionale
* crearea de feed personalizat pentru user
* prezentare metrici de consum de multimedia
* opțiune de chestionar de îmbunătățire a preferințelor pentru conținut multimedia
* setări de whitelist și blacklist pentru conținut multimedia
* feedback tip pop-up pentru ce ai văzut/la ce te uiți 
* search manual de conținut multimedia pe grila de programe
* crearea de metrici de consum de multimedia
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe filme si seriale
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe muzica
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe emisiuni
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe documentare
* procesarea datelor de la device si user pentru îmbunătățirea recomandărilor pe stiri


# Cerinte non-functionale
* Expune un Rest API HTTP – documentat folosind Open API (Swagger)
* Expune un API MQTT – documentat folosind AsyncAPI
*  Aplicația să aibă minim 5 funcționalități – puteți să vă gândiți la ele ca sell points ale aplicației. Depinde de aplicația pe care v-ați propus să o faceți, dar chestii de genul o funcționalitate e scăderea, o altă funcționalitate e adunarea, nu înseamnă chiar că sunt diferite
* Tot ce faceți să se găsească într-un singur repo.
* Toate funcționalitățile și/sau toate endpoints au unit teste asociate. 
* Documentația de analiză este up to date 
* Documentația de utilizare reflectă aplicația reală 
* Să prelucreze date reale (fie că accesează un alt api pentru a prelua date, fie că descărcați un set de date pe care îl dați apoi aplicației) 
* Utilizarea unui tool de testare automată (gen RESTler) pentru a identifica buguri. 
* Integration tests 
* Coverage al testelor de 80%
* guest mode dar cu funcționalități limitate
* posibilitatea de creare user, modificare a datelor lor și ștergere a user-ului
* logare in aplicație
* opțiune multi-user cu profil diferit
* preia datele de utilizare de la device 
* preia grila de canale
* de la device
* din surse externe
* preia feedback de la user
* ia date despre conținutul multimedia din surse externe
* Django Project setup
* schimbarea datelor user-ului
* Stocarea datelor într-o bază de date


# Prioritizarea cerințelor pentru un proiect minim viabil:
* ## User experience
* guest mode dar cu funcționalități limitate
* posibilitatea de creare user și ștergere a user-ului
* logare in aplicație
* crearea de feed personalizat pentru user
* ## Colectarea de date
* preia datele de utilizare de la device 
* preia grila de canale
* de la device
* din surse externe
* ia date despre conținutul multimedia din surse externe
* ## Procesarea datelor pe server
* procesarea datelor de la device pentru îmbunătățirea recomandărilor
* crearea de metrici de consum de multimedia
* parsarea și utilizarea datelor de la sursele externe
* ## Stocarea datelor într-o bază de date
* locală
* pe server (pe cont)

# Chart Importanta Dificultate

![Chart](https://cdn.discordapp.com/attachments/894986738638921828/902252033791361094/scatter-plot.png)