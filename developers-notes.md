# Poznamky pro vyvojare

Aplikace pouziva [atvjs](https://github.com/emadalam/atvjs/) framework.

V aplikaci je pribalen CGDWebServer, ktery bezi lokalne a serviruje JavaScript, ktery je vygenerovan webpack-serverem a pribalen do baliku aplikace.

Bezneho vyvoraje zajimaji predevsim soubory v adresari `web/app`.

Dokumentace rozhrani pro mujrozhlas.cz je na [https://rapidoc.croapp.cz/#/](https://rapidoc.croapp.cz/#/)

Testovani neni zatim nijak reseno :-( Napady vitany.

## Jak zacit s vyvojem

Nainstalujte `nodejs` and `npm` a pote nainstalujte vsechny zavislosti:

```
npm run install-deps
```

Projekt by mel byt bezne prelozitelny a spustitelny z Xcode (netreba poustet lokalni servery, apod.)