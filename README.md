Exercice 6 – Tester les Champs `static`

Description
Ce projet illustre la différence entre :
- Un champ static (partagé par toutes les instances d’une classe).
- Un champ non‑statique  (propre à chaque objet).

La classe `Personne` contient :
- `nbInstances` : compteur global (static).
- `nbLocal` : compteur local (non‑static).

Chaque fois qu’un objet `Personne` est créé, les deux compteurs sont incrémentés.

Structure du projet
src/
├── Personne.java
└── Main.java
