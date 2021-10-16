### How it work?
- Our `ThemeContext` has two fields with default value. They will be overrided at `<ThemeProvide>` by set `<ThemeContext.Provider value={value}>`.
  - `theme: 'dark'`: Current theme.
  -  `setTheme: (newTheme: string) => {}`: A function that allow to change current theme. At `<ThemeProvide>` it will be replace. It can be change a value in memory by use `useSate` or change a value in local storage by use `useLocalStorage`.
  - https://github.com/amplication/amplication/blob/master/packages/amplication-client/src/Layout/ThemeProvider.tsx#L16

```ts
// ThemeContext.ts

import React from 'react';

const ThemeContext = React.createContext({
  theme: 'dark',
  setTheme: (newTheme: string) => {
    // It will never invoke, because it will be override in ThemeProvider component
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

  // Here we set value for ThemeContext by use useSate. We can use localStorage here.
  const [theme, setTheme] = useState('dark');
  const value = { theme, setTheme };

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```
Update `App.tsx`
```tsx
// App.tsx

function App() {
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
