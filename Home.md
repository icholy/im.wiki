* Keeps track of when your computer was turned on and off.
* Can run a webserver with a calendar view.
* Makes you look busier than you actually are.
* Treats words prefixed with `@` as tags.
* Tab completes existing tags.

![](https://github.com/icholy/im/raw/master/records.png)

## UI

Entering Tasks:

``` sh
$ im <description>
$ im refactoring Foo controller in @app
$ im listening to @dubstep on @youtube
$ im slacking
```

Starting Web Interface:

``` sh
$ im --web
```

Updating Workday:

``` sh
$ im --ping
```

List Tags (used by tab completion script):

``` sh
$ im --tags
```

Query Interface:

* When invoked with no arguments, `im` displays some history.
* Defaults to showing a months worth of data unless a day is specified
* `<year>` and `<month>` default to the current year and month.

``` sh
$ im -y <year> -m <month> -d <day>
```

## Stop Gap

I need to start using something right now so I wrote a shell script that writes tasks to a log file.
This will let me test out different interface ideas before writing the real thing.