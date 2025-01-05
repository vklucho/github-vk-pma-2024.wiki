# Upravení souboru AndroidManifest.xml:
Přidej následující kód do souboru AndroidManifest.xml:

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.MotivacniAplikace"
        tools:targetApi="31">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".QuotesActivity"
            android:exported="true">
        </activity>

        <activity
            android:name=".FavoritesActivity"
            android:exported="true">
        </activity>

        <receiver
            android:name=".NotificationWorker"
            android:enabled="true"
            android:exported="false" />

    </application>

    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
</manifest>
```

# Upravení souboru build.gradle (Module: app):
Přidej následující kód do souboru build.gradle:

```
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    id("com.google.devtools.ksp") version "1.9.10-1.0.13"
}

android {
    namespace = "com.example.motivacniaplikace"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.motivacniaplikace"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        multiDexEnabled = true
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = "1.8"
    }
}

dependencies {
    implementation ("androidx.work:work-runtime:2.8.1")
    implementation ("androidx.multidex:multidex:2.0.1")
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity)
    implementation(libs.androidx.constraintlayout)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)

    val roomVersion = "2.6.1"
    val lifecycleVersion = "2.6.1"
    val coreKtxVersion = "1.12.0"

    implementation("androidx.room:room-runtime:$roomVersion")
    ksp("androidx.room:room-compiler:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:$lifecycleVersion")
    implementation("androidx.lifecycle:lifecycle-livedata-ktx:$lifecycleVersion")
    implementation("androidx.core:core-ktx:$coreKtxVersion")
    implementation ("androidx.recyclerview:recyclerview:1.2.1")
}
```

# Vytvoření základní stránky s tlačítkem:
Vytvoření souboru activity_main.xml:
Vlož tento kód do souboru activity_main.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp"
    android:background="@color/background">

    <TextView
        android:id="@+id/tvQuoteOfTheDay"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Citát dne:"
        android:textColor="@color/text_black"
        android:background="@drawable/rounded_quote"
        android:textSize="18sp"
        android:padding="16dp"
        android:layout_marginBottom="24dp"
        android:textAlignment="center" />

    <Button
        android:id="@+id/btnShowQuotes"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:backgroundTint="@color/btn_cta"
        android:textColor="@color/text_white"
        android:padding="12dp"
        android:layout_marginTop="16dp"
        android:text="Ukázat náhodné citáty" />

    <Button
        android:id="@+id/btnShowFavorites"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:backgroundTint="@color/btn_other"
        android:textColor="@color/text_black"
        android:padding="12dp"
        android:layout_marginTop="16dp"
        android:text="Zobrazit oblíbené citáty" />
    <Button
        android:id="@+id/btnTestNotification"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Test Notifikace"
        android:backgroundTint="@color/btn_other"
        android:textColor="@color/text_black"
        android:padding="12dp"
        android:layout_marginTop="16dp"
        android:layout_gravity="center_horizontal" />

</LinearLayout>
```

# Vytvoření souboru MainActivity.kt:
Vlož následující kód do souboru MainActivity.kt:

```
package com.example.motivacniaplikace

import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.os.Build
import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import androidx.lifecycle.lifecycleScope
import androidx.work.OneTimeWorkRequest
import androidx.work.WorkManager
import androidx.work.PeriodicWorkRequest
import androidx.work.ExistingPeriodicWorkPolicy
import kotlinx.coroutines.launch
import java.util.concurrent.TimeUnit
import java.util.Calendar

class MainActivity : AppCompatActivity() {

    // Deklarace proměnných pro práci s citáty a uživatelským rozhraním
    private lateinit var quoteDao: QuoteDao
    private lateinit var btnShowQuotes: Button
    private lateinit var tvQuoteOfTheDay: TextView
    private lateinit var btnShowFavorites: Button
    private lateinit var btnTestNotification: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Inicializace proměnných uživatelského rozhraní
        tvQuoteOfTheDay = findViewById(R.id.tvQuoteOfTheDay)
        btnShowQuotes = findViewById(R.id.btnShowQuotes)
        btnShowFavorites = findViewById(R.id.btnShowFavorites)
        btnTestNotification = findViewById(R.id.btnTestNotification)

        // Získání instance QuoteDao pro přístup k databázi citátů
        quoteDao = AppDatabase.getDatabase(this).quoteDao()

        // Inicializace citátů v databázi
        initializeQuotes()

        // Zobrazení citátu dne
        getQuoteOfTheDay()

        btnShowQuotes.setOnClickListener {
            val intent = Intent(this, QuotesActivity::class.java)
            startActivity(intent)
        }

        btnShowFavorites.setOnClickListener {
            val intent = Intent(this, FavoritesActivity::class.java)
            startActivity(intent)
        }

        btnTestNotification.setOnClickListener {
            scheduleTestNotification()
        }

        // Kontrola a žádost o oprávnění pro notifikace
        checkAndRequestNotificationPermission()

        // Naplánování denní notifikace na 10:00
        scheduleDailyNotification()
    }

    // Metoda pro naplánování jednorázové testovací notifikace
    private fun scheduleTestNotification() {
        val workRequest = OneTimeWorkRequest.Builder(NotificationWorker::class.java).build()
        WorkManager.getInstance(this).enqueue(workRequest)
    }

    // Metoda pro získání a zobrazení citátu dne
    private fun getQuoteOfTheDay() {
        lifecycleScope.launch {
            val sharedPreferences = getSharedPreferences("QuoteAppPrefs", Context.MODE_PRIVATE)
            val lastUpdateTime = sharedPreferences.getLong("lastUpdateTime", 0)
            val currentTime = System.currentTimeMillis()

            if (isSameDay(lastUpdateTime, currentTime)) {
                // Načtení citátu dne z SharedPreferences
                val quoteText = sharedPreferences.getString("quoteOfTheDay", "Žádný citát dne není k dispozici.")
                tvQuoteOfTheDay.text = quoteText
            } else {
                try {
                    val quote = quoteDao.getRandomQuote()
                    quote?.let {
                        // Uložení citátu dne a času aktualizace do SharedPreferences
                        sharedPreferences.edit()
                            .putString("quoteOfTheDay", it.text)
                            .putLong("lastUpdateTime", currentTime)
                            .apply()
                        tvQuoteOfTheDay.text = it.text
                    } ?: run {
                        tvQuoteOfTheDay.text = "Žádný citát dne není k dispozici."
                    }
                } catch (e: Exception) {
                    tvQuoteOfTheDay.text = "Nepodařilo se načíst citát dne."
                }
            }
        }
    }

    // Metoda pro kontrolu, zda jsou dva časové údaje ve stejný den
    private fun isSameDay(time1: Long, time2: Long): Boolean {
        val calendar1 = Calendar.getInstance().apply { timeInMillis = time1 }
        val calendar2 = Calendar.getInstance().apply { timeInMillis = time2 }
        return calendar1.get(Calendar.YEAR) == calendar2.get(Calendar.YEAR) &&
                calendar1.get(Calendar.DAY_OF_YEAR) == calendar2.get(Calendar.DAY_OF_YEAR)
    }

    // Metoda pro inicializaci citátů v databázi
    private fun initializeQuotes() {
        lifecycleScope.launch {
            val initialQuotes = listOf(
                Quote(text = "Věřte, že můžete a jste na půli cesty."),
                Quote(text = "Každý den je nová příležitost."),
                Quote(text = "Život je to, co z něj uděláte."),
                Quote(text = "Nikdy není pozdě být tím, kým jste mohli být."),
                Quote(text = "Nezáleží na tom, jak pomalu jdete, pokud nezastavíte."),
                Quote(text = "Každý okamžik je nový začátek."),
                Quote(text = "Nečekejte na příležitosti, vytvářejte je."),
                Quote(text = "Vaše omezení jsou jen ve vaší mysli."),
                Quote(text = "Nikdy se nevzdávejte svých snů."),
                Quote(text = "Úspěch je směs odvahy, úsilí a víry."),
                Quote(text = "Dnes je den, kdy začnete plnit své sny."),
                Quote(text = "Žijte každý den, jako by byl váš poslední."),
                Quote(text = "Dělejte to, co máte rádi, a nepracujte jediný den ve svém životě."),
                Quote(text = "Síla spočívá v odvaze jít dál."),
                Quote(text = "Nikdy nepodceňujte svou schopnost změnit svůj život."),
                Quote(text = "Jste schopni všeho, na co zaměříte svou mysl."),
                Quote(text = "Vaše budoucnost závisí na tom, co děláte dnes."),
                Quote(text = "Každý den je šance stát se lepší verzí sebe sama."),
                Quote(text = "Odvaha není nepřítomnost strachu, ale vítězství nad ním."),
                Quote(text = "Nevzdávejte se, každý úspěch začíná rozhodnutím to zkusit.")
            )

            initialQuotes.forEach { quoteDao.insertQuote(it) }
        }
    }

    // Metoda pro kontrolu a žádost o oprávnění pro notifikace
    private fun checkAndRequestNotificationPermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            val permission = "android.permission.POST_NOTIFICATIONS"
            if (ContextCompat.checkSelfPermission(
                    this,
                    permission
                ) != PackageManager.PERMISSION_GRANTED
            ) {
                ActivityCompat.requestPermissions(this, arrayOf(permission), 1001)
            }
        }
    }

    // Metoda pro naplánování denní notifikace
    private fun scheduleDailyNotification() {
        val workRequest =
            PeriodicWorkRequest.Builder(NotificationWorker::class.java, 1, TimeUnit.DAYS)
                .setInitialDelay(calculateInitialDelay(), TimeUnit.MILLISECONDS)
                .build()
        WorkManager.getInstance(this).enqueueUniquePeriodicWork(
            "DailyNotification",
            ExistingPeriodicWorkPolicy.REPLACE,
            workRequest
        )
    }

    // Metoda pro výpočet zpoždění do příštího spuštění notifikace (na 10:00)
    private fun calculateInitialDelay(): Long {
        val currentTime = System.currentTimeMillis()
        val nextTriggerTime = Calendar.getInstance().apply {
            if (get(Calendar.HOUR_OF_DAY) >= 10) {
                add(Calendar.DAY_OF_MONTH, 1)
            }
            set(Calendar.HOUR_OF_DAY, 10)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
        }.timeInMillis
        return nextTriggerTime - currentTime
    }
}
```

