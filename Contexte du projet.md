

> From: michel.le@mairie-omnilib.fr

> To: Dev Team

> Subject: Lancement du projet OmniLib - Cadrage et règles de gestion

> Bonjour l'équipe,

> Je vous contacte aujourd'hui pour vous faire pars d'un nouveau projet de fusion de réseau de bibliothèques. Ce nouveau projet s'appelle "OmniLib". L'idée est de créer un portail unique capable de gérer à la fois le stock physique historique et numérique de médias. J'ai besoin de vous pour concevoir ce nouveau système.

> Pour vous donner le périmètre, notre catalogue contiendra bien sûr des livres physiques (qui ont un code-barres, un rayon spécifique et un état d'usure), mais aussi des E-books (définis par leur taille en Mo et leur format) et des films en VOD (avec une durée et une résolution). Évidemment, à la base, tous ces éléments peuvent être recherché soit par un titre, un auteur et/ou une année d'édition.

> Côté utilisateurs, nous aurons plusieurs profils. Un simple visiteur non inscrit pourra naviguer sur le portail pour chercher un document et voir s'il est disponible. Un adhérent "Standard" (abonnement gratuit) pourra faire la même chose, mais il aura en plus le droit d'emprunter des livres physiques sur place et de les réserver en ligne. Nous lançons également une offre "Premium" à 10€ par mois : ces adhérents auront en prime l'accès au téléchargement d'E-books et à la location VOD directement sur leurs liseuses Kandle.

> Il faudra prévoir un accès aux bibliothécaires. Ils auront des accès spécifiques pour mettre à jour le catalogue et valider les retours de livres au guichet.

> Concernant les règles métiers, soyez vigilants sur la gestion des emprunts. Un emprunt physique est strictement limité à 15 jours et relie un adhérent à un livre. Petite plus : quand un adhérent réserve un livre physique en ligne, il pourra choisir une option de livraison à domicile. Cette option coûte 5€ et devra déclencher automatiquement l'achat du titre de transport chez notre transporteur.

> Dernier point critique : à chaque fois qu'un adhérent essaie de faire une action (que ce soit réserver, emprunter au guichet ou télécharger un fichier), le système doit impérativement vérifier s'il a des pénalités de retard en cours. Si c'est le cas, l'action doit être bloquée immédiatement.

> Cordialement,

> Michel L.E. - Directeur du Projet OmniLib

```plantuml
@startuml
left to right direction

together{ 
	actor "simple visiteur" as simpleVisiteur
	actor "adhérent standar" as adherentStandar
	actor "adhérent premium" as adherentPremium
}
package OMNILIB{
	
	usecase "recherche media" as rechercheMedia
	usecase "identifier" as identifier
	usecase "gérer abonnement" as abonnement
	usecase "téléchargement" as telechargement
	usecase "location vod" as locationVOD
	usecase "empreinter" as empreinter
	usecase "réserver" as reserver
	usecase "payer livraison" as payerLivraison
}
adherentStandar -left-|> simpleVisiteur
adherentPremium -right-|> adherentStandar
simpleVisiteur -- rechercheMedia 
rechercheMedia .- identifier
identifier .- abonnement
adherentStandar -- empreinter
adherentStandar -- reserver 
adherentPremium -- locationVOD
adherentPremium -- telechargement
reserver .- payerLivraison : <<include>>



together{
actor "service trasport" as transport
actor "lisseuse kandle" as lisseuse 
}
payerLivraison --- transport
telechargement --- lisseuse 





@enduml
```


```mermaid
classDiagram

skinparam classAttributeIconSize 0
skinparam classFontStyle Bold

 class Media {
 <abstract>
+int  id
+String  titre
+String  auteur 
+int  anneeEdition
+bool  estDisponible()
}

class LivrePhysique {
  +String : codeBarres
  +String : rayon
  +String : etatUsure
}

class Ebook {
  +float : tailleMo
  +String : format
}

class FilmVOD {
  +int : dureeMin
  +String : resolution
}

 class Utilisateur {
 <abstract>
  +int : id
  +String :nom 
  +String : email
  +List<Media> : rechercher(titre, auteur, annee)
  +bool : voirDisponibilite(media)
}



class Adherent {
  +String : typeAbonnement 
  +bool : aDesPenalites()
  +Emprunt : emprunterLivre(livre)
  +Reservation : reserverLivre(livre, livraison)
}

class AdherentPremium {
  +float : tarifMensuel = 10.0
  +String : liseuse 
  +void : telechargerEbook(ebook)
  +void : louerVOD(film)
}

class Bibliothecaire {
  +String : matricule
  +void : mettreAJourCatalogue(media)
  +void : validerRetour(emprunt)
}

class Emprunt {
  +int : id 
  +Date : dateEmprunt
  +Date : dateRetourPrevue
  +Date : dateRetourReelle
  +int : dureeMaxJours = 15
  +bool : estEnRetard()
}

class Reservation {
  +int : id 
  +Date : dateReservation
  +bool : optionLivraison
  +float : fraisLivraison = 5.0
  +void : declencherAchatTransport()
}

class Penalite {
  +int : id
  +Date : dateDebut 
  +String : motif
  +bool : estActive
}

class Transporteur {
  +void : acheterTitreTransport(reservation)
}

Media <|-- LivrePhysique
Media <|-- Ebook
Media <|-- FilmVOD

Utilisateur <|-- Visiteur
Utilisateur <|-- Adherent
Adherent <|-- AdherentPremium
Utilisateur <|-- Bibliothecaire

Adherent "1" --> "0..*" Emprunt : possède
Adherent "1" --> "0..*" Reservation : effectue
Adherent "1" --> "0..*" Penalite : a
Emprunt "0..*" --> "1" LivrePhysique : concerne
Reservation "0..*" --> "1" LivrePhysique : porte sur
Reservation --> Transporteur : déclenche si livraison


```

```plantuml

@startuml

start
    -recherche sur le portail
    -naviguer
if (s'identifier) then(oui)
else (no)
stop
endif
if (Choix d'abonnement)then(paiment de l'abonnement 10$)
    :premium;
        switch(menu premium)
            case ()
                :Telecharger;
            case ()
                :location de VOD; 
            case()
                :reserver en ligne;
                :livraison a domicile;
            case()
                :emprunter;
        endswitch
        stop
else (no)
     :standard;
         switch(menu Standard)
            case()
                 :emprunter;
            case()
                :reserver en ligne;
                :livraison a domicile;
        endswitch
        stop
endif
    
@enduml
```