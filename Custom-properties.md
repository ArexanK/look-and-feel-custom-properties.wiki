### Deze deeltaak hoort bij het gedragscriterium:
### Probleemoplossend vermogen: Je gebruikt aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren

Voor deze deeltaak heb ik custom properties toegepast aan living style guide pagina Buttons.
hiervoor heb ik dry method gebruikt bij CSS en container query gebruikt om het responsive te maken. 




# DRY


```

:root {
--background-color: #fff;
--text-color: #ff0000;
--content-background: #fff;
--content-text: #302B27;
--button-bg: #302B27;
  --button-text: #fff;
}

```

***
```

body {
background-color: var(--content-background);
color: var(--content-text);
font-family: avenir, Arial, Helvetica, sans-serif;
font-size: 1.5rem;
margin: 1rem;
}

```
***

# Container queries 

