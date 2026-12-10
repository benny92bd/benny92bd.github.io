<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LazyChef - Zero Effort Meal Planning</title>
    <style>
        :root {
            --primary: #f97316;
            --primary-hover: #ea580c;
            --ai-color: #7c3aed;
            --ai-hover: #6d28d9;
            --bg-color: #f8fafc;
            --card-bg: #ffffff;
            --text-main: #0f172a;
            --text-muted: #64748b;
            --border-color: #e2e8f0;
            --yes-color: #22c55e;
            --no-color: #ef4444;
        }

        body {
            font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding-bottom: 80px;
        }

        header {
            background-color: var(--card-bg);
            border-bottom: 1px solid var(--border-color);
            padding: 1rem;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.75rem;
        }

        h1 {
            margin: 0;
            font-size: 1.5rem;
            color: var(--primary);
        }

        .tabs {
            display: flex;
            overflow-x: auto;
            background: var(--card-bg);
            padding: 0.5rem;
            border-bottom: 1px solid var(--border-color);
            gap: 0.5rem;
        }

        .tab-btn {
            background: none;
            border: none;
            padding: 0.5rem 0.9rem;
            font-weight: 600;
            color: var(--text-muted);
            cursor: pointer;
            white-space: nowrap;
            border-radius: 9999px;
            transition: all 0.2s;
            font-size: 0.9rem;
        }

        .tab-btn.active {
            background-color: var(--primary);
            color: white;
        }

        .content-section {
            display: none;
            padding: 1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .content-section.active {
            display: block;
        }

        .card {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 1rem;
            margin-bottom: 1rem;
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
        }

        .btn {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 0.75rem 1rem;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            font-size: 0.95rem;
            transition: background-color 0.15s;
        }

        .btn:hover {
            background-color: var(--primary-hover);
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .btn-ai {
            background-color: var(--ai-color);
            color: white;
        }

        .btn-ai:hover {
            background-color: var(--ai-hover);
        }

        .btn-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.5rem;
        }

        .pill-group {
            display: flex;
            background: #f1f5f9;
            border-radius: 8px;
            padding: 4px;
            margin-bottom: 0.75rem;
            gap: 4px;
        }

        .pill-btn {
            flex: 1;
            border: none;
            padding: 7px 6px;
            border-radius: 6px;
            font-weight: 600;
            font-size: 0.85rem;
            color: var(--text-muted);
            background: transparent;
            cursor: pointer;
            transition: all 0.15s;
        }

        .pill-btn.active {
            background: white;
            color: var(--text-main);
            box-shadow: 0 1px 2px rgba(0,0,0,0.1);
        }

        .day-controls-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.5rem;
            margin: 0.75rem 0;
        }

        .day-controls-grid .pill-group {
            margin-bottom: 0;
        }

        .ingredient-chip {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            background: #f1f5f9;
            border: 1px solid var(--border-color);
            padding: 4px 10px;
            border-radius: 16px;
            font-size: 0.82rem;
            margin-right: 4px;
            margin-bottom: 4px;
        }

        .ban-chip {
            background: #fef2f2;
            border-color: #fecaca;
            color: #991b1b;
        }

        .ban-chip button {
            background: none;
            border: none;
            color: #dc2626;
            font-weight: 700;
            cursor: pointer;
            padding: 0 2px;
            font-size: 0.9rem;
        }

        .controls {
            display: flex;
            gap: 0.75rem;
            margin-bottom: 0.75rem;
            flex-wrap: wrap;
        }

        select, input[type="text"], input[type="number"], textarea {
            padding: 0.55rem 0.75rem;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            flex: 1;
            background: white;
            font-size: 0.9rem;
            font-family: inherit;
        }

        .meal-card {
            border-left: 4px solid var(--yes-color);
        }

        .day-badge {
            display: inline-block;
            background: #fff7ed;
            color: var(--primary);
            border: 1px solid #fed7aa;
            font-size: 0.75rem;
            font-weight: 700;
            padding: 2px 8px;
            border-radius: 999px;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            margin-bottom: 0.25rem;
        }

        .source-badge {
            display: inline-block;
            background: #f3e8ff;
            color: var(--ai-color);
            border: 1px solid #ddd6fe;
            font-size: 0.7rem;
            font-weight: 700;
            padding: 2px 7px;
            border-radius: 999px;
            margin-left: 4px;
            vertical-align: middle;
        }

        .swipe-container {
            position: relative;
            min-height: 320px;
            margin-top: 1rem;
        }

        .swipe-card {
            width: 100%;
            min-height: 320px;
            background: var(--card-bg);
            border-radius: 12px;
            border: 1px solid var(--border-color);
            padding: 1.5rem;
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
        }

        .action-btn {
            background: #f8fafc;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            cursor: pointer;
            padding: 0.4rem 0.6rem;
            font-size: 0.82rem;
            font-weight: 600;
        }

        .action-btn:hover {
            background: #f1f5f9;
        }

        .action-btn.ai-mini {
            background: #f5f3ff;
            border-color: #ddd6fe;
            color: var(--ai-color);
        }

        .fav-btn.active {
            background: #fef2f2;
            border-color: #fecaca;
            color: #ef4444;
        }

        .ext-link-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .ext-link-btn {
            display: block;
            text-align: center;
            text-decoration: none;
            background: #f8fafc;
            color: var(--text-main);
            border: 1px solid var(--border-color);
            padding: 0.6rem;
            border-radius: 8px;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .ext-link-btn:hover {
            border-color: var(--primary);
            color: var(--primary);
        }

        .helper-text {
            font-size: 0.82rem;
            color: var(--text-muted);
            margin: 0 0 0.75rem 0;
        }

        .status-banner {
            background: #f5f3ff;
            border: 1px solid #ddd6fe;
            color: #5b21b6;
            padding: 0.65rem 0.85rem;
            border-radius: 8px;
            font-size: 0.85rem;
            margin-top: 0.75rem;
            display: none;
        }

        @media (max-width: 480px) {
            .day-controls-grid, .btn-row {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

<header>
    <h1>LazyChef</h1>
    <input type="text" id="apiKeyInput" placeholder="Gemini API Key (Optional)" onchange="saveApiKey()" style="max-width: 195px;">
</header>

<div class="tabs">
    <button class="tab-btn active" onclick="switchTab('plan', this)">Meal Plan</button>
    <button class="tab-btn" onclick="switchTab('swipe', this)">Yes/No</button>
    <button class="tab-btn" onclick="switchTab('favourites', this)">Favourites</button>
    <button class="tab-btn" onclick="switchTab('search', this)">Search</button>
    <button class="tab-btn" onclick="switchTab('ban', this)">Ban List</button>
    <button class="tab-btn" onclick="switchTab('grocery', this)">Grocery List</button>
    <button class="tab-btn" onclick="switchTab('import', this)">Import</button>
</div>

<!-- Meal Plan Tab -->
<div id="plan-tab" class="content-section active">
    <div class="card">
        <div style="font-weight: 600; font-size: 0.85rem; margin-bottom: 0.4rem; color: var(--text-muted);">Plan Length</div>
        <div class="pill-group" id="dayCountGroup">
            <button class="pill-btn" onclick="setPlanDays(3, this)">3 Days</button>
            <button class="pill-btn" onclick="setPlanDays(5, this)">5 Days</button>
            <button class="pill-btn active" onclick="setPlanDays(7, this)">7 Days</button>
        </div>

        <div class="controls">
            <select id="defaultBudgetSelect" onchange="updateSettings()">
                <option value="any">Default Budget: Mix</option>
                <option value="broke">Default: £ Broke</option>
                <option value="normal" selected>Default: ££ Normal</option>
                <option value="treat">Default: £££ Treat</option>
            </select>
            <select id="defaultEffortSelect" onchange="updateSettings()">
                <option value="any" selected>Default Effort: Mix</option>
                <option value="lazy">Default: 🛋️ Lazy</option>
                <option value="extra">Default: 👨‍🍳 Extra Time</option>
            </select>
        </div>

        <div class="controls">
            <select id="dietSelect" onchange="updateSettings()">
                <option value="any">Diet: Any</option>
                <option value="vegetarian">Diet: Vegetarian</option>
                <option value="vegan">Diet: Vegan</option>
                <option value="gluten-free">Diet: Gluten-Free</option>
            </select>
        </div>

        <div style="margin-bottom: 0.85rem; display: flex; align-items: center; gap: 0.5rem; flex-wrap: wrap;">
            <label style="font-size: 0.9rem; display: flex; align-items: center; gap: 0.4rem; cursor: pointer;">
                <input type="checkbox" id="calorieToggle" onchange="toggleCalorieMode()"> Calorie Cap
            </label>
            <input type="number" id="calorieCap" placeholder="Max kcal" value="600" onchange="updateSettings()" style="display:none; max-width: 120px;">
        </div>

        <p class="helper-text">Use your 36-recipe vault instantly, or generate fresh meals with AI / the internet. Customise budget &amp; laziness per day below.</p>
        <div class="btn-row">
            <button class="btn" onclick="generateLazyMealPlan()">Do Everything For Me</button>
            <button class="btn btn-ai" id="aiPlanBtn" onclick="generateAIMealPlan()">✨ AI / Online Plan</button>
        </div>
        <div id="planStatusBanner" class="status-banner"></div>
    </div>

    <div id="meal-plan-container"></div>
</div>

<!-- Yes/No Tab -->
<div id="swipe-tab" class="content-section">
    <div class="btn-row">
        <button class="btn" onclick="resetSwipeDeck()">Reset Swipe Deck</button>
        <button class="btn btn-ai" id="fetchOnlineSwipeBtn" onclick="fetchOnlineRecipeToSwipe()">🌐 Fetch Online Recipe</button>
    </div>
    <div class="swipe-container" id="swipe-container"></div>
    <div style="display: flex; justify-content: space-between; gap: 0.75rem; margin-top: 1rem;">
        <button class="btn" style="background-color: var(--no-color);" onclick="manualSwipe(false)">No</button>
        <button class="btn" style="background-color: var(--yes-color);" onclick="manualSwipe(true)">Yes (Add to Plan)</button>
    </div>
</div>

<!-- Favourites Tab -->
<div id="favourites-tab" class="content-section">
    <div id="favourites-container"></div>
</div>

<!-- Search Tab -->
<div id="search-tab" class="content-section">
    <div class="card">
        <h3 style="margin-top:0;">Search by Ingredients</h3>
        <div class="controls">
            <input type="text" id="ingredientSearch" placeholder="e.g. chicken, rice, garlic..." onkeyup="if(event.key==='Enter') searchRecipes()">
            <button class="btn" style="width: auto;" onclick="searchRecipes()">Search Vault</button>
        </div>
        <div class="btn-row" style="margin-bottom: 0.75rem;">
            <button class="btn btn-ai" id="aiSearchBtn" onclick="generateRecipesFromIngredients()">✨ Generate 3 AI / Online Ideas</button>
            <button class="btn" style="background:#0284c7;" onclick="searchTheMealDB()">🌐 Search TheMealDB</button>
        </div>
        <div id="external-links"></div>
    </div>
    <div id="search-results-container"></div>
</div>

<!-- Ban List Tab -->
<div id="ban-tab" class="content-section">
    <div class="card">
        <h3 style="margin-top:0;">Banned Ingredients</h3>
        <p class="helper-text">Recipes containing banned ingredients are automatically excluded from meal plans, AI generation, swipes, and searches.</p>
        <div class="controls">
            <input type="text" id="banInput" placeholder="e.g. mushrooms, tuna, olives..." onkeyup="if(event.key==='Enter') addBannedIngredient()">
            <button class="btn" style="width: auto; background-color: var(--no-color);" onclick="addBannedIngredient()">Ban</button>
        </div>
        <div id="banned-list-container"></div>
    </div>
</div>

<!-- Grocery List Tab -->
<div id="grocery-tab" class="content-section">
    <button class="btn" onclick="copyGroceryList()">Copy Grocery List</button>
    <div id="grocery-list-container" style="margin-top: 1rem;"></div>
</div>

<!-- Import Tab -->
<div id="import-tab" class="content-section">
    <div class="card">
        <h3 style="margin-top: 0;">Import Recipe</h3>
        <input type="text" id="importName" placeholder="Recipe Name" style="width: 100%; margin-bottom: 0.5rem; box-sizing: border-box;">
        <div class="controls">
            <select id="importBudget">
                <option value="broke">£ Broke</option>
                <option value="normal" selected>££ Normal</option>
                <option value="treat">£££ Treat</option>
            </select>
            <select id="importEffort">
                <option value="lazy" selected>🛋️ Lazy</option>
                <option value="extra">👨‍🍳 Extra Time</option>
            </select>
        </div>
        <input type="text" id="importIngredients" placeholder="Ingredients (comma separated)" style="width: 100%; margin-bottom: 0.5rem; box-sizing: border-box;">
        <textarea id="importText" placeholder="Instructions or paste raw recipe text..." style="width: 100%; height: 90px; margin-bottom: 0.5rem; box-sizing: border-box;"></textarea>
        <button class="btn" onclick="importRecipe()">Import Recipe</button>
    </div>
    <div id="import-status"></div>
</div>

<script>
    const RECIPE_VAULT = [
        // Broke + Lazy
        { id: 1, name: "Pesto Pasta", effort: "lazy", budget: "broke", diet: "vegetarian", calories: 500, ingredients: ["pasta", "pesto", "cheese"], instructions: "Boil pasta, drain, stir in pesto and top with grated cheese." },
        { id: 2, name: "Quick Veggie Stir Fry", effort: "lazy", budget: "broke", diet: "vegan", calories: 450, ingredients: ["noodles", "mixed veg", "soy sauce"], instructions: "Stir-fry mixed veg for 4 mins, toss in straight-to-wok noodles and soy sauce." },
        { id: 3, name: "Cheese & Herb Omelette", effort: "lazy", budget: "broke", diet: "vegetarian", calories: 400, ingredients: ["eggs", "cheese", "butter"], instructions: "Whisk 3 eggs, cook in buttered pan, fold over grated cheese." },
        { id: 4, name: "10-Minute Chickpea Curry", effort: "lazy", budget: "broke", diet: "vegan", calories: 520, ingredients: ["chickpeas", "curry paste", "coconut milk", "microwave rice"], instructions: "Simmer chickpeas with curry paste and coconut milk for 8 mins. Serve with rice." },
        { id: 5, name: "Loaded Jacket Potato", effort: "lazy", budget: "broke", diet: "vegetarian", calories: 480, ingredients: ["baking potato", "baked beans", "cheese"], instructions: "Microwave potato for 8–10 mins until soft, top with hot beans and cheese." },
        { id: 6, name: "Tuna Sweetcorn Wraps", effort: "lazy", budget: "broke", diet: "any", calories: 430, ingredients: ["tuna", "sweetcorn", "mayo", "tortilla wraps"], instructions: "Mix tuna, sweetcorn, and mayo. Spoon into wraps and roll up." },
        { id: 23, name: "Beans on Cheesy Toast", effort: "lazy", budget: "broke", diet: "vegetarian", calories: 440, ingredients: ["bread", "baked beans", "cheddar cheese", "butter"], instructions: "Toast bread, melt cheddar under the grill, and spoon hot baked beans over the top." },
        { id: 24, name: "Spicy Peanut Noodles", effort: "lazy", budget: "broke", diet: "vegan", calories: 490, ingredients: ["instant noodles", "peanut butter", "soy sauce", "sriracha"], instructions: "Boil noodles, reserve a splash of water, and whisk with peanut butter, soy sauce, and sriracha." },

        // Broke + Extra Time
        { id: 7, name: "Slow-Simmered Bean Chili", effort: "extra", budget: "broke", diet: "vegan", calories: 510, ingredients: ["kidney beans", "chopped tomatoes", "onion", "chili powder", "rice"], instructions: "Fry onion and spices, simmer with beans and tomatoes for 25 mins. Serve over rice." },
        { id: 8, name: "Homemade Lentil Dhal", effort: "extra", budget: "broke", diet: "vegan", calories: 470, ingredients: ["red lentils", "onion", "garlic", "turmeric", "naan bread"], instructions: "Simmer rinsed lentils with sautéed onion, garlic, and turmeric for 25 mins." },
        { id: 9, name: "Crispy Egg Fried Rice", effort: "extra", budget: "broke", diet: "vegetarian", calories: 540, ingredients: ["rice", "eggs", "peas", "spring onions", "soy sauce"], instructions: "Cook rice, stir-fry in a hot wok with scrambled egg, peas, soy sauce, and spring onions." },
        { id: 25, name: "Roasted Veg & Herb Couscous", effort: "extra", budget: "broke", diet: "vegan", calories: 460, ingredients: ["courgette", "red onion", "peppers", "couscous", "vegetable stock"], instructions: "Roast chopped veg for 25 mins, fluff couscous with hot stock, and toss together." },
        { id: 26, name: "Shakshuka Baked Eggs", effort: "extra", budget: "broke", diet: "vegetarian", calories: 430, ingredients: ["chopped tomatoes", "eggs", "garlic", "cumin", "crusty bread"], instructions: "Simmer spiced tomatoes for 15 mins, crack eggs into wells, cover until set, and serve with bread." },

        // Normal + Lazy
        { id: 10, name: "Gnocchi with Tomato & Mozzarella", effort: "lazy", budget: "normal", diet: "vegetarian", calories: 560, ingredients: ["gnocchi", "pasta sauce", "mozzarella"], instructions: "Pan-fry or boil gnocchi for 3 mins, toss with heated pasta sauce and torn mozzarella." },
        { id: 11, name: "Teriyaki Salmon & Microwave Rice", effort: "lazy", budget: "normal", diet: "gluten-free", calories: 580, ingredients: ["salmon fillets", "teriyaki sauce", "microwave rice", "tenderstem broccoli"], instructions: "Air-fry or pan-sear salmon glazed in teriyaki for 10 mins; steam broccoli and heat rice." },
        { id: 12, name: "Halloumi & Peppers Fajitas", effort: "lazy", budget: "normal", diet: "vegetarian", calories: 610, ingredients: ["halloumi", "bell peppers", "fajita seasoning", "tortilla wraps"], instructions: "Fry sliced halloumi and peppers with fajita spice for 8 mins; serve in warm wraps." },
        { id: 13, name: "Prawn & Garlic Spaghetti", effort: "lazy", budget: "normal", diet: "any", calories: 530, ingredients: ["spaghetti", "king prawns", "garlic", "chili flakes", "olive oil"], instructions: "Boil spaghetti; fry prawns in olive oil, garlic, and chili for 3 mins, then toss together." },
        { id: 27, name: "Crispy Chicken Caesar Wraps", effort: "lazy", budget: "normal", diet: "any", calories: 570, ingredients: ["breaded chicken goujons", "tortilla wraps", "romaine lettuce", "caesar dressing", "parmesan"], instructions: "Air-fry or bake goujons for 12 mins, slice, and wrap with lettuce, parmesan, and dressing." },
        { id: 28, name: "Pesto & Sundried Tomato Tortellini", effort: "lazy", budget: "normal", diet: "vegetarian", calories: 550, ingredients: ["fresh tortellini", "green pesto", "sundried tomatoes", "spinach"], instructions: "Boil tortellini for 3 mins, drain, and toss with pesto, sundried tomatoes, and wilted spinach." },

        // Normal + Extra Time
        { id: 14, name: "Classic Spaghetti Carbonara", effort: "extra", budget: "normal", diet: "any", calories: 650, ingredients: ["spaghetti", "bacon lardons", "eggs", "parmesan"], instructions: "Boil pasta, crisp bacon, toss off-heat with beaten egg and parmesan using pasta water." },
        { id: 15, name: "Caprese Baked Chicken", effort: "extra", budget: "normal", diet: "gluten-free", calories: 550, ingredients: ["chicken breast", "mozzarella", "cherry tomatoes", "pesto", "baby potatoes"], instructions: "Bake chicken topped with pesto, tomatoes, and mozzarella for 25 mins alongside roasted potatoes." },
        { id: 16, name: "Thai Green Chicken Curry", effort: "extra", budget: "normal", diet: "gluten-free", calories: 620, ingredients: ["chicken breast", "thai green curry paste", "coconut milk", "sugar snap peas", "jasmine rice"], instructions: "Fry curry paste, simmer diced chicken in coconut milk for 15 mins, add veg and serve with rice." },
        { id: 29, name: "Honey Mustard Sausage Traybake", effort: "extra", budget: "normal", diet: "gluten-free", calories: 640, ingredients: ["pork sausages", "baby potatoes", "red onion", "wholegrain mustard", "honey"], instructions: "Toss sausages, potatoes, and onion in honey mustard and roast at 200°C for 30 mins." },
        { id: 30, name: "Beef & Black Bean Stir-Fry", effort: "extra", budget: "normal", diet: "any", calories: 590, ingredients: ["beef strips", "black bean sauce", "bell peppers", "broccoli", "rice"], instructions: "Sear beef strips on high heat, stir-fry peppers and broccoli, toss in sauce, and serve with rice." },

        // Treat + Lazy
        { id: 17, name: "Pan-Seared Steak & Bistro Salad", effort: "lazy", budget: "treat", diet: "gluten-free", calories: 640, ingredients: ["sirloin steak", "bistro salad bag", "cherry tomatoes", "balsamic glaze"], instructions: "Sear steak in a smoking-hot pan 2–3 mins per side, rest, and serve over dressed salad." },
        { id: 18, name: "Burrata, Parma Ham & Sourdough", effort: "lazy", budget: "treat", diet: "any", calories: 590, ingredients: ["burrata", "parma ham", "sourdough bread", "rocket", "olive oil"], instructions: "Toast thick sourdough slices and plate with torn burrata, parma ham, rocket, and olive oil." },
        { id: 19, name: "Garlic Butter King Prawns & Crusty Bread", effort: "lazy", budget: "treat", diet: "any", calories: 570, ingredients: ["jumbo king prawns", "butter", "garlic", "parsley", "ciabatta"], instructions: "Sizzle prawns in garlic herb butter for 4 mins; mop up juices with warm ciabatta." },
        { id: 31, name: "Smoked Salmon & Avocado Bagels", effort: "lazy", budget: "treat", diet: "any", calories: 540, ingredients: ["smoked salmon", "bagels", "avocado", "cream cheese", "lemon"], instructions: "Toast bagels, spread cream cheese, layer sliced avocado and smoked salmon with black pepper and lemon." },
        { id: 32, name: "Truffle Mushroom Gnocchi", effort: "lazy", budget: "treat", diet: "vegetarian", calories: 610, ingredients: ["gnocchi", "chestnut mushrooms", "truffle oil", "parmesan", "creme fraiche"], instructions: "Pan-fry gnocchi and sliced mushrooms until golden, stir through creme fraiche, parmesan, and truffle oil." },

        // Treat + Extra Time
        { id: 20, name: "Steak, Homemade Wedges & Asparagus", effort: "extra", budget: "treat", diet: "gluten-free", calories: 720, ingredients: ["ribeye steak", "potatoes", "asparagus", "garlic butter"], instructions: "Roast seasoned potato wedges for 30 mins, sear ribeye to liking, and griddle asparagus." },
        { id: 21, name: "Herb-Crusted Baked Salmon & Asparagus", effort: "extra", budget: "treat", diet: "gluten-free", calories: 600, ingredients: ["salmon fillets", "asparagus", "baby potatoes", "lemon", "dill"], instructions: "Roast baby potatoes, then bake lemon-dill salmon and asparagus for 15 mins." },
        { id: 22, name: "Creamy Wild Mushroom Risotto", effort: "extra", budget: "treat", diet: "vegetarian", calories: 660, ingredients: ["arborio rice", "wild mushrooms", "vegetable stock", "parmesan", "white wine"], instructions: "Sauté mushrooms, toast arborio rice, and ladle in warm stock gradually for 25 mins with parmesan." },
        { id: 33, name: "Harissa Lamb Chops & Couscous", effort: "extra", budget: "treat", diet: "any", calories: 690, ingredients: ["lamb chops", "harissa paste", "couscous", "pomegranate seeds", "mint"], instructions: "Rub lamb chops with harissa, pan-sear and roast for 12 mins, serve over minted pomegranate couscous." },
        { id: 34, name: "Seared Sea Bass with Crushed New Potatoes", effort: "extra", budget: "treat", diet: "gluten-free", calories: 580, ingredients: ["sea bass fillets", "new potatoes", "butter", "capers", "lemon"], instructions: "Boil and crush new potatoes with butter; pan-fry sea bass skin-side down until crisp and finish with caper butter." }
    ];

    const ALL_DAYS = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"];
    const STORAGE_KEY = "lazychef_state_v3";

    let state = {
        activeTab: 'plan',
        planDays: 7,
        defaultBudget: 'normal',
        defaultEffort: 'any',
        diet: 'any',
        calorieMode: false,
        calorieCap: 600,
        plan: [],
        favourites: [],
        bannedIngredients: [],
        swipeIndex: 0,
        importedRecipes: [],
        apiKey: ''
    };

    function saveState() {
        try {
            localStorage.setItem(STORAGE_KEY, JSON.stringify({
                planDays: state.planDays,
                defaultBudget: state.defaultBudget,
                defaultEffort: state.defaultEffort,
                diet: state.diet,
                calorieMode: state.calorieMode,
                calorieCap: state.calorieCap,
                plan: state.plan,
                favourites: state.favourites,
                bannedIngredients: state.bannedIngredients,
                importedRecipes: state.importedRecipes,
                apiKey: state.apiKey
            }));
        } catch (e) {}
    }

    function loadState() {
        try {
            const raw = localStorage.getItem(STORAGE_KEY);
            if (!raw) return;
            const parsed = JSON.parse(raw);
            Object.assign(state, parsed);
        } catch (e) {}
    }

    function saveApiKey() {
        state.apiKey = document.getElementById('apiKeyInput').value.trim();
        saveState();
    }

    function showPlanStatus(msg, isError = false) {
        const el = document.getElementById('planStatusBanner');
        if (!msg) {
            el.style.display = 'none';
            return;
        }
        el.style.display = 'block';
        el.style.background = isError ? '#fef2f2' : '#f5f3ff';
        el.style.borderColor = isError ? '#fecaca' : '#ddd6fe';
        el.style.color = isError ? '#991b1b' : '#5b21b6';
        el.textContent = msg;
    }

    function initApp() {
        loadState();
        document.getElementById('apiKeyInput').value = state.apiKey || '';
        document.getElementById('defaultBudgetSelect').value = state.defaultBudget || 'normal';
        document.getElementById('defaultEffortSelect').value = state.defaultEffort || 'any';
        document.getElementById('dietSelect').value = state.diet || 'any';
        document.getElementById('calorieToggle').checked = !!state.calorieMode;
        document.getElementById('calorieCap').value = state.calorieCap || 600;
        document.getElementById('calorieCap').style.display = state.calorieMode ? 'inline-block' : 'none';

        document.querySelectorAll('#dayCountGroup .pill-btn').forEach(btn => {
            btn.classList.toggle('active', btn.textContent.startsWith(String(state.planDays)));
        });

        renderMealPlan();
        renderBannedList();
        renderExternalLinks([]);
    }

    function switchTab(tabId, btnEl) {
        state.activeTab = tabId;
        document.querySelectorAll('.content-section').forEach(el => el.classList.remove('active'));
        document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));

        document.getElementById(tabId + '-tab').classList.add('active');
        if (btnEl) btnEl.classList.add('active');

        if (tabId === 'plan') renderMealPlan();
        if (tabId === 'swipe') renderSwipeDeck();
        if (tabId === 'favourites') renderFavourites();
        if (tabId === 'ban') renderBannedList();
        if (tabId === 'grocery') renderGroceryList();
    }

    function setPlanDays(days, btnEl) {
        state.planDays = days;
        document.querySelectorAll('#dayCountGroup .pill-btn').forEach(b => b.classList.remove('active'));
        if (btnEl) btnEl.classList.add('active');

        if (state.plan.length > 0) {
            if (state.plan.length > days) {
                state.plan = state.plan.slice(0, days);
            } else {
                for (let i = state.plan.length; i < days; i++) {
                    const budget = state.defaultBudget === 'any' ? pickRandom(['broke', 'normal', 'treat']) : state.defaultBudget;
                    const effort = state.defaultEffort === 'any' ? pickRandom(['lazy', 'extra']) : state.defaultEffort;
                    const recipe = findMatchingRecipe(budget, effort, state.plan.map(p => p.recipe.id));
                    if (recipe) {
                        state.plan.push({
                            day: ALL_DAYS[i],
                            budget: budget,
                            effort: effort,
                            recipe: recipe,
                            status: 'yes'
                        });
                    }
                }
            }
            renderMealPlan();
        }
        saveState();
    }

    function updateSettings() {
        state.defaultBudget = document.getElementById('defaultBudgetSelect').value;
        state.defaultEffort = document.getElementById('defaultEffortSelect').value;
        state.diet = document.getElementById('dietSelect').value;
        state.calorieCap = parseInt(document.getElementById('calorieCap').value, 10) || 600;
        saveState();
    }

    function toggleCalorieMode() {
        state.calorieMode = document.getElementById('calorieToggle').checked;
        document.getElementById('calorieCap').style.display = state.calorieMode ? 'inline-block' : 'none';
        saveState();
        if (state.activeTab === 'plan') renderMealPlan();
    }

    function pickRandom(arr) {
        return arr[Math.floor(Math.random() * arr.length)];
    }

    function isRecipeAllowed(recipe) {
        if (!recipe || !Array.isArray(recipe.ingredients)) return false;
        if (state.bannedIngredients.length === 0) return true;
        return !recipe.ingredients.some(ing =>
            state.bannedIngredients.some(banned =>
                ing.toLowerCase().includes(banned.toLowerCase()) ||
                banned.toLowerCase().includes(ing.toLowerCase())
            )
        );
    }

    function getEligiblePool() {
        const pool = [...RECIPE_VAULT, ...state.importedRecipes];
        return pool.filter(r => {
            if (!isRecipeAllowed(r)) return false;
            if (state.diet !== 'any' && r.diet !== state.diet) return false;
            if (state.calorieMode && r.calories > state.calorieCap) return false;
            return true;
        });
    }

    function findMatchingRecipe(budget, effort, excludeIds = []) {
        const basePool = getEligiblePool();
        if (basePool.length === 0) return null;

        let matches = basePool.filter(r => r.budget === budget && r.effort === effort && !excludeIds.includes(r.id));
        if (matches.length > 0) return { ...pickRandom(matches) };

        matches = basePool.filter(r => r.budget === budget && r.effort === effort);
        if (matches.length > 0) return { ...pickRandom(matches) };

        matches = basePool.filter(r => r.effort === effort && !excludeIds.includes(r.id));
        if (matches.length > 0) return { ...pickRandom(matches) };

        matches = basePool.filter(r => r.budget === budget && !excludeIds.includes(r.id));
        if (matches.length > 0) return { ...pickRandom(matches) };

        const nonDupes = basePool.filter(r => !excludeIds.includes(r.id));
        if (nonDupes.length > 0) return { ...pickRandom(nonDupes) };

        return { ...pickRandom(basePool) };
    }

    function generateLazyMealPlan() {
        updateSettings();
        showPlanStatus('');
        const basePool = getEligiblePool();
        if (basePool.length === 0) {
            alert("No recipes match your diet, calorie cap, or ban list!");
            return;
        }

        state.plan = [];
        const usedIds = [];

        for (let i = 0; i < state.planDays; i++) {
            const budget = state.defaultBudget === 'any' ? pickRandom(['broke', 'normal', 'treat']) : state.defaultBudget;
            const effort = state.defaultEffort === 'any' ? pickRandom(['lazy', 'extra']) : state.defaultEffort;
            const recipe = findMatchingRecipe(budget, effort, usedIds);
            if (recipe) usedIds.push(recipe.id);

            state.plan.push({
                day: ALL_DAYS[i],
                budget: budget,
                effort: effort,
                recipe: recipe,
                status: 'yes'
            });
        }

        saveState();
        renderMealPlan();
    }

    // --- Online & Gemini AI Recipe Helpers ---

    async function callGeminiJSON(promptText) {
        const apiKey = (document.getElementById('apiKeyInput').value || state.apiKey || '').trim();
        if (!apiKey) return null;

        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`;
        const response = await fetch(endpoint, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                contents: [{ parts: [{ text: promptText }] }],
                generationConfig: {
                    responseMimeType: "application/json"
                }
            })
        });

        if (!response.ok) {
            throw new Error(`Gemini API error (${response.status})`);
        }
        const data = await response.json();
        const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!rawText) throw new Error("Empty response from Gemini");
        return JSON.parse(rawText);
    }

    async function fetchRandomOnlineMealDB(budget = 'normal', effort = 'lazy') {
        for (let attempt = 0; attempt < 6; attempt++) {
            const res = await fetch('https://www.themealdb.com/api/json/v1/1/random.php');
            if (!res.ok) continue;
            const data = await res.json();
            const meal = data?.meals?.[0];
            if (!meal) continue;

            const ingredients = [];
            for (let i = 1; i <= 20; i++) {
                const ing = (meal[`strIngredient${i}`] || '').trim();
                const meas = (meal[`strMeasure${i}`] || '').trim();
                if (ing) {
                    ingredients.push(meas ? `${ing.toLowerCase()} (${meas})` : ing.toLowerCase());
                }
            }

            const cleanInstructions = (meal.strInstructions || '')
                .replace(/\r?\n+/g, ' ')
                .trim();
            const shortInstructions = cleanInstructions.length > 260
                ? cleanInstructions.slice(0, 257) + '...'
                : cleanInstructions;

            const recipeObj = {
                id: Date.now() + Math.floor(Math.random() * 10000),
                name: meal.strMeal,
                budget: budget,
                effort: effort,
                diet: meal.strCategory === 'Vegetarian' ? 'vegetarian' : (meal.strCategory === 'Vegan' ? 'vegan' : 'any'),
                calories: 550,
                ingredients: ingredients.length ? ingredients : ['assorted ingredients'],
                instructions: shortInstructions || 'Follow standard preparation steps.',
                source: 'Online'
            };

            if (isRecipeAllowed(recipeObj)) {
                return recipeObj;
            }
        }
        return null;
    }

    async function generateAIMealPlan() {
        updateSettings();
        const btn = document.getElementById('aiPlanBtn');
        btn.disabled = true;
        btn.textContent = '⏳ Generating...';

        const slots = [];
        for (let i = 0; i < state.planDays; i++) {
            const existing = state.plan[i];
            const budget = existing ? existing.budget : (state.defaultBudget === 'any' ? pickRandom(['broke', 'normal', 'treat']) : state.defaultBudget);
            const effort = existing ? existing.effort : (state.defaultEffort === 'any' ? pickRandom(['lazy', 'extra']) : state.defaultEffort);
            slots.push({ day: ALL_DAYS[i], budget, effort });
        }

        const apiKey = (document.getElementById('apiKeyInput').value || state.apiKey || '').trim();

        try {
            if (apiKey) {
                showPlanStatus('Asking Gemini AI for custom recipes...');
                const prompt = `Generate ${slots.length} distinct dinner recipes for a meal plan with these exact daily slots: ${JSON.stringify(slots)}.
Constraints:
- Diet: ${state.diet}
- Max calories per meal: ${state.calorieMode ? state.calorieCap : 'no strict limit'}
- NEVER include any of these banned ingredients: ${state.bannedIngredients.join(', ') || 'none'}
- "broke" means cheap pantry/budget ingredients; "normal" means everyday mid-range ingredients; "treat" means premium ingredients.
- "lazy" means under 15 mins / minimal prep; "extra" means 25-40 mins home cooking.
Return ONLY a JSON array of objects with exact keys: "day", "name", "budget", "effort", "diet", "calories" (number), "ingredients" (array of lowercase strings), "instructions" (concise 1-2 sentence string).`;

                const generated = await callGeminiJSON(prompt);
                if (Array.isArray(generated) && generated.length > 0) {
                    state.plan = slots.map((slot, idx) => {
                        const g = generated[idx] || generated[0];
                        const recipe = {
                            id: Date.now() + idx,
                            name: g.name || 'AI Chef Special',
                            budget: slot.budget,
                            effort: slot.effort,
                            diet: g.diet || state.diet,
                            calories: Number(g.calories) || 550,
                            ingredients: Array.isArray(g.ingredients) ? g.ingredients : ['custom ingredients'],
                            instructions: g.instructions || 'Cook and serve.',
                            source: 'AI'
                        };
                        state.importedRecipes.push(recipe);
                        return {
                            day: slot.day,
                            budget: slot.budget,
                            effort: slot.effort,
                            recipe: recipe,
                            status: 'yes'
                        };
                    });
                    saveState();
                    renderMealPlan();
                    showPlanStatus('✨ Generated fresh AI meal plan and saved recipes to your vault!');
                    return;
                }
            }

            // Fallback when no API key is provided: fetch real meals from TheMealDB
            showPlanStatus('No Gemini API key entered — fetching live recipes from TheMealDB online...');
            const newPlan = [];
            for (let i = 0; i < slots.length; i++) {
                const slot = slots[i];
                const onlineMeal = await fetchRandomOnlineMealDB(slot.budget, slot.effort);
                const chosen = onlineMeal || findMatchingRecipe(slot.budget, slot.effort, newPlan.map(p => p.recipe.id));
                if (onlineMeal) state.importedRecipes.push(onlineMeal);
                if (chosen) {
                    newPlan.push({
                        day: slot.day,
                        budget: slot.budget,
                        effort: slot.effort,
                        recipe: chosen,
                        status: 'yes'
                    });
                }
            }
            if (newPlan.length > 0) {
                state.plan = newPlan;
                saveState();
                renderMealPlan();
                showPlanStatus('🌐 Fetched live online recipes from TheMealDB! (Add a Gemini API key at the top for custom AI recipes tailored to budget/effort.)');
            }
        } catch (err) {
            showPlanStatus(`Could not reach AI/online service (${err.message}). Using local vault instead.`, true);
            generateLazyMealPlan();
        } finally {
            btn.disabled = false;
            btn.textContent = '✨ AI / Online Plan';
        }
    }

    async function aiSwapSingleDay(planIndex) {
        const item = state.plan[planIndex];
        if (!item) return;

        showPlanStatus(`Finding a fresh ${item.budget} / ${item.effort} recipe for ${item.day}...`);
        const apiKey = (document.getElementById('apiKeyInput').value || state.apiKey || '').trim();
        const existingNames = state.plan.map(p => p.recipe.name).join(', ');

        try {
            let newRecipe = null;
            if (apiKey) {
                const prompt = `Generate 1 dinner recipe different from: ${existingNames}.
Budget tier: "${item.budget}" (broke=cheap, normal=everyday, treat=premium).
Effort tier: "${item.effort}" (lazy=under 15 mins, extra=25-40 mins).
Diet: ${state.diet}. Max calories: ${state.calorieMode ? state.calorieCap : 'any'}.
Banned ingredients (MUST NOT USE): ${state.bannedIngredients.join(', ') || 'none'}.
Return ONLY a JSON object with keys: "name", "diet", "calories" (number), "ingredients" (array of lowercase strings), "instructions" (1-2 sentences).`;
                const g = await callGeminiJSON(prompt);
                if (g && g.name) {
                    newRecipe = {
                        id: Date.now(),
                        name: g.name,
                        budget: item.budget,
                        effort: item.effort,
                        diet: g.diet || state.diet,
                        calories: Number(g.calories) || 550,
                        ingredients: Array.isArray(g.ingredients) ? g.ingredients : ['ingredients'],
                        instructions: g.instructions || 'Prepare and serve.',
                        source: 'AI'
                    };
                }
            } else {
                newRecipe = await fetchRandomOnlineMealDB(item.budget, item.effort);
            }

            if (newRecipe) {
                state.importedRecipes.push(newRecipe);
                item.recipe = newRecipe;
                saveState();
                renderMealPlan();
                showPlanStatus(`Updated ${item.day} with "${newRecipe.name}"!`);
            } else {
                swapDayMeal(planIndex);
                showPlanStatus('');
            }
        } catch (err) {
            swapDayMeal(planIndex);
            showPlanStatus(`Fell back to local swap (${err.message}).`, true);
        }
    }

    function updateDayPreference(planIndex, field, value) {
        const item = state.plan[planIndex];
        item[field] = value;

        const usedOtherIds = state.plan
            .filter((_, idx) => idx !== planIndex)
            .map(p => p.recipe.id);

        const newRecipe = findMatchingRecipe(item.budget, item.effort, usedOtherIds);
        if (newRecipe) {
            item.recipe = newRecipe;
        }
        saveState();
        renderMealPlan();
    }

    function swapDayMeal(planIndex) {
        const item = state.plan[planIndex];
        const excludeIds = state.plan.map(p => p.recipe.id);
        const newRecipe = findMatchingRecipe(item.budget, item.effort, excludeIds);
        if (newRecipe) {
            item.recipe = newRecipe;
            saveState();
            renderMealPlan();
        }
    }

    function renderMealPlan() {
        const container = document.getElementById('meal-plan-container');
        container.innerHTML = '';

        if (state.plan.length === 0) {
            container.innerHTML = '<div class="card" style="text-align:center; color: var(--text-muted);">Tap <strong>Do Everything For Me</strong> or <strong>✨ AI / Online Plan</strong> above to build your 3, 5, or 7 day plan.</div>';
            return;
        }

        state.plan.forEach((item, index) => {
            const isFav = state.favourites.some(f => f.id === item.recipe.id);
            const sourceBadge = item.recipe.source ? `<span class="source-badge">${item.recipe.source}</span>` : '';
            const card = document.createElement('div');
            card.className = 'card meal-card';
            card.innerHTML = `
                <div style="display: flex; justify-content: space-between; align-items: flex-start; gap: 0.5rem;">
                    <div>
                        <span class="day-badge">${item.day}</span>${sourceBadge}
                        <h3 style="margin: 0.2rem 0 0 0;">${item.recipe.name}</h3>
                    </div>
                    <div style="display: flex; gap: 0.3rem; flex-shrink: 0; flex-wrap: wrap; justify-content: flex-end;">
                        <button class="action-btn" onclick="swapDayMeal(${index})" title="Swap from vault">🔄 Swap</button>
                        <button class="action-btn ai-mini" onclick="aiSwapSingleDay(${index})" title="Fetch fresh AI/online meal">✨ New</button>
                        <button class="action-btn fav-btn ${isFav ? 'active' : ''}" onclick="toggleFavourite(${item.recipe.id})">❤️</button>
                        <button class="action-btn" onclick="shareRecipe(${index})">Share</button>
                    </div>
                </div>

                <div class="day-controls-grid">
                    <div class="pill-group">
                        <button class="pill-btn ${item.budget === 'broke' ? 'active' : ''}" onclick="updateDayPreference(${index}, 'budget', 'broke')">£</button>
                        <button class="pill-btn ${item.budget === 'normal' ? 'active' : ''}" onclick="updateDayPreference(${index}, 'budget', 'normal')">££</button>
                        <button class="pill-btn ${item.budget === 'treat' ? 'active' : ''}" onclick="updateDayPreference(${index}, 'budget', 'treat')">£££</button>
                    </div>
                    <div class="pill-group">
                        <button class="pill-btn ${item.effort === 'lazy' ? 'active' : ''}" onclick="updateDayPreference(${index}, 'effort', 'lazy')">🛋️ Lazy</button>
                        <button class="pill-btn ${item.effort === 'extra' ? 'active' : ''}" onclick="updateDayPreference(${index}, 'effort', 'extra')">👨‍🍳 Extra</button>
                    </div>
                </div>

                <p style="margin: 0.5rem 0; font-size: 0.92rem;"><strong>Instructions:</strong> ${item.recipe.instructions}</p>
                ${state.calorieMode ? `<p style="margin: 0.25rem 0 0.5rem 0; font-size: 0.85rem; color: var(--text-muted);"><strong>Calories:</strong> ${item.recipe.calories} kcal</p>` : ''}
                <div>${item.recipe.ingredients.map(i => `<span class="ingredient-chip">${i}</span>`).join('')}</div>
            `;
            container.appendChild(card);
        });
    }

    function toggleFavourite(recipeId) {
        const allRecipes = [...RECIPE_VAULT, ...state.importedRecipes];
        const recipe = allRecipes.find(r => r.id === recipeId);
        const index = state.favourites.findIndex(f => f.id === recipeId);

        if (index > -1) {
            state.favourites.splice(index, 1);
        } else if (recipe) {
            state.favourites.push(recipe);
        }
        saveState();
        renderMealPlan();
        if (state.activeTab === 'favourites') renderFavourites();
    }

    function renderFavourites() {
        const container = document.getElementById('favourites-container');
        container.innerHTML = '';

        if (state.favourites.length === 0) {
            container.innerHTML = '<div class="card"><p style="margin:0; color:var(--text-muted);">No favourites yet. Tap ❤️ on any meal to save it here.</p></div>';
            return;
        }

        state.favourites.forEach(recipe => {
            const card = document.createElement('div');
            card.className = 'card';
            card.innerHTML = `
                <div style="display:flex; justify-content:space-between; align-items:center;">
                    <h3 style="margin:0;">${recipe.name}</h3>
                    <button class="action-btn fav-btn active" onclick="toggleFavourite(${recipe.id})">Remove</button>
                </div>
                <p>${recipe.instructions}</p>
                <div>${recipe.ingredients.map(i => `<span class="ingredient-chip">${i}</span>`).join('')}</div>
            `;
            container.appendChild(card);
        });
    }

    function resetSwipeDeck() {
        state.swipeIndex = 0;
        renderSwipeDeck();
    }

    async function fetchOnlineRecipeToSwipe() {
        const btn = document.getElementById('fetchOnlineSwipeBtn');
        btn.disabled = true;
        btn.textContent = '⏳ Fetching...';
        try {
            const meal = await fetchRandomOnlineMealDB('normal', 'lazy');
            if (meal) {
                state.importedRecipes.unshift(meal);
                state.swipeIndex = 0;
                saveState();
                renderSwipeDeck();
            }
        } finally {
            btn.disabled = false;
            btn.textContent = '🌐 Fetch Online Recipe';
        }
    }

    function renderSwipeDeck() {
        const container = document.getElementById('swipe-container');
        container.innerHTML = '';
        const eligible = getEligiblePool();

        if (eligible.length === 0) {
            container.innerHTML = '<div class="card" style="text-align:center;"><p>No recipes match your filters or ban list.</p></div>';
            return;
        }

        if (state.swipeIndex >= eligible.length) {
            container.innerHTML = '<div class="card" style="text-align:center;"><p>All recipes reviewed! Tap <strong>Reset Swipe Deck</strong> or <strong>Fetch Online Recipe</strong>.</p></div>';
            return;
        }

        const recipe = eligible[state.swipeIndex];
        const sourceBadge = recipe.source ? `<span class="source-badge">${recipe.source}</span>` : '';
        const card = document.createElement('div');
        card.className = 'swipe-card';
        card.innerHTML = `
            <div>
                <span class="day-badge">${recipe.budget.toUpperCase()} • ${recipe.effort === 'lazy' ? '🛋️ Lazy' : '👨‍🍳 Extra'}</span>${sourceBadge}
                <h2>${recipe.name}</h2>
                <p>${recipe.instructions}</p>
            </div>
            <div>${recipe.ingredients.map(i => `<span class="ingredient-chip">${i}</span>`).join('')}</div>
        `;
        container.appendChild(card);
    }

    function manualSwipe(isYes) {
        const eligible = getEligiblePool();
        if (state.swipeIndex < eligible.length) {
            if (isYes) {
                const recipe = eligible[state.swipeIndex];
                const dayLabel = ALL_DAYS[state.plan.length % 7];
                state.plan.push({
                    day: dayLabel,
                    budget: recipe.budget,
                    effort: recipe.effort,
                    recipe: { ...recipe },
                    status: 'yes'
                });
                saveState();
            }
            state.swipeIndex++;
            renderSwipeDeck();
        }
    }

    // --- Search & Internet Recipe Search ---

    function renderExternalLinks(ingredients) {
        const container = document.getElementById('external-links');
        const queryBase = ingredients.length > 0 ? ingredients.join(' ') + ' recipe' : 'easy quick dinner recipe';
        const bannedExclusion = state.bannedIngredients.map(b => `-${b}`).join(' ');
        const fullQuery = encodeURIComponent(`${queryBase} ${bannedExclusion}`.trim());
        const bbcQuery = encodeURIComponent(ingredients.length > 0 ? ingredients.join(' ') : 'quick dinner');

        container.innerHTML = `
            <div style="font-size:0.82rem; font-weight:600; color:var(--text-muted); margin-top:0.25rem;">
                Internet Recipe Search ${state.bannedIngredients.length ? '(excluding banned items)' : ''}:
            </div>
            <div class="ext-link-grid">
                <a class="ext-link-btn" href="https://www.google.com/search?q=${fullQuery}" target="_blank" rel="noopener noreferrer">🔍 Google Recipes</a>
                <a class="ext-link-btn" href="https://www.bbcgoodfood.com/search?q=${bbcQuery}" target="_blank" rel="noopener noreferrer">🥘 BBC Good Food</a>
                <a class="ext-link-btn" href="https://www.allrecipes.com/search?q=${bbcQuery}" target="_blank" rel="noopener noreferrer">🍳 Allrecipes</a>
                <a class="ext-link-btn" href="https://www.mob.co.uk/search?q=${bbcQuery}" target="_blank" rel="noopener noreferrer">🔥 MOB Kitchen</a>
            </div>
        `;
    }

    function renderSearchResultCards(recipes, label) {
        const container = document.getElementById('search-results-container');
        container.innerHTML = '';

        if (recipes.length === 0) {
            container.innerHTML = '<div class="card"><p style="margin:0;">No matching recipes found. Try AI/Online generation or the web links above.</p></div>';
            return;
        }

        recipes.forEach(r => {
            const sourceBadge = r.source ? `<span class="source-badge">${r.source}</span>` : '';
            const card = document.createElement('div');
            card.className = 'card';
            card.innerHTML = `
                <div style="display:flex; justify-content:space-between; align-items:center;">
                    <h3 style="margin:0;">${r.name}${sourceBadge}</h3>
                    <span class="day-badge">${r.budget.toUpperCase()} • ${r.effort === 'lazy' ? '🛋️ Lazy' : '👨‍🍳 Extra'}</span>
                </div>
                <p>${r.instructions}</p>
                <div style="margin-bottom:0.75rem;">${r.ingredients.map(i => `<span class="ingredient-chip">${i}</span>`).join('')}</div>
                <button class="btn" style="width: auto;" onclick="addToPlanFromSearch(${r.id})">+ Add to Plan</button>
            `;
            container.appendChild(card);
        });
    }

    function searchRecipes() {
        const query = document.getElementById('ingredientSearch').value.toLowerCase();
        const ingredients = query.split(',').map(i => i.trim()).filter(i => i);
        renderExternalLinks(ingredients);

        if (ingredients.length === 0) {
            document.getElementById('search-results-container').innerHTML = '';
            return;
        }

        const results = getEligiblePool().filter(r => {
            return ingredients.some(q => r.ingredients.some(ing => ing.toLowerCase().includes(q)));
        });

        renderSearchResultCards(results);
    }

    async function searchTheMealDB() {
        const query = document.getElementById('ingredientSearch').value.trim();
        const firstIng = query.split(',')[0].trim();
        const container = document.getElementById('search-results-container');
        container.innerHTML = '<div class="card"><p style="margin:0;">Searching TheMealDB online...</p></div>';

        try {
            const url = firstIng
                ? `https://www.themealdb.com/api/json/v1/1/filter.php?i=${encodeURIComponent(firstIng)}`
                : `https://www.themealdb.com/api/json/v1/1/search.php?s=chicken`;
            const res = await fetch(url);
            const data = await res.json();
            const meals = (data?.meals || []).slice(0, 6);

            if (meals.length === 0) {
                container.innerHTML = '<div class="card"><p style="margin:0;">No TheMealDB results for that ingredient.</p></div>';
                return;
            }

            const detailed = [];
            for (const m of meals) {
                const dRes = await fetch(`https://www.themealdb.com/api/json/v1/1/lookup.php?i=${m.idMeal}`);
                const dData = await dRes.json();
                const full = dData?.meals?.[0];
                if (!full) continue;
                const ingredients = [];
                for (let i = 1; i <= 20; i++) {
                    const ing = (full[`strIngredient${i}`] || '').trim();
                    if (ing) ingredients.push(ing.toLowerCase());
                }
                const shortInst = (full.strInstructions || '').replace(/\r?\n+/g, ' ').trim().slice(0, 240) + '...';
                const obj = {
                    id: Number(full.idMeal) + 100000,
                    name: full.strMeal,
                    budget: 'normal',
                    effort: 'extra',
                    diet: 'any',
                    calories: 560,
                    ingredients: ingredients,
                    instructions: shortInst,
                    source: 'TheMealDB'
                };
                if (isRecipeAllowed(obj)) {
                    detailed.push(obj);
                    if (!state.importedRecipes.some(r => r.id === obj.id)) {
                        state.importedRecipes.push(obj);
                    }
                }
            }
            saveState();
            renderSearchResultCards(detailed);
        } catch (err) {
            container.innerHTML = `<div class="card"><p style="margin:0; color:var(--no-color);">Online search failed: ${err.message}</p></div>`;
        }
    }

    async function generateRecipesFromIngredients() {
        const query = document.getElementById('ingredientSearch').value.trim();
        const ingredients = query.split(',').map(i => i.trim()).filter(Boolean);
        renderExternalLinks(ingredients);

        const apiKey = (document.getElementById('apiKeyInput').value || state.apiKey || '').trim();
        if (!apiKey) {
            await searchTheMealDB();
            return;
        }

        const btn = document.getElementById('aiSearchBtn');
        btn.disabled = true;
        btn.textContent = '⏳ Thinking...';

        try {
            const prompt = `Generate 3 distinct, practical dinner recipes using these ingredients if provided: ${ingredients.join(', ') || 'any everyday ingredients'}.
Diet: ${state.diet}.
Banned ingredients (MUST NOT INCLUDE): ${state.bannedIngredients.join(', ') || 'none'}.
Return ONLY a JSON array of 3 objects with keys: "name", "budget" ("broke"|"normal"|"treat"), "effort" ("lazy"|"extra"), "diet", "calories" (number), "ingredients" (array of lowercase strings), "instructions" (concise 1-2 sentences).`;

            const generated = await callGeminiJSON(prompt);
            if (Array.isArray(generated)) {
                const cards = generated.map((g, i) => {
                    const obj = {
                        id: Date.now() + i,
                        name: g.name || 'AI Recipe Idea',
                        budget: ['broke', 'normal', 'treat'].includes(g.budget) ? g.budget : 'normal',
                        effort: ['lazy', 'extra'].includes(g.effort) ? g.effort : 'lazy',
                        diet: g.diet || 'any',
                        calories: Number(g.calories) || 550,
                        ingredients: Array.isArray(g.ingredients) ? g.ingredients : ingredients,
                        instructions: g.instructions || 'Cook and enjoy.',
                        source: 'AI'
                    };
                    state.importedRecipes.push(obj);
                    return obj;
                });
                saveState();
                renderSearchResultCards(cards);
            }
        } catch (err) {
            alert(`AI generation failed: ${err.message}`);
        } finally {
            btn.disabled = false;
            btn.textContent = '✨ Generate 3 AI / Online Ideas';
        }
    }

    function addToPlanFromSearch(recipeId) {
        const allRecipes = [...RECIPE_VAULT, ...state.importedRecipes];
        const recipe = allRecipes.find(r => r.id === recipeId);
        if (!recipe) return;
        const dayLabel = ALL_DAYS[state.plan.length % 7];
        state.plan.push({
            day: dayLabel,
            budget: recipe.budget,
            effort: recipe.effort,
            recipe: { ...recipe },
            status: 'yes'
        });
        saveState();
        alert(`Added ${recipe.name} to ${dayLabel}!`);
    }

    // --- Ban List ---

    function addBannedIngredient() {
        const input = document.getElementById('banInput');
        const val = input.value.trim().toLowerCase();
        if (!val) return;
        if (!state.bannedIngredients.includes(val)) {
            state.bannedIngredients.push(val);
            saveState();
        }
        input.value = '';
        renderBannedList();
        renderExternalLinks([]);
    }

    function removeBannedIngredient(ing) {
        state.bannedIngredients = state.bannedIngredients.filter(item => item !== ing);
        saveState();
        renderBannedList();
        renderExternalLinks([]);
    }

    function renderBannedList() {
        const container = document.getElementById('banned-list-container');
        if (!container) return;
        if (state.bannedIngredients.length === 0) {
            container.innerHTML = '<p style="margin:0; color:var(--text-muted); font-size:0.9rem;">No banned ingredients yet.</p>';
            return;
        }
        container.innerHTML = state.bannedIngredients.map(ing => `
            <span class="ingredient-chip ban-chip">
                🚫 ${ing}
                <button onclick="removeBannedIngredient('${ing.replace(/'/g, "\\'")}')" title="Unban">×</button>
            </span>
        `).join('');
    }

    // --- Grocery List ---

    function renderGroceryList() {
        const container = document.getElementById('grocery-list-container');
        container.innerHTML = '';

        const ingredientCounts = {};
        state.plan.filter(p => p.status === 'yes').forEach(p => {
            p.recipe.ingredients.forEach(i => {
                ingredientCounts[i] = (ingredientCounts[i] || 0) + 1;
            });
        });

        const list = Object.keys(ingredientCounts);
        if (list.length === 0) {
            container.innerHTML = '<div class="card"><p style="margin:0; color:var(--text-muted);">No items yet. Generate a meal plan first!</p></div>';
            return;
        }

        const card = document.createElement('div');
        card.className = 'card';
        const ul = document.createElement('ul');
        ul.style.listStyle = 'none';
        ul.style.padding = '0';
        ul.style.margin = '0';
        list.forEach(item => {
            const count = ingredientCounts[item];
            const li = document.createElement('li');
            li.style.padding = '0.45rem 0';
            li.style.borderBottom = '1px solid var(--border-color)';
            li.innerHTML = `<label style="display:flex; align-items:center; gap:0.5rem; cursor:pointer;"><input type="checkbox"> <span>${item}${count > 1 ? ` (x${count})` : ''}</span></label>`;
            ul.appendChild(li);
        });
        card.appendChild(ul);
        container.appendChild(card);
    }

    function copyGroceryList() {
        const items = [];
        document.querySelectorAll('#grocery-tab li span').forEach(span => {
            items.push(span.innerText.trim());
        });
        if (items.length === 0) return;
        navigator.clipboard.writeText(items.join('\n')).then(() => {
            alert("Copied to clipboard!");
        });
    }

    // --- Import ---

    function importRecipe() {
        const name = document.getElementById('importName').value.trim() || "Imported Recipe";
        const budget = document.getElementById('importBudget').value;
        const effort = document.getElementById('importEffort').value;
        const ingRaw = document.getElementById('importIngredients').value.trim();
        const text = document.getElementById('importText').value.trim();

        const ingredients = ingRaw
            ? ingRaw.split(',').map(i => i.trim()).filter(Boolean)
            : ["custom ingredients"];

        const newRecipe = {
            id: Date.now(),
            name: name,
            effort: effort,
            budget: budget,
            diet: "any",
            calories: 500,
            ingredients: ingredients,
            instructions: text || "Follow your saved recipe instructions.",
            source: "Custom"
        };
        state.importedRecipes.push(newRecipe);
        saveState();
        document.getElementById('import-status').innerHTML = `<p style="color: var(--yes-color); font-weight: 600;">Added "${name}" to your recipe vault!</p>`;
        document.getElementById('importName').value = '';
        document.getElementById('importIngredients').value = '';
        document.getElementById('importText').value = '';
    }

    function shareRecipe(planIndex) {
        const recipe = state.plan[planIndex].recipe;
        const shareText = `${recipe.name}\nIngredients: ${recipe.ingredients.join(', ')}\nInstructions: ${recipe.instructions}`;
        if (navigator.share) {
            navigator.share({ title: recipe.name, text: shareText }).catch(console.error);
        } else {
            navigator.clipboard.writeText(shareText);
            alert("Recipe copied to clipboard!");
        }
    }

    initApp();
</script>

</body>
</html>