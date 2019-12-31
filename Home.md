
## 1、执行命令，将库导进来
更新本地master缓存

1.1 pod repo update master

1.2 pod 'YHHeFeiSDK'  , '1.1.0'

1.3 pod install 或者 pod update YHHeFeiSDK

***

## 2、如何调用代码

#### 2.1、调用
#import <YHHeFeiSDK/YHHeFeiSDK.h>`

NSMutableDictionary *dic = [[NSMutableDictionary alloc] init];`

[dic setValue:@"" forKey:@"name"];//姓名

[dic setValue:@"" forKey:@"phone"];//手机号

[dic setValue:@"" forKey:@"idNo"];//身份证号

[YHHFRouter loginWithData:dic];`

#### 2.2、其他设置


## 3、注意地方

**_3.1 build Phases --> link binary with libraries --> 添加libc++abi.tbd、libsqlite3.tbd、libz.tbd、'SystemConfiguration', 'CoreMotion','CFNetwork', 'CoreTelephony', 'QuartzCore', 'CoreText', 'CoreGraphics', 'UIKit', 'Foundation', 'WebKit' ,'JavaScriptCore'_**

**_3.2 build settings --> Allow Non-modular Includes In Framework Modules -->设置为 Yes_**

**_3.3 添加白名单：info.plist-->LSApplicationQueriesSchemes-->新增支付宝：alipay_**