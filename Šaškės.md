## Kūrėjai

Projekto autoriai Kauno Technologijos Universiteto, Informatikos Inžinerijos, IFIN-1/1 grupės studentai: Rokas Petkus, Matas Vazbys, Joris Kviesulaitis, Matas Kuvikas.

## Projekto aprašymas

KTU Šaškės - tai klasikinio stalo žaidimo "šaškės" versija, skirta Android operacinės sistemos mobiliesiems įrenginiams. Šį žaidimą galima žaisti dviese vienu metu, naudojant vieną įrenginį. Žaidime taikomos taisyklės yra tokios pat, kaip ir tradiciniame "šaškių" žaidime. 

## Techninis aprašymas

Projektas kurtas naudojant "Android Studio" kūrimo aplinką ir Java programavimo kalbą. Projekto valdymui, komandos darbui naudota "Jira", bendravimui "Discord".

Pagrindinis projekto techninis reikalavimas - sukurti pilnai funkcionuojantį dviejų asmenų žaidimą, kuris atitiktų visas svarbiausias klasikinio žaidimo "šaškės" taisykles. 
Pagrindinės įgyvendintos techninės užduotys:
* Meniu su punktais: Play, Options, Help, History, Leaderboard, Credits
* Pradėti žaidimą paspaudus Play
* Pasirinkti laiką skirta vienam žaidėjui vieno ėjimo metu
* Nurodyti žaidėjų vardus
* Pritaikyti visas svarbiausias tradicinio žaidimo taisykles
* Nustatyti laimėtoją, jį įrašyti į laimėjusių žaidėjų lentą
* Leisti pasiduoti
* Leisti laikinai sustabdyti žaidimą
* Leisti pasikeisti lentos modelį
* Leisti pakeisti kalbą

