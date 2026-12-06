# Agent d'audit : variations de comptes, feuilles de travail et documents à demander

## Le problème
En mission d'audit, il faut repérer les comptes dont le solde varie fortement, décider quelles feuilles de travail mener et dresser la liste des documents à demander au client. Ce travail est long, répétitif et sujet à oublis.

## Ce que fait le workflow
1. **Lit une balance Excel** (colonnes : Compte, Intitulé, Solde N, Solde N-1).
2. **Calcule la variation** de chaque compte et la compare aux seuils de la mission :
   - seuil de signification (SS) ;
   - erreur tolérable (60 % du SS) ;
   - seuil de remontée des ajustements (5 % du SS) ;
   - règle d'explication des variations de ±10 %.
3. **Signale les situations à risque** : solde supérieur à l'erreur tolérable, forte variation, compte nouveau ou soldé, inversion du sens du solde, montant rond. Chaque compte reçoit un risque *Élevé* ou *Moyen*.
4. **Associe chaque compte aux feuilles de travail** du dossier (immobilisations, clients, fournisseurs, paie, trésorerie, etc.) avec leur objectif et les travaux prévus.
5. **Liste les documents à demander** pour chaque compte (grand livre, balance âgée, déclarations, relevés bancaires…).
6. **Option : programme de test rédigé par l'IA**, avec des champs vides pour les résultats et la conclusion.

## Résultat
Un fichier Excel avec une ligne par compte à tester : solde N et N-1, variation, risque, motifs, feuilles de travail, objectif, travaux, documents à demander, et des colonnes de suivi (*Documents reçus, Fait par, Statut, Conclusion*).

## Fichiers
- `Workflow_Audit_variations_et_documents.json` : version testée.
- `Workflow_Audit_avec_ZIP_documents_UNIQUE_non_teste.json` : ajoute un second Excel qui regroupe les documents sans doublon (une même pièce demandée une seule fois pour tous les comptes concernés). Non testé dans n8n.

## Limites
- Le lien compte → feuille de travail et les listes de documents suivent un dossier précis (plan comptable marocain). Pour une autre mission, il faut les adapter.
- L'outil trie et propose. Le choix des échantillons, l'examen des pièces et les conclusions restent à l'auditeur.
- Les seuils sont modifiables dans le formulaire ; ils prennent des valeurs par défaut si les champs sont vides.

## Utilisation
1. Importer le workflow dans n8n.
2. Ouvrir le formulaire (Test URL), déposer la balance, laisser les seuils vides ou les renseigner.
3. Choisir « Non » en documentation pour un test gratuit, ou lancer la rédaction par l'IA sur des comptes précis.
