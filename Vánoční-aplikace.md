# Krok 1: Upravte AndroidManifest.xml:

```
<?xml version="1.0" encoding="utf-8"?>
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
        android:theme="@style/Theme.MyApp016aVanocniAppka"
        tools:targetApi="31">

        <!-- Hlavní aktivita -->
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- Přidání aktivity RecipeListActivity -->
        <activity android:name=".RecipeListActivity"
            android:exported="true" />

        <!-- Přidání aktivity RecipeDetailActivity -->
        <activity android:name=".RecipeDetailActivity"
            android:exported="true" />
    </application>

</manifest>
```

# Krok 2: Vytvoření hlavní aktivity (MainActivity)
Vytvořte MainActivity.kt

```
package com.example.vanocnirecepty

import android.content.Intent
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView

class MainActivity : AppCompatActivity() {

    private lateinit var recyclerView: RecyclerView
    private lateinit var categoryAdapter: CategoryAdapter
    private val categories = listOf("Sladké", "Slané", "Nápoje")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        recyclerView = findViewById(R.id.recyclerView)
        recyclerView.layoutManager = LinearLayoutManager(this)

        categoryAdapter = CategoryAdapter(categories) { category ->
            val intent = Intent(this, RecipeListActivity::class.java)
            intent.putExtra("category", category)
            startActivity(intent)
        }

        recyclerView.adapter = categoryAdapter
    }
}
```

# Vytvořte layout soubor activity_main.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <!-- Nadpis aplikace -->
    <TextView
        android:id="@+id/appTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vánoční Recepty"
        android:textSize="32sp"
        android:textStyle="bold"
        android:layout_marginTop="32dp"
        android:layout_marginStart="16dp"
        android:layout_marginEnd="16dp"
        android:textColor="#000000"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

    <!-- Popis aplikace -->
    <TextView
        android:id="@+id/appDescription"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Objevte různé vánoční recepty pro každou příležitost!"
        android:textSize="16sp"
        android:layout_marginTop="8dp"
        android:layout_marginStart="16dp"
        android:layout_marginEnd="16dp"
        android:textColor="#666666"
        app:layout_constraintTop_toBottomOf="@id/appTitle"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

    <!-- RecyclerView pro zobrazení kategorií -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toBottomOf="@id/appDescription"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

# Krok 3: Vytvoření adapteru pro kategorie (CategoryAdapter)
Vytvořte CategoryAdapter.kt:

```
package com.example.vanocnirecepty

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView

class CategoryAdapter(
    private val categories: List<String>,
    private val onCategoryClick: (String) -> Unit
) : RecyclerView.Adapter<CategoryAdapter.ViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_category, parent, false)
        return ViewHolder(view)
    }

    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        val category = categories[position]
        holder.name.text = category
        holder.itemView.setOnClickListener { onCategoryClick(category) }
    }

    override fun getItemCount(): Int = categories.size

    class ViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val name: TextView = itemView.findViewById(R.id.categoryName)
    }
}
```

# Vytvořte layout soubor item_category.xml

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    android:elevation="4dp"
    android:padding="16dp"
    app:cardCornerRadius="8dp"
    app:cardElevation="4dp">

    <TextView
        android:id="@+id/categoryName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Kategorie"
        android:textSize="24sp"
        android:padding="24dp"
        android:textColor="#000000" />

</androidx.cardview.widget.CardView>
```

# Krok 4: Vytvoření aktivity pro seznam receptů (RecipeListActivity)
Vytvořte RecipeListActivity.kt:

```
package com.example.vanocnirecepty

import android.content.Intent
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView

class RecipeListActivity : AppCompatActivity() {

