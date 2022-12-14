Deze deeltaak hoort bij het gedragscriterium:Probleemoplossend vermogen: Je gebruikt aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren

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

# Container queries & Media Queries

# Media Queries
```
@media (max-width: 599px) {

  /* styles for extra small screens go here */
  p {
    font-size: 1.25em;
    font-weight: bold;
    min-height: 300px;
    max-width: 60rem;
  }

  ul {
    flex-direction: column;
  }


}

@media (min-width: 600px) and (max-width: 899px) {

  /* styles for small screens go here */
  p {
    font-size: 1.25em;
    min-height: 300px;
    max-width: 60rem;

  }

  ul {
    flex-direction: column;
  }


}

@media (min-width: 900px) and (max-width: 1199px) {

  /* styles for medium screens go here */
  p {
    font-size: 1em;
    min-height: 200px;
    max-width: 60rem;
    margin: 0 auto;

  }

}

@media (min-width: 1200px) {

  /* styles for large screens go here */
  p {
    font-size: 1em;
    min-height: 100px;
    max-width: 60rem;


  }


}

```
# Container Queries

```
.container {
  container-type: inline-sizes;
  container-name: container box;
}


@container (min-width:320px) and (max-width:480px) {



  p {
   
    font-size: 1.25em;
    min-height: 300px;
    max-width: 60rem;
  }

}



@container (min-width:481px) and (max-width:768px) {

  .container-box {
    background-color: #D9DDDC;

  }

  p {
    
    font-size: 1em;
    min-height: 200px;
    max-width: 60rem;
    margin: 0 auto;
  }


}


@container (min-width:769px) and (max-width:1023px) {

  .styles {
    background-color: #D9DDDC;
  }



}


@container (min-width:1024px) and (max-width:1200px) {

  .styles {
    background-color: #D9DDDC;
  }

}

```
<img width="818" alt="Screenshot 2022-12-14 at 08 58 58" src="https://user-images.githubusercontent.com/94745953/207540052-d260ccd6-abe6-4eb9-94b8-4b7bdd00ff78.png">

<img width="793" alt="Screenshot 2022-12-14 at 08 58 39" src="https://user-images.githubusercontent.com/94745953/207540067-69976a6b-57fc-4aad-bd76-06c6b40ee72d.png">



