Html setup dribble here

window onload {
load canvas from id game canvas from the html
context is 2d

event listeners for key up and key down

mainloop interval is 1000 / 60 (60fps)

for each new pipe run the pipe function pipeHeight

    //Inputs
    const SPACE_KEY = 32;
    var spaceKeyPressed = false;

    // Player Variables
    var players = [];
    var playerTotal = 1;
    var gravity = 0.25;
    var jump = false;
    var jHeight = -4.6;
    var ppY = 0;
    var ppW = 0;
    var ppH = 0;

    // Pipe Variables
    var pipes = [];
    var pipeTotal = 1;
    // Set up Variables
    var setUp = true;
    var setUpPipe = true;

    //Game Variables
    var gameOver = false;
    var score = 0;
    var difficulty = '';
    var name = '';
    var difSpeed = 0;

while name is "" set name variable to propmt 'what is your name?'

while difficulty is not easy or hard set difficulty to prompt 'what difficulty would u like?'
convert difficulty to lowercase

if difficulty is easy set pipe speed to -3 or if it is hard set to-5

mainLoop
drawsprite for background image

if gameover run function dead

if setup run function settingup and set setup to false

if player length greater than 0
for each player
run player functions {
drawplayer
pjump
pfall
pmove
updateyPos
deathreset
}

if pipe length greater than 0
for each pipe
run player functions {
drawpipe
pipemove
pipehit
scoreadd
}


if setuppipe
run pipe function pipeheight
turn setippipe to false

draw score text



function load image assets
player.png
backgorund.png
pipe.png
pipeb.png
return imgs

function colorrect

function drawsprite

function drawtext

function keypressed
spacekeypressed = true
jump = true

function keyreleased
spacekeypressed = false
jump = false

function make player
pwidth = 30
pheight = 30
pxpos = canvas.width / 3
pypos = ppy
pyspeed = 0
pcolor = brown

var p = new Player
player.push(p)

function make pipe
pipewidth = 70
pipeheight = 200
pipexpos = 0
pipeypos = 0
pipegap = 90
pipebottom = pipeypos + pipeheight + pipegap
pipexspeed = difspeed

var pipe = new pipe
pipes.push(pipe)

function settingup
if no player
make player
if no pipe
make pipe

function dead
delete player and pipe

prompt ' hello your score was + score + on +difficulty + difficulty'

score = 0

if gameover spacekey pressed
gameover = false
ppy = canvas height / 3 * 2
setuppipe = true
makepipe
makeplayer



class pipe{
    constructor(x, y, bY, w, h, c, xSpeed, gap) {
        this.x = x;
        this.y = y;
        this.bY = bY;
        this.w = w;
        this.h = h;
        this.c = c;
        this.xSpeed = xSpeed;
        this.gap = gap;

  function  drawPipe
        canvasContext.fillStyle = this.c;
        canvasContext.fillRect(this.x, this.y, this.w, this.h);
        canvasContext.fillRect(this.x, this.bY, this.w, canvas.height - this.gap - this.y);
        
        canvasContext.drawImage(imgs.pipe, 0, 0, 201, 204, this.x - 6, this.y, this.w + 12, this.h + 6);
        
        canvasContext.drawImage(imgs.pipeb, 0, 0, 201, 204, this.x - 12, this.bY - 12, this.w + 24  , canvas.height - this.gap - this.y);

  function  pipeMove
        this.x += this.xSpeed;

        if (this.x < 0 - this.w) {
            pipes.pop();
            setUpPipe = true;
            for (i = 0; i < pipeTotal; i++) {
                makePipe();

   function pipeHit
        if (ppY < this.h && canvas.width / 3 + ppW > this.x && canvas.width / 3 < this.x + this.w || ppY + ppW > this.bY && canvas.width / 3 + ppW > this.x && canvas.width / 3 < this.x + this.w) {
            gameOver = true;
            this.c = 'red';
        } else {
            this.c = 'green';

function     scoreAdd
        if (this.x + this.w > canvas.width / 3 && this.w + this.x < canvas.width / 3 + 3) {
            score = score + 1;
            console.log(score);

function    pipeHeight
this.h = Math.floor((Math.random() * 200) + 150);
        this.bY = this.h + this.gap;




class Player {
    constructor(x, y, w, h, c, ySpeed)
        this.x = x;
        this.y = y;
        this.w = w;
        this.h = h;
        this.c = c;
        this.ySpeed = ySpeed;

   function drawPlayer
        canvasContext.drawImage(imgs.player, 0, 60, 200, 200, this.x, this.y , this.w + 5, this.h + 15);

   function pFall
        this.ySpeed += gravity;
        if (this.y > canvas.height) {
            gameOver = true;

   function pMove

        this.y += this.ySpeed;

   function pJump
        if (jump && this.y > 0 + this.h) 
            this.ySpeed = jHeight;
            jump = false;

   function updateYpos
        ppY = this.y;
        ppW = this.w;
        ppH = this.h;
    
   function deathResetP
        if(gameOver){
            this.ySpeed = 0;
            this.y = 0;
