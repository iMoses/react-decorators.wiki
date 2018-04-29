## Overview
At the core of the `@classNames` and `@cssModules` decorators lies a core method called `propertiesTransformer`.

```
propertiesTransformer(Component, function(props) {
    if (props.className) {
        props.className = _classNames(splitStrings(props.className));
    }
});
```