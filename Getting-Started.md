Starting your first game is very easy. Only prerequisite is to have python3 installed. 

To download and get running first clone the repo
`git clone git@github.com:tylerthecoder/pycade.git`

Then go into the directory and all the python libraries
`cd pycade && pip install -r requirements.txt`

Make a new file in the `games` folder called `MyGame.py`.
`touch games/MyGame.py`

This whole engine is built on top of pygame [docs](https://www.pygame.org/docs/). I've made a wrapper class called `PycadeGame` that you can extend that has simpler functions that call pygame functions under the hood. If you need to do more complicated things you might need to use pygame directly. 

A basic game is structured like this

```python
from games.game import PycadeGame

class MyGame(PycadeGame):
  @staticMethod
  def getName(self):
    return "MyGame"

  def start(self):
    self.textPos = Vector(0,0)

  def update(self):
    self.textPos = self.textPos.addY(.1)
    return True

  def draw(self):
    self.drawText("Welcome to My Game", self.textPos)

```



Here you are making python class called `MyGame` and and implimenting 3 important methods
- The `getName` method just returns the name of your app. The app uses this to display your games name on the game picker screen
- The `start` method is called at the very beginning of your game and is only called once. This is where you would initialize variables and load images. 
- The `update` method is called at most 30 times a second. It is where you would put your game logic. (Moving people around, checking collisions, etc...). If the function returns true that means something changed and the game should be redrawn. If the function returns False the screen will not be updated
- The `draw` method actually draws your game to the screen. All you should do here is draw; Don't update variables or do complicated logic.


If you want to register your game and have it show up on the menu screen, then you need to add the game to `gameHolder.py` file. Go to that file and import your game and add it to the array. 

To run your game run `python main.py` in the terminal. 

The screen should pop up and you should be able to navigate around using your keyboard and press space to select your game. When you game is ran you should see `Welcome to my Game` printed on the screen and it should slowly be moving downwards. Congratulations, you've made your first game! 

Check out the other games in the `games` folder for example of how to code certain things or for ideas!


