```https://usehooks.com/```

```js
import { useState } from "react";

const getRandomValue = () => {
    console.log('random value')
    return Math.floor(Math.random() * 50)
}


const UseState = () => {
    // ф-ия обертка в этом случае
    // getRandomValue() выполнится только 1 раз при старте
    const [count, setCount] = useState(() => { return getRandomValue() });
    const [post, setPost] = useState({
        title: '',
        desc: ''
    })

    const resetCount = () => {
        setCount(0)
    }

    const increaseCount = () => {
        // если основывается на текущем состоянии, передаем ф-ию
		// в качестве параметра текущее значение и отталкиваясь от него
		// раcсчитываем новое
        setCount(prev => {
            return prev + 1
        })
    }

    const decreaseCount = () => {
        setCount(prev => {
            return prev - 1
        })
    }

    const changeTitle = (e) => {
        setPost(prev => {
            return {
                ...prev,
                title: e.target.value
            }
        })
    }

    const changeDesc = e => {
        setPost(prev => {
            return {
                ...prev,
                desc: e.target.value
            }
        })
    }

    return (<>

        <div className="container">
            <h2>useState</h2>
            <hr />
            <h2> Counter: {count} </h2>
            <button onClick={increaseCount} className="btn btn-primary">Increase + </button>
            <button onClick={decreaseCount} className="btn btn-danger">Decrease - </button>
            <button onClick={resetCount} className="btn btn-light">Reset</button>

            <hr />
            <h2>{post.title}</h2>
            <p>{post.desc}</p>

            <input onChange={(e) => { changeTitle(e) }} value={post.title} type="text" className="form-control" />
            <textarea onChange={e => { changeDesc(e) }} value={post.desc} className="form-control"></textarea>
        </div>

    </>);
}

export default UseState;
```