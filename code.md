#### **HTML - Hyper Text Markup Language**

<Žyma>        Čia yra elemento turinys      </Žyma>

|  Opening tag name   Element content   Closing tag name  |



&#x20;**Tai index.html failas:**

<!DOCTYPE html>

<html>

&#x20; <head>

&#x20;   <title>Puslapio pavadinimas</title>

&#x20; </head>

&#x20; <body>



&#x20;   <h1>Tai yra antraštė</h1>

&#x20;   <p>Tai yra paragrafas.</p>

&#x20;   <div>O čia yra turinio skyrius.</div>



&#x20; </body>

</html>



**Komentaras tekste:**



<!-- This is a comment →

<p>This is a paragraph.</p>

<!-- Remember to add more information here -->



**Formatavimo elementai:**



<b> Bold **text**</b>

<strong>Important **text**</strong>

<i>*Italic text*</i> 

<em> *Emphasized text*</em>

<mark> - **Marked text**</mark>



<small> - Small text</small>

<del> - ~~Deleted text~~</del>

<ins> - Inserted text</ins>

<sup> - Superscript text</sup>

<sub> - Subscript text</sub>

<br> - Naujos eilutės identifikatorius



**Semantiniai elementai / Landmark elements:**



<div>     Aprašo sritį dokumente arba kitoje srityje

<span>    Nurodoma nedidelė dalis informacijos dokumente arba srityje

<header>  Nustato antraštės reikšmę dokumente arba sekcijoje

<footer>  Apibrėžia poraštę dokumente arba sekcijoje

<main>    Nurodo pagrindinį turinį dokumente

<section> Aprašo sekcija dokumente

<article> Aprašo straipsnio sritį

<aside>   Apibrėžia atskirą turinį, bet ne pagrindinį puslapio turinį



**Įdomiausi HTML5 elementai:** 



Semantiniai elementai: <header>, <footer>, <article>, ir <section>



Formų atributai: number, date, time, calendar, ir range.



Grafiniai elementai: <svg> ir <canvas>



Multimedia elementai: <audio> ir <video>





**HTML lentelės:**



<table>

&#x20; <tr>

&#x20;   <th>Firstname</th>

&#x20;   <th>Lastname</th> 

&#x20;   <th>Age</th>

&#x20; </tr>

&#x20; <tr>

&#x20;   <td>Jill</td>

&#x20;   <td>Smith</td> 

&#x20;   <td>50</td>

&#x20; </tr>

&#x20; <tr>

&#x20;   <td>Eve</td>

&#x20;   <td>Jackson</td> 

&#x20;   <td>94</td>

&#x20; </tr>

</table>



#### **GIT \[V]ersion \[C]ontrol \[S]ystem for tracking changes in files**



git config --global user.name "Vardenis Pavardenis"

git config --global user.email "v.pavardenis@pastas.lt"



touch .gitignore FUNKCIJA INFORMACIJOS IGNORAVIMUI (SLAPTAŽODŽIAI,PRIVATI INFO, NEĮTRAUKIAMA Į GIT)



**Projekto inicijavimas:**



git init



&#x20;git add .



&#x20;git commit -m "nuspalvinau teksta margai"



&#x20;git status



&#x20;git checkout fef3bd338b36f9cbec7d5fd561477345ec10d68c



**Nuorodos, paveikslėliai, atributai, Formos, HTML5 tagai:**

<p title="Esu paragrafo užuomina">

&#x20;   Tai paragrafas

</p>



Nuoroda į puslapį:

<a href="http://google.lt">Nuoroda į Google</a>



Paveikslėlis:

<img src="https://www.vilniuscoding.lt/wp-content/themes/vcs/assets/img/logo-01.svg" />



<img src="logo.jpg"/> - logo.jpg yra tame pačiame  kataloge kur ir esamas dokumentas



<img src="img/logo.jpg"/> - logo.jpg yra img kataloge atskaitoje nuo esamo dokumento



<img src="/img/logo.jpg"/>  - logo.jpg yra img kataloge atskaitoje nuo pagrindinio puslapio



<img src="../logo.jpg"/>  - logo.jpg yra kataloge vienu katalogo lygiu aukščiau nuo esamo dokumento



























