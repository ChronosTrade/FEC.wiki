## Using `useContext` in React Modules

[Official Doc](https://react.dev/reference/react/useContext)

### 1. Setting Up the Context:
Create a context module in a separate file.

```jsx
import { createContext } from 'react';

const ContextName = createContext();

export default ContextName;
```

### 2. Provide the Context:
Wrap your components with the created context's Provider. This is typically done in a higher-level component.

```jsx
import ContextName from './path-to-context-file';

const ParentComponent = () => {
  const sharedData = {
    // your shared data here...
  };

  return (
    <ContextName.Provider value={sharedData}>
      {/* child */}
    </ContextName.Provider>
  );
}
```

### 2.5 A Bit Extra with UseMemo (also required by airbnb eslint):
Use useMemo to wrap the data to memoize the context value. This way, the context value is recalculated only when totalRatings or setTotalRatings changes, preventing unnecessary re-renders in context consumers.
```jsx
  const sharedData = useMemo(() => {
    return { totalRatings, setTotalRatings };
  }, [totalRatings, setTotalRatings]);
```


### 3. Consuming the Context:
In child component, or nested component, you can access the shared data using the `useContext`.

```jsx
import React, { useContext } from 'react';
import ContextName from './path-to-context-file';

const ChildComponent = () => {
  const contextData = useContext(ContextName);

  return <div>{use contextData here}<div>
}
```

### 4. Modifying the Context:
Share setter in Context to modify data from different contexts.