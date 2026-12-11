# Sécurité — Inventory-IT

État des protections dans le **backend**, limites assumées et
recommandations. À maintenir à jour avec le code.

## En place

### Authentification

| Mesure | Détail |
| --- | --- |
| Mots de passe | `bcryptjs` (`bcrypt.compare`), jamais stockés en clair |
| Session | JWT HS256, portée `{ id }`, secret `JWT_SECRET` injecté via `.env` (non versionné) |
| Algorithme | `jwt.verify(..., { algorithms: ["HS256"] })` : pas de confusion d'algorithme |
| Expiration | 30 j (`expiresIn: "30d"`) |
| Erreurs | 401 générique sur token invalide |

### Enveloppe

- `x-powered-by` désactivé.
- Corps JSON plafonné à 2 Mio (`express.json({ limit: "2mb" })`).
- Requêtes SQL préparées (paramètres, pool `mysql2`).

## Limites assumées / à traiter

| Sujet | État | Action recommandée |
| --- | --- | --- |
| CORS | `app.use(cors())` sans restriction (toutes origines acceptées) | restreindre à l'origine du front |
| Révocation | un JWT reste valide 30 j ; la rotation du secret déconnecte tout le monde | raccourcir la durée, ou introduire un refresh token + liste de révocation |
| Rate limiting | aucun limiteur sur `/auth/login` | ajouter un limiteur par IP + e-mail |
| Stockage du token côté client | non audité ici | préférer un cookie `httpOnly` pour un front navigateur |

## Vérification recommandée

- `JWT_SECRET` : **64+ caractères aléatoires**
  (`node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"`),
  jamais un placeholder (`ChangeMe-…`) ni le même secret qu'un autre service.
