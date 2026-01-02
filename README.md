# 🏦 Web Service SOAP avec JAX-WS et Spring Boot (TP13)

Ce projet illustre l'implémentation d'un **Web Service SOAP** en utilisant **Spring Boot** et **Apache CXF** (JAX-WS). Il s'agit d'une application de gestion de comptes bancaires permettant d'effectuer des opérations CRUD via le protocole SOAP.

## 🚀 Fonctionnalités

L'application expose les fonctionnalités suivantes à travers son service SOAP :
- **`getComptes`** : Récupérer la liste complète des comptes bancaires.
- **`getCompteById`** : Consulter les détails d'un compte spécifique via son ID.
- **`createCompte`** : Enregistrer un nouveau compte bancaire (Solde, Date de création, Type).
- **`updateCompte`** : Mettre à jour les informations d'un compte existant.
- **`deleteCompte`** : Supprimer un compte de la base de données.

## 🛠️ Stack Technique

- **Java 17**
- **Spring Boot 3.5.7**
- **Spring Data JPA** (Persistance des données)
- **H2 Database** (Base de données en mémoire pour le développement)
- **Apache CXF** (Implémentation SOAP JAX-WS)
- **Lombok** (Réduction du code boilerplate)
- **Maven** (Gestionnaire de dépendances)

## 📁 Structure du Projet

```text
src/main/java/com/example/demo/tp13/
├── config/         # Configuration CXF et exposition du service
├── entities/       # Entité JPA 'Compte'
├── enums/          # Énumération 'TypeCompte' (COURANT, EPARGNE)
├── repositories/   # Interface Spring Data JPA 'CompteRepository'
└── ws/             # Interface et Implémentation du Service SOAP
```

## ⚙️ Installation et Exécution

1. **Cloner le repository** :
   ```bash
   git clone https://github.com/tribalx1/Web-Service-SOAP-avec-JAX-WS-et-Spring-Boot.git
   cd tp13
   ```

2. **Compiler le projet** :
   ```bash
   mvn clean install
   ```

3. **Lancer l'application** :
   ```bash
   mvn spring-boot:run
   ```

L'application démarrera par défaut sur le port **8080**.

## 🔗 Accès aux Endpoints

- **WSDL du Service** : `http://localhost:8080/ws/CompteSoapService?wsdl`
- **Console H2** : `http://localhost:8080/h2-console`
  - *JDBC URL* : `jdbc:h2:mem:testdb` (ou selon configuration dans application.properties)

## 📡 Exemple de Requête SOAP

### Créer un compte
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.tp13.demo.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:createCompte>
         <compte>
            <solde>5500.0</solde>
            <type>COURANT</type>
         </compte>
      </ws:createCompte>
   </soapenv:Body>
</soapenv:Envelope>
```

---
*Projet réalisé pour illustrer l'intégration de JAX-WS dans un écosystème Spring Boot moderne.*
