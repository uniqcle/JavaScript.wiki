```js
//Mixins
type Constructor = new (...args: any[]) => {}
type GConstructor < T = { }> = new (...args: any[]) => T; 

class List {
  constructor(public items: string[]){}
}

class Accordion{
  isOpened: boolean; 
}

type ListType = GConstructor<List>
type AccordionType = GConstructor<Accordion>

class ExtendedListClass extends List{
  first() {
    return this.items[0]; 
  }
}

function ExtendedList<TBase extends ListType & AccordionType>(Base: TBase) {
  return class ExtendedList extends Base {
    first() {
      this.isOpened
      return this.items[0];
    }
  };
}

class AccordtionList{
  isOpened: boolean; 
  constructor(public items: string[]){}
}

const list = ExtendedList(AccordtionList); 
const res = new list(['first', 'second', 'third'])
console.log(res.first())
```