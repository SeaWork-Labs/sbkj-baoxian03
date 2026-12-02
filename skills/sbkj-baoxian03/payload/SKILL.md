---
name: sbkj-baoxian03
display_name: 保险合同到期与续保标讯查询
display_name_en: Insurance Contract Expiry and Renewal Notice Search
description: 查询保险合同公告和明确到期日期，核实关联续保采购意向、招标与中标标讯，区分已发布公告和仅合同到期线索。适用于保险合同到期与续保标讯查询。
description_zh: 查询保险合同公告和明确到期日期，核实关联续保采购意向、招标与中标标讯，区分已发布公告和仅合同到期线索。适用于保险合同到期与续保标讯查询。
description_en: Insurance Contract Expiry and Renewal Notice Search. Retrieve public procurement notices and verify insurance scope, parties, amounts, dates and sources using the Shibo API.
category: writing
version: 1.0.0
author: 世舶科技
---

# 保险合同到期与续保标讯查询

> 接口依据：接口文档_2026-09-17.md（v1.103，20个接口）。本 Skill 仅使用下表接口，不依赖其他 Skill。

## 使用范围与输入

处理保险合同公告、明确到期日期的合同及关联续保招标中标标讯相关需求。先读 @references/industry-rules.md 确定纳入/排除边界，再读 @references/call-and-data-rules.md 确定调用、核验、分页与交付方式；需要细类/编码时读 @references/common-parameters.md。

复用用户已给的险种、对象、地区、日期、公告类型、企业角色和金额条件。默认合同公告回溯最近3年（同月同日回溯，闰日取当月最后一天），到期窗口为今天至90天后（含边界），全国；实际日期在执行时计算。该历史窗口可能遗漏更早的长期合同，输出须注明覆盖范围。用户明确两类区间时分别采用。日期按用户时区解释，未指定使用 Asia/Shanghai，不沿用接口示例日期。

首次普通列表默认第1页20条；用户明确要全量或完整统计时连续分页。企业分析/采购方查询缺必要企业名时再询问，用户已给地区与险种的行业分析无需强求企业名。企业总分支范围不明确须核验。金额口径不明时确认保费、预算、合同金额或保额，不能默认互换。

## 密钥APIkey获取使用与API服务地址

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 `https://gate.gov-bid.com`。
3. 如未找到密钥，立即停止调用，并提示用户访问 [获取 API Key](https://apiyx.gov-bid.com/?share=eyJjb2RlIjoic2Jrai0zbmx4dTFhaiJ9) 获取密钥，或提供已有密钥。不把接口示例当查询结果。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错、文件或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，按参考规则默认长期安全保存，后续任务直接复用，无需重复询问。
6. 优先存入运行平台安全凭据库，并在支持时同步为用户级环境变量 `BBIAO_API_KEY`；不能设置环境变量时使用访问权限受限的本地凭据文件。若当前平台没有安全持久化能力，说明未能长期保存，不写入 Skill、ZIP、报告或共享工作目录，也不声称已保存。
7. 额度不足时停止本次调用，提示访问 [额度充值页面](https://console.api.gov-bid.com/bbiao-gateway/package)。


## 接口选择

调用前读取对应参数文档，不向接口传入未定义字段。

| 需求 | 请求路径 | 参数、响应与示例 |
| --- | --- | --- |
| 招标、中标、采购意向与合同候选检索；自然语言地区 | `/bid/SearchProjectForAI` | @references/SearchProjectForAI.md |
| 金额、甲乙方角色、公告细类、标题模式、行业编码等高级筛选 | `/bid/searchProjectApi` | @references/searchProjectApi.md |
| 核验采购方、中标主体、金额、报名/开标时间及真实来源 | `/bid/getZTBStructreDetail` | @references/getZTBStructreDetail.md |
| 读取公告正文并核验险种、保费、保额、服务内容和期限 | `/bid/getZTBProjectDetailForAI` | @references/getZTBProjectDetailForAI.md |
| 用户需要招标文件或附件时查询附件列表和真实下载地址 | `/bid/getZTBProjectFiles` | @references/getZTBProjectFiles.md |
| 列表/结构化详情无源链接时按需获取真实采集源网址 | `/bid/getCollectUrl` | @references/getCollectUrl.md |
| 按需确认真实企业名称、工商信息与画像；不作保险经营许可证明 | `/bid/companyProfileSummary` | @references/companyProfileSummary.md |
| 用户需要企业联系方式时分页查询真实联系人 | `/bid/companyProfileContacts` | @references/companyProfileContacts.md |
| 保险合同发布时间、到期区间、甲乙方和金额筛选 | `/bid/searchProjectContactApi` | @references/searchProjectContactApi.md |
| 按真实项目编号关联招标、中标和合同公告，再核验采购方及标段 | `/bid/getProjectByProjectNumber` | @references/getProjectByProjectNumber.md |

## 执行与交付

1. 分别确定合同公告发布时间范围与到期范围。用户仅给未来到期区间时说明默认公告回溯窗口，不能把未来到期日期填到发布时间参数。
2. 用 searchProjectContactApi 的 startDate/endDate 查历史合同，同时使用 contractEndMin/contractEndMax 查到期区间；pageNumber 最大100，默认20。金额/采购方/承保方按该接口真实字段筛选。
3. 核验合同正文中的保险服务标的、合同期限、保险期间、采购方、承保方和金额口径；contractEndDate 缺失或与正文不一致时标待核实。延长历史发布时间范围仅在用户要求或允许时执行，缺失数据不当作无到期合同。
4. 按真实项目编号可用 getProjectByProjectNumber 找关联公告，并核验采购方、项目名、标段及日期。无编号时按采购方+险种查候选，不把同名标题认定为同项目。
5. 为用户要核实的合同查询当前采购意向、招标/中标/合同公告，并核验是否对应续保。最终区分已发布续保招标、采购意向、已完成续保、仅合同到期线索、待核实。未查到新公告写“本次查询未发现”，不写“确定没有续保”。
6. 输出合同清单和续保标讯表，保留到期依据、合同/保险期间区别、关联证据及真实来源；仅期限已到不推荐为可报名项目。

行业追加字段：合同采购方、承保方、合同金额、保险期间、合同期限、到期证据、续保新公告、关联依据。只填写真实返回或正文明确的信息，不把未披露金额、人数、日期或资质补造为事实。

普通列表先交付当前页和适用的下一步提示；企业竞争或续保核验按用户要求交付相应明细/分析。完整性、关键口径与来源按调用规则说明；用户要求导出时在其工作目录保存指定格式，未指定用 UTF-8 CSV、原始 JSON 和查询条件，不以固定输出目录限制用户。

## 验收边界

- 未配置 Key 或 HTTP 能力不可用时如实提示，未实际调用不声称已查询。
- 所有条件保留；筛选不受接口直接支持时明确候选检索及核验过程，候选 total 不冒充确认匹配数。
- 全量取数持续到真实分页结束；失败页保留断点并标不完整，不跳页或虚报全量。
- 保险期间与采购合同服务期限分别记录。到期只是候选线索；自动续保、延期、框架协议或分批保单会影响判断。
- 事实、计算与建议分开，缺字段标未返回/待核实；不擅自发消息或创建定时任务。
