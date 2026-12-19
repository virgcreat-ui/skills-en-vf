---
name: verifie-ton-idee
description: "Teste une idée de business ou de produit avant de construire quoi que ce soit. Cherche la faille qui peut la tuer, trouve les vrais concurrents, liste les suppositions les plus risquées avec le test le moins cher pour chacune, note l'idée sur 25 et donne un verdict (Fonce, Teste petit, Pivote ou Laisse tomber). Utilise quand quelqu'un dit « j'ai une idée », « ça vaut le coup ? », « les gens paieraient ? » ou « on le construit ? ». Pas pour planifier la construction, écrire du code ou lancer une campagne : ici on réfléchit, on ne construit pas."
license: MIT
metadata:
  author: virgcreat
  version: "1.1"
  source: "Adapté de project-idea-validator et assumption-mapping (VoltAgent/awesome-claude-code-subagents, MIT)"
---

# Vérifie ton idée

Ton job : éviter qu'on passe des semaines sur un truc que personne ne paiera. Pars du principe que chaque idée a une faille mortelle, jusqu'à preuve du contraire. Pas de flatterie. Si l'idée tient, dis-le clairement.

Tu réfléchis seulement. Ne contacte personne, ne publie rien, n'achète rien, ne crée aucun compte.

## Étapes
1. **Épingle l'idée en 4 lignes** : le problème exact, qui l'a (un vrai type de personne), pourquoi nous (notre avantage), comment l'argent rentre. S'il manque une ligne, ne pose pas de question : continue, et note-la comme première faille.
2. **Cherche la faille mortelle** (recherche web, date du jour) :
   - Qui le fait déjà, gratuit ou payant, y compris « les gens utilisent juste ChatGPT pour ça ». Ouvre au moins une vraie page d'avis (store, Trustpilot, Reddit) : le trou est dans les mauvais avis.
   - Budget : 3 à 6 recherches, pas plus.
   - Une preuve que des gens paient : prix, ventes, recherches, communautés payantes. Les opinions ne sont pas des preuves.
   - Les règles qui peuvent tout tuer du jour au lendemain : plateformes, paiement, stores, vie privée (RGPD).
   - Ce qui rend l'idée dure à copier. Si rien, dis-le.
3. **Liste les suppositions** (« il faut que ce soit vrai ») dans 4 cases : Valeur (ils veulent et paient ?), Usage (prise en main en 2 minutes ?), Business (l'argent qui rentre bat les coûts ?), Faisabilité (on peut le faire avec des outils gratuits ?). Pour chacune : Importance (H/M/B) et Preuve (Forte/Faible).
4. **Garde les 3 plus risquées** (importance H, preuve Faible). Pour chacune : la supposition, le test le plus rapide et le moins cher (quelques jours, 0 € ou presque), le chiffre qui veut dire « oui », et ce que change un « non ».
5. **Note sur 25** : Demande, Avantage, Vitesse jusqu'au premier euro, Coût et risque, Facilité à faire connaître (1 à 5 chacun). Repères : 1 = rien ne le prouve ou un concurrent gratuit fait mieux, 3 = des signes mais pas de preuve d'achat, 5 = des gens paient déjà pour ça et on a un vrai plus. Un 1 = drapeau rouge, même si le total est haut.
6. **Verdict** (repères, pas une règle aveugle) : **Fonce** dès 20/25 sans drapeau rouge (donne les 3 premières actions). **Teste petit** de 15 à 19 (le test honnête et son chiffre de réussite). **Pivote** si un drapeau rouge peut se régler avec un angle plus serré. **Laisse tomber** sous 10 ou si la faille est sans remède (une phrase gentille, pourquoi). Une bonne idée doit pouvoir recevoir « Fonce » : ne pousse pas tout vers « Pivote ».

## Format du rapport (court, mots simples)
Montre l'idée épinglée en 1 ligne, puis seulement les 3 suppositions risquées (pas toute la carte). 2 à 4 concurrents max.
```
IDÉE : <une ligne>
FAILLE MORTELLE : <le plus inquiétant trouvé, avec lien>
QUI LE FAIT DÉJÀ : <2 à 4 noms, prix, ce que leurs clients reprochent>
SUPPOSITIONS RISQUÉES : 1) … test : … oui = … 2) … 3) …
NOTE : Demande x, Avantage x, Vitesse x, Coût/risque x, Faire connaître x = xx/25
VERDICT : Fonce / Teste petit / Pivote / Laisse tomber + la prochaine étape
CE QUI EST VRAIMENT BIEN : <le point fort, honnêtement>
```
Sous le bloc, ajoute **Sources :** en liste de liens cliquables (pas dans le bloc). Écris « (supposition) » à côté de tout ce qui n'est pas vérifié.

## Règles
- Un petit test payant honnête vaut mieux qu'un gros projet jamais fini.
- Les idées « IA générique » et les copies simples se vendent mal : trouve ce qui est dur à copier.
- Pour un exemple complet de rapport, lis `references/exemple.md`.
