# TD : Afficher le catalogue de films

## Objectifs

À la fin de ce TD, vous saurez :

- écrire des requêtes Lucid (tri, filtre, limite, pagination)
- exécuter plusieurs requêtes en parallèle avec `Promise.all`
- contrôler les données envoyées au navigateur avec un **transformer** et ses **variantes**
- typer les props d'une page Inertia à partir des types générés par le serveur
- découper une interface React en composants réutilisables
- naviguer avec des routes nommées (`<Link route="…">`) et des paramètres de requête.

## Point de départ

Vous avez terminé le TD (Importer les films populaires depuis TMDB) : la table `movies` contient une centaine de films importés depuis TMDB.

```bash
npm run dev
```

À ce stade :

- `/` affiche encore la page d'accueil par défaut d'AdonisJS ;
- `/movies` et `/movies/:id` affichent des pages vides.

## Vue d'ensemble

```
Requête HTTP
   │
   ▼
start/routes.ts ──► Contrôleur ──► Modèle Movie (Lucid)
                        │
                        ▼
                 MovieTransformer      ← choisit les champs envoyés
                        │
                        ▼  props JSON
                 Page Inertia (React)  ← typée via @generated/data
                        │
                        ▼
              MovieRail ─► MovieCard   ← composants réutilisables
```

| URL           | Contrôleur                  | Page React             |
| ------------- | --------------------------- | ---------------------- |
| `/`           | `HomeController.index`      | `pages/home.tsx`       |
| `/movies`     | `MoviesController.index`    | `pages/movies/index.tsx` |
| `/movies/:id` | `MoviesController.show`     | `pages/movies/show.tsx`  |

---

## Étape 1 : Le transformer `MovieTransformer`

### Pourquoi un transformer ?

Si l'on passe directement une instance de `Movie` à Inertia, **toutes** ses colonnes partent dans le HTML de la page, y compris celles dont le front n'a pas besoin. Un transformer définit **explicitement** le contrat entre le serveur et le client :

- on choisit les champs exposés ;
- on peut exposer des getters calculés (`posterUrl`, `releaseYear`) ;
- on formate les valeurs (une `DateTime` Luxon devient une chaîne ISO).

AdonisJS génère en plus les **types TypeScript** correspondants pour le front : le contrat est vérifié à la compilation.

### Création

```bash
node ace make:transformer movie
```

Contenu de `app/transformers/movie_transformer.ts` :

```ts
import type Movie from '#models/movie'
import { BaseTransformer } from '@adonisjs/core/transformers'

export default class MovieTransformer extends BaseTransformer<Movie> {
  /**
   * Lightweight payload used by the listing page
   */
  toSummary() {
    return {
      id: this.resource.id,
      title: this.resource.title,
      posterUrl: this.resource.posterUrl,
      releaseYear: this.resource.releaseYear,
      voteAverage: this.resource.voteAverage,
    }
  }

  toObject() {
    return {
      ...this.toSummary(),
      tmdbId: this.resource.tmdbId,
      originalTitle: this.resource.originalTitle,
      overview: this.resource.overview,
      backdropUrl: this.resource.backdropUrl,
      releaseDate: this.resource.releaseDate?.toISODate() ?? null,
      voteCount: this.resource.voteCount,
      originalLanguage: this.resource.originalLanguage,
    }
  }
}
```

- **`toObject()`** est la sortie par défaut : la fiche complète d'un film.
- **`toSummary()`** est une **variante** allégée : seulement ce qu'il faut pour afficher une vignette dans une liste. Sur une page de 25 films, on évite d'envoyer 25 synopsis inutiles.
- `toObject()` réutilise `toSummary()` avec le spread `...` : pas de duplication.

✅ **Vérification** : avec `npm run dev` lancé, ouvrez `.adonisjs/client/data.d.ts`. Le type `Data.Movie` et sa variante `Data.Movie.Variants['toSummary']` ont été générés automatiquement.

## Étape 2 : La fiche d'un film (`show`)

### Contrôleur

Dans `app/controllers/movies_controller.ts`, ajoutez les imports et modifiez `show` :

```ts
import Movie from '#models/movie'
import MovieTransformer from '#transformers/movie_transformer'
import type { HttpContext } from '@adonisjs/core/http'

export default class MoviesController {
  // index() : voir étape 3

  async show({ params, inertia }: HttpContext) {
    const movie = await Movie.findOrFail(params.id)

    return inertia.render('movies/show', {
      movie: MovieTransformer.transform(movie),
    })
  }
}
```

`findOrFail` lève une exception si l'identifiant n'existe pas. AdonisJS la convertit automatiquement en **réponse 404**, sans `if` de notre part.

### Page

`inertia/pages/movies/show.tsx` :

