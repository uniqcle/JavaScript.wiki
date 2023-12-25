```https://styled-components.com/```

```js
```js
import styled from "styled-components";

export const HeaderStyled = styled.h2`
  font-size: 22px;
`;

const EmpItem = styled.div`
  padding: 20px;
  margin-bottom: 15px;
  border-radius: 5px;
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.2);
  a { //ссылки внутри блока div
  //...css styles
  }
  input {}
`;


return(){
  <HeaderStyled>{position}</HeaderStyled>
  <HeaderStyled as="a">{position}</HeaderStyled> //в качестве ссылки
}
```

```js
//расширение компонента styled component
import styled from "styled-components";

import { HeaderStyled } from "./App";

const BigHeaderStyled = styled(HeaderStyled)`
  font-size: 50px;
`;

<BigHeaderStyled>Big Header</BigHeaderStyled>
```

```js
//отображение по свойству
const EmpItem = styled.div`
  padding: 20px;
  margin-bottom: 15px;
  border-radius: 5px;
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.2);
  p {
    color: ${(props) => (props.active ? "orange" : "green")};
  }
`;
...

    return (
      <EmpItem>
        <p active>
          Lorem ipsum dolor sit amet, consectetur adipisicing elit. Nobis,
          sequi.
        </p>
```