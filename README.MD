> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

For hub usage and updates, refer to the help documentation. For more information, see: [https://mp.weixin.qq.com/s/4oh9DEEUkv1gk4KoCcGhtQ](https://mp.weixin.qq.com/s/4oh9DEEUkv1gk4KoCcGhtQ)

Hikyuu Strategy Repository

+ ind — indicator components
+ part — strategy components
  + af — asset allocation strategies
  + se — stock selection strategies
  + ev — market environment judgment strategies
  + cn — system validity strategies
  + sg — signal indicators
  + pg — profit target strategies
  + st — stop-loss/take-profit strategies
  + sp — slippage spread algorithms
+ sys — trading system strategies
+ prtflo — portfolio strategies
+ other — other

## Create a Component Implemented in Pure Python

Run the create command in setup.py. The -t argument specifies the component type, and -n specifies the component name. The following creates an indicator component named example:

```shell
python setup.py create -t ind -n example
```

## Create a Component Implemented in C++

### Build Environment Preparation

1. The corresponding C++ compiler is installed
2. xmake is installed
3. hikyuu is installed

### Create the Component

When using the create command in setup.py to create the corresponding component, explicitly specify it with the -cpp argument, for example:

```shell
python setup.py create -t ind -n example -cpp
```

This creates the corresponding directory and related files under the specified category directory.

In the generated files, modify export.cpp and implement your own logic there (that is, the implementation of "my_part"). You can refer to the moving average system condition implementation under cn/ma. In addition, you can modify the help description for part() in part.py. Do not modify the other generated files.

For complex implementations, you can add other C++ source files.

### Compile the Component

Use the build command to compile the specified component, for example:

```shell
python setup.py build -t ind -n example
```

Use the buildall command to compile all C++ components, for example:

```shell
python setup.py buildall
```

Clean Components

Use the clear and clearall commands to clean. Their usage is the same as the build and buildall commands.

## Delete a Component

Simply delete the corresponding directory manually.

## Notes on C++ Components

When you first download the hub repository, existing C++ components are not compiled automatically and cannot be used. You need to run the following command to update them according to your current system environment, and then compile them before use.

Run the update command to update the build settings for all existing C++ components according to the current system environment:

```shell
python setup.py update
```

Compile all C++ components:

```shell
python setup.py buildall
```

## Use C++ Components in hikyuu.interactive

The relevant commands from the hub setup.py are wrapped in hikyuu.interactive. Call them with build_hub, for example:

```python
from hikyuu.interactive import *
build_hub('default', 'update')
build_hub('default', 'buildall')
build_hub('default', 'create -t ind -n example')
```

Note:

On Windows, dynamic libraries cannot be replaced while in use, so you may need to run the build from the directory where the hub repository is located.

## Test Components

Every component created with the create command also creates a test.py file, where you can write the corresponding test code.

Use the test command to run a component test, for example:

```shell
python setup.py test -t part_type -n part_name
```

Use the testall command to run all component tests, for example:

```shell
python setup.py testall
```

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
