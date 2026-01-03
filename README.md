
Application microservices professionnelle pour la gestion de livres avec service de tarification intégré. Ce projet démontre une architecture microservices moderne avec mécanismes de résilience, monitoring et déploiement conteneurisé.



## 🛠️ Technologies

### Backend
- **Spring Boot 3.3.0** - Framework principal
- **Spring Data JPA** - Couche de persistance
- **Hibernate** - ORM
- **Spring Web** - API REST
- **Spring Boot Actuator** - Monitoring et health checks

### Résilience
- **Resilience4j** - Circuit Breaker et Retry patterns
  - Circuit Breaker configuré pour les appels inter-services
  - Retry automatique avec backoff exponentiel

### Base de données
- **MySQL 8.4** - Base de données de production
- **H2** - Base de données en mémoire pour le développement

### DevOps
- **Docker** - Conteneurisation
- **Docker Compose** - Orchestration multi-conteneurs
- **Maven** - Gestion des dépendances et build

#