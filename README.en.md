*Leia em [português](./README.md).*

# 🌤️ Weather Viewer

A Laravel web application to search, save and compare weather forecasts.

![Weather Viewer preview](https://github.com/user-attachments/assets/d1bf826e-1915-4f25-a001-51c23fc52a60)

---

## 📖 About

Weather Viewer lets you:

* search the weather by city or by CEP (Brazilian postal code)
* find the city automatically from the CEP, using the ViaCEP API
* see the current weather from the Weatherstack API
* save the day's weather to a history
* compare two locations side by side

It is a study project that covers external API integration, the Service and Presenter patterns, Blade with fluid CSS, table relationships, and session and database persistence.

---

## ✨ Features

**Search.** Enter a CEP and the system fills in the city and runs the search automatically, or type any city name. The result shows temperature, feels-like temperature, humidity, wind, condition and local time.

**Save today's weather.** One click stores the current weather in `weather_records`, for later comparison.

**Search history.** Each search is stored in `search_histories` with date, city, state, source and a full JSON snapshot. The dashboard shows the last 10 searches.

**City comparison.** Choose two locations to compare temperature, feels-like temperature, humidity and wind side by side. The form remembers your last choice.

---

## 🧩 Architecture

<img width="763" height="330" alt="Architecture diagram" src="https://github.com/user-attachments/assets/56d3f85b-d317-4c8f-9202-faa33d62f57e" />

**`WeatherController`** handles the main flow:

| Method | Purpose |
|---|---|
| `index()` | Dashboard |
| `search()` | Searches the weather |
| `fillCityByCep()` | Finds the city from a CEP |
| `saveToday()` | Saves the day's record |
| `compare()` | Compares two cities |

**Services** call the external APIs:

| Service | Purpose |
|---|---|
| `ViaCepService` | Finds the city from a CEP |
| `WeatherstackService` | Gets the weather data |

**`WeatherPresenter`** formats the API data and keeps logic out of the views.

**Models**

* `Location` has many `SearchHistory` and `WeatherRecord`
* `SearchHistory` belongs to `Location`
* `WeatherRecord` belongs to `Location`

---

## 🗄️ Database

| Table | Content |
|---|---|
| `locations` | Cities already searched |
| `search_histories` | Search history |
| `weather_records` | Weather saved for each day |

---

## ⚙️ Installation

Requires PHP 8.2 or later, Composer, Node.js and a [Weatherstack](https://weatherstack.com) API key.

```bash
# 1. Clone the repository
git clone https://github.com/MarcosRBasso/WeatherViewer.git
cd WeatherViewer

# 2. Install the dependencies
composer install
npm install

# 3. Create the .env file
cp .env.example .env
```

In `.env`, set the database connection and your API key:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=weatherviewer
DB_USERNAME=root
DB_PASSWORD=

WEATHERSTACK_KEY=your_key
```

Then:

```bash
# 4. Generate the application key
php artisan key:generate

# 5. Run the migrations
php artisan migrate

# 6. Build the assets and start the server
npm run build
php artisan serve
```

---

## 🎨 Front end

Responsive layout with fluid columns, organized cards, a full-width comparison panel on desktop, inputs adapted for mobile, and automatic submit when searching by CEP.
