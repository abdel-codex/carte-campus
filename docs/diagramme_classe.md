# Diagramme de classes V1 — Carte campus et restauration

Responsable de conception : Mamarou Sadou Mohamed-Almoctar 

Lecture : `<|--` veut dire « hérite de », `..>` veut dire « utilise », `-` est privé, `+` est public.

## 1. Le noyau commun (tous) et le module Cartes(AbdelRahim)

```mermaid
classDiagram
    class Montant {
        -francs long
        +francs() long
        +additionner(autre Montant) Montant
        +soustraire(autre Montant) Montant
    }
    class CategorieUsager {
        <<enumeration>>
        etudiant
        personnel
        visiteur
    }
    class TypeOperation {
        <<enumeration>>
        recharge
        paiement
    }
    class Date {
        -jour int
        -mois int
        -annee int
    }
    class Operation {
        -type TypeOperation
        -montant Montant
        -date Date
        -description string
    }
    class Plafonds {
        +soldeMaximal Montant
        +repasMaximumParJour int
    }
    class Carte {
        -matricule string
        -categorie CategorieUsager
        -solde Montant
        -bloquee bool
        -repasDuJour int
        -plafonds Plafonds
        -historique vector~Operation~
        +crediter(montant Montant) void
        +debiter(montant Montant) void
        +bloquer() void
        +debloquer() void
        +enregistrerRepas(date Date) void
        +ajouterOperation(operation Operation) void
        +historique() vector~Operation~
        +solde() Montant
        +matricule() string
    }
    class RegistreCartes {
        -cartes vector~Carte~
        +creer(matricule string, categorie CategorieUsager) Carte
        +retrouver(matricule string) optional~Carte~
        +toutes() vector~Carte~
    }
    class StockageCartes {
        -chemin string
        +sauvegarder(registre RegistreCartes) void
        +charger() RegistreCartes
    }
    class ExportCsv {
        +exporterCartes(registre RegistreCartes, fichier string) void
    }
    class RapportCarte {
        +afficher(carte Carte) void
    }
    class ErreurRestauration {
        <<exception>>
    }
    class CarteIntrouvable
    class CarteBloquee
    class DoublonCarte
    class SoldeInsuffisant
    class PlafondDepasse

    Operation ..> TypeOperation
    Operation ..> Montant
    Operation ..> Date
    Carte ..> Montant
    Carte ..> CategorieUsager
    Carte ..> Plafonds
    Carte ..> Operation
    RegistreCartes ..> Carte
    StockageCartes ..> RegistreCartes
    ExportCsv ..> RegistreCartes
    RapportCarte ..> Carte
    ErreurRestauration <|-- CarteIntrouvable
    ErreurRestauration <|-- CarteBloquee
    ErreurRestauration <|-- DoublonCarte
    ErreurRestauration <|-- SoldeInsuffisant
    ErreurRestauration <|-- PlafondDepasse
```

## 2. Le module Recharges (Mohamed)

```mermaid
classDiagram
    class MoyenDeRecharge {
        <<abstract>>
        +decrire() string
    }
    class Especes {
        +decrire() string
    }
    class MobileMoney {
        -operateur string
        -numero string
        +decrire() string
    }
    class Virement {
        -reference string
        +decrire() string
    }
    class ServiceRecharge {
        +recharger(carte Carte, montant Montant, moyen MoyenDeRecharge, date Date) Operation
    }
    class HistoriqueOperations {
        +pour(carte Carte) vector~Operation~
    }
    class StockageOperations {
        -chemin string
        +sauvegarder() void
        +charger() void
    }
    class RapportHistorique {
        +afficher(carte Carte) void
        +exporter(carte Carte, fichier string) void
    }

    MoyenDeRecharge <|-- Especes
    MoyenDeRecharge <|-- MobileMoney
    MoyenDeRecharge <|-- Virement

    ServiceRecharge ..> MoyenDeRecharge
    ServiceRecharge ..> Carte
    ServiceRecharge ..> Operation
    HistoriqueOperations ..> Operation
    StockageOperations ..> Operation
    RapportHistorique ..> HistoriqueOperations
```

## 3. Le module Paiements(Souleymane)

```mermaid
classDiagram
    class PolitiqueTarifaire {
        <<abstract>>
        +prix() Montant
    }
    class TarifEtudiant {
        +prix() Montant
    }
    class TarifPersonnel {
        +prix() Montant
    }
    class TarifVisiteur {
        +prix() Montant
    }
    class ReglesRestauration {
        -chemin string
        -plafonds Plafonds
        +charger() void
        +prix(categorie CategorieUsager) Montant
        +plafonds() Plafonds
    }
    class ServicePaiement {
        +payer(carte Carte, categorie CategorieUsager, date Date) Operation
    }
    class RapportPaiements {
        +afficher(date Date) void
        +exporter(date Date, fichier string) void
    }

    PolitiqueTarifaire <|-- TarifEtudiant
    PolitiqueTarifaire <|-- TarifPersonnel
    PolitiqueTarifaire <|-- TarifVisiteur

    ServicePaiement ..> PolitiqueTarifaire
    ServicePaiement ..> ReglesRestauration
    ServicePaiement ..> Carte
    ServicePaiement ..> Operation
    ReglesRestauration ..> Plafonds
    RapportPaiements ..> Operation
```

## 4. Le lien avec le socle

```mermaid
classDiagram
    direction LR
    class Personne
    class Etudiant
    class Enseignant
    class Matricule
    class Carte

    Personne <|-- Etudiant
    Personne <|-- Enseignant
    Personne ..> Matricule
    Carte ..> Matricule
```

Le socle ne connaît jamais la carte : notre module utilise le socle, sans le modifier. La carte retrouve son titulaire par le matricule.


