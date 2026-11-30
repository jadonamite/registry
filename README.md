# registry

The product list for [namite.xyz](https://namite.xyz). The site reads `products.json` from this repo's `main` branch and refreshes it every hour, so editing the file here is how a product is added, changed or hidden.

## Product fields

| Field | Type | Notes |
| --- | --- | --- |
| `slug` | string | URL path on the site, `namite.xyz/<slug>` |
| `name` | string | |
| `tagline` | string | One line |
| `description` | string | A short paragraph |
| `status` | `live` \| `beta` \| `concept` | |
| `category` | `app` \| `agent` \| `infra` \| `sdk` \| `game` | |
| `chains` | string[] | |
| `links` | `{ site?, repo?, docs?, x? }` | Full URLs |
| `owner` | `jadonamite` \| `KayProject` | GitHub account the product lives under |
| `featured` | boolean | Featured products appear in the gallery at the top of the site |
| `order` | number | Lower comes first |
| `year` | number | |
| `accent` | hex colour | The product's colour on the site |
| `media` | `{ cover?, video? }` | Full URLs |

`products.schema.json` is the JSON Schema for the file.
