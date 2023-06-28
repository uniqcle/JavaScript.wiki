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