# Vytvoření souboru RecyclerViewAdapter.kt:
Vlož následující kód do souboru RecyclerViewAdapter.kt:

```
package com.example.motivacniaplikace

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.Button
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView

// Adapter pro RecyclerView zobrazující oblíbené citáty
class RecyclerViewAdapter(
    private val favoriteQuotes: List<Quote>,
    private val onFavoriteToggle: (Quote) -> Unit
) : RecyclerView.Adapter<RecyclerViewAdapter.RecyclerViewViewHolder>() {

    // ViewHolder třída pro RecyclerView položky
    class RecyclerViewViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val tvQuote: TextView = itemView.findViewById(R.id.tvQuote)
        val btnRemoveFavorite: Button = itemView.findViewById(R.id.btnRemoveFavorite)
    }

    // Metoda pro vytvoření nového ViewHolder
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerViewViewHolder {
        val itemView = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_favorite_quote, parent, false)
        return RecyclerViewViewHolder(itemView)
    }

    // Metoda pro vazbu dat k ViewHolder
    override fun onBindViewHolder(holder: RecyclerViewViewHolder, position: Int) {
        val quote = favoriteQuotes[position]
        holder.tvQuote.text = quote.text
        holder.btnRemoveFavorite.setOnClickListener {
            onFavoriteToggle(quote)
        }
    }

    // Metoda pro získání počtu položek v seznamu
    override fun getItemCount() = favoriteQuotes.size
}
```

# Vytvoření item_favorite_quote.xml:
Vytvoř nový soubor XML layoutu ve složce res/layout s názvem item_favorite_quote.xml a vlož následující kód:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="8dp"
    android:background="@drawable/rounded_quote"
    android:layout_marginBottom="8dp">

    <TextView
        android:id="@+id/tvQuote"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textColor="@color/text_black"
        android:background="@drawable/rounded_quote"
        android:textSize="18sp"
        android:padding="6dp"
        android:layout_marginBottom="6dp" />

    <Button
        android:id="@+id/btnRemoveFavorite"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:backgroundTint="@color/btn_cta"
        android:textColor="@color/text_white"
        android:padding="2dp"
        android:text="Odstranit" />
</LinearLayout>
```

# Další funkcionality:
Vytvoření souboru AppDatabase.kt:
Vlož následující kód do souboru AppDatabase.kt:

```
package com.example.motivacniaplikace

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

// Definice databáze Room s entitou Quote a verzí databáze 2
@Database(entities = [Quote::class], version = 2)
abstract class AppDatabase : RoomDatabase() {

    // Definuje DAO (Data Access Object) pro citáty
    abstract fun quoteDao(): QuoteDao

