# React Developer Tools — Movie App

## Application

A movie booking app with three components: a movie list, a movie detail view, and a booking form.

---

## Setup

```bash
npx create-react-app movie-app
cd movie-app
npm start
```

---

## Source Code

### `App.jsx`

```jsx
import { useState } from "react";
import MovieList from "./components/MovieList";
import MovieDetail from "./components/MovieDetail";

const MOVIES = [
  { id: 1, title: "Inception",       genre: "Sci-Fi",  rating: 8.8, seats: 5 },
  { id: 2, title: "The Dark Knight", genre: "Action",  rating: 9.0, seats: 3 },
  { id: 3, title: "Interstellar",    genre: "Sci-Fi",  rating: 8.6, seats: 0 },
];

export default function App() {
  const [selected, setSelected] = useState(null);

  return (
    <div style={{ maxWidth: 600, margin: "40px auto", padding: "0 16px" }}>
      <h1>Now Showing</h1>
      <MovieList movies={MOVIES} onSelect={setSelected} />
      {selected && <MovieDetail movie={selected} onClose={() => setSelected(null)} />}
    </div>
  );
}
```

---

### `components/MovieList.jsx`

```jsx
export default function MovieList({ movies, onSelect }) {
  return (
    <ul style={{ listStyle: "none", padding: 0 }}>
      {movies.map((movie) => (
        <li
          key={movie.id}
          onClick={() => onSelect(movie)}
          style={{ cursor: "pointer", padding: "10px 0", borderBottom: "1px solid #eee" }}
        >
          <strong>{movie.title}</strong> — {movie.genre} ⭐ {movie.rating}
          <span style={{ marginLeft: 12, color: movie.seats === 0 ? "red" : "green" }}>
            {movie.seats === 0 ? "Sold out" : `${movie.seats} seats`}
          </span>
        </li>
      ))}
    </ul>
  );
}
```

---

### `components/MovieDetail.jsx`

```jsx
import { useState } from "react";

export default function MovieDetail({ movie, onClose }) {
  const [name, setName]     = useState("");
  const [booked, setBooked] = useState(false);

  const handleBook = () => {
    if (!name.trim()) return;
    setBooked(true);
  };

  return (
    <div style={{ marginTop: 24, border: "1px solid #ccc", borderRadius: 8, padding: 20 }}>
      <button onClick={onClose} style={{ float: "right" }}>✕</button>
      <h2>{movie.title}</h2>
      <p>{movie.genre} · ⭐ {movie.rating}</p>

      {movie.seats === 0 ? (
        <p style={{ color: "red" }}>No seats available.</p>
      ) : booked ? (
        <p style={{ color: "green" }}>✓ Booked for <strong>{name}</strong>!</p>
      ) : (
        <div style={{ display: "flex", gap: 8, marginTop: 12 }}>
          <input
            placeholder="Your name"
            value={name}
            onChange={(e) => setName(e.target.value)}
            style={{ padding: "6px 10px", borderRadius: 6, border: "1px solid #ccc", flex: 1 }}
          />
          <button onClick={handleBook} disabled={!name.trim()}>Book</button>
        </div>
      )}
    </div>
  );
}
```

---

## Installing React Developer Tools

1. Open Chrome and go to the Chrome Web Store.
2. Search for **React Developer Tools**.
3. Click **Add to Chrome**.
4. Open `http://localhost:3000` — the DevTools icon in the toolbar turns colored when React is detected.

---

## Debugging with React Developer Tools

### 1. Inspect the component tree

Open Chrome DevTools → **Components** tab.

You will see:

```
App
 ├── MovieList
 └── MovieDetail (appears after clicking a movie)
       └── (input + button)
```

Click on any component to see its **props** and **state** in the right panel.

---

### 2. Inspect props on MovieList

Click **MovieList** in the tree.

In the right panel you see:

```
props
  movies: Array(3)
  onSelect: f
```

Expand `movies` to verify all 3 movies are correctly passed down from `App`.

---

### 3. Inspect state on MovieDetail

Click a movie, then click **MovieDetail** in the tree.

You will see:

```
props
  movie: { id: 2, title: "The Dark Knight", ... }
  onClose: f

state
  name: ""
  booked: false
```

Type a name in the input — watch `name` update in real time in the DevTools panel without any `console.log`.

Click **Book** — watch `booked` flip to `true` immediately in the panel.

---

### 4. Edit state directly in DevTools

In the **MovieDetail** state panel, click the pencil icon next to `booked` and set it to `true`.

The UI immediately shows the confirmation message — without clicking the button.

This is useful to test UI states without having to reproduce them manually.

---

### 5. Identify a bug — state not resetting on movie switch

**Steps to reproduce:**
1. Click "Inception" → type your name → click Book → confirmation appears.
2. Close the detail → click "The Dark Knight".

**Bug:** The booking form shows the old name and `booked` stays `true`.

**How DevTools reveals it:**
Click **MovieDetail** in the tree after switching movies. The panel shows:

```
state
  name: "John"   ← old value, not reset
  booked: true   ← still true from previous movie
```

