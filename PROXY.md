## PROXY

以CreateOSAccount为例, framework->services

1. 调用CreateOsAccount接口后，实现时会调用GetOsAccountProxy函数
2. SystemAbilityManagerClient.GetSystemAbilityManager() 获得ISystemAbilityManager
3. 通过ISystemAbilityManager调用GetSystemAbility获得远程对象object
4. object->AddDeathRecipient() 添加接收远端对象死亡回调
5. iface_cast\<AccountProxy>(object) 将object转化为具体类型AccountProxy对象accountProxy
6. accountProxy->GetOsAccountService() 调用服务端AccountMgrService类的GetOsAccountService()函数
7. OsAccountManagerService类osAccountManagerService_.promote() 如果为空就new一个对象返回指针，OsAccountManagerService继承的类OsAccountStub继承了IRemoteStub\<IOsAccount>
8. 获得object之后添加接收死亡回调，再转换为具体类型IOsAccount对象proxy_
9. proxy_->CreateOsAccount()会调用服务端OsAccountManagerService类的CreateOsAccount实现，会继续调用IInnerOsAccountManager类的CreateOsAccount实现

**总结：**

**IPC接口AccountProxy ------ AccountStub ------ AccountMgrService**

**IPC接口IOsAccount ------ OsAccountStub ------ OsAccountManagerService**

**IPC接口IAppAccount ------ AppAccountStub ------ AppAccountManagerService**

**IPC接口IAccountIAM ------ AccountIAMStub ------ AccountIAMService**

***<u>IPC接口IOsAccountEvent ------ OsAccountEventStub ------ OsAccountEventListener, OsAccountStateSubscriber ?</u>***

