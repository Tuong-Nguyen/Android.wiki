Global data that are shared between objects (such as: Activity - BroadcastReceiver - Service ...) can be put in Application instance.

### Define Application context

1. Create a class which extends Appliation class
1. Add properties into this class for storing shared data.

```java
public class GlobaVariables extends Application{
   private string text;
   public string getText(){
      return this.text;
   }

   public void setText(string text){
      this.text = text;
   }
}
```

### Access application context

In classes where we want to access the shared data:

```java
   text = (GlobalVariables) getApplicationContext().getText();
```

