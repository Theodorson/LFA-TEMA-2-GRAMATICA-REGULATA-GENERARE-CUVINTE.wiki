                            Generare cuvinte pentru o gramatica regulata.
Structura Gramatica_regulata contine 3 variabile de tip string neterminala_inceput, terminala, neterminala_sfarsit.

Ex:
   S->aS 
1.  S - neterminala_inceput
2.  a - terminala
3.  S- neterminala_sfarsit

Functia citire_gramatica are rolul de a retine gramatica intr-un vector de tip Gramatica_regulata, si numarul de productii in variabila nr_productii.

Functia afisare_gramatica afiseaza gramtica.

Functia generare_cuvinte are rolul de a genera cuvintele de o lungime data. Aceasta primeste ca parametrii vectorul de tip Gramatica_regulta, numarul productiilor, neterminala de inceput, un string de tip cuvant care initial este gol, un contor_cuvant pentru a monitoriza lungimea cuvantului format de functie, initializat cu 0 si in final lungimea maxima a cuvantului. Functia este recursiva are prima conditie de oprire, daca contor_cuvant a ajuns la lungimea maxima si daca productia produce "*" (lambda) sau daca productia produce doar terminala (S->a), pe ecran se afiseaza cuvantul. Functiile neterminala_lambda si producere_doar_terminala, sunt doua functii de tip bool care au ca scop verificarea urmatoarelor proprietati, prima va returna true daca productia poate produce lambda, iar cea de a doua daca productia poate produce doar o terminala. Daca prima conditie de oprire nu este indeplinita, se va verifica urmatoarea conditie daca contor_cuvant este mai mic decat lungime maxima, daca aceasta este indeplinita se va intra intr-un ciclu si se va cauta productia care incepe cu neterminala corespunzatoare si se va verifica daca aceasta produce terminala. Conditiile fiind indeplinite variabila de tip string  "cuvant_generat_de_aceasta_productie" va fi initializat cu "", i se va adauga litera corespunzatoare productiei, se va testa daca neterminala de sfarsit a productiei exista si se va reapela functia, in caz contrar se va intra pe un caz special si anume daca contor_cuvant a ajuns la lungimea maxima si neterminala de sfarsit a productiei nu exista, in acest caz se va afisa cuvantul pe ecran. 