# CSS

### Want to try some fancy css gradients? Add this to the .window class
```
  border: 0.5rem solid #18181A;
  background: rgb(2,0,36);
  background: radial-gradient(circle, rgba(2,0,36,1) 0%, rgba(29,29,75,1) 71%, rgba(0,0,0,1) 100%);

```

# JavaScript

```
var answers = ['Yes','No', 'Maybe', 'IDK', 'Can you repeat<br>the<br>question<br>?'];

function askQuestion() {
  console.log('abracadabra');
  var rando = Math.floor(Math.random()*5)
  console.log(rando);
  console.log(answers[rando]);
  var answerPara = document.getElementById('the-answer');
  answerPara.innerHTML = answers[rando];
}

function reset() {
  console.log('reset');
  document.getElementById('the-answer').innerHTML = 'Try Me';
}
```