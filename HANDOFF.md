# HANDOFF — anomalie-radar

Reprise de session. Rédigé le 2026-12-02 (dernier commit du dépôt : 2026-11-11). **Dépôt public : aucun secret, aucune donnée personnelle ici.**

## Ce que c'est
Classifieur d'anomalies par rapport à un paradigme décrit dans une fiche YAML (`paradigmes/`). Premier paradigme : normes chirurgicales (`paradigmes/chirurgie.yaml`, thèses T1 à T7). Cahier des charges : `SPEC.md`.

## État
- Squelette (fiche chirurgie, SPEC, CI) puis pipeline v0 fusionné (PR #1, 11/11) : collecte PubMed et OpenAlex, classification par LLM, évaluation hors ligne.
- Commandes : `python -m anomalie_radar collect | classify | eval` (voir `README.md`). `eval` rend 0 si toutes les anomalies connues sont retrouvées, sans faux positif ni sortie invalide.
- La clé LLM est lue dans la variable d'environnement `DEEPSEEK_API_KEY` ; elle n'est écrite nulle part.
- **Non vérifié** : je n'ai pas relancé les tests ni une vraie collecte pour ce handoff. Aucun résultat sur de vraies données n'est consigné dans le dépôt.

## Règles du cahier des charges
- Pas de réseau dans les tests (client HTTP injectable, LLM simulé), ruff, bandit et pytest verts.
- Sortie par item : item, thèse (T1..T7 ou AUCUNE), type, score 0-5, preuve citée, sauvetage détecté ; sinon exactement `RIEN`. Une sortie invalide (thèse inconnue, type hors fiche, score non entier, preuve absente du texte) est marquée invalide.
- Ne jamais intégrer une anomalie au consensus pour la neutraliser.
- Les références de la fiche sont citées de mémoire : l'outil les signale « à vérifier », elles ne sont pas une vérité terrain.

## Pour reprendre
1. `python3 -m venv .venv`, installer `requirements-dev.txt`, lancer pytest et ruff.
2. Lancer `eval` pour vérifier l'état de base.
3. Demander à Taoufik la suite : vérifier les références de la fiche, tester sur de vraies données, ou ajouter un second paradigme.
