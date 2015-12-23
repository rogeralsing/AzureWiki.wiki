```csharp
        public class CustomerEntity : TableEntity
        {
            public CustomerEntity(string lastName, string firstName)
            {
                PartitionKey = lastName;
                RowKey = firstName;
            }
        }

        static void Main(string[] args)
        {
            CloudStorageAccount storageAccount = CloudStorageAccount.Parse("connection string");
            var tableClient = storageAccount.CreateCloudTableClient();
            var table = tableClient.GetTableReference("rogerlabbtable");

            TableBatchOperation bo = new TableBatchOperation();
            for (int i = 0; i < 100; i++)
            {
                bo.Add(TableOperation.Insert(new CustomerEntity("Foo", "Bar" + i)));
            }
            table.ExecuteBatch(bo);
            //or
            table.Execute(TableOperation.Insert(new CustomerEntity("Foo", "Bar")));
```