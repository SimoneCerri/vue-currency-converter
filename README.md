# Currency converter

Converts between 30 currencies in both directions and charts the exchange rate of the last 30 days. Vue 3, no API key needed.

![Converting an amount and changing the currencies](docs/preview.webp)

## What it does

- Type in either field and the other one updates.
- The currency chosen on one side is disabled on the other, so you never convert a currency to itself.
- A line chart shows the last 30 days for the chosen pair and reloads when you change it.
- Amounts and dates are formatted with the browser's `Intl` API.

## How it works

Rates come from [Frankfurter](https://frankfurter.dev), a free API for reference exchange rates.

The app asks for a new rate only when the currencies change. While you type, it uses the rate it already has, so the result is immediate and the API gets no extra requests.

`InputSelect` is one component used for both sides. It receives its data as props and sends events back, so the state stays in `App.vue`.

## Stack

Vue 3, Vite 5, Axios, ApexCharts, Bootstrap 5.

## Run it locally

You need Node.js 18 or 20+.

```bash
git clone https://github.com/SimoneCerri/vue-currency-converter.git
cd vue-currency-converter
npm ci
npm run dev
```

## Where things are

| Path | Content |
| --- | --- |
| `src/App.vue` | State, API requests and conversion |
| `src/components/InputSelect.vue` | Amount and currency field |
| `src/components/Chart.vue` | Rate chart |

## Still to do

- Load the chart with one date-range request. It now makes one request per day, so it takes a few seconds.
- Show a message when the API does not answer.

---

Built by [Simone Cerri](https://github.com/SimoneCerri), full stack developer. See this project on [my portfolio](https://personal-portfolio-nine-phi-49.vercel.app/projects/vue-currency-converter).
