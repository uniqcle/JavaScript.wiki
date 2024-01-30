```js
// 3 отдельные ф-ии для работы с состоянием. useState хорош, для какого-то одного состояния. 
const [left, setLeft] = useState(0)
const [right, setRight] = useState(0)

const increaseLeft = () => setLeft(prev => prev + 1)
const increaseRight = () => setRight(prev => prev + 1)
const increaseBoth = () => {
    increaseLeft();
    increaseRight();
}
```

> ```useReducer``` полезен, когда при одном действии нужно изменять несколько элементов состояний (общее состояние), если есть действия, кот. меняют неск. состояний. В данном случае одна ф-я reducer, кот. в зависимости от того что нужно сделать будет изменять состояние. 

```js
import { useReducer } from 'react'

const UseReducer = () => {

    // 2. Описываем reducer
    // 1м агрументом ф-ия, кот. будет изменять наше состояние. 
    // 2м аргументом. Объект с первичным состоянием. 
    // state - состояние, кот. описали в useReducer
    // action - то действие, кот. будет присходить над состоянием
    const reducer = (state, action) => {
        switch (action.type) {
            case 'LEFT':
                // возвращаем новый объект состояния
                return {
                    ...state,
                    counterLeft: state.counterLeft + 1
                }

            case 'RIGHT':
                return {
                    ...state,
                    counterRight: state.counterRight + 1
                }

            case 'BOTH':
                return {
                    counterLeft: state.counterLeft + 1,
                    counterRight: state.counterRight + 1
                }

            default:
                return state
        }
    }

    // 1. Инициализируем useReducer
    // возвращает первонач. стейт
    // и dispatch ф-ия, для запуска reducer'а
    const [state, dispatch] = useReducer(reducer, {
        counterLeft: 0,
        counterRight: 20
    })

    return (<>
         <h5>{state.counterLeft}</h5>
         <h5>{state.counterRight}</h5>

         {/* 3. запускаем dispatch с объектом, кот. приходит как action в reducer */}
         <button onClick={() => { dispatch({ type: 'LEFT' }) }} >Left</button>
         <button onClick={() => { dispatch({ type: 'BOTH' }) }} >Both</button>
        <button onClick={() => { dispatch({ type: 'RIGHT' }) }} >Right</button>
    </>);
}

export default UseReducer;
```

<details>
<summary> petrich </summary> 

```js
import { useState, useReducer } from "react";
import { Container } from "react-bootstrap";
import "./App.css";

//state - текущ. состояние autoplay до момента изменения
//action - названия действия, кот. хотим совершить
function reducer(state, action) {
  switch (action.type) {
    case "toggle":
      return {
        autoplay: !state.autoplay,
      };

    case "slow":
      return {
        autoplay: 300,
      };

    case "fast":
      return {
        autoplay: 700,
      };
    case "custom":
      return {
        autoplay: action.payload,
      };
    default:
      throw new Error();
  }
}

function init(initial) {
  return {
    autoplay: initial,
  };
}

const Slider = ({ initial }) => {
  const [slide, setSlide] = useState(0);
  //const [autoplay, setAutoplay] = useState(false);

  //dispatch - вызов изменения
  // reducer - ф-ия модификация
  const [autoplay, dispatch] = useReducer(reducer, initial, init);

  function changeSlide(i) {
    setSlide((slide) => slide + i);
  }

  return (
    <Container>
      <div className="slider w-50 m-auto">
        <img
          className="d-block w-100"
          src="https://www.planetware.com/wpimages/2020/02/france-in-pictures-beautiful-places-to-photograph-eiffel-tower.jpg"
          alt="slide"
        />
        <div className="text-center mt-5">
          Active slide {slide} <br />
          {autoplay.autoplay ? "auto" : null}{" "}
        </div>
        <div className="buttons mt-3">
          <button
            className="btn btn-primary me-2"
            onClick={() => changeSlide(-1)}
          >
            -1
          </button>
          <button
            className="btn btn-primary me-2"
            onClick={() => changeSlide(1)}
          >
            +1
          </button>
          <button
            className="btn btn-primary me-2"
            onClick={() => dispatch({ type: "toggle" })}
          >
            toggle autoplay
          </button>

          <button
            className="btn btn-primary me-2"
            onClick={() => dispatch({ type: "fast" })}
          >
            fast autoplay
          </button>

          <button
            className="btn btn-primary me-2"
            onClick={() => dispatch({ type: "slow" })}
          >
            slow autoplay
          </button>

          <button
            className="btn btn-primary me-2"
            onClick={(e) =>
              dispatch({ type: "custom", payload: +e.target.textContent })
            }
          >
            1000
          </button>
        </div>
      </div>
    </Container>
  );
};

function App() {
  return <Slider initial={false} />;
}

export default App;
```

</details> 
