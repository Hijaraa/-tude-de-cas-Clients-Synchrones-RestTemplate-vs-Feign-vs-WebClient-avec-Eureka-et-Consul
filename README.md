# Étude de cas : Clients Synchrones - RestTemplate vs Feign vs WebClient avec Eureka et Consul

Ce projet compare les performances et l'utilisation de trois clients HTTP synchrones dans Spring Boot :
- **RestTemplate** (déprécié mais encore utilisé)
- **Feign** (déclaratif)
- **WebClient** (réactif)

Le projet utilise également deux registres de service :
- **Eureka** (Netflix)
- **Consul** (HashiCorp)

## Architecture

Le projet est composé de trois microservices :

1. **eureka-server** (Port 8761) : Serveur de découverte Eureka
2. **service-voiture** (Port 8081) : Service qui expose des données de voitures
3. **service-client** (Port 8080) : Service client qui utilise les trois types de clients HTTP

## Prérequis

- Java 17 ou supérieur
- Maven 3.6+
- Docker et Docker Compose (pour Prometheus et Grafana)
- Consul (optionnel, si vous voulez tester avec Consul au lieu d'Eureka)

## Structure du projet

```
.
├── eureka-server/          # Serveur Eureka
├── service-voiture/        # Service de voitures
├── service-client/         # Service client avec RestTemplate, Feign et WebClient
├── docker-compose.yml      # Configuration pour Prometheus et Grafana
├── prometheus.yml          # Configuration Prometheus
└── grafana/                # Configuration Grafana
```

## Installation et exécution

### 1. Cloner le projet

```bash
git clone https://github.com/Hijaraa/-tude-de-cas-Clients-Synchrones-RestTemplate-vs-Feign-vs-WebClient-avec-Eureka-et-Consul.git
cd -tude-de-cas-Clients-Synchrones-RestTemplate-vs-Feign-vs-WebClient-avec-Eureka-et-Consul
```

### 2. Compiler le projet

```bash
# Compiler tous les modules
mvn clean install
```

### 3. Exécuter avec Eureka (par défaut)

#### Étape 1 : Démarrer Eureka Server

```bash
cd eureka-server
mvn spring-boot:run
```

Le serveur Eureka sera accessible sur : http://localhost:8761

#### Étape 2 : Démarrer le service-voiture

```bash
cd service-voiture
mvn spring-boot:run
# Ou avec le profile eureka explicitement :
mvn spring-boot:run -Peureka
```

Le service sera accessible sur : http://localhost:8081

#### Étape 3 : Démarrer le service-client

```bash
cd service-client
mvn spring-boot:run
# Ou avec le profile eureka explicitement :
mvn spring-boot:run -Peureka
```

Le service sera accessible sur : http://localhost:8080

### 4. Exécuter avec Consul (optionnel)

Si vous avez Consul installé et en cours d'exécution sur localhost:8500 :

#### Étape 1 : Démarrer Consul

```bash
# Si Consul est installé
consul agent -dev
```

#### Étape 2 : Démarrer le service-voiture avec le profile consul

```bash
cd service-voiture
mvn spring-boot:run -Pconsul
```

#### Étape 3 : Démarrer le service-client avec le profile consul

```bash
cd service-client
mvn spring-boot:run -Pconsul
```

**Note** : Pour utiliser Consul, vous devez désactiver Eureka dans les fichiers `application.yml` ou utiliser des profils Spring différents.

### 5. Démarrer Prometheus et Grafana (optionnel, pour le monitoring)

```bash
docker-compose up -d
```

- Prometheus sera accessible sur : http://localhost:9090
- Grafana sera accessible sur : http://localhost:3000
  - Username: `admin`
  - Password: `admin`

## Tests des endpoints

Une fois tous les services démarrés, vous pouvez tester les trois types de clients :

### RestTemplate
```bash
curl http://localhost:8080/api/clients/1/car/rest
```

### Feign
```bash
curl http://localhost:8080/api/clients/1/car/feign
```

### WebClient
```bash
curl http://localhost:8080/api/clients/1/car/webclient
```

## Endpoints disponibles

### Service Client (Port 8080)
- `GET /api/clients/{id}/car/rest` - Utilise RestTemplate
- `GET /api/clients/{id}/car/feign` - Utilise Feign
- `GET /api/clients/{id}/car/webclient` - Utilise WebClient

### Service Voiture (Port 8081)
- `GET /api/cars/byClient/{clientId}` - Retourne une voiture pour un client donné
- `GET /actuator/health` - Health check
- `GET /actuator/prometheus` - Métriques Prometheus

### Eureka Server (Port 8761)
- `GET /` - Dashboard Eureka

## Métriques et monitoring

Le projet expose des métriques Prometheus sur :
- Service Client : http://localhost:8080/actuator/prometheus
- Service Voiture : http://localhost:8081/actuator/prometheus

Ces métriques peuvent être visualisées dans Grafana après configuration.

## Technologies utilisées

- **Spring Boot** 3.2.3
- **Spring Cloud** 2023.0.0
- **Eureka Server/Client** (Netflix)
- **Consul Discovery** (HashiCorp)
- **OpenFeign**
- **WebFlux / WebClient**
- **Micrometer / Prometheus**
- **Docker / Docker Compose**
- **Grafana**

## Profiles Maven

- `eureka` : Utilise Eureka pour la découverte de services (activé par défaut)
- `consul` : Utilise Consul pour la découverte de services

## Notes importantes

- RestTemplate est déprécié depuis Spring 5.0, mais reste présent pour comparaison
- WebClient est la solution recommandée pour les nouvelles applications (réactif)
- Feign est une solution déclarative très pratique et populaire
- Le service-voiture simule un délai de 50ms pour simuler un appel réseau

## Auteur

Projet d'étude de cas comparant les clients HTTP synchrones dans Spring Cloud.

## License

Ce projet est fourni à des fins éducatives.

