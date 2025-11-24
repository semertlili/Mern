# Rick & Morty Characters Explorer 🚀

A modern React application that demonstrates **state management using Context API** by fetching and displaying characters from the Rick and Morty API. Users can filter characters by status and manage their favorite characters.

![React](https://img.shields.io/badge/React-19.2.0-blue)
![Vite](https://img.shields.io/badge/Vite-7.2.2-purple)
![Context API](https://img.shields.io/badge/State%20Management-Context%20API-green)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [State Management Architecture](#state-management-architecture)
- [Component Breakdown](#component-breakdown)
- [How It Works](#how-it-works)
- [Installation & Setup](#installation--setup)
- [Technologies Used](#technologies-used)
- [Learning Objectives](#learning-objectives)

---

## 🎯 Overview

This project is a practical demonstration of **React Context API** for global state management. It showcases how to share state across multiple components without prop drilling, using a centralized state management pattern.

The application fetches character data from the [Rick and Morty API](https://rickandmortyapi.com/), allows users to filter characters by their status (Alive, Dead, Unknown), and lets them mark characters as favorites.

---

## ✨ Features

### 1. **Character Display**
- Fetches and displays characters from the Rick and Morty API
- Beautiful grid layout with character cards
- Each card shows:
  - Character image
  - Character name
  - Status (Alive/Dead/Unknown) with color coding
  - Species information
  - Like button

### 2. **Filtering System**
- Filter characters by status:
  - **All**: Shows all characters
  - **Alive**: Shows only living characters (green status)
  - **Dead**: Shows only deceased characters (red status)
  - **Unknown**: Shows characters with unknown status (gray status)
- Active filter is highlighted with a distinct color

### 3. **Favorites Management**
- Like/Unlike characters by clicking the heart button
- Favorites sidebar shows all liked characters
- Real-time count of liked characters in the header
- Remove favorites directly from the sidebar
- Favorites persist during the session (until page refresh)

### 4. **Loading State**
- Loading indicator while fetching data from the API
- Smooth transitions when data arrives

### 5. **Responsive Design**
- Mobile-friendly layout
- Sidebar moves below on smaller screens
- Adaptive grid that adjusts to screen size

---

## 📁 Project Structure

```
gestionetat/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── CharacterCard.jsx      # Individual character card component
│   │   ├── CharacterGrid.jsx      # Grid container for all characters
│   │   ├── FavoritesSidebar.jsx   # Sidebar showing favorite characters
│   │   ├── FilterBar.jsx          # Filter buttons for status filtering
│   │   └── Header.jsx             # Top header with title and likes count
│   ├── context/
│   │   └── CharactersContext.jsx  # Global state management with Context API
│   ├── styles/
│   │   └── styles.css             # All styling for the application
│   ├── App.jsx                     # Main application component
│   ├── main.jsx                    # Application entry point
│   └── index.css                   # Base styles
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## 🧠 State Management Architecture

### Why Context API?

This project uses **React Context API** to manage global state instead of prop drilling. This means:
- State is defined once in a centralized location
- Any component can access the state without passing props through intermediate components
- Updates to state automatically re-render all subscribed components

### The CharactersContext

Located in `src/context/CharactersContext.jsx`, this is the heart of the application's state management.

#### State Variables

```javascript
const [characters, setCharacters] = useState([]);     // All characters from API
const [likedIds, setLikedIds] = useState([]);        // IDs of liked characters
const [filter, setFilter] = useState('all');         // Current filter selection
const [loading, setLoading] = useState(true);        // Loading state
```

#### Provided Functions

1. **`toggleLike(id)`**
   - Adds or removes a character ID from the liked list
   - If ID exists in `likedIds`, it removes it; otherwise, it adds it
   ```javascript
   const toggleLike = (id) => {
     setLikedIds(prev =>
       prev.includes(id)
         ? prev.filter(likedId => likedId !== id)
         : [...prev, id]
     );
   };
   ```

2. **`getLikedCharacters()`**
   - Returns array of full character objects that are liked
   - Filters `characters` array by matching IDs in `likedIds`
   ```javascript
   const getLikedCharacters = () => {
     return characters.filter(char => likedIds.includes(char.id));
   };
   ```

3. **`getFilteredCharacters()`**
   - Returns characters based on current filter
   - If filter is 'all', returns all characters
   - Otherwise, filters by matching status
   ```javascript
   const getFilteredCharacters = () => {
     if (filter === 'all') return characters;
     return characters.filter(char => char.status.toLowerCase() === filter);
   };
   ```

#### Data Fetching

On component mount, the context fetches character data:
```javascript
useEffect(() => {
  fetch('https://rickandmortyapi.com/api/character')
    .then(res => res.json())
    .then(data => {
      setCharacters(data.results);
      setLoading(false);
    });
}, []);
```

#### Custom Hook

The context provides a custom hook for easy access:
```javascript
export const useCharacters = () => {
  const context = useContext(CharactersContext);
  if (!context) {
    throw new Error('useCharacters must be used within CharactersProvider');
  }
  return context;
};
```

This hook ensures that components using it are properly wrapped in the provider.

---

## 🧩 Component Breakdown

### 1. **App.jsx** - Main Layout
```jsx
function App() {
  return (
    <div>
      <Header />
      <div className="main-container">
        <div>
          <FilterBar />
          <CharacterGrid />
        </div>
        <FavoritesSidebar />
      </div>
    </div>
  );
}
```

**Purpose**: Defines the overall layout structure
- Header at the top
- Main content area with filters and character grid
- Sidebar for favorites

**State Access**: None (pure layout component)

---

### 2. **Header.jsx** - Top Navigation
```jsx
function Header() {
  const { likedIds } = useCharacters();

  return (
    <header className="header">
      <h1>Rick & Morty Characters (Context)</h1>
      <div className="likes-badge">
        {likedIds.length} personnages likés
      </div>
    </header>
  );
}
```

**Purpose**: Displays the application title and total count of liked characters

**State Access**:
- `likedIds`: Array of liked character IDs (reads length to show count)

**Key Feature**: Badge updates automatically when likes change

---

### 3. **FilterBar.jsx** - Status Filters
```jsx
function FilterBar() {
  const { filter, setFilter } = useCharacters();
  const filters = ['all', 'alive', 'dead', 'unknown'];

  return (
    <div className="filter-bar">
      {filters.map(f => (
        <button
          key={f}
          className={`filter-btn ${filter === f ? 'active' : ''}`}
          onClick={() => setFilter(f)}
        >
          {f.charAt(0).toUpperCase() + f.slice(1)}
        </button>
      ))}
    </div>
  );
}
```

**Purpose**: Provides buttons to filter characters by status

**State Access**:
- `filter`: Current active filter (for highlighting active button)
- `setFilter`: Function to update the filter

**Key Features**:
- Capitalizes filter names for display
- Adds 'active' class to currently selected filter
- Updates global filter state on click

---

### 4. **CharacterGrid.jsx** - Character Display Container
```jsx
function CharacterGrid() {
  const { getFilteredCharacters, loading } = useCharacters();
  const filteredCharacters = getFilteredCharacters();

  if (loading) {
    return <div className="loading">Loading characters...</div>;
  }

  return (
    <div className="character-grid">
      {filteredCharacters.map(character => (
        <CharacterCard key={character.id} character={character} />
      ))}
    </div>
  );
}
```

**Purpose**: Displays filtered characters in a responsive grid

**State Access**:
- `getFilteredCharacters()`: Function that returns filtered character array
- `loading`: Boolean indicating if data is being fetched

**Key Features**:
- Shows loading message while fetching data
- Automatically updates when filter changes
- Maps each character to a CharacterCard component

---

### 5. **CharacterCard.jsx** - Individual Character
```jsx
function CharacterCard({ character }) {
  const { likedIds, toggleLike } = useCharacters();
  const isLiked = likedIds.includes(character.id);

  return (
    <div className="character-card">
      <button
        className={`like-btn ${isLiked ? 'liked' : ''}`}
        onClick={() => toggleLike(character.id)}
      >
        {isLiked ? '♥' : '♡'}
      </button>

      <img src={character.image} alt={character.name} />

      <div className="character-info">
        <div className="character-name">{character.name}</div>
        <div className={`character-status status-${character.status.toLowerCase()}`}>
          {character.status} - {character.species}
        </div>
      </div>
    </div>
  );
}
```

**Purpose**: Displays individual character information and like button

**Props**:
- `character`: Character object from the API

**State Access**:
- `likedIds`: Array to check if this character is liked
- `toggleLike`: Function to like/unlike the character

**Key Features**:
- Shows filled heart (♥) if liked, empty heart (♡) if not
- Applies different CSS classes based on character status
- Calls `toggleLike` when heart button is clicked

---

### 6. **FavoritesSidebar.jsx** - Favorites List
```jsx
function FavoritesSidebar() {
  const { getLikedCharacters, toggleLike } = useCharacters();
  const likedCharacters = getLikedCharacters();

  return (
    <div className="favorites-sidebar">
      <h2>Mes Favoris ({likedCharacters.length})</h2>

      {likedCharacters.length === 0 ? (
        <p style={{ color: '#95a5a6' }}>Aucun favori</p>
      ) : (
        likedCharacters.map(character => (
          <div key={character.id} className="favorite-item">
            <img src={character.image} alt={character.name} />
            <span>{character.name}</span>
            <button onClick={() => toggleLike(character.id)}>
              ✖
            </button>
          </div>
        ))
      )}
    </div>
  );
}
```

**Purpose**: Shows a list of all favorite characters in a sidebar

**State Access**:
- `getLikedCharacters()`: Function that returns full character objects for liked IDs
- `toggleLike`: Function to remove from favorites

**Key Features**:
- Shows "Aucun favori" message when no favorites exist
- Displays thumbnail, name, and remove button for each favorite
- Clicking ✖ removes the character from favorites
- Count updates automatically

---

### 7. **main.jsx** - Application Entry Point
```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <CharactersProvider>
      <App />
    </CharactersProvider>
  </React.StrictMode>
);
```

**Purpose**: Renders the application and wraps it in the Context Provider

**Key Feature**: The `CharactersProvider` wraps the entire app, making the context available to all components

---

## ⚙️ How It Works

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     CharactersProvider                       │
│  (Global State Container)                                    │
│                                                              │
│  State:                                                      │
│  • characters: []        ← Fetched from API on mount        │
│  • likedIds: []          ← User interactions                │
│  • filter: 'all'         ← User selections                  │
│  • loading: true         ← API fetch status                 │
│                                                              │
│  Functions:                                                  │
│  • toggleLike(id)        ← Add/remove from favorites        │
│  • getLikedCharacters()  ← Get full favorite objects        │
│  • getFilteredCharacters() ← Get filtered character list    │
│  • setFilter(filter)     ← Update active filter             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ├── Provides state & functions to:
                              │
        ┌─────────────────────┼─────────────────────────┐
        │                     │                         │
        ▼                     ▼                         ▼
   ┌─────────┐         ┌──────────┐            ┌──────────────┐
   │ Header  │         │FilterBar │            │CharacterGrid │
   └─────────┘         └──────────┘            └──────────────┘
        │                     │                         │
   Uses likedIds         Uses filter             Uses getFiltered
   for count            & setFilter              & loading
                                                      │
                                              Maps to ▼
                                           ┌──────────────┐
                                           │CharacterCard │
                                           └──────────────┘
                                                   │
                                              Uses likedIds
                                              & toggleLike
                                              
                                ┌──────────────────┐
                                │FavoritesSidebar  │
                                └──────────────────┘
                                        │
                                Uses getLikedCharacters
                                & toggleLike
```

### Step-by-Step User Interaction Flow

#### 1. **Application Initialization**
```
User opens app
    ↓
main.jsx renders App wrapped in CharactersProvider
    ↓
CharactersProvider runs useEffect hook
    ↓
Fetches data from https://rickandmortyapi.com/api/character
    ↓
Sets characters state with API results
    ↓
Sets loading to false
    ↓
All components re-render with data
```

#### 2. **Filtering Characters**
```
User clicks "Alive" filter button
    ↓
FilterBar calls setFilter('alive')
    ↓
Context updates filter state
    ↓
CharacterGrid re-renders
    ↓
Calls getFilteredCharacters()
    ↓
Returns only characters where status === 'alive'
    ↓
Grid displays only alive characters
```

#### 3. **Liking a Character**
```
User clicks heart on a character card
    ↓
CharacterCard calls toggleLike(character.id)
    ↓
Context checks if ID is in likedIds array
    ↓
If not present: adds ID to array
If present: removes ID from array
    ↓
likedIds state updates
    ↓
All components using likedIds re-render:
    • CharacterCard shows filled/empty heart
    • Header updates count
    • FavoritesSidebar updates list
```

#### 4. **Viewing Favorites**
```
User looks at sidebar
    ↓
FavoritesSidebar calls getLikedCharacters()
    ↓
Function filters characters array by likedIds
    ↓
Returns array of complete character objects
    ↓
Maps each to a favorite-item div
    ↓
Displays thumbnail, name, and remove button
```

#### 5. **Removing from Favorites**
```
User clicks ✖ in sidebar
    ↓
FavoritesSidebar calls toggleLike(character.id)
    ↓
Context removes ID from likedIds
    ↓
All subscribed components update:
    • Character card heart becomes empty
    • Sidebar removes item
    • Header count decreases
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation Steps

1. **Clone or download the project**
   ```bash
   cd gestionetat
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   - The app will typically run on `http://localhost:5173`
   - Vite will display the exact URL in the terminal

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

---

## 🛠 Technologies Used

### Core Technologies
- **React 19.2.0**: UI library for building component-based interfaces
- **Vite 7.2.2**: Fast build tool and development server
- **Context API**: Built-in React state management solution

### Development Tools
- **ESLint**: Code linting and quality checks
- **React Hooks**: useState, useEffect, useContext for state and lifecycle management

### External APIs
- **Rick and Morty API**: Free REST API providing character data
  - Endpoint used: `https://rickandmortyapi.com/api/character`
  - No authentication required
  - Returns paginated character data

### Styling
- **Pure CSS**: Custom styling with modern CSS features
  - CSS Grid for responsive layouts
  - Flexbox for component alignment
  - CSS transitions for smooth animations
  - Media queries for responsive design

---

## 📚 Learning Objectives

This project demonstrates several important React concepts:

### 1. **Context API for State Management**
- Creating a context with `createContext()`
- Providing context with `<Provider>` component
- Consuming context with `useContext()` hook
- Creating custom hooks for context access

### 2. **React Hooks**
- **useState**: Managing local component state
- **useEffect**: Side effects and API calls
- **useContext**: Accessing global state
- **Custom hooks**: Creating reusable logic (useCharacters)

### 3. **Component Composition**
- Breaking UI into reusable components
- Props vs Context for data passing
- Component hierarchy and structure

### 4. **API Integration**
- Fetching data from REST APIs
- Handling loading states
- Processing and displaying API data

### 5. **State Management Patterns**
- Centralized state management
- Derived state (computed values)
- State updates and immutability
- Avoiding prop drilling

### 6. **User Interaction Handling**
- Click events and callbacks
- Conditional rendering
- Dynamic styling based on state

### 7. **Responsive Design**
- Mobile-first approach
- Flexible layouts with CSS Grid
- Adaptive components

---

## 🎨 Design Features

### Color Scheme
- **Primary Background**: `#1a1a2e` (Dark blue-black)
- **Secondary Background**: `#16213e` (Darker blue)
- **Accent Color**: `#00d9ff` (Bright cyan)
- **Status Colors**:
  - Alive: `#2ecc71` (Green)
  - Dead: `#e74c3c` (Red)
  - Unknown: `#95a5a6` (Gray)
- **Like Button**: `#ff6b6b` (Coral red)

### Typography
- System font stack for native look
- Font weights: Regular (400), Medium (500), Bold (700)

### Animations & Transitions
- Card hover effects with lift and glow
- Button scale effects
- Smooth color transitions
- Filter button active state animations

### Layout
- Maximum width: 1400px (centered)
- Grid: Auto-fill with 250px minimum column width
- Responsive breakpoint: 768px

---

## 🔍 Key Takeaways

### Why This Project Matters

1. **Real-world State Management**: Demonstrates practical use of Context API in a realistic scenario
2. **API Integration**: Shows how to fetch and manage external data
3. **Component Architecture**: Illustrates proper component separation and responsibilities
4. **User Experience**: Implements common UI patterns (filtering, favoriting, responsive design)

### Common Patterns Demonstrated

- **Custom Hooks**: Encapsulating context logic
- **Derived State**: Computing values from existing state instead of storing duplicates
- **Conditional Rendering**: Showing different UI based on state
- **Event Handling**: Managing user interactions
- **Loading States**: Providing feedback during async operations

### Best Practices Applied

✅ Single Responsibility: Each component has one clear purpose  
✅ DRY Principle: Reusable components and functions  
✅ Separation of Concerns: Logic in context, presentation in components  
✅ Semantic HTML: Proper use of HTML elements  
✅ Accessibility: Alt text for images, semantic button elements  
✅ Error Handling: Context usage validation  
✅ Clean Code: Consistent naming, clear structure  

---

## 📝 Notes

- **State Persistence**: Favorites are stored in memory and reset on page refresh. To persist them, you could use localStorage or a backend API.
- **API Limitations**: The app currently fetches only the first page of characters (20 characters). Pagination could be added for more characters.
- **Error Handling**: The current implementation doesn't handle API errors. Consider adding try-catch blocks and error states for production use.

---

## 🤝 Contributing

Feel free to fork this project and experiment with:
- Adding search functionality
- Implementing localStorage for persistence
- Adding pagination for more characters
- Creating character detail modals
- Adding sorting options
- Implementing dark/light theme toggle

---

## 📄 License

This project is for educational purposes.

---

**Built with ❤️ using React and Context API**
