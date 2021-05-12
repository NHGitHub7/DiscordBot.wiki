# Docker

// TODO: Dockercompose file erstellen, damit die db ueber eine file und nicht ueber einen command erstellt wird
## First run
Wenn ihr Docker installiert habt:
- erstellt einen ordner, in dem die Datenbank persistiert werden soll
- dann in powershell (oder cmd. Habs nicht getestet aber sollte auch funzen)
```powershell
docker run `
--volume "C:\path\to\your\docker\folder\:/var/lib/mysql" `
--name discord_bot `
--env MYSQL_ROOT_PASSWORD=Admin_01! `
--env MYSQL_DATABASE=discord_bot `
--publish 3308:3306 `
--detach `
mariadb
```

## Nach Neustart

Der Container wird beim Herunterfahren des Rechners gestoppt.
Um den Container wieder zu starten, muss der Container einfach wieder gestartet werden.
Im Terminal:
```powershell
docker start discord_bot
```

# Database Connection

## Simple Verbindung

Im Code wird momentan noch die Verbindung ohne Connection Pool und mit hardgecodetem Verbindungsstring hergestellt.
```csharp
connString.Append("Server=localhost;")
  .Append("Port=3308;")
  .Append("Database=discord_bot;")
  .Append("Uid=root;")
  .Append("password=Admin_01!;");
```

Ziel in der Zukunft soll es sein 
1. Unsere `config.json` mit einem Datenbank Eintrag zu fuellen der zur Laufzeit einmal am Anfang gelesen wird und dann die Verbindung fuer jede SQL anfrage aufzubauen
> [#24](https://github.com/NHGitHub7/DiscordBot/issues/24)
2. Einen Connection-Pool aufzubauen, um unnoetigen Overhead zu vermeiden.
> [#23](https://github.com/NHGitHub7/DiscordBot/issues/23)

## SQL ausfuehren

// TODO

# Tipps & Tricks

Ich empfehle, dass jeder sich ein bisschen mit den Commands vertraut macht. Klar __kann__ eine GUI viele Dinge einfacher machen. Aber wenn mann die Commands versteht, wird der Workflow 1. schneller und 2. versteht man das unterliegende Programm viel besser.

Das [Windows Terminal](https://aka.ms/terminal) ist meiner Meinung nach ein super gutes tool, um mit powershell & cmd zu arbeiten (wird von Microsoft entwickelt. __All hail the proprietary Messia__)