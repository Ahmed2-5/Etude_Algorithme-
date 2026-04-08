Algorithme Exercice2 
Variables 
	Nom : chaine de caractere 
	Age : Entier
	
Début 
	Ecrire ("veillez saisir votre Nom:"	)
	Lire(Nom)
	Ecrire("veillez saisir votre Age:")
	Lire(Age)
	Ecrire("Bonjour ", Nom, "tu as", Age ," Ans et bienvenue à l'universite")
Fin

Algorithme Exercice3
Variables
 Perimetre , Largeur , Longeur , Surface : Réel 
 Début
	Ecrire(" veillez saisir la Largeur du rectangle ")
	Lire(Largeur)
	Ecrire("veillez saisir la Longeur du rectangle")
	Lire(Longeur)
	
	Perimetre <-- 2 * ( Largeur + Longeur) 
	Surface <-- Largeur * Longeur 
	
	Ecrire(" la Surface du rectangleest ",Surface," et le Perimetre du rectangle est ",Perimetre)
	Fin
	
%nous allons écrire un algorithme qui demande à l'utilisateur de saisir deux réels X et Y, et qui affiche la puissance X par Y.%
Algorithme Exercice4
% alors pour cette Algorithme on a deux methode % 
%methode 1 %

Variables 
 X , Y , P , Indice: Entier 
 
 Début
 
	Ecrire(" veuillez saisir les deux Réel X et Y ")
	Lire( X , Y ) 
	
	P <-- X^Y 
	Ecrire("la resultat de X puissance Y est : ",P )
Fin

%methode2%

Début
	Ecrire(" veuillez saisir les deux Réel X et Y ")
	Lire( X , Y ) 
	P <-- 1 
	
	Pour Indice <- 1 à Y pas 1 faire 
		P <-- P * X
	Fin Pour 
		Ecrire("la resultat de X puissance Y est : ",P )
	
Fin


%nous allons écrire un algorithme opérations qui calcule la somme, le produit, la différence et la division de deux nombre %
Algorithme Exercice5
Variables 
 X , Y , somme , Produit , différence , division : Réel
 
 Début
	Ecrire("veillez Donner les deux nombre X et Y ") 
	Lire(X , Y) 
	
	somme <-- X + Y 
	produit <-- x * Y 
	
	Si X >= Y alors
	différence <-- X - Y 
	division <-- X / Y 
	Sinon
	différence <-- y - X 
	division <-- y / X 
	Fin Si
	
	Ecrire(" la somme est :", somme, " le produit est :" , produit," La différence est :", différence, "et la division est :", division)
Fin
	

% nous allons écrire un algorithme qui demande à l'utilisateur de taper 5 notes et qui affiche leur somme et leur moyenne.%

Algorithme Exercice6

Variables
	Indice : Entier
	Somme , Moyenne : Réel 
	Tableau N (5) : Réel
	
Début
	
	somme <-- 0 

Pour Indice <-- 0 à 4 pas 1 faire

		Ecrire("Donner la note de la matiere numero :" Indice + 1)
		Lire(N[Indice])
		S <-- S + N[I]
Fin Pour 

Ecrire(" La somme des notes est :",somme) ;
Moyenne <-- Somme / 5 ;
Ecrire(" la moyenne est : ", Moyenne ) ; 

Fin 


% nous allons écrire un algorithme qui demande à l'utilisateur de taper le rayon d’une sphère, puis calcule et affiche son volume.%

Algorithme Exercice7
Constante 
	pi <-- 3.14
Variables
	VolumeSphére , rayon : Réel
	
Début

	Répeter 
	Ecrire(" donnez le rayon :")
	Lire(rayon)
	Jusqu'a rayon >= 0 

	VolumeSphére <-- ( 4 * pi * (rayon ^ 3)) / 3 

	Ecrire("le volume du sphere est : " VolumeSphére) 
Fin


%nous allons écrire un algorithme qui demande à l’utilisateur de saisir 2 entiers A et B, qui échange le contenu des variables A et B puis qui affiche A et B.%
Algorithme Exercice8
Variables
	A , B , X : Réel
	
