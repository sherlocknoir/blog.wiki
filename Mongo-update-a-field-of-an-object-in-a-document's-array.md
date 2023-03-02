### Mongo update a field of an object in a document's array
We have a collection **files** as follows:
```json
{
  "fileId": "1111111",
  "updateDate": "2019-12-21T16:56:39.889",
  "notes": [
      {
          "creationDate": "2018-12-21T16:56:39.889",
          "description": "zzzzzz"
      }
  ]
}
```
we want to select the file which matches the given fileId and given notes.creationDate.
So the mongo query would be like this:
```
      db.getCollection('files').update(
          {fileId: "1111111",
           notes:{$elemMatch: {creationDate: new Date("2018-12-21T15:56:39.889Z")}}},
          {$set: {"notes.$.description": "zzzzzz"}}
      )
```
With Java SpringData MonogoOperations, we want to do the same operation, also we need to update the attribute **updateDate** everytime we update the **file** document , that would be like as follows:
```java
 Query query = new Query(new Criteria().andOperator(
        Criteria.where("fileId").is("xxxxxxxx"),
        Criteria.where("notes").elemMatch(Criteria.where("creationDate").is(LocalDateTime.parse("2018-12-21T16:56:39.889")))
    ));
    Update updateNoteRequest = UpdateCustom.getUpdateCustom().set("notes.$.description", noteDescription);
    mongoOperations.updateFirst(query, updateNoteRequest, COLLECTION_NAME);
```
```java
public class UpdateCustom extends Update {
  public static Update getUpdateCustom() {
    return new Update().set("updateDate", LocalDateTime.now());
  }
}
```