**Fix:** Add a `useEffect` that resets local state when the movie changes.

```jsx
import { useState, useEffect } from "react";

export default function MovieDetail({ movie, onClose }) {
  const [name, setName]     = useState("");
  const [booked, setBooked] = useState(false);

  useEffect(() => {
    setName("");
    setBooked(false);
  }, [movie.id]);

  // ... rest unchanged
}
```

After the fix, switch movies and confirm in DevTools that `name` and `booked` both reset to their initial values.

---

## Issues Found and Fixed

| # | Issue | Found with | Fix |
|---|---|---|---|
| 1 | State not resetting on movie switch | Components panel → state inspection | `useEffect` on `movie.id` |
| 2 | Book button active with empty name | Components panel → props/state | `disabled={!name.trim()}` |
| 3 | Sold-out movie shows the booking form | Props panel → `movie.seats` value | Conditional rendering check |

---

## Key React DevTools Features Used

| Feature | How it was used |
|---|---|
| Components tree | Verified parent-child structure |
| Props panel | Checked data passed to each component |
| State panel | Watched `name` and `booked` update live |
| Direct state edit | Simulated `booked: true` without clicking |
| Real-time updates | Confirmed the `useEffect` fix works correctly |

---

## Final Code — After Debugging

### `App.jsx`

```jsx
import { useState } from "react";
import MovieList from "./components/MovieList";
import MovieDetail from "./components/MovieDetail";

const MOVIES = [
  { id: 1, title: "Inception",       genre: "Sci-Fi", rating: 8.8, seats: 5 },
  { id: 2, title: "The Dark Knight", genre: "Action", rating: 9.0, seats: 3 },
  { id: 3, title: "Interstellar",    genre: "Sci-Fi", rating: 8.6, seats: 0 },
];

export default function App() {
  const [selected, setSelected] = useState(null);

  return (
    <div style={{ maxWidth: 600, margin: "40px auto", padding: "0 16px" }}>
      <h1>Now Showing</h1>
      <MovieList movies={MOVIES} onSelect={setSelected} />
      {selected && <MovieDetail movie={selected} onClose={() => setSelected(null)} />}
    </div>
  );
}
```

> No changes needed — `App.jsx` was correct from the start.

---

### `components/MovieList.jsx`

```jsx
export default function MovieList({ movies, onSelect }) {
  return (
    <ul style={{ listStyle: "none", padding: 0 }}>
      {movies.map((movie) => (
        <li
          key={movie.id}
          onClick={() => onSelect(movie)}
          style={{ cursor: "pointer", padding: "10px 0", borderBottom: "1px solid #eee" }}
        >
          <strong>{movie.title}</strong> — {movie.genre} ⭐ {movie.rating}
          <span style={{ marginLeft: 12, color: movie.seats === 0 ? "red" : "green" }}>
            {movie.seats === 0 ? "Sold out" : `${movie.seats} seats`}
          </span>
        </li>
      ))}
    </ul>
  );
}
```

> No changes needed — `MovieList.jsx` was correct from the start.

---

### `components/MovieDetail.jsx` ✓ Fixed

```jsx
import { useState, useEffect } from "react";

export default function MovieDetail({ movie, onClose }) {
  const [name, setName]     = useState("");
  const [booked, setBooked] = useState(false);

  // Fix #1 — reset state when the selected movie changes
  useEffect(() => {
    setName("");
    setBooked(false);
  }, [movie.id]);

  const handleBook = () => {
    // Fix #2 — guard against empty name (also enforced via disabled prop)
    if (!name.trim()) return;
    setBooked(true);
  };

  return (
    <div style={{ marginTop: 24, border: "1px solid #ccc", borderRadius: 8, padding: 20 }}>
      <button onClick={onClose} style={{ float: "right" }}>✕</button>
      <h2>{movie.title}</h2>
      <p>{movie.genre} · ⭐ {movie.rating}</p>

      {/* Fix #3 — do not render booking form for sold-out movies */}
      {movie.seats === 0 ? (
        <p style={{ color: "red" }}>No seats available.</p>
      ) : booked ? (
        <p style={{ color: "green" }}>✓ Booked for <strong>{name}</strong>!</p>
      ) : (
        <div style={{ display: "flex", gap: 8, marginTop: 12 }}>
          <input
            placeholder="Your name"
            value={name}
            onChange={(e) => setName(e.target.value)}
            style={{ padding: "6px 10px", borderRadius: 6, border: "1px solid #ccc", flex: 1 }}
          />
          <button onClick={handleBook} disabled={!name.trim()}>Book</button>
        </div>
      )}
    </div>
  );
}
```

---

## What Changed

| File | Change | Reason |
|---|---|---|
| `MovieDetail.jsx` | Added `useEffect` on `movie.id` | Reset `name` and `booked` when switching movies |
| `MovieDetail.jsx` | Added `if (!name.trim()) return` in `handleBook` | Prevent booking with an empty name |
| `MovieDetail.jsx` | Added `movie.seats === 0` conditional | Hide booking form for sold-out movies |