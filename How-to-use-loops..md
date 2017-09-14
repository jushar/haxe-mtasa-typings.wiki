```haxe
import mtasa.server.*;
import mtasa.shared.*;
import mtasa.server.MTA.*;

class Main {
    public static function main() {
        var scripts=Resource.getAll();
        lua.PairTools.ipairsEach(scripts, function(i, p){
          outputDebugString("Index: "+p+", Resource name: "+p.getName());
        });
    }
}
```
generated code in lua ( part )
```lua
Main.main = function() 
  local scripts= Resource.getAll();
  lua.PairTools.ipairsEach(scripts,function(i,p) 
    _G.outputDebugString("Index: " .. Std.string(p) .. ", Resource name: " .. p:getName());
  end);
end
```