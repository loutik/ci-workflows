# Workflows CI de Loutik

![Bannière Loutik](https://raw.githubusercontent.com/loutik/design-assets/main/banniere_loutik.png)

## Contexte

Ce dépôt centralise les workflows GitHub Actions partagés utilisés par les projets de Loutik. Il permet de maintenir une validation cohérente des dépôts tout en limitant la duplication de configuration CI.

Les workflows disponibles couvrent :

- la validation des fichiers GitHub Actions ;
- le lint des playbooks et rôles Ansible ;
- la détection de secrets dans les fichiers du dépôt.

-----

## Structure du dépôt

```text
.github/
├── workflows/
│   ├── ci.yml             # Validation des workflows avec actionlint
│   ├── lint-ansible.yml   # Workflow réutilisable pour Ansible
│   └── security.yml       # Workflow réutilisable pour TruffleHog
├── pull_request_template.md
└── renovate.json           # Configuration des mises à jour automatiques
LICENSE.md
README.md
```

- **`.github/workflows/ci.yml`** : exécute `actionlint` lors des pull requests vers `main`.
- **`.github/workflows/lint-ansible.yml`** : workflow réutilisable qui lance `ansible-lint`.
- **`.github/workflows/security.yml`** : workflow réutilisable qui analyse le système de fichiers avec TruffleHog.
- **`.github/renovate.json`** : configure Renovate et l'épinglage des digests des actions GitHub.

-----

## Utiliser les workflows réutilisables

Créez un fichier `.github/workflows/ci.yml` dans le dépôt cible, puis appelez les workflows depuis une tâche GitHub Actions.

### Vérifier les fichiers Ansible

```yaml
name: Ansible

on:
  pull_request:

permissions:
  contents: read

jobs:
  lint:
    uses: loutik/ci-workflows/.github/workflows/lint-ansible.yml@v1.0.0
```

### Rechercher des secrets

```yaml
name: Security

on:
  pull_request:

permissions:
  contents: read

jobs:
  secrets:
    uses: loutik/ci-workflows/.github/workflows/security.yml@v1.0.0
```

Les workflows appelants peuvent lancer plusieurs jobs en parallèle :

```yaml
jobs:
  ansible-lint:
    uses: loutik/ci-workflows/.github/workflows/lint-ansible.yml@v1.0.0

  secret-scan:
    uses: loutik/ci-workflows/.github/workflows/security.yml@v1.0.0
```

-----

## Bonnes pratiques et sécurité

1. **Épinglez les références** : utilisez un tag de version ou un SHA validé plutôt que `@main` dans les environnements critiques.
2. **Limitez les permissions** : accordez uniquement les droits nécessaires avec la section `permissions`.
3. **Corrigez les secrets détectés** : révoquez tout secret exposé, puis retirez-le de l'historique si nécessaire.
4. **Maintenez les dépendances** : laissez Renovate proposer les mises à jour et validez-les via les workflows CI.

Pour contrôler les fichiers avant un commit :

```bash
actionlint
```

-----

## Mainteneurs

- **Louis MEDO** | [LinkedIn](https://www.linkedin.com/in/louismedo/) | [Portfolio](https://louis.loutik.fr/) | [GitHub](https://github.com/FireToak) | [louis.medo@loutik.fr](mailto:louis.medo@loutik.fr)

-----

<div align="center">
<br>
<small><i>Dernière mise à jour : 30 décembre 2026</i></small>
</div>
