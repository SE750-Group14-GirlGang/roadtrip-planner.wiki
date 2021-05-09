## File Structure Convention Followed
Generally:
```
MyComponent/
|--- SubComponent/
|--- --- MySubComponent.jsx
|--- --- MySubComponent.module.css
|--- --- MySubComponent.styles.js
|--- ...
|--- MyComponent.js
|--- MyComponent.module.css
```
Top level components should only import SubComponents from one directory below. Subcomponents should not import from Components above them in the hierarchy.

If a component is reused by multiple components, it can be moved to the `components/commons` folder.

## High Level Structure
```
src
|--- App
|--- auth
|--- components
|--- contexts
|--- hooks
|--- pages
|--- utils
index.js
```
### `App`
Contains top level App component used by index.js
### `auth`
Functionality related to auth0 connectivity
### `components`
Contains all application components
### `contexts`
Context and ContextProviders
### `hooks`
Custom hooks. Axios call wrappers (`useGet`, `usePatch`, `usePost`, `usePut`)
### `pages`
Application pages and routing
### `utils`
Utility functions


