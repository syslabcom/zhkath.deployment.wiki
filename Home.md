# Quickstart Batou


## SSH Verbindung

In .ssh/config:

```
Host ikath*.zhkath.ch
User adm_syslab
IdentityFile ~/.ssh/id_rsa
```

## Lokales Environment

- Repository klonen
- Im Unterverzeichnis "environments" eine neue dev Config anlegen (z.B. cp dev-pilz.cfg dev-username.cfg) und ggf anpassen.
- Im Unterverzeichnis "secrets" neue Datei anlegen (z.B. cp dev-pilz.cfg.gpg dev-username.cfg.gpg)
- Secretsdatei ggf editieren mit "./batou secrets edit dev-username"
- Batou lokal ausrollen: "./batou deploy dev-username


## Staging Environment

- VPN öffnen
- Ausrollen mit "./batou deploy staging"

 