```tsx
import { type Data } from '@generated/data'
import { type InertiaProps } from '~/types'
import { Link } from '@adonisjs/inertia/react'

type PageProps = InertiaProps<{ movie: Data.Movie }>

export default function MovieShow({ movie }: PageProps) {
  return (
    <article className="movie-detail">
      {movie.backdropUrl && (
        <div className="backdrop">
          <img src={movie.backdropUrl} alt="" />
        </div>
      )}

      <div className="movie-detail-body">
        {movie.posterUrl && <img className="poster" src={movie.posterUrl} alt={movie.title} />}

        <div>
          <Link route="movies.index" className="back-link">
            ‹ Retour aux films
          </Link>

          <h1>{movie.title}</h1>
          {movie.originalTitle && movie.originalTitle !== movie.title && (
            <p className="original-title">Titre original : {movie.originalTitle}</p>
          )}

          <ul className="meta">
            <li>{movie.releaseDate ?? 'Date inconnue'}</li>
            <li>
              {movie.voteAverage.toFixed(1)}/10 ({movie.voteCount} votes)
            </li>
            {movie.originalLanguage && <li>{movie.originalLanguage.toUpperCase()}</li>}
          </ul>

          <p className="overview">{movie.overview || 'Aucun synopsis disponible.'}</p>
        </div>
      </div>
    </article>
  )
}
```

À remarquer :

- `Data.Movie` vient du serveur : renommez un champ dans le transformer et TypeScript signale l'erreur dans la page.
- `<Link route="movies.index">` utilise le **nom** de la route, pas son URL. Si l'URL change dans `start/routes.ts`, les liens suivent.
- L'image de fond a un `alt=""` : elle est **décorative**, un lecteur d'écran doit l'ignorer. L'affiche, elle, porte le titre du film.
- Le titre original n'est affiché que s'il diffère du titre français.

✅ **Vérification** : ouvrez `/movies/1`, puis `/movies/99999` (page 404).

## Étape 3 : La liste paginée avec recherche (`index`)

### Contrôleur

```ts
  async index({ request, inertia }: HttpContext) {
    const page = request.input('page', 1)
    const search = request.input('search', '')

    const query = Movie.query().orderBy('popularity', 'desc')

    if (search) {
      query.whereLike('title', `%${search}%`)
    }

    const movies = await query.paginate(page, 25)

    return inertia.render('movies/index', {
      movies: MovieTransformer.paginate(movies.all(), movies.getMeta()).useVariant('toSummary'),
      search,
    })
  }
```

- `request.input('page', 1)` lit le paramètre `?page=` de l'URL, avec `1` comme valeur par défaut.
- La requête est **construite par étapes** : on n'ajoute le filtre `whereLike` que si une recherche est saisie. Rien n'est exécuté avant `await`.
- `%${search}%` : recherche « contient ». Lucid échappe la valeur, il n'y a pas de risque d'injection SQL.
- `paginate(page, 25)` renvoie les 25 films de la page et des métadonnées (total, page courante, dernière page…).
- `MovieTransformer.paginate(…)` produit `{ data, metadata }`, et `.useVariant('toSummary')` applique la variante allégée à chaque film.
- On renvoie `search` à la page pour pré-remplir le champ de recherche.

### Page

`inertia/pages/movies/index.tsx` :

```tsx
import MovieCard from '~/components/movie_card'
import { type Data } from '@generated/data'
import { type InertiaProps } from '~/types'
import { Link } from '@adonisjs/inertia/react'

type PaginationMeta = {
  total: number
  perPage: number
  currentPage: number
  lastPage: number
}

type PageProps = InertiaProps<{
  movies: {
    data: Data.Movie.Variants['toSummary'][]
    metadata: PaginationMeta
  }
  search: string
}>

export default function MoviesIndex({ movies, search }: PageProps) {
  const { currentPage, lastPage, total } = movies.metadata

  return (
    <>
      <div className="page-header">
        <div>
          <h1>Films</h1>
          <p>{total} films au catalogue</p>
        </div>

        <form method="get" action="/movies" className="search-form">
          <input
            type="search"
            name="search"
            placeholder="Rechercher un film"
            defaultValue={search}
          />
          <button type="submit">Rechercher</button>
        </form>
      </div>

      {movies.data.length === 0 ? (
        <p className="empty">Aucun film ne correspond à cette recherche.</p>
      ) : (
        <ul className="movie-grid">
          {movies.data.map((movie) => (
            <li key={movie.id}>
              <MovieCard movie={movie} />
            </li>
          ))}
        </ul>
      )}

      {lastPage > 1 && (
        <nav className="pagination">
          {currentPage > 1 && (
            <Link route="movies.index" qs={{ page: currentPage - 1, search }}>
              ‹ Précédent
            </Link>
          )}
          <span>
            Page {currentPage} sur {lastPage}
          </span>
          {currentPage < lastPage && (
            <Link route="movies.index" qs={{ page: currentPage + 1, search }}>
              Suivant ›
            </Link>
          )}
        </nav>
      )}
    </>
  )
}
```

