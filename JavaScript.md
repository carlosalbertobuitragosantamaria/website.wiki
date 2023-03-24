This site has two interactive elements:
* A music sections with four buttons that play music samples from recordings I made at home of myself playing various musical instruments.
* A Q&A section where the answer is shown when the you click on each question.

## Audio Section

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

## Play/Pause Function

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
        button.innerHTML = `${object.name}`;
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

## Button Click

Having our function ready, we can then add an event listener for each button and run that function on click:

```javascript
const buttons = document.querySelectorAll('.mbira, .guitar, .chant, .cretan');

buttons.forEach(button => {
    button.addEventListener('click', () => {
        let data = button.classList.value;
        playPause(data, audioData[data]);
    });
});
```
I assigned the button's class (e.g. mbira) to a variable `data`. so the function would run with 
`playPause('mbira', audioData['mbira'])` as the arguments of this example.

The last thing we need to do is to reset button when the track ends, but instead of doing it one at a time, we'll do it all together:
```javascript
const allAudio = document.querySelectorAll('#mbira, #guitar, #chant, #cretan');

allAudio.forEach(track => {
    track.addEventListener('ended', () => {
        count = 0;
        let trackName = track.classList.value.split(' ')[1].substring(7);
        let trackButton = document.querySelector(`.${trackName}`);
        trackButton.innerHTML = `${audioData[`${trackName}`].name}`
    });
});
```
Please allow me to explain this piece of code that hurts my brain when I read it:

`track.classList.value.split(' ')[1].substring(7)`

Using our same example:

* `track.classList.value` returns the string: `audio audio__mbira`
* `.split(' ')` returns an array: `['audio', 'audio__mbira']`
* `[1]` returns a string (the 2nd item): `audio__mbira`
* `.substring(7)` returns: `mbira` :nail_care:

The reason why is because we need that keyword and we're taking it from the `<audio class='audio audio__mbira'>` and we need it so we can change the button's icon. That's all. Very important though.

## Q&A Section
This section is fairly straight forward:
* A button that contains the question
* Upon click the answer is shown.

First when select the buttons from within the HTML, and that's easy, since they all answers share the same class values.

```javascript
const codingQuestions = [...document.querySelectorAll('.coding__question')];
```

Then each time we click a button, the corresponding answer shows/hides:

```javascript
codingQuestions.forEach(question => {
    const questionClass = question.classList.value.split(' ').splice(1).toString();
    const answer = document.querySelector(`.${questionClass} + p`);

    question.addEventListener('click', () => {
        answer.classList.toggle('coding__answer_show');
    });
});
```
`questionClass` is the class value of the clicked button:

* `question.classList.value = coding__question coding__q1`
* `.split()` method returns an array: `["coding__question","coding__q1"]`
* `.splice(1)` returns `["coding__q1"]`
* `.toString()` converts it into a string: `coding__q1`

So now we have the class that is unique to each question we  can say: show the paragraph that is immediately after this button:  `"questionClass + p"` and add the class `"show"`.

the CSS for the answers is very straight forward:

```css

.coding__answer {
  display: none;
}

.coding__answer_show {
  display: initial;
}
```






