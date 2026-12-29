# go-mqtt-storage

[![Go Reference](https://pkg.go.dev/badge/github.com/timzifer/go-mqtt-storage.svg)](https://pkg.go.dev/github.com/timzifer/go-mqtt-storage)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Typed values over MQTT 5 for Go: observe topics, get Go values instead of bytes, and write back to the topic a
value came from. Built on [paho.golang](https://github.com/eclipse/paho.golang), which reconnects by itself.

```sh
go get github.com/timzifer/go-mqtt-storage
```

```go
import (
	storage "github.com/timzifer/go-mqtt-storage"
	"github.com/timzifer/go-mqtt-storage/serializer"
)

store, err := storage.NewStorage(ctx, storage.Config{BrokerURLs: []string{"mqtt://localhost:1883"}})
if err != nil {
	return err
}
defer store.Close(ctx)

// One serializer for each type you observe.
err = storage.RegisterSerializer[string](store, &serializer.StringSerializer{})

err = storage.Observe[string](store, "home/{room}/light", storage.ReceiveFn(func(v storage.Value[string]) error {
	fmt.Println(v.Keys()["room"], v.Get())
	if v.Get() == "toggle" {
		return v.Set("on") // publishes to the same topic
	}
	return nil
}))
```

- **Topics:** `{name}` stands for one level and appears in `Keys()` under its name. `+` and `#` work as in MQTT;
  their keys are called `level0`, `level1` and so on, after their position.
- **Serializers:** strings, integers, floats and JSON are in the package `serializer`. Your own type implements
  `serializer.Serializer[T]`.

## License

[MIT](LICENSE)