- Le formulaire de recherche est un **simple formulaire HTML en `GET`** : la recherche se retrouve dans l'URL (`/movies?search=dune`). On peut donc la partager, la mettre en favori ou revenir en arrière avec le navigateur.
- `defaultValue` (et non `value`) : le champ reste non contrôlé par React, aucun `useState` n'est nécessaire.
- Les liens de pagination **conservent la recherche** grâce à `qs={{ page, search }}`.
- On gère l'**état vide** (aucun résultat) au lieu d'afficher une grille vide.

> La page importe `MovieCard`, que l'on crée à l'étape suivante. Elle ne compilera qu'après.

## Étape 4 : Les composants réutilisables

Une vignette de film apparaît dans la liste **et** sur l'accueil : on l'extrait dans un composant. Créez le dossier `inertia/components/`.

### `MovieCard`

`inertia/components/movie_card.tsx` :

```tsx
import { type Data } from '@generated/data'
import { Link } from '@adonisjs/inertia/react'

export default function MovieCard({ movie }: { movie: Data.Movie.Variants['toSummary'] }) {
  return (
    <Link route="movies.show" routeParams={{ id: movie.id }}>
      {movie.posterUrl ? (
        <img src={movie.posterUrl} alt={movie.title} loading="lazy" />
      ) : (
        <div className="poster-placeholder">Pas d&apos;affiche</div>
      )}
      <h3>{movie.title}</h3>
      <p>
        {movie.releaseYear ?? '—'} · {movie.voteAverage.toFixed(1)}/10
      </p>
    </Link>
  )
}
```

- Le composant attend la variante **`toSummary`** : impossible de lui passer par erreur un objet qui ne contient pas `posterUrl`.
- `routeParams={{ id: movie.id }}` remplit le `:id` de la route `movies.show`.
- `loading="lazy"` : le navigateur ne charge l'affiche que lorsqu'elle approche de l'écran.
- Un film sans affiche reçoit un **placeholder** plutôt qu'une image cassée.

### `MovieRail`

Un « rail » est une rangée titrée de films, comme sur les plateformes de streaming. `inertia/components/movie_rail.tsx` :

```tsx
import MovieCard from '~/components/movie_card'
import { type Data } from '@generated/data'
import { Link } from '@adonisjs/inertia/react'

type MovieRailProps = {
  title: string
  movies: Data.Movie.Variants['toSummary'][]
}

export default function MovieRail({ title, movies }: MovieRailProps) {
  if (movies.length === 0) {
    return null
  }

  return (
    <section className="rail">
      <div className="rail-header">
        <h2>{title}</h2>
        <Link route="movies.index">Tout voir ›</Link>
      </div>

      <ul className="movie-grid">
        {movies.map((movie) => (
          <li key={movie.id}>
            <MovieCard movie={movie} />
          </li>
        ))}
      </ul>
    </section>
  )
}
```

Un rail vide renvoie `null` : la section entière disparaît, titre compris.

✅ **Vérification** : `/movies` affiche la grille. Testez la recherche, la pagination, et une recherche sans résultat.

## Étape 5 : La page d'accueil

### Contrôleur

```bash
node ace make:controller home
```

`app/controllers/home_controller.ts` :

```ts
import Movie from '#models/movie'
import MovieTransformer from '#transformers/movie_transformer'
import { DateTime } from 'luxon'
import type { HttpContext } from '@adonisjs/core/http'

/**
 * Minimum amount of TMDB votes required for a movie to show up in the
 * "top rated" rail, so a single enthusiastic voter cannot push a movie
 * to the top of the list.
 */
const MIN_VOTES_FOR_TOP_RATED = 500

export default class HomeController {
  async index({ inertia }: HttpContext) {
    const [featured, popular, newest, topRated] = await Promise.all([
      Movie.query().whereNotNull('backdropPath').orderBy('popularity', 'desc').first(),

      Movie.query().orderBy('popularity', 'desc').offset(1).limit(6),

      Movie.query()
        .whereNotNull('releaseDate')
        .where('releaseDate', '<=', DateTime.now().toSQLDate()!)
        .orderBy('releaseDate', 'desc')
        .limit(6),

      Movie.query()
        .where('voteCount', '>=', MIN_VOTES_FOR_TOP_RATED)
        .orderBy('voteAverage', 'desc')
        .limit(6),
    ])

    return inertia.render('home', {
      featured: MovieTransformer.transform(featured),
      popular: MovieTransformer.transform(popular).useVariant('toSummary'),
      newest: MovieTransformer.transform(newest).useVariant('toSummary'),
      topRated: MovieTransformer.transform(topRated).useVariant('toSummary'),
    })
  }
}
```

