## RemoveOsAccount

#### interfaces/innerkits/osaccount/native/include/os_account_manager.h

OsAccountManager::RemoveOsAccount(const int id)

#### framework/osaccount/native/src/os_accout_manager.cpp

OsAccount::GetInstance().RemoveOsAccount(id)

#### framework/osaccount/core/src/os_account.cpp

GetOsAccountProxy() 获取服务端 //proxy_ = iface_cast\<IOsAccount>(object)

proxy->RemoveOsAccount(id);

#### services/accountmgr/src/osaccount/os_account_manager_service.cpp

1. check
2. innerManager_->RemoveOsAccount()

#### services/accountmgr/src/osaccount/inner_os_account_manager.cpp

***<u>RemoveOsAccount</u>***

1. CheckAndAddLocalIdOperating() ----- operatingId_.push_back(localId)
2. SendToStorageAccountCreateComplete() 
3. osAccountInfo.SetToBeRemoved(true)
4. UpdateOsAccount()
5. RemoveOsAccountOperate()
6. RemoveLocalIdToOperating(id)

***<u>RemoveOsAccountOperate</u>***

1. 检查账号是否可被删除
2. PrepareRemoveOsAccount()
3. SUPPORT_DOMAIN_ACCOUNTS
4. SendMsgForAccountRemove()
5. RemoveOAConstraintsInfo()
6. CheckAndRefreshLocalIdRecord()
7. subscribeManager_.Publish(id, OS_ACCOUNT_SUBSCRIBE_TYPE::REMOVED)

***<u>PrepareRemoveOsAccount</u>***

1. SendToIDMAccountDelete() //Send to idm account delete and get callback

2. SUPPORT_DOMAIN_ACCOUNTS

3. if isForground_

   ActivateOsAccount(Constants::START_USER_ID) 激活默认用户START_USER_ID

     (1)check START_USER_ID //not in operatingId_, not foreground, is valid, not actived

     (2)subscribeManager_.Publish(id, OS_ACCOUNT_SUBSCRIBE_TYPE::ACTIVATING)

     (3)SetAppRecovery()

     (4)SendMsgForAccountActivate()

4. 删除id //loggedInAccounts\_.Erase(id); verifiedAccounts_.Erase(id);

5. SendMsgForAccountStop()

6. subscribeManager_.Publish(id, OS_ACCOUNT_SUBSCRIBE_TYPE::STOPPING);

7. ReportOsAccountLifeCycle()

***<u>SendMsgForAccountActivate</u>***

1. if not foreground:

   subscribeManager_.Publish(oldId, OS_ACCOUNT_SUBSCRIBE_TYPE::SWITCHING, localId)

2. SendToStorageAccountStart()

   (1)get IsVerified_

   (2)SendToStorageAccountStart()

   ```c++
    a)
    UlockUser(){
    	retry: 
        GetStorageProxy(proxy)
    	 //proxy = iface_cast<StorageManager::IStorageManager>(remote)
    	 NeedSkipActiveUserKey() ------ return
        errCode = proxy->ActiveuserKey()
            
        if (errCode != ErrNo::E_Active_EL2_FAILED) proxy->PrepareStartUser()
        else ReportDecryptionFaultAsync()
            
        errCode == Constants::E_IPC_ERROR || Constants::E_IPC_SA_DIED continue retry
        else break
    }
   ```

   ​	b)isUserUnlocked = true  

   ​	c)SetIsVerified(true) + SetIsLoggedIn(true)

     (3)loggedInAccounts_.EnsureInsert();

     (4)preVerified != IsVerified_:

   ​	PublishCommonEvent()

   ​	subscribeManager_.Publish(localId, OS_ACCOUNT_SUBSCRIBE_TYPE::UNLOCKED);

   ​	ReportOsAccountLifeCycle(localId, Constants::OPERATION_UNLOCK);

   ​	UpdateOsAccount()

3. SendToAMSAccountStart()

     (1)InnerSendToAMSAccountStart()

     ```c++
     retry:
     AbilityManagerAdapter::StartUser(){
     	向MessageParcel中写入数据，accountId, callback......
     	abms->SendRequest() //abms = AbilityManagerAdapter->proxy_ IRemoteObject
     }
     ```

     (2)wait until osAccountStartUserCallback->isCalled_