    private lateinit var recyclerView: RecyclerView
    private lateinit var recipeAdapter: RecipeAdapter
    private lateinit var recipeList: List<Recipe>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_recipe_list)

        recyclerView = findViewById(R.id.recyclerView)
        recyclerView.layoutManager = LinearLayoutManager(this)

        val category = intent.getStringExtra("category") ?: ""

        recipeList = when (category) {
            "Sladké" -> RecipeData.getSweetRecipes()
            "Slané" -> RecipeData.getSaltyRecipes()
            "Nápoje" -> RecipeData.getDrinkRecipes()
            else -> emptyList()
        }

        recipeAdapter = RecipeAdapter(recipeList) { recipe ->
            val intent = Intent(this, RecipeDetailActivity::class.java)
            intent.putExtra("recipe", recipe)
            startActivity(intent)
        }

        recyclerView.adapter = recipeAdapter
    }
}
```

# Vytvořte layout soubor activity_recipe_list.xml

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".RecipeListActivity">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

#Krok 5: Vytvoření adapteru pro recepty (RecipeAdapter)
Vytvořte RecipeAdapter.kt:

```
package com.example.vanocnirecepty

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageView
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView

class RecipeAdapter(
    private val recipeList: List<Recipe>,
    private val onRecipeClick: (Recipe) -> Unit
) : RecyclerView.Adapter<RecipeAdapter.ViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_recipe, parent, false)
        return ViewHolder(view)
    }

    override fun onBindViewHolder(holder: ViewHolder, position: Int) {
        val recipe = recipeList[position]
        holder.name.text = recipe.name
        holder.image.setImageResource(recipe.imageResId)

        holder.itemView.setOnClickListener { onRecipeClick(recipe) }
    }

    override fun getItemCount(): Int = recipeList.size

    class ViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val name: TextView = itemView.findViewById(R.id.recipeName)
        val image: ImageView = itemView.findViewById(R.id.recipeImage)
    }
}
```

# Vytvořte layout soubor item_recipe.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="8dp"
    android:elevation="4dp"
    android:padding="16dp"
    app:cardCornerRadius="8dp"
    app:cardElevation="4dp">

    <LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <ImageView
            android:id="@+id/recipeImage"
            android:layout_width="100dp"
            android:layout_height="100dp"
            android:layout_marginEnd="16dp"
            android:src="@drawable/recept2" />

        <TextView
            android:id="@+id/recipeName"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Název receptu"
            android:textSize="16sp"
            android:textColor="#000000"
            android:layout_gravity="center_vertical" />
    </LinearLayout>

</androidx.cardview.widget.CardView>
```

# Krok 6: Vytvoření detailu receptu (RecipeDetailActivity)
Vytvořte RecipeDetailActivity.kt:

```
package com.example.vanocnirecepty

import android.os.Bundle
import android.widget.ImageView
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class RecipeDetailActivity : AppCompatActivity() {

    private lateinit var recipeImage: ImageView
    private lateinit var recipeName: TextView
    private lateinit var recipeIngredients: TextView
    private lateinit var recipeInstructions: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_recipe_detail)

        recipeImage = findViewById(R.id.recipeImage)
        recipeName = findViewById(R.id.recipeName)
        recipeIngredients = findViewById(R.id.recipeIngredients)
        recipeInstructions = findViewById(R.id.recipeInstructions)

        val recipe = intent.getSerializableExtra("recipe") as Recipe

        recipeImage.setImageResource(recipe.imageResId)
        recipeName.text = recipe.name
        recipeIngredients.text = recipe.ingredients.joinToString(", ")
        recipeInstructions.text = recipe.instructions
    }
}
```

# Vytvořte layout soubor activity_recipe_detail.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <ImageView
        android:id="@+id/recipeImage"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:layout_marginBottom="16dp"
        android:src="@drawable/recept1"/>

    <TextView
        android:id="@+id/recipeName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Název receptu"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginBottom="8dp"/>

    <TextView
        android:id="@+id/recipeIngredients"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Ingredience"
        android:layout_marginBottom="16dp"/>

    <TextView
        android:id="@+id/recipeInstructions"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Postup"
        android:layout_marginBottom="16dp"/>

</LinearLayout>
```

# Krok 7: Datové třídy a údaje
Vytvořte Recipe.kt:

```
package com.example.vanocnirecepty

import java.io.Serializable

data class Recipe(
    val name: String,
    val imageResId: Int,
    val ingredients: List<String>,
    val instructions: String
) : Serializable

