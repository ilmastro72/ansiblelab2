# Lab 2 — Refactoring in Role

**Corso GitOps / Ansible — Seconda sessione**

## Obiettivo

Convertire il playbook monolitico del Lab 1 in un role `nginx`
riutilizzabile, parametrizzabile e che supera `ansible-lint --profile production`.

## Struttura da costruire

```
roles/
└── nginx/
    ├── tasks/
    │   ├── main.yml        # include install.yml e configure.yml
    │   ├── install.yml
    │   └── configure.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── index.html.j2
    ├── defaults/
    │   └── main.yml        # variabili configurabili
    ├── vars/
    │   └── main.yml        # variabili interne
    └── meta/
        └── main.yml
```

## Setup

```bash
# 1. Configura l'IP della VM
vim inventory/hosts.ini

# 2. Verifica connessione
ansible all -m ping

# 3. Crea vault (opzionale per questo lab)
ansible-vault create inventory/group_vars/all/vault.yml
```

## Branch

| Branch     | Descrizione                              |
|------------|------------------------------------------|
| `main`     | Punto di partenza — playbook monolitico  |
| `solution` | Soluzione completa con role              |

## Validazione

```bash
ansible-lint roles/nginx/ --profile production
ansible-playbook site.yml --check --diff
```
