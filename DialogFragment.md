# Creating a Dialog Fragment
- **Create a class DialogExample is extended by DialogFragment**

```java
public class DialogExample extends DialogFragment{
}
``` 

- **Creating a AlertDialog in the onCreateDialog() callback method**

`public class DialogExample extends DialogFragment{`

     ` public DialogExample() {`

    `}`

 `@Override`
    
  `public Dialog onCreateDialog(Bundle savedInstanceState) {`
        
  // 1. Instantiate an AlertDialog.Builder with its constructor
        
 ` AlertDialog.Builder builder = new AlertDialog.Builder(getActivity());`
        
  // 2. Chain together various setter methods to set the dialog characteristics
        
  `builder.setMessage(R.string.dialog_message).setTitle(R.string.dialog_title);`
        
 // 2.1. Add the buttons
        
  `builder.setPositiveButton(R.string.accept, new DialogInterface.OnClickListener() {`
          
         `public void onClick(DialogInterface dialog, int id) {`

                `// User clicked OK button`

            `}`

        `});`

       ` builder.setNegativeButton(R.string.cancel, new DialogInterface.OnClickListener() {`

            `public void onClick(DialogInterface dialog, int id) {`

                `// User cancelled the dialog`

            `}`

        `});`

        // 3. Get the AlertDialog from create()

       ` AlertDialog dialog = builder.create();`

        `return dialog;`

    `}`

`}`

- **MainActivity is extended by FragmentActivity and call FragmentManager to show this Dialog**

`public class MainActivity extends FragmentActivity {`

    `@Override`

    `protected void onCreate(Bundle savedInstanceState) {`

        `super.onCreate(savedInstanceState);`

        `setContentView(R.layout.activity_main);`

       `}`

     `.....`

        `FragmentManager manager = getSupportFragmentManager();`

        `DialogExample dialogFragment = new DialogExample();`

        `dialogFragment.show(manager, "myfragment");`

`}`

