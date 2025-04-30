```js
class DocumentItem {
  public text: string;
  private state: DocumentItemState;

  constructor() {
    this.setState(new DraftDocumentItemState())
  }

  getState() {
    return this.state;
  }

  setState(state: DocumentItemState) {
    this.state = state; 
    this.state.setContext(this)
  }

  publishDoc() {
    this.state.publish(); 
  }

  deleteDoc() {
    this.state.delete(); 
  }
}

abstract class DocumentItemState {
  public name: string; 
  public item: DocumentItem; 

  public setContext(item: DocumentItem) {
    this.item = item; 
  }

  public abstract publish(): void; 
  public abstract delete(): void; 
}

class DraftDocumentItemState extends DocumentItemState{

  constructor() {
    super(); 
    this.name = 'DraftDocument'
  }

  public publish() {
    console.log(`На сайт отправлен текст ${this.item.text}`)
    this.item.setState(new PublishDocumentItemState());
  }

  public delete() {
    console.log(`Документ удален`);
  }
}


class PublishDocumentItemState extends DocumentItemState {
  constructor() {
    super();
    this.name = "Publish Document";
  }

  public publish() {
    console.log('Нельзя опубликовать опубликованный документ')
  }

  public delete() {
    console.log(`Снято с публикации`);
    this.item.setState(new DraftDocumentItemState());
  }
}

const item = new DocumentItem(); 
item.text = 'Мой пост!'; 
console.log(item.getState())

item.publishDoc(); 
console.log(item.getState());
item.publishDoc(); 

item.deleteDoc(); 
console.log(item.getState());
```

<details>
<summary> Базовый пример с плеером </summary> 

```js
interface PlayerState {
  play(player: AudioPlayer): void;
  pause(player: AudioPlayer): void;
  stop(player: AudioPlayer): void;
}

class PlayingState implements PlayerState {
  play(player: AudioPlayer) {
    console.log("Уже возпроизводится");
  }

  pause(player: AudioPlayer) {
    console.log("Пауза...");
    player.setState(new PausedState());
  }

  stop(player: AudioPlayer) {
    console.log("Остановка");
    player.setState(new StoppedState());
  }
}

class PausedState implements PlayerState {
  play(player: AudioPlayer) {
    console.log("Продолжаю проигрывать");
    player.setState(new PlayingState());
  }

  pause(player: AudioPlayer) {
    console.log("Уже на паузе");
  }

  stop(player: AudioPlayer) {
    console.log("Переход с паузы на остановку");
    player.setState(new StoppedState());
  }
}

class StoppedState implements PlayerState {
  play(player: AudioPlayer) {
    console.log("Начало воспроизведения");
    player.setState(new PlayingState());
  }

  pause(player: AudioPlayer) {
    console.log("Невозможно поставить на паузу - трек остановлен");
  }

  stop(player: AudioPlayer) {
    console.log("Уже остановлен");
  }
}

class AudioPlayer {
  private state: PlayerState;

  constructor() {
    this.state = new StoppedState();
  }

  setState(state: PlayerState) {
    this.state = state;
  }

  play() {
    this.state.play(this);
  }

  pause() {
    this.state.pause(this);
  }

  stop() {
    this.state.stop(this);
  }
}

// Использование
const player = new AudioPlayer();

player.play(); // Начало воспроизведения
player.pause(); // Пауза
player.play(); // Продолжение воспроизведения
player.stop(); // Остановка
player.pause(); // Невозможно поставить на паузу - трек остановлен
```

</details>