4. if !foreground:

     (1)SendToCESAccountSwitched()

     (2)subscribeManager_.Publish(localId, OS_ACCOUNT_SUBSCRIBE_TYPE::ACTIVATED)

     (3)subscribeManager_.Publish(oldId, OS_ACCOUNT_SUBSCRIBE_TYPE::SWITCHED, localId) //oldId 为原 foregroundId

     (4)ReportOsAccountSwitch()

5. UpdateAccountToBackGround(oldId) -------- DeactivateOsAccount()

   (1)oepratingId_.push_back()

   (2)check:isActivated_, isVerified, IsValid

   (3)deactivatingAccounts_EnsureInsert()

   (4)if (isForeground) LaunchDeactivationAnimation

   ```c++
   新建pipe()
   子进程关读端执行ExecuteDeactivationAnimation()//execv animation
   父进程读管道等待子进程发消息
   ```

     (5)SendMsgForAccountDeactivate() //isStopStorage = false

     (6)deactivatingAccounts_.Erase()

     (7)subscribeManager_.Publish(id, OS_ACCOUNT_SUBSCRIBE_TYPE::STOPPED)

     (8)ReportOsAccountLifeCycle(id, Constants::OPERATION_STOP)

     (9)operatingId_.erase()

6. ReportOsAccountLifeCycle(defaultActivatedId_, Constants::OPERATION_ACTIVATE)

***<u>SendMsgForAccountDeactivate</u>***

1. SendToAMSAccountDeactivate()

     (1)new OsAccountUserCallBack() callback == nullptr

     (2)InnerSendToAMSAccountDeactivate()

     ```c++
     retry:
     AbilityManagerAdapter::LogoutUser(){
     	向MessageParcel中写入数据
         abms->SendRequest() //abms = AbilityManagerAdapter->proxy_ IRemoteObject
     }
     ```

     (3)wait until callBack->isCalled_

2. 如果是DEFAULT_DISPLAY_ID对应的foregroundId, foregroundAccountMap_.Erase()

3. subscribeManager_.Publish(localId, OS_ACCOUNT_SUBSCRIBE_TYPE::STOPPING)

4. if (isStopStorage) SendToStorageAccountStop()

5. DeactivateOsAccountByInfo()

     (1)从各种map和list中删除LocalId

     (2)DomainAccountStatus::LOGOUT

     (3)UpdateOsAccount()

#### SendMsgForAccountStop

1. SendToAmsAccountStop()

   ```c++
   retry:
   AbilityManagerAdapter的StopUser()向AMS SendRequst
   并利用条件变量等待CallBack被调用
   ```

2. CheckAllAppDied()

   ```c++
   CheckSystemAbility(APP_MGR_SERVICE_ID); //others ABILITY_MGR_SERVICE_ID
   appMgrProxy = iface_cast<AppExecFwk::IAppMgr>(remoteObject);
   appMgrProxy->GetProcessRunningInfosByUserId()//get running appList
   ```

3. SendToStorageAccountStop()

   ```c++
   SetIsVerified(false)
   proxy->StopUser()
   proxy->InactivateUserKey()
   //proxy = iface_cast<StorageManager::IStorageManager>(remote)
   ```

#### SendMsgForAccountRemove

1. SendToBmsAccountDelete()

   ```c++
   利用BundleManagerAdapter调BMS RemoveUser()方法
   //bundleUserMgr = iface_cast\<IBundleUserMgr>(object);
   ```

2. SentToStorageAccountRemove()

   ```c++
   proxy->RemoveUser()
   //proxy = iface_cast<StorageManager::IStorageManager>(remote);
   ```

3. DelOsAccount()

   (1)accountFileOperator_->DeleteDirOrFile()

   (2)RemoveAccountIndex()

   (3)UpdateAccountList()

4. SendToCESAccountDelete()

   OHOS::EventFwk::CommonEventManager::PublishCommonEvent(data)

5. ReportOsAccountLifeCycle()