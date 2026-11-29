# TP5 — Réponses

**Nom Prénom :** Abdelkader Hamdi

> Aucun script `scripts/rattrapage.sh` n'a été utilisé : toutes les parties ont été faites à la main
> (les seules commandes « fournies » employées sont celles du sujet, `scripts/install-argocd.sh`
> compris).

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

| Jenkins (séance 6) | `ci.yml` |
|---|---|
| *Provide Node & npm* `node-22` | `uses: actions/setup-node@v7` avec `node-version: 22` |
| Étape *Exécuter un script shell* | les étapes `run:` (`npm ci`, `npm run lint`, `npm run test:unit`) |
| Publication JUnit | plus rien à configurer : GitHub Actions publie nativement le résultat des tests en **annotation** sur le run (on l'a vu sur le run rouge : `tests/unit/cours.test.ts > sortBySession > trie les cours par numéro de séance`) |
| Agent Jenkins | `runs-on: ubuntu-latest` : la machine est **fournie par GitHub**, créée à neuf pour chaque job |

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

`cache: npm` demande à `actions/setup-node` de mettre en cache le répertoire de téléchargement npm,
avec une clé calculée sur `frontend/package-lock.json` (`cache-dependency-path`). Au run suivant, les
paquets ne sont pas retéléchargés : l'étape `npm ci` tombe de plusieurs dizaines de secondes à
quelques secondes.

`npm ci` installe **exactement** les versions écrites dans `package-lock.json` : il supprime
`node_modules`, refuse de démarrer si le lock et le `package.json` ne sont pas d'accord, et ne réécrit
jamais le lock. Le build est donc **reproductible** : la même révision donne le même résultat sur le
runner et sur le poste. `npm install` peut, lui, mettre à jour le lock, résoudre de nouvelles versions
dans les plages `^`, et produire une image différente de celle testée.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Il faut protéger `main` (Settings → Rules / Branches → *branch protection rule* ou *ruleset*) avec :

- **Require a pull request before merging** : plus aucun push direct sur `main` ;
- **Require status checks to pass** en sélectionnant le check du workflow CI (`tests`), et
  **Require branches to be up to date before merging** ;
- éventuellement une revue obligatoire et l'interdiction du *force push*.

Comme `ci.yml` tourne aussi sur `pull_request`, un commit rouge ne peut alors plus être fusionné :
la porte est la PR, plus le push.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Le **Deployment** crée et maintient les pods (via son ReplicaSet). Le **Service** ne crée rien : il
donne une **adresse stable** (une IP virtuelle et un nom DNS, `strapi`, dans l'espace de noms `cours`)
et répartit le trafic entre les pods prêts, choisis par leur étiquette (`selector: app: strapi`).

Le front utilise `http://strapi:1337` parce que les pods sont **éphémères** : leur IP change à chaque
redémarrage, suppression ou redéploiement. Le nom du Service, lui, ne change jamais ; le DNS interne
du cluster le résout vers l'IP virtuelle, qui route vers les pods prêts. C'est le pendant exact du nom
de service dans `compose.yml`.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Sans `depends_on`, les deux pods démarrent en même temps : Strapi s'est lancé avant que PostgreSQL
n'accepte les connexions et a planté immédiatement, avec dans ses logs :

```
error: connect ECONNREFUSED 10.104.249.171:5432
Shutting down Strapi
```

Le pod est alors passé en `Error`, puis en `CrashLoopBackOff` : `RESTARTS` est monté jusqu'à
**4 redémarrages** avant que PostgreSQL ne soit prêt. Cela finit par fonctionner parce que le
**Deployment** ne renonce jamais : à chaque échec, Kubernetes relance le conteneur avec un délai
croissant, jusqu'à ce que sa dépendance réponde — c'est le « redémarre jusqu'à ce que ça marche » qui
remplace `depends_on: condition: service_healthy`.

La `readinessProbe` (`GET /_health` toutes les 5 s) dit à Kubernetes si le pod est **prêt à recevoir
du trafic**. Tant qu'elle échoue, le pod est `0/1` et le Service ne lui envoie **rien** : les
utilisateurs ne voient pas les erreurs de démarrage de Strapi, et lors d'un rolling update les
nouveaux pods ne prennent du trafic qu'une fois réellement opérationnels.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

- Pod du front supprimé : un **nouveau pod a été créé en quelques secondes** (7 s constatées) par le
  ReplicaSet du Deployment, avec un nouveau nom (`front-64f979555c-wls4w`), pour revenir à 2 pods. Le
  site n'a pas d'interruption : le Service route vers le pod restant.
- `postgres-0` supprimé : le **StatefulSet** a recréé un pod **du même nom**, `postgres-0`, en ~1 s,
  et il est revenu `1/1 Running` avec `RESTARTS 0`.

Les cours ont survécu parce que la base ne vit pas dans le pod mais dans le **PersistentVolumeClaim**
`pgdata-postgres-0` (1 Gi), qui n'est pas supprimé avec le pod : le nouveau `postgres-0` remonte le
même volume (`PGDATA=/var/lib/postgresql/data/pgdata`). Vérifié en base après le redémarrage :
`select count(*) from courses;` → **12 lignes** (6 cours en version brouillon + 6 publiées), et le site
affiche toujours les 6 cours.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Non. Le Secret n'est **pas chiffré** : Kubernetes ne fait qu'un **base64** des valeurs du champ
`data` (`stringData` est simplement converti en base64 à la création). `kubectl get secret -o yaml`
puis `base64 -d` rend le mot de passe PostgreSQL en clair. Quiconque a le droit de lire le Secret le
lit ; base64 n'est pas une protection.

Dans un dépôt **public**, le risque est total : le mot de passe de la base, les `APP_KEYS` et les
jetons JWT de Strapi sont lisibles par tout le monde, pour toujours (l'historique Git garde le
secret même après suppression). N'importe qui peut alors forger des jetons d'admin ou se connecter à
la base.

Solutions : ne jamais commiter le secret et le créer hors Git (`kubectl create secret …`, secret d'un
gestionnaire), ou utiliser un chiffrement GitOps — **Sealed Secrets**, **SOPS + age/KMS**, ou
**External Secrets Operator** qui va chercher les valeurs dans **Vault** / un coffre cloud au moment
du déploiement. On peut aussi activer le chiffrement des Secrets au repos dans etcd
(`EncryptionConfiguration`).

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

C'est un **pull** : Argo CD, installé **dans** le cluster, lit le dépôt Git toutes les 30 s, compare
l'état voulu à l'état réel et applique les écarts. Personne ne pousse vers le cluster.

La CI n'a donc aucun identifiant de cluster : elle se contente de publier l'image sur GHCR et de
committer la nouvelle version dans `k8s/`. Et aucun webhook GitHub ne peut joindre le poste : c'est
le cluster qui **sort** (HTTPS vers github.com et ghcr.io) pour tirer l'état voulu, jamais l'inverse.
Seul `kubectl apply -f argocd/application.yaml` a créé l'objet `Application` ; ensuite, tout passe
par Git.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Le scale manuel a bien créé un 3ᵉ pod (visible un instant dans l'arbre Argo CD, en
`ContainerCreating`), mais Argo CD, qui lit `replicas: 2` dans Git, a **ramené le Deployment à 2
pods** à la réconciliation suivante (< 30 s) : le pod en trop est passé `Terminating`. L'application
est revenue `Synced`/`Healthy` sans aucune action de ma part.

`selfHeal` est **précieux** contre la dérive : un `kubectl edit` d'urgence oublié, un Service
supprimé par erreur (variante du TP) ou un scale manuel sont annulés automatiquement, et le cluster
reste conforme à Git. Il est **gênant** quand on veut intervenir volontairement et temporairement :
diagnostiquer en changeant une limite de ressources, monter un réplica pour un test de charge, faire
un hotfix directement dans le cluster… tout est repris en quelques secondes. En GitOps, la réponse
est de passer par Git (une branche de test, un commit), pas par `kubectl`.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

Parce que, sur ce poste, **aucun webhook ne peut atteindre** Argo CD : le serveur n'est accessible
que par un `port-forward` local. Argo CD ne peut donc que **sonder** Git ; les 3 minutes par défaut
seraient une latence très visible pendant le TP, d'où `timeout.reconciliation: 30s` dans la ConfigMap
`argocd-cm`.

En entreprise, Argo CD est exposé (Ingress, URL publique) et l'on configure un **webhook GitHub**
vers `https://argocd.example.com/api/webhook` : GitHub prévient Argo CD au push, qui réconcilie en
quelques secondes. À défaut : Argo CD **Image Updater**, ou un `argocd app sync` appelé par la CI
après le commit de la version.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

`release.yml` ne se déclenche que sur `push.tags: ["v*.*.*"]`. Un simple push sur `main` n'exécute
que `ci.yml` : lint + tests, **sans construire d'image ni toucher `k8s/`**. Le `kustomization.yaml`
pointe donc toujours sur `ghcr.io/wissemwis/devops2-tp5-front:0.2.0`, Argo CD ne voit aucun changement
et le site garde l'ancien titre. Vérifié : l'ancien titre était présent, le nouveau absent, alors que
la CI était verte.

- **Intégration continue** : à chaque push, on compile et on teste — la CI vérifie que le code est
  sain, sans livrer.
- **Livraison continue** : tout commit vert est *livrable*, mais c'est un geste humain qui décide de
  livrer — ici le `git tag v0.3.0` (un clic en entreprise).
- **Déploiement continu** : la livraison part automatiquement après la CI, sans décision humaine. Ce
  TP est en **livraison continue** : le tag est la décision ; le reste (image, commit de version,
  déploiement par Argo CD) est automatique.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. `git tag v0.3.0 && git push origin v0.3.0` → GitHub déclenche le workflow **Release**.
2. Job **`ci`** : appelle `ci.yml` (`uses: ./.github/workflows/ci.yml`) et rejoue lint + tests
   unitaires. S'il est rouge, tout s'arrête là.
3. Job **`image`** (`needs: ci`) : calcule le nom d'image
   (`ghcr.io/abdelkaderhamdi/cours-front:0.3.0`, compte en minuscules, `v` retiré), se connecte à
   `ghcr.io` avec `GITHUB_TOKEN`, construit la cible `runner` du `frontend/Dockerfile` et pousse
   l'image.
4. Job **`livrer`** (`needs: image`) : `kustomize edit set image
   cours-front=ghcr.io/abdelkaderhamdi/cours-front:0.3.0` réécrit `k8s/kustomization.yaml`, puis
   commit `github-actions[bot]` « Livre ghcr.io/abdelkaderhamdi/cours-front:0.3.0 » et `git push`
   sur `main`.
5. Argo CD lit Git (≤ 30 s), voit la nouvelle révision, synchronise : le Deployment `front` pointe
   sur `:0.3.0`, un nouveau ReplicaSet crée 3 pods qui tirent l'image (rolling update : les anciens
   pods restent en service jusqu'à ce que les nouveaux soient *Ready*), puis les anciens sont
   supprimés.

Le commit du bot ne relance aucun workflow parce qu'il est poussé avec le **`GITHUB_TOKEN`** du
workflow : GitHub interdit volontairement qu'un push fait avec ce jeton déclenche un nouveau run
(protection anti-boucle infinie). Une release ne peut donc pas s'auto-déclencher en boucle.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Le job **`ci`/`tests`** a échoué (`AssertionError: expected [ 6, 3, 2, 1 ] to deeply equal [ 1, 2, 3, 6 ]`,
annotation sur `tests/unit/cours.test.ts`), et les jobs **`image`** et **`livrer`** ont été
**skipped** (`needs: ci`).

Le cluster n'a pas bougé car `livrer` — le seul job qui modifie `k8s/kustomization.yaml` — n'a jamais
tourné : Git décrit toujours `:0.3.0`, Argo CD n'a rien à appliquer. Vérifié après coup :
`kubectl -n cours get deploy front -o jsonpath=…` → `ghcr.io/abdelkaderhamdi/cours-front:0.3.0`. Un
test rouge a bloqué la livraison **avant** toute publication d'image.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

Le rollback a été fait par **Git** : `git revert ae50f4a` (le commit du bot « Livre … 0.3.0 »), puis
`git push`. Git garde une **trace** : le retour en arrière est un commit daté, attribuable, révisable
dans une PR, et Argo CD le déploie comme n'importe quel autre changement. Le bouton *Rollback* d'Argo
CD, lui, réapplique une révision précédente **sans changer Git** : avec la synchronisation
automatique, Argo CD refuse (ou annule quelques secondes plus tard) ce qui contredit Git — la source
de vérité resterait l'ancien état.

`git log --oneline k8s/kustomization.yaml` montre l'histoire du déploiement dans le fichier lui-même :

```
1903e5a Revert "Livre ghcr.io/abdelkaderhamdi/cours-front:0.3.0"   (retour à 0.2.0)
ae50f4a Livre ghcr.io/abdelkaderhamdi/cours-front:0.3.0            (commit du bot)
382ff02 Déploie le front sur Kubernetes                            (partie 2)
309d1e5 TP5 — CI/CD, GitOps et Kubernetes : dépôt de départ
```

(Seul le fichier `k8s/kustomization.yaml` est suivi : chaque ligne est la version d'une release.)

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

Parce que le kubelet qui tire l'image **ne présente aucun identifiant** : GHCR répond `401/403` pour
un package privé, et Kubernetes affiche `ImagePullBackOff` (ou `ErrImagePull`) après des tentatives
répétées. `kubectl -n cours describe pod <pod>` donne la raison exacte.

Pour déployer depuis un registre privé, on fournit un identifiant au kubelet :

```bash
kubectl -n cours create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<compte> \
  --docker-password=<PAT avec read:packages>
```

puis on le référence dans le pod (`imagePullSecrets: [{name: ghcr-pull}]`, ou sur le ServiceAccount du
namespace). En GitOps, le manifest ne contient que la **référence** à ce Secret (créé hors Git ou via
Sealed Secrets/External Secrets), jamais le PAT. Autre option, celle du TP : rendre le package
public — c'est ce qui a été vérifié ici, `ghcr.io/abdelkaderhamdi/cours-front:0.3.0` se télécharge
sans authentification.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

| | Séance 6 | TP5 |
|---|---|---|
| **Jenkins → GitHub Actions** | Jenkins : auto-hébergé, tout est possible, plugins, réseau interne, pas de quota. | Actions : runners fournis et à jour, zéro maintenance, intégré au dépôt, `workflow_call` pour réutiliser la CI. |
| **Ansible → Argo CD** | Ansible : puissant pour provisionner, ordonner, agir sur des machines hors Kubernetes. | Argo CD : réconciliation **continue**, détection de dérive, Git comme seule source de vérité, aucun accès au cluster pour la CI. |
| **Compose → Kubernetes** | Compose : simple, lisible, parfait pour un poste de dev ou un seul serveur. | Kubernetes : auto-réparation, rolling update, scaling, volumes et Secrets gérés, mais beaucoup plus de manifests. |
| **Nexus → GHCR** | Nexus : auto-hébergé, multi-formats, contrôle fin, indépendant du fournisseur. | GHCR : intégré à GitHub, gratuit pour les dépôts publics, aucun serveur à administrer, mais lié à GitHub. |

**Kustomize** pour notre application : peu de manifests, pas de paramétrage complexe, et Kustomize
suffit (`patches`, `images`, overlays) tout en restant du YAML lisible dont le diff est directement
le diff Git — et Argo CD le comprend nativement. **Helm** pour installer Argo CD : c'est une
application tierce volumineuse (des dizaines d'objets), maintenue et versionnée par l'équipe Argo CD,
avec un chart officiel et des `values` pour la configurer ; la réécrire en Kustomize obligerait à
recopier et patcher un `install.yaml` de plusieurs centaines de lignes à chaque montée de version.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Après le déploiement, pas dans le build : un test E2E a besoin d'une pile **qui tourne** (front,
Strapi, PostgreSQL). Je les placerais dans un environnement de **préproduction** (un second dossier
`k8s/overlays/staging` ou une seconde `Application` Argo CD), déclenché après la synchronisation :

- un workflow `e2e.yml` déclenché par `workflow_run` (après *Release*) ou par un webhook Argo CD, qui
  lance le conteneur Playwright contre l'URL de staging ; ou
- un **hook `PostSync`** d'Argo CD (un Job Kubernetes) qui joue les tests après chaque synchronisation
  de staging.

La **promotion vers la production** ne se fait qu'ensuite : si les E2E sont verts, on commite la
version dans le dossier de production (ou on fusionne la PR de promotion) et Argo CD déploie. En
GitOps, le test ne « déploie » rien : il **autorise** le commit suivant, Git reste la seule source de
vérité.

## Captures

- `captures/ci-vert.png` — run *CI* vert (partie 1) ;
- `captures/ci-rouge.png` — run *CI* rouge avec l'annotation du test en échec (partie 1) ;
- `captures/site-k8s.png` — site servi par minikube, 6 cours (partie 2) ;
- `captures/argocd-arbre.png` — arbre de l'application `cours` dans Argo CD (partie 3) ;
- `captures/argocd-derive.png` — dérive : 3ᵉ pod du front un instant présent après le scale manuel ;
- `captures/argocd-selfheal.png` — retour à 2 pods, application `Synced`/`Healthy` (partie 3) ;
- `captures/release-verte.png` — graphe des jobs `ci` → `image` → `livrer` pour `v0.3.0` (partie 4) ;
- `captures/site-v0.3.0.png` — site avec le nouveau titre livré (partie 4) ;
- `captures/release-bloquee.png` — run `v0.3.1` rouge sur `ci`, `image` et `livrer` ignorés (partie 4).
