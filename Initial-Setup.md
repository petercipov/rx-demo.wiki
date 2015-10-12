Let's open our [environment](http://jsfiddle.net/8ue52cys/)
Its an empty jsfiddle with single dependency for [rx.js](https://github.com/Reactive-Extensions/RxJS) library.

Let's see first [commit](https://github.com/petercipov/rx-demo/commit/80932383337172ac76ed69a601f5005368d8ac0f). There are two files. 

Mario.css contains simple css styles for our mario game. Just copy it to css frame of fiddle.

Mario.js contains following code:
```javascript
function createGame(targetEl) {
    targetEl.innerHTML = 
        '<div class="canvas">' +
            '<div class="mario"></div>' +
            '<div class="ground"></div>' +
        '</div>';
}

(function() {
	var dom = document.createElement('div');
	document.body.appendChild(dom);
	createGame(dom);
}());
```

There is a simple main anonymous method that constructs dome element for game and then it calls createGame method that creates canvas element, where all game parts are renderend. It contains mario element and ground element.

Paste this code to the javascript frame and press run. Yet nothing amazing happened but we have redered our first static game frame.



 