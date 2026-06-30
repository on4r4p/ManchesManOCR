# ManchesMaNOCR

Petit outil d'analyse de signal de codage

```bash
python3 ManchesMaNOCR.py signal.png
```

## Arguments

```text
image                    image a analyser (obligatoire)
--verbose                affiche plus de details
--max-results N          limite le nombre de resultats (illimite par defaut)
--candidate-attack       active une recherche stricte supplementaire
--prefix-code-attack     active une reconstruction supplementaire
--loose                  relache les filtres et ajoute des variantes, dont 23
--diagnose-ocr           affiche un diagnostic d'extraction
--byte-scan              teste des lectures par octets
-h, --help               affiche l'aide
```
