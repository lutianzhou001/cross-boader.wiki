Welcome to the cross-boader wiki!sequenceDiagram
participant ct as client
participant fe as Frontend
participant be as Backend


ct->>fe: 提交绑定google验证码的申请
fe->>be: 提交绑定google验证码的申请
be->>be: 二次确认google验证是否已经绑定
alt 还未绑定
  be-->> fe: 向googleAuth申请并返回需要绑定的信息
  NOTE right of be: 防止前端被劫持
else 已经绑定
  be-->> fe: 抛出错误
end
ct->>ct: 用户填入copy下来的密码/或者在GA中扫描 
ct->>fe: 用户点击下一步
fe->>ct: 需要用户输入GA验证码以完成绑定
ct->>fe: 用户输入GA验证码
fe->>be: 带着GA验证码向后端请求
alt 验证通过
  be->>be: 检查用户绑定的信息
alt 用户绑定了手机
  be-->> fe: 180****5550
else 用户绑定了邮箱
  be-->> fe: vin****@gmail.com
else 用户绑定了手机和邮箱
  be-->> fe: 180****5550, vin****@gmail.com
end
else 验证不通过
  be-->> fe: 抛出错误，验证不通过
end
opt 客户点击发送验证码
  ct->> fe: 发送验证码
  fe->> fe: 本地记录下发送验证码时间，并校验本次发送时间和之前发送时间是否间隔60s
  fe->> be: 发送发信息指令
end
opt 客户填写验证码
   ct->>fe: 填写验证码
   fe->>be: 发送验证码 
   Note right of fe: 必须在用户填完所有验证码后才允许提交后端验证
end
be->> be: 校验验证码
alt 验证成功
  be-->> fe: 提示绑定成功，返回个人中心页面
  else 验证失败
  be-->> fe: 提示绑定失败，邮箱/手机校验错误，读秒重新发送验证码
  ct->> fe: 用户点击返回按钮
  fe->> ct: 返回到【用户输入验证码】页面
  Note right of fe: 如果需要重新验证，重新发的手机短信和邮件是否应该相同？
end