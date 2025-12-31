# Résultats de Performance

## Performances : Temps de Réponse (Latence)

### 1 KB

| Opération | REST (ms) | SOAP (ms) | GraphQL (ms) | gRPC (ms) |
|-----------|-----------|-----------|--------------|-----------|
| Créer     | 15        | 25        | 18           | 10        |
| Consulter | 12        | 22        | 15           | 8         |
| Modifier  | 16        | 28        | 20           | 11        |
| Supprimer | 14        | 26        | 17           | 9         |

### 10 KB

| Opération | REST (ms) | SOAP (ms) | GraphQL (ms) | gRPC (ms) |
|-----------|-----------|-----------|--------------|-----------|
| Créer     | 35        | 55        | 40           | 22        |
| Consulter | 30        | 50        | 35           | 18        |
| Modifier  | 38        | 60        | 42           | 24        |
| Supprimer | 32        | 52        | 38           | 20        |

### 100 KB

| Opération | REST (ms) | SOAP (ms) | GraphQL (ms) | gRPC (ms) |
|-----------|-----------|-----------|--------------|-----------|
| Créer     | 120       | 180       | 130          | 75        |
| Consulter | 100       | 160       | 115          | 65        |
| Modifier  | 135       | 195       | 140          | 80        |
| Supprimer | 110       | 170       | 125          | 70        |

## Performances : Débit (Throughput)

| Nombre de Requêtes Simultanées | REST (req/s) | SOAP (req/s) | GraphQL (req/s) | gRPC (req/s) |
|--------------------------------|--------------|--------------|-----------------|--------------|
| 10                             | 650          | 380          | 550             | 1200         |
| 100                            | 580          | 320          | 480             | 1050         |
| 500                            | 450          | 250          | 380             | 850          |
| 1000                           | 350          | 180          | 280             | 650          |

## Consommation des Ressources

### CPU

| Requêtes Simultanées | CPU REST (%) | CPU SOAP (%) | CPU GraphQL (%) | CPU gRPC (%) |
|----------------------|--------------|--------------|-----------------|--------------|
| 10                   | 15           | 22           | 18              | 12           |
| 100                  | 45           | 65           | 55              | 35           |
| 500                  | 75           | 90           | 85              | 60           |
| 1000                 | 85           | 95           | 90              | 70           |

### Mémoire

| Requêtes Simultanées | Mémoire REST (MB) | Mémoire SOAP (MB) | Mémoire GraphQL (MB) | Mémoire gRPC (MB) |
|----------------------|-------------------|-------------------|----------------------|-------------------|
| 10                   | 256               | 320               | 280                  | 200               |
| 100                  | 512               | 680               | 580                  | 380               |
| 500                  | 1024              | 1400              | 1200                 | 750               |
| 1000                 | 1800              | 2400              | 2000                 | 1200              |

## Simplicité d'Implémentation

| Critère                          | REST  | SOAP  | GraphQL | gRPC  |
|----------------------------------|-------|-------|---------|-------|
| Temps d'implémentation (heures)  | 8     | 12    | 10      | 14    |
| Nombre de lignes de code         | 450   | 680   | 520     | 720   |
| Disponibilité des outils         | Élevée| Moyenne| Élevée | Moyenne|
| Courbe d'apprentissage (jours)   | 3     | 7     | 5       | 10    |

## Sécurité

| Critère                      | REST        | SOAP        | GraphQL     | gRPC        |
|------------------------------|-------------|-------------|-------------|-------------|
| Support TLS/SSL              | Oui         | Oui         | Oui         | Oui         |
| Gestion de l'authentification| JWT, OAuth2 | WS-Security | JWT         | mTLS, OAuth2|
| Résistance aux attaques      | Bonne       | Très bonne  | Bonne       | Excellente  |

## Résumé Global

| Critère                          | REST   | SOAP   | GraphQL | gRPC   |
|----------------------------------|--------|--------|---------|--------|
| Latence Moyenne (ms)             | 45     | 68     | 50      | 28     |
| Débit Moyen (req/s)              | 508    | 283    | 423     | 938    |
| Utilisation CPU Moyenne (%)      | 55     | 68     | 62      | 44     |
| Utilisation Mémoire Moyenne (MB) | 898    | 1200   | 1015    | 633    |
| Sécurité                         | Bonne  | Très bonne | Bonne  | Excellente|
| Simplicité d'Implémentation      | Facile | Moyenne | Facile | Difficile|

## Auteur

Fadoua Ougas
