# Online Boutique as one chart per service

The same templates as `helm-chart`, one chart for each service.

| Chart (`helm-charts/...`) | Suggested release name |
|---|---|
| `adservice` | `boutique-adservice` |
| `cartservice` | `boutique-cartservice` |
| `checkoutservice` | `boutique-checkoutservice` |
| `currencyservice` | `boutique-currencyservice` |
| `emailservice` | `boutique-emailservice` |
| `frontend` | `boutique-frontend` |
| `loadgenerator` | `boutique-loadgenerator` |
| `paymentservice` | `boutique-paymentservice` |
| `productcatalogservice` | `boutique-productcatalogservice` |
| `recommendationservice` | `boutique-recommendationservice` |
| `shippingservice` | `boutique-shippingservice` |

- Install them in the **same namespace**: the services call each other by short name.
- `cartservice` includes its Redis database.
- The shop works only when the services it calls are installed too; `loadgenerator` waits for `frontend`.
- The deny-all policy and the OpenTelemetry collector are in `frontend`.
- Do not install them next to the single `helm-chart` release in one namespace: the resource names are the same.
