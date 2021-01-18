# WhitCat using MVC technology

```
.
├── Config
│   └── Configuration.sample.php
├── Controller
├── Core
│   ├── cmd.php
│   ├── Controllers.php
│   ├── Dispatcher.php
│   ├── Functions.php
│   ├── Includes.php
│   ├── Migrate.php
│   ├── Model.php
│   ├── Router.php
│   └── Sessions.php
├── Debug
│   └── style-debug.css
├── Js
├── Layout
│   ├── Error
│   │   ├── e301.php
│   │   ├── e403.php
│   │   ├── e404.php
│   │   └── e500.php
│   └── View
│       ├── Admin.php
│       └── Default.php
└── Model
    └── Migrate
```

## CLI (command on line)

- show help:
```sh
    php Core/cmd.php help
```

- for generate file Model database:
```batch
   php Core/cmd.php g model name_model
```

- for generate controllers:
```batch
   php Core/cmd.php g controller name_controller
```
- for destroy controller:
```batch
   php Core/cmd.php destroy controller name_controller
```
- for destroy model:
```batch
   php Core/cmd.php destroy model name_model
```
- list routes:
```batch
   php Core/cmd.php list router
```
- list configuration:
```batch
   php Core/cmd.php list config
```
