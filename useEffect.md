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
    // [] (пустой массив) 1 раз при первом рендере компонента
    // [posts] (стейтом) при 1-м разе и при изменении posts.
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

