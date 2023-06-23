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

