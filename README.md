ARCTIC DRIVE VR - v0.1.8
========================

<img width="1658" height="949" alt="Arctic Drive" src="https://github.com/user-attachments/assets/cf89614b-a66a-4402-b110-afd88452a3f0" />



CONTROLS (gameplay - the VR controllers are a gamepad for the game, its own gamepad layout)
-
  Left stick ............. walk (where you look) / steer
  
  Right stick left/right . turn (snap; smooth in the config)
  
  LEFT GRIP HELD ......... left stick = D-pad (up = headlamp, left = tab, right = item info, down = ping)
                           right stick = the game's own right stick
                           
  Left grip tapped ....... LB (previous item / shift down)
  
  Right grip = RB (next item / shift up)
  
  Right trigger .......... RT (interact / drive)
  
  Left trigger = LT (second interact / brake)
  
  A = jump / handbrake 
  
  B = drop / exit vehicle / back
  
  X = interact
  
  Y tapped = Y (second interact) 
  
  Y HELD 0.6 s = laser on / off
  
  X + Y = Start (pause)
  
  Left grip + Y = Back (switch camera in a vehicle)
  
  Left stick click = sprint    Right stick click = crouch
  
  Both stick clicks = re-centre (hold 1.2 s = VR settings menu)
  
  Menus: both sticks + buttons work like a gamepad.

  - On foot the player looks where you look: you walk where you look.
  - Interacting / picking up goes where the RIGHT controller points (the laser; the dot turns green over something).
  - The player's arms follow your controllers (the game's own arm IK). In a vehicle seat the game keeps the hands on
    the wheel ([Arms] ArmsFollowWhileSeated to change).
  - In a vehicle you turn with the vehicle and look around with your head.
  - HUD on your hands: health / status and the compass by your LEFT hand, the objective and the item slots by your
    RIGHT hand ([HUD] section: places, sizes). Pings stand in the 3D world.
  - Menus: the game's gamepad cursor (left stick moves it, A clicks).
  - Held items sit in your RIGHT hand and are used where it points ([Arms] HeldItemHand = Left to swap).
  - In a vehicle the game's driving buttons apply: interact (keys, radio...) = X, RT = gas, LT = brake.

Settings: the VR settings menu (hold both stick clicks 1.2 s) has every setting; or BepInEx\config\arcticdrive.vr.cfg. Every button can be changed
in [Controls.Pad].
If the hands sit turned wrong on the controllers: [Arms] HandRotation (or the VR settings menu, "hand turn").
If the headset stays black: set [General] DrawEyesInSameFrame = false.

Issues
-
* hand break: Hold A with door opene exit car (B) or just exit car pouint at hand break Hold LG+RT move right stick back
* craft table point at yellow DOT press X get close

Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.
