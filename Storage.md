
* A single entry is called a `Task`.
* A startup and shutdown cycle is called a `Shift`.
* A cron job periodically calls `im --ping` to update the `Shift`.
* Storage will be implemented using flat files.

```
im/
  tags
  lock
  records/
    <year>/
      <month>/
        <workday>
```

* `tags` file will be a text file with each tag on its own line.
* `workday` files will be json with the following format.
* `lock` file is a global pid lockfile.

``` json
{
  "start": "2015-02-05T10:01:50-05:00",
  "end": "2015-02-05T10:01:50-05:00",
  "records": [
    {
      "time": "2015-02-05T10:01:50-05:00",
      "description": "<description>",
      "tags": ["<tag>", "<tag>"]
    }
  ]
}
```