Step 3 is still quite boring may mix it up by adding some interesting ball reflection on the paddle

                //Ball Collsion
                //Very simple collision with ball only uses rectangles
                if (top.Intersects(ball.LocationRect))
                {
                    //TODO Change angle based on location of collision or direction of paddle
                    ball.Direction.Y *= -1;
                    //Change angle based on paddle movement
                    if (this.Direction.X > 0)
                    {
                        ball.Direction.X += .5f;
                    }
                    if (this.Direction.X < 0)
                    {
                        ball.Direction.X -= .5f;
                    }
                    //Change anlge based on side of paddle
                    //First Third

                    if ((ball.Location.X > this.Location.X) && (ball.Location.X < this.Location.X + this.spriteTexture.Width / 3))
                    {
                        console.GameConsoleWrite("1st Third");
                        ball.Direction.X += .1f;
                    }
                    if ((ball.Location.X > this.Location.X + (this.spriteTexture.Width / 3)) && (ball.Location.X < this.Location.X + (this.spriteTexture.Width / 3) * 2))
                    {
                        console.GameConsoleWrite("2nd third");
                    }
                    if ((ball.Location.X > (this.Location.X + (this.spriteTexture.Width / 3) * 2)) && (ball.Location.X < this.Location.X + (this.spriteTexture.Width)))
                    {
                        console.GameConsoleWrite("3rd third");
                        ball.Direction.X -= .1f;
                    }
                    console.GameConsoleWrite("Paddle collision ballLoc:" + ball.Location + " paddleLoc:" + this.Location.ToString());


