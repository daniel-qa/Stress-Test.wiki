
[Test script examples](https://learning.postman.com/docs/writing-scripts/script-references/test-examples/)

這時候使用右手邊的 Test Scripts 來建立測試，測試code如下

postman 的測試 code 都是由 javascript 所撰寫
```
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("first data id is 1", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData[0].id).to.eql("1");
});

pm.test("it has 15 records", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.length).to.eql(15);
});
```
以上測試 Code 主要判斷
```
response 的 status 是否為 200
第一筆資料的 id 是否為 1
總筆數是否為15筆資料
```