# Vytvořte RecipeData.kt:

package com.example.vanocnirecepty

object RecipeData {

    fun getSweetRecipes(): List<Recipe> {
        return listOf(
            Recipe(
                "Vánoční cukroví",
                R.drawable.cukrovi,
                listOf("150g cukru", "200g másla", "300g mouky", "1 vejce", "100g ořechů"),
                "Postup: 1. Smíchejte cukr, máslo a vejce. 2. Přidejte mouku a ořechy, vypracujte těsto. 3. Těsto vyválejte na tenkou placku, vykrajujte tvary a pečte 10 minut při 180°C."
            ),
            Recipe(
                "Vánoční štola",
                R.drawable.stola,
                listOf("500g mouky", "200g rozinek", "100g mandlí", "100g másla", "1 vejce", "200ml mléka"),
                "Postup: 1. Smíchejte mouku, rozinky, mandle a prášek do pečiva. 2. Přidejte máslo, vejce a mléko, vypracujte těsto. 3. Nechte kynout 30 minut. 4. Vytvarujte štolu a pečte 1 hodinu při 170°C."
            ),
            Recipe(
                "Vánoční perníčky",
                R.drawable.pernicky,
                listOf("300g medu", "200g cukru", "1 vejce", "1 lžička skořice", "400g mouky"),
                "Postup: 1. Smíchejte med, cukr a vejce. 2. Přidejte skořici a mouku, vypracujte těsto. 3. Nechte těsto odpočinout 1 hodinu. 4. Vyválejte na placku, vykrajujte tvary a pečte 8 minut při 180°C."
            ),
            Recipe(
                "Vánoční truffles",
                R.drawable.truffles,
                listOf("200g čokolády", "100ml smetany", "1 lžíce rumu", "kakaový prášek na obalení"),
                "Postup: 1. Rozehřejte čokoládu se smetanou na mírném ohni. 2. Přidejte rum a dobře promíchejte. 3. Nechte zchladnout, tvořte kuličky a obalte v kakau."
            ),
            Recipe(
                "Cukroví s ořechy",
                R.drawable.cukrovi_s_orechy,
                listOf("100g cukru", "100g másla", "200g mouky", "100g vlašských ořechů"),
                "Postup: 1. Smíchejte cukr, máslo a mouku. 2. Přidejte ořechy a vypracujte těsto. 3. Tvořte malé kuličky, pečte 15 minut při 175°C."
            ),
            Recipe(
                "Marcipánové koule",
                R.drawable.marcipanove_koule,
                listOf("200g marcipánu", "50g cukru", "100g čokolády na potření"),
                "Postup: 1. Marcipán rozdrobte a smíchejte s cukrem. 2. Tvořte malé kuličky a nechte je zatuhnout. 3. Rozehřejte čokoládu a obalte kuličky."
            ),
            Recipe(
                "Vánoční koláče",
                R.drawable.kolace,
                listOf("500g mouky", "100g cukru", "150g másla", "1 vejce", "100g povidel"),
                "Postup: 1. Smíchejte mouku, cukr, máslo a vejce, vypracujte těsto. 2. Rozválejte, nakrájejte na čtverce a na střed dejte povidla. 3. Pečte 20 minut při 180°C."
            ),
            Recipe(
                "Vánoční panna cotta",
                R.drawable.panna_cotta,
                listOf("500ml smetany", "100g cukru", "1 vanilkový lusk", "10g želatiny"),
                "Postup: 1. Smetanu zahřejte s cukrem a vanilkovým luskem. 2. Rozpusťte želatinu v troše vody a přidejte ji do smetany. 3. Nalijte do formiček a nechte ztuhnout v lednici."
            ),
            Recipe(
                "Zázvorové sušenky",
                R.drawable.zazvorove_susenky,
                listOf("150g másla", "100g cukru", "200g mouky", "1 lžička zázvoru"),
                "Postup: 1. Smíchejte máslo, cukr, mouku a zázvor. 2. Vypracujte těsto a nechte ho odpočinout 30 minut. 3. Vyválejte, vykrajujte tvary a pečte 12 minut při 180°C."
            )
        )
    }

