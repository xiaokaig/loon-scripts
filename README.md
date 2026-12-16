# loon-scripts

Loon 脚本与插件集合。

## 滴滴充电每日签到

- 插件：https://raw.githubusercontent.com/xiaokaig/loon-scripts/main/didi_charge.lpx
- 脚本：https://raw.githubusercontent.com/xiaokaig/loon-scripts/main/didi_charge_sign.js

### 功能

支付宝「滴滴充电」小程序会员中心每日签到（连续签到领充电优惠券）。

- `http-request` 模式：拦截 `energy.xiaojukeji.com` 的请求，自动保存 `ticket`；当天未签且冷却 60 秒以外时顺带签到
- `cron` 模式：每天 08:05 查会员中心 → 取 `excitationId`/签到记录 → 未签则调 `doSign`

### 使用

1. Loon 导入插件 URL：`https://raw.githubusercontent.com/xiaokaig/loon-scripts/main/didi_charge.lpx`
2. 启用插件（MITM 需包含 `energy.xiaojukeji.com`）
3. 在支付宝打开一次「滴滴充电」小程序进入会员中心页，Loon 日志出现 `ticket 已更新` 即完成首次授权
4. 之后每天 08:05 自动签到，打开小程序时也会兜底触发

### 关键接口

| 用途 | 接口 | 鉴权 |
| --- | --- | --- |
| 查签到状态 | `POST energy.xiaojukeji.com/am/marketing/api/member/facade/charge/member/center?source=9&ttid=ali` | 请求头 `ticket` + body 内 `ticket/token/tokenId` |
| 执行签到 | `POST energy.xiaojukeji.com/am/marketing/api/member/charge/activity/sign/doSign?source=9&ttid=ali` | 同上，另需 `excitationId`（来自会员中心 `memberSignRightsDetail.signInfo[0].excitationId`） |

- `wsgsig` 签名实测非必需，只校验 `ticket`
- 当天已签到 doSign 返回 `70052 DO_SIGN_ERROR 签到失败，请稍后重试`；脚本先查记录再决定是否调用
- ticket 失效返回 `10008 TICKET ERROR`，脚本通知重新打开小程序刷新
