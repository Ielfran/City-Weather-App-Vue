<template>
  <div id="App" :class="{ warm: isWarm }">
    <main>
      <div class="header">
        <h1>🌤️ City Weather App</h1>
        <p class="subtitle">Search for any city and get live weather updates</p>
      </div>

      <div class="search-box">
        <input
          type="text"
          class="search-bar"
          placeholder="Enter city name..."
          v-model="query"
          @keypress="fetchWeather"
        />
      </div>

      <div class="weather-wrap" v-if="weather.main">
        <div class="location-box">
          <div class="location">
            {{ weather.name }}, {{ weather.sys.country }}
          </div>
          <div class="date">{{ formattedDate }}</div>
        </div>

        <div class="weather-box">
          <div class="temp">
            {{ weather.main.temp.toFixed(1) }}°C
          </div>
          <div class="weather">
            <img
              v-if="weather.weather[0].icon"
              :src="`https://openweathermap.org/img/wn/${weather.weather[0].icon}@2x.png`"
              :alt="weather.weather[0].description"
              class="weather-icon"
            />
            <p>{{ weather.weather[0].description }}</p>
          </div>
        </div>
      </div>

      <div v-if="error" class="error-message">
        ⚠️ {{ error }}
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      api_key: import.meta.env.VITE_WEATHER_API_KEY,
      query: "",
      url_base: "https://api.openweathermap.org/data/2.5/",
      weather: {},
      error: "",
    };
  },
  computed: {
    formattedDate() {
      const date = new Date();
      return date.toLocaleDateString("en-GB", {
        weekday: "long",
        year: "numeric",
        month: "long",
        day: "numeric",
      });
    },
    isWarm() {
      return this.weather.main && this.weather.main.temp > 16;
    },
  },
  methods: {
    fetchWeather(e) {
      if (e.key === "Enter" && this.query.trim() !== "") {
        fetch(
          `${this.url_base}weather?q=${this.query}&units=metric&appid=${this.api_key}`
        )
          .then((res) => res.json())
          .then((data) => {
            if (data.cod === 200) {
              this.weather = data;
              this.error = "";
            } else {
              this.error = data.message || "City not found";
              this.weather = {};
            }
          })
          .catch((err) => {
            console.error(err);
            this.error = "An error occurred while fetching weather data.";
          });
      }
    },
  },
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Montserrat', sans-serif;
  background: #f0f4f8;
  color: #333;
}

#App {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  background: linear-gradient(to bottom right, #89f7fe, #66a6ff);
  background-size: cover;
  transition: background 0.5s ease-in-out;
  padding: 40px 20px;
}

#App.warm {
  background: linear-gradient(to bottom right, #fddb92, #d1fdff);
}

main {
  background: rgba(255, 255, 255, 0.85);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
  backdrop-filter: blur(10px);
  width: 100%;
  max-width: 600px;
  padding: 40px 30px;
  text-align: center;
}

.header h1 {
  font-size: 2.4rem;
  font-weight: 700;
  color: #333;
  margin-bottom: 0.5rem;
}

.subtitle {
  color: #555;
  font-size: 1rem;
  margin-bottom: 2rem;
}

.search-box {
  margin-bottom: 30px;
}

.search-bar {
  width: 80%;
  max-width: 400px;
  padding: 14px 18px;
  font-size: 1.1rem;
  border-radius: 25px;
  border: 2px solid #ddd;
  outline: none;
  transition: all 0.3s ease;
}

.search-bar:focus {
  border-color: #4a90e2;
  box-shadow: 0 0 10px rgba(74, 144, 226, 0.3);
}

.location {
  font-size: 1.8rem;
  font-weight: 600;
  margin-top: 10px;
  color: #333;
}

.date {
  font-size: 1rem;
  color: #666;
  margin-bottom: 20px;
}

.weather-box .temp {
  font-size: 4.5rem;
  font-weight: 700;
  color: #222;
  margin-bottom: 10px;
}

.weather {
  font-size: 1.5rem;
  font-weight: 500;
  text-transform: capitalize;
  color: #444;
}

.weather-icon {
  width: 100px;
  height: 100px;
  display: block;
  margin: 0 auto 10px auto;
}

.error-message {
  margin-top: 20px;
  font-size: 1.2rem;
  color: #c0392b;
  font-weight: 600;
}
</style>
