Kanafas je objektově orientovaná knihovna na vykreslování 2d grafiky. To celé v **typescriptu**!


## Instalace

```
npm i @kanafas/kanafas
```

index.html
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
</head>
<body>
    <canvas id="myCanvas"></canvas>

    <script src="./main.js" type="module"></script>
</body>
</html>
```

main.ts *(main.js)*
```typescript
import { Engine } from "./core/Engine.js";

// Elements
const canvas = document.getElementById('myCanvas') as HTMLCanvasElement;


// Layers
const rectangle = new RectangleShape(200, 200);
rectangle.transform.position.x = 100;
rectangle.transform.position.y = 100;
rectangle.fill = new Fill(Color.red());
rectangle.stroke = new Stroke(Color.black(), 2);


// Logic
const engine = new Engine(canvasEl, 800, 600);
engine.loop.addUpdateCallback((time, delta) => {
    engine.clear();

    rectangle.transform.rotation.add(1);
    rectangle.render(engine);
});

engine.loop.run();
```