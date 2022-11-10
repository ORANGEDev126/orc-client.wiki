Welcome to the orc-client wiki!


To-Do for pushbell
* land
* * batch floor tile in scene //
* * set bounding box to prevent object from exiting outward
* * match axis to server axis and adjust camera -> xz axis //
* object
* * adjust camera to show as 3D //
* * substitute projectile object to 3D object / set sphere object //
* * set character by market asset to show rotation and attack motion//
* * * learn animator controller//
* * * make animator controller to control idle, move, attack, defence action/ just idle, move, attack  //
* * play animation for attack and hit(knock back) + launch projectile animation / just attack //
* * improve attack logic //
* * * when character is hit, smoothdamp cant get correct point
* * improve moving logic//
* * * Mathf.SmoothStep//
* * * change coroutine to character update loop// maintain this spec 
* * implement defence action
* * * Add defence button on right joystick//
* * * * bug) after sending defence request, my character is blocked for moving, attacking. -> not receive response // (Update protobuf in cloud server)
* * * add defence action in character animator //
* ui
* * show hp bar on character
* * * https://forum.unity.com/threads/2d-ui-healthbar-follow-player.708962/
* * * details
* * * * show canvas hp ui
* * * * adjust ui position on character head position
* * * * get hp infomation from character object and match it in hp ui
* resource
* * arrange resource hierachy
* research
* * improve effeciency for animator, mecanim
* * about Monobehaviour class