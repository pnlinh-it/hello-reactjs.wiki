```ts
// ThemeContext.ts

import React from 'react';

const ThemeContext = React.createContext({
  theme: 'dark',
  setTheme: (newTheme: string) => {
    console.log(newTheme);
  },
});

export default ThemeContext;
```

```tsx
// ThemeToggle.tsx

import React from 'react';
import ThemeContext from './ThemeContext';

export default function ThemeToggle() {
  const { theme, setTheme } = React.useContext(ThemeContext);

  function handleToggleTheme() {
    setTheme(theme === 'dark' ? 'light' : 'dark');
  }

  return <button onClick={handleToggleTheme}>Change theme</button>;
}
```

```tsx
// ThemeDisplay.tsx

export default function ThemeDisplay() {
  const { theme } = useContext(ThemeContext);

  return <label>Current theme: {theme}</label>;
}
```

```tsx
// App.tsx

function App() {
  const [theme, setTheme] = useState('dark');
  const value = { theme, setTheme };

  return (
    <ThemeContext.Provider value={value}>
      <div className="App">
          <ThemeToggle />
          <ThemeDisplay />
      </div>
    </ThemeContext.Provider>
  );
}
```
Now we will create `ThemeProvider` component to wrap ` <ThemeContext.Provider>` and some logic. 
```tsx
// ThemeProvider.tsx

import React, { useState } from 'react';
import ThemeContext from './ThemeContext';
type Props = {
  children: React.ReactNode;
};
export default function ThemeProvider({ children }: Props) {
  const [theme, setTheme] = useState('dark');
  const value = { theme, setTheme };

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```
Update `App.tsx`
```tsx
// App.tsx

function App() {
  const [theme, setTheme] = useState('dark');
  const value = { theme, setTheme };

  return (
    <ThemeProvider>
      <div className="App">
          <ThemeToggle />
          <ThemeDisplay />
      </div>
    </ThemeProvider>
  );
}
```