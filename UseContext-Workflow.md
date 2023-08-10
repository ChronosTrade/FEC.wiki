## Using `useContext` in React Modules

### 1. Setting Up the Context:
Before you can use context, you can create one.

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
Share setter in Context to modify data from different context.