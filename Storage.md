A simple file structure.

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