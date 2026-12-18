# Online Boutique as three charts

The same templates as `helm-chart`, split so that each part can be deployed on its own.

| Chart | Services |
|---|---|
| `frontend` | frontend, loadgenerator |
| `catalog` | productcatalog, recommendation, ad, currency |
| `checkout` | cart (with Redis), checkout, payment, shipping, email |

- Install all three in the **same namespace**: the services call each other by short name.
- Give each release its own name.
- Do not install them next to the single `helm-chart` release in one namespace: the resource names are the same.
- The OpenTelemetry collector and the deny-all policy are in `frontend`. To collect traces, set
  `opentelemetryCollector.create=true` on all three.
