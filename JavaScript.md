This site has two interactive elements:
* A music sections with four buttons that play music samples from recordings I made at home of myself playing various musical instruments.
* A Q&A section where the answer is shown when the you click on each question.

## Music Section

I started with an object that contained the url and a name given that would be displayed inside each button:

```javascript
const audioData = {
    'mbira': {
        url : 'audio/Mbira.mp3',
        name: 'thumb piano'
    },
    'cretan': {
        url: 'audio/Sa-dakri.mp3',
        name: 'cretan song'
    },
    'guitar': {
        url: 'audio/guitar.mp3',
        name: 'guitar impro'
    },
    'chant': {
        url: 'audio/chant.mp3',
        name: 'indian chant'
    }
};
```
This I used `Object.entries()` to transform it into an array for easy access:
```javascript
const audioDataArray = Object.entries(audioData);
```
Which returns the following array:

```javascript
[
['mbira', {
  url : 'audio/Mbira.mp3',
  name: 'thumb piano'
}],
['cretan', {
  url: 'audio/Sa-dakri.mp3',
  name: 'cretan song'
}],
['guitar', {
  url: 'audio/guitar.mp3',
  name: 'guitar impro'
}],
  'chant', {
  url: 'audio/chant.mp3',
  name: 'indian chant'
}]
]
```
Then I inserted the HTML for each of the tracks I wanted to play using the first item of each array as the class name of the corresponding button and the id the the audio tag:
```javascript
audioDataArray.forEach(track => {
    musicPlayer.insertAdjacentHTML('beforeend', 

    `<div class="player__audio">

        <button class="${track[0]}">
            <ion-icon name="play-circle-outline"></ion-icon> &nbsp ${track[1].name.toUpperCase()} 
        </button>

        <audio id="${track[0]}" class="audio audio__${track[0]}">
            <source src="${track[1].url}" type="audio/mp3">
        </audio>
    </div>`)
});
```
As an example (some code here is omitted for simplicity) the code above is rendered as:

```javascript
<button class="mbira">
   thumb piano    // track[1].name
</button>

<audio id="mbira" class="audio audio__mbira">
    <source src="audio/mbira.mp3"> // track[1].url
</audio>
```

## Audio Play/Pause Function

Now that we have our HTML to which awe can add the colours and borders and icons etc etc we need to create a function that lets us play and pause the music when we click each button.
I created a function that takes 2 parameters, the first one is the key word that I used to name the `button`'s class and the `audio`'s id; the second one is our original `audioData` object:

```javascript
let count = 0;
const playPause = (song, object) => {
    
    let track = document.querySelector(`#${song}`);
    let button = document.querySelector(`.${song}`);

    if (count === 0) {
        count = 1;
        track.play();
        button.innerHTML = `{object.name}`;
    } 
    else {
        count = 0;
        track.pause();
        button.innerHTML = `${object.name}`;
    };
};
```

As an example,  the code inside calling `playPause('mbira', 'thumb piano')` would read as:

```javascript
let track = document.querySelector('#mbira');
let button = document.querySelector('.mbira');

    if (count === 0) {
        count = 1;
        track.play();
        button.innerHTML = 'thumb piano';
    } 
    else {
        count = 0;
        track.pause();
        button.innerHTML = 'thumb piano';
    };
```
The first time this function runs (when clicking the button to play) this part of the function runs:

```javascript
count = 1;
track.play();
button.innerHTML = 'thumb piano'; // pause icon inserted also
```
the second time (if you pause the song):
```javascript
count = 0;
track.pause();
button.innerHTML = 'thumb piano'; // play icon added
```

