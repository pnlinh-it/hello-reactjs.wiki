- Component will re-render each time `useSate` change.
- Child component re-render each time parent re-render.
```ts
function App() {
  return <CountDisplay />;
}

const CountDisplay = function () {
  console.log('CountDisplay render');
  return <h1>Hello</h1>;
};

export default CountDisplay;
```
- To avoid this we use `React.memo`
```ts
export default React.memo(CountDisplay);
```

- Use `React.memo` with `number props`: Add memo condition.
```ts
function App() {
  const [count, setCount] = useState(0);
  return (
    <>
      <input value={count} onChange={(event) => setCount(+event.target.value)} />
      <CountDisplay count={count} />
    </>
  );
}

// CountDisplay will render only when count change from odd to even or versa:
const CountDisplay = function (pops: { count: number }) {
  console.log('CountDisplay render');
  return <h1>{pops.count}</h1>;
};

export default React.memo(
  CountDisplay,
  (prevProps, nextProps) => prevProps.count % 2 === nextProps.count % 2,
);
```

- Use `React.memo` with `function props`: Use `useCallback`.
  - When state change, parent component will re-render ➡ `handleClick` will create new ➡ `CountDisplay` will re-render.
  - So we need to use `useCallback` and `React.memo`.
  - `CountDisplay` **<ins>will not</ins>** re-render if `count` is change. 
  - `CountDisplay` **<ins>still**</ins> re-render if `loading` is change. 
```ts
function App() {
  const [count, setCount] = useState(0);
  const [loading, setLoading] = useState(false);

  const handleClick = useCallback(() => {
    setLoading(!loading);
  }, [loading]);

  return (
    <>
      <input value={count} onChange={(event) => setCount(+event.target.value)} />
      <CountDisplay onClick={handleClick} />
    </>
  );
}

interface Props {
  onClick: () => void;
}
const CountDisplay = function (pops: Props) {
  console.log('CountDisplay render');
  return <button onClick={pops.onClick}>Click me</button>;
};
export default React.memo(CountDisplay);
```