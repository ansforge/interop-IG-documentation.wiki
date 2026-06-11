# Modifier le fichier "ig.ini" à la racine du repo

La ligne ci-dessous doit être présente :
template = https://github.com/ansforge/IG-template/

# Modifier le fichier "sushi-config.yaml" à la racine du repo

* Le paramètre `jurisdiction` doit être présent
* L'ensemble des `parameters`, y compris le paramètre path-expansion-params et le fichier associé (cf https://github.com/ansforge/IG-modele/blob/main/sushi-config.yaml et https://github.com/ansforge/IG-modele/blob/main/expansion-params.json)
* Le fichier translationinfo.md doit être présent dans le dossier pagecontent


# Produire les traductions

Un dossier `translations` est automatiquement généré à la racine de l'IG.
Créez des dossiers pour atteindre le répertoire `input/translations/en` et ajoutez-y les fichiers .po issus du dossier translations présent à la racine.
Vous pouvez également rajouter des fichiers md dans `input/translations/en/pagecontent` pour traduire vos fichiers en markdown

Cf. exemple d'arborescence ici : https://github.com/ansforge/IG-modele/tree/main/input/translations/en


Note : 
- Il n'est pas possible d'avoir un IG uniquement en français pour l'instant, il faut obligatoirement rajouter l'anglais en deuxième langue.
Cf. https://github.com/HL7/ig-template-base2/issues/14
- Une traduction automatique utilisant l'IA, tout en gardant le français comme langue source, de référence, est en projet d'implémentation dans les workflows.
- [déconseillé] En cas de blocage, vous pouvez fixer le template ig.ini à https://github.com/ansforge/IG-template/pull/32 pour utiliser l'ancienne version du template. La transition devra être faite à terme car le publisher va interdire l'usage du template 1. 


Exemples de PR de migration : 
- https://github.com/ansforge/IG-fhir-annuaire/pull/302
- https://github.com/ansforge/IG-fhir-cercle-de-soins/pull/50

Cf message du publisher :
```
This content depends on fhir.base.template which is no longer considered secure to use
See Security notification at https://www.fhir.org/guides/security-notices/2026-03-npm-dependencies.html
 ```


# Problématique connue
