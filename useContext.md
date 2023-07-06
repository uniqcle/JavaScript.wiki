```createContext``` используется для того, чтобы не пробрасывать ```props``` через все компоненты, а сразу брать все из общего контекста.

> ```cart.jsx```

```js
import { useState, useEffect, createContext } from 'react';
...

// для того чтобы использовать в др. компонентах
export const appContext  = createContext(null)

...

return (
        <>
           // 1ые скобки, чтобы писать js-код, а 2ые - описание объекта 
            <AppContext.Provider value={{ deleteProduct }}>
                <section className="cart">

                </section>
            </AppContext.Provider>
        </>
);
```

> ```ButtonDelete.jsx```

```js
import { useContext } from 'react';
import { AppContext } from '../Cart'

const ButtonDelete = ({ id }) => {

    const { deleteProduct } = useContext(AppContext)

    return (<>
        <button type="button" onClick={() => { deleteProduct(id) }}>
...
```

<details>
<summary> Полный код </summary>

> ```cart.jsx```

```js
import { useState, useEffect, createContext } from 'react';
import CartHeader from '../CartHeader/'
import Product from '../Product';
import CartFooter from '../CartFooter';
import AddProduct from './../AddProduct/index';

export const AppContext = createContext(null)

const Cart = () => {

    const [cart, setCart] = useState(null);
    const [total, setTotal] = useState(null);
    const [fetchDataFlag, setFetchDataFlag] = useState(true)


    useEffect(() => {
        fetch('http://localhost:8000/products').then((response) => {
            return response.json()
        }).then((data) => {

            setCart(data)

        })
    }, [fetchDataFlag]);

    useEffect(() => {

        if (cart) {
            setTotal({
                price: cart.reduce((prev, cur) => { return prev + cur.priceTotal }, 0),
                count: cart.reduce((prev, cur) => { return prev + cur.count }, 0)
            })
        }

    }, [cart])

    const increase = (id) => {

        const product = cart.find(product => {
            return product.id === id
        })

        const data = {
            ...product,
            count: product.count + 1,
            priceTotal: (product.count + 1) * product.price
        }

        fetch('http://localhost:8000/products/' + id, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data),
        }).then((res) => {
            res.ok && setFetchDataFlag((value) => !value);
        });



    }

    const decrease = (id) => {

        const product = cart.find(product => product.id === id)

        const newCount = product.count - 1 > 1 ? product.count - 1 : 1;

        const data = {
            ...product,
            count: newCount,
            priceTotal: newCount * product.price,
        }

        fetch('http://localhost:8000/products/' + id, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        }).then((res) => {
            res.ok && setFetchDataFlag(value => !value)
        })

    }

    const changeValue = (id, value) => {

        const product = cart.find(product => product.id === id)

        const data = {
            ...product,
            count: value,
            priceTotal: value * product.price
        }


        fetch('http://localhost:8000/products/' + id, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        }).then(res => res.ok && setFetchDataFlag(value => !value))

        // setCart(cart => {
        //     return cart.map(product => {
        //         if (product.id === id) {
        //             return {
        //                 ...product,
        //                 count: value,
        //                 priceTotal: value * product.price
        //             }
        //         } else {
        //             return product;
        //         }
        //     })
        // })
    }

    const deleteProduct = (id) => {
        // setCart((cart) => {
        //     return cart.filter(item => item.id !== id)
        // })

        fetch('http://localhost:8000/products/' + id, {
            method: 'DELETE'
        }).then((result) => {
            if (result.ok === true) {
                setFetchDataFlag(value => {
                    return !value
                })
            }
        })

    }

    // const products = cart.map(product => {
    //     return (
    //         <Product key={product.id} product={product} increase={increase} decrease={decrease} deleteProduct={deleteProduct} changeValue={changeValue} />
    //     )
    // })


    const addProduct = () => {

        const titles = ["Apple MacBook Air 13", "Apple watch", "Mac Pro"];
        const imgs = ["macbook.jpg", "apple-watch.jpg", "mac-pro.jpg"];
        const prices = [19000, 25000, 7000];

        const randomValue = (arr) => {
            return arr[Math.floor(Math.random() * arr.length)]
        }

        const price = randomValue(prices)

        const data = {
            img: randomValue(imgs),
            title: randomValue(titles),
            count: 1,
            price: price,
            priceTotal: price
        }

        fetch('http://localhost:8000/products/', {
            method: "POST",
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        }).then(res => {
            res.ok && setFetchDataFlag(value => !value)
        })
    }


    const products = () => {
        return cart.map(product => {
            return (
                <Product key={product.id} product={product} />
            )
        })
    }

    return (
        <>
            {/* 1ый скобки, чтобы писать js-код, а 2ые - описание объекта */}
            <AppContext.Provider value={{ deleteProduct, increase, decrease, changeValue }}>
                <section className="cart">

                    <AddProduct title={'Добавить продукт'} onClick={addProduct} />

                    <CartHeader />

                    {/* проверяем что корзина не пуста и запускем ф-ию products() */}
                    {cart && products()}
                    {total && <CartFooter total={total} />}

                </section>
            </AppContext.Provider>
        </>
    );
}

export default Cart;
```

