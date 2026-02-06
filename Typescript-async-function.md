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

еще пример 

```js
type User = { id: number; name: string };

// Твой код — он правильный!
type ApiResponse2<T> = {
  success: boolean;
  data?: T;
  error?: string;
};

async function fetchData<T>(url: string): Promise<ApiResponse2<T>> {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      return { success: false, error: 'Error http:...' };
    }
    const data: T = await response.json();
    return { success: true, data };
  } catch (e) {
    return {
      success: false,
      error: e instanceof Error ? e.message : 'Неизвестная ошибка'
    };
  }
}

// Использование — ОБЯЗАТЕЛЬНО в async-контексте:
async function main() {
  const result = await fetchData<User>("/api/user/1");

  if (result.success) {
    // TypeScript знает: result.data — это User | undefined
    // Поэтому безопаснее использовать ?. или проверку
    console.log(result.data?.name); // ✅
  } else {
    console.log(result.error);
  }
}

main(); // запускаем
```