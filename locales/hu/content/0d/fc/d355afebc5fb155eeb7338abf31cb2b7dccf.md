# Utasítások

Ebben a feladatban reguláris kifejezésekkel dolgozol fel és tisztítasz meg némileg rendetlen naplófájlokat.

Öt részfeladat vár rád, mindegyiket egy-egy eljárásban valósítod meg.

## 1. Ellenőrizd, hogy érvényes-e egy naplósor

Valósítsd meg az `isValidLine` eljárást, amely ellenőrzi, hogy egy naplósor a következő előtagok valamelyikével kezdődik-e:

- `[TRC]`
- `[DBG]`
- `[INF]`
- `[WRN]`
- `[ERR]`
- `[FTL]`

Egy `line` stringet kap, és `1`-et ad vissza, ha a sor érvényes, különben `0`-t.

```tcl
isValidLine {[ERR] A problem occurred.}
# => 1
isValidLine {INFO: Starting up.}
# => 0
```

## 2. Bontsd szét a naplósort egyedi elválasztók mentén

Valósítsd meg a `splitLogLine` eljárást, amely egy naplósort részek listájára bont.
Az elválasztó `<` karakterrel kezdődik, `>` karakterrel végződik, közte pedig nulla vagy több karakter szerepelhet a `*`, `=`, `-` és `~` karakterek közül.

Egy `line` stringet kap, és részstringek listáját adja vissza.

```tcl
splitLogLine {section1<*>section2<~~~>section3}
# => section1 section2 section3
```

## 3. Számold meg az idézőjelbe tett jelszót tartalmazó sorokat

Valósítsd meg a `countQuotedPasswords` eljárást, amely megszámolja, hány naplósor tartalmazza a `password` szót (kis- és nagybetűtől függetlenül) kettős idézőjelek között.
Az idézőjeleken belül a `password` előtt vagy után más szöveg is állhat.

Egy `lines` stringekből álló listát kap, és az egyező sorok számát egész számként adja vissza.

```tcl
countQuotedPasswords {
    {[INF] "passWord" field is required}
    {[ERR] Missing password field}
}
# => 1
```

## 4. Távolítsd el a sorvégi jelölőket

Valósítsd meg a `removeEndOfLineText` eljárást, amely eltávolítja az `end-of-line` minden olyan előfordulását, amelyet közvetlenül egy vagy több számjegy követ.

Egy `line` stringet kap, és a megtisztított stringet adja vissza.

```tcl
removeEndOfLineText {end-of-line42 Warning: low disk end-of-line7}
# =>  Warning: low disk 
```

## 5. Címkézd fel a sorokat felhasználónévvel

Valósítsd meg a `tagWithUserName` eljárást, amely felismeri azokat a sorokat, amelyek említenek egy felhasználót, és eléjük írja a `[USR] <username> ` előtagot.
Egy felhasználóemlítés a `User` szóból, majd egy vagy több whitespace karakterből és egy felhasználónévből áll (amely egy vagy több nem whitespace karakterből áll).

Ha a `line` nem tartalmaz felhasználóemlítést, add vissza a `line`-t változatlanul.

```tcl
tagWithUserName {[WRN] User Alice logged in}
# => [USR] Alice [WRN] User Alice logged in
tagWithUserName {[INF] System started}
# => [INF] System started
```
