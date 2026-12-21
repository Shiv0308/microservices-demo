# Online Boutique with Docker Compose

| File | Services |
|---|---|
| `frontend/docker-compose.yml` | frontend (port 8090), loadgenerator |
| `catalog/docker-compose.yml` | productcatalog, recommendation, ad, currency |
| `checkout/docker-compose.yml` | cart and Redis, checkout, payment, shipping, email |
| `all/docker-compose.yml` | all of the above |

Run the three parts as separate projects, in any order. They share the network `boutique`.
The shop needs all three. Use either `all` or the three parts on one machine, not both.