Décortiquons les quatre requêtes :

| Variable   | Règle                                                                 |
| ---------- | --------------------------------------------------------------------- |
| `featured` | Le film le plus populaire **qui possède une image de fond** (bannière). |
| `popular`  | Les 6 suivants par popularité. `offset(1)` saute le n°1, déjà affiché en bannière. |
| `newest`   | Les 6 sorties les plus récentes, **en excluant les dates futures** (TMDB liste aussi des films à venir). |
| `topRated` | Les 6 mieux notés, avec au moins 500 votes. Sans ce seuil, un film noté 10/10 par 2 personnes serait premier. |

**`Promise.all`** lance les quatre requêtes **en même temps** et attend qu'elles soient toutes terminées. Avec quatre `await` successifs, le temps de réponse serait la **somme** des quatre durées, contre la plus longue des quatre ici. C'est possible parce que les requêtes ne dépendent pas les unes des autres.

La valeur `500` est une **constante nommée et commentée** plutôt qu'un nombre magique au milieu de la requête.

### Route

Dans `start/routes.ts`, la page d'accueil était rendue directement, sans contrôleur. Remplacez :

```ts
router.on('/').renderInertia('home', {}).as('home')
```

par :

```ts
router.get('/', [controllers.Home, 'index']).as('home')
```

L'objet `controllers` est **généré** dans `.adonisjs/server/controllers.ts` : `controllers.Home` y apparaît automatiquement après la création du contrôleur (serveur de dev lancé).

### Page

`inertia/pages/home.tsx` :

```tsx
import MovieRail from '~/components/movie_rail'
import { type Data } from '@generated/data'
import { type InertiaProps } from '~/types'
import { Link } from '@adonisjs/inertia/react'

type MovieSummary = Data.Movie.Variants['toSummary']

type PageProps = InertiaProps<{
  featured: Data.Movie | null
  popular: MovieSummary[]
  newest: MovieSummary[]
  topRated: MovieSummary[]
}>

export default function Home({ featured, popular, newest, topRated }: PageProps) {
  return (
    <>
      {featured && (
        <section className="featured">
          {featured.backdropUrl && (
            <img className="featured-backdrop" src={featured.backdropUrl} alt="" />
          )}

          <div className="featured-content">
            <span className="eyebrow">À l&apos;affiche</span>
            <h1>{featured.title}</h1>
            <p className="featured-meta">
              {featured.releaseYear ?? '—'} · {featured.voteAverage.toFixed(1)}/10
            </p>
            {featured.overview && <p className="featured-overview">{featured.overview}</p>}
            <Link className="button" route="movies.show" routeParams={{ id: featured.id }}>
              Découvrir le film
            </Link>
          </div>
        </section>
      )}

      <MovieRail title="Populaires en ce moment" movies={popular} />
      <MovieRail title="Dernières sorties" movies={newest} />
      <MovieRail title="Les mieux notés" movies={topRated} />
    </>
  )
}
```

`featured` est typé `Data.Movie | null` : si la base est vide, `.first()` renvoie `null` et la bannière n'est pas affichée. `MovieRail` est réutilisé trois fois avec des données différentes.

✅ **Vérification** : `/` affiche la bannière et trois rails. Videz la table (`node ace migration:fresh`) et vérifiez que la page s'affiche toujours, sans erreur. Relancez ensuite le seeder.

## Étape 6 : Identité visuelle

### Nom de l'application

- `resources/views/inertia_layout.edge` : passez `<html>` en `<html lang="fr">` (accessibilité : les lecteurs d'écran prononcent le texte en français) et remplacez le titre `AdonisJS` par `Ciné-club`.
- `inertia/app.tsx` : remplacez la valeur de repli `'AdonisJS'` par `'Ciné-club'` :

  ```ts
  const appName = import.meta.env.VITE_APP_NAME || 'Ciné-club'
  ```

### Logo

Dans `inertia/layouts/default.tsx`, remplacez le lien contenant le SVG AdonisJS par :

```tsx
<Link route="home" className="logo">
  Ciné-club
</Link>
```

### Feuille de style

Remplacez `inertia/css/app.css` par la feuille de style fournie. Elle définit notamment les classes utilisées dans ce TD : `.featured`, `.rail`, `.movie-grid`, `.movie-detail`, `.search-form`, `.pagination`, `.poster-placeholder`

---

## Pour aller plus loin

- **Synchronisation nocturne** : les données TMDB évoluent (popularité, note). Mettez les films à jour automatiquement chaque nuit, et fournissez une commande `ace` pour relancer la mise à jour d'un seul film à la main.
- **Alerte de sortie** : un utilisateur peut suivre un film qui n'est pas encore sorti et reçoit un email le jour de sa sortie. L'envoi ne doit jamais ralentir la requête HTTP.
