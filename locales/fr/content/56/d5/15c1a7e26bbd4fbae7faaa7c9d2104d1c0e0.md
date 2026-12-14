# Instructions

Dans cet exercice, tu vas implémenter des fonctions utilitaires de formatage de journaux de diagnostic et d'analyse de codes de gravité pour la chaîne de journalisation d'un service.

## 1. Formate une entrée de journal alignée

Implémente `format_entry(code, level, message)`, qui met en forme une ligne de journal sous la forme `[<code>] <LEVEL> <message>` :

- `code` est un entier, formaté sur au moins 3 chiffres avec des zéros de tête (`%03d`).
- `level` est une _string_, convertie en majuscules et alignée à gauche dans un champ de 8 caractères.
- `message` est ajouté après un seul espace.

```moonscript
format_entry 7, "warn", "disk almost full"
-- "[007] WARN     disk almost full"
```

## 2. Formate un code d'état hexadécimal

Implémente `format_hex_code(code)`, qui formate un entier `code` en une _string_ hexadécimale en majuscules préfixée par `"0x"`, avec au moins 2 chiffres hexadécimaux :

```moonscript
format_hex_code 10
-- "0x0A"
```

## 3. Formate une mesure de latence

Implémente `format_latency(seconds)`, qui formate une valeur numérique `seconds` avec 2 décimales, suivie de `"s"` :

```moonscript
format_latency 0.4567
-- "0.46s"
```

## 4. Analyse un code de gravité dans une base donnée

Implémente `parse_severity(text, base)`, qui analyse la _string_ d'entier `text` dans la base `base` (de `2` à `36`) et renvoie le nombre obtenu (ou `nil` si la valeur est invalide) :

```moonscript
parse_severity "1F", 16
-- 31
```

## 5. Mets un message de journal entre guillemets pour une sortie sûre

Implémente `quote_message(message)`, qui renvoie `message` correctement mis entre guillemets et échappé, sous la forme d'un littéral de chaîne Lua :

```moonscript
quote_message 'bad "input"'
-- '"bad \\"input\\""'
```
