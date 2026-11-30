# TP 3 - Ansible

Le playbook permet de simuler un contrôle du cloud en local.

Copier `config/config.example.yml` vers `config/config.yml` pour les réglages locaux. Ne pas envoyer ce dernier fichier sur GitHub.

Commandes de vérification :

```bash
 git status
 git check-ignore config/config.yml
 ansible-playbook --version
 ansible-playbook ansible/playbooks/check_cloud_node.yml
 git log -p
```

Le message attendu est « Orchestration cloud opérationnelle ». Ce test ne déploie pas de serveur cloud.
