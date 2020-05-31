# Available widgets

### FlusmicBuilder
A simple way to create widgets depending on the state of fetching.

```dart
FlusmicBuilder(
    baseUrl: <yourEndpoint>,
    builder: (context, result) => result.map(
        init: (s) => Container(),
        loading: (s) => CircularProgressIndicator(),
        error: (s) => Center(child: Text('Hi! I\'m an error :(')),
        loaded: (s) => Center(child: Text('Hi! I loaded all the data :)'))),
    predicates: []);
```