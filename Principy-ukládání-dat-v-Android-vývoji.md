
# 1. SharedPreferences
SharedPreferences se používají pro ukládání jednoduchých klíč-hodnota párů, které jsou ideální pro ukládání nastavení aplikace nebo uživatelských preferencí.

Použití: Ukládání jednoduchých dat (např. uživatelské preference, stav přepínačů).
Formát: XML.
Dostupnost: Data jsou dostupná v rámci celé aplikace, ale pouze v té aplikaci (jsou uložena interně).
Výhody: Jednoduché použití pro malé množství dat

```
// Uložení hodnoty do SharedPreferences
SharedPreferences sharedPreferences = getSharedPreferences("MyPrefs", MODE_PRIVATE);
SharedPreferences.Editor editor = sharedPreferences.edit();
editor.putString("username", "vojtech");
editor.apply();

// Načtení hodnoty ze SharedPreferences
SharedPreferences sharedPreferences = getSharedPreferences("MyPrefs", MODE_PRIVATE);
String username = sharedPreferences.getString("username", "default_value");
```

# 2. Internal Storage
Internal Storage slouží k ukládání souborů přímo do interní paměti zařízení. Tyto soubory jsou přístupné pouze aplikaci, která je vytvořila.

Použití: Ukládání citlivých dat nebo souborů, které by neměly být sdíleny.
Dostupnost: Soukromé pro aplikaci.
Výhody: Bezpečné a dostupné pouze aplikaci.

```
String filename = "myfile";
String fileContents = "Hello, World!";
FileOutputStream fos = openFileOutput(filename, Context.MODE_PRIVATE);
fos.write(fileContents.getBytes());
fos.close();
```

# 3. External Storage
External Storage umožňuje ukládání dat do externí paměti (např. SD karta), která může být sdílená mezi aplikacemi nebo dostupná uživateli.

Použití: Ukládání velkých souborů, které mohou být sdíleny mezi aplikacemi nebo s uživateli.
Dostupnost: Může být přístupné i jiným aplikacím nebo uživateli.
Výhody: Vhodné pro ukládání velkých souborů.

```
File file = new File(getExternalFilesDir(null), "myfile.txt");
FileOutputStream fos = new FileOutputStream(file);
fos.write("Hello, World!".getBytes());
fos.close();
```

# 4. SQLite
SQLite je vestavěná databáze pro Android, která umožňuje ukládání strukturovaných dat v tabulkách.

Použití: Ukládání velkého množství strukturovaných dat.
Výhody: Flexibilní a efektivní, vhodné pro složité dotazy a relační data.

```
public class MyDatabaseHelper extends SQLiteOpenHelper {
    private static final String DATABASE_NAME = "mydatabase.db";
    private static final int DATABASE_VERSION = 1;

    public MyDatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE my_table (id INTEGER PRIMARY KEY, name TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS my_table");
        onCreate(db);
    }
}
```

# 5. Room Database
Room je abstrakce nad SQLite, která usnadňuje práci s databázemi a poskytuje výkonné nástroje pro manipulaci s daty.

Použití: Moderní způsob práce s relačními databázemi.
Výhody: Usnadňuje přístup k SQLite s využitím objektového přístupu a datových entit.

```
@Entity
public class User {
    @PrimaryKey
    public int id;

    public String name;
}

@Dao
public interface UserDao {
    @Insert
    void insert(User user);

    @Query("SELECT * FROM user WHERE id = :id")
    User getUserById(int id);
}

@Database(entities = {User.class}, version = 1)
public abstract class AppDatabase extends RoomDatabase {
    public abstract UserDao userDao();
}
```

# 6. Content Providers
Content Providers umožňují sdílení dat mezi aplikacemi. Poskytují standardizovaný přístup k datům.

Použití: Sdílení dat mezi aplikacemi.
Výhody: Umožňuje ostatním aplikacím přistupovat k datům.

```
// Získání kontaktů přes ContentProvider
Cursor cursor = getContentResolver().query(ContactsContract.Contacts.CONTENT_URI, null, null, null, null);
if (cursor.moveToFirst()) {
    do {
        String name = cursor.getString(cursor.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME));
        // Zpracování dat
    } while (cursor.moveToNext());
}
cursor.close();
```

# 7. DataStore
DataStore je moderní alternativa k SharedPreferences založená na protokolu Kotlin Coroutines nebo Flow, která poskytuje efektivnější ukládání klíč-hodnota párů.

Použití: Ukládání nastavení nebo malého množství dat.
Výhody: Efektivnější a bezpečnější než SharedPreferences.

```
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")

suspend fun savePreference(context: Context, key: String, value: String) {
    val dataStoreKey = stringPreferencesKey(key)
    context.dataStore.edit { preferences ->
        preferences[dataStoreKey] = value
    }
}
```

# 8. Cloud-based Storage
Cloudové úložiště, jako Firebase nebo AWS, umožňuje ukládání dat na serverech, což je vhodné pro synchronizaci dat mezi zařízeními nebo přístup k datům z různých míst.

Použití: Ukládání dat, která je třeba sdílet mezi zařízeními nebo synchronizovat.
Výhody: Umožňuje vzdálený přístup k datům a jejich synchronizaci.

```
// Příklad Firebase úložiště
FirebaseDatabase database = FirebaseDatabase.getInstance();
DatabaseReference myRef = database.getReference("message");

myRef.setValue("Hello, World!");
```