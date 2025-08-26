## AuthUser

#### interfaces/innerkits/account_iam/native/includeaccount_iam_client.h

AccountIAMClient::AuthUser() //Executes user authentication

#### frameworks/account_iam/src/account_iam_client.cpp

准备authParam, IIDMCallBack wrapper, 封装调用AuthUser接口时的CallBack和UserID

proxy->AuthUser() //proxyh = iface_cast\<IAccountIAM>(object)

#### InnerAccountIAMMannater::AuthUser

1. !isDeactivating

2. new AuthCallback() 封装成AuthCallback

3. AddDeathRecipient()

4. copy to UserIam::Userauth::AuthParam

5. UserIam::UserAuth::UserAuthClient::BeginAuthentication( , AuthCallback) // base/useriam

   BeginAuthentication()中会调用AuthCallback->OnResult()

   AuthCallback中会调用innerCallback->OnResult() //innerCallback为之前封装好的IIDMCallBack wrapper

   最后再调用AuthUser接口中传入的IDMCallback