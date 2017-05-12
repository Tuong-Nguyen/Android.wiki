# Creating a Dialog Fragment
- **Create a class DialogExample is extended by DialogFragment**

```java
public class DialogExample extends DialogFragment{
}
``` 

- **Creating a AlertDialog in the onCreateDialog() callback method**
```java
public class DialogExample extends DialogFragment{
      public DialogExample() {
    }
 @Override 
  public Dialog onCreateDialog(Bundle savedInstanceState) {        
  
  // 1. Instantiate an AlertDialog.Builder with its constructor        
  AlertDialog.Builder builder = new AlertDialog.Builder(getActivity());
        
  // 2. Chain together various setter methods to set the dialog characteristics      
  builder.setMessage(R.string.dialog_message).setTitle(R.string.dialog_title);
       
 // 2.1. Add the buttons
  builder.setPositiveButton(R.string.accept, new DialogInterface.OnClickListener() {         
         public void onClick(DialogInterface dialog, int id) {
                // User clicked OK button
            }
        });
        builder.setNegativeButton(R.string.cancel, new DialogInterface.OnClickListener() {
            public void onClick(DialogInterface dialog, int id) {
                // User cancelled the dialog
            }
        });
        // 3. Get the AlertDialog from create()
        AlertDialog dialog = builder.create();
        return dialog;
    }
}
```
- **MainActivity is extended by FragmentActivity and call FragmentManager to show this Dialog**

```java
 public class MainActivity extends FragmentActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
       }
       //.....
        FragmentManager manager = getSupportFragmentManager();

        DialogExample dialogFragment = new DialogExample();

        dialogFragment.show(manager, "myfragment");

}
```
# Passing Data
## Custom View
 - **An example fragment XML file in res/layout/dialog_fragment_passing_data.xml**
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/edit_name"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="center"
    android:orientation="vertical"  >
    <TextView
        android:id="@+id/lbl_your_name"
        android:text="Your name"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />
    <EditText
        android:id="@+id/txt_your_name"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:inputType="text"
        android:imeOptions="actionDone" />
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/btnDone"
        android:text="Done"/>

</LinearLayout>
```
## Passing Data from Activity to Fragment
  - **Defining the fragment itself extending from the support version of dialog fragment.**
**It can get information from MainActivity by parameter and put them in Bundle.**
``` java
public class DialogFragmentPassingData extends DialogFragment {

    private EditText etName;
    private Button btnDone;

    public DialogFragmentPassingData() {
    }
   
    public static DialogFragmentPassingData newInstance(String title) {
        DialogFragmentPassingData frag = new DialogFragmentPassingData();
        Bundle args = new Bundle();
        args.putString("title", title);
        frag.setArguments(args);
        return frag;
    }
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        return inflater.inflate(R.layout.dialog_fragment_passing_data, container);
    }
    @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        // Get field from view
        etName = (EditText) view.findViewById(R.id.txt_your_name);
        btnDone = (Button) view.findViewById(R.id.btnDone);
        // Fetch arguments from bundle and set title
        String title = getArguments().getString("title", "Enter Name");
        getDialog().setTitle(title);
    }
}
```
 - **Showing the dialog in an Activity extending AppCompatActivity:**
``` java
public class MainActivity extends AppCompatActivity {
    public Button btn;
    public EditText mName;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        btn = (Button) findViewById(R.id.btn);
        mName = (EditText) findViewById(R.id.name);

        btn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showEditDialog();
            }
        });

    }
    private void showEditDialog() {

        FragmentManager fm = getSupportFragmentManager();

        DialogFragmentPassingData editNameDialogFragment = DialogFragmentPassingData.newInstance(mName.getText().toString());

        editNameDialogFragment.show(fm, "fragment_edit_name");
    }
}
```
**Note:** For this to work properly make sure that all the fragment related items (FragmentDialog) are from the _android.support.v4.app_ namespace.

## Passing Data from Fragment to Activity

- **Define an interface with methods that can be invoked to pass data result to the activity**
``` java
public interface PassingDataListener {
    void onFinishEditDialog(String inputText);
}
```
- **Setup a view event which invokes the custom listener passing data through the method**
``` java
public class DialogFragmentPassingData extends DialogFragment {
     ...
    @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        ....
        btnDone.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                PassingDataListener listener = (PassingDataListener) getActivity();
                listener.onFinishEditDialog(etName.getText().toString());
                dismiss();
            }
        });
    }
}
```
- **Implement the interface in the Activity defining behavior for when the event is triggered**
``` java
public class MainActivity extends AppCompatActivity implements PassingDataListener {
    ...
    @Override
    public void onFinishEditDialog(String inputText) {
        mName.setText(inputText);
    }
}
```