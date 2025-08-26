新增：

- ~~GenerateStorageOptions()~~

  入参：DbAdapterSecurityLevel ----> DistributedKv::SecurityLevel

  返回值：AccountDataStorageOptions ----> DbAdapterOptions

​	（不需要，直接删除差异，只使用DbAdapterOptions，需要时将DbAdpterOptions转化为AccountDataStorageOptions）

- ConvertEntriesToAdapter()

  kvstore中实现时将OHOS::DistributedKv::Entry转为DbAdapterEntry

  item.value.ToString()

  item.key.ToString()

- ConvertEntries()

  上面的反过来

- GetEntries

  key

  GetEntries()

  OHOS::DistributedKv::Entry ----> DbAdapterEntry

  OHOS::DistributedKv::Status ----> DbAdapterStatus

- GetSingleKvStore

​	DbAdapterOptions ----> OHOS::DistributedKv::Options

​	GetSingleKvStore()

​	OHOS::DistributedKv::Status ----> DbAdapterStatus

- Get

  key:string ----> OHOS::DistributedKv::Key

  value:OHOS::DistributedKv::Value ----> string

  OHOS::DistributedKv::Status ----> DbAdapterStatus

- Delete

  key:string ----> OHOS::DistributedKv::Key

​	OHOS::DistributedKv::Status ----> DbAdapterStatus

- Put

- DeleteKvStore() 见account_data_storage.cpp
- MoveData() 见 account_data_Storage.cpp
- StartTransaction()
- Commit()
- Rollback()