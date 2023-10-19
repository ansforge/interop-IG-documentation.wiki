# Guide d'implémentation CDA

Le guide d'implémentation CDA modélise le ClinicalDocument CDA + types complexes + types primitifs en utilisant les modèles logiques FHIR
https://build.fhir.org/ig/HL7/CDA-core-2.0//index.html

- [ ] Est-ce que le modèle logique permet une validation de la conformité des CDA ?
- [ ] Est-ce qu'il est possible d'automatiser la création des modèles logiques à partir des templates ?


# CCDA on FHIR

CCDA on FHIR transforme le CDA en FHIR avec la ressource Composition. 
Cet IG contient des mappings CCDA-FHIR, et les outils associés. Cependant, ces mappings ne concernent pas avec CDA.
(CDA ne semble plus être utilisé aux US ?)

http://build.fhir.org/ig/HL7/ccda-on-fhir/


# Exemples de projets

https://github.com/HL7/cda-eyecare
https://github.com/HL7/CDA-phcr-rr-1.1.0
https://github.com/HL7/CDA-ems-patient-care-report