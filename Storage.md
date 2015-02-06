
* A single entry is called a `Task`.
* A startup and shutdown cycle is called a `Day`.
* A cron job periodically calls `im -ping` to update the `Day`.
* Storage will be implemented using flat files.

```
im/
  tags
  lock
  tasks/
    <year>/
      <month>/
        <day>.json
```

* `tags` file will be a text file with each tag on its own line.
* `workday` files will be json with the following format.
* `lock` file is a global pid lockfile.

``` json
{
  "Start": "2015-02-05T10:01:50-05:00",
  "End": "2015-02-05T10:01:50-05:00",
  "Tasks": [
    {
      "Time": "2015-02-05T10:01:50-05:00",
      "Desc": "<description>",
      "Tags": ["<tag>", "<tag>"]
    }
  ]
}
```