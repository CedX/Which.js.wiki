This package provides the `which(command: string)` function, allowing to locate a command in the system path.

This function takes the name of the command to locate, and returns a `ResultSet` with the three following methods :

- `all()` : get all instances of the searched command.
- `first()` : get the first instance of the searched command.
- `stream()` : get a stream of instances of the searched command.

### **all()**: Promise&lt;string[]&gt;
The `ResultSet.all()` method returns a `Promise` that resolves with the absolute paths of all instances of an executable found in the system path.
If the executable could not be located, the promise rejects.

```javascript
import console from "node:console";
import which from "@cedx/which";

try {
  const paths = await which("foobar").all();
  console.log('The "foobar" command is available at these locations:');
  paths.forEach(path => console.log(`- ${path}`));
}
catch (error) {
  console.error(error.message);
}
```

### **first()**: Promise&lt;string&gt;
The `ResultSet.first()` method returns a `Promise` that resolves with the absolute path of the first instance of an executable found in the system path.
If the executable could not be located, the promise rejects.

```javascript
import Which;
using tink.CoreApi;

function main() which("foobar").first().handle(outcome -> switch outcome {
  case Success(path): Sys.println('The "foobar" command is located at: $path');
  case Failure(error): Sys.println(error.message);
});
```

### **stream()**: RealStream&lt;String&gt;
The `ResultSet.stream()` method returns a `RealStream` that yields the absolute path of the instances of an executable found in the system path.

```javascript
import Which;
import tink.streams.Stream.Handled;
using tink.CoreApi;

function main() which("foobar").stream().forEach(path -> {
  Sys.println('The "foobar" command is located at: $path');
  Handled.Resume;
});
```

## Options
The behavior of the `which(command: string, options?: Partial<FinderOptions>)` function can be customized using the following options.

### **extensions**: string[]
An array of strings specifying the list of executable file extensions.
On Windows, defaults to the list of extensions provided by the `PATHEXT` environment variable.

```javascript
which("foobar", {extensions: [".foo", ".exe", ".cmd"]});
```

> The `extensions` option is only meaningful on the Windows platform, where the executability of a file is determined from its extension.

### **paths**: string[]
An array of strings specifying the system paths from which the given command will be searched.
Defaults to the list of directories provided by the `PATH` environment variable.

```javascript
which("foobar", {paths: ["/usr/local/bin", "/usr/bin"]});
```