The serialization system provides functions for saving and loading binary data to and from files.
The binary data is saved and loaded directly to the file without version checking of any kind.

<br><br/>

> The serialization system can be accessed though the following singleton.
```c++
extern Serialization Serializer;

Serializer.
```


<br><br/>

## Serialization

> Save a buffer of a given size to a file.
```c++
bool Serializer.Serialize(std::string filename, void* buffer, unsigned int size);
```

> Load a file into a buffer of a given size.
```c++
bool Serializer.Deserialize(std::string filename, void* buffer, unsigned int size);
```


