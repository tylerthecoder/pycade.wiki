Starting your first game is very easy, you either make a new file or folder under the `games` folder. Starting out you should just make a file


Name you file `[Your Game].py`. Make sure someone else doesn't already have a game name that!

A basic game is structured like this

```python
from games.game import PycadeGame

class MyGame(PycadeGame):

  def getName(self):
    return "MyGame"

  def update(self):
    return True

  def draw(self):
    self.drawText("Welcome to My Game", Vector(0, 0))

```



