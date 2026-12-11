# Introduction

## Entrées/sorties réseau

La commande `socket` de Tcl crée des canaux client et serveur TCP qui fonctionnent avec `gets`, `puts`, `chan configure` et `chan event` exactement comme les canaux de fichiers.

### Crée un serveur TCP avec `socket -server`

Passe `-server callback` à `socket` pour écouter les connexions TCP entrantes sur un port.
Passer le port `0` demande au système d'exploitation de choisir un port éphémère disponible, et `-myaddr 127.0.0.1` limite les connexions à l'interface de bouclage locale :

```tcl
proc onAccept {sock clientAddr clientPort} {
    chan configure $sock -blocking 0 -buffering line
    chan event $sock readable [list handleClient $sock]
}

set srv [socket -server onAccept -myaddr 127.0.0.1 0]
set port [lindex [chan configure $srv -sockname] 2]
```

`chan configure $srv -sockname` renvoie une liste de trois éléments `{address hostname port}`, donc l'indice `2` donne le numéro de port réel attribué par le système d'exploitation.

### Connecte-toi en tant que client TCP

Utilise `socket ?-async? host port` pour ouvrir une connexion client vers un serveur.
Dans un programme événementiel mono-thread (par exemple quand un client et un serveur tournent dans le même processus `tclsh`), passe `-async` et `-blocking 0` pour qu'aucun des deux côtés ne bloque la boucle d'événements :

```tcl
set cli [socket -async 127.0.0.1 $port]
chan configure $cli -blocking 0 -buffering line
```

### Mise en tampon et requête/réponse pilotées par événements

Par défaut, les _sockets_ utilisent la mise en tampon `full`, ce qui signifie que `puts $sock "PING"` peut rester en mémoire jusqu'à ce que le tampon soit plein ou que la _socket_ se ferme.
Active `-buffering line` sur les _sockets_ de requête/réponse (ou appelle explicitement `flush $sock`) pour que chaque message terminé par un retour à la ligne soit envoyé immédiatement :

```tcl
proc handleClient {sock} {
    if {[gets $sock line] >= 0} {
        puts $sock "ECHO: $line"
    } elseif {[eof $sock]} {
        chan event $sock readable {}
        close $sock
    }
}
```

Entre dans la boucle d'événements avec `vwait` pour que la fonction de rappel d'acceptation du serveur et les gestionnaires `readable` du client puissent s'exécuter, puis ferme les _sockets_ du client et du serveur quand tu as terminé.
