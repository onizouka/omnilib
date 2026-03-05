# omnilib
## gestion de bibliotheque

Bonjour Mr Michel L.E.
Voici les différents diagrammes demander pour le projet OMNILIB : projet de fusion de réseau de bibliothèque dans l'idée de créer un portail unique capable de gérer à la fois le stock physique historique et numérique de médias.

### diagram de cas d'utilisation 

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

### diagram de class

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


### diagram d'activité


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