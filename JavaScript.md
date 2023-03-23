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
This object was then  transformed into an array for easy access:
```javascript
const audioDataArray = Object.entries(audioData);
```
Then I inserted the HTML for each of the tracks I wanted to play:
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