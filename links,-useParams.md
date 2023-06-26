> ```Link```

```js
import {Link} from 'react-router-dom'
...
<Link to={`/blogs/${post.id}`}>
     <h2>{post.title}</h2>
     <p>{post.author}</p>
</Link>
```

> ```useParams```

```js
 ...
<Route path="/blogs/:id" element={<BlogDetail />} />
...
import { useParams } from 'react-router-dom'

const BlogDetail = () => {
    const { id } = useParams();

return (
    <div className="blog-details">
       <h2>Blog Details - {id}</h2>
    </div>
```