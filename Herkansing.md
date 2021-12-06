Voor de herkansing voor Frontend Applications heb ik mijn eindopdracht opnieuw gemaakt in React. Ik had het eerst met Nodejs, Express en EJS gemaakt en nu in React. 

Tijdens het ontwikkelen van mijn React project heb ik nieuwe technieken geleerd en ook vind ik het fijner om in React te werken. Het is razend snel, veel is dynamisch er worden geen nieuwe pagina's enzo opgeladen waardoor React echt snel is. Ik heb geleerd om componenten te maken, data in te laden en een React Router op te zetten. 

De index.html bestand in je React root is de template pagina. In dat bestand verander je niks. In dat bestand bevindt zich een `div` met de `class` root. Alle content wordt in die `div` dynamisch gerenderd. 

Vervolgens heb je een App.js bestand in je React root. Daarin heb ik mijn navigatie en footer componenten erin gezet. Bijvoorbeeld voor navigatie heb ik een aparte component/bestand gemaakt, genaamd `Nav.js`. Daarin heb ik met HTML een navigatie menu gemaakt voor de pagina's op me site. Ik heb daar in ook `{ Link }` geimporteerd van `React-Router-Dom`. In de App.js bestand heb ik een Router met Routes gemaakt.<br/>
<br/>
Bijvoorbeeld:
```typescript
function App() {
  return (
    <Router>
      <div className='App'>
        <Nav />
        <Routes>
          <Route path='/' element={<Home />} />
          <Route path='/nederland' element={<Nederland />} />
          <Route path='/grafiek' element={<Grafiek />} />
        </Routes>
        <Footer />
      </div>
    </Router>
  );
}
```

Aan het eind van dit project heb ik in de terminal de commando `npm run build` uitgevoerd om de het project te deployen. Vervolgens heb ik de 'build' map upgeload op Netlify en is het automatisch gedeployed. Link: https://frontendapps-react.netlify.app/