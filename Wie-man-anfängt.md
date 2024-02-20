# Variablen

Öffnet die `config.json` Datei im Ordner `secret_data`, ihr solltet dann diese 3 Variablen sehen:

- channels - Das ist der Channel, auf den das Script bzw. der Bot sich verbinden soll.

- username - Das ist der Benutzername von euren Bot, ein entsprechendes Konto könnt ihr auf Twitch selbst erstellen, ist aber nicht notwendig! Tragt euren Kanal Namen ein, wenn ihr keinen seperaten Bot Account habt oder nicht nutzen wollt.

- password - Das ist der OAUTH Token von euren Bot, ihr könnt den Token hier generieren: `https://twitchapps.com/tmi/` Achtung! Wenn ihr einen Bot Account nutzt, müsst ihr euch aus Twitch ausloggen und mit euren **Bot Account** einloggen.




# Das Script starten

Klickt doppelt auf die `start_bot.bat`. Es sollte sich dann ein Terminal Fenster öffnen, dort stehen verschiedene Informationen drinne, auch Nachrichten die der Bot postet. 

- Wenn ihr die Meldung `Der Befehl “node” ist entweder falsch geschrieben oder konnte nicht gefunden werden`, habt ihr sehr wahrscheinlich NodeJs nicht installiert, das ist aber notwendig, da das Script sonst nicht ausgeführt werden kann.

- Wenn ihr die Meldung `Login authentication failed` bekommt, überprüft eure Login Informationen in der `/secret_data/config.json` Datei.





# Das Script beenden

Ihr könnt das Terminal Fenster einfach schließen, dann stoppt das Script automatisch

