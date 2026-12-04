# AI-vertaling

Markdown Preview Enhanced kan de voorbeeldweergave van een notitie tonen, vertaald naar het Chinees door een AI-provider naar keuze. De vertaling neemt de plaats in van de oorspronkelijke tekst in de voorbeeldweergave; het bestand zelf wordt niet gewijzigd.

## Instellen

1. Stel de instellingen `aiTranslationProvider` en `aiTranslationModel` in, bijvoorbeeld `openai` en `gpt-4o-mini`. De provider is een id uit de providerlijst van [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai), bijvoorbeeld `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` of `zai`.
2. Voer `Markdown Preview Enhanced: Set AI Translation API Key` uit en voer de sleutel van die provider in. De sleutel wordt bewaard in de geheime opslag van VS Code, niet in een bestand.

Er wordt niets naar de provider verzonden totdat u een notitie vertaalt.

## Een notitie vertalen

Open de voorbeeldweergave van een notitie en voer `Markdown Preview Enhanced: Translate Current Preview` uit, of klik met de rechtermuisknop op de voorbeeldweergave en kies `Translate`.

- De eerste vertaling van een notitie stuurt het hele document in één verzoek. De voorbeeldweergave toont de vertaalde tekst terwijl die binnenkomt.
- Een latere vertaalbeurt stuurt alleen de blokken die sinds de vorige zijn gewijzigd. Vertaalde blokken worden gecached in de map `ai-translation-cache/blocks` van de [globale configuratiemap](config.md), per provider en model die ze vertaalden.
- De inhoudsopgave van de voorbeeldweergave is die van het vertaalde document. De [exports](html.md) schrijven het oorspronkelijke bestand van de schijf; de vertaling wordt niet geëxporteerd.
- De verzoeken worden geschreven naar het uitvoerkanaal `MPE AI Translation`.

Met de instelling `aiTranslationAutoUpdate` aan worden de gewijzigde blokken opnieuw vertaald, 3 seconden nadat u stopt met typen, terwijl de voorbeeldweergave een vertaling toont. Het staat standaard uit, zodat er geen verzoek wordt gemaakt zonder uw actie.

## De oorspronkelijke tekst tonen

Voer `Markdown Preview Enhanced: Show Original Translation` uit, of klik met de rechtermuisknop op de voorbeeldweergave en kies `Show Original`. De knop die de voorbeeldweergave ververst, beëindigt ook een vertaling.

> De taal van de vertaling is het Chinees. Dat kan niet worden gewijzigd.
>
> Het menu-item `Translate` wordt niet getoond in VS Code for the Web.

[➔ Instellingen](settings.md)
