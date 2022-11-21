## Write test cases in postman
* [JSON Schema](https://json-schema.org/understanding-json-schema/reference/object.html)
```
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Your test name", function () {
    var jsonData = pm.response.json();
    pm.expect('Bret').to.eql(jsonData.username);
});

var schema = {
  "type": "object",
  "properties": {
    "id": { "type": "number" },
    "email": { "type": "string" }
  },
  "required": ["id", "email"],
};

var data1 = pm.response.json();
pm.test('Schema is valid', function () {
    pm.expect(tv4.validate(data1, schema)).to.be.true;
});

```


## Run postman collection in command line with [newman](https://www.npmjs.com/package/newman)

```
$newman run swpark.postman_collection.json -r cli,junit
$newman run swpark.postman_collection.json -r cli,junit --reporter-junit-export outputfile.xml
```