    // Kompanion objekt poskytující singleton instanci AppDatabase
    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        // Vrátí singleton instanci databáze
        fun getDatabase(context: Context): AppDatabase {
            // Pokud instance neexistuje, vytvoří ji synchronizovaným blokem
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "quote_database"
                )
                    // Povolení destruktivní migrace (v případě změny schématu databáze)
                    .fallbackToDestructiveMigration()
                    .build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

# Vytvoření souboru Quote.kt:
Vlož následující kód do souboru Quote.kt:

```
package com.example.motivacniaplikace

import androidx.room.Entity
import androidx.room.PrimaryKey

// Definice entity Quote, která reprezentuje tabulku "quotes" v databázi
@Entity(tableName = "quotes")
data class Quote(
    // Primární klíč s automatickou generací ID
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    // Text citátu
    val text: String,
    // Příznak označující, zda je citát oblíbený
    val isFavorite: Boolean = false
)
```

# Vytvoření souboru QuoteDao.kt:
Vlož následující kód do souboru QuoteDao.kt:

```
package com.example.motivacniaplikace

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update

// Definice DAO (Data Access Object) pro práci s entitou Quote
@Dao
interface QuoteDao {

    // SQL dotaz pro získání oblíbených citátů
    @Query("SELECT * FROM quotes WHERE isFavorite = 1")
    suspend fun getFavoriteQuotes(): List<Quote>

    // SQL dotaz pro získání náhodného citátu
    @Query("SELECT * FROM quotes ORDER BY RANDOM() LIMIT 1")
    suspend fun getRandomQuote(): Quote?

    // Metoda pro aktualizaci stavu oblíbených citátů
    @Update
    suspend fun updateFavoriteStatus(quote: Quote)

    // Metoda pro vložení nového citátu do databáze
    @Insert
    suspend fun insertQuote(quote: Quote)
}
```

# Vytvoření souboru NotificationWorker.kt:
Vlož následující kód do souboru NotificationWorker.kt

```
package com.example.motivacniaplikace

import android.content.Context
import androidx.work.Worker
import androidx.work.WorkerParameters
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.core.content.ContextCompat
import android.app.NotificationChannel
import android.app.NotificationManager
import android.os.Build
import android.content.pm.PackageManager
import android.app.Activity
import androidx.core.app.ActivityCompat

class NotificationWorker(context: Context, workerParams: WorkerParameters) : Worker(context, workerParams) {

    companion object {
        const val PERMISSION_REQUEST_CODE = 1001

        // Metoda pro kontrolu a žádost o oprávnění pro notifikace
        fun checkAndRequestNotificationPermission(activity: Activity): Boolean {
            return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                val permission = "android.permission.POST_NOTIFICATIONS"
                if (ContextCompat.checkSelfPermission(activity, permission) != PackageManager.PERMISSION_GRANTED) {
                    ActivityCompat.requestPermissions(activity, arrayOf(permission), PERMISSION_REQUEST_CODE)
                    false
                } else {
                    true
                }
            } else {
                true
            }
        }
    }

    // Metoda doWork je volána při spuštění WorkManager úlohy
    override fun doWork(): Result {
        // Zobrazíme notifikaci
        showDailyQuoteNotification()

        return Result.success()
    }

    // Metoda pro zobrazení denní notifikace
    private fun showDailyQuoteNotification() {
        val channelId = "daily_quote_channel"
        val notificationId = 1

        // Vytvoření notification channel pro Android 8.0 a vyšší
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(channelId, "Citát dne", NotificationManager.IMPORTANCE_DEFAULT).apply {
                description = "Notifikace s informací o novém citátu dne"
            }
            val notificationManager = applicationContext.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
            notificationManager.createNotificationChannel(channel)
        }

        // Zkontrolování oprávnění pro notifikace
        if (ContextCompat.checkSelfPermission(applicationContext, "android.permission.POST_NOTIFICATIONS") == PackageManager.PERMISSION_GRANTED) {
            // Vytvoření notifikace
            val notification = NotificationCompat.Builder(applicationContext, channelId)
                .setSmallIcon(R.drawable.ic_notification)
                .setContentTitle("Nový citát dne je zde!")
                .setContentText("Otevřete aplikaci a inspirujte se novým citátem dne.")
                .setPriority(NotificationCompat.PRIORITY_DEFAULT)
                .setAutoCancel(true)
                .build()

            // Zobrazení notifikace
            val notificationManager = NotificationManagerCompat.from(applicationContext)
            notificationManager.notify(notificationId, notification)
        }
    }
}
```

# Další funkcionality:
Vytvoření souboru FavoritesActivity.kt:
Vlož následující kód do souboru FavoritesActivity.kt:

```
package com.example.motivacniaplikace

import android.os.Bundle
import android.widget.Button
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView
import kotlinx.coroutines.launch

class FavoritesActivity : AppCompatActivity() {

    // Deklarace proměnných pro práci s citáty a uživatelským rozhraním
    private lateinit var quoteDao: QuoteDao
    private lateinit var rvFavorites: RecyclerView
    private lateinit var btnBackToMain: Button

    // Metoda onCreate je volána při vytváření aktivity
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_favorites)

        // Inicializace proměnných uživatelského rozhraní
        rvFavorites = findViewById(R.id.rvFavorites)
        rvFavorites.layoutManager = LinearLayoutManager(this)
        btnBackToMain = findViewById(R.id.btnBackToMain)

        // Získání instance QuoteDao pro přístup k databázi citátů
        quoteDao = AppDatabase.getDatabase(this).quoteDao()

        // Načtení oblíbených citátů
        loadFavorites()

        // Nastavení tlačítka pro návrat na hlavní obrazovku
        btnBackToMain.setOnClickListener {
            finish()
        }
    }

    // Metoda pro načtení oblíbených citátů z databáze
    private fun loadFavorites() {
        lifecycleScope.launch {
            // Získání oblíbených citátů z databáze
            val favoriteQuotes = quoteDao.getFavoriteQuotes()
            if (favoriteQuotes.isNotEmpty()) {
                // Nastavení adapteru pro RecyclerView s oblíbenými citáty
                rvFavorites.adapter = RecyclerViewAdapter(favoriteQuotes) { quote ->
                    // Aktualizace stavu oblíbených citátů
                    lifecycleScope.launch {
                        val updatedQuote = quote.copy(isFavorite = false)
                        quoteDao.updateFavoriteStatus(updatedQuote)
                        Toast.makeText(this@FavoritesActivity, "Citát byl odstraněn z oblíbených", Toast.LENGTH_SHORT).show()
                        loadFavorites() // Aktualizace seznamu oblíbených citátů
                    }
                }
            } else {
                // Zobrazení zprávy, pokud nejsou k dispozici žádné oblíbené citáty
                Toast.makeText(this@FavoritesActivity, "Žádné oblíbené citáty nejsou k dispozici", Toast.LENGTH_SHORT).show()
            }
        }
    }
}
```

# Další funkcionality:
Vytvoření souboru QuotesActivity.kt:
Vlož následující kód do souboru QuotesActivity.kt:

```
package com.example.motivacniaplikace

import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import kotlinx.coroutines.launch

class QuotesActivity : AppCompatActivity() {

    // Deklarace proměnných pro práci s citáty a uživatelským rozhraním
    private lateinit var quoteDao: QuoteDao
    private lateinit var tvQuote: TextView
    private lateinit var btnNewQuote: Button
    private lateinit var btnFavorite: Button
    private lateinit var btnBack: Button
    private var currentQuote: Quote? = null

    // Metoda onCreate je volána při vytváření aktivity
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_quotes)

        // Inicializace proměnných uživatelského rozhraní
        tvQuote = findViewById(R.id.tvQuote)
        btnNewQuote = findViewById(R.id.btnNewQuote)
        btnFavorite = findViewById(R.id.btnFavorite)
        btnBack = findViewById(R.id.btnBack)

        // Získání instance QuoteDao pro přístup k databázi citátů
        quoteDao = AppDatabase.getDatabase(this).quoteDao()

        // Načtení náhodného citátu při spuštění aktivity
        loadRandomQuote()

        // Nastavení tlačítka pro načtení nového náhodného citátu
        btnNewQuote.setOnClickListener {
            loadRandomQuote()
        }

        // Nastavení tlačítka pro přidání nebo odebrání citátu z oblíbených
        btnFavorite.setOnClickListener {
            currentQuote?.let { quote ->
                lifecycleScope.launch {
                    val updatedQuote = quote.copy(isFavorite = !quote.isFavorite)
                    quoteDao.updateFavoriteStatus(updatedQuote)
                    val message = if (updatedQuote.isFavorite) "Citát byl přidán do oblíbených" else "Citát byl odstraněn z oblíbených"
                    Toast.makeText(this@QuotesActivity, message, Toast.LENGTH_SHORT).show()
                }
            }
        }

        // Nastavení tlačítka pro návrat na předchozí obrazovku
        btnBack.setOnClickListener {
            finish()
        }
    }

    // Metoda pro načtení náhodného citátu z databáze
    private fun loadRandomQuote() {
        lifecycleScope.launch {
            val randomQuote = quoteDao.getRandomQuote()
            currentQuote = randomQuote
            tvQuote.text = randomQuote?.text ?: "Žádný náhodný citát není k dispozici"
        }
    }
}
