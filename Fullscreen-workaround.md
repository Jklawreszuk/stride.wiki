Following code allows to resize correctly window (OPENGL):

```
 if (Input.Keyboard.IsKeyDown(Keys.F))
            {
                if (Game.Window.IsFullscreen)
                {
                    Game.Window.Visible = false;
                    Game.Window.IsFullscreen = false;
                    Game.Window.Visible = true;
                    Game.Window.Position = new Int2(0, 0);                    
                    Game.Window.SetSize(new Int2(1280, 720));
                }
                else
                {
                    Game.Window.SetSize(new Int2(1920, 1080));
                    Game.Window.PreferredFullscreenSize = new Int2(1920, 1080);
                    Game.Window.IsFullscreen = true;
                }
            }
```