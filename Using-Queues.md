```csharp
CloudStorageAccount storageAccount = CloudStorageAccount.Parse("Connection string from portal");

var queueClient = storageAccount.CreateCloudQueueClient();
var queue = queueClient.GetQueueReference("rogerlabbqueue");
var messages = queue.GetMessages(10);
foreach (var message in messages)
{
    Console.WriteLine(message.AsString);
    queue.DeleteMessage(message);
}
```