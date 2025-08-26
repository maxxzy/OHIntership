## CreateOsAccount

#### interfaces/innerkits/osaccount/native/include/os_account_manager.h

CreateOsAccount的三种接口

#### framework/osaccount/native/src/os_accout_manager.cpp

调用OsAccount类的GetInstance创建一个唯一实例并调用其CreateOsAccount方法

#### framework/osaccount/core/src/os_account.cpp

实现了CreateOsAccount的两个实现

***<u>CreateOSAccount</u>***

1. 参数验证

2. GetOsAccountProxy()获取服务端代理proxy_

   ```c++
   sptr<IRemoteObject> object = OhosAccountKitsImpl::GetInstance().GetOsAccountService();
   object->AddDeathRecipient(deathRecipient_)
   proxy_ = iface_cast<IOsAccount>(object);
   ```

3. 调用服务端的实现

   ```c++
   auto errCode = proxy->CreateOsAccount(name, typeValue, stringRawData);
   ```

#### services/accountmgr/src/osaccount/os_account_manager_services.cpp

ValidateAccountCreateParamAndPermission() 一些检查，localNameSize等

innerManager_.CreateOsAccount()  IInnerOsAccountManager类CreateOsAccount()实现

#### services/accountmgr/src/osaccount/inner_os_account_manager.cpp

两个CreateOsAccount实现

***<u>CreateOsAccount()</u>***

1. IsCreationAllowed()

2. CheckSaCall() && CheckAndCleanOsAccounts()

3. PrepareOsAccountInfo()

   生成ID

   GetConstraintsByType () 根据type获取约束

   InputFileByPathAndContent()创建目录

4. SendMsgForAccountCreate()

5. RemoveLocalIdToOperating --------- opreratingId_.erase()

***<u>SentMsgForAccountCreate()</u>***

1. SendToStorageAccountCreate() //通知存储创建账号目录、密钥

   ```c++
   retry: InnerSendToStorageAccountCreate() 
   --- proxy->PrepareAddUser(userId, CRYPTO_FLAG_EL1 | CRYPTO_FLAG_EL2);
   //proxy = iface_cast<StorageManager::IStorageManager>(remote)
   ```

2. OsAccountStaticSubscriberManager :: Publish()

   遍历state对应的Subscribers(后台task) ------ PublishToSubscriber() 调subscriber(StaticSubscriber类)的callback函数

3. SendToBMSAccountCreate() //为新账号安装预置应用

   ```c++
   retry: BundleManagerAdapter :: CreateNewUse()
   ----- bundleUserMgrProxy = proxy->GetBundleUserMgr();
   ----- bundleUserMgrProxy->CreateNewUser(userId, disallowedHapList, allowedHapList);
   //proxy = iface_cast<AppExecFwk::IBundleMgr>(remoteObj)
   ```

4. SetIsCreateCompleted(true)

5. UpdateOsAccount()

6. SendToStorageAccountCreateComplete()

   ```c++
   retry: InnerSendToStorageAccountCreateComplete()
   ----- proxy->CompleteAddUser(localId);
   //proxy = iface_cast<StorageManager::IStorageManager>(remote)
   ```

7. ReportOsAccountLifeCycle()

   HiSysEventWrite();

8. SendToCESAccountCreate()

   OHOS::EventFwk::CommonEventManager::PublishCommonEvent()

9. subscribeManager_.publish(OS_ACCOUNT_SUBSCRIBE_TYPE::CREATED)

   遍历subscribeRecords_

   OnStateChanged(eventProxy, stateParcel, subscriberUid) 

   ``` c++
   后台task：
   eventProxy->OnStateChanged(stateParcel);
   callback->SetStartTime(startTime);
   callback->OnComplete();
   //eventProxy = iface_cast<IOsAccountEvent>(subscribeRecord->eventListener_)
   //callback = iface_cast<OsAccountStateReplyCallbackService>(stateParcel.callback)
   ```

   wait safeQueue->Size() == 0

10. ReportUserDataSize()

    ReportTask



## AppAccount::CreateAccount

#### services/accountmgr/src/appaccount/app_account_control_manager.cpp

***<u>CreateAccount</u>***

1. GetAccountInfoFromDataStorage()
2. AddAccountInfoIntoDataStorage()

***<u>AddAccountInfoIntoDataStorage</u>***







