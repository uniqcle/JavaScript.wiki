```
	Необходимо сделать корзину (Cart) на сайте,
	которая имееет список продуктов (Product), добавленных в корзину
	и переметры доставки (Delivery). Для Cart реализовать методы:
	- Добавить продукт в корзину
	- Удалить продукт из корзины по ID
	- Посчитать стоимость товаров в корзине
	- Задать доставку
	- Checkout - вернуть что всё ок, если есть продукты и параметры доставки
	Product: id, название и цена
	Delivery: может быть как до дома (дата и адрес) или до пункта выдачи (дата = Сегодня и Id магазина)
```
```js
/** types */
type UID = string; 
type DateTime = Date; 
type ProductOrProductList = Product | Product[]; 
type DeliveryOptions = HomeDelivery | PickPointDelivery; 

function createUUID(): UID {
	return Date.now().toString().slice(0,5); 
}

/** interfaces */
interface IPrice {
	value: number; 
	symbol: string; 
}

/**type guards */
function isPrice(price: IPrice): price is IPrice{
	if (typeof price !== 'object') {
		return false; 
	} else if (Object.hasOwn(price, 'value') && typeof price.value !== 'number') {
		return false; 
	} else if (Object.hasOwn(price, 'symbol') && typeof price.symbol !== 'string') {
		return false; 
	} else {
		return true; 
	}
}

function isUID(id: UID): id is UID {
	if (!id) {
		return false; 
	} else if (typeof id !== 'string') {
		return false; 
	} else {
		return true; 
	}
}

function isProduct(product: Product): product is Product {
	if (typeof product !== 'object') {
		return false; 
	} else if (Object.hasOwn(product, 'id') && isUID(product.id)) {
		return true; 
	} else if (Object.hasOwn(product, 'name') && typeof product.name === 'string') {
		return true; 
	} else if (Object.hasOwn(product, 'price') && isPrice(product.price)) {
		return true; 
	} else {
		return false; 
	}
}


class Product {
	public readonly id: UID = createUUID(); 
	public name: string; 
	public price: IPrice; 

	constructor(name: string, price: IPrice) {
		if (!name) {
			throw new Error(`Не передан аргумент name в конструктор класса Product`)
		} else if (typeof name !== 'string') {
			throw new Error(
        "Переданый аргумент 'name' в конструктор класса 'Product' имеет не верно переданный тип свойства"
      ); 
		} else if (!price) {
			throw new Error(
        "Не передан аргумент 'price' в конструктор класса 'Product'"
      );
		} else if (!isPrice(price)) {
      throw new Error(
        "Переданый аргумент 'price' в конструктор класса 'Product' имеет не известные свойства или методы"
      );
    }
		this.name = name; 
		this.price = price; 
	}
}

class Delivery{
	constructor(public date: DateTime ) {}
}

class HomeDelivery extends Delivery{
	constructor(public date: DateTime, public address: string) {
		super(date); 
	}

	setDelivery(date: DateTime, address: string) {
		this.date = date; 
		this.address = address; 
	}
}

class PickPointDelivery extends Delivery{
	constructor(public date: Date, public storeUID: UID) {
		super(date)
	}

	setDelivery(storeUID: UID) {
		this.date = new Date(); 
		this.storeUID = storeUID; 
	}
}


class Cart {
	private productList: Product[] = []; 
	private delivery?: DeliveryOptions; 

	add(product: Product): Product | Error; 
	add(product: Product[]): Product[] | Error; 
	add(product: ProductOrProductList): ProductOrProductList | Error {
		if (Array.isArray(product)) {
			if (!product.every(item => isProduct(item))) {
				throw new Error("Переданн не верный массив объектов с типом Product");
			} else {
				this.productList = [...this.productList, ...product]; 
				return product; 
			}
		} else {
			if (!isProduct(product)) {
				throw new Error("Переданн не верный объект с типом Product");
			} else {
				this.productList.push(product); 
				return product; 
			}
		}
	}

	remove(id: UID): Product | Error {
		const findProduct: Product | undefined = this.productList.find(p => p.id === id); 

		if (typeof findProduct !== 'undefined' && isProduct(findProduct)) {
			this.productList = this.productList.filter(p => p.id !== id); 
			return findProduct; 
		} else {
			throw new Error('Продукт не найден')
		} 
	}

	calculateCost(): number | Error {
		if (this.productList.length > 0) {
			return this.productList.reduce((a,b) => a + b.price.value, 0)
		} else {
			throw new Error('Список продуктов пуст')
		}
	}

	checkout(): boolean {
		if (this.productList.length === 0) {
			return false; 
		}

		// if (Object.keys(this.delivery?).length === 0) {
		// 	return false; 
		// }
		return true; 
	}

	getProducts(): Product[]{
		return this.productList; 
	}

	setDelivery(delivery: HomeDelivery): void;
	setDelivery(delivery: PickPointDelivery): void; 
	setDelivery(delivery: DeliveryOptions): void{
		this.delivery = delivery; 
	}
}

const cart = new Cart(); 

const milk = new Product('Milk', { value: 122, symbol: 'rub' }); 
const bread = new Product('Bread', { value: 50, symbol: 'rub' }); 
const choco = new Product('Chocolate', { value: 120, symbol: 'rub' }); 

cart.add(milk); 
cart.add([bread, choco]); 

console.log(cart.getProducts())

const toStore = new PickPointDelivery(new Date(), createUUID());
const toHome = new HomeDelivery(
  new Date(),
  "г Новосибирск, ул Тюленина, д 28, кв 138"
);
cart.setDelivery(toStore);

console.log(cart.getProducts());
console.log(cart.calculateCost());
console.log(cart.checkout());
```