```js
export default {}

type TArticle = {
	userId: number, 
	id: number,
	title: string, 
	body: string
}

type GetJsonSuccess<T> = {
	res: true, 
	data: T
}

type GetJsonError = {
	res: false, 
	data: Error
}

type GetJsonResult<T> = GetJsonSuccess<T> | GetJsonError; 

async function getJSON<T>(url: string): Promise<GetJsonResult<T>> {
  try {
	  const response = await fetch(url); 

	  if (!response.ok) {
		  throw new Error(`${response.status} ${await response.text()}`)
	  }

	  return {
		  res: true, 
		  data: await response.json() as T
	  }
  } catch (e) {
	  return {
		  res: false, 
		  data: e as Error
	  }
  }
}


(async () => {
	const articleManyResponse = await getJSON<TArticle[]>(
    "https://jsonplaceholder.typicode.com/posts/"
	);

	if (articleManyResponse.data instanceof Error) {
		
	} else {
      articleManyResponse.data.forEach((article: TArticle) => {
        console.log(article.title);
      });
    }
	
	
	const articleResponse = await getJSON<TArticle>(
      "https://jsonplaceholder.typicode.com/posts/1"
    );

      if (articleResponse.res) {
      	console.log(articleResponse.data)
      };
 
})()
```