> ```product.jsx```

```js
import './style.scss';
import priceFormatter from '../../utils/priceFormatter';
import Count from '../Count';
import ButtonDelete from '../ButtonDelete';


const Product = ({ product }) => {

    const { id, img, title, priceTotal, count } = product;

    return (
        <>
            <section className="product" >
                <div className="product__img"><img src={`./img/products/${img}`} alt={title} /></div>
                <div className="product__title">{title}</div>

                <Count id={id} count={count} />

                <div className="product__price">{priceFormatter.format(priceTotal)} руб.</div>
                <div className="product__controls">
                    <ButtonDelete id={id} />
                </div>
            </section>
        </>
    );
}

export default Product;
```

> ```count.jsx```

```js
import { useContext } from 'react';
import { AppContext } from '../Cart'
import './style.scss';


const Count = ({ id, count }) => {

    const { increase, decrease, changeValue } = useContext(AppContext)


    return (<>
        <div className="product__count">
            <div className="count">
                <div className="count__box">
                    <input type="number" className="count__input" min="1" max="100" value={count} onChange={(e) => { changeValue(id, +e.target.value) }} />
                </div>
                <div className="count__controls">
                    <button type="button" className="count__up" onClick={() => { increase(id) }}>
                        <img src="./img/icons/icon-up.svg" alt="Increase" />
                    </button>
                    <button type="button" className="count__down" onClick={() => { decrease(id) }}>
                        <img src="./img/icons/icon-down.svg" alt="Decrease" />
                    </button>
                </div>
            </div>
        </div>
    </>);
}

export default Count;
```

> ```ButtonDelete.jsx```

```js
import { useContext } from 'react';
import { AppContext } from '../Cart'

const ButtonDelete = ({ id }) => {

    const { deleteProduct } = useContext(AppContext)

    return (<>
        <button type="button" onClick={() => { deleteProduct(id) }}>
            <img src="./img/icons/cross.svg" alt="Delete" />
        </button>
    </>);
}

export default ButtonDelete;
```

</details>

<details>
<summary>еще пример</summary>

> ```index.jsx```

```js
import { useState, createContext } from 'react'

import Header from "./Header";
import Main from "./Main";
import Footer from './Footer';

export const AppContext = createContext(null)


const UseContext = () => {
    const [counter, setCounter] = useState(0)

    const increase = () => setCounter(prev => prev + 1)
    const decrease = () => setCounter(prev => prev - 1)
    const reset = () => setCounter(0)

    return (<>
        <div className="container">

            <AppContext.Provider value={{ counter, increase, decrease, reset }}>
                <Header />
                <Main />
                <Footer />
            </AppContext.Provider>

        </div>


    </>);
}

export default UseContext;
```

> ```Main.jsx```

```js
import { useContext } from 'react'
import { AppContext } from '.';

const Main = () => {
    const { counter, increase, decrease, reset } = useContext(AppContext)

    return (<>
        <div>
            Counter: {counter}

            <div>
                <button onClick={increase} className="btn btn-primary">increase</button>
                <button onClick={decrease} className="btn btn-primary">decrease</button>
                <button onClick={reset} className="btn btn-warning">reset</button>
            </div>
        </div>
    </>);
}

export default Main;
```

> ```Header.jsx```

```js
import { useContext } from 'react';
import { AppContext } from '.';

const Header = () => {
    const { counter } = useContext(AppContext)

    return (<>
        <div>
            Header...
            {counter}
        </div>
    </>);
}

export default Header;
```

</details>

