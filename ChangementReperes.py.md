```
usage: ChangementReperes.py [-h] [--force] [--verbose] [--x X] [--y Y] [--z Z]
                            [--sep SEP] [--digits DIGITS]
                            inname_csv outname_csv config_xml source target

Changement de repère d'un semis de points

Un fichier d'entrée (au format CSV) contenant l'ensemble des points à traiter est lu. Ce fichier contient au moins 2 colonnes correspond aux coordonnées selon les axes X et Y, les autres colonnes étant simplement copiées sans modification. À partir de ce fichier décrivant les transformations nécessaires pour un ou plusieurs changements de repères, tous changements de repère indirects, dérivés et inverses sont déduits et pourront être demandés par l'utilisateur.

positional arguments:
  inname_csv       Fichier d'entrée csv
  outname_csv      Fichier de sortie csv
  config_xml       Fichier de configuration xml des repères
  source           Repère en entrée
  target           Repère en sortie

optional arguments:
  -h, --help       show this help message and exit
  --force, -f      Force l'écriture du fichier de sortie (default: False)
  --verbose, -v    Augmenter la verbosité (default: False)
  --x X            Nom de la colonne x (default: x)
  --y Y            Nom de la colonne y (default: y)
  --z Z            Nom de la colonne z (default: None)
  --sep SEP        Sépérateur de colonnes (default: ;)
  --digits DIGITS  Nombre de chiffres significatifs des flottants à écrire
                   (default: 4)
```