Pilnas ir išsamus techninių užduočių sąrašas(backlog) [čia](https://github.com/SaskesQ/Project_Saskes/wiki/Backlog).

## Architektūra

### Apibūdinimas

Atidarius programą yra inicializuojama MainActivity() klasė. Ši klasė atvaizduoja pagrindinį menių iš kurio galima toliau judėti po programą. Paspaudus Options mygtuką, vykdoma OptionsActivity() klasė, kurioje matomi pagrindiniai žaidimo nustatymai, galima pasirinkti lentos modelį. Pasirinkus Help mygtuką - inicializuojama HelpActivity() klasė, kurioje naudotojas gali pamatyti padėsiančia informaciją. Paspaudus History mygtuką programa pradeda vykdyti HistoryActivity() klasę, kuri atidaro naują langą, kuriame vartotojas mato istoriją apie šį tradicinį žaidimą. Pasirinkus Leaderboard mygtuką programa inicializuoja LeaderboardActivity() klasę, kuri sukuria PlayerScoreManager objektą, kuris sukuria PlayerScore objektą, tam kad būtų galima atvaizduoti žaidėjų rezultatus lentelėje. PlayScoreManager objektas taip pat sukuriamas ir PlayActivity() klasėje, tam, kad galėtų atnaujinti žaidėjus ir jų laimėjimų kiekį, t.y. pridėti naują objektą į lentelę ar atnaujinti informaciją apie esama. Meniu pasirinkus Credits mygtuką, vykdoma CreditsActivity() klasė, kuri atvaizduoja informaciją apie programėlės kūrėjus. Pasirinkus pagrindinį mygtuką Play, inicializuojama PlayActivity() klasė, kuri kaip ir minėta ankščiau sukuria objektą PlayScoreManager, tam kad galėtų pridėti ar atnaujinti informaciją apie žaidėjų pasiekimus. Ši klasė taip pat aktyvuoja BoardLogic() klasę, kuri vykdo visus pagrindinius ir svarbiausius veiksmus žaidimo metu. BoardLogic() klasė išplečia PlayActivity() klasę. BoardLogic() klasė kviečiama iš PlayActivity() klasės kas kart, kai pasirenkama figūrėlė.

### UML 

![Saskes_UML-Final](https://github.com/SaskesQ/Project_Saskes/assets/125860199/db5bee1b-e38c-40c6-937d-776c6acfa47d)

## Testavimas

![image](https://github.com/SaskesQ/Project_Saskes/assets/125860199/de540cdd-9d90-46ed-a129-f69744d60db0)

## Vartotojo dokumentacija

Atsidarius žaidimą, matomas pagrindinis meniu tituliniame puslapyje.

<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/4a3b6b7e-4bc5-463c-a43b-7f84146babad" width="150" height="300">

Tituliniame puslapyje galimi atlikti veiksmai: 
* Įjungti/išjungti muziką
* Įjungti/išjungti garsą
* Pasirinkti kalbą EN/LT
* Išeiti iš žaidimo

Meniu mygtukas Play, atidaro žaidimo langą. Prieš pradedant žaidimą, programėlė paprašys jūsų įvesti žaidėjų vardus bei pasirinkti laiką vienam ėjimui. 

<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/1147939a-f7a8-4cae-a33d-0bbd4d8b217c" width="150" height="300">

Žaidimo lange, be žaidimo, galima atlikti šiuos veiksmus:
* Sustabdyti žaidimą(Pause)
* Pakeisti puses
* Išeiti iš žaidimo
* Pasiduoti kiekvienam iš žaidėjų

Šio žaidimo pagrindinės taisyklės yra ekvivalenčios tradicinių šaškių žaidimo taisyklėms:
* Žaidžiama vienas prieš vieną, kiekvienas žaidėjas pradžioje turi po 12 figūrėlių
* Pirmasis ėjimas pradedamas žaidėjo, turinčio šviesesnę spalva(raudoną)
* Ėjimo metu, galima pajudinti tik vieną figūrėlę ir tik priešininko kryptimi  
* Esant galimam kirtimui - kirtimas yra būtinas ir kitos figūrėlės pajudinti galimybės nėra
* Galimi keli kirtimai vienu ėjimu, jei susidaro tokia galimybė nukirtus pirmąją priešininko figūrėlę
* Karaliene tampama tada, kai figūrėlė pasiekia tolimiausią eilę arba kitaip pirmąją priešininko eilę
* Karalienė gali judėti tiek pirmyn, tiek atgal po kelis langelius
* Ėjimo anuliavimas nėra galimas
* Žaidimą laimi tas žaidėjas, kuris nukerta visas priešininko figūrėles arba žaidėjas, kurio priešininkas per visą savo ėjimui skirtą laiką neatliko ėjimo.

Žaidime, pasirinkus šaškę, rodomi galimi ėjimai ar kirtimai, jei tokie yra.
Pasibaigus žaidimui, grįžtama į pagrindinį meniu.

<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/7a356b57-665a-4f33-9f8e-dae05d0dd507" width="150" height="300">
<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/3d2551db-a8da-4940-8afe-141d13244769" width="150" height="300">
<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/49402809-d3e4-46d0-bb7e-5073798c84d3" width="150" height="300">
<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/6c270a87-afbc-4188-b21a-f520428f96b6" width="150" height="300">

Pasirinkus meniu punktą Options, atsidariusiame lange galima pasirinkti norimą lentos modelį.

<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/366134d5-55e3-4767-8416-bd98fe079139" width="150" height="300">

Pasirinkus Help, žaidėjai supažindinami su pagrindinėmis šaškių žaidimo taisyklėmis.

Pasirinkus History, žaidėjai supažindinami su šaškių žaidimo istorija.

Pasirinkus meniu punktą Leaderboard, rodoma žaidusių žaidėjų vardai bei jų laimėjimo kiekis. Šie rezultatai yra lokalūs, tai reiškia, kad matomi žaidėjai yra žaide tik jūsų naudojamame įrenginyje ir nėra galimybės juos perkelti į kitą įrenginį.

<img src="https://github.com/SaskesQ/Project_Saskes/assets/49096229/6d803b89-0ff1-427d-80e4-6399a796a514" width="150" height="300">

Pasirinkus Credits, parodoma programėlės kūrėjų informacija.