Début
	Ecrire("veillez saisir les deux entiers A et B ")
	Lire(A , B ) 
	
	X<--A 
	A<--B 
	B<--X 
	
	Ecrire("A est :",A)
	Ecrire("B est :", B)
	
Fin

%nous allons écrire un algorithme qui demande à l’utilisateur de saisir 2 entiers A et B, qui échange le contenu des variables A et B puis qui affiche A et B. Cette fois sans utiliser d’autre variable que A et B.%
Algorithme Exercice9

Variables 
 A ,B : Réel
 
Début
	Ecrire("Donnez les deux nombres A et B ") 
	Lire(A , B ) 
	
A <-- A + B 
B <-- A - B 
A <-- A - B 
Ecrire(" les deux chiffres A et B sont : ",A , B) 
Fin 



%nous allons écrire un algorithme qui demande un temps T (entier) exprimé en secondes, et qui le convertit en heures, minutes, secondes.
Exemple : T = 56263 seconds =15 heures 37 minutes 43 seconds.%

Algorithme Exercice10 
Variables
	T , heures , minutes , secondes : Entier

Début
	Ecrire(" donnez un Temps en secondes :")
	Lire(T)
	
	heures <-- T div (60 * 60)
	T <-- T mod (60 * 60) 
	minutes <-- T div 60 
	secondes <-- T mod 60 
	
	Ecrire("d'apres ton chiffre on a ",heures,":Heures",minutes,":minutes",secondes,":secondes")
Fin



 nous allons écrire un algorithme retourne si deux nombres entiers donnés sont de même signe ou non.
Algorithme Exercice11

Variables
	A , B : Réel 
	
Début
	Ecrire("donnez deux chiffres A et B ")
	Lire(A , B ) 
	
%methode 1 %
	Si (A >= 0 et B >= 0) ou ( A < 0 et B < 0 ) alors
	Ecrire(" les deux chiffres sont de meme signe ")
	Sinon
	Ecrire(" les deux chiifres ne sont pas de meme signe ")
%methode 2%
	Si A *  B > 0 alors
	Ecrire(" les deux chiffres sont de meme signe ")
	Sinon
	Ecrire(" les deux chiifres ne sont pas de meme signe ")
Fin


%nous allons écrire un algorithme qui échange les contenus de deux données numérique si elles sont de même signe, sinon il met la somme des deux dans la première donnée et leur produit dans la seconde.%
Algorithme Exercice12
Variables
 A , B , X : Réel
 
 Début
	Ecrire("donnez deux chiffres A et B ")
	Lire(A , B ) 
	X <--A 
	
	Si A * B > 0 alors 
		A <-- B 
		B <-- X 
	Sinon
		A <-- A + B 
		B <-- X * B 
	Fin Si 
	
	Ecrire("la valeur de A et :" , A , " et la valeur de B est :" ,B)
Fin
		
		
%nous allons écrire l'algorithme qui résout le problème suivant : 
Un magasin facture 0,30 dh les dix premières photocopies, 0,25 dh les vingt suivantes 
et 0,20 dh au-delà. Rédiger un algorithme qui demande à l’utilisateur le nombre de photocopies effectuées 
et qui affiche la facture correspondante.%

Algorithme Exercice13 
Variables
		NbFC : Entier
		facture : Réel 
		
Début
	Ecrire(" Donnez le nombre de copier a effectuer ") 
	Lire(NbFC) 
	
	Si  0 =< NbFC <= 10 alors
	facture <-- NbFC * 0.30 ;
		Sinon Si 10 < NbFC <= 30 alors
	NbFC <-- NbFC - 10 
	facture <-- (10 * 0.30 ) + (NbFC * 0.25) 
		Sinon 
	NbFC <-- NbFC - 30 
	facture <-- (10 * 0.30 ) + (20 * 0.25) + (NbFC * 0.20) 
		Fin Si 
	Fin Si
	
	Ecrire("votre facture est : " facture)
	
Fin

	

