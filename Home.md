
# Welcome to the ListView wiki!
## Data => Adapter => UI


    public class MainActivity extends ActionBarActivity {
    static String LOG_TAG="MARK987";
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        String[] items = new String[]{"AAA", "BBB", "CCC"};
        ArrayAdapter<String> adapter = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_1, items);
        ListView listView = (ListView) findViewById(R.id.listView);
        listView.setAdapter(adapter);
        // React to user clicks on item

        listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
                TextView textView=(TextView)view.findViewById(android.R.id.text1);
                Log.d(LOG_TAG,"onItemClick => "+textView.getText());
             }
        });



    }
