# React IPL Points Table App

## 📌 Project Overview

This project is a React-based web application that fetches IPL 2022 points table data from an API and displays it in a structured table format. The data is sorted in ascending order based on Net Run Rate (NRR).

---

## 🚀 Features

* Fetch IPL data from a public API
* Display data in a tabular format
* Sort teams based on NRR (ascending order)
* Dynamic rendering using React state
* Clean and readable UI (no custom styling required)

---

## 🌐 API Endpoint

```
https://my-json-server.typicode.com/FreSauce/json-ipl/data
```

---

## 🛠️ Technologies Used

* React JS
* JavaScript (ES6)
* HTML5
* Fetch API

---

## 📂 Project Structure

```id="k2n4sd"
src/
 ├── components/
 │    └── PointsTable.jsx
 ├── App.jsx
 ├── main.jsx
```

---

## ⚙️ Installation & Setup

1. Clone the repository:

```id="l29dks"
git clone https://github.com/your-username/react-ipl-points-table.git
```

2. Navigate to the project folder:

```id="s82jd9"
cd react-ipl-points-table
```

3. Install dependencies:

```id="d92ks0"
npm install
```

4. Start the development server:

```id="a82ksl"
npm run dev
```

---

## 🧠 How It Works

1. The app makes an API call using the Fetch API inside the `useEffect` hook.
2. The received JSON data is stored in React state.
3. The data is sorted in ascending order based on the `NRR` value.
4. The sorted data is displayed in a table format.

---

## 📊 Table Columns

* Team Name
* Matches Played (MP)
* Wins (W)
* Losses (L)
* Points (Pts)
* Net Run Rate (NRR)

---

## 🔄 Sorting Logic

* The teams are sorted using JavaScript's `.sort()` method:

```js
data.sort((a, b) => a.NRR - b.NRR)
```

---

## 📋 Functionality Details

* Uses `useState` for storing API data
* Uses `useEffect` for fetching data on component mount
* Conditional rendering to display data after fetching
* Handles asynchronous operations effectively

---

## ⚠️ Notes

* Focus is on functionality, not styling
* Ensure API is reachable before running the app
* Handle loading or error states (optional enhancement)

---

Nutan Magar
MCA Student
