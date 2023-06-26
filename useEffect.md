```js
// при каждом рендере компонента. 
// 1й запуск + изменении стейта.
useEffect(() => {
        console.log('useEffect')
    })
```
```js
// только при 1м рендере компонента.
useEffect(() => {
        console.log('useEffect')
    }, [])
```
```js
// при 1м рендере компонента и 
// при изменении ТОЛЬКО стейта posts
useEffect(() => {
        console.log('useEffect')
    }, [posts])
```


```js
const Main = () => {

    const [posts, setPosts] = useState([
        {
            title: "My First Blog",
            body: "Lorem ipsum dolor sit amet consectetur ?",
            author: "John Doe",
            id: 1
        },
        ...
    ]);

    // useEffect выполняется при рендере. Передаются с зависимостями
    // [], [posts]
    useEffect(() => {
        console.log('useEffect')
    }, [posts])

    const deleteItem = (id) => {
        const filteredPosts = posts.filter(post => {
            return post.id !== id
        })

        setPosts(filteredPosts)
    }


    return (
    ...
```

<details>
<summary>Пример кода</summary>

```js
import { useEffect, useState } from 'react'
import BlogList from './BlogList'

const Main = () => {

    const [posts, setPosts] = useState(null);
    const [isLoading, setLoading] = useState(true);
    const [error, setError] = useState(null)

    useEffect(() => {

        fetch(' http://localhost:8000/posts').then(
            res => {

                if (res.ok !== true) {
                    throw Error('Данные не загружены')
                }

                return res.json()

            }).then(data => {

                setPosts(data)
                setLoading(false)
                setError(null)

            }).catch((err) => {

                setError(err.message)
                setLoading(false)
            })

    }, [])


    return (

        <div className="blogList">
            {error && <div>{error}</div>}
            {isLoading && <div>Loading...</div>}

            {posts && <BlogList posts={posts} />}
        </div>


    );
}

export default Main;
```

</details>