%nous allons écrire un algorithme demande l’âge d’un enfant à l’utilisateur. 
Ensuite, il l’informe de sa catégorie : "Poussin" de 6 à 7 ans,
 "Pupille" de 8 à 9 ans, "Minime" de 10 à 11 ans, "Cadet" après 12 ans.%

Algorithme Exercice14 
Variables
		Age : Entier
Début
	Ecrire(" Donnez l’âge de votre enfant") 
	Lire(Age)
	
	Si 6 <= Age <= 7 alors
	Ecrire("l'enfant apartient au categorie Poussin") 
		Sinon Si 8 <= Age <= 9 alors
		Ecrire("l'enfant apartient au categorie Pupille ")
			Sinon Si 10 <= Age <= 11 alors
				Ecrire("l'enfant apartient au categorie Minime")
					Sinon Si Age >= 12 alors
					Ecrire("l'enfant apartient au categorie Cadet")
					Sinon ("l'age que vous donner doit etre +6 ") 
					Fin Si 
			Fin Si 		
		Fin Si 
	Fin Si 
Fin 	



%nous allons écrire un algorithme permettant de saisir trois 
notes (sur 20) d'un étudiant, calculant sa moyenne et affichant
 cette moyenne avec la mention ("Bien" à partir de 16, 
 "Bien" entre 14 et 16, "Assez bien" entre 12 et 14,
 "Passable" entre 10 et 12, "Insuffisant" en dessous de 10)%
 Algorithme Exercice15 
 Variables 
	Tableau note (3) : Réel 
	moyenne , Somme  : Réel 
	Indice : Entier
	
Début 
Somme <-- 0
	Pour Indice <-- 0 à 2 pas 1 faire 
	Ecrire(" Donner la note de la matiere numero :" ,Indice + 1 ) 
	Lire(Note[Indice])
	somme <-- somme + note[Indice] ; 
	Fin Pour 
	
	moyenne <-- somme / 3 
	
	Si moyenne < 10 alors 
	Ecrire("  mention : Insuffisant") 
	Sinon Si  moyenne >= 10 et moyenne < 12 alors
			Ecrire("mention : Passable") 
	Sinon Si moyenne >=12 et moyenne <14 alors
			Ecrire("mention : Assez bien") 
	Sinon Si moyenne >=14 et moyenne < 16 alors
			Ecrire("mention : Bien") 
	Sinon Ecrire("mention : Tres Bien" ) 
	
	Fin Si 
	Fin Si 
	Fin Si 
	Fin Si 
Fin 
	

% nous allons écrire un algorithme qui affiche la ou les solutions d’une équation du second degré.%
Algorithme Exercice16 
Variables
	a , b , c : Réél  
	X1 , X2 , X0 , delta : Réel 

Début 

	Ecrire ("  Donnez la valeur du variable a ") 
	Lire(a) 
	Ecrire ("  Donnez la valeur du variable b ") 
	Lire(b) 
	Ecrire ("  Donnez la valeur du variable c ") 
	Lire(c) 
	
	delta <-- b^2 - 4 *( a * c)
	
	Si delta > 0 alors
	X1 <-- -b + racine(delta) / 2 * a
	X2 <-- -b - racine(delta) / 2 * a
	Ecrire(" la solution sont comme suite X1 :" , X1," et X2:",X2) 
	Sinon Si delta = 0 alors
	X0 <-- -b / 2 * a 
	Ecrire("on a une seule solution est X0:",X0) 
	Sinon Ecrire(" on a pas de solution pour cette equation ") 
	Fin Si 
	Fin Si 
Fin 

%nous allons écrire l'algorithme qui résout le problème suivant :
Les habitants d’une ville paient l’impôt selon les règles suivantes :
Les hommes de plus de 20 ans paient l’impôt
Les femmes paient l’impôt si elles ont entre 18 et 35 ans
Les autres ne paient pas d’impôt
Ecrire un algorithme qui demande l’âge et le sexe d’un habitant et affiche si celui-ci est imposable. 
%

Algorithme Exercice17
Variables
	sexe : chaine de caractere
	Age : Entier 
	
