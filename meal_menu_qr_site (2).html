<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Меню на неделю</title>
<style>
body { font-family: Arial, sans-serif; background-color: #f5f5f5; margin: 0; padding: 0; }
header { background-color: #4CAF50; color: white; text-align: center; padding: 20px 0; }
main { padding: 20px; max-width: 800px; margin: auto; }
button.tab-btn { display: block; width: 100%; padding: 15px; margin: 10px 0; font-size: 18px; border: none; border-radius: 8px; cursor: pointer; }
.breakfast { background-color: #FFD700; }
.lunch { background-color: #FFA500; }
.dinner { background-color: #FF6347; }
.dish-link { display: block; padding: 10px; margin: 5px 0; background-color: #fff; border-radius: 8px; text-decoration: none; color: #000; cursor: pointer; }
.dish-link:hover { background-color: #e0e0e0; }
#searchInput { width: 100%; padding: 10px; margin: 10px 0; border-radius: 8px; border: 1px solid #ccc; }
#filterContainer { margin: 10px 0; }
label { margin-right: 10px; }
#recipeDisplay { background-color: #fff; padding: 15px; border-radius: 8px; margin-top: 20px; white-space: pre-wrap; }
</style>
</head>
<body>
<header>
<h1>Меню на неделю</h1>
</header>
<main>
<input type="text" id="searchInput" placeholder="Поиск блюда..." onkeyup="searchDishes()">
<div id="filterContainer"></div>
<button class="tab-btn breakfast" onclick="showDishes('breakfast')">Завтраки</button>
<button class="tab-btn lunch" onclick="showDishes('lunch')">Обеды</button>
<button class="tab-btn dinner" onclick="showDishes('dinner')">Ужины</button>
<div id="dishesList"></div>
<div id="recipeDisplay"></div>
</main>
<script>
const menu = {
    breakfast: {
        'Овсяные хлопья с фруктами': {recipe: 'Вскипятите 300 мл воды или растительного молока, добавьте 100 г овсяных хлопьев, варите 5–7 минут. Добавьте нарезанные банан и яблоко, горсть орехов.', ingredients: ['овсяные хлопья','банан','яблоко','орехи']},
        'Манная каша с орехами': {recipe: 'Вскипятите 300 мл воды или молока, тонкой струйкой добавьте 4 ст. л. манки, варите 3–5 минут, добавьте орехи и фрукты.', ingredients: ['манка','орехи','фрукты']},
        'Кукурузная каша с бананом': {recipe: 'Варите 100 г кукурузной крупы на воде 10–15 минут, добавьте нарезанный банан и орехи.', ingredients: ['кукурузная крупа','банан','орехи']},
        'Омлет с овощами': {recipe: 'Обжарьте лук и помидор, взбейте 3 яйца, залейте на сковороду с овощами, готовьте 5–7 минут под крышкой.', ingredients: ['яйца','лук','помидор']},
        'Гречневая каша с яйцом': {recipe: 'Варите 100 г гречки до готовности, отварите яйцо или сделайте глазунью, подайте вместе с зеленью.', ingredients: ['гречка','яйцо','зелень']},
        'Макароны с овощами и яйцом': {recipe: 'Отварите 100 г макарон, обжарьте морковь и кабачок, добавьте яйцо и макароны, перемешайте и прогрейте 2–3 минуты.', ingredients: ['макароны','морковь','кабачок','яйцо']}
    },
    lunch: {
        'Говяжьи тефтели + макароны': {recipe: 'Скатайте тефтели из 400 г фарша с 1 яйцом и луком, обжарьте, залейте томатной пастой и тушите 20 мин. Отдельно отварите макароны.', ingredients: ['фарш говяжий','яйцо','лук','томатная паста','макароны']},
        'Запеканка из фарша и картофеля': {recipe: 'Отварите картофель, обжарьте фарш с луком, выложите слоями в форму: картофель → фарш → картофель, запеките 30–35 минут.', ingredients: ['фарш','картофель','лук']},
        'Суп с фрикадельками': {recipe: 'Скатайте маленькие фрикадельки из фарша. В кастрюлю добавьте картофель, морковь, лук, лавровый лист, варите 10–15 минут вместе с фрикадельками.', ingredients: ['фарш','картофель','морковь','лук']},
        'Свинина тушёная с овощами + макароны': {recipe: 'Обжарьте кубики свинины 7–10 минут, добавьте морковь, лук, перец, немного воды, тушите 20–30 минут. Отдельно отварите макароны.', ingredients: ['свинина','морковь','лук','перец','макароны']}
    },
    dinner: {
        'Минтай тушёный + гречка': {recipe: 'Нарежьте минтай кусочками, обжарьте морковь и лук, добавьте капусту, рыбу и немного воды, тушите 15–20 минут. Гречку отварите отдельно.', ingredients: ['минтай','морковь','лук','капуста','гречка']},
        'Окунь запечённый + пшено': {recipe: 'Натрите рыбу солью и специями, добавьте лук и масло, запеките 25–30 минут при 180°C. Пшено отварите.', ingredients: ['окунь','лук','масло','пшено']},
        'Минтай на пару + макароны с овощами': {recipe: 'Нарежьте овощи и минтай, готовьте на пару 15–20 минут. Макароны отварите и смешайте с тушёными овощами.', ingredients: ['минтай','овощи','макароны']},
        'Окунь тушёный + пшено': {recipe: 'Обжарьте рыбу с овощами, добавьте немного воды и тушите 15–20 минут. Пшено отварите.', ingredients: ['окунь','овощи','пшено']}
    }
};

function showDishes(section) {
    const dishesDiv = document.getElementById('dishesList');
    dishesDiv.innerHTML = '';
    document.getElementById('recipeDisplay').innerHTML = '';
    for (let dish in menu[section]) {
        const div = document.createElement('div');
        const link = document.createElement('span');
        link.className = 'dish-link';
        link.textContent = dish;
        link.onclick = () => document.getElementById('recipeDisplay').textContent = menu[section][dish].recipe;
        div.appendChild(link);
        dishesDiv.appendChild(div);
    }
}

function searchDishes() {
    const input = document.getElementById('searchInput').value.toLowerCase();
    const dishesDiv = document.getElementById('dishesList');
    dishesDiv.innerHTML = '';
    document.getElementById('recipeDisplay').innerHTML = '';
    for (let section in menu) {
        for (let dish in menu[section]) {
            if (dish.toLowerCase().includes(input)) {
                const link = document.createElement('span');
                link.className = 'dish-link';
                link.textContent = dish;
                link.onclick = () => document.getElementById('recipeDisplay').textContent = menu[section][dish].recipe;
                dishesDiv.appendChild(link);
            }
        }
    }
}

const allIngredients = Array.from(new Set(Object.values(menu).flatMap(sec => Object.values(sec).flatMap(d => d.ingredients))));
const filterContainer = document.getElementById('filterContainer');
allIngredients.forEach(ing => {
    const label = document.createElement('label');
    const checkbox = document.createElement('input');
    checkbox.type = 'checkbox';
    checkbox.value = ing;
    checkbox.onchange = filterByIngredients;
    label.appendChild(checkbox);
    label.appendChild(document.createTextNode(ing));
    filterContainer.appendChild(label);
});

function filterByIngredients() {
    const selected = Array.from(filterContainer.querySelectorAll('input:checked')).map(cb => cb.value);
    const dishesDiv = document.getElementById('dishesList');
    dishesDiv.innerHTML = '';
    document.getElementById('recipeDisplay').innerHTML = '';
    if (selected.length === 0) return;
    for (let section in menu) {
        for (let dish in menu[section]) {
            if (selected.every(ing => menu[section][dish].ingredients.includes(ing))) {
                const link = document.createElement('span');
                link.className = 'dish-link';
                link.textContent = dish;
                link.onclick = () => document.getElementById('recipeDisplay').textContent = menu[section][dish].recipe;
                dishesDiv.appendChild(link);
            }
        }
    }
}
</script>
</body>
</html>