    fun getSaltyRecipes(): List<Recipe> {
        return listOf(
            Recipe(
                "Sýrové tyčinky",
                R.drawable.syrove_tycky,
                listOf("250g sýra", "100g másla", "300g mouky", "1 vejce"),
                "Postup: 1. Smíchejte sýry, máslo a vejce. 2. Přidejte mouku, vypracujte těsto. 3. Tvořte tyčinky a pečte 20 minut při 180°C."
            ),
            Recipe(
                "Vánoční slané koláče",
                R.drawable.slane_kolace,
                listOf("500g mouky", "200g šunky", "100g sýra", "1 vejce"),
                "Postup: 1. Smíchejte mouku, šunku, sýr a vejce. 2. Vypracujte těsto a tvarujte malé koláčky. 3. Pečte 15 minut při 180°C."
            ),
            Recipe(
                "Vánoční chlebíčky",
                R.drawable.chlebicky,
                listOf("500g pšeničné mouky", "100g slaniny", "50g cibule", "1 vejce", "150ml mléka"),
                "Postup: 1. Smíchejte mouku, slaninu, cibuli, vejce a mléko. 2. Tvořte malé chlebíčky a pečte 25 minut při 180°C."
            ),
            Recipe(
                "Vánoční quiche",
                R.drawable.quiche,
                listOf("1 těsto na quiche", "100g šunky", "100g sýra", "2 vejce", "200ml smetany"),
                "Postup: 1. Roztáhněte těsto do formy. 2. Na něj položte šunku a sýr. 3. Smíchejte vejce se smetanou, nalijte na šunku a pečte 30 minut při 180°C."
            ),
            Recipe(
                "Bramborové placky",
                R.drawable.bramborove_placky,
                listOf("500g brambor", "100g mouky", "1 vejce", "sůl", "pepř"),
                "Postup: 1. Nastrouhejte brambory a smíchejte je s moukou, vejcem, solí a pepřem. 2. Vytvořte placky a smažte je na pánvi do zlatova."
            )
        )
    }

   fun getDrinkRecipes(): List<Recipe> {
        return listOf(
            Recipe(
                "Vánoční punč",
                R.drawable.vanocni_punc,
                listOf("500ml šťávy", "100ml rumu", "skořice", "hřebíček", "cukr"),
                "Postup: 1. Smíchejte šťávu, rum a koření. 2. Zahřejte na mírném ohni a nechte vařit 10 minut. 3. Podávejte teplé s plátky pomeranče."
            ),
            Recipe(
                "Vánoční grog",
                R.drawable.grog,
                listOf("200ml vody", "50ml rumu", "1 lžíce cukru", "pomerančová kůra"),
                "Postup: 1. Zahřejte vodu s cukrem a pomerančovou kůrou. 2. Přidejte rum a dobře promíchejte. 3. Podávejte teplé."
            ),
            Recipe(
                "Vánoční horká čokoláda",
                R.drawable.horka_cokolada,
                listOf("300ml mléka", "100g čokolády", "1 lžíce cukru", "šlehačka"),
                "Postup: 1. Zahřejte mléko a rozpusťte v něm čokoládu. 2. Přidejte cukr a dobře promíchejte. 3. Podávejte s šlehačkou."
            )
        )
    }
}
```

# Krok 6: Přidání dalších funkcionalit
1. Přidání tlačítka pro návrat zpět v RecipeDetailActivity
Chceme, aby uživatelé mohli snadno přejít zpět na seznam receptů. Můžeme přidat tlačítko zpět (back) v RecipeDetailActivity.

Upravit RecipeDetailActivity.kt:

```
package com.example.vanocnirecepty

import android.os.Bundle
import android.widget.ImageView
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import androidx.appcompat.widget.Toolbar

class RecipeDetailActivity : AppCompatActivity() {

    private lateinit var recipeImage: ImageView
    private lateinit var recipeName: TextView
    private lateinit var recipeIngredients: TextView
    private lateinit var recipeInstructions: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_recipe_detail)

        recipeImage = findViewById(R.id.recipeImage)
        recipeName = findViewById(R.id.recipeName)
        recipeIngredients = findViewById(R.id.recipeIngredients)
        recipeInstructions = findViewById(R.id.recipeInstructions)

        val recipe = intent.getSerializableExtra("recipe") as Recipe

        recipeImage.setImageResource(recipe.imageResId)
        recipeName.text = recipe.name
        recipeIngredients.text = recipe.ingredients.joinToString(", ")
        recipeInstructions.text = recipe.instructions

        // Přidání tlačítka zpět
        val toolbar: Toolbar = findViewById(R.id.toolbar)
        setSupportActionBar(toolbar)
        supportActionBar?.setDisplayHomeAsUpEnabled(true)
        supportActionBar?.setDisplayShowHomeEnabled(true)
    }

    override fun onSupportNavigateUp(): Boolean {
        onBackPressed()
        return true
    }
}
```

# Upravit layout soubor activity_recipe_detail.xml pro přidání Toolbar:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <androidx.appcompat.widget.Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="?attr/colorPrimary"
        android:theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar"
        app:title="Detail Receptu" />

    <ImageView
        android:id="@+id/recipeImage"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:layout_marginBottom="16dp"
        android:src="@drawable/recept1"/>

    <TextView
        android:id="@+id/recipeName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Název receptu"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginBottom="8dp"/>

    <TextView
        android:id="@+id/recipeIngredients"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Ingredience"
        android:layout_marginBottom="16dp"/>

    <TextView
        android:id="@+id/recipeInstructions"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Postup"
        android:layout_marginBottom="16dp"/>

</LinearLayout>
```

# Krok 7: Přidání funkcionality pro zobrazení černobílého filtru
Pojďme přidat možnost přidat černobílý filtr na obrázky receptů přímo v RecipeDetailActivity.

Upravit RecipeDetailActivity.kt:

```
package com.example.vanocnirecepty

import android.graphics.ColorMatrix
import android.graphics.ColorMatrixColorFilter
import android.os.Bundle
import android.widget.Button
import android.widget.ImageView
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import androidx.appcompat.widget.Toolbar

class RecipeDetailActivity : AppCompatActivity() {

    private lateinit var recipeImage: ImageView
    private lateinit var recipeName: TextView
    private lateinit var recipeIngredients: TextView
    private lateinit var recipeInstructions: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_recipe_detail)

        recipeImage = findViewById(R.id.recipeImage)
        recipeName = findViewById(R.id.recipeName)
        recipeIngredients = findViewById(R.id.recipeIngredients)
        recipeInstructions = findViewById(R.id.recipeInstructions)

        val recipe = intent.getSerializableExtra("recipe") as Recipe

        recipeImage.setImageResource(recipe.imageResId)
        recipeName.text = recipe.name
        recipeIngredients.text = recipe.ingredients.joinToString(", ")
        recipeInstructions.text = recipe.instructions

        // Přidání tlačítka zpět
        val toolbar: Toolbar = findViewById(R.id.toolbar)
        setSupportActionBar(toolbar)
        supportActionBar?.setDisplayHomeAsUpEnabled(true)
        supportActionBar?.setDisplayShowHomeEnabled(true)

    }

    override fun onSupportNavigateUp(): Boolean {
        onBackPressed()
        return true
    }  
}
```

# Upravit layout soubor activity_recipe_detail.xml pro přidání tlačítka:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <androidx.appcompat.widget.Toolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="?attr/colorPrimary"
        android:theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar"
        app:title="Detail Receptu" />

    <ImageView
        android:id="@+id/recipeImage"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:layout_marginBottom="16dp"
        android:src="@drawable/recept1"/>

    <TextView
        android:id="@+id/recipeName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Název receptu"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginBottom="8dp"/>

    <TextView
        android:id="@+id/recipeIngredients"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Ingredience"
        android:layout_marginBottom="16dp"/>

    <TextView
        android:id="@+id/recipeInstructions"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Postup"
        android:layout_marginBottom="16dp"/>

</LinearLayout>
```