Début 
	Ecrire(" veuillez saisir votre sexe ") 
	Lire (sexe) 
	Ecrire(" veuillez saisir votre age") 
	Lire(Age) 
	
	Si sexe = " homme" et Age >= 20 alors
	Ecrire(" vous devez payer les impots ") 
	Sinon Si sexe="femme" et ( 18 <= age >=35 ) alors
	Ecrire("vous devez payer les impots ")
	Sinon Ecrire("vous ne devez pas payer les impots ") 
	
	Fin Si 
	Fin Si 
Fin 


%nous allons écrire l'algorithme qui résout le problème suivant :
Les produits vendus dans un magasin sont classés en trois catégori
es de point de vue TVA : A=7%,% B=20% %et C=25%%. Ecrivez un 
 Prix qui calcule le prix TTC d’un produit connaissant son prix hor
 s taxe et sa catégorie%

Algorithme Exercice18

Variables 
 categorie : char
 PrixHtc , PrixTTC : Réel 
 
 Début
 
 Ecrire("veuillez saisir la categorie du protuit soit A soit B et soit C ") 
 Lire(categorie) 
 Ecrire("veuillez saisir le prix hors taxe du produit ") 
 Lire(PrixHtc)
 
 Cas categorie vaut 
 A : 
 PrixTTC <-- PrixHtc + ( PrixHtc * 7 / 100)
 Ecrire(" le prix de ce produit en TTC est :" PrixTTC) 
 B : 
 PrixTTC <-- PrixHtc + ( PrixHtc * 20 / 100)
 Ecrire(" le prix de ce produit en TTC est :" PrixTTC)
 C : 
  PrixTTC <-- PrixHtc + ( PrixHtc * 25 / 100)
 Ecrire(" le prix de ce produit en TTC est :" PrixTTC)
 Sinon (" la categorie n'existe pas") 
 Fin cas 
 
 Fin 
 
 %Dans cette vidéo, nous allons écrire un algorithme qui retourne le nombre des jours d'un mois.%
 Algorithme Exercice19 
 Variables 
	mois : chaine de caractere 
Début 
	Ecrire("veuillez saisir le mois ") 
	Lire(mois)
	
	cas mois vaut 
	"Janvier" , "mars" , "may" , "juillet" , "aout" , "october" , "december" : 
	Ecrire(" le mois contient 31 jours ")  
	
	"Avril" , "juin" , "september" , "Nobember" : 
	Ecrire(" le mois contient 30 jours" )  
	
	"Fevrier" :	Ecrire(" le mois contient 28 jours ou bien 29 jours ") 
	Sinon 
	Ecrire(" le mois n'existe pas ") 
	Fin Cas
Fin


%nous allons écrire un algorithme qui demande deux nombres entiers et l’une des opérateurs suivant : + , - , * , / puis effectue l’opération correspond et affiche le résultat de cette opération.%

Algorithme Exercice20 
Variables
	resultat , A , B : Réel 
	choix : Entier 
Début 

	Ecrire(" veuillez saisir les deux chiffre A et B " )
	Lire (A , B ) 
	
	Ecrire(" veuillez choisir 1 pour Addition 2 : pour Substruction et 3 pour division ") 
	Lire(choix )
	 
	Cas choix vaut 
	1 : 
	Ecrire("vous avez choisir addition alors la resultat est :" A + B ) 
	2 : 
	Si A > B alors 
	Ecrire("vous avez choisir substruction alors la resultat est :" A - B ) 
	Sinon
	Ecrire("vous avez choisir substruction alors la resultat est :" B - A )
	Fin Si
	3 : 
	Si  A >= B  et B <> 0 alors 
	Ecrire("vous avez choisir addition alors la resultat est :" A / B ) 
	Sinon Si B >= A et A <> 0 alors 
	Ecrire("vous avez choisir addition alors la resultat est :" B / A )
	Sinon 
	Ecrire(" la division est impossible ") 
	Fin Si 
	Fin Si 
	Sinon Ecrire(" le choix n'existe pas ") 
	
	Fin cas 
	
Fin 


	
	
