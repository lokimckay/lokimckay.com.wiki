# Docs

# Adding icons through Icomoon

1. Use selection.json generated from http://icomoon.io/app
1. Add your desired icons, select from ready library or add custom svg's
1. Once done click Generate Font
1. Click Download
1. Unzip package and grab your `selection.json`

```jsx
import iconSet from "somewhere/selection.json";
import IcoMoon, { iconList } from "react-icomoon";
```

Then

```jsx
<IcoMoon iconSet={iconSet} color="#444" size={100} icon="shower" />
```