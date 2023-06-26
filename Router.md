```npm i react-router-dom```

```js
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom'

function App() {
  return (

    <Router>
      <div className="app">

        <Navbar />

        <main className="main">
          <Routes>
             <Route path="/" element={< Main /> }/>
          </Routes>
        </main>


      </div>
    </Router>
  );
}

export default App;
```