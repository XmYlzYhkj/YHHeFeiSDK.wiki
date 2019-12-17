
## 1、执行命令，将库导进来

pod 'YHHeFeiSDK' '1.0.0
***

## 2、如何调用代码

#import <YHHeFeiSDK/YHHeFeiSDK.h>`

NSMutableDictionary *dic = [[NSMutableDictionary alloc] init];`

[dic setValue:@"" forKey:@"name"];`

[dic setValue:@"" forKey:@"phone"];`

[dic setValue:@"" forKey:@"idNo"];`

[YHHFRouter loginWithData:dic];`

## 3、注意地方

**3.1 build Phases --> link binary with libraries --> 添加libc++abi.tbd、libsqlite3.tbd、libz.tbd**

**3.2 build settings --> Allow Non-modular Includes In Framework Modules -->设置为 Yes**
