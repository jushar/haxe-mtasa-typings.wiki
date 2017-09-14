## How handle function which return multi values.

```haxe
import mtasa.server.*;
import mtasa.shared.*;
import mtasa.server.MTA.*;

class Main {
    public static function main() {
        var thePlayer=getRandomPlayer();
        var myColor=thePlayer.getNametagColor();
        var red=myColor.r;
        var green=myColor.g;
        var blue=myColor.b;
        var alpha=myColor.a;
    }
}
```
Generated code ( part ):
```lua
Main.new = {}
Main.main = function() 
  local thePlayer = _G.getRandomPlayer();
  local _hx_1_myColor_r, _hx_1_myColor_g, _hx_1_myColor_b, _hx_1_myColor_a = thePlayer:getNametagColor();
  local red = _hx_1_myColor_r;
  local green = _hx_1_myColor_g;
  local blue = _hx_1_myColor_b;
  local alpha = _hx_1_myColor_a;
end
```