```haxe
import mtasa.shared.MTA.*;
import mtasa.shared.*;
import mtasa.server.*;

@:native("_G")
@:keep
extern class Globals{
  public static var db:Dynamic;
}

class DBConnection{
  var connection: Connection;
  var last_insert: Int;
  var num_affected_rows: Int;
  public function new(host: String, user: String, pass: String, db: String, port: UInt){
    this.connection=Connection.create("mysql", 'dbname=' + db + ';host=' + host, user, pass, "share=1");
    if(isElement(this.connection)){
      outputDebugString("Connected successfully!");
    }
    else
    {
      outputDebugString("Error");
    }
  };
  public function getQuery(query: String, ?args:Array<Dynamic>): Dynamic{
    var handle=this.connection.query(query, lua.TableTools.unpack(Utilities.arrayToLuaTable(args)));
    var res=handle.poll(-1);
    handle.free();
    this.last_insert=res.last_insert_id;
    this.num_affected_rows=res.num_affected_rows;
    return res.result;
  }

  public function get(query: String, ?args:Array<Dynamic>): Dynamic{
    var handle=this.connection.query(query, lua.TableTools.unpack(Utilities.arrayToLuaTable(args)));
    var res=handle.poll(50);
    handle.free();
    return res.result[1];
  }

  public function getValue(query: String, ?args:Array<Dynamic>): Dynamic{
    var handle=this.connection.query(query, lua.TableTools.unpack(Utilities.arrayToLuaTable(args)));
    var res=handle.poll(50);
    handle.free();
    return res.result[1].value;
  }

  public function exec(query: String, ?args:Array<Dynamic>): Bool{
    this.connection.exec(query, lua.TableTools.unpack(Utilities.arrayToLuaTable(args)));
    return true;
  }

  public function prepare(sqlString: String, ?args:Array<Dynamic>): String{
    return this.connection.prepareString(sqlString,lua.TableTools.unpack(Utilities.arrayToLuaTable(args)));
  }
}

class DB{
  @:expose
  public static function getQuery(query: String, ?args:Array<Dynamic>): Dynamic{
    return Globals.db.getQuery(query, args);
  }
  @:expose
  public static function get(query: String, ?args:Array<Dynamic>): Dynamic{
    return Globals.db.get(query, args);
  }
  @:expose
  public static function getValue(query: String, ?args:Array<Dynamic>): Dynamic{
    return Globals.db.getValue(query, args);
  }
  @:expose
  public static function exec(query: String, ?args:Array<Dynamic>): Dynamic{
    return Globals.db.exec(query, args);
  }
  @:expose
  public static function prepare(query: String, ?args:Array<Dynamic>): Dynamic{
    return Globals.db.prepare(query, args);
  }
}
class Server {
  public static function main() {
      Globals.db=new DBConnection("ip address","login","password","database",3306);
      new InitExports();
  }
}
```
And add `<export function="c" type="server"/>`
example usage from other script if database script is `DB`
```haxe
class Globals{
  public static function getQuery(query: String, ?args:Array<Dynamic>): Dynamic{
    var r=Resource.getFromName("DB").call("c","DB","getQuery",query,args);
    return r.arg1;
  }
}
class Server {
  public static function main() {
    iprint(Globals.getQuery("select now()"));
  }
}
```