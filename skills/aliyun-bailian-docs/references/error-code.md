# 错误码

> 本文介绍使用阿里云百炼服务可能出现的错误信息及解决方案。



<div className="help-center-hidden">
  <div className="not-prose" />
</div>

## 快速排障 <span id="error-code-page-search" />

调用失败时，可根据下表查找常见问题，再对照响应中的错误码和错误消息查看具体原因及解决方案。

### 1. 查找错误原因

| 常见问题                   | 错误详情                                                                                                    | 排查与处理                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **401：鉴权失败**           | [InvalidApiKey/invalid\_api\_key](#f0a70479b3nre)                                                       | 检查 API Key 是否有效，以及 API Key、地域和 Base URL 是否匹配。修正后重新调用。                        |
| **403：访问被拒绝**          | [AccessDenied/access\_denied](#f6436bf1edmmz)                                                           | 根据错误消息检查访问权限、服务开通状态，以及接口支持的同步或异步调用方式。消息涉及欠费时，参见 [Arrearage](#083013fdf2buo)。 |
| **404：模型、资源或接口路径不存在**  | [ModelNotFound](#8f3300113cbrz)、[NotFound](#d9beba50faz5m)                                              | 检查模型名、部署名或资源 ID 是否正确，目标模型是否在该地域可用，以及请求路径和调用方式是否符合接口要求。                       |
| **429：触发限流或额度限制**      | [Throttling.RateQuota](#5ed5532c85ckv)、[Throttling.AllocationQuota/insufficient\_quota](#02f52a91cb53j) | 根据错误消息确认具体限制。触发限流时，降低请求频率、并发数或单位时间内的 Token 用量；免费额度耗尽或资源数量达到上限时，按对应条目处理后再调用。  |
| **400：请求有误**           | [InvalidParameter](#9270b004a1e1p)                                                                      | 根据错误消息检查具体参数、请求格式及接口要求，修正后重新调用。                                              |
| **5xx：服务处理失败**         | [InternalError](#bd2637cca0gx8)、[ServiceUnavailable](#16863964ceyeb)                                    | 根据对应错误条目的解决方案处理：需要修正输入或配置的，修正后重新调用；建议稍后重试的，等待后重试。                            |
| **没有 HTTP 响应：连接失败或超时** | [客户端连接错误](#4fbf7d70ffjab)                                                                               | 根据客户端异常信息检查网络连通性、代理和超时配置。提交任务或创建资源后发生超时的处理方式见下文。                             |

<div className="help-center-hidden" />

### 2. 恢复调用

- **参数、鉴权、权限或额度问题**：完成相应修正后，先发起一次请求，确认返回结果正常。
- **限流或可重试的临时错误**：限流时降低请求频率或并发。重试时逐步延长间隔，并设置最大重试次数和总耗时；达到任一上限后停止重试。
- **执行状态不明的请求**：创建资源、提交任务等操作超时或连接中断时，若接口支持查询，请先查询执行结果（如使用已返回的任务 ID），再决定是否重新提交。无法确认执行状态时，联系技术支持，以免重复创建资源或执行任务。
- **恢复业务调用**：确认请求结果正常后，逐步恢复调用量，并观察是否再次出现相同错误。异步任务需确认最终状态和输出结果。

### 3. 联系技术支持

按上述方法处理后问题仍未解决，或无法确认请求的执行状态时，请停止自动重试，并联系技术支持。请提供以下信息：

- **报错信息**：HTTP 状态码、错误码、错误消息，以及响应中的 [Request ID](#request-id-faq-title)（如有）。使用 Python Requests 时，响应信息的读取方法见 [Bad Request for url](#a54eec659cape)。
- **发生时间与调用环境**：发生时间及其时区、地域、模型或部署名称、请求的端点与路径、SDK 或客户端版本，以及是否使用流式或异步调用。
- **客户端异常**：未收到 HTTP 响应时，提供异常类型、异常发生的调用阶段及相关日志。
- **已采取的措施**：已修改的配置、重试情况及处理后的结果。

提交前请移除 API Key、访问令牌、Authorization 认证信息和 URL 中的签名参数，并对日志、请求与响应中的业务数据脱敏。

## 使用阿里云 AI 助理 <span id="14aad410332ik" />

推荐使用[阿里云 AI 助理](https://www.aliyun.com/ai-assistant/)，其知识库整合了阿里云官方帮助文档，输入错误信息即可获取解决方案。

示例问题：

```plaintext
报错信息：'code': 'Arrearage', 'param': None, 'message': 'Access denied, please make sure your account is in good standing.', 'type': 'Arrearage'}帮我看下什么原因
```

示例分析结果：

分析结果表明账号因欠费导致访问被拒绝，可能原因包括账号欠费、余额不足或充值延迟。建议登录阿里云控制台进入<strong>费用与成本</strong>页面检查账户状态，完成充值后等待几分钟让系统更新即可恢复正常访问。

## 如何获取 Request ID？ <span id="request-id-faq-title" />

Request ID 格式为 UUID（例如 `649b2bbc-c541-9e16-9845-db7fe4fe5b2d`），包含在 API 响应的 Header 或 Body 中，建议在调用失败时记录该值，便于自助排查或提交工单时提供。

若未记录 Request ID，可登录<strong>模型监控</strong>页面，在目标模型的<strong>日志</strong>页签查询调用记录（含 Request ID、状态码、错误码、请求和响应内容等）。

前置条件：

- 需由主账号或已授权的子账号先开通推理日志。
- 仅支持华北2（北京）、新加坡、美国（弗吉尼亚）地域的部分模型。
- 数据存在分钟级延迟，开通前的历史调用记录不可追溯。

详情请参见[模型监控](https://help.aliyun.com/zh/model-studio/model-telemetry)文档。

<div className="rkb-error-reference error-zh">
  ## 200 控制台访问受限 <span id="http-200" /> <span id="200" />

  #### 控制台访问受限 <span id="部分功能使用受限" /> <span id="2d753c201eeyp" /> <span id="200-bailiangateway-workspace-notauthorised" /> <span id="bailiangateway-workspace-notauthorised" />

  <div className="error-signature">
    <span className="error-code-name">BailianGateway.Workspace.NotAuthorised</span>
    <span className="error-code-message">部分功能使用受限</span>
  </div>

  <strong>解决方案：</strong>请重新访问百炼控制台首页，再导航到目标页面。

  - **如果可以正常使用：** 原链接可能含有特殊字符或格式不规范，导致业务空间授权验证失败。请更新保存的链接。
  - **如果仍提示受限：** 如果使用 RAM 子账号，请联系主账号或管理员，核对并开通该业务空间的访问权限。

  #### RAM 用户没有访问该团队的权限 <span id="bailian_team_notauth_h2" /> <span id="200-bailiangateway-team-notauthorised" /> <span id="bailiangateway-team-notauthorised" />

  <div className="error-signature">
    <span className="error-code-name">BailianGateway.Team.NotAuthorised</span>
  </div>

  <strong>原因：</strong>当前 RAM 子账号没有所访问团队（组织）的权限。当 RAM 子账号访问其未被授权的团队（组织）资源时，网关的团队级授权校验未通过，返回此报错。

  <strong>解决方案：</strong>请主账号或具有管理员权限的 RAM 账号在权限管理中，将该 RAM 子账号添加至对应团队（组织）并授予相应权限。

  ## 400 请求有误 <span id="http-400" /> <span id="400" />

  #### 请求字段的数据类型、层级或结构不符合接口要求 <span id="400-invalid-format-message-2" /> <span id="unsupported-json-type" /> <span id="400-invalid-format" /> <span id="invalid-format" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_format</span>
    <span className="error-code-message">unsupported json type</span>
  </div>

  <strong>解决方案：</strong> 请对照 API 文档检查字段类型和请求结构。

  #### 参数不符合模型允许的取值范围 <span id="400-invalid-sampling-config-message-3" /> <span id="request-validation-failed-sampling-config-max-new-tokens-must-be-greater-than-0-current-value-request-value" /> <span id="400-invalid-sampling-config" /> <span id="invalid-sampling-config" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_sampling\_config</span>
    <span className="error-code-message">Request validation failed: sampling\_config.max\_new\_tokens must be greater than 0. Current value: 〈request value〉</span>
  </div>

  <strong>解决方案：</strong> 请根据错误信息修改对应参数后重新提交。例如，最大输出 Token 数应大于 0。

  #### 输入内容为空 <span id="400-invalid-request-message-4" /> <span id="request-validation-failed-input-token-number-is-0" /> <span id="400-invalid-request" /> <span id="invalid-request" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_request</span>
    <span className="error-code-message">Request validation failed: Input token number is 0</span>
  </div>

  <strong>解决方案：</strong> 请检查请求内容及必填参数，确保输入内容不为空。

  #### 所选模型不支持流式输出 <span id="400-invalid-request-message-5" /> <span id="streaming-generation-is-not-supported-set-stream-to-false" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_request</span>
    <span className="error-code-message">Streaming generation is not supported. Set stream to false.</span>
  </div>

  <strong>解决方案：</strong> 请设置 `stream=false` 后重新提交。

  #### 输入 Token 长度超出模型可接受的上下文限制 <span id="400-context-length-exceeded-message-6" /> <span id="request-validation-failed-request-getinputtokennum-must-be-smaller-than-max-model-seq-len-input-token-count-vs-model-length-limit" /> <span id="400-context-length-exceeded" /> <span id="context-length-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">context\_length\_exceeded</span>
    <span className="error-code-message">Request validation failed: request->getInputTokenNum() must be smaller than max\_model\_seq\_len\_, 〈input token count〉 vs 〈model length limit〉</span>
  </div>

  <strong>解决方案：</strong> 请缩短输入或拆分请求，并为模型输出预留足够的 Token 空间。

  #### 图片宽度、高度或总像素数超过模型支持范围 <span id="400-image-size-exceeded-message-7" /> <span id="image-size-exceeds-the-limit" /> <span id="400-image-size-exceeded" /> <span id="image-size-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">image\_size\_exceeded</span>
    <span className="error-code-message">image size exceeds the limit</span>
  </div>

  <strong>解决方案：</strong> 请缩小图片尺寸或分辨率后重新提交。

  #### 图片文件的字节大小超过限制 <span id="400-image-file-size-exceeded-message-8" /> <span id="image-file-size-exceeds-the-limit" /> <span id="400-image-file-size-exceeded" /> <span id="image-file-size-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">image\_file\_size\_exceeded</span>
    <span className="error-code-message">image file size exceeds the limit</span>
  </div>

  <strong>解决方案：</strong> 请压缩或重新编码图片后提交。

  #### 图片 URL 无效、已过期或服务端无法访问 <span id="400-invalid-image-url-message-9" /> <span id="image-url-error" /> <span id="400-invalid-image-url" /> <span id="invalid-image-url" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_image\_url</span>
    <span className="error-code-message">image url error</span>
  </div>

  <strong>解决方案：</strong> 请确认 URL 可公网访问、链接未过期，并且访问后直接返回图片内容。

  #### 图片文件格式无效、文件损坏或实际内容无法按图片解析 <span id="400-invalid-image-format-message-10" /> <span id="invalid-image-format-2" /> <span id="400-invalid-image-format" /> <span id="invalid-image-format" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_image\_format</span>
    <span className="error-code-message">invalid image format</span>
  </div>

  <strong>解决方案：</strong> 请确认文件可正常打开，并重新编码为模型支持的图片格式。

  #### 图片 Base64 编码不完整、格式错误或与图片类型不一致 <span id="400-invalid-image-base64-message-11" /> <span id="image-base64-error" /> <span id="400-invalid-image-base64" /> <span id="invalid-image-base64" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_image\_base64</span>
    <span className="error-code-message">image base64 error</span>
  </div>

  <strong>解决方案：</strong> 请使用原始图片重新生成完整的 Base64 Data URL。

  #### 单次请求包含的图片数量超过模型支持上限 <span id="400-image-count-exceeded-message-12" /> <span id="input-images-numbers-exceed-max-input-image-number-image-count-limit" /> <span id="400-image-count-exceeded" /> <span id="image-count-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">image\_count\_exceeded</span>
    <span className="error-code-message">input images numbers exceed max input image number 〈image count limit〉</span>
  </div>

  <strong>解决方案：</strong> 请减少图片数量或拆分为多次请求。

  #### 图片数量、排列顺序或图片与请求内容的对应关系不一致 <span id="400-image-token-mismatch-message-13" /> <span id="input-images-number-for-urls-base64-not-match-with-prompt" /> <span id="400-image-token-mismatch" /> <span id="image-token-mismatch" />

  <div className="error-signature">
    <span className="error-code-name">image\_token\_mismatch</span>
    <span className="error-code-message">input images number for urls/base64 not match with prompt</span>
  </div>

  <strong>解决方案：</strong> 请检查请求中的图片数量、顺序及内容结构后重新提交。

  #### 当前请求中的图片信息与对应的请求内容不匹配 <span id="400-image-cache-id-mismatch" /> <span id="image-cache-id-mismatch" />

  <div className="error-signature">
    <span className="error-code-name">image\_cache\_id\_mismatch</span>
  </div>

  <strong>解决方案：</strong> 请重新构造请求。

  #### 使用非流式输出方式调用了思考模式模型 <span id="enable-thinking-only-for-streaming" /> <span id="parameter-enable-thinking-must-be-set-to-false-for-non-streaming-calls-parameter-enable-thinking-only-support-stream-call" /> <span id="9270b004a1e1p" /> <span id="400-invalidparameter" /> <span id="invalidparameter" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">parameter.enable\_thinking must be set to false for non-streaming calls/ parameter.enable\_thinking only support stream call</span>
  </div>

  <strong>解决方案：</strong>请将`enable_thinking`参数设置为`false`，或者改用[流式输出](https://help.aliyun.com/zh/model-studio/stream)方式调用思考模式模型。

  #### `thinking_budget` 参数不在可选值范围内 <span id="8626bba5afbgz" /> <span id="the-thinking-budget-parameter-must-be-a-positive-integer-and-not-greater-than-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The thinking\_budget parameter must be a positive integer and not greater than xxx</span>
  </div>

  <strong>解决方案：</strong> 请参见模型列表中模型的最大思维链长度，指定为大于0且不超过该长度的值。

  #### 当前模型仅支持流式输出 <span id="stream-only-model" /> <span id="this-model-only-support-stream-mode-please-enable-the-stream-parameter-to-access-the-model-current-user-api-does-not-support-http-call" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">This model only support stream mode, please enable the stream parameter to access the model. / current user api does not support http call.</span>
  </div>

  <strong>原因：</strong> 模型仅支持[流式输出](https://help.aliyun.com/zh/model-studio/stream)，但调用时未启用流式输出。

  <strong>解决方案：</strong> 请使用[流式输出](https://help.aliyun.com/zh/model-studio/stream)方式调用模型。

  #### 当前模型不支持联网搜索 <span id="d86ef92f928in" /> <span id="this-model-does-not-support-enable-search" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">This model does not support enable\_search.</span>
  </div>

  <strong>原因：</strong> 当前模型不支持[联网搜索](https://help.aliyun.com/zh/model-studio/web-search)能力，但指定了`enable_search`参数为`true`。

  <strong>解决方案：</strong> 请调用支持联网搜索能力的模型。

  #### Qwen-MT 的源语言或目标语言设置无效 <span id="fc465a0e45f4a" /> <span id="暂时不支持当前设置的语种" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">暂时不支持当前设置的语种！</span>
  </div>

  <strong>原因：</strong> 使用 Qwen-MT 模型时，传入的 `source_lang` 或 `target_lang` 格式错误，或不在[支持的语言](https://help.aliyun.com/zh/model-studio/machine-translation#038d2865bbydc)里。

  <strong>解决方案：</strong> 请传入正确格式的英文名或语种编码。

  #### 思考模式要求增量流式输出，但请求未启用增量输出 <span id="cabf71f55e154" /> <span id="the-incremental-output-parameter-must-be-true-when-enable-thinking-is-true" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The incremental\_output parameter must be "true" when enable\_thinking is true</span>
  </div>

  <strong>原因：</strong> 模型开启思考模式时仅支持增量流式输出，未将`incremental_output`参数设置为`true`。

  <strong>解决方案：</strong> 请将`incremental_output`参数设置为`true`再调用，API将返回增量内容。

  #### 模型仅支持增量流式输出，未将`incremental_output`参数设置为`true` <span id="bad5900569uaz" /> <span id="the-incremental-output-parameter-of-this-model-cannot-be-set-to-false" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The incremental\_output parameter of this model cannot be set to False.</span>
  </div>

  <strong>解决方案：</strong> 请将`incremental_output`参数设置为`true`再调用，API将返回增量内容。

  #### 调用模型时输入内容长度超过模型上限 <span id="81221bf732m4b" /> <span id="range-of-input-length-should-be-1-xxx-internalerror-algo-invalidparameter" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Range of input length should be \[1, xxx]（InternalError.Algo.InvalidParameter）</span>
  </div>

  <strong>解决方案：</strong>

  - 若通过代码调用，请控制 messages 数组中的 Token 数在模型最大输入Token范围内；
  - 使用对话客户端（如Chatbox）或阿里云百炼控制台进行连续对话时，每次请求都会附带历史记录，容易超出模型限制。超出限制后，请开启新对话。

  #### `max_tokens` 参数设置未在 \[1, 模型最大输出 Token 数]的范围内 <span id="cc5c90b6db061" /> <span id="range-of-max-tokens-should-be-1-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Range of max\_tokens should be \[1, xxx]</span>
  </div>

  <strong>解决方案：</strong> `max_tokens`上限请参考模型列表文档中的"最大输出 Token 数"。

  #### temperature参数设置不在\[0.0, 2.0)范围 <span id="00b2e620e2k3l" /> <span id="temperature-should-be-in-0-0-2-0-temperature-must-be-float" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Temperature should be in \[0.0, 2.0)/'temperature' must be Float</span>
  </div>

  <strong>解决方案：</strong> 将temperature参数设置为大于等于0，小于2的数字。

  #### top\_p参数设置不在`(0.0, 1.0]`范围 <span id="6ad42985bchwz" /> <span id="range-of-top-p-should-be-0-0-1-0-top-p-must-be-float" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Range of top\_p should be (0.0, 1.0]/'top\_p' must be Float</span>
  </div>

  <strong>解决方案：</strong> 将`top_p`参数设置为大于0，小于等于1的数字。

  #### `top_k`参数设置为小于0的数字 <span id="a7daaec3ee60a" /> <span id="parameter-top-k-be-greater-than-or-equal-to-0" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Parameter top\_k be greater than or equal to 0</span>
  </div>

  <strong>解决方案：</strong> 将`top_k`参数设置为大于等于0的数字。

  #### `repetition_penalty`参数设置为小于等于0的数字 <span id="19c77b8f69k4j" /> <span id="repetition-penalty-should-be-greater-than-0-0" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Repetition\_penalty should be greater than 0.0</span>
  </div>

  <strong>解决方案：</strong> 将`repetition_penalty`参数设置为大于0的数字。

  #### `presence_penalty`参数不在`[-2.0,2.0]`区间 <span id="d2f56c0b9a5hl" /> <span id="presence-penalty-should-be-in-2-0-2-0" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Presence\_penalty should be in \[-2.0, 2.0]</span>
  </div>

  <strong>解决方案：</strong> 将`presence_penalty`参数设置在`[-2.0,2.0]`区间。

  #### n 参数设置未在 \[1, 4]的范围内 <span id="e7b6b3d88dqzg" /> <span id="range-of-n-should-be-1-4" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Range of n should be \[1, 4]</span>
  </div>

  <strong>解决方案：</strong> 将 n 参数设置在\[1, 4]范围内。

  #### DashScope 协议的 `seed` 参数超出 \[0, 9223372036854775807] 范围 <span id="9d2c556870a3n" /> <span id="range-of-seed-should-be-0-9223372036854775807" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Range of seed should be \[0, 9223372036854775807]</span>
  </div>

  <strong>解决方案：</strong> 将`seed`参数设置在 \[0, 9223372036854775807]的范围内。

  #### 当前接口不支持 `GET` 请求方法 <span id="cfc43a9cb3nq4" /> <span id="request-method-get-is-not-supported" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Request method 'GET' is not supported.</span>
  </div>

  <strong>解决方案：</strong> 请查阅接口文档，使用该接口支持的请求方法（如 `POST` 等）重新发起请求。

  #### 在工具调用时没有向 messages 数组添加 Assistant Message <span id="a938d59de521i" /> <span id="messages-with-role-tool-must-be-a-response-to-a-preceeding-message-with-tool-calls" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">messages with role "tool" must be a response to a preceeding message with "tool\_calls"</span>
  </div>

  <strong>解决方案：</strong> 在 `messages` 中保留模型本轮返回的完整 `assistant` 消息（包括 `tool_calls`），再追加 `role` 为 `tool` 的执行结果。每条结果的 `tool_call_id` 必须与对应调用的 `id` 一致。参见[工具调用示例](https://help.aliyun.com/zh/model-studio/function-calling)。

  #### 工具调用后缺少对应的工具响应消息 <span id="assistant-tool-calls-followed-by-tool" /> <span id="an-assistant-message-with-tool-calls-must-be-followed-by-tool-messages-responding-to-each-tool-call-id" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">An assistant message with "tool\_calls" must be followed by tool messages responding to each "tool\_call\_id"</span>
  </div>

  <strong>原因：</strong> assistant 消息包含 tool\_calls 时，后续必须跟随 tool 角色消息来响应每个 tool\_call\_id。常见于使用工具调用百炼 API 时消息序列格式不正确，例如在带 tool\_calls 的 assistant 消息之后直接追加 user 消息。

  <strong>解决方案：</strong> 在带 tool\_calls 的 assistant 消息之后、发送下一个 user 消息之前，插入对应的 tool 角色消息（每条包含匹配的 tool\_call\_id 和该工具的执行结果）。assistant 消息中的每个 tool\_call\_id 都必须有且仅有一条 tool 消息与之对应。

  #### 请求体（body）格式不符合接口要求 <span id="f56634b51dv6e" /> <span id="required-body-invalid-please-check-the-request-body-format" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Required body invalid, please check the request body format.</span>
  </div>

  <strong>解决方案：</strong> 请检查请求体，确保为标准的JSON字符串。常见问题有：多了`,`、括号未闭合、引号未闭合等。

  错误示例（`text` 字段缺少闭合引号，导致请求体不是合法 JSON）：

  ```json
  {"model":"qwen-image-3.0-pro","input":{"messages":[{"role":"user","content":[{"image":"https://example.com/img.png"},{"text":"请将图片背景改为蓝色}]}]}}
  ```

  正确示例：

  ```json
  {"model":"qwen-image-3.0-pro","input":{"messages":[{"role":"user","content":[{"image":"https://example.com/img.png"},{"text":"请将图片背景改为蓝色"}]}]}}
  ```

  提交请求前可使用 jsonlint.com 等 JSON 校验工具检查请求体语法。也可借助阿里云AI助理帮助修复请求体格式。

  #### 纯文本模型要求 `messages` 中的 `content` 为字符串 <span id="3117787756d0w" /> <span id="input-content-must-be-a-string" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">input content must be a string.</span>
  </div>

  <strong>解决方案：</strong> 请勿将content设置为如`[{"type": "text","text": "你是谁？"}]`的数组类型。

  #### 请求中缺少 `content` 参数 <span id="0359e401062qi" /> <span id="the-content-field-is-a-required-field" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The content field is a required field.</span>
  </div>

  <strong>原因：</strong> 发起请求时，未指定`content`参数，如`{"role": "user"}`。

  <strong>解决方案：</strong> 请指定`content`参数。如`{"role": "user","content": "你是谁"}`。

  #### 请求中缺少有效的 `messages` 或 `prompt` 参数 <span id="199fba0265wum" /> <span id="either-prompt-or-messages-must-exist-and-cannot-both-be-none" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Either "prompt" or "messages" must exist and cannot both be none</span>
  </div>

  <strong>原因：</strong> 调用大模型时，既未指定`messages`参数，也未指定`prompt`参数（即将废弃）。如果指定了`messages`参数后报错，可能是因为格式错误，例如通过DashScope-HTTP时，`messages`需放入`input`对象中，而不是与`model`参数并列。

  <strong>解决方案：</strong> 请指定`messages`参数。如果已指定但仍报错，请参见[文本生成](qwen-api-reference.md)API文档，检查其位置是否正确。

  #### 使用结构化输出时，提示词中不包含 `json` 关键词 <span id="4b2b7bcaefr8i" /> <span id="messages-must-contain-the-word-json-in-some-form-to-use-response-format-of-type-json-object" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">'messages' must contain the word 'json' in some form, to use 'response\_format' of type 'json\_object'.</span>
  </div>

  <strong>解决方案：</strong> 在提示词中加入`json`（不区分大小写），如：“请以json格式输出”。

  <strong>相关文档：</strong> [结构化输出](qwen-structured-output.md)

  #### 使用结构化输出时开启了模型的思考模式 <span id="ccffa8d337loe" /> <span id="json-mode-response-is-not-supported-when-enable-thinking-is-true" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Json mode response is not supported when enable\_thinking is true</span>
  </div>

  <strong>解决方案：</strong> 请在使用结构化输出时，将`enable_thinking`设为`false`关闭思考模式。哪些模型仅在非思考模式下支持结构化输出，请参见[支持的模型](qwen-structured-output.md#7a8e438e89xeq)。

  <strong>相关文档：</strong> [结构化输出](qwen-structured-output.md)

  #### 工具名称无法设置为`search` <span id="04d5652789r0r" /> <span id="tool-names-are-not-allowed-to-be-search" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Tool names are not allowed to be \[search]</span>
  </div>

  <strong>解决方案：</strong> 如果收到此报错，请将工具名 `search` 改为其他名称，例如 `search_docs`。如果程序按名称调用工具，请同步更新程序中的工具名。

  #### 指定的`response_format`参数不符合规定 <span id="d08defd0e7kbk" /> <span id="unknown-format-of-response-format-response-format-should-be-a-dict-includes-type-and-an-optional-key-json-schema-the-response-format-type-from-user-is-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Unknown format of response\_format, response\_format should be a dict, includes 'type' and an optional key 'json\_schema'. The response\_format type from user is xxx.</span>
  </div>

  <strong>解决方案：</strong> 如需使用[结构化输出](qwen-structured-output.md)功能，请将`response_format`参数设置为`{"type": "json_object"}`。

  #### 部分模型（如 `qwen3.8-2.4t-a95b`）不支持将 `enable_thinking` 设为 `false` <span id="9c16fdf75fnn1" /> <span id="the-value-of-the-enable-thinking-parameter-is-restricted-to-true" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The value of the enable\_thinking parameter is restricted to True.</span>
  </div>

  <strong>解决方案：</strong>

  - 若通过第三方工具调用（如 Cherry Studio），请打开输入框的思考开关。
  - 若通过代码调用，请将`enable_thinking`设为`true`。

  #### 请求输出音频，但未开启流式输出 <span id="913e991f8ccxl" /> <span id="audio-output-only-support-with-stream-true" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">'audio' output only support with stream=true</span>
  </div>

  <strong>解决方案：</strong> 在请求中设置 `"stream": true`，按顺序接收返回的音频片段。

  #### 发起 Function Calling 时指定的 `tool_choice` 参数有误 <span id="5f69577806hre" /> <span id="tool-choice-is-one-of-the-strings-that-should-be-none-auto" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">tool\_choice is one of the strings that should be \["none", "auto"]</span>
  </div>

  <strong>解决方案：</strong> 请指定为 "auto"（由大模型自主选择工具）或 "none"（强制不使用工具）。

  #### 设置的`model`参数不存在或格式不正确 <span id="281b1fd57cuwp" /> <span id="model-not-exist" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Model not exist.</span>
  </div>

  <strong>解决方案：</strong>

  - <strong>检查模型名称格式：</strong>确认`model`参数大小写是否正确，是否存在多余的空格。
  - <strong>使用正确的模型名称：</strong>请对照[模型列表](https://help.aliyun.com/zh/model-studio/models)中的模型名称，检查输入的`model`是否正确。请勿混用开源社区的模型名与百炼模型ID，如应该使用`qwen3.7-plus`，而非`Qwen/Qwen3.7-Plus`。

  #### 尚未开通所调用的模型服务 <span id="product-not-activated-h3" /> <span id="the-product-is-not-activated-please-confirm-that-you-have-activated-products-and-try-again-after-activation" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The product is not activated, please confirm that you have activated products and try again after activation.</span>
  </div>

  <strong>原因：</strong> 所调用的模型服务未开通（未激活）。通过 OpenAI 兼容接口调用时，若目标模型未在模型广场开通，网关会返回该错误，错误码为 `invalid_parameter_error`。

  <strong>解决方案：</strong>

  - 在[<strong>模型广场</strong>](https://bailian.console.aliyun.com/cn-beijing/model/market)确认目标模型（如 <code>kimi-k3</code>）已开通，再调用模型。
  - <strong>开通百炼服务：</strong>若尚未开通百炼，请使用阿里云主账号或拥有 `AliyunBailianFullAccess` 权限的 RAM 账号登录[百炼控制台](https://bailian.console.aliyun.com/)，满足使用条件后由系统自动开通，再重试调用。

  #### 调用思考模式模型，`result_format`参数未设置为`"message"` <span id="03c89b9446uke" /> <span id="the-result-format-parameter-must-be-message-when-enable-thinking-is-true" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The result\_format parameter must be "message" when enable\_thinking is true</span>
  </div>

  <strong>解决方案：</strong> 将`result_format`参数设置为`"message"`。

  #### 输入音频时间过短，导致采样点不足 <span id="16cccdf4c2hxn" /> <span id="the-audio-is-empty" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The audio is empty</span>
  </div>

  <strong>解决方案：</strong> 请增加音频的时间。

  #### 使用 Qwen-Long 模型时，文件未完成解析 <span id="8ebe1b1599e7l" /> <span id="file-parsing-in-progress-please-try-again-later" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">File parsing in progress, please try again later.</span>
  </div>

  <strong>解决方案：</strong>请等待文件解析完成后再重试。

  #### `stop` 参数不符合 `str`、`list[str]`、`list[int]` 或 `list[list[int]]` 格式 <span id="ef8ea2018dmcj" /> <span id="the-stop-parameter-must-be-of-type-str-list-str-list-int-or-list-list-int-and-all-elements-within-the-list-must-be-of-the-same-type" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The "stop" parameter must be of type "str", "list\[str]", "list\[int]", or "list\[list\[int]]", and all elements within the list must be of the same type.</span>
  </div>

  <strong>解决方案：</strong> 参见[文本生成](qwen-api-reference.md)API 文档，设置正确格式的`stop` 参数。

  #### 调用 Embedding 模型时，文本数量超过模型上限 <span id="a6c6e3b337tyh" /> <span id="value-error-batch-size-is-invalid-it-should-not-be-larger-than-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Value error, batch size is invalid, it should not be larger than xxx.</span>
  </div>

  <strong>解决方案：</strong> 参考[Embedding](https://help.aliyun.com/zh/model-studio/embedding)文档中模型的<strong>批次大小</strong>信息，控制传入文本的数量。

  #### 文件 ID 无效或不属于当前账号 <span id="d34b1f4f88ev2" /> <span id="invalid-file-id-file-fe" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Invalid file \[id:file-fe-\*\*\*\*\*\*\*\*\*\*].</span>
  </div>

  <strong>原因：</strong>提供的 file-id 无效。例如输入错误、使用了不属于当前阿里云账号的 file-id。

  <strong>解决方案：</strong>通过[OpenAI兼容-File](https://help.aliyun.com/zh/model-studio/openai-file-interface)确认file-id是否有效，或重新[OpenAI兼容-File](https://help.aliyun.com/zh/model-studio/openai-file-interface)来获取新的file\_id后进行调用。

  #### 输入的messages为空数组 <span id="431ed59dd7buy" /> <span id="is-too-short" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">\[] is too short</span>
  </div>

  <strong>解决方案：</strong> 请添加 message 后再发起请求。

  #### 使用的模型不支持传入tools参数 <span id="0a08c660173rp" /> <span id="the-tool-call-is-not-supported" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The tool call is not supported.</span>
  </div>

  <strong>解决方案：</strong> 本次请求无需调用工具时，移除 `tools` 及相关工具配置。需要调用工具时，请选择[支持工具调用的模型](https://help.aliyun.com/zh/model-studio/function-calling)。

  #### 连续多轮重复调用同一工具且参数相同 <span id="ie-algo-ip-rtc-h3" /> <span id="repetitive-tool-calls-detected-in-the-conversation-history-the-same-tool-call-with-identical-name-and-arguments-has-been-repeated-across-multiple-consecutive-rounds-please-modify-your-request-or-adjust-the-tool-call-arguments-to-avoid-infinite-loops" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Repetitive tool calls detected in the conversation history. The same tool call with identical name and arguments has been repeated across multiple consecutive rounds. Please modify your request or adjust the tool call arguments to avoid infinite loops.</span>
  </div>

  <strong>原因：</strong> 在对话历史中检测到重复的工具调用：名称和参数完全相同的工具调用在多个连续轮次中重复出现，模型可能已陷入循环。该错误对应的 HTTP 状态码为 400，错误码为`InternalError.Algo.InvalidParameter`。

  <strong>解决方案：</strong>

  - 在每轮工具调用后，将工具的执行结果以 Tool Message 形式追加到`messages`数组中，再发起下一轮请求，便于模型据此推进而非重复发起相同调用。
  - 检查工具是否正常返回结果；若工具持续返回相同或无效结果，建议在应用侧增加工具调用次数上限或终止逻辑，避免无限循环。
  - 必要时优化提示词，明确任务完成的条件，避免模型反复发起同一工具调用。

  #### 消息的 `content` 包含不支持的元素类型 <span id="ie-algo-ip-uit-h3" /> <span id="the-provided-messages-input-is-invalid-the-error-info-is-unexpected-item-type-in-content-input-should-be-a-valid-string-input-should-be-a-valid-dictionary-or-instance-of-input-messages-x-content" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The provided messages input is invalid. The error info is \[Unexpected item type in content] / Input should be a valid string / Input should be a valid dictionary or instance of ... (input.messages.x.content...)</span>
  </div>

  <strong>原因：</strong> `messages` 数组中某条消息的 `content` 字段包含了不受支持的元素类型。当 `content` 为数组时，其中每个元素必须是字符串，或符合规范的对象（如 `{"type": "text", "text": "..."}`、`{"type": "image_url", ...}` 等）；若数组中混入了数字、布尔值、嵌套数组，或 `type` 取值不受支持的对象，则会触发该错误。该错误对应的 HTTP 状态码为 400，错误码为 `InternalError.Algo.InvalidParameter`。

  <strong>常见场景：</strong>使用纯文本模型（如 Qwen-Max 文本系列，包括 `qwen3.7-max`）时，若 `messages`（尤其是多轮对话历史）中包含图片（`image_url`）等多模态 `content` 元素时，由于纯文本模型不支持图片等模态输入，同样会触发该错误（在部分接入工具/智能体中，该报错可能被转述为“模型服务商返回空内容”等提示）。

  <strong>解决方案：</strong>

  - <strong>纯文本模型：</strong>请将 `content` 设置为字符串，不要传入数组或其他类型。若业务需要图片等多模态输入，请改用多模态模型（如 Qwen-VL、Qwen3-VL 系列）；若需继续使用纯文本模型，请在调用前从 `messages` 及对话历史中移除图片（`image_url`）等多模态元素。
  - <strong>多模态模型：</strong>`content` 数组中的每个元素都需为合法对象，`type` 仅支持 `text`、`image_url`、`video_url`、`video` 等模型支持的模态类型，请勿混入数字、布尔值、嵌套数组，或缺少 `type`、`type` 取值非法的元素。

  #### 接口调用参数不合法 <span id="1ad29d0a9bu04" /> <span id="required-parameter-xxx-missing-or-invalid-please-check-the-request-parameters" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Required parameter(xxx) missing or invalid, please check the request parameters.</span>
  </div>

  <strong>解决方案：</strong> 如果报错的括号中给出了参数名，先确认实际发出的请求包含该参数，再对照当前接口的请求示例，核对参数所在的层级、数据类型和取值范围。若未给出参数名，请逐项检查必填参数。

  当报错信息中参数名称为`data_sources`时，通常是因为调用 CreateIndex 接口时未指定必传参数`SourceType`导致后续 SubmitIndexJob 接口报错。基于给定文档创建知识库时，此参数需传入`DATA_CENTER_FILE`；基于给定类目创建知识库时，此参数需传入`DATA_CENTER_CATEGORY`。详见[CreateIndex](https://help.aliyun.com/zh/model-studio/api-bailian-2023-12-29-createindex)文档。

  #### Paraformer 录音文件识别请求未指定 `file_urls` <span id="27d6c2a728jia" /> <span id="input-must-contain-file-urls" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">input must contain file\_urls</span>
  </div>

  <strong>原因：</strong> 使用语音识别（Paraformer）的录音文件识别时，未对请求参数`file_urls`赋值。

  <strong>解决方案：</strong> 请在请求中包含`file_urls`参数并为其赋值。

  #### 媒体文件的 URL 或本地路径无效 <span id="6136acf455ur2" /> <span id="the-provided-url-does-not-appear-to-be-valid-ensure-it-is-correctly-formatted" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The provided URL does not appear to be valid. Ensure it is correctly formatted.</span>
  </div>

  <strong>原因：</strong> 当使用视觉理解、全模态或音频理解模型时，传入数据的 URL 或本地路径无效或不符合要求。

  <strong>解决方案：</strong>

  - <strong>传入 URL</strong> ：需要以 `http://`、 `https://`、`data:`开头。若以`data:`开头, 在 Base64 编码数据前需要包含`"base64"`。
  - <strong>传入本地路径</strong>：需要以`file://`开头。
  - <strong>传入临时URL</strong>：

    - 通过 HTTP 调用，需确保请求的 Header 中添加了参数 `X-DashScope-OssResourceResolve: enable`。
    - 通过 SDK 调用：仅支持 DashScope SDK调用，请勿使用 OpenAI SDK。

  #### `messages` 字段结构有误 <span id="ce18c49a88v5c" /> <span id="input-should-be-a-valid-dictionary-or-instance-of-gpt3message" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Input should be a valid dictionary or instance of GPT3Message</span>
  </div>

  <strong>原因：</strong> messages 字段的构造格式不符合要求，例如括号数量不匹配、缺少必要的键值对等。

  <strong>解决方案：</strong> 请检查`messages`字段的JSON结构是否正确。

  #### 使用 Embedding 模型时，输入不是字符串也不是字符串数组 <span id="7e89870921vrc" /> <span id="value-error-contents-is-neither-str-nor-list-of-str-input-contents" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Value error, contents is neither str nor list of str. : input.contents</span>
  </div>

  <strong>解决方案：</strong> 请修改输入格式为字符串或字符串列表。

  #### 后端服务暂时不可用 <span id="no-backend-server-available-2" /> <span id="no-backend-server-available" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">No backend server available</span>
  </div>

  <strong>原因：</strong> 百炼平台后端服务暂时不可用，可能由服务更新、扩容、资源调度或临时故障导致。

  <strong>解决方案：</strong>

  1. 前往阿里云控制台的[费用与成本](https://usercenter2.aliyun.com/home)页面，确认账号不存在欠费。已欠费请及时充值，充值后等待几分钟生效。
  2. 使用 `curl` 或 `ping` 测试本地网络到 `dashscope.aliyuncs.com` 的连通性，排除网络或防火墙拦截。
  3. 登录阿里云百炼控制台，查看所调用服务的状态是否正常。
  4. 确认账号与网络均正常后，等待几分钟重新调用 API。

  #### Qwen-Long 不支持图片或扫描文档 <span id="0ab4677a2fcii" /> <span id="file-id-file-fe-xxx-format-is-not-supported" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">File \[id:file-fe-xxx] format is not supported.</span>
  </div>

  <strong>原因：</strong> Qwen-Long模型仅限于处理纯文本格式文件（TXT、DOCX、PDF、EPUB、MOBI、MD），不支持图片或扫描文档。

  <strong>解决方案：</strong> 如需对图片内容进行文本提取、分析和总结，可使用千问VL模型。

  #### Qwen-Long 对话请求发出后过早删除了文件 <span id="2903f3bb13wai" /> <span id="file-id-file-fe-cannot-be-found" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">File \[id:file-fe-\*\*\*\*\*\*\*\*\*\*] cannot be found.</span>
  </div>

  <strong>原因：</strong> 仅在Qwen-Long模型的对话场景中，在发起对话请求后的极短时间内调用OpenAI文件兼容接口删除相关文件时才会出现。

  <strong>解决方案：</strong> 请等待模型完成对话后再删除相关文件。

  #### 提供的file-id数量超限 <span id="6dd16086bckk1" /> <span id="too-many-files-provided" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Too many files provided.</span>
  </div>

  <strong>解决方案：</strong> 请统计本次 Qwen-Long 请求引用的不同文件 ID 数量。如果达到 100 个，请分批提交，每批引用少于 100 个文件。

  #### 文件大小超出限制 <span id="02821fafe6pl4" /> <span id="file-id-file-fe-exceeds-size-limit" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">File \[id:file-fe-\*\*\*\*\*\*\*\*\*\*] exceeds size limit.</span>
  </div>

  <strong>解决方案：</strong> 请核对 [Qwen-Long 的文件大小限制](https://help.aliyun.com/zh/model-studio/long-context-qwen-long#4798ba361eox3)。图片最大为 20 MB，其他支持的文件最大为 150 MB。请压缩图片或拆分文档，重新上传后使用新的文件 ID。

  #### 文件页数超出限制 <span id="3a432b04d5xbx" /> <span id="file-id-file-fe-exceeds-page-limits-15000-pages" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">File \[id:file-fe-\*\*\*\*\*\*\*\*\*\*] exceeds page limits (15000 pages).</span>
  </div>

  <strong>解决方案：</strong> 确保文件页数少于15000页。

  #### 文件内容为空 <span id="437b8b12bd4n5" /> <span id="file-id-file-fe-content-blank" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">File \[id:file-fe-\*\*\*\*\*\*\*\*\*\*] content blank.</span>
  </div>

  <strong>解决方案：</strong> 打开原文件，检查能否选中并复制正文。重新上传含有正文的文件。如果文件中只有扫描图片，可使用[视觉理解](https://help.aliyun.com/zh/model-studio/vision)提取文字。

  #### 输入总长度超过了10,000,000 Token <span id="a81cc451ab2hm" /> <span id="total-message-token-length-exceed-model-limit-10000000-tokens" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Total message token length exceed model limit (10000000 tokens).</span>
  </div>

  <strong>解决方案：</strong> 删去无关的历史消息和引用文件，或拆成多次请求，使每次输入的总量不超过报错中给出的 10,000,000 Token。

  #### 使用千问 VL 模型以图像列表方式输入视频时，图像数量不符合要求 <span id="7b6863668blat" /> <span id="the-video-modality-input-does-not-meet-the-requirements-because-the-range-of-sequence-images-shoule-be-4-512-4-80" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The video modality input does not meet the requirements because: the range of sequence images shoule be (4, 512)./(4,80).</span>
  </div>

  <strong>解决方案：</strong> Qwen3-VL与Qwen2.5-VL系列模型需传入4-512张图片；其他模型需传入4-80张图片。详情可参见[图像与视频理解](https://help.aliyun.com/zh/model-studio/vision)。

  #### 向多模态模型（Qwen-VL、QVQ、Qwen-Omni）传入的本地图像或视频超出大小限制 <span id="82de1c8dc2mdr" /> <span id="exceeded-limit-on-max-bytes-per-data-uri-item-10485760-multimodal-file-size-is-too-large" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Exceeded limit on max bytes per data-uri item : 10485760'. / Multimodal file size is too large</span>
  </div>

  <strong>解决方案：</strong>

  - <strong>本地文件</strong>：Base64 编码后单个文件不得超过 10 MB。
  - <strong>文件 URL</strong>：图像文件不得超过 10 MB；对于视频文件，

    - Qwen3-VL、qwen3-vl-max：不超过 2GB；
    - qwen3-vl-plus系列：不超过 1GB；
    - 其他模型不超过 150MB。

  > 压缩文件体积请参见[如何将图像或视频压缩到满足要求的大小？](https://help.aliyun.com/zh/model-studio/vision)

  #### 使用Qwen-Omni或Qwen-TTS 时`voice`参数指定错误 <span id="b976cdf3760zy" /> <span id="input-should-be-cherry-serena-ethan-or-chelsie-parameters-audio-voice" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Input should be 'Cherry', 'Serena', 'Ethan' or 'Chelsie': parameters.audio.voice</span>
  </div>

  <strong>解决方案：</strong> 请从当前模型支持的音色列表中选择 `voice` 的值，注意大小写。

  #### 传入千问VL模型的图像尺寸（长度和宽度）不符合模型的要求 <span id="8f428a371bom3" /> <span id="the-image-length-and-width-do-not-meet-the-model-restrictions" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The image length and width do not meet the model restrictions.</span>
  </div>

  <strong>解决方案：</strong> 图像尺寸需满足以下要求：宽度和高度均不小于10像素，且宽高比不应超过200:1或1:200。

  #### 图像解码失败 <span id="1d27ef1d1byyp" /> <span id="failed-to-decode-the-image-during-the-data-inspection" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Failed to decode the image during the data inspection.</span>
  </div>

  <strong>解决方案：</strong> 请确认图像是否有损坏，以及图像格式是否符合要求。

  #### 无法支持的文件格式或文件无法打开 <span id="56bec83894di6" /> <span id="the-file-format-is-illegal-and-cannot-be-opened-the-audio-format-is-illegal-and-cannot-be-opened-the-media-format-is-not-supported-or-incorrect-for-the-data-inspection" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The file format is illegal and cannot be opened. / The audio format is illegal and cannot be opened. / The media format is not supported or incorrect for the data inspection.</span>
  </div>

  <strong>解决方案：</strong> 请确认文件是否损坏、文件扩展名和实际格式是否匹配、文件格式是否支持。

  #### 缺少用户消息或工作流起始参数传递有误 <span id="a7763649f7vn6" /> <span id="the-input-messages-do-not-contain-elements-with-the-role-of-user" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The input messages do not contain elements with the role of user.</span>
  </div>

  <strong>原因：</strong>

  - 调用模型时，未向模型传入 User Message；
  - 或API调用阿里云百炼工作流应用时，在开始节点中传入的参数，需通过`biz_params`参数传递（而非`user_prompt_params`）。

  <strong>解决方案：</strong> 请确保向模型传入User Message，或正确传递自定义参数。

  #### 服务端无法从指定 URL 下载媒体文件 <span id="download_error" /> <span id="failed-to-download-multimodal-content-download-the-media-resource-timed-out-during-the-data-inspection-process-unable-to-download-the-media-resource-during-the-data-inspection-process" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Failed to download multimodal content. / Download the media resource timed out during the data inspection process. / Unable to download the media resource during the data inspection process.</span>
  </div>

  <strong>原因：</strong>服务端无法下载公网 URL 指向的媒体文件，可能由以下原因导致。

  - <strong>连通性问题：</strong> 使用了[阿里云对象存储服务](https://www.aliyun.com/product/oss)内网地址。
  - <strong>网络延迟：</strong> 跨地域访问引发超时。
  - <strong>服务不稳定：</strong> 源存储服务响应慢或不可达。
  - <strong>安全策略拦截：</strong> 服务端下载公网 URL 时携带的 User-Agent 包含 `DashScopeUserBot` 标识，第三方服务器的安全策略可能拦截该标识导致下载失败。

  <strong>解决方案：</strong>

  - <strong>更换存储服务</strong>

    建议使用与模型服务同地域的存储服务。推荐使用[阿里云对象存储服务](https://www.aliyun.com/product/oss)生成公网链接（请勿使用内网地址）。
  - <strong>调整传输方式</strong>

    若传入公网 URL 方式失败，可参考[传入本地文件（Base64 编码或文件路径）](/zh/model-studio/vision#d987f8de5395x)切换为推荐的传入方式：

    <table style={{ display: "table", tableLayout: "fixed", width: "100%", overflowWrap: "anywhere" }}><colgroup><col style={{ width: "10.57%" }} /><col style={{ width: "20.78%" }} /><col style={{ width: "30.76%" }} /><col style={{ width: "37.89%" }} /></colgroup><thead><tr><th style={{ verticalAlign: "top" }}><p><strong>文件类型</strong></p></th><th style={{ verticalAlign: "top" }}><p><strong>文件规格</strong></p></th><th style={{ verticalAlign: "top" }}><p><strong>DashScope SDK（Python、Java）</strong></p></th><th style={{ verticalAlign: "top" }}><p><strong>OpenAI 兼容 / DashScope HTTP</strong></p></th></tr></thead><tbody><tr><td rowSpan={2} style={{ verticalAlign: "top" }}><p>图像</p></td><td style={{ verticalAlign: "top" }}><p>大于 7MB 小于 10MB</p></td><td style={{ verticalAlign: "top" }}><p>传入本地路径</p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>小于 7MB</p></td><td style={{ verticalAlign: "top" }}><p>传入本地路径</p></td><td style={{ verticalAlign: "top" }}><p>Base64 编码</p></td></tr><tr><td rowSpan={3} style={{ verticalAlign: "top" }}><p>视频</p></td><td style={{ verticalAlign: "top" }}><p>大于 100 MB</p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>大于 7MB 小于 100 MB</p></td><td style={{ verticalAlign: "top" }}><p>传入本地路径</p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>小于 7MB</p></td><td style={{ verticalAlign: "top" }}><p>传入本地路径</p></td><td style={{ verticalAlign: "top" }}><p>Base64 编码</p></td></tr><tr><td rowSpan={3} style={{ verticalAlign: "top" }}><p>音频</p></td><td style={{ verticalAlign: "top" }}><p>大于 10 MB</p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>大于 7MB 小于 10 MB</p></td><td style={{ verticalAlign: "top" }}><p>传入本地路径</p></td><td style={{ verticalAlign: "top" }}><p>仅支持公网 URL，建议使用<a href="https://www.aliyun.com/product/oss">阿里云对象存储服务</a></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>小于 7MB</p></td><td style={{ verticalAlign: "top" }}><p>传入本地路径</p></td><td style={{ verticalAlign: "top" }}><p>Base64 编码</p></td></tr></tbody></table>

    > Base64 编码会增大数据体积，原始文件大小应小于 7 MB。

    > 使用 Base64 或本地路径可避免服务端下载超时，提升稳定性。
  - <strong>放行</strong>`DashScopeUserBot`

    若图片托管在您控制的服务器上，请在安全策略中放行 User-Agent 包含 `DashScopeUserBot` 的请求。也可改用[传入本地文件（Base64 编码或文件路径）](/zh/model-studio/vision#d987f8de5395x)的方式，避免服务端下载公网 URL。

  #### 传入的资源URL无效或无法访问 <span id="6fccfc0574up1" /> <span id="failed-to-find-the-requested-media-resource-during-the-data-inspection-process" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Failed to find the requested media resource during the data inspection process.</span>
  </div>

  <strong>解决方案：</strong>

  - 确认URL格式正确且可访问
  - 确认资源文件未被删除或移动
  - 确认URL未过期（如使用OSS签名URL，需检查有效期）

  #### 模型与调用接口不匹配或 SDK 版本过低 <span id="error_url" /> <span id="url-error-please-check-url" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">url error, please check url！</span>
  </div>

  <strong>原因一：</strong> 模型名称与API 端点不匹配：例如调用纯文本模型时使用了多模态接口，或者调用多模态模型时使用了纯文本接口。

  <strong>解决方案：</strong>

  1. 通过DashScope使用qwen3.7-plus、qwen3-vl-plus、qwen3.8-max、qwen3.8-flash等<strong>多模态模型</strong>时：需使用client.multimodal.chat.create() 或multimodal-generation端点，具体参考[图像与视频理解](https://help.aliyun.com/zh/model-studio/vision)。从纯文本模型（如qwen3.7-max）切换为多模态模型（如qwen3.8-max）时，需将调用方式从client.chat.completions.create() 改为client.multimodal.chat.create()，否则会返回url error。

     > 若使用 spring-ai-alibaba 框架，请确认是否设置多模态参数[withMultiModel](https://github.com/spring-ai-alibaba/examples/blob/c66ffdec789defe4adf86b34bac0084df3b71e92/spring-ai-alibaba-multi-model-example/dashscope-multi-model/src/main/java/com/alibaba/cloud/ai/example/multi/controller/MultiModelController.java#L82)。
  2. 通过DashScope使用qwen3.7-max、qwen-plus、deepseek-v4-pro等<strong>纯文本模型</strong>时，需使用client.chat.completions.create() 或 text-generation 端点，具体参考[概述](text-generation.md)。
  3. 通过DashScope使用CosyVoice<strong>声音复刻</strong>接口时：该接口包含 `model` 与 `target_model` 参数：需将 `model` 设置为 `voice-enrollment`， `target_model` 设置为具体的 CosyVoice 模型，具体参考[CosyVoice声音复刻/设计API](https://help.aliyun.com/zh/model-studio/cosyvoice-clone-design-api)。

  <strong className="error-next">原因二：</strong>DashScope SDK 版本过低：调用图像/视频生成模型时，旧版SDK无法识别正确的服务端地址；

  <strong>解决方案：</strong>[升级 SDK 版本](https://help.aliyun.com/zh/model-studio/install-sdk)

  #### 调用模型时，传入的OSS中带签名的文件URL已经过期 <span id="3ba5afbd70phx" /> <span id="dont-have-authorization-to-access-the-media-resource-during-the-data-inspection-process" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Don't have authorization to access the media resource during the data inspection process.</span>
  </div>

  <strong>解决方案：</strong> 请确保在文件URL的有效期内访问该文件。

  #### 多模态请求的 `content` 数组包含无效的键 <span id="2e18d98a0djz7" /> <span id="the-item-of-content-should-be-a-message-of-a-certain-modal" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The item of content should be a message of a certain modal.</span>
  </div>

  <strong>原因：</strong> 使用DashScope SDK调用多模态模型时，`content` 数组中每个元素的键必须为以下值之一：`image`、`video`、`audio` 或 `text`。

  <strong>解决方案：</strong> 请使用正确的`content`参数。

  #### 传入的视频文件无效 <span id="43da9d83ef2dz" /> <span id="invalid-video-file" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Invalid video file.</span>
  </div>

  <strong>解决方案：</strong> 请检查视频文件是否损坏或格式是否正确。

  #### 传入千问VL模型或者Qwen-Omni 模型的视频时长超过限制 <span id="4789f1ff21nlu" /> <span id="the-video-modality-input-does-not-meet-the-requirements-because-the-video-file-is-too-long" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The video modality input does not meet the requirements because: The video file is too long.</span>
  </div>

  <strong>解决方案：</strong>

  - Qwen2.5-VL模型支持的视频时长应在2秒至10分钟之间。
  - 其他千问VL或 Qwen-Omni-Turbo 模型支持的视频时长应在2秒至40秒之间。

  其他 Qwen-Omni 型号的视频限制见[单一模态输入](https://help.aliyun.com/zh/model-studio/qwen-omni#h2-single-modal-input)。

  #### 缺少入参 <span id="936d0ca16e2wm" /> <span id="field-required-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Field required: xxx</span>
  </div>

  <strong>解决方案：</strong> 请根据错误提示`xxx`补充对应的参数。

  #### 缺少入参，或入参格式错误 <span id="cb2ec4543be2h" /> <span id="the-request-is-missing-required-parameters-or-in-a-wrong-format-please-check-the-parameters-that-you-send" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The request is missing required parameters or in a wrong format, please check the parameters that you send.</span>
  </div>

  <strong>解决方案：</strong> 请检查请求参数是否完整且格式正确。

  #### 参数错误，缺少参数或者参数格式问题等 <span id="3443400d5aoxp" /> <span id="missing-training-files" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Missing training files.</span>
  </div>

  #### style不在枚举范围内 <span id="a92e9d7b84avs" /> <span id="the-style-is-invalid" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The style is invalid.</span>
  </div>

  <strong>解决方案：</strong> 请检查`style`参数的取值是否正确。

  #### style\_level不在枚举范围内 <span id="39a57aedebi9f" /> <span id="the-style-level-is-invalid" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The style\_level is invalid.</span>
  </div>

  <strong>解决方案：</strong> 详情参见[EMO 视频生成](https://help.aliyun.com/zh/model-studio/emo-api)。

  #### video\_ratio 入参只能为 9:16 或 3:4 <span id="d147c86a163yl" /> <span id="parameters-video-ratio-must-be-9-16-or-3-4" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">parameters.video\_ratio must be 9:16 or 3:4.</span>
  </div>

  <strong>解决方案：</strong> 请修改`video_ratio`参数为 "9:16" 或 "3:4"。

  #### 输入参数超出范围 <span id="f78e96731aa4l" /> <span id="the-xxx-parm-is-invalid" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">the xxx parm is invalid!</span>
  </div>

  <strong>解决方案：</strong> 详情参见[视频风格重绘](https://help.aliyun.com/zh/model-studio/video-style-transform-api-reference)。

  #### 输入JSON错误 <span id="f74242572fvns" /> <span id="input-json-error" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">input json error.</span>
  </div>

  <strong>解决方案：</strong> 请检查请求的JSON格式是否正确。

  #### 读取图像失败 <span id="3aa64fea0bu40" /> <span id="read-image-error" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">read image error.</span>
  </div>

  <strong>解决方案：</strong> 请检查图像文件是否损坏或格式是否正确。

  #### 输入参数值超出范围 <span id="d2c213820br34" /> <span id="the-parameters-must-conform-to-the-specification-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">the parameters must conform to the specification: xxx.</span>
  </div>

  <strong>解决方案：</strong> 请根据错误提示`xxx`检查并修正参数值。

  #### coarse\_image分辨率和person\_image不一致 <span id="7e3ee4babdgjw" /> <span id="the-size-of-person-image-and-coarse-image-are-not-the-same" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The size of person image and coarse\_image are not the same.</span>
  </div>

  <strong>解决方案：</strong> 请确保`coarse_image`和`person_image`的分辨率一致。

  #### 缺少必要的接口调用参数或参数越界 <span id="4801e93aceyx4" /> <span id="the-request-is-missing-required-parameters-or-the-parameters-are-out-of-the-specified-range-please-check-the-parameters-that-you-send" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The request is missing required parameters or the parameters are out of the specified range, please check the parameters that you send.</span>
  </div>

  <strong>解决方案：</strong> 请检查并修正请求参数。

  #### 图片格式错误 <span id="02fbd65b8914g" /> <span id="image-format-error" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">image format error</span>
  </div>

  <strong>解决方案：</strong> 需要是图片url或者Base64字符串。

  #### 请求参数中需要有messages字段 <span id="c44c41e120xr0" /> <span id="no-messages-found-in-input" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">No messages found in input</span>
  </div>

  <strong>解决方案：</strong> 详情参见[千问-图像编辑](https://help.aliyun.com/zh/model-studio/qwen-image-edit-api)。

  #### 输入图片格式错误或文件损坏 <span id="942bf3bd8bsz2" /> <span id="invalid-image-format-or-corrupted-file" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Invalid image format or corrupted file</span>
  </div>

  <strong>解决方案：</strong> 请检查文件是否可正常打开和下载，确保文件完整且格式符合要求。

  #### 图片不能下载 <span id="1356a14c63oq9" /> <span id="download-image-failed" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">download image failed</span>
  </div>

  <strong>解决方案：</strong> 请检查文件是否可正常下载。

  #### messages数组长度仅支持 1 <span id="913b3852abn4n" /> <span id="messages-length-only-support-1" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">messages length only support 1</span>
  </div>

  <strong>解决方案：</strong> 即只能传入一条对话消息。详情参见[千问-图像编辑](https://help.aliyun.com/zh/model-studio/qwen-image-edit-api)。

  #### content数组长度仅支持为2 <span id="23cf5fcc0dc3m" /> <span id="content-length-only-support-2" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">content length only support 2</span>
  </div>

  <strong>解决方案：</strong> 即只能传入一组text和image。详情参见[千问-图像编辑](https://help.aliyun.com/zh/model-studio/qwen-image-edit-api)。

  #### 请求参数缺少image或text字段 <span id="20bab1af67gld" /> <span id="lack-of-image-or-text" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">lack of image or text</span>
  </div>

  <strong>解决方案：</strong> 详情参见[千问-图像编辑](https://help.aliyun.com/zh/model-studio/qwen-image-edit-api)。

  #### 请求参数不合法，参数`n`（生成图片数量）只能设置为1 <span id="802dc15665v51" /> <span id="num-images-per-prompt-must-be-1" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">num\_images\_per\_prompt must be 1.</span>
  </div>

  <strong>解决方案：</strong> 请将参数`n`的值设置为1。

  #### 音频、图片格式不符合要求 <span id="a5b8a6b1beq55" /> <span id="input-files-format-not-supported" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Input files format not supported.</span>
  </div>

  <strong>解决方案：</strong> 音频支持格式mp3, wav, aac，图片支持格式jpg, jpeg, png, bmp, webp。详情参见[LivePortrait 视频生成](https://help.aliyun.com/zh/model-studio/liveportrait-api)。

  #### 输入文件下载失败 <span id="27d828761enyc" /> <span id="failed-to-download-input-files" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Failed to download input files.</span>
  </div>

  <strong>解决方案：</strong> 请检查文件URL是否可访问，网络是否通畅。

  #### 输入图像下载失败 <span id="d3dc2298f58xl" /> <span id="oss-download-error" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">oss download error.</span>
  </div>

  <strong>解决方案：</strong> 请检查图像的OSS链接是否正确且可访问。

  #### 图像内容不合规 <span id="2df01b4b59aj3" /> <span id="the-image-content-does-not-comply-with-green-network-verification" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The image content does not comply with green network verification.</span>
  </div>

  <strong>解决方案：</strong> 请更换符合内容安全规范的图像。

  #### 读取视频失败 <span id="5ee56eeaa09re" /> <span id="read-video-error" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">read video error.</span>
  </div>

  <strong>解决方案：</strong> 请检查视频文件是否损坏或格式不受支持。

  #### 输入图像的尺寸过小或者过大 <span id="53168a7affchp" /> <span id="the-size-of-input-image-is-too-small-or-too-large" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">the size of input image is too small or too large.</span>
  </div>

  <strong>解决方案：</strong> 请调整图像尺寸以符合API要求。

  #### 服装类型或画幅参数可能无效 <span id="b985256a56crq" /> <span id="the-request-parameter-is-invalid-please-check-the-request-parameter" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The request parameter is invalid, please check the request parameter.</span>
  </div>

  <strong>原因：</strong> 该报错为多场景通用报错：可能是`clothes_type`入参不合规（AI试衣-图片分割），也可能是画幅入参不合规。

  <strong>解决方案：</strong> 详情参见[AI试衣-图片分割](https://help.aliyun.com/zh/model-studio/aitryon-parsing-api)；若为画幅入参问题，可选"1:1"或"3:4"。

  #### 参数类型或值不符合要求 <span id="424c936759loo" /> <span id="the-type-or-value-of-parameter-is-out-of-definition" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The type or value of \{parameter} is out of definition.</span>
  </div>

  <strong>解决方案：</strong> 详情参见[LivePortrait 视频生成](https://help.aliyun.com/zh/model-studio/liveportrait-api)。

  #### 语音服务超过 23 秒未收到数据 <span id="7b9f15725drh2" /> <span id="request-timeout-after-23-seconds" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">request timeout after 23 seconds.</span>
  </div>

  <strong>原因：</strong> 超过23秒未向服务发送数据。该报错信息在使用[实时语音合成（Sambert）](https://help.aliyun.com/zh/model-studio/sambert-speech-synthesis)、[语音识别（Paraformer）](https://help.aliyun.com/zh/model-studio/paraformer-real-time-speech-recognition-api-reference)和[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)时产生。

  <strong>解决方案：</strong> 请检查为什么长时间未向服务器发送数据。如果长时间（超过23秒）不向服务端发送消息，请及时结束任务。

  #### 实时语音合成可能未收到待合成文本 <span id="dc047c34e6lzk" /> <span id="please-ensure-input-text-is-valid" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Please ensure input text is valid.</span>
  </div>

  <strong>原因：</strong> 若您使用[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)，此错误通常是由于未发送待合成文本引起的。可能原因包括：参数遗漏（未为 `text` 参数赋值）或代码异常（导致对 `text` 参数的赋值失败）。

  <strong>解决方案：</strong> 请排查代码，确保 `text` 参数被正确赋值并发送。

  #### WebSocket 事件缺少必填参数或调用顺序有误 <span id="2672a27f04522" /> <span id="missing-required-parameter-xxx-please-follow-the-protocol" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Missing required parameter 'xxx'! Please follow the protocol!</span>
  </div>

  <strong>错误示例：</strong>

  - Missing required parameter 'payload.model'! Please follow the protocol!
  - Missing required parameter 'payload.task\_group'! Please follow the protocol!

  <strong>原因：</strong>

  1. WebSocket 事件 JSON 格式有误（通用原因）。

     使用 WebSocket 协议调用模型时，发送的 JSON 格式不正确，常见问题包括：

     - JSON 结构层级错误，参数没有放在正确的嵌套层级下。
     - 参数名拼写错误，例如 `task_group` 写成 `taskgroup`。
     - 参数值为空或未正确赋值。
  2. stop 后未重新调用 call 方法（特定场景）。

     仅适用于以下场景：使用 Fun-ASR 或 Paraformer 实时语音识别的DashScope Java SDK。

     调用 `stop()` 方法结束本次识别后，没有重新调用 `call()` 方法就继续发送数据，导致会话状态异常，触发该报错。

     <strong>SDK 用户与 WebSocket 用户的区别：</strong>"Missing required parameter"是服务端返回的协议层错误，仅在直接使用 WebSocket 协议时出现。如果使用 DashScope Java SDK 的 Recognition 类，SDK 会在客户端拦截此类操作，抛出"状态无效：预期的识别状态应为已启动，但当前为空闲状态"（Invalid state）异常，而非返回"Missing required parameter"错误。

  <strong>解决方案：</strong>

  1. 针对原因1，检查 JSON 格式与参数。
  2. 针对原因2，确保每次调用 `stop()` 之后，下一轮识别前必须重新调用 `call()` 方法。如果使用 DashScope Java SDK，请留意客户端抛出的"状态无效"（Invalid state）异常；如果直接使用 WebSocket 协议，则会收到"Missing required parameter"错误。

  #### 实时语音合成的音色无效或与模型不匹配 <span id="4f506a938a4qe" /> <span id="tts-engine-return-error-code-418" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">\[tts:]Engine return error code: 418</span>
  </div>

  <strong>原因：</strong> 使用[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)，请求参数 `voice`（音色）不正确，或 `model`（模型）与 `voice`（音色）版本不匹配。

  <strong>解决方案：</strong>

  1. <strong>检查</strong> `voice` <strong>参数赋值</strong>：

     - 如果使用的是默认音色，请对照[Python SDK](/zh/model-studio/cosyvoice-websocket-sdk-python)中的“voice参数”进行确认。
     - 如果使用的是声音复刻音色，请通过[CosyVoice声音复刻/设计API](/zh/model-studio/cosyvoice-clone-design-api)接口确认音色状态为“OK”，并确保音色归属账号与调用账号一致。
  2. <strong>检查版本匹配</strong>：v2模型只能使用v2的音色，v1模型只能使用v1的音色，两者不可混用。

  #### 实时语音合成可能未指定音色 <span id="a4600d0262hc3" /> <span id="request-voice-is-invalid" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Request voice is invalid!</span>
  </div>

  <strong>原因：</strong> 若您使用[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)，此错误通常是因为未设置音色。

  <strong>解决方案：</strong> 请检查是否对`voice`参数赋值。若您使用[WebSocket API参考](https://help.aliyun.com/zh/model-studio/cosyvoice-websocket-api)，请参照API文档按照正确JSON格式配置参数。

  #### 多图参考的两个参数数组长度不一致 <span id="237cb9c9eecp3" /> <span id="ref-images-url-and-obj-or-bg-must-be-the-same-length" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">ref\_images\_url and obj\_or\_bg must be the same length.</span>
  </div>

  <strong>原因：</strong> 使用[万相-视频编辑（2.1）](https://help.aliyun.com/zh/model-studio/legacy-wanx-vace-api-reference)的多图参考功能时，`ref_images_url`和`obj_or_bg`的数组长度不一致。

  <strong>解决方案：</strong> 请确保`ref_images_url`和`obj_or_bg`的数组长度一致。

  #### 输入参数不满足入参要求 <span id="1a67cab97bzx3" /> <span id="check-input-data-style" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">check input data style.</span>
  </div>

  <strong>解决方案：</strong> 请检查并修正输入参数。

  #### 传入了错误格式的 content 字段 <span id="6aea77ceaelrp" /> <span id="an-error-during-model-pre-process" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">An error during model pre-process.</span>
  </div>

  <strong>解决方案：</strong>

  - 若通过代码调用，请勿将content设置为如`[{"type": "text", "text": "你是谁？"}]`的array类型。
  - 若使用 [Cline](https://help.aliyun.com/zh/model-studio/cline) ，请在设置界面单击`MODEL CONFIGURATION`，并勾选 <strong>Enable R1 messages format</strong>。

  #### 输入图像尺寸或输出图像文件大小超限 <span id="80fd826206ngp" /> <span id="the-image-size-is-not-supported-for-the-data-inspection" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">The image size is not supported for the data inspection.</span>
  </div>

  <strong>原因：</strong>

  - 传入千问VL模型的图像尺寸（长度和宽度）不符合模型的要求。
  - 输出图像大小超出限制（10MB）。

  <strong>解决方案：</strong>

  - 图像尺寸需满足以下要求：

    - 图像的宽度和高度均不小于10像素。
    - 宽高比不应超过200:1或1:200
  - 调整生成图像的参数。

  #### 图像 URL 返回的 `Content-Type` 不正确 <span id="065e89dd58uf2" /> <span id="wrong-content-type-of-multimodal-url" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Wrong Content-Type of multimodal url</span>
  </div>

  <strong>原因：</strong>URL请求的响应头信息`Content-Type`字段不正确。

  > 千问VL模型支持的Content Type为：image/bmp、image/bmp、image/icns、image/x-icon、image/jpeg、image/jp2、image/png、image/sgi、image/tiff、image/webp。详情可参见[千问VL模型支持的图像](https://help.aliyun.com/zh/model-studio/vision)。

  <strong>解决方案：</strong>

  <Accordion title="查看 Content-Type 字段">
    1. 打开浏览器（如Chrome或Firefox）。
    2. 打开开发者工具（通常按F12或右键选择“检查”）。
    3. 切换到Network标签。
    4. 将图片的URL输入到地址栏并访问。
    5. 找到对应的请求，查看Headers部分，在“响应头”（Response Headers）部分中查找Content-Type字段。
  </Accordion>

  #### 缺少入参`image_url` <span id="068dee94174u6" /> <span id="field-required-image-url" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Field required: image\_url</span>
  </div>

  <strong>解决方案：</strong> 请参考[Emoji 视频生成](https://help.aliyun.com/zh/model-studio/emoji-api)，传入`image_url`参数。

  #### 缺少入参`driven_id` <span id="e204d0079324i" /> <span id="field-required-driven-id" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Field required: driven\_id</span>
  </div>

  <strong>解决方案：</strong> 请参考[Emoji 视频生成](https://help.aliyun.com/zh/model-studio/emoji-api)，传入`driven_id`参数。

  #### 输入`ext_bbox`参数无效 <span id="6b8ba11ceeyae" /> <span id="invalid-ext-bbox" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Invalid ext\_bbox</span>
  </div>

  <strong>解决方案：</strong> 请参考[Emoji 视频生成](https://help.aliyun.com/zh/model-studio/emoji-api)，传入正确的`ext_bbox`。

  #### 输入`driven_id`不存在 <span id="ed5667fb76b8l" /> <span id="driven-not-exist-driven-id" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Driven not exist: driven\_id</span>
  </div>

  <strong>解决方案：</strong> 请参考[Emoji 视频生成](https://help.aliyun.com/zh/model-studio/emoji-api)，传入正确的`driven_id`。

  #### 启用 SSML 后多次发送了 `continue-task` 指令 <span id="fc77e3fcbfax3" /> <span id="text-request-limit-violated-expected-1" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Text request limit violated, expected 1.</span>
  </div>

  <strong>原因：</strong>在调用CosyVoice语音合成的[WebSocket API参考](https://help.aliyun.com/zh/model-studio/cosyvoice-websocket-api)时，将`enable_ssml`设为`true`后多次发送continue-task指令。

  <strong>解决方案：</strong> `enable_ssml`设为`true`后，只允许发送一次continue-task指令。

  #### CosyVoice 模型或音色不支持 SSML，或未正确启用 SSML <span id="01c99b4504lv5" /> <span id="ssml-text-is-not-supported-at-the-moment" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">SSML text is not supported at the moment!</span>
  </div>

  <strong>原因：</strong>使用CosyVoice语音合成功能时，当前模型或音色不支持 SSML，或未正确启用 SSML 功能。

  <strong>解决方案：</strong>请根据[限制与约束](https://help.aliyun.com/zh/model-studio/introduction-to-cosyvoice-ssml-markup-language)进行排查

  #### CosyVoice 语音合成的 `instruction` 参数无效 <span id="17aa73b94884d" /> <span id="tts-engine-return-error-code-428" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">\[tts:]Engine return error code: 428</span>
  </div>

  <strong>原因：</strong>CosyVoice语音合成`instruction` 参数使用有误，具体可能包括以下情况

  - <strong>长度超限</strong>：`instruction` 不可超过 100 字符（汉字按 2 个字符计算，其余字符按 1 个字符计算）
  - <strong>格式有误</strong>或<strong>语言有误</strong>：仅以下 CosyVoice 模型支持 `instruction`，且规则各不相同：

    - cosyvoice-v3.5-flash、cosyvoice-v3.5-plus：可自由输入任意指令（如情感、语速等）
    - cosyvoice-v3-flash：

      - 须按固定格式编写
      - 仅支持中文 `instruction`
      - 不同音色支持的 `instruction` 不同，详情请参见[CosyVoice音色列表](/zh/model-studio/cosyvoice-voice-list)

  <strong>解决方案：</strong>

  - 检查 `instruction` 字符长度是否超过 100
  - 确认所用模型是否支持 `instruction` 参数
  - 使用 cosyvoice-v3-flash 时，确保 `instruction` 为中文且符合对应音色的固定格式

  #### 使用Fun-Music模型时，请求中未提供`lyrics`或`prompt`参数 <span id="a3b7e2c4f1m8k" /> <span id="at-least-one-of-lyrics-or-prompt-must-be-provided" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">At least one of 'lyrics' or 'prompt' must be provided.</span>
  </div>

  <strong>解决方案：</strong> 请在请求中至少提供`lyrics`或`prompt`参数之一。

  #### 使用Fun-Music模型时，歌词内容检测未通过，可能包含侵权内容 <span id="b0c4d1e5f2t5r" /> <span id="lyrics-content-is-illegal-and-cannot-be-used-for-music-generation" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
    <span className="error-code-message">Lyrics content is illegal and cannot be used for music generation.</span>
  </div>

  <strong>解决方案：</strong> 请修改歌词内容，确保不包含侵权或违规内容后重试。

  #### 使用 OpenAI 兼容协议时，`seed` 参数设置未在 \[0, 2³¹-1]的范围内 <span id="ac2f420bc14i2" /> <span id="1-is-lesser-than-the-minimum-of-0-seed-seed-must-be-integer" /> <span id="c79a10f70ad2j" /> <span id="400-invalid-request-error-invalid-value" /> <span id="invalid-request-error-invalid-value" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_request\_error-invalid\_value</span>
    <span className="error-code-message">-1 is lesser than the minimum of 0 - 'seed'/'seed' must be Integer</span>
  </div>

  <strong>解决方案：</strong> 将`seed`参数设置在 \[0, 2<sup>31</sup>-1]的范围内。

  #### 请求时没有提供 `model` 参数 <span id="3a92c18ee560a" /> <span id="you-must-provide-a-model-parameter" /> <span id="43282c028ar0z" /> <span id="400-invalid-request-error" /> <span id="invalid-request-error" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_request\_error</span>
    <span className="error-code-message">you must provide a model parameter.</span>
  </div>

  <strong>解决方案：</strong> 请在请求中添加`model`参数。

  #### 当前使用的模型不支持设定参数 `enable_thinking` <span id="50ea597fd7awl" /> <span id="the-model-xxx-does-not-support-enable-thinking" /> <span id="8185ed2587vjd" /> <span id="400-invalidparameter-notsupportenablethinking" /> <span id="invalidparameter-notsupportenablethinking" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter.NotSupportEnableThinking</span>
    <span className="error-code-message">The model xxx does not support enable\_thinking.</span>
  </div>

  <strong>解决方案：</strong> 请求时去掉`enable_thinking`参数，或使用支持思考模式的模型。

  #### Qwen-TTS 合成模型与复刻音色使用的模型不一致 <span id="29219324c410f" /> <span id="the-requested-voice-xxx-is-not-supported" /> <span id="a49d5136b1e1c" /> <span id="400-invalid-value" /> <span id="invalid-value" />

  <div className="error-signature">
    <span className="error-code-name">invalid\_value</span>
    <span className="error-code-message">The requested voice 'xxx' is not supported.</span>
  </div>

  <strong>原因：</strong> 在进行Qwen-TTS实时语音合成时，选用的音色是通过Qwen-TTS声音复刻功能生成的，但二者使用的模型不同。

  <strong>解决方案：</strong> 请检查声音复刻时的请求参数`target_model`和语音合成时的请求参数`model`是否一致。

  #### API Key 所属的阿里云账号存在欠费，导致访问被拒绝 <span id="overdue_payment" /> <span id="access-denied-please-make-sure-your-account-is-in-good-standing" /> <span id="083013fdf2buo" /> <span id="400-arrearage" /> <span id="arrearage" />

  <div className="error-signature">
    <span className="error-code-name">Arrearage</span>
    <span className="error-code-message">Access denied, please make sure your account is in good standing.</span>
  </div>

  <strong>解决方案：</strong>前往[费用与成本](https://usercenter2.aliyun.com/home)查看是否欠费：

  - 未欠费：请确认该 API Key 是否属于当前账号。如果账号不存在欠费的情况，可能账户出现异常，详情请联系客服进一步排查。
  - 欠费：请及时充值。充值后，系统余额可能存在延迟，请稍等后重试。

  <Note>
    Q：购买了资源包，且只调用了资源包内的模型，为什么会欠费？

    A：请核对资源包的可抵扣范围。以qwen-plus/qwen-plus-latest系列资源包为例：

    资源包仅可抵扣qwen-plus、qwen-plus-latest模型input tokens和output tokens费用，且仅支持抵扣单次请求输入在0\<Token≤128K阶梯范围内产生的实时推理费用（非思考模式）

    不支持抵扣的费用包括：

    - 单次请求输入在Token>128K阶梯范围产生的费用。
    - Batch调用、上下文缓存、模型调优、模型部署产生的费用。
  </Note>

  #### 账号欠费或余额不足，第三方客户端提示计费错误 <span id="openclaw-billing-error" /> <span id="api-provider-returned-a-billing-error-your-api-key-has-run-out-of-credits-or-has-an-insufficient-balance-check-your-providers-billing-dashboard-and-top-up-or-switch-to-a-different-api-key" />

  <div className="error-signature">
    <span className="error-code-name">Arrearage</span>
    <span className="error-code-message">API provider returned a billing error — your API key has run out of credits or has an insufficient balance. Check your provider's billing dashboard and top up or switch to a different API key.</span>
  </div>

  <strong>原因：</strong> 通过 OpenClaw 等第三方客户端调用百炼时，若底层账号欠费或余额不足，客户端会将服务端返回的计费类错误聚合为此英文提示。其底层对应的百炼服务端错误码为 Arrearage（即上文 <strong>Access denied, please make sure your account is in good standing.</strong>），并非客户端本身的计费问题。

  <strong>解决方案：</strong> 前往[费用与成本](https://usercenter2.aliyun.com/home)查看账号是否欠费：欠费请及时充值（充值后系统余额可能存在延迟，请稍候后重试）；未欠费请确认调用所用的 API Key 是否属于当前账号。

  #### 账号余额不足导致服务暂停 <span id="isv-out-of-service-2" /> <span id="isv-out-of-service" />

  <div className="error-signature">
    <span className="error-code-name">Arrearage</span>
    <span className="error-code-message">isv.OUT\_OF\_SERVICE</span>
  </div>

  <strong>原因：</strong> 阿里云账户余额不足，导致服务被暂停。其底层原因与本节的 Arrearage（`Access denied, please make sure your account is in good standing.`）一致，均为账户欠费。

  <strong>解决方案：</strong> 前往[费用与成本](https://usercenter2.aliyun.com/home)为阿里云账户充值，余额充足后服务自动恢复。

  #### 阿里云账号被限制下单 <span id="contain-forbidden-create-order-label-2" /> <span id="contain-forbidden-create-order-label" /> <span id="forbidden-label-h2" /> <span id="400-contain-forbidden-label-error" /> <span id="contain-forbidden-label-error" />

  <div className="error-signature">
    <span className="error-code-name">Contain.Forbidden.Label.Error</span>
    <span className="error-code-message">contain forbidden create order label</span>
  </div>

  <strong>原因：</strong> 阿里云账号存在禁止下单的标签，本次下单请求被拦截，无法下单。

  <strong>解决方案：</strong> 通过[错误码诊断](https://api.aliyun.com/troubleshoot?q=Contain.Forbidden.Label.Error)查看该错误码的诊断结果；并联系客服确认该标签的添加原因并申请解除，解除后重新下单。

  #### 输入或者输出包含疑似敏感内容被绿网拦截 <span id="inappropriate_content" /> <span id="inappropriate-content" /> <span id="input-or-output-data-may-contain-inappropriate-content-input-data-may-contain-inappropriate-content-output-data-may-contain-inappropriate-content" /> <span id="f836121381tv2" /> <span id="400-datainspectionfailed-data-inspection-failed" /> <span id="datainspectionfailed-data-inspection-failed" />

  <div className="error-signature">
    <span className="error-code-name">DataInspectionFailed/data\_inspection\_failed</span>
    <span className="error-code-message">Input or output data may contain inappropriate content. / Input data may contain inappropriate content. / Output data may contain inappropriate content.</span>
  </div>

  <strong>解决方案：</strong> 请修改输入内容后重试。如需申请内容审核，请按[申请流程](https://help.aliyun.com/zh/model-studio/content-security#h2-whitelist-apply)提交工单。审核通过后，指定内容将加入允许名单。

  #### 输入数据（如提示词或图像）可能包含敏感内容 <span id="63fcebbe0960k" /> <span id="input-xxx-data-may-contain-inappropriate-content" />

  <div className="error-signature">
    <span className="error-code-name">DataInspectionFailed/data\_inspection\_failed</span>
    <span className="error-code-message">Input xxx data may contain inappropriate content.</span>
  </div>

  <strong>解决方案：</strong> 内容合规检查，请修改输入后重试。

  #### 输入图片未通过推理前的内容安全检测 <span id="qwen_img_prefilter_h3" /> <span id="qwen-rejected-the-input-image-before-model-inference-no-actual-ad-porn-ocr-result-was-produced" />

  <div className="error-signature">
    <span className="error-code-name">DataInspectionFailed/data\_inspection\_failed</span>
    <span className="error-code-message">Qwen rejected the input image before model inference; no actual ad/porn/OCR result was produced.</span>
  </div>

  <strong>原因：</strong> 输入图片在进入模型推理前，被内容安全前置检测（绿网）判定为疑似包含敏感或违规内容而拦截。模型未对该图片进行推理，因此不会返回任何识别、OCR 或分析结果。此为对多模态输入图片的安全合规前置校验，与上文输入内容被绿网拦截属同一内容安全机制。

  <strong>解决方案：</strong> 请更换或修改输入图片后重试；若确认图片内容合规仍被持续拦截，可提交工单进一步核实。

  #### Paraformer 无法下载待识别的录音文件 <span id="9e997f8c55374" /> <span id="the-audio-file-cannot-be-downloaded" /> <span id="c04b23ec0bugz" /> <span id="400-invalidfile-downloadfailed" /> <span id="invalidfile-downloadfailed" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.DownloadFailed</span>
    <span className="error-code-message">The audio file cannot be downloaded.</span>
  </div>

  <strong>原因：</strong> 使用[语音识别（Paraformer）](https://help.aliyun.com/zh/model-studio/paraformer-real-time-speech-recognition-api-reference)录音文件识别，待识别文件下载失败。

  <strong>解决方案：</strong> 请检查待识别音频文件URL是否可通过公网访问。

  #### 音频长度不符合要求 <span id="76b72eb9880df" /> <span id="audio-length-must-be-between-1s-and-300s" /> <span id="208735a309uny" /> <span id="400-invalidfile-audiolengtherror" /> <span id="invalidfile-audiolengtherror" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.AudioLengthError</span>
    <span className="error-code-message">Audio length must be between 1s and 300s.</span>
  </div>

  <strong>解决方案：</strong> 请确保音频时长在\[1, 300]秒范围内

  #### 音频长度不符合要求 <span id="e507f88361jnq" /> <span id="audio-length-must-be-between-1s-and-180s" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.AudioLengthError</span>
    <span className="error-code-message">Audio length must be between 1s and 180s.</span>
  </div>

  <strong>解决方案：</strong> 请确保音频时长在\[1, 180]秒范围内。

  #### 输入图片中没有人或未检测到人脸 <span id="7e27bbf8cfu8u" /> <span id="the-input-image-has-no-human-body-please-upload-other-image-with-single-person" /> <span id="8ef7e181d1yp6" /> <span id="400-invalidfile-nohuman" /> <span id="invalidfile-nohuman" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.NoHuman</span>
    <span className="error-code-message">The input image has no human body. Please upload other image with single person.</span>
  </div>

  <strong>解决方案：</strong> 请上传单人照。

  #### 上传图片中人物占比不符合要求 <span id="87bd5233266g8" /> <span id="the-proportion-of-the-detected-person-in-the-picture-is-too-large-or-too-small-please-upload-other-image" /> <span id="1c86f01821u2j" /> <span id="400-invalidfile-bodyproportion" /> <span id="invalidfile-bodyproportion" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.BodyProportion</span>
    <span className="error-code-message">The proportion of the detected person in the picture is too large or too small, please upload other image.</span>
  </div>

  <strong>解决方案：</strong> 请上传符合人物占比要求的图片。

  #### 上传图片中的面部可见度或朝向不符合要求 <span id="fb4858cfbfoew" /> <span id="the-pose-of-the-detected-face-is-invalid-please-upload-other-image-with-whole-face-and-expected-orientation" /> <span id="da7af1d9bezun" /> <span id="400-invalidfile-facepose" /> <span id="invalidfile-facepose" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FacePose</span>
    <span className="error-code-message">The pose of the detected face is invalid, please upload other image with whole face and expected orientation.</span>
  </div>

  <strong>原因：</strong> 上传图片中人物面部姿态不符合要求（要求面部可见，头部朝向无严重偏移）。

  <strong>解决方案：</strong> 请上传符合要求的图片。

  #### 上传图片中的面部朝向不符合要求 <span id="3102c08fc7hva" /> <span id="the-pose-of-the-detected-face-is-invalid-please-upload-other-image-with-the-expected-oriention" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FacePose</span>
    <span className="error-code-message">The pose of the detected face is invalid, please upload other image with the expected oriention.</span>
  </div>

  <strong>原因：</strong> 上传图片中人物面部姿态不符合要求（要求面部朝向无严重偏移）。

  <strong>解决方案：</strong> 请确保图片中人脸朝向无偏斜。

  #### 上传图片中的面部朝向不符合要求 <span id="6fa52f885c6wt" /> <span id="the-pose-of-the-detected-face-is-invalid-please-upload-other-image-with-the-expected-orientation" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FacePose</span>
    <span className="error-code-message">The pose of the detected face is invalid, please upload other image with the expected orientation.</span>
  </div>

  <strong>原因：</strong> 上传图片中人物面部姿态不符合要求（要求面部朝向无严重偏移）。

  <strong>解决方案：</strong> 请确保图片中人脸朝向无偏斜。

  #### 上传图像大小不符合要求 <span id="94964bec92mt0" /> <span id="the-image-resolution-is-invalid-please-make-sure-that-the-largest-length-of-image-is-smaller-than-7000-and-the-smallest-length-of-image-is-larger-than-400" /> <span id="048b4ab769qb4" /> <span id="400-invalidfile-resolution" /> <span id="invalidfile-resolution" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Resolution</span>
    <span className="error-code-message">The image resolution is invalid, please make sure that the largest length of image is smaller than 7000, and the smallest length of image is larger than 400.</span>
  </div>

  <strong>解决方案：</strong> 上传图片的分辨率不得高于7000*7000，且不得低于400*400。

  #### 上传图像大小不符合要求 <span id="636ef70d9f1rm" /> <span id="the-image-resolution-is-invalid-please-make-sure-that-the-largest-length-of-image-is-smaller-than-4096-and-the-smallest-length-of-image-is-larger-than-224" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Resolution</span>
    <span className="error-code-message">The image resolution is invalid, please make sure that the largest length of image is smaller than 4096, and the smallest length of image is larger than 224.</span>
  </div>

  <strong>解决方案：</strong> 上传图片的分辨率最长边小于 4096 像素，且最短边大于 224 像素。

  #### 上传图像大小不符合要求 <span id="adbdd0f2c6812" /> <span id="the-image-resolution-is-invalid-please-make-sure-that-the-largest-length-of-image-is-smaller-than-xxx-and-the-smallest-length-of-image-is-larger-than-yyy" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Resolution</span>
    <span className="error-code-message">The image resolution is invalid, please make sure that the largest length of image is smaller than xxx, and the smallest length of image is larger than yyy.</span>
  </div>

  <strong>解决方案：</strong> 上传图片的分辨率不得高于xxx*xxx，且不得低于yyy*yyy。

  #### 上传图像大小不符合要求 <span id="b256644e8cyfl" /> <span id="the-image-resolution-is-invalid-please-make-sure-that-the-aspect-ratio-is-smaller-than-xxx-and-largest-length-of-image-is-smaller-than-yyy" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Resolution</span>
    <span className="error-code-message">The image resolution is invalid, please make sure that the aspect ratio is smaller than xxx, and largest length of image is smaller than yyy.</span>
  </div>

  <strong>解决方案：</strong> 上传图片的长宽比必须小于xxx，且分辨率不得高于yyy\*yyy。

  #### 视频分辨率不符合要求 <span id="c8f1246b25q5n" /> <span id="invalid-video-resolution-the-height-or-width-of-video-must-be-xxx-yyy" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Resolution</span>
    <span className="error-code-message">Invalid video resolution. The height or width of video must be xxx \~ yyy.</span>
  </div>

  <strong>解决方案：</strong> 视频边长需介于xxx-yyy之间。

  #### 视频帧率不符合要求 <span id="cbbafc57a4001" /> <span id="invalid-video-fps-the-video-fps-must-be-15-60" /> <span id="104e267043a8j" /> <span id="400-invalidfile-fps" /> <span id="invalidfile-fps" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FPS</span>
    <span className="error-code-message">Invalid video FPS. The video FPS must be 15 \~ 60.</span>
  </div>

  <strong>解决方案：</strong> 视频帧率需介于15-60fps之间。

  #### 上传图片过暗不符合要求 <span id="ebdb21093e7al" /> <span id="the-value-of-the-image-is-invalid-please-upload-other-clearer-image" /> <span id="6735522da8j2d" /> <span id="400-invalidfile-value" /> <span id="invalidfile-value" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Value</span>
    <span className="error-code-message">The value of the image is invalid, please upload other clearer image.</span>
  </div>

  <strong>解决方案：</strong> 请确保图片中人脸清晰。

  #### 上传图片中人物背身不符合要求 <span id="2213529c64gtn" /> <span id="the-pose-of-the-detected-person-is-invalid-please-upload-other-image-with-the-front-view" /> <span id="d9dd15789e2l9" /> <span id="400-invalidfile-frontbody" /> <span id="invalidfile-frontbody" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FrontBody</span>
    <span className="error-code-message">The pose of the detected person is invalid, please upload other image with the front view.</span>
  </div>

  <strong>解决方案：</strong> 请确保图片中人物正面朝向镜头。

  #### 上传图片中人物面部姿态不符合要求（要求面部可见） <span id="262d646c5flkd" /> <span id="the-pose-of-the-detected-face-is-invalid-please-upload-other-image-with-whole-face" /> <span id="5c57e01c37qyg" /> <span id="400-invalidfile-fullface" /> <span id="invalidfile-fullface" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FullFace</span>
    <span className="error-code-message">The pose of the detected face is invalid, please upload other image with whole face.</span>
  </div>

  <strong>解决方案：</strong> 请确保图片中人脸完整无遮挡。

  #### 参考图与视频人脸匹配失败 <span id="765d5ba07a38c" /> <span id="there-are-no-matched-face-in-the-video-with-the-provided-reference-image" /> <span id="397748d6e8lfa" /> <span id="400-invalidfile-facenotmatch" /> <span id="invalidfile-facenotmatch" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FaceNotMatch</span>
    <span className="error-code-message">There are no matched face in the video with the provided reference image.</span>
  </div>

  <strong>解决方案：</strong> 详情参见[VideoRetalk视频生成](https://help.aliyun.com/zh/model-studio/videoretalk-api)。

  #### 视频首帧需要有人 <span id="e97b87da99znx" /> <span id="the-first-frame-of-input-video-has-no-human-body-please-choose-another-clip" /> <span id="6f331f83624zg" /> <span id="400-invalidfile-content" /> <span id="invalidfile-content" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Content</span>
    <span className="error-code-message">The first frame of input video has no human body. Please choose another clip.</span>
  </div>

  <strong>解决方案：</strong> 请选择包含人体的视频片段。

  #### 视频首帧人物过小 <span id="37ab82df6b93t" /> <span id="the-human-is-too-small-in-the-first-frame-of-input-video-please-choose-another-clip" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Content</span>
    <span className="error-code-message">The human is too small in the first frame of input video. Please choose another clip.</span>
  </div>

  <strong>解决方案：</strong> 请选择首帧人物占比较大的视频。

  #### 视频首帧人物不清晰 <span id="58d5a3815c80m" /> <span id="the-human-is-not-clear-in-the-first-frame-of-input-video-please-choose-another-clip" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Content</span>
    <span className="error-code-message">The human is not clear in the first frame of input video. Please choose another clip.</span>
  </div>

  <strong>解决方案：</strong> 请选择首帧人物清晰的视频。

  #### 输入图片中没有人或有多人 <span id="a8391a22eeeke" /> <span id="the-input-image-has-no-human-body-or-multi-human-bodies-please-upload-other-image-with-single-person" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Content</span>
    <span className="error-code-message">The input image has no human body or multi human bodies. Please upload other image with single person.</span>
  </div>

  <strong>解决方案：</strong> 请上传单人照。

  #### 输入图片中人体不完整或者没有人体 <span id="fdb1b081b9f1o" /> <span id="the-input-image-has-no-human-body-or-has-unclear-human-body-please-upload-other-image" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Content</span>
    <span className="error-code-message">The input image has no human body or has unclear human body. Please upload other image.</span>
  </div>

  <strong>解决方案：</strong> 请上传包含完整清晰人体的图片。

  #### 输入图片中有多人 <span id="da5ece1a709al" /> <span id="the-input-image-has-multi-human-bodies-please-upload-other-image-with-single-person" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Content</span>
    <span className="error-code-message">The input image has multi human bodies. Please upload other image with single person.</span>
  </div>

  <strong>解决方案：</strong> 请上传单人照。

  #### 视频首帧人物不完整 <span id="62189d4fb6k0l" /> <span id="the-human-is-not-fullbody-in-the-first-frame-of-input-video-please-choose-another-clip" /> <span id="bbfbd885d0p6c" /> <span id="400-invalidfile-fullbody" /> <span id="invalidfile-fullbody" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FullBody</span>
    <span className="error-code-message">The human is not fullbody in the first frame of input video. Please choose another clip.</span>
  </div>

  <strong>解决方案：</strong> 需露出人物全身。

  #### 上传图片中人物姿态不符合要求 <span id="7503c2a8c0z1t" /> <span id="the-pose-of-the-detected-person-is-invalid-please-upload-other-image-with-whole-body-or-change-the-ratio-parameter-to-1-1" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.FullBody</span>
    <span className="error-code-message">The pose of the detected person is invalid, please upload other image with whole body, or change the ratio parameter to 1:1。</span>
  </div>

  <strong>解决方案：</strong> 请上传符合要求的图片，头像照要求头部完整可见，半身照要求髋部以上完整可见，或者调整图像宽高比为1:1。

  #### 单人的动作不符合要求 <span id="3f30131d38q7f" /> <span id="the-pose-of-the-detected-person-is-invalid-please-upload-other-image-with-whole-body-and-expected-orientation" /> <span id="2ce6e57817o4k" /> <span id="400-invalidfile-bodypose" /> <span id="invalidfile-bodypose" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.BodyPose</span>
    <span className="error-code-message">The pose of the detected person is invalid, please upload other image with whole body and expected orientation.</span>
  </div>

  <strong>解决方案：</strong> 请上传符合要求的图片，要求肩膀及踝部可见，非背身，非坐姿，人物朝向无严重偏移。

  #### 文件大小不符合要求 <span id="4b7c2916d83vc" /> <span id="invalid-file-size-the-video-file-size-must-be-less-than-200mb-and-the-audio-file-size-must-be-less-than-15mb" /> <span id="e53052d41anfw" /> <span id="400-invalidfile-size" /> <span id="invalidfile-size" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Size</span>
    <span className="error-code-message">Invalid file size. The video file size must be less than 200MB, and the audio file size must be less than 15MB.</span>
  </div>

  <strong>解决方案：</strong> 视频文件必须小于200MB，音频文件必须小于15MB。

  #### 文件大小不符合要求 <span id="5b8149a42b93h" /> <span id="invalid-file-size-the-image-file-size-must-be-smaller-than-5mb" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Size</span>
    <span className="error-code-message">Invalid file size, The image file size must be smaller than 5MB.</span>
  </div>

  <strong>解决方案：</strong> 图片文件必须小于5MB。

  #### 文件大小不符合要求 <span id="a2b831c2b8o2v" /> <span id="invalid-file-size-the-video-audio-image-file-size-must-be-less-than-xxxmb" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Size</span>
    <span className="error-code-message">Invalid file size. The video/audio/image file size must be less than xxxMB.</span>
  </div>

  <strong>解决方案：</strong> 视频/音频/图像文件必须小于指定的MB数。

  #### 文件时长不符合要求 <span id="ebc928f216l5i" /> <span id="invalid-file-duration-the-file-duration-must-be-xxx-s-yyy-s" /> <span id="df386c98dciny" /> <span id="400-invalidfile-duration" /> <span id="invalidfile-duration" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Duration</span>
    <span className="error-code-message">Invalid file duration. The file duration must be xxx s \~ yyy s.</span>
  </div>

  <strong>解决方案：</strong> 视频/音频文件时长需要介于xxx-yyy s之间。

  #### 图片大小超出限制 <span id="98ea2009d8sdg" /> <span id="the-size-of-image-is-beyond-limit" /> <span id="3ab6be1e3adqm" /> <span id="400-invalidfile-imagesize" /> <span id="invalidfile-imagesize" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.ImageSize</span>
    <span className="error-code-message">The size of image is beyond limit.</span>
  </div>

  <strong>解决方案：</strong> 要求图片长宽比例不大于2，且最长边不大于4096。

  #### 文件长宽比不符合要求 <span id="4d0d0408e845g" /> <span id="invalid-file-ratio-the-file-aspect-ratio-height-width-must-be-between-3-1-and-1-3" /> <span id="181c889a02m9p" /> <span id="400-invalidfile-aspectratio" /> <span id="invalidfile-aspectratio" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.AspectRatio</span>
    <span className="error-code-message">Invalid file ratio. The file aspect ratio (height/width) must be between 3:1 and 1:3.</span>
  </div>

  <strong>解决方案：</strong> 视频文件长宽比需要介于3:1到1:3之间。

  #### 文件长宽比不符合要求 <span id="b4a6a8102a6wn" /> <span id="invalid-file-ratio-the-file-aspect-ratio-height-width-must-be-between-2-0-and-0-5" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.AspectRatio</span>
    <span className="error-code-message">Invalid file ratio. The file aspect ratio (height/width) must be between 2.0 and 0.5.</span>
  </div>

  <strong>解决方案：</strong> 图片文件宽高比必须在2.0到0.5之间。

  #### 文件无法打开 <span id="c0d6116868i8o" /> <span id="invalid-file-cannot-open-file-as-video-audio-image" /> <span id="d6971254e81pc" /> <span id="400-invalidfile-openerror" /> <span id="invalidfile-openerror" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Openerror</span>
    <span className="error-code-message">Invalid file, cannot open file as video/audio/image.</span>
  </div>

  <strong>解决方案：</strong> 请检查文件是否损坏或格式是否正确。

  #### 动作模板无权限，或模板内容不符合要求 <span id="65f25520806kx" /> <span id="invalid-template-content" /> <span id="62a45cdad8i6s" /> <span id="400-invalidfile-template-content" /> <span id="invalidfile-template-content" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Template.Content</span>
    <span className="error-code-message">Invalid template content.</span>
  </div>

  <strong>解决方案：</strong> 请检查模板权限和内容。

  #### 文件格式不符合要求 <span id="fd5eef38d117o" /> <span id="invalid-file-format-the-request-file-format-is-one-of-the-following-types-mp4-avi-mov-mp3-wav-aac-jpeg-jpg-png-bmp-and-webp" /> <span id="372f5717b4znd" /> <span id="400-invalidfile-format" /> <span id="invalidfile-format" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.Format</span>
    <span className="error-code-message">Invalid file format，the request file format is one of the following types: MP4, AVI, MOV, MP3, WAV, AAC, JPEG, JPG, PNG, BMP, and WEBP.</span>
  </div>

  <strong>解决方案：</strong> 使用符合要求的文件：视频支持mp4、avi、mov；音频支持mp3, wav, aac；图片支持jpg, jpeg, png, bmp, webp。

  #### 输入图片中有多人 <span id="9a8a70f4bcbps" /> <span id="the-input-image-has-multi-human-bodies-please-upload-other-image-with-single-person-2" /> <span id="a27060735151p" /> <span id="400-invalidfile-multihuman" /> <span id="invalidfile-multihuman" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFile.MultiHuman</span>
    <span className="error-code-message">The input image has multi human bodies. Please upload other image with single person.</span>
  </div>

  <strong>解决方案：</strong> 请上传单人照。

  #### 输入图片中没有人或有多人 <span id="d33020a7ddrt7" /> <span id="the-input-image-has-no-human-body-or-multi-human-bodies-please-upload-other-image-with-single-person-2" /> <span id="b1ad131e29lnf" /> <span id="400-invalidperson" /> <span id="invalidperson" />

  <div className="error-signature">
    <span className="error-code-name">InvalidPerson</span>
    <span className="error-code-message">The input image has no human body or multi human bodies. Please upload other image with single person.</span>
  </div>

  <strong>解决方案：</strong> 请上传单人照。

  #### 下载图片或音频文件超时 <span id="84c05e90a3oca" /> <span id="unable-to-download-the-media-resource-during-the-data-inspection-process" /> <span id="d4def69268vky" /> <span id="400-invalidparameter-datainspection" /> <span id="invalidparameter-datainspection" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter.DataInspection</span>
    <span className="error-code-message">Unable to download the media resource during the data inspection process.</span>
  </div>

  <strong>解决方案：</strong> 如果从海外发起调用，由于跨境网络不稳定，可能会导致下载资源超时。请将文件存储到国内的 [OSS](https://help.aliyun.com/zh/oss/user-guide/what-is-oss) 中，再发起模型调用。也可以使用[临时存储空间](https://help.aliyun.com/zh/model-studio/get-temporary-file-url)上传文件。

  #### 流程未发布 <span id="fa397bf3bew1f" /> <span id="flow-has-not-published-yet-please-publish-flow-and-try-again" /> <span id="b4a60a2ce4ijj" /> <span id="400-flownotpublished" /> <span id="flownotpublished" />

  <div className="error-signature">
    <span className="error-code-name">FlowNotPublished</span>
    <span className="error-code-message">Flow has not published yet, please publish flow and try again.</span>
  </div>

  <strong>解决方案：</strong> 请发布流程后再重试。

  #### 图片大小超出限制 <span id="0ffbb8b288vfv" /> <span id="the-size-of-image-is-beyond-limit-2" /> <span id="75fa690829fh5" /> <span id="400-invalidimage-imagesize" /> <span id="invalidimage-imagesize" />

  <div className="error-signature">
    <span className="error-code-name">InvalidImage.ImageSize</span>
    <span className="error-code-message">The size of image is beyond limit.</span>
  </div>

  <strong>解决方案：</strong> 要求图片长宽比例不大于2，且最长边不大于4096。

  #### 未检测到人脸（仅生成任务异步查询接口） <span id="d63b398504doi" /> <span id="no-human-face-detected" /> <span id="007e368c9dy6c" /> <span id="400-invalidimage-nohumanface" /> <span id="invalidimage-nohumanface" />

  <div className="error-signature">
    <span className="error-code-name">InvalidImage.NoHumanFace</span>
    <span className="error-code-message">No human face detected.</span>
  </div>

  <strong>解决方案：</strong> 请上传包含清晰人脸的图片。

  #### 输入图像分辨率过大或过小 <span id="f4214add372tj" /> <span id="the-input-image-resolution-is-too-large-or-small" /> <span id="da01c607ada0h" /> <span id="400-invalidimageresolution" /> <span id="invalidimageresolution" />

  <div className="error-signature">
    <span className="error-code-name">InvalidImageResolution</span>
    <span className="error-code-message">The input image resolution is too large or small.</span>
  </div>

  <strong>解决方案：</strong> 图像分辨率不低于256×256像素，不超过5760×3240像素。

  #### 图片格式不符合要求 <span id="388af0747dzhh" /> <span id="the-input-image-is-in-invalid-format" /> <span id="a0b7a16bd8exe" /> <span id="400-invalidimageformat" /> <span id="invalidimageformat" />

  <div className="error-signature">
    <span className="error-code-name">InvalidImageFormat</span>
    <span className="error-code-message">The input image is in invalid format.</span>
  </div>

  <strong>解决方案：</strong> 使用JPEG、PNG、JPG、BMP、WEBP格式的图片。

  #### URL 无效 <span id="8ea4253ce5572" /> <span id="invalid-url-provided-in-your-request" /> <span id="64d6eb0868hn9" /> <span id="400-invalidurl" /> <span id="invalidurl" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">Invalid URL provided in your request.</span>
  </div>

  <strong>解决方案：</strong> 使用有效的 URL。

  #### 输入的URL无效或缺失 <span id="59f5db978fluc" /> <span id="required-url-is-missing-or-invalid-please-check-the-request-url" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">Required URL is missing or invalid, please check the request URL.</span>
  </div>

  <strong>解决方案：</strong> 请提供正确的URL。

  #### 输入的URL无效 <span id="3035971634vfv" /> <span id="the-request-url-is-invalid-make-sure-the-url-is-correct-and-is-an-image" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">The request URL is invalid, make sure the url is correct and is an image.</span>
  </div>

  <strong>解决方案：</strong> 请确保URL正确且指向一个图像文件。

  #### 输入的音频文件超过最大时长xx秒 <span id="c8689491ecuie" /> <span id="the-input-audio-is-longer-than-xxs" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">The input audio is longer than xxs.</span>
  </div>

  <strong>解决方案：</strong> 请将音频文件裁剪至xx秒以内。

  #### 输入的音频文件超过最大限制15MB <span id="1a22d3f4d29ur" /> <span id="file-size-is-larger-than-15mb" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">File size is larger than 15MB.</span>
  </div>

  <strong>解决方案：</strong> 请将音频文件压缩至15MB以内。

  #### 输入的音频格式不合规 <span id="c86c120a0frab" /> <span id="file-type-is-not-supported-allowed-types-are-wav-mp3" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">File type is not supported. Allowed types are: .wav, .mp3.</span>
  </div>

  <strong>解决方案：</strong> 当前仅支持wav、mp3格式。

  #### 图片不可访问或下载的文件格式不支持 <span id="734be871d520e" /> <span id="the-request-url-is-invalid-please-check-the-request-url-is-available-and-the-request-image-format-is-one-of-the-following-types-jpeg-jpg-png-bmp-and-webp" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL</span>
    <span className="error-code-message">The request URL is invalid, please check the request URL is available and the request image format is one of the following types: JPEG, JPG, PNG, BMP, and WEBP.</span>
  </div>

  <strong>解决方案：</strong> 请确保URL可访问，且图片格式为JPEG, JPG, PNG, BMP或WEBP。

  #### 图片文件格式不支持 <span id="f3dc8c3193wbb" /> <span id="invalid-image-type-please-ensure-the-uploaded-file-is-a-valid-image" /> <span id="acc5e024f7a00" /> <span id="400-invalidimage-fileformat" /> <span id="invalidimage-fileformat" />

  <div className="error-signature">
    <span className="error-code-name">InvalidImage.FileFormat</span>
    <span className="error-code-message">Invalid image type. Please ensure the uploaded file is a valid image.</span>
  </div>

  <strong>解决方案：</strong>使用JPG、JPEG、PNG、BMP、WEBP格式的图片。

  #### 下载被拒绝 <span id="fd88361112wqo" /> <span id="connection-to-xxx-refused-please-provide-available-url" /> <span id="c40e7ac503gmh" /> <span id="400-invalidurl-connectionrefused" /> <span id="invalidurl-connectionrefused" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL.ConnectionRefused</span>
    <span className="error-code-message">Connection to xxx refused, please provide available URL.</span>
  </div>

  <strong>解决方案：</strong> 请提供可用的URL。

  #### 下载超时 <span id="75bc34df2dszq" /> <span id="download-xxx-timeout-please-check-network-connection" /> <span id="8f0e4cd147p0r" /> <span id="400-invalidurl-timeout" /> <span id="invalidurl-timeout" />

  <div className="error-signature">
    <span className="error-code-name">InvalidURL.Timeout</span>
    <span className="error-code-message">Download xxx timeout, please check network connection.</span>
  </div>

  <strong>解决方案：</strong> 请检查网络连接。

  #### Qwen-Long 不支持上传的文件类型 <span id="7b97d99dbeuxq" /> <span id="invalid-part-type" /> <span id="81d08f6decqm0" /> <span id="400-badrequestexception" /> <span id="badrequestexception" />

  <div className="error-signature">
    <span className="error-code-name">BadRequestException</span>
    <span className="error-code-message">Invalid part type.</span>
  </div>

  <strong>原因：</strong> 仅在Qwen-Long模型的对话场景中，用户上传了Qwen-Long模型暂不支持的文件类型。

  <strong>解决方案：</strong> 按 [Qwen-Long 支持的文件类型](https://help.aliyun.com/zh/model-studio/long-context-qwen-long)重新导出文件，上传后使用新的文件 ID。如果需要处理扫描图片，可使用[视觉理解](https://help.aliyun.com/zh/model-studio/vision)。

  #### 请求时未添加`input`参数 <span id="8d5e1083c4nze" /> <span id="required-input-parameter-missing-from-request" /> <span id="14f7cc8b18l2j" /> <span id="400-badrequest-emptyinput" /> <span id="badrequest-emptyinput" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.EmptyInput</span>
    <span className="error-code-message">Required input parameter missing from request.</span>
  </div>

  <strong>解决方案：</strong> 请在请求中添加`input`参数。

  #### 请求时未添加 `parameters`参数 <span id="7a2724f009rnk" /> <span id="required-parameter-parameters-missing-from-request" /> <span id="0472622e59c9i" /> <span id="400-badrequest-emptyparameters" /> <span id="badrequest-emptyparameters" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.EmptyParameters</span>
    <span className="error-code-message">Required parameter "parameters" missing from request.</span>
  </div>

  <strong>解决方案：</strong> 请在请求中添加`parameters`参数。

  #### 请求时未提供 `model`参数 <span id="3ec94aebe8a2e" /> <span id="required-parameter-model-missing-from-request" /> <span id="ab1cc34f69650" /> <span id="400-badrequest-emptymodel" /> <span id="badrequest-emptymodel" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.EmptyModel</span>
    <span className="error-code-message">Required parameter "model" missing from request.</span>
  </div>

  <strong>解决方案：</strong> 请在请求中添加`model`参数。

  #### 入参格式不符合API要求的JSON格式 <span id="e201b8e74dvxo" /> <span id="the-input-parameter-requires-json-format" /> <span id="9f736f4a4bkoq" /> <span id="400-badrequest-illegalinput" /> <span id="badrequest-illegalinput" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.IllegalInput</span>
    <span className="error-code-message">The input parameter requires json format.</span>
  </div>

  <strong>解决方案：</strong> 请检查入参数格式，确保为标准的JSON。

  #### 输入文件下载失败，可能超时或文件过大 <span id="4748fd9658fsz" /> <span id="failed-to-download-the-input-file-xxx" /> <span id="28733eb69earp" /> <span id="400-badrequest-inputdownloadfailed" /> <span id="badrequest-inputdownloadfailed" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.InputDownloadFailed</span>
    <span className="error-code-message">Failed to download the input file: xxx.</span>
  </div>

  <strong>原因：</strong> 下载输入文件失败，可能是由于下载超时、下载失败或者文件超过限额大小。

  <strong>解决方案：</strong> 请根据详细错误信息`xxx`排查。

  #### 使用Qwen-TTS声音复刻时，服务器下载待复刻音频失败 <span id="4c3178c4d5v4c" /> <span id="failed-to-download-the-input-file" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.InputDownloadFailed</span>
    <span className="error-code-message">Failed to download the input file.</span>
  </div>

  <strong>解决方案：</strong> 请检查音频文件是否可以正常下载，若能下载，请检查音频文件大小是否超出限制（超过10MB）。

  #### CosyVoice声音复刻时，上传的音频格式不符合模型要求 <span id="db79516063t8d" /> <span id="file-format-unsupported" /> <span id="4f0a6b6d0670t" /> <span id="400-badrequest-unsupportedfileformat" /> <span id="badrequest-unsupportedfileformat" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.UnsupportedFileFormat</span>
    <span className="error-code-message">File format unsupported.</span>
  </div>

  <strong>解决方案：</strong> 音频格式需为 WAV（16bit）、MP3 或 M4A。需要注意的是，不能仅凭文件后缀名判断格式，例如，后缀名为 `.mp3` 的文件可能是其他格式（如 Opus）。建议通过工具（如ffprobe、mediainfo）或命令（如Linux/macOS的file命令）确认音频文件的实际编码格式，以确保符合要求。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### 输入文件的格式不受支持 <span id="1f26623bb0inl" /> <span id="input-file-format-is-not-supported" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.UnsupportedFileFormat</span>
    <span className="error-code-message">Input file format is not supported.</span>
  </div>

  <strong>解决方案：</strong> 请使用支持的文件格式。

  #### 文件大小超出限制 <span id="e12d1bf5aew1s" /> <span id="payload-too-large" /> <span id="f0a69d648ddl2" /> <span id="400-badrequest-toolarge" /> <span id="badrequest-toolarge" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.TooLarge</span>
    <span className="error-code-message">Payload Too Large.</span>
  </div>

  <strong>解决方案：</strong>

  - “purpose”参数为“file-extract”时文档不能超150MB、图片不能超20MB。
  - “purpose”参数为“batch”时，文件不能超500MB。 请拆分并分批[上传文件](https://help.aliyun.com/zh/model-studio/openai-file-interface)。

  #### 指定的复刻音色或定制热词资源不存在 <span id="03edbbe6e2hwp" /> <span id="the-required-resource-not-exist" /> <span id="224fcd129860o" /> <span id="400-badrequest-resourcenotexist" /> <span id="badrequest-resourcenotexist" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.ResourceNotExist</span>
    <span className="error-code-message">The Required resource not exist.</span>
  </div>

  <strong>原因：</strong>

  - [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)更新、查询或删除接口调用时，对应音色不存在。
  - 使用[定制热词（Paraformer）](https://help.aliyun.com/zh/model-studio/custom-hot-words)时，更新、查询或删除接口调用的热词资源不存在。

  #### CosyVoice声音复刻音色数量已达限额 <span id="48615f838ets9" /> <span id="您当前的配额为xxx" /> <span id="8d3476833aqht" /> <span id="400-throttling-allocationquota" /> <span id="throttling-allocationquota" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota</span>
    <span className="error-code-message">您当前的配额为xxx</span>
  </div>

  <strong>解决方案：</strong> [删除](https://help.aliyun.com/zh/model-studio/cosyvoice-clone-design-api)部分音色。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### 使用定制热词（Paraformer）时，账号下的热词列表数量已达到上限 <span id="e1ff62776chpa" /> <span id="free-allocated-quota-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota</span>
    <span className="error-code-message">Free allocated quota exceeded.</span>
  </div>

  <strong>解决方案：</strong> 删除不再使用的热词列表。

  #### 使用Qwen-TTS声音复刻时，超过主账号可用的音色数目上限 <span id="69b7568d28b1h" /> <span id="maximum-voice-storage-limit-exceeded-please-delete-existing-voices" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota</span>
    <span className="error-code-message">Maximum voice storage limit exceeded, please delete existing voices.</span>
  </div>

  <strong>解决方案：</strong> 请[删除](https://help.aliyun.com/zh/model-studio/qwen-tts-voice-cloning)一部分音色。

  #### 缺少服饰图片 <span id="94b477f7a5l08" /> <span id="missing-clothing-image-please-input-at-least-one-top-garment-or-bottom-garment-image" /> <span id="27a38648fcg0s" /> <span id="400-invalidgarment" /> <span id="invalidgarment" />

  <div className="error-signature">
    <span className="error-code-name">InvalidGarment</span>
    <span className="error-code-message">Missing clothing image.Please input at least one top garment or bottom garment image.</span>
  </div>

  <strong>解决方案：</strong> 请至少提供一张上装 (top\_garment\_url) 或下装 (bottom\_garment\_url) 的图片。

  #### 未输入数据库Schema信息 <span id="a5cbdd7535fgy" /> <span id="database-schema-is-invalid-for-text2sql" /> <span id="811b3cc8ccmjl" /> <span id="400-invalidschema" /> <span id="invalidschema" />

  <div className="error-signature">
    <span className="error-code-name">InvalidSchema</span>
    <span className="error-code-message">Database schema is invalid for text2sql.</span>
  </div>

  <strong>解决方案：</strong> 请输入数据库Schema信息。

  #### Schema 格式无效 <span id="agent-message-400-invalidschema-parsex" /> <span id="the-schema-format-is-invalid" />

  <div className="error-signature">
    <span className="error-code-name">InvalidSchema</span>
    <span className="error-code-message">The schema format is invalid.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 对照[抽取 Schema 示例](https://help.aliyun.com/zh/model-studio/parse/extract-schema)核对字段名、类型和嵌套结构。可先保留一个要抽取的字段，验证成功后再逐项添加。

  #### 输入数据表信息格式异常 <span id="5c1fb3a453w3m" /> <span id="database-schema-format-is-invalid-for-text2sql" /> <span id="976b4820377b0" /> <span id="400-invalidschemaformat" /> <span id="invalidschemaformat" />

  <div className="error-signature">
    <span className="error-code-name">InvalidSchemaFormat</span>
    <span className="error-code-message">Database schema format is invalid for text2sql.</span>
  </div>

  <strong>解决方案：</strong> 请检查并修正数据表信息的格式。

  #### 用于CosyVoice声音复刻的音频有效时长过短 <span id="3b50830f4bwj4" /> <span id="valid-audio-too-short" /> <span id="ebfd0b9f8aa9v" /> <span id="400-audio-audioshorterror" /> <span id="audio-audioshorterror" />

  <div className="error-signature">
    <span className="error-code-name">Audio. AudioShortError</span>
    <span className="error-code-message">valid audio too short!</span>
  </div>

  <strong>解决方案：</strong>音频时长应尽量控制在 10\~15 秒之间。录音时请确保朗读连贯，并包含至少一段超过 5 秒的连续语音。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### CosyVoice声音复刻音频文件为静音或非静音长度过短 <span id="c3a2b1a77cg2c" /> <span id="silent-audio-error" /> <span id="d1d58f394fe4f" /> <span id="400-audio-audiosilenterror" /> <span id="audio-audiosilenterror" />

  <div className="error-signature">
    <span className="error-code-name">Audio. AudioSilentError</span>
    <span className="error-code-message">silent audio error.</span>
  </div>

  <strong>解决方案：</strong> 用于声音复刻的音频时长应尽量控制在 10\~15 秒之间，并包含至少一段超过 5 秒的连续语音。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### 图片尺寸或文件大小不符合要求 <span id="07b6d245976bc" /> <span id="the-image-resolution-is-invalid-please-make-sure-that-the-largest-length-of-image-is-smaller-than-4096-and-the-smallest-length-of-image-is-larger-than-150-and-the-size-of-image-ranges-from-5kb-to-5mb" /> <span id="68d090b4b0m6x" /> <span id="400-invalidinputlength" /> <span id="invalidinputlength" />

  <div className="error-signature">
    <span className="error-code-name">InvalidInputLength</span>
    <span className="error-code-message">The image resolution is invalid, please make sure that the largest length of image is smaller than 4096, and the smallest length of image is larger than 150. and the size of image ranges from 5KB to 5MB.</span>
  </div>

  <strong>解决方案：</strong> 将图片最长边调整为小于 4096 像素、最短边调整为大于 150 像素，文件大小控制在 5 KB 至 5 MB，再重试。

  #### 命中FAQ规则干预模块 <span id="1874e51c40d5d" /> <span id="input-or-output-data-is-blocked-by-faq-rule" /> <span id="9075c1fa28p7h" /> <span id="400-faqruleblocked" /> <span id="faqruleblocked" />

  <div className="error-signature">
    <span className="error-code-name">FaqRuleBlocked</span>
    <span className="error-code-message">Input or output data is blocked by faq rule.</span>
  </div>

  #### 任务完成前客户端已断开连接 <span id="client-disconnected" /> <span id="client-disconnected-before-task-finished" /> <span id="a8f7c2a7a4zi6" /> <span id="400-clientdisconnect" /> <span id="clientdisconnect" />

  <div className="error-signature">
    <span className="error-code-name">ClientDisconnect</span>
    <span className="error-code-message">Client disconnected before task finished!</span>
  </div>

  <strong>原因：</strong> 任务结束前，客户端主动断开了连接。该报错信息在使用语音合成或识别相关服务时产生。

  <strong>解决方案：</strong> 请检查代码，不要在任务结束前断开和服务端的连接。

  #### 输入内容长度为0或`role`不正确 <span id="35c9c8e907hba" /> <span id="role-must-be-user-or-assistant-and-content-length-must-be-greater-than-0" /> <span id="8ce8a1037fy7j" /> <span id="400-serviceunavailableerror" /> <span id="serviceunavailableerror" />

  <div className="error-signature">
    <span className="error-code-name">ServiceUnavailableError</span>
    <span className="error-code-message">Role must be user or assistant and Content length must be greater than 0.</span>
  </div>

  <strong>解决方案：</strong> 请检查输入内容长度大于0，并确保参数格式（如`role`）符合API文档的要求。

  #### 输入数据（如提示词或图像）涉嫌知识产权侵权 <span id="b130546d6alnn" /> <span id="input-data-is-suspected-of-being-involved-in-ip-infringement" /> <span id="b0108ae3a2juf" /> <span id="400-ipinfringementsuspect" /> <span id="ipinfringementsuspect" />

  <div className="error-signature">
    <span className="error-code-name">IPInfringementSuspect</span>
    <span className="error-code-message">Input data is suspected of being involved in IP infringement.</span>
  </div>

  <strong>解决方案：</strong> 内容合规检查，请检查输入，确保不包含引发侵权风险的内容。

  #### 关联的对象不支持该操作 <span id="2761c10d0aond" /> <span id="the-operation-is-unsupported-on-the-referee-object" /> <span id="d91dc0bf42k4t" /> <span id="400-unsupportedoperation" /> <span id="unsupportedoperation" />

  <div className="error-signature">
    <span className="error-code-name">UnsupportedOperation</span>
    <span className="error-code-message">The operation is unsupported on the referee object.</span>
  </div>

  <strong>解决方案：</strong> 请检查操作对象和操作类型是否匹配。

  #### 无法删除该微调任务，因为其状态已是“成功”、“失败”或“已取消” <span id="55b762964bdft" /> <span id="the-fine-tune-job-can-not-be-deleted-because-it-is-succeeded-failed-or-canceled" />

  <div className="error-signature">
    <span className="error-code-name">UnsupportedOperation</span>
    <span className="error-code-message">The fine-tune job can not be deleted because it is succeeded,failed or canceled.</span>
  </div>

  <strong>解决方案：</strong> 只有处于特定状态的任务才能被删除，请勿删除已终结状态的任务。

  #### 请求或响应内容没有通过自定义策略 <span id="1f1f7f148cjvl" /> <span id="input-or-output-data-may-contain-inappropriate-content-with-custom-rule" /> <span id="46a93eb6dfugb" /> <span id="400-customroleblocked" /> <span id="customroleblocked" />

  <div className="error-signature">
    <span className="error-code-name">CustomRoleBlocked</span>
    <span className="error-code-message">Input or output data may contain inappropriate content with custom rule.</span>
  </div>

  <strong>解决方案：</strong> 请检查内容或调整自定义策略。

  #### Qwen-TTS 声音复刻的音频预处理失败 <span id="7b6494d724paq" /> <span id="audio-preprocess-error" /> <span id="4d74bd62ffoo8" /> <span id="400-audio-preprocesserror" /> <span id="audio-preprocesserror" />

  <div className="error-signature">
    <span className="error-code-name">Audio.PreprocessError</span>
    <span className="error-code-message">Audio preprocess error.</span>
  </div>

  <strong>原因：</strong> 使用Qwen-TTS声音复刻时，待复刻音频预处理异常，可能的原因为：`text`参数内容与音频文本差别过大、有效人声过短、无声音等。

  <strong>解决方案：</strong> 请调整`text`参数的内容，若调整后无效，请参照录音操作指南重新录制音频。

  #### 使用Qwen-TTS声音复刻时，待复刻音频有效人声过短 <span id="7f01f842c1dh3" /> <span id="no-segments-meet-minimum-duration-requirement" />

  <div className="error-signature">
    <span className="error-code-name">Audio.PreprocessError</span>
    <span className="error-code-message">No segments meet minimum duration requirement</span>
  </div>

  <strong>解决方案：</strong> 请参照录音操作指南重新录制音频。

  #### 使用Qwen-TTS声音复刻时，调用删除音色接口时，音色已删除或音色不存在 <span id="989e84042cby0" /> <span id="voice-s-not-found" /> <span id="aceb2ac118nqs" /> <span id="400-badrequest-voicenotfound" /> <span id="badrequest-voicenotfound" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.VoiceNotFound</span>
    <span className="error-code-message">Voice '%s' not found.</span>
  </div>

  <strong>解决方案：</strong> 请检查传入的`voice`参数是否正确。

  #### Qwen-TTS 或 CosyVoice 声音复刻的音频解码失败 <span id="b4e9f6a4a4ndh" /> <span id="decoder-audio-file-failed" /> <span id="ae4ceecf7fbuw" /> <span id="400-audio-decodererror" /> <span id="audio-decodererror" />

  <div className="error-signature">
    <span className="error-code-name">Audio.DecoderError</span>
    <span className="error-code-message">Decoder audio file failed.</span>
  </div>

  <strong>原因：</strong> 使用Qwen-TTS声音复刻时，待复刻音频解码失败。/ CosyVoice声音复刻音频文件解码失败。

  <strong>解决方案：</strong> 请检查音频文件是否损坏，并确保音频满足音频文件格式要求（如Qwen-TTS）或为 WAV（16bit）、MP3 或 M4A（如CosyVoice）。

  #### Qwen-TTS 或 CosyVoice 复刻音频的采样率不符合要求 <span id="925daf562ffvt" /> <span id="file-sample-rate-unsupported" /> <span id="aea44d3ed5rzi" /> <span id="400-audio-audiorateerror" /> <span id="audio-audiorateerror" />

  <div className="error-signature">
    <span className="error-code-name">Audio.AudioRateError</span>
    <span className="error-code-message">File sample rate unsupported.</span>
  </div>

  <strong>原因：</strong> 使用Qwen-TTS声音复刻或CosyVoice声音复刻时，待复刻音频采样率不符合要求。

  <strong>解决方案：</strong> 采样率需大于等于24000 Hz。

  #### 使用Qwen-TTS声音复刻时，待复刻音频过长 <span id="118cb1977au4e" /> <span id="audio-duration-exceeds-maximum-allowed-limit" /> <span id="6b20b432bb15i" /> <span id="400-audio-durationlimiterror" /> <span id="audio-durationlimiterror" />

  <div className="error-signature">
    <span className="error-code-name">Audio.DurationLimitError</span>
    <span className="error-code-message">Audio duration exceeds maximum allowed limit.</span>
  </div>

  <strong>解决方案：</strong> 音频不得超过60秒。

  #### 参数校验失败，`message` 给出具体原因 <span id="agent-error-400-400" /> <span id="error-modules-400-400" /> <span id="error-400-400-managed-agents" /> <span id="agent-message-400-400-managed-agents" /> <span id="error-400-400-security" /> <span id="agent-message-400-400-security" /> <span id="400-2" />

  <div className="error-signature">
    <span className="error-code-name">400</span>
  </div>

  **适用范围：** Managed Agents API、Security API

  #### 工作空间路由无效（网关层） <span id="agent-error-400-badrequest-illegalendpoint" /> <span id="error-modules-400-badrequest-illegalendpoint" /> <span id="error-400-badrequest-illegalendpoint-managed-agents" /> <span id="error-400-badrequest-illegalendpoint-security" /> <span id="badrequest-illegalendpoint" />

  <div className="error-signature">
    <span className="error-code-name">BadRequest.IllegalEndpoint</span>
  </div>

  **适用范围：** Managed Agents API、Security API

  #### `source` 只支持 `sandbox_template` <span id="agent-error-400-100005" /> <span id="100005" />

  <div className="error-signature">
    <span className="error-code-name">100005</span>
  </div>

  **适用范围：** Sandbox API

  #### 文件不是沙箱模版来源 <span id="agent-error-400-11900024" /> <span id="11900024" />

  <div className="error-signature">
    <span className="error-code-name">11900024</span>
  </div>

  **适用范围：** Sandbox API

  #### 参数缺失或格式错误 <span id="agent-error-400-invalid-parameter" /> <span id="agent-message-400-invalid-parameter-rag" /> <span id="invalid-parameter" />

  <div className="error-signature">
    <span className="error-code-name">INVALID\_PARAMETER</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 查看 `message` 中的校验要求。如果响应包含 `error` 对象，请查看 `error.message`。若还返回了 `error.param`，请检查它指出的字段是否缺失、类型是否正确。参见 [RAG API 错误响应](https://help.aliyun.com/zh/model-studio/rag-api-errors#parse-error)。

  #### biz ID 不存在 <span id="agent-message-400-notexistbizid-parsex" /> <span id="the-bizid-not-exist" /> <span id="agent-error-400-notexistbizid" /> <span id="notexistbizid" />

  <div className="error-signature">
    <span className="error-code-name">NotExistBizId</span>
    <span className="error-code-message">The bizId not exist.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 从提交任务的响应中复制 `biz_id`。在线任务使用 `data.biz_id`。离线批量解析时，使用 `data.biz_id_list` 中对应子任务的 `biz_id`，不要填入自定义的 `file_id`。参见[提交解析任务](https://help.aliyun.com/zh/model-studio/parse/parse-submit)。

  #### 文件下载失败，不可重试 <span id="agent-message-400-filedownloadfailed-parsex" /> <span id="file-download-failed" /> <span id="agent-error-400-filedownloadfailed" /> <span id="filedownloadfailed" />

  <div className="error-signature">
    <span className="error-code-name">FileDownloadFailed</span>
    <span className="error-code-message">File download failed.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** `FileDownloadFailed` 标记为不可重试；请先修复文件 URL 或访问条件。`FileDownloadTimeout` 标记为可重试。

  #### 文件下载超时，可重试 <span id="agent-message-400-filedownloadtimeout-parsex" /> <span id="file-download-timed-out" /> <span id="agent-error-400-filedownloadtimeout" /> <span id="filedownloadtimeout" />

  <div className="error-signature">
    <span className="error-code-name">FileDownloadTimeout</span>
    <span className="error-code-message">File download timed out.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 确认可以从公网下载源文件后，重新提交任务。如果反复超时，请检查下载速度，或改用与服务同地域的文件地址。参见[文件下载处理建议](https://help.aliyun.com/zh/model-studio/parse/errors)。

  #### 不支持的文件格式 <span id="agent-message-400-fileformatnotsupported-parsex" /> <span id="unsupported-file-formats" /> <span id="agent-error-400-fileformatnotsupported" /> <span id="fileformatnotsupported" />

  <div className="error-signature">
    <span className="error-code-name">FileFormatNotSupported</span>
    <span className="error-code-message">Unsupported file formats</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 对照 [ParseX 文件要求](https://help.aliyun.com/zh/model-studio/parse/supported-files-and-limits)核对当前任务支持的格式。将原文件重新导出为支持的格式，再提交导出的文件。

  #### 文件大小超过限制 <span id="agent-message-400-filesizeexceeded-parsex" /> <span id="file-size-exceeds-limit" /> <span id="agent-error-400-filesizeexceeded" /> <span id="filesizeexceeded" />

  <div className="error-signature">
    <span className="error-code-name">FileSizeExceeded</span>
    <span className="error-code-message">File size exceeds limit</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 在 [ParseX 文件要求](https://help.aliyun.com/zh/model-studio/parse/supported-files-and-limits)中查看对应文件类型的大小上限。压缩文件，或按章节拆分后分别提交。

  #### URL 不合法或不可访问 <span id="agent-message-400-invalidfileurl-parsex" /> <span id="url-is-invalid-or-inaccessible" /> <span id="agent-error-400-invalidfileurl" /> <span id="invalidfileurl" />

  <div className="error-signature">
    <span className="error-code-name">InvalidFileUrl</span>
    <span className="error-code-message">URL is invalid or inaccessible</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 在无痕窗口中打开文件 URL，确认能直接下载原文件。对于私有文件，可使用签名 URL，并确保任务下载文件时签名仍然有效。

  #### 解析结果已过期 <span id="agent-message-400-parseresultexpired-parsex" /> <span id="the-parseresult-has-exceeded-the-30-day-retention-period" /> <span id="agent-error-400-parseresultexpired" /> <span id="parseresultexpired" /> <span id="解析结果已过期-超过-30-天保留期" />

  <div className="error-signature">
    <span className="error-code-name">ParseResultExpired</span>
    <span className="error-code-message">The ParseResult has exceeded the 7-day retention period. / The ParseResult has exceeded the 30-day retention period.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 任务记录保存 30 天，API 可查询的解析结果保留 7 天，图文解析结果可复用 7 天，结果下载链接有效期为 36 小时。解析结果过期后，请[重新提交解析任务](https://help.aliyun.com/zh/model-studio/parse/parse-submit)，使用新的 `biz_id` [查询结果](https://help.aliyun.com/zh/model-studio/parse/parse-result)。参见 [ParseX 常见问题](https://help.aliyun.com/zh/model-studio/parse/faq)。

  #### 页数超过限制 <span id="agent-message-400-pagecountexceeded-parsex" /> <span id="the-page-count-exceeds-the-limit" /> <span id="agent-error-400-pagecountexceeded" /> <span id="pagecountexceeded" />

  <div className="error-signature">
    <span className="error-code-name">PageCountExceeded</span>
    <span className="error-code-message">The page count exceeds the limit.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 对照[提交解析任务的文件要求](https://help.aliyun.com/zh/model-studio/parse/parse-submit)核对单个文档的页数上限。只需部分页面时，可指定目标页码。如果文件本身超过上限，请按页拆分后分别提交。

  #### 页码范围无效 <span id="agent-message-400-pagerangeinvalid-parsex" /> <span id="the-page-range-is-invalid" /> <span id="agent-error-400-pagerangeinvalid" /> <span id="pagerangeinvalid" />

  <div className="error-signature">
    <span className="error-code-name">PageRangeInvalid</span>
    <span className="error-code-message">The page range is invalid.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 打开原文件核对总页数。按[解析任务参数](https://help.aliyun.com/zh/model-studio/parse/parse-submit)填写 `processing.doc_processing_config.page_index`，例如 `1-10`。起始页不能晚于结束页，结束页不能超过文档总页数。

  #### 解析结果不可复用 <span id="agent-message-400-parseresultnotreusable-parsex" /> <span id="the-parseresult-is-not-reusable-because-the-input-is-audio-video-or-the-type-does-not-match" /> <span id="agent-error-400-parseresultnotreusable" /> <span id="parseresultnotreusable" />

  <div className="error-signature">
    <span className="error-code-name">ParseResultNotReusable</span>
    <span className="error-code-message">The ParseResult is not reusable because the input is audio/video or the type does not match.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 先确认原文件类型。抽取不支持音视频。对于其他文件，请确认输入类型与原解析任务一致，并检查 `parsed_file_biz_id` 是否仍在 [7 天复用期](https://help.aliyun.com/zh/model-studio/parse/errors)内。超出复用期后，请重新解析文件并使用新的任务 ID。

  #### 抽取不支持音视频输入 <span id="agent-message-400-unsupportedfiletype-parsex" /> <span id="extract-does-not-support-audio-video-input" /> <span id="agent-error-400-unsupportedfiletype" /> <span id="unsupportedfiletype" />

  <div className="error-signature">
    <span className="error-code-name">UnsupportedFileType</span>
    <span className="error-code-message">Extract does not support audio/video input.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 请使用[抽取支持的文件类型](https://help.aliyun.com/zh/model-studio/parse/supported-files-and-limits)。如果需要从录音中提取信息，可先将语音转写为文字，再将文字保存为支持的文档格式。

  ## 401 鉴权失败 <span id="http-401" /> <span id="401" />

  #### API Key 填写错误 <span id="apikey_error" /> <span id="invalid-api-key-provided-incorrect-api-key-provided" /> <span id="f0a70479b3nre" /> <span id="401-invalidapikey-invalid-api-key" /> <span id="error-modules-401-invalidapikey" /> <span id="invalidapikey-invalid-api-key" />

  <div className="error-signature">
    <span className="error-code-name">InvalidApiKey/invalid\_api\_key</span>
    <span className="error-code-message">Invalid API-key provided. / Incorrect API key provided.</span>
  </div>

  <Note>
    <span id="error-401-invalidapikey-managed-agents" />

    <span id="error-401-invalidapikey-security" />

    在 Managed Agents API 和 Security API 中，`InvalidApiKey` 由网关返回，表示未携带 API Key 或 API Key 无效。
  </Note>

  <span id="error-401-invalidapikey-model-apis" />

  <strong>解决方案：</strong> 常见错误原因及修正方式如下：

  - <strong>读取错误的环境变量</strong>

    - <strong>错误写法</strong>：`api_key=os.getenv("sk-xxx")`，系统将尝试读取名为 `sk-xxx` 的环境变量，而非将 `sk-xxx` 当作密钥。
    - <strong>正确写法：</strong>

      - <strong>若已配置环境变量：</strong>请写为`api_key=os.getenv("DASHSCOPE_API_KEY")`；

        > 确保运行前已设置`DASHSCOPE_API_KEY`环境变量。
      - <strong>若未配置环境变量</strong>：请写为`api_key = "sk-xxx"`。

        > 此方式便于调试，请勿用于生产环境。
  - <strong>填写错误</strong>：阿里云百炼的 API Key 以 `sk-` 开头，请确认未误填其他模型提供商的密钥，且复制时未包含多余空格或换行符。
  - <strong>套餐专属 API Key（Coding Plan / Token Plan 团队版）</strong>：Coding Plan 与 Token Plan 团队版均提供以 `sk-sp-` 开头的专属 API Key，<strong>必须配合各自的专属 Base URL 使用</strong>，不可与通用 API Key/Base URL 混用（混用会返回本鉴权错误）。其中 Coding Plan 的专属地址为 <a href="https://coding.dashscope.aliyuncs.com/v1">[https://coding.dashscope.aliyuncs.com/v1](https://coding.dashscope.aliyuncs.com/v1)</a>；Token Plan 团队版的专属 Base URL 可在控制台<strong>我的订阅</strong>的 API Key 区域查看。请确认同时更新了 API Key 和 Base URL，具体配置方法请分别参见接入AI工具与[快速开始](https://help.aliyun.com/zh/model-studio/token-plan-overview)。
  - <strong>地域不匹配</strong>：API Key 和 Base URL 属于不同的地域，例如使用了华北2（北京）地域的 API Key 和新加坡地域的 Base URL。请确认您使用的 API Key 位于[北京](https://bailian.console.aliyun.com/settings/api-key)地域页面或[新加坡](https://bailian.console.aliyun.com/ap-southeast-1/model/settings/api-key)地域页面，或[美国](https://bailian.console.aliyun.com/us-east-1/model/settings/api-key)地域页面。各地域对应的 Base URL 如下：

    <table style={{ display: "table", tableLayout: "fixed", width: "100%", overflowWrap: "anywhere" }}><colgroup><col style={{ width: "16%" }} /><col style={{ width: "42%" }} /><col style={{ width: "42%" }} /></colgroup><thead><tr><th style={{ verticalAlign: "top" }}><p><strong>地域</strong></p></th><th style={{ verticalAlign: "top" }}><p><strong>OpenAI兼容</strong></p></th><th style={{ verticalAlign: "top" }}><p><strong>DashScope</strong></p></th></tr></thead><tbody><tr><td style={{ verticalAlign: "top" }}><p>华北2（北京）</p></td><td style={{ verticalAlign: "top" }}><p><code>[https://dashscope.aliyuncs.com/compatible-mode/v1](https://dashscope.aliyuncs.com/compatible-mode/v1)</code></p></td><td style={{ verticalAlign: "top" }}><p><code>[https://dashscope.aliyuncs.com/api/v1](https://dashscope.aliyuncs.com/api/v1)</code></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>新加坡</p></td><td style={{ verticalAlign: "top" }}><p><code>https\://\{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/compatible-mode/v1</code></p></td><td style={{ verticalAlign: "top" }}><p><code>https\://\{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/api/v1</code></p></td></tr><tr><td style={{ verticalAlign: "top" }}><p>美国（弗吉尼亚）</p></td><td style={{ verticalAlign: "top" }}><p><code>https\://\{WorkspaceId}.us-east-1.maas.aliyuncs.com/compatible-mode/v1</code></p></td><td style={{ verticalAlign: "top" }}><p><code>https\://\{WorkspaceId}.us-east-1.maas.aliyuncs.com/api/v1</code></p></td></tr></tbody></table>

    <Tip>
      阿里云百炼为华北2（北京）、新加坡地域推出了业务空间专属域名，<strong>能够为推理请求提供卓越的性能和更高的稳定性</strong>，建议迁移至新域名：

      - 华北2（北京）地域：从 `https://dashscope.aliyuncs.com` 迁移至 `https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com`
      - 新加坡地域：从 `https://dashscope-intl.aliyuncs.com` 迁移至 `https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com`

      其中 `{WorkspaceId}` 为您的业务空间 ID，可在阿里云百炼控制台的<strong>业务空间详情</strong>页面查看。现有域名仍可正常使用。
    </Tip>
  - <strong>工具适配问题</strong>：第三方工具未正确适配（如 Dify 最新版本插件不稳定导致报错，可尝试安装旧版本千问插件；旧版本[Cline](https://help.aliyun.com/zh/model-studio/cline)调用模型时<strong>API Provider</strong>选择了<strong>Alibaba Qwen</strong>，应选择<strong>OpenAI兼容</strong>）。

  若以上均不符合，可能是 API Key 被删除，请重新获取并发起调用。

  #### 业务空间 ID、成员权限或接入地址有误 <span id="45c72b5db8rqa" /> <span id="access-denied-either-you-are-not-authorized-to-access-this-workspace-or-the-workspace-does-not-exist-please-nverify-the-workspace-configuration-ncheck-your-api-endpoint-settings-ensure-you-are-targeting-the-correct-environment" /> <span id="f9c2421d8953a" /> <span id="401-not-authorized" /> <span id="not-authorized" />

  <div className="error-signature">
    <span className="error-code-name">NOT AUTHORIZED</span>
    <span className="error-code-message">Access denied: Either you are not authorized to access this workspace, or the workspace does not exist. Please:\nVerify the workspace configuration.\nCheck your API endpoint settings. Ensure you are targeting the correct environment.</span>
  </div>

  <strong>原因：</strong>

  - \{WorkspaceId}值无效，或当前账号不是该业务空间的成员。
  - 或者请求的接入地址（服务接入点）有误。

  <strong>解决方案：</strong>

  - 请确认\{WorkspaceId}值无误且账号已是该业务空间的成员后，再调用接口。
  - 中国站用户请使用<strong>华北2（北京）地域的接入地址；国际站用户请使用新加坡</strong>地域的接入地址。使用[在线调试](https://api.aliyun.com/api/bailian/2023-12-29/CreateIndex)时，确认服务地址正确。

  #### Token Plan 可能误用了 Coding Plan 或其他套餐的 Base URL <span id="b4e8c3d9f2tokenmsg" /> <span id="invalid-access-token-or-token-expired-2-2" /> <span id="invalid-access-token-or-token-expired-2" /> <span id="a3f7b2c8d1token" /> <span id="401-invalid-access-token-or-token-expired" /> <span id="invalid-access-token-or-token-expired" />

  <div className="error-signature">
    <span className="error-code-name">invalid access token or token expired</span>
    <span className="error-code-message">invalid access token or token expired.</span>
  </div>

  <strong>解决方案：</strong> 请使用 Token Plan 专属的 Base URL：

  - Anthropic 兼容端点：`https://token-plan.cn-beijing.maas.aliyuncs.com/apps/anthropic`
  - OpenAI 兼容端点：`https://token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1`

  #### API Key 缺失或无效 <span id="agent-error-401-unauthorized" /> <span id="unauthorized" />

  <div className="error-signature">
    <span className="error-code-name">UNAUTHORIZED</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 确认程序运行时能读取百炼 API Key，检查实际请求是否携带 `Authorization: Bearer <API Key>` 鉴权头。若仍报错，请按 [API Key 排查步骤](#apikey_error)核对密钥和接入地域。

  ## 403 访问被拒绝 <span id="http-403" /> <span id="403" />

  #### 接口不支持异步调用 <span id="65b6af3dafigq" /> <span id="current-user-api-does-not-support-asynchronous-calls" /> <span id="f6436bf1edmmz" /> <span id="403-accessdenied-access-denied" /> <span id="accessdenied-access-denied" />

  <div className="error-signature">
    <span className="error-code-name">AccessDenied/access\_denied</span>
    <span className="error-code-message">Current user api does not support asynchronous calls.</span>
  </div>

  <strong>解决方案：</strong> 请移除请求头中的 `X-DashScope-Async`，或将其值设为 `disable`。

  #### 接口不支持同步调用 <span id="e1b9c181334xz" /> <span id="current-user-api-does-not-support-synchronous-calls" />

  <div className="error-signature">
    <span className="error-code-name">AccessDenied/access\_denied</span>
    <span className="error-code-message">current user api does not support synchronous calls.</span>
  </div>

  <strong>解决方案：</strong> 请在请求头中设置 `X-DashScope-Async: enable`。

  #### 在获取临时公网URL时，文件上传凭证已经过期 <span id="aa6297294cqip" /> <span id="invalid-according-to-policy-policy-expired" />

  <div className="error-signature">
    <span className="error-code-name">AccessDenied/access\_denied</span>
    <span className="error-code-message">Invalid according to Policy: Policy expired.</span>
  </div>

  <strong>解决方案：</strong> 请重新调用[文件上传凭证接口](https://help.aliyun.com/zh/model-studio/get-temporary-file-url#32db94982cllx)生成新凭证。

  #### 无权访问当前模型 <span id="access_denied" /> <span id="access-denied" />

  <div className="error-signature">
    <span className="error-code-name">AccessDenied/access\_denied</span>
    <span className="error-code-message">Access denied.</span>
  </div>

  <div className="error-case">模型需要申请访问权限</div>

  <strong>解决方案：</strong> 请前往阿里云百炼控制台，在[模型广场](https://bailian.console.aliyun.com/model/market)的对应模型卡片下方单击<strong>立即申请</strong>发起测试申请。或改用其他模型，例如千问或万相的文生图模型替代 Flux。

  <div className="error-case">模型免费额度已耗尽且不支持付费调用（如 `deepseek-r1-distill-llama-70b`）</div>

  <strong>解决方案：</strong> 请改用其他可用模型。

  <div className="error-case">模型已下线</div>

  <strong>解决方案：</strong> 若该模型已下线，请在[模型下线机制说明](https://help.aliyun.com/zh/model-studio/model-depreciation)中确认其下线状态，并改用该文档推荐的替代模型。

  <div className="error-case">使用通用 API Key 调用 Token Plan 专属模型</div>

  Token Plan 专属模型（如 `qwen3.8-max-preview`）仅限 Token Plan 订阅用户使用专属 API Key（以 `sk-sp-` 开头）配合 Token Plan 专属 Base URL 调用。使用通用 API Key（以 `sk-` 开头）调用这些模型会返回 403 `access_denied` 错误。

  <strong>解决方案：</strong> 请前往阿里云百炼控制台，在<strong>我的订阅</strong>的 API Key 区域获取 Token Plan 专属 API Key 与专属 Base URL，并确认同时更新了两者，具体配置方法请参见[快速开始](https://help.aliyun.com/zh/model-studio/token-plan-overview)。若 API Key 与 Base URL 不匹配（例如专属 API Key 搭配通用 Base URL），将返回 401 鉴权错误，请参见本文档 [401 InvalidApiKey/invalid\_api\_key](#apikey_error)。

  #### 请求的模型不在 API Key 的授权范围内 <span id="apikey-model-scope-denied" /> <span id="access-denied-by-api-key-restrictions" />

  <div className="error-signature">
    <span className="error-code-name">AccessDenied/access\_denied</span>
    <span className="error-code-message">Access denied by API-Key restrictions.</span>
  </div>

  <strong>原因：</strong> 当前 API Key 配置了<strong>访问模型范围</strong>（自定义权限），请求的模型不在该 Key 允许调用的模型列表中，网关直接拒绝请求并返回 HTTP 403 `access_denied`。

  <strong>解决方案：</strong>

  - 前往百炼控制台的 [API Key](https://bailian.console.aliyun.com/cn-beijing/model/settings/api-key) 页面，编辑该 API Key 的权限：将<strong>权限</strong>改为<strong>全部</strong>，或在<strong>自定义</strong>权限下将目标模型加入<strong>访问模型范围</strong>的勾选列表。
  - 也可以新建一个权限为<strong>全部</strong>的 API Key 后重试。
  - 该限制对 OpenAI 兼容接口和 DashScope 原生接口均生效，更换 Base URL 无法绕过；请确认调用时使用的 API Key 具备目标模型的调用权限。

  #### 尚未开通阿里云百炼服务 <span id="service-not-enabled" /> <span id="access-to-model-denied-please-make-sure-you-are-eligible-for-using-the-model" /> <span id="d39f809e7ajgg" /> <span id="403-accessdenied-unpurchased" /> <span id="accessdenied-unpurchased" />

  <div className="error-signature">
    <span className="error-code-name">AccessDenied.Unpurchased</span>
    <span className="error-code-message">Access to model denied. Please make sure you are eligible for using the model.</span>
  </div>

  <strong>原因：</strong>

  - 未开通阿里云百炼服务。

  <strong>解决方案：</strong> 请参照以下流程开通阿里云百炼服务。

  1. <strong>注册账号</strong>：如果没有阿里云账号，您需要先[注册](https://account.aliyun.com/register/qr_register.htm?oauth_callback=https%3A%2F%2Fbailian.console.aliyun.com%2F%3FapiKey%3D1)阿里云账号。
  2. <strong>登录控制台自动开通：</strong>使用<strong>阿里云主账号</strong>或拥有 `AliyunBailianFullAccess` 权限的<strong>RAM 账号</strong>登录[阿里云百炼控制台](https://bailian.console.aliyun.com/)。满足实名认证等使用条件后，系统会自动开通服务，无需单击开通按钮或手动确认。RAM 账号没有开通权限时，请主账号按[阿里云百炼 RAM 权限](https://help.aliyun.com/zh/model-studio/bailian-ram-permission)授予所需权限，然后重新登录并重试调用。

     > 如果开通服务时提示“您尚未进行实名认证”，请先进行[实名认证](https://help.aliyun.com/zh/account/verify-your-identity-individual-account)。

  #### 无权限调用对应的标准模型或自定义模型 <span id="model-access-denied-2" /> <span id="model-access-denied" /> <span id="94a2e01649ylu" /> <span id="403-model-accessdenied" /> <span id="model-accessdenied" />

  <div className="error-signature">
    <span className="error-code-name">Model.AccessDenied</span>
    <span className="error-code-message">Model access denied.</span>
  </div>

  <strong>解决方案：</strong>

  - <strong>调用标准模型</strong>：使用子业务空间的API-KEY调用标准模型（例如`qwen-plus`）时，子业务空间需具备该模型的调用权限。详见[模型调用授权](https://help.aliyun.com/zh/model-studio/use-workspace)。
  - <strong>调用自定义模型</strong>：自定义模型部署成功后，仅能用其所在业务空间的API-KEY调用，且无需模型调用授权。

  #### 无权限访问应用或者模型 <span id="a276721df6ze0" /> <span id="app-access-denied" /> <span id="d4270f908657q" /> <span id="403-app-accessdenied" /> <span id="app-accessdenied" />

  <div className="error-signature">
    <span className="error-code-name">App.AccessDenied</span>
    <span className="error-code-message">App access denied.</span>
  </div>

  <strong>解决方案：</strong>

  - 仔细确认对访问的业务空间和子账号做了访问授权。
  - 仔细检查应用是否发布。
  - 仔细核实传入的APP ID、API KEY是否正确。
  - 如果是Claude Code报错，请使用默认业务空间的API Key。
  - 若上述建议都正确，建议刷新数据重新发布再调用，或尝试重新创建智能体。

  #### 无权限访问业务空间的应用或者模型 <span id="a9c8f3d338mtf" /> <span id="workspace-access-denied" /> <span id="526f4a5439j5c" /> <span id="403-workspace-accessdenied" /> <span id="workspace-accessdenied" />

  <div className="error-signature">
    <span className="error-code-name">Workspace.AccessDenied</span>
    <span className="error-code-message">Workspace access denied.</span>
  </div>

  <strong>解决方案：</strong>

  - 如果调用子业务空间的应用，请参考[业务空间](https://help.aliyun.com/zh/model-studio/call-rag-application-through-api-old#78c7ddbcca64f)。
  - 如果调用子业务空间的模型，请参考[子业务空间的模型调用](https://help.aliyun.com/zh/model-studio/model-calling-in-sub-workspace)。
  - 也可改为使用主账号的API KEY，主账号具有所有业务空间的权限。

  #### 调用的模型可能已下线 <span id="endpoint-access-denied" /> <span id="workspace-endpoint-access-denied" /> <span id="endpoint-ad-h2" /> <span id="403-endpoint-accessdenied" /> <span id="error-modules-403-endpoint-accessdenied" /> <span id="endpoint-accessdenied" />

  <div className="error-signature">
    <span className="error-code-name">Endpoint.AccessDenied</span>
    <span className="error-code-message">Workspace endpoint access denied.</span>
  </div>

  <Note>
    <span id="error-403-endpoint-accessdenied-managed-agents" />

    <span id="error-403-endpoint-accessdenied-security" />

    在 Managed Agents API 和 Security API 中，`Endpoint.AccessDenied` 由网关返回，表示工作空间不存在或没有访问权限。
  </Note>

  <span id="error-403-endpoint-accessdenied-model-apis" />

  <strong>原因：</strong> 可能调用了已下线的模型（例如`qwen-max-2025-01-25`等历史快照版本）。模型下线后，对应的调用端点不再提供服务，会返回该报错。

  <strong>解决方案：</strong>

  - 前往[模型下线机制说明](https://help.aliyun.com/zh/model-studio/model-depreciation)确认所调用的模型是否已下线。
  - 若模型已下线，请改用其推荐的替代模型重新调用。

  #### 免费额度已耗尽，无法继续调用模型 <span id="free-tier-exhausted" /> <span id="the-free-tier-of-the-model-has-been-exhausted-if-you-wish-to-continue-access-the-model-on-a-paid-basis-please-disable-the-use-free-tier-only-mode-in-the-management-console" /> <span id="a9d20b11c0obu" /> <span id="403-allocationquota-freetieronly" /> <span id="allocationquota-freetieronly" />

  <div className="error-signature">
    <span className="error-code-name">AllocationQuota.FreeTierOnly</span>
    <span className="error-code-message">The free tier of the model has been exhausted. If you wish to continue access the model on a paid basis, please disable the "use free tier only" mode in the management console.</span>
  </div>

  <strong>原因一：</strong>全新未认证用户免费额度用尽后发起请求。

  <strong>解决方案：</strong>[认证](https://myaccount.console.aliyun.com/cert-info)并充值后再进行调用。

  <strong className="error-next">原因二：</strong>用户开启了[免费额度用完即停](https://help.aliyun.com/zh/model-studio/new-free-quota#d1cb80ac11i92)，且免费额度耗尽后发起请求。

  > 控制台显示的免费额度为分钟级更新（需手动刷新页面）。

  <strong>解决方案：</strong>

  - 如需继续以付费方式调用，可随时关闭[免费额度用完即停](https://help.aliyun.com/zh/model-studio/new-free-quota#d1cb80ac11i92)开关，无需等到免费额度用完；关闭后即可按量付费继续调用。
  - 若在使用 Coding Plan 时遇到此问题，通常是配置错误所致。Coding Plan 需要配置专属的 Base URL 和 [API Key](https://bailian.console.aliyun.com/cn-beijing/subscription/coding-plan)，详情请参见[Coding Plan快速开始](https://help.aliyun.com/zh/model-studio/coding-plan-quickstart)。
  - 关闭开关后仍报错，或控制台显示已有额度但调用仍被拒绝时，请检查 <strong>API Key</strong> 是否发生变动或失效，建议重置 API Key 或新建 Key 后重新测试。
  - 若控制台的调用记录中没有对应请求，可能是请求未到达服务端，请检查客户端插件配置或本地网络连接是否正常。

  #### 文件不可下载 <span id="agent-error-403-11900007" /> <span id="11900007" />

  <div className="error-signature">
    <span className="error-code-name">11900007</span>
  </div>

  **适用范围：** Sandbox API

  #### 无操作权限 <span id="agent-error-403-forbidden" /> <span id="forbidden" />

  <div className="error-signature">
    <span className="error-code-name">FORBIDDEN</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 核对本次调用的业务空间、目标知识库和操作类型。如果能查询但不能修改，请管理员检查当前账号对目标资源的写入权限。

  #### 欠费停服 <span id="agent-message-403-accountoverdue-parsex" /> <span id="service-suspended-due-to-unpaid-fees" /> <span id="agent-error-403-accountoverdue" /> <span id="accountoverdue" />

  <div className="error-signature">
    <span className="error-code-name">AccountOverdue</span>
    <span className="error-code-message">Service suspended due to unpaid fees</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 使用本次调用所属的阿里云账号登录[费用与成本](https://usercenter2.aliyun.com/home)，结清欠费。如果账单已结清但仍提示停服，请提供缴费时间和请求 ID，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)。

  ## 404 资源未找到或不支持 <span id="http-404" /> <span id="404" />

  #### 当前模型暂不支持 Batch 调用，或者可能存在模型名称拼写错误 <span id="6ef4755005yut" /> <span id="the-provided-model-xxx-is-not-supported-by-the-batch-api" /> <span id="8f3300113cbrz" /> <span id="404-modelnotfound-model-not-found" /> <span id="modelnotfound-model-not-found" />

  <div className="error-signature">
    <span className="error-code-name">ModelNotFound/ model\_not\_found</span>
    <span className="error-code-message">The provided model xxx is not supported by the Batch API.</span>
  </div>

  <strong>解决方案：</strong> 请参考[OpenAI兼容-Batch（文件输入）](https://help.aliyun.com/zh/model-studio/batch-interfaces-compatible-with-openai)，确认支持 Batch调用的模型及其正确名称。

  #### 当前访问的模型不存在，或您还未开通阿里云百炼服务 <span id="30d9dfb7f82dh" /> <span id="model-can-not-be-found-the-model-xxx-does-not-exist-the-model-xxx-does-not-exist-or-you-do-not-have-access-to-it" />

  <div className="error-signature">
    <span className="error-code-name">ModelNotFound/ model\_not\_found</span>
    <span className="error-code-message">Model can not be found. / The model xxx does not exist. / The model xxx does not exist or you do not have access to it.</span>
  </div>

  <strong>解决方案：</strong>

  - 请对照[模型列表](https://help.aliyun.com/zh/model-studio/models)中的模型名称，检查您输入的模型名称（参数`model`的取值）是否正确。
  - 请前往[模型广场](https://bailian.console.aliyun.com/model/market)开通模型服务。
  - 如果您通过国际站 API 端点（如 `{WorkspaceId}.us-east-1.maas.aliyuncs.com`）发起调用，请注意不同地域可用的模型列表不同。调用前请确认目标模型是否在该地域可用。
  - 如果您使用<strong>专属部署端点</strong>调用模型，出现 ModelNotFound 时还需检查以下两点：

    1. <strong>确认使用部署名称</strong>：专属部署端点的 `model` 参数应填写部署名称（model code），而非模型名称。部署名称可在百炼控制台的<strong>专属部署</strong>页面查看，格式类似 `qwen3.5-flash-2026-02-23-9439a8e1eafa`。使用模型名称调用专属部署端点，或在标准 API 端点上使用部署名称，均会返回 `model_not_found`。
    2. <strong>区分调用方式</strong>：通用调用使用标准 API 端点和模型名称，专属部署调用使用专属部署端点 URL 和部署名称，两者不可混用。通用调用与专属部署调用的 API-KEY 也可能不同，混用会导致 `invalid_api_key` 认证错误。

  #### 当前模型不支持以 OpenAI 兼容方式接入 <span id="fed580e231sl6" /> <span id="unsupported-model-xxx-for-openai-compatibility-mode" /> <span id="fc28915aee15i" /> <span id="404-model-not-supported" /> <span id="model-not-supported" />

  <div className="error-signature">
    <span className="error-code-name">model\_not\_supported</span>
    <span className="error-code-message">Unsupported model xxx for OpenAI compatibility mode.</span>
  </div>

  <strong>解决方案：</strong> 请您使用DashScope原生方式调用。

  #### 工作空间不存在 <span id="e6f1849a80fct" /> <span id="workspace-can-not-be-found" /> <span id="f90c423862gfc" /> <span id="404-workspacenotfound" /> <span id="workspacenotfound" />

  <div className="error-signature">
    <span className="error-code-name">WorkSpaceNotFound</span>
    <span className="error-code-message">WorkSpace can not be found.</span>
  </div>

  <strong>解决方案：</strong>请确认 Base URL 中填写的 \{WorkspaceId} 正确。\{WorkspaceId} 为您的百炼业务空间 ID，可在[业务空间管理](https://bailian.console.aliyun.com/settings/workspace)页面查看。如仍报错，请确认您的账号是该业务空间的成员。

  #### 要查询或操作的资源不存在 <span id="8d96fac71dv3x" /> <span id="not-found" /> <span id="d9beba50faz5m" /> <span id="404-notfound" /> <span id="notfound" />

  <div className="error-signature">
    <span className="error-code-name">NotFound</span>
    <span className="error-code-message">Not found!</span>
  </div>

  <strong>原因：</strong>

  - 要查询/操作的资源不存在。
  - 使用定制热词时，传入的热词ID无效或对应热词不存在。

  <strong>解决方案：</strong>

  - 请检查要查询/操作的资源ID是否错误。
  - 检查热词ID是否正确并参照API文档按照正确的方式进行调用。

  #### 使用Fun-Music模型时，访问的服务地址不存在 <span id="e3f7a4b8c5w8u" /> <span id="request-path-not-found" />

  <div className="error-signature">
    <span className="error-code-name">NotFound</span>
    <span className="error-code-message">Request path not found.</span>
  </div>

  <strong>解决方案：</strong> 请检查接口路径是否正确及是否存在异常字符。

  #### 智能体不存在 <span id="agent-error-404-agent-001" /> <span id="agent-message-404-agent-001-managed-agents" /> <span id="agent-001" />

  <div className="error-signature">
    <span className="error-code-name">AGENT\_001</span>
  </div>

  **适用范围：** Managed Agents API

  #### 文件不存在 <span id="agent-error-404-11900006" /> <span id="11900006" />

  <div className="error-signature">
    <span className="error-code-name">11900006</span>
  </div>

  **适用范围：** Sandbox API

  #### 文件不存在或正在内容校验，暂不可用 <span id="agent-error-404-11900023" /> <span id="11900023" />

  <div className="error-signature">
    <span className="error-code-name">11900023</span>
  </div>

  **适用范围：** Sandbox API

  #### 知识库不存在 <span id="agent-error-404-kb-not-found" /> <span id="kb-not-found" />

  <div className="error-signature">
    <span className="error-code-name">KB\_NOT\_FOUND</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 在当前业务空间[查询知识库列表](https://help.aliyun.com/zh/model-studio/rag-api-list-indices)，复制目标知识库的 ID，替换请求中的值。如果列表中没有该知识库，请先核对业务空间。

  #### 文档不存在 <span id="agent-error-404-document-not-found" /> <span id="document-not-found" />

  <div className="error-signature">
    <span className="error-code-name">DOCUMENT\_NOT\_FOUND</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 在目标知识库中[查询文档列表](https://help.aliyun.com/zh/model-studio/rag-api-list-documents)，核对请求中的文档 ID 是否属于该知识库。如果刚刚导入文档，请先[查询导入任务状态](https://help.aliyun.com/zh/model-studio/rag-api-get-sync-job-status)。

  #### 数据源不存在 <span id="agent-error-404-data-source-not-found" /> <span id="data-source-not-found" />

  <div className="error-signature">
    <span className="error-code-name">DATA\_SOURCE\_NOT\_FOUND</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 在目标知识库中检查数据源是否仍然存在。如果已重新关联数据源，请核对同步任务中保存的 ID，将旧 ID 更新为当前数据源的 ID。

  ## 405 不支持的请求方法 <span id="http-405" />

  #### 请求方法不支持 <span id="agent-error-405-405" /> <span id="agent-message-405-405-security" /> <span id="405-2" /> <span id="405" />

  <div className="error-signature">
    <span className="error-code-name">405</span>
  </div>

  **适用范围：** Security API

  ## 409 资源冲突或结果未就绪 <span id="http-409" /> <span id="409" />

  #### 已存在重名的部署实例 <span id="effbdef3f9p2u" /> <span id="model-instance-xxx-already-exists-please-specify-a-suffix" /> <span id="eb97278096enw" /> <span id="409-conflict" /> <span id="conflict" />

  <div className="error-signature">
    <span className="error-code-name">Conflict</span>
    <span className="error-code-message">Model instance xxx already exists, please specify a suffix.</span>
  </div>

  <strong>解决方案：</strong>为部署的模型指定不同的后缀名。

  #### 知识库名称已存在 <span id="agent-error-409-kb-name-conflict" /> <span id="kb-name-conflict" />

  <div className="error-signature">
    <span className="error-code-name">KB\_NAME\_CONFLICT</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 先[查询知识库列表](https://help.aliyun.com/zh/model-studio/rag-api-list-indices)。如果要使用已有知识库，请直接使用它的 ID。如果要创建另一个知识库，请改用未被占用的名称。

  #### 任务未完成，结果尚未就绪 <span id="agent-message-409-resultnotready-parsex" /> <span id="retrieve-result-if-job-is-not-completed" /> <span id="agent-error-409-resultnotready" /> <span id="resultnotready" />

  <div className="error-signature">
    <span className="error-code-name">ResultNotReady</span>
    <span className="error-code-message">Retrieve result if job is not completed.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 收到 `ResultNotReady` 时，任务尚未完成。继续使用原 `biz_id` 调用对应的结果端点。

  ## 413 文件或请求体过大 <span id="http-413" /> <span id="413" />

  #### 文件超过大小上限 <span id="agent-error-413-11900008" /> <span id="11900008" />

  <div className="error-signature">
    <span className="error-code-name">11900008</span>
  </div>

  **适用范围：** Sandbox API

  #### multipart 请求体超过 50 MB <span id="agent-error-413-requestentitytoolarge" /> <span id="requestentitytoolarge" />

  <div className="error-signature">
    <span className="error-code-name">RequestEntityTooLarge</span>
  </div>

  **适用范围：** Sandbox API

  ## 415 不支持的媒体类型 <span id="http-415" /> <span id="415" />

  Sandbox API 中，表示文件类型不支持，或请求体不是 `multipart/form-data`。

  #### 文件类型不被允许 <span id="agent-error-415-11900014" /> <span id="11900014" />

  <div className="error-signature">
    <span className="error-code-name">11900014</span>
  </div>

  **适用范围：** Sandbox API

  #### 视频格式不支持 <span id="agent-error-415-11900019" /> <span id="11900019" />

  <div className="error-signature">
    <span className="error-code-name">11900019</span>
  </div>

  **适用范围：** Sandbox API

  ## 429 限流、额度或计费限制 <span id="http-429" /> <span id="429" />

  #### 当前请求速率、并发量或在途请求数超过服务限制 <span id="429-rate-limit-exceeded-message-15" /> <span id="running-requests-reach-the-limit-112" /> <span id="429-rate-limit-exceeded" /> <span id="rate-limit-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">rate\_limit\_exceeded</span>
    <span className="error-code-message">Running requests reach the limit 112</span>
  </div>

  <strong>解决方案：</strong> 请降低请求速率或并发数。

  #### 内容安全检查请求超过当前服务限制 <span id="429-throttling-data-inspection-message-18" /> <span id="output-inspection-rate-limit-exceeded" /> <span id="429-throttling-data-inspection" /> <span id="throttling-data-inspection" />

  <div className="error-signature">
    <span className="error-code-name">throttling.data\_inspection</span>
    <span className="error-code-message">Output inspection rate limit exceeded.</span>
  </div>

  <strong>解决方案：</strong> 请降低请求速率。

  #### 接口调用触发限流 <span id="86886acaa2hce" /> <span id="requests-throttling-triggered" /> <span id="5ca0afb383zeh" /> <span id="429-throttling" /> <span id="throttling" />

  <div className="error-signature">
    <span className="error-code-name">Throttling</span>
    <span className="error-code-message">Requests throttling triggered.</span>
  </div>

  <strong>解决方案：</strong> 请降低调用频率或稍后重试。

  #### 资源的创建触发平台限制 <span id="d2b66090a4yee" /> <span id="too-many-fine-tune-job-in-running-please-retry-later-only-20-fine-tune-job-in-running-or-succeeded-allowed-per-user" />

  <div className="error-signature">
    <span className="error-code-name">Throttling</span>
    <span className="error-code-message">Too many fine-tune job in running, please retry later. / Only 20 fine-tune job in running or succeeded allowed per user.</span>
  </div>

  <strong>解决方案：</strong> 可以删除不再使用的模型。如需提高并发量或保留更多模型，请联系商务经理进行申请提额。

  #### 请求过多触发限流 <span id="f8f289b6f1f7t" /> <span id="too-many-requests-in-route-please-try-again-later" />

  <div className="error-signature">
    <span className="error-code-name">Throttling</span>
    <span className="error-code-message">Too many requests in route. Please try again later.</span>
  </div>

  <strong>解决方案：</strong>请稍后重试。

  #### 客户端可用的所有模型均触发限流 <span id="all-models-rate-limited" /> <span id="all-models-are-temporarily-rate-limited-please-try-again-in-a-few-minutes" />

  <div className="error-signature">
    <span className="error-code-name">Throttling</span>
    <span className="error-code-message">All models are temporarily rate-limited. Please try again in a few minutes.</span>
  </div>

  <strong>原因：</strong> 当使用 Coding Plan 等通过客户端（如 Claude Code）调用多个模型的场景时，若所有可用模型均触发 429 限流，客户端会聚合返回此提示。底层对应的百炼服务端错误码为 Throttling.RateQuota 或 Throttling.AllocationQuota。

  <strong>解决方案：</strong>

  - 等待数分钟后重试，限流会自动解除。
  - 降低请求并发数，避免短时间内发送过多请求。
  - 如需更高调用频率，可参考[限流](rate-limit.md)申请提额。

  #### 调用频率（RPS/RPM）触发限流 <span id="rate_limit" /> <span id="you-have-exceeded-your-request-limit-requests-rate-limit-exceeded-please-try-again-later-you-exceeded-your-current-requests-list" /> <span id="5ed5532c85ckv" /> <span id="429-throttling-ratequota-limitrequests-limit-requests-resourceexhausted-too-many-requests" /> <span id="throttling-ratequota-limitrequests-limit-requests-resourceexhausted-too-many-requests" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.RateQuota/LimitRequests/limit\_requests/ResourceExhausted/Too many requests</span>
    <span className="error-code-message">You have exceeded your request limit./Requests rate limit exceeded, please try again later. /You exceeded your current requests list.</span>
  </div>

  <strong>解决方案：</strong> 请参考[限流](rate-limit.md)，控制调用频率。

  <strong>说明：</strong> 若单次调用即返回 429，请检查请求头是否设置了 `X-DashScope-Async: enable`。部分模型（如 `qwen-image-3.0-pro`）不支持异步调用，设置该请求头时即使单次请求也会返回 429。请移除 `X-DashScope-Async` 请求头，或将其值设为 `disable`，然后使用同步调用重试。详情请参见[不支持异步调用](#65b6af3dafigq)。

  #### 调用频率骤增触发系统稳定性保护 <span id="ab8a2d94ec57g" /> <span id="request-rate-increased-too-quickly-to-ensure-system-stability-please-adjust-your-client-logic-to-scale-requests-more-smoothly-over-time" /> <span id="6d23103c75skz" /> <span id="429-throttling-burstrate-limit-burst-rate" /> <span id="throttling-burstrate-limit-burst-rate" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.BurstRate/limit\_burst\_rate</span>
    <span className="error-code-message">Request rate increased too quickly. To ensure system stability, please adjust your client logic to scale requests more smoothly over time.</span>
  </div>

  <strong>原因：</strong>在未达到限流条件时，调用频率骤增，触发系统稳定性保护机制。

  <strong>解决方案：</strong>建议优化客户端调用逻辑，采用平滑请求策略（如匀速调度、指数退避或请求队列缓冲），将请求均匀分散在时间窗口内，避免瞬时高峰。

  #### 每秒钟或每分钟消耗Token数（TPS/TPM）触发限流 <span id="token_limit" /> <span id="allocated-quota-exceeded-please-increase-your-quota-limit-you-exceeded-your-current-quota-please-check-your-plan-and-billing-details" /> <span id="02f52a91cb53j" /> <span id="429-throttling-allocationquota-insufficient-quota" /> <span id="throttling-allocationquota-insufficient-quota" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota/insufficient\_quota</span>
    <span className="error-code-message">Allocated quota exceeded, please increase your quota limit./ You exceeded your current quota, please check your plan and billing details.</span>
  </div>

  <strong>解决方案：</strong> 前往[限流](rate-limit.md)文档查看模型限流条件并调整调用策略；如果默认额度无法满足业务需求，请联系商务经理申请提额。

  > 可参考[FAQ](rate-limit.md#d1688da3e3egs)避免触发限流。

  #### Batch请求过多触发限流 <span id="ad754f35c4dj2" /> <span id="too-many-requests-batch-requests-are-being-throttled-due-to-system-capacity-limits-please-try-again-later" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota/insufficient\_quota</span>
    <span className="error-code-message">Too many requests. Batch requests are being throttled due to system capacity limits. Please try again later.</span>
  </div>

  <strong>解决方案：</strong> 暂时无法处理您的请求，请稍后再进行重试。

  #### 免费额度已到期或耗尽，且该模型暂不支持按量计费 <span id="2c77a3ab9244i" /> <span id="free-allocated-quota-exceeded-2" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota/insufficient\_quota</span>
    <span className="error-code-message">Free allocated quota exceeded.</span>
  </div>

  <strong>解决方案：</strong> 使用其它模型替换，例如：千问Audio模型额度耗尽，可使用[非实时（Qwen-Omni）](https://help.aliyun.com/zh/model-studio/qwen-omni)模型。

  #### 使用Qwen-TTS声音复刻时，超过主账号可用的音色数目上限 <span id="fef6888787hzq" /> <span id="maximum-voice-clone-voice-limit-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.AllocationQuota/insufficient\_quota</span>
    <span className="error-code-message">Maximum voice-clone voice limit exceeded.</span>
  </div>

  <strong>解决方案：</strong> 请[删除](https://help.aliyun.com/zh/model-studio/qwen-tts-voice-cloning)一部分音色。

  #### 当前并发请求数超出平台动态分配的上限 <span id="throttling-concurrency-h3" /> <span id="too-many-concurrent-requests" /> <span id="throttling-concurrency-h2" /> <span id="429-throttling-concurrency" /> <span id="throttling-concurrency" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.Concurrency</span>
    <span className="error-code-message">Too many concurrent requests.</span>
  </div>

  <strong>解决方案：</strong> 等待片刻后重试即可。平台会根据整体资源负载动态调整并发上限，高峰时段可能触发此限制。

  #### 网络资源目前处于过载状态，暂时无法处理您的请求 <span id="throttling-service-overloaded-msg" /> <span id="internalerror-algo-an-error-occurred-in-model-serving-error-message-is-too-many-requests" /> <span id="throttling-service-overloaded" /> <span id="429-throttling-serviceoverloaded" /> <span id="throttling-serviceoverloaded" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.ServiceOverloaded</span>
    <span className="error-code-message">InternalError.Algo: An error occurred in model serving, error message is: \[Too many requests.]</span>
  </div>

  <strong>解决方案：</strong> 请稍后再试。

  #### 网络资源目前处于饱和状态，暂时无法处理您的请求 <span id="throttling-resource-exhausted-msg" /> <span id="internalerror-algo-an-error-occurred-in-model-serving-error-message-is-too-many-requests-2" /> <span id="throttling-resource-exhausted" /> <span id="429-throttling-resourceexhausted" /> <span id="throttling-resourceexhausted" />

  <div className="error-signature">
    <span className="error-code-name">Throttling.ResourceExhausted</span>
    <span className="error-code-message">InternalError.Algo: An error occurred in model serving, error message is: \[Too many requests.]</span>
  </div>

  <strong>解决方案：</strong> 请稍后再试。

  #### 业务空间未订购 <span id="5b71f88164esm" /> <span id="commodity-has-not-purchased-yet" /> <span id="21660e7f18lo0" /> <span id="429-commoditynotpurchased" /> <span id="commoditynotpurchased" />

  <div className="error-signature">
    <span className="error-code-name">CommodityNotPurchased</span>
    <span className="error-code-message">Commodity has not purchased yet.</span>
  </div>

  <strong>解决方案：</strong> 请先订购业务空间服务。

  #### 业务空间预付费账单到期 <span id="4884b2a2c3xem" /> <span id="the-prepaid-bill-is-overdue" /> <span id="a6077d9e71ljf" /> <span id="429-prepaidbilloverdue" /> <span id="prepaidbilloverdue" />

  <div className="error-signature">
    <span className="error-code-name">PrepaidBillOverdue</span>
    <span className="error-code-message">The prepaid bill is overdue.</span>
  </div>

  #### 模型推理商品已失效 <span id="23bb8a9992qix" /> <span id="the-postpaid-bill-is-overdue" /> <span id="187530dff3ojs" /> <span id="429-postpaidbilloverdue" /> <span id="postpaidbilloverdue" />

  <div className="error-signature">
    <span className="error-code-name">PostpaidBillOverdue</span>
    <span className="error-code-message">The postpaid bill is overdue.</span>
  </div>

  #### 您在预算管理中设置的预算额度已用尽，且开启了“达预算即停” <span id="budget-exhausted-msg" /> <span id="the-budget-configured-in-budget-management-has-been-exhausted-you-will-be-unable-to-make-further-api-calls-until-the-budget-limit-is-increased-or-reset" /> <span id="budget-exhausted" /> <span id="429-budgetlimitexceeded" /> <span id="budgetlimitexceeded" />

  <div className="error-signature">
    <span className="error-code-name">BudgetLimitExceeded</span>
    <span className="error-code-message">The budget configured in Budget Management has been exhausted. You will be unable to make further API calls until the budget limit is increased or reset.</span>
  </div>

  <strong>解决方案：</strong> 在[预算管理](https://bailian.console.aliyun.com/cn-beijing/costing-balance/budget)页面提高预算额度或关闭“达预算即停”，即可恢复调用。

  <Warning>
    服务停止存在一定延迟，延迟时段内产生的费仍将正常收取。若已达预算阈值触发停机后，又发放了免费额度，停机不会自动恢复，需手动调整预算阈值。
  </Warning>

  <strong>相关文档：</strong> [预算管理](https://help.aliyun.com/zh/model-studio/budget-management)

  #### 超出租户配额 <span id="agent-error-429-quota-exceeded" /> <span id="quota-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">QUOTA\_EXCEEDED</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 如果错误消息未指出哪项配额已用尽，请提供本次操作、接口名称和响应中的 `request_id`，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)核实具体配额和恢复方式。

  #### 接口限流 <span id="agent-error-429-rate-limited" /> <span id="rate-limited" />

  <div className="error-signature">
    <span className="error-code-name">RATE\_LIMITED</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 对照 [RAG API 限流规则](https://help.aliyun.com/zh/model-studio/rag-api-rate-limits)检查本次调用的接口。管理或导入请求过于集中时，请分批发送。检索与问答并发达到上限时，请等已发出的请求完成后再补发。如果响应带有 `Retry-After`，请按该值等待。否则可依次间隔 1、2、4 秒重试。

  ## 430 音频文件异常 <span id="http-430" /> <span id="430" />

  #### CosyVoice声音复刻音频文件解码失败 <span id="a074390f8decc" /> <span id="decoder-audio-file-failed-2" /> <span id="af8063ee6cz1q" /> <span id="430-audio-decodererror" /> <span id="audio-decodererror-2" />

  <div className="error-signature">
    <span className="error-code-name">Audio.DecoderError</span>
    <span className="error-code-message">Decoder audio file failed.</span>
  </div>

  <strong>解决方案：</strong>建议通过工具（如ffprobe、mediainfo）或命令（如Linux/macOS的file命令）确认音频文件的实际编码格式，以确保符合要求。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### CosyVoice声音复刻音频文件大小超限 <span id="724c82d84eqig" /> <span id="file-too-large" /> <span id="33fbadd9e3lk0" /> <span id="430-audio-filesizeexceed" /> <span id="audio-filesizeexceed" />

  <div className="error-signature">
    <span className="error-code-name">Audio.FileSizeExceed</span>
    <span className="error-code-message">File too large</span>
  </div>

  <strong>解决方案：</strong> 用于声音复刻的音频文件需10M以内。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### CosyVoice声音复刻音频文件采样率不支持 <span id="3ebbf2edc9tz5" /> <span id="file-sample-rate-unsupported-2" /> <span id="077dc8bd08klb" /> <span id="430-audio-audiorateerror" /> <span id="audio-audiorateerror-2" />

  <div className="error-signature">
    <span className="error-code-name">Audio.AudioRateError</span>
    <span className="error-code-message">File sample rate unsupported</span>
  </div>

  <strong>解决方案：</strong> 采样率设置为16KHz及以上。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  #### CosyVoice声音复刻音频文件为静音或非静音长度过短 <span id="b5f7b12fd0ela" /> <span id="silent-file-unsupported" /> <span id="723c061282ofd" /> <span id="430-audio-audiosilenterror" /> <span id="audio-audiosilenterror-2" />

  <div className="error-signature">
    <span className="error-code-name">Audio.AudioSilentError</span>
    <span className="error-code-message">Silent file unsupported.</span>
  </div>

  <strong>解决方案：</strong> 音频时长应尽量控制在 10\~15 秒之间，并包含至少一段超过 5 秒的连续语音。

  <strong>相关文档：</strong> [CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)

  ## 500 服务处理失败 <span id="http-500" /> <span id="500" />

  #### 模型服务处理过程中发生内部异常 <span id="500-cuda-error-message-0" /> <span id="cublas-status-alloc-failed" /> <span id="500-cuda-error" /> <span id="cuda-error" />

  <div className="error-signature">
    <span className="error-code-name">cuda\_error</span>
    <span className="error-code-message">CUBLAS\_STATUS\_ALLOC\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 请求涉及当前服务暂不支持的能力 <span id="500-not-implemented-message-1" /> <span id="unsupported-scalar-type-logits-data-type" /> <span id="500-not-implemented" /> <span id="not-implemented" />

  <div className="error-signature">
    <span className="error-code-name">not\_implemented</span>
    <span className="error-code-message">unsupported scalar type: 〈logits data type〉</span>
  </div>

  <strong>解决方案：</strong> 请参考模型文档调整请求。

  #### 模型服务处理过程中发生内部异常 <span id="500-internal-error-engine-message" /> <span id="traceback-most-recent-call-last-model-output-token-ids-tensor-is-not-on-cuda-unknown-samplingmode" /> <span id="bd2637cca0gx8" /> <span id="500-internalerror-internal-error" /> <span id="internalerror-internal-error" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">Traceback (most recent call last): … / model\_output token\_ids tensor is not on cuda / Unknown SamplingMode</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 内部错误 <span id="6a5edac3397ed" /> <span id="an-internal-error-has-occured-please-try-again-later-or-contact-service-support" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">An internal error has occured, please try again later or contact service support.</span>
  </div>

  <strong>解决方案：</strong>

  - 如果您使用[（Qwen-Omni）模型](https://help.aliyun.com/zh/model-studio/qwen-omni)，且所用接口要求流式输出，请设置 `stream=true`。
  - 如果您使用[CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)，则可能的原因是：

    - 音频文件不规范，比如声音本身有问题，有杂音或者声音忽高忽低。请参见[录音操作指南](/zh/model-studio/recording-guide)录音后重试。
    - 录音文件URL无法访问，请按照[CosyVoice声音复刻/设计API](/zh/model-studio/cosyvoice-clone-design-api)中的说明操作后重试。
    - 录音文件时长过长。尽量选择10\~15秒的录音。录音时请确保朗读连贯，并包含至少一段超过 5 秒的连续语音。

  #### 内部算法错误 <span id="070f11f6b8g7l" /> <span id="internal-server-error" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">Internal server error!</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### CosyVoice 声音复刻的录音文件预处理失败 <span id="3c38cea088hsh" /> <span id="audio-preprocess-server-error" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">audio preprocess server error</span>
  </div>

  使用[CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)：

  <strong>原因：</strong> 音频文件不规范，例如录音有杂音、音量忽高忽低或人声不清晰。

  <strong>解决方案：</strong>请参见[录音操作指南](https://help.aliyun.com/zh/model-studio/recording-guide)录音后重试。

  <strong className="error-next">原因：</strong> 录音文件的 URL 无法访问。

  <strong>解决方案：</strong>请按照[CosyVoice声音复刻/设计API](https://help.aliyun.com/zh/model-studio/cosyvoice-clone-design-api)中的说明操作后重试。

  <strong className="error-next">原因：</strong> 录音时长过长。

  <strong>解决方案：</strong>尽量选择10\~15秒的录音。录音时请确保朗读连贯，并包含至少一段超过 5 秒的连续语音。

  #### CosyVoice 复刻录音缺少有效人声或噪声过大 <span id="febd7a6a526lu" /> <span id="request-asr-failed" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">request asr failed</span>
  </div>

  <strong>原因：</strong>使用[CosyVoice声音复刻](https://help.aliyun.com/zh/model-studio/voice-replica-1)时，音频文件不规范，未包含有效人声或声音不清晰，杂音大。

  <strong>解决方案：</strong>请参见[录音操作指南](https://help.aliyun.com/zh/model-studio/recording-guide)录音后重试。

  #### 语音合成中使用的音色不存在 <span id="b4e2a1c7d9rcs" /> <span id="remote-cancelled-grpc-stream" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">Remote cancelled grpc stream.</span>
  </div>

  <strong>解决方案：</strong> 请检查`voice`参数，确保指定了正确的音色名称。可用音色请参见[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)。

  #### 内部错误 <span id="agent-message-500-internalerror-parsex" /> <span id="an-internal-error-has-occurred-please-try-again-later" />

  <div className="error-signature">
    <span className="error-code-name">InternalError/internal\_error</span>
    <span className="error-code-message">An internal error has occurred, please try again later.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 如果已获得 `biz_id`，请先用它[查询原任务状态](https://help.aliyun.com/zh/model-studio/parse/tasks)。若任务失败，请记录 `biz_id`、`request_id` 和报错时间，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)。

  #### 文件上传失败 <span id="db9bd442198tm" /> <span id="oss-upload-error" /> <span id="138a10424ew8f" /> <span id="500-internalerror-fileupload" /> <span id="internalerror-fileupload" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.FileUpload</span>
    <span className="error-code-message">oss upload error.</span>
  </div>

  <strong>解决方案：</strong> 请检查OSS配置和网络。

  #### 生成结果上传失败 <span id="06735d277azf7" /> <span id="failed-to-upload-result" /> <span id="2121a68cf3myr" /> <span id="500-internalerror-upload" /> <span id="internalerror-upload" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Upload</span>
    <span className="error-code-message">Failed to upload result.</span>
  </div>

  <strong>解决方案：</strong> 请检查存储配置或稍后重试。

  #### 服务异常 <span id="6f02ee53cc185" /> <span id="inference-internal-error" /> <span id="67efd50170pur" /> <span id="500-internalerror-algo" /> <span id="internalerror-algo" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">inference internal error.</span>
  </div>

  <strong>解决方案：</strong> 请先尝试重试，排除偶发情况。

  #### 模型生成的JSON数据不合法，无法正常发起工具调用 <span id="7701da53dex3y" /> <span id="expecting-delimiter-line-x-column-xxx-char-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Expecting ',' delimiter: line x column xxx (char xxx)</span>
  </div>

  <strong>解决方案：</strong> 检查工具定义中的参数名、类型和必填项，在提示词中明确每个参数的来源。收到工具调用请求后，先确认参数能解析为 JSON，再执行工具。参见[工具调用示例](https://help.aliyun.com/zh/model-studio/function-calling)。

  #### URL请求的响应头信息缺失`Content-Length`字段 <span id="1cdd8405c6l7m" /> <span id="missing-content-length-of-multimodal-url" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Missing Content-Length of multimodal url.</span>
  </div>

  <strong>解决方案：</strong> 如果问题无法解决，请尝试使用其他图片链接。

  <Accordion title="查看 Content-Length 字段">
    1. 打开浏览器（如Chrome或Firefox）。
    2. 打开开发者工具（通常按F12或右键选择“检查”）。
    3. 切换到Network标签。
    4. 将图片的URL输入到地址栏并访问。
    5. 找到对应的请求，查看Headers部分，在“响应头”（Response Headers）部分中查找Content-Length字段
  </Accordion>

  #### 模型服务底层服务器出现错误 <span id="954d7ba104zwb" /> <span id="an-error-occurred-in-model-serving-error-message-is-request-rejected-by-inference-engine" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">An error occurred in model serving, error message is: \[Request rejected by inference engine!]</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 算法运行时发生错误 <span id="207c14c28c7ws" /> <span id="an-internal-error-has-occured-during-algorithm-execution" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">An internal error has occured during algorithm execution.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 推理发生错误 <span id="e3af31c4beikv" /> <span id="inference-error-inference-error" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Inference error: Inference error.</span>
  </div>

  <strong>解决方案：</strong> 请检查输入的图片文件是否有损坏或检查人物图片的质量（需包含完整清晰的人脸）。

  #### 在使用Qwen-MT模型时，messages数组中包含了非 `user`角色的消息 <span id="2f8c7576afnj6" /> <span id="role-must-be-in-user-assistant" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Role must be in \[user, assistant]</span>
  </div>

  <strong>解决方案：</strong> 请确保messages数组中仅包含一个元素，且该元素必须是用户消息（User Message）。

  #### 图像或视频预处理出错 <span id="f8c84e45c65r1" /> <span id="embedding-pipeline-error-xxx" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Embedding\_pipeline\_Error: xxx</span>
  </div>

  <strong>解决方案：</strong> 请确认上传的图片或视频及请求代码符合要求后重试。

  #### 服务内部错误 <span id="a55b6c2005gf7" /> <span id="receive-batching-backend-response-failed" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Receive batching backend response failed!</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 使用Fun-Music模型时，服务超出并发限制 <span id="f0a4b1c5d2d5b" /> <span id="music-receive-batching-backend-response-failed" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">\[music]Receive batching backend response failed!</span>
  </div>

  <strong>解决方案：</strong> 请降低并发请求数量后重试。

  #### 使用Fun-Music模型时，系统内部未知异常 <span id="c3d7e4f8a5a8e" /> <span id="other-kinds-of-server-error" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">Other kinds of server error.</span>
  </div>

  <strong>解决方案：</strong> 建议提供请求ID给技术人员排查。

  #### 内部算法错误 <span id="9e36b3761e59v" /> <span id="an-internal-error-has-occured-during-execution-please-try-again-later-or-contact-service-support-algorithm-process-error-inference-error-an-internal-error-occurs-during-computation-please-try-this-model-later" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">An internal error has occured during execution, please try again later or contact service support. / algorithm process error. / inference error. / An internal error occurs during computation, please try this model later.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### messages 数组最后一位需为 User Message <span id="0e6937c788fpv" /> <span id="list-index-out-of-range" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Algo</span>
    <span className="error-code-message">list index out of range</span>
  </div>

  <strong>解决方案：</strong> 请调整`messages`数组的顺序，确保最后一个元素是 `{"role": "user", ...}`。

  #### 异步任务提交后，在3小时内未返回结果，导致超时 <span id="c5e29fcd28pep" /> <span id="an-internal-timeout-error-has-occured-during-execution-please-try-again-later-or-contact-service-support" /> <span id="1eb7e256d83v3" /> <span id="500-internalerror-timeout" /> <span id="internalerror-timeout" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Timeout</span>
    <span className="error-code-message">An internal timeout error has occured during execution, please try again later or contact service support.</span>
  </div>

  <strong>解决方案：</strong> 请检查任务执行情况，或联系技术支持。

  #### 服务端配置异常 <span id="internal-configuration-h3" /> <span id="internal-configuration-error" /> <span id="internal-configuration-h2" /> <span id="500-internalerror-configuration" /> <span id="internalerror-configuration" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.Configuration</span>
    <span className="error-code-message">Internal configuration error.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试，或联系技术支持。

  #### 内容审核服务暂时不可用 <span id="internal-data-inspection-h3" /> <span id="content-moderation-service-unavailable" /> <span id="internal-data-inspection-h2" /> <span id="500-internalerror-datainspection" /> <span id="internalerror-datainspection" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.DataInspection</span>
    <span className="error-code-message">Content moderation service unavailable.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 翻译处理失败 <span id="internal-translation-failed-h3" /> <span id="translation-failed" /> <span id="internal-translation-failed-h2" /> <span id="500-internalerror-translationfailed" /> <span id="internalerror-translationfailed" />

  <div className="error-signature">
    <span className="error-code-name">InternalError.TranslationFailed</span>
    <span className="error-code-message">Translation failed.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试；如仍失败，请检查输入内容或联系技术支持。

  #### 系统错误 <span id="3e50e0f48doim" /> <span id="an-system-error-has-occured-please-try-again-later" /> <span id="50347c2acaf8t" /> <span id="500-systemerror" /> <span id="systemerror" />

  <div className="error-signature">
    <span className="error-code-name">SystemError</span>
    <span className="error-code-message">An system error has occured, please try again later.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。若您使用[调用百炼应用](https://help.aliyun.com/zh/model-studio/spring-ai-alibaba-integrate-llm-application)，请参照示例代码或说明文档，查看是否代码编写有误，若依然无法确定问题，加入[Spring AI Alibaba官网](https://java2ai.com/?spm=4347728f.638c0b20.0.0.23f87982NTcSMy)最下方提供的DING群，联系开发人员进行定位。

  #### 模型服务调用失败 <span id="387f609641g32" /> <span id="failed-to-request-model-service" /> <span id="2a0b5c68fe7wl" /> <span id="500-modelservicefailed" /> <span id="modelservicefailed" />

  <div className="error-signature">
    <span className="error-code-name">ModelServiceFailed</span>
    <span className="error-code-message">Failed to request model service.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 请求超时或语音识别长时间未收到有效音频 <span id="response-time-out" /> <span id="request-timed-out-please-try-again-later-response-timeout-i-o-error-on-post-request-for-https-dashscope-aliyuncs-com-compatible-mode-v1-chat-completions-timeout" /> <span id="4b8a2c0eddbn6" /> <span id="500-requesttimeout" /> <span id="requesttimeout" />

  <div className="error-signature">
    <span className="error-code-name">RequestTimeOut</span>
    <span className="error-code-message">Request timed out, please try again later. / Response timeout! / I/O error on POST request for "<a href="https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions">[https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions](https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions)</a>": timeout</span>
  </div>

  <strong>原因：</strong>

  - 调用大模型时请求超时，超时报错时间为300秒。
  - 使用语音识别（Paraformer）时，长时间未向服务器发送音频或者长时间发送静音音频。
  - 调用图像生成或编辑模型时，因图片尺寸较大或处理复杂度较高，处理时间超出限制。

  <strong>解决方案：</strong>

  - 通过流式输出方式发起请求，具体操作请参见[流式输出](https://help.aliyun.com/zh/model-studio/stream)。
  - 将请求参数`heartbeat`设为`true`或及时结束识别任务。
  - 调用图像模型时，可尝试降低图片分辨率、简化编辑需求，或稍后重试。

  > 调用千问模型时，响应体中会将已生成的内容返回，不再报超时错误。详情请参见[文本生成](text-generation.md#11241147efwpm)。

  #### 使用Fun-Music模型时，内部执行超时 <span id="c7d1e8f2a9a2y" /> <span id="response-stream-timeout" /> <span id="b6c0d7e1f8z1x" /> <span id="500-responsetimeout" /> <span id="responsetimeout" />

  <div className="error-signature">
    <span className="error-code-name">ResponseTimeout</span>
    <span className="error-code-message">Response stream timeout</span>
  </div>

  <strong>解决方案：</strong> 建议进行重试调用。

  #### 插件调用失败 <span id="fd04ab20262zm" /> <span id="failed-to-invoke-plugin" /> <span id="798a834394yx9" /> <span id="500-invokepluginfailed" /> <span id="invokepluginfailed" />

  <div className="error-signature">
    <span className="error-code-name">InvokePluginFailed</span>
    <span className="error-code-message">Failed to invoke plugin.</span>
  </div>

  <strong>解决方案：</strong> 请检查插件配置和可用性。

  #### 应用流程处理失败 <span id="9fe3b91164ads" /> <span id="failed-to-proceed-application-request" /> <span id="ec69a32d2bkut" /> <span id="500-appprocessfailed" /> <span id="appprocessfailed" />

  <div className="error-signature">
    <span className="error-code-name">AppProcessFailed</span>
    <span className="error-code-message">Failed to proceed application request.</span>
  </div>

  <strong>解决方案：</strong> 请检查应用配置和流程节点。

  #### 调用改写prompt的大模型失败 <span id="260bd75c37rnk" /> <span id="failed-to-rewrite-content-for-prompt" /> <span id="8bd8508b625me" /> <span id="500-rewritefailed" /> <span id="rewritefailed" />

  <div className="error-signature">
    <span className="error-code-name">RewriteFailed</span>
    <span className="error-code-message">Failed to rewrite content for prompt.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 文档检索失败 <span id="51d8b6e392t7f" /> <span id="failed-to-retrieve-data-from-documents" /> <span id="24da98fcb7uil" /> <span id="500-retrivalfailed" /> <span id="retrivalfailed" />

  <div className="error-signature">
    <span className="error-code-name">RetrivalFailed</span>
    <span className="error-code-message">Failed to retrieve data from documents.</span>
  </div>

  <strong>解决方案：</strong> 在应用关联的知识库中用同一问题测试检索。如果检索失败，请检查文档是否导入成功、索引是否可用。如果能返回结果，请核对应用关联的知识库和检索条件。

  #### 文件上传失败 <span id="agent-error-500-11900001" /> <span id="11900001" />

  <div className="error-signature">
    <span className="error-code-name">11900001</span>
  </div>

  **适用范围：** Sandbox API

  #### 嵌入服务异常 <span id="agent-error-500-embedding-failed" /> <span id="embedding-failed" />

  <div className="error-signature">
    <span className="error-code-name">EMBEDDING\_FAILED</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 导入文档时，请先[查看原任务状态](https://help.aliyun.com/zh/model-studio/rag-api-get-sync-job-status)。查询类请求可按 [RAG API 重试策略](https://help.aliyun.com/zh/model-studio/rag-api-errors#h-ragapi-errors-retry)重试。若仍失败，请提供知识库 ID 和 `request_id`，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)。

  #### 处理引擎内部错误 <span id="agent-message-500-processingfailed-parsex" /> <span id="an-internal-error-occurred-in-the-processing-engine" /> <span id="agent-error-500-processingfailed" /> <span id="processingfailed" />

  <div className="error-signature">
    <span className="error-code-name">ProcessingFailed</span>
    <span className="error-code-message">An internal error occurred in the processing engine.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 如果已获得 `biz_id`，请先用它[查询原任务状态](https://help.aliyun.com/zh/model-studio/parse/tasks)。若任务失败，请记录 `biz_id`、`request_id` 和报错时间，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)。

  #### 处理超时 <span id="agent-message-500-processingtimeout-parsex" /> <span id="the-processing-timed-out" /> <span id="agent-error-500-processingtimeout" /> <span id="processingtimeout" />

  <div className="error-signature">
    <span className="error-code-name">ProcessingTimeout</span>
    <span className="error-code-message">The processing timed out.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 如果已获得 `biz_id`，请先用它[查询原任务状态](https://help.aliyun.com/zh/model-studio/parse/tasks)。若任务失败，请记录 `biz_id`、`request_id` 和报错时间，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)。

  #### 批量处理失败 <span id="agent-message-500-batchprocessingfailed-parsex" /> <span id="the-batch-processing-failed" /> <span id="agent-error-500-batchprocessingfailed" /> <span id="batchprocessingfailed" />

  <div className="error-signature">
    <span className="error-code-name">BatchProcessingFailed</span>
    <span className="error-code-message">The batch processing failed.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 核对[批量任务响应](https://help.aliyun.com/zh/model-studio/parse/parse-submit)中的 `data.biz_id_list`。用各子任务的 `biz_id` 查询结果，保留已成功的文件。对于未返回 `biz_id` 的文件，请根据该项的 `code` 和 `message` 排查后再单独提交。

  #### 写入客户 OSS 失败 <span id="agent-message-500-customerosswritefailed-parsex" /> <span id="failed-to-write-to-the-customer-oss" /> <span id="agent-error-500-customerosswritefailed" /> <span id="customerosswritefailed" />

  <div className="error-signature">
    <span className="error-code-name">CustomerOssWriteFailed</span>
    <span className="error-code-message">Failed to write to the customer OSS.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 按 [ParseX 接入 OSS 的要求](https://help.aliyun.com/zh/model-studio/parse/parse-x-oss-integration)核对目标 Bucket、存储路径和写入权限。修复后，请保留原任务 ID，联系技术支持确认能否重新写入结果。

  #### 网络资源目前处于饱和状态，暂时无法处理您的请求 <span id="system_limit" /> <span id="too-many-requests-your-requests-are-being-throttled-due-to-system-capacity-limits-please-try-again-later" /> <span id="16863964ceyeb" /> <span id="500-503-serviceunavailable" /> <span id="http-500-503" /> <span id="serviceunavailable" />

  <div className="error-signature">
    <span className="error-code-name">ServiceUnavailable</span>
    <span className="error-code-message">Too many requests. Your requests are being throttled due to system capacity limits. Please try again later.</span>
  </div>

  <strong>解决方案：</strong> 请稍后再进行尝试。

  ## 502 上游服务异常 <span id="http-502" /> <span id="502" />

  #### 内容安全检查服务暂时不可用或处理失败 <span id="502-internal-error-data-inspection-message-17" /> <span id="output-inspection-service-unavailable-output-inspection-failed" /> <span id="502-internal-error-data-inspection" /> <span id="internal-error-data-inspection" />

  <div className="error-signature">
    <span className="error-code-name">internal\_error.data\_inspection</span>
    <span className="error-code-message">Output inspection service unavailable. / Output inspection failed.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 数据源连接失败 <span id="agent-error-502-sync-source-unreachable" /> <span id="sync-source-unreachable" />

  <div className="error-signature">
    <span className="error-code-name">SYNC\_SOURCE\_UNREACHABLE</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** 检查数据源的连接地址和授权是否仍有效。修复连接后，先[查看原同步任务状态](https://help.aliyun.com/zh/model-studio/rag-api-get-sync-job-status)，确认哪些文档尚未同步，再补交这些文档。

  ## 503 服务不可用 <span id="http-503" /> <span id="503" />

  #### 模型服务正在更新、扩容或暂时无法接收新请求 <span id="503-service-unavailable-shutdown" /> <span id="server-is-shutting-down" /> <span id="503-serviceunavailable" /> <span id="serviceunavailable-service-unavailable" />

  <div className="error-signature">
    <span className="error-code-name">ServiceUnavailable/service\_unavailable</span>
    <span className="error-code-message">Server is shutting down</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 网络资源目前处于饱和状态，暂时无法处理您的请求 <span id="503-system-limit" /> <span id="too-many-requests-your-requests-are-being-throttled-due-to-system-capacity-limits-please-try-again-later-2" />

  <div className="error-signature">
    <span className="error-code-name">ServiceUnavailable/service\_unavailable</span>
    <span className="error-code-message">Too many requests. Your requests are being throttled due to system capacity limits. Please try again later.</span>
  </div>

  <strong>解决方案：</strong> 请稍后再进行尝试。

  #### 模型暂时无法提供服务 <span id="0f85dfe140sfm" /> <span id="model-is-unavailable-please-try-again-later" /> <span id="6ed2afd626wdv" /> <span id="503-modelunavailable" /> <span id="modelunavailable" />

  <div className="error-signature">
    <span className="error-code-name">ModelUnavailable</span>
    <span className="error-code-message">Model is unavailable, please try again later.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 服务配额耗尽 <span id="agent-message-503-servicequotaexhausted-parsex" /> <span id="the-service-quota-is-exhausted" /> <span id="agent-error-503-servicequotaexhausted" /> <span id="servicequotaexhausted" />

  <div className="error-signature">
    <span className="error-code-name">ServiceQuotaExhausted</span>
    <span className="error-code-message">The service quota is exhausted.</span>
  </div>

  **适用范围：** ParseX API

  **处理建议：** 记录使用的 ParseX 接口、报错时间和 `request_id`，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)确认哪项服务配额已用尽。

  #### 云安全服务异常 <span id="agent-error-503-12000093" /> <span id="12000093" />

  <div className="error-signature">
    <span className="error-code-name">12000093</span>
  </div>

  **适用范围：** Security API

  **处理建议：** 对应能力暂时不可用，稍后重试。

  #### 告警查询失败 <span id="agent-error-503-12000094" /> <span id="12000094" />

  <div className="error-signature">
    <span className="error-code-name">12000094</span>
  </div>

  **适用范围：** Security API

  **处理建议：** 稍后重试。

  ## 504 网关超时 <span id="http-504" /> <span id="504" />

  #### 等待内容安全检查超过客户端配置的超时时间 <span id="504-timeout-data-inspection-message-19" /> <span id="output-inspection-timed-out" /> <span id="504-timeout-data-inspection" /> <span id="timeout-data-inspection" />

  <div className="error-signature">
    <span className="error-code-name">timeout.data\_inspection</span>
    <span className="error-code-message">Output inspection timed out.</span>
  </div>

  <strong>解决方案：</strong> 请稍后重试。

  #### 服务端下载 `fileUrl` 指向的输入文件超时 <span id="gateway-timeout-input-download-h3" /> <span id="input-file-download-timed-out" /> <span id="gateway-timeout-input-download-h2" /> <span id="504-gatewaytimeout-inputdownload" /> <span id="gatewaytimeout-inputdownload" />

  <div className="error-signature">
    <span className="error-code-name">GatewayTimeout.InputDownload</span>
    <span className="error-code-message">Input file download timed out.</span>
  </div>

  <strong>解决方案：</strong> 请检查 URL 可访问性、文件大小及所在服务的网络状况，或改用更稳定的下载地址后重试。

  #### 检索超时 <span id="agent-error-504-retrieval-timeout" /> <span id="retrieval-timeout" />

  <div className="error-signature">
    <span className="error-code-name">RETRIEVAL\_TIMEOUT</span>
  </div>

  **适用范围：** RAG API

  **处理建议：** [单库检索](https://help.aliyun.com/zh/model-studio/rag-api-retrieve#kb-in-rerank_top_n)时，可先调小 `rerank_top_n`，并检查重排模型的响应时间。按 [RAG API 重试策略](https://help.aliyun.com/zh/model-studio/rag-api-errors#h-ragapi-errors-retry)，504 超时最多重试 2 次。若仍超时，请提供知识库 ID 和 `request_id`，[提交工单](https://smartservice.console.aliyun.com/service/create-ticket)。

  ## SDK、连接与其他错误 <span id="http-status-unspecified" />

  以下按 SDK 异常、连接问题及其他调用场景列出错误信息。请匹配完整错误信息，并按对应条目排查；WebSocket 关闭码与 HTTP 状态码是不同的标识。

  #### 本地网络问题，通常是因为开启了代理 <span id="5c18c53576jsp" /> <span id="connection-error" /> <span id="4fbf7d70ffjab" /> <span id="apiconnectionerror-客户端网络异常-服务端未返回状态码" />

  <div className="error-signature">
    <span className="error-code-name">APIConnectionError（客户端网络异常，服务端未返回状态码）</span>
    <span className="error-code-message">Connection error.</span>
  </div>

  <strong>解决方案：</strong> 请关闭或者重启代理。

  #### 客户端超时设置过短或网络波动可能导致请求中断 <span id="operation-canceled-connection-reset" /> <span id="the-operation-was-canceled-connection-reset" />

  <div className="error-signature">
    <span className="error-code-name">APIConnectionError（客户端网络异常，服务端未返回状态码）</span>
    <span className="error-code-message">The operation was canceled. / Connection reset</span>
  </div>

  <strong>原因：</strong> 客户端设置的超时时间过短或网络波动，可能导致请求被取消（如 `The operation was canceled`）或连接重置（如 `Connection reset`）。

  <strong>解决方案：</strong>

  - 适当放宽客户端超时配置（如调整至 50 秒以上）。
  - 使用 `curl` 命令测试网络连通性，以排除本地网络问题。

  #### 使用DashScope SDK 时未提供API Key <span id="4b998b64d8vhc" /> <span id="error-authenticationerror-no-api-key-provided-you-can-set-by-dashscope-api-key-your-api-key-in-code-or-you-can-set-it-via-environment-variable-dashscope-api-key-your-api-key" /> <span id="5f63cd02d0ygl" /> <span id="sdk-报错" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">error.AuthenticationError: No api key provided. You can set by dashscope.api\_key = your\_api\_key in code, or you can set it via environment variable DASHSCOPE\_API\_KEY= your\_api\_key.</span>
  </div>

  <strong>解决方案：</strong> 具体配置API Key的方法，请参见[配置API Key到环境变量](https://help.aliyun.com/zh/model-studio/configure-api-key-through-environment-variables)。

  #### 使用 OpenAI SDK 时未传入 API Key <span id="df212e38aaq4v" /> <span id="openai-openaierror-the-api-key-client-option-must-be-set-either-by-passing-api-key-to-the-client-or-by-setting-the-openai-api-key-environment-variable" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">openai.OpenAIError: The api\_key client option must be set either by passing api\_key to the client or by setting the OPENAI\_API\_KEY environment variable</span>
  </div>

  <strong>解决方案：</strong>

  - <strong>通过环境变量传入 API Key 来源（推荐）</strong>

    将`DASHSCOPE_API_KEY`设为环境变量（参见[配置API Key到环境变量](/zh/model-studio/configure-api-key-through-environment-variables)），初始化`client`时，通过`os.getenv`读取：

    `client = OpenAI(api_key=os.getenv("DASHSCOPE_API_KEY"),...)`
  - <strong>明文传入 API Key（仅限测试）</strong>

    直接将 API Key 传入`api_key`参数：

    `client = OpenAI(api_key="sk-...", ...)`

    <strong>注意：</strong>此方法存在安全风险，请勿用于生产环境。

  #### `raise_for_status()` 针对 HTTP 错误响应抛出 `HTTPError` <span id="a54eec659cape" /> <span id="bad-request-for-url-xxx" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">Bad Request for url:xxx</span>
  </div>

  <strong>原因：</strong> 使用 Python Requests 库时，`response.raise_for_status()` 会针对 HTTP 错误响应抛出 `HTTPError`；异常仍保留 `response`，不会丢失服务端响应正文。

  <strong>解决方案：</strong> 捕获 `HTTPError` 后，可从原 `response` 或异常的 `response` 读取 `status_code` 和 `text`。确认正文可解析为 JSON 后，再使用 `response.json()` 读取结构化错误信息。连接失败、超时等未取得 HTTP 响应的传输异常应单独处理，不能假定其具有可读取的服务端正文。

  #### 实时语音合成使用的 DashScope SDK 版本过低 <span id="edb73511edpg7" /> <span id="cannot-resolve-symbol-ttsv2" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">Cannot resolve symbol 'ttsv2'</span>
  </div>

  <strong>原因：</strong> 若您使用[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)，出现该问题的原因是DashScope SDK版本过低。

  <strong>解决方案：</strong> 请[安装最新版 DashScope SDK](https://help.aliyun.com/zh/model-studio/install-sdk)。

  #### 环境变量配置没有生效 <span id="ab657028da885" /> <span id="noapikeyexception-can-not-find-api-key" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">NoApiKeyException: Can not find api-key.</span>
  </div>

  <strong>解决方案：</strong> 您可以重启客户端或IDE后重试。更多情况请参考[常见问题](https://help.aliyun.com/zh/model-studio/configure-api-key-through-environment-variables)。

  #### 本地网络环境存在异常 <span id="e986475cfddz0" /> <span id="connectexception-failed-to-connect-to-dashscope-aliyuncs-com" /> <span id="198e64a46ffuw" /> <span id="networkerror" />

  <div className="error-signature">
    <span className="error-code-name">NetworkError</span>
    <span className="error-code-message">ConnectException: Failed to connect to dashscope.aliyuncs.com</span>
  </div>

  <strong>解决方案：</strong> 请检查本地网络，例如因证书问题导致无法访问 HTTPS，防火墙设置有误等情况。建议您更换网络环境或服务器进行测试。

  #### 实时语音合成未发送待合成文本 <span id="22f1d818d4oc4" /> <span id="inputrequiredexception-parameter-invalid-text-is-null" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">InputRequiredException: Parameter invalid: text is null</span>
  </div>

  <strong>原因：</strong>使用[实时语音合成（Qwen-Audio-TTS/CosyVoice）](https://help.aliyun.com/zh/model-studio/cosyvoice-large-model-for-speech-synthesis)时未发送待合成文本。

  <strong>解决方案：</strong>调用语音合成接口时为 `text` 参数赋值。

  #### 当前使用的DashScope SDK版本过低 <span id="79e0084c4fvqj" /> <span id="multimodalconversation-call-missing-1-required-positional-argument-messages" />

  <div className="error-signature">
    <span className="error-code-name">SDK 报错</span>
    <span className="error-code-message">MultiModalConversation.call() missing 1 required positional argument: 'messages'</span>
  </div>

  <strong>解决方案：</strong>请[安装最新版 DashScope SDK](https://help.aliyun.com/zh/model-studio/install-sdk)。

  #### 在单个 Batch 任务中，所有请求都必须选用同一个模型 <span id="bbd5cd7d62gts" /> <span id="the-model-xxx-for-this-request-does-not-match-the-rest-of-the-batch-each-batch-must-contain-requests-for-a-single-model" /> <span id="9eaf6d38bdirx" /> <span id="mismatched-model" />

  <div className="error-signature">
    <span className="error-code-name">mismatched\_model</span>
    <span className="error-code-message">The model 'xxx' for this request does not match the rest of the batch. Each batch must contain requests for a single model.</span>
  </div>

  <strong>解决方案：</strong> 请根据[OpenAI兼容-Batch（文件输入）](https://help.aliyun.com/zh/model-studio/batch-interfaces-compatible-with-openai)检查您的输入文件。

  #### 在单个 Batch 任务中，每条请求的 ID 必须唯一 <span id="b39aecf7a5lbm" /> <span id="the-custom-id-xxx-for-this-request-is-a-duplicate-of-another-request-the-custom-id-parameter-must-be-unique-for-each-request-in-a-batch" /> <span id="2918776353rep" /> <span id="duplicate-custom-id" />

  <div className="error-signature">
    <span className="error-code-name">duplicate\_custom\_id</span>
    <span className="error-code-message">The custom\_id 'xxx' for this request is a duplicate of another request. The custom\_id parameter must be unique for each request in a batch.</span>
  </div>

  <strong>解决方案：</strong> 请根据[OpenAI兼容-Batch（文件输入）](https://help.aliyun.com/zh/model-studio/batch-interfaces-compatible-with-openai)检查您的输入文件，确保所有请求 ID 不重复。

  #### 存储空间已满或接近满额，文件上传失败 <span id="2cf16e9641hvy" /> <span id="upload-file-capacity-exceed-limit-upload-file-number-exceed-limit" />

  <div className="error-signature">
    <span className="error-code-message">Upload file capacity exceed limit. / Upload file number exceed limit.</span>
  </div>

  <strong>原因：</strong> 上传文件失败，当前阿里云账号下的阿里云百炼存储空间已满或接近满额。

  <strong>解决方案：</strong> 先用 [Files 接口](https://help.aliyun.com/zh/model-studio/openai-file-interface)列出已有文件。报错含 `capacity` 时，检查文件总大小是否达到 100 GB。含 `number` 时，检查文件数量是否达到 10000 个。确认文件没有被任务引用且不再需要后，再清理文件。

  #### 使用语音识别的WebSocket API，发送给服务端的JSON格式有误 <span id="443ca522a8yxs" /> <span id="invalid-payload-data" /> <span id="48dfed8a3buwo" /> <span id="websocket-报错" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">Invalid payload data</span>
  </div>

  <strong>解决方案：</strong>

  1. 检查发送`run-task`指令时，`payload`中是否有“`"input": {}`”，若无，请添加。
  2. 确认在最终是否发送了完整的`finish-task`指令，且遵循其格式说明。请勿发送自创内容（如`{ "input": { "end_of_stream": true } }`）。

  #### Paraformer 流式识别返回的结果过大 <span id="1692216a0fq74" /> <span id="the-decoded-text-message-was-too-big-for-the-output-buffer-and-the-endpoint-does-not-support-partial-messages" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">The decoded text message was too big for the output buffer and the endpoint does not support partial messages</span>
  </div>

  <strong>原因：</strong> 使用语音识别（Paraformer）的流式语音识别时，服务返回的识别结果数据量过大。

  <strong>解决方案：</strong> 请分段发送待识别音频，建议每次发送的音频时长约为100毫秒，数据大小保持在1KB至16KB之间。

  #### CosyVoice 语音合成无法在 5 秒内建立 WebSocket 连接 <span id="2bbffc7566y0r" /> <span id="timeouterror-websocket-connection-could-not-established-within-5s-please-check-your-network-connection-firewall-settings-or-server-status" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">TimeoutError: websocket connection could not established within 5s. Please check your network connection, firewall settings, or server status.</span>
  </div>

  <strong>解决方案：</strong> 请检查本地网络、防火墙设置，或更换网络环境或服务器进行测试。

  #### CosyVoice声音复刻时，上传的音频格式不符合模型要求 <span id="08d730e5b0yv5" /> <span id="unsupported-audio-format-xxx" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">unsupported audio format:xxx</span>
  </div>

  <strong>解决方案：</strong> 音频格式需为 WAV（16bit）、MP3 或 M4A。请注意，不能仅凭文件后缀名判断格式，建议通过工具（如ffprobe、mediainfo）或命令（如Linux/macOS的file命令）确认音频文件的实际编码格式。

  #### CosyVoice声音复刻音频文件格式可能不符合要求 <span id="16acd1c2c222f" /> <span id="internal-unknown-error" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">internal unknown error</span>
  </div>

  <strong>解决方案：</strong> 音频格式需为 WAV（16bit）、MP3 或 M4A。建议通过工具（如ffprobe、mediainfo）或命令确认音频文件的实际编码格式。

  #### Paraformer 录音文件识别请求的参数拼写有误 <span id="76b1c23355kt1" /> <span id="invalid-backend-response-received-missing-status-name" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">Invalid backend response received (missing status name)</span>
  </div>

  <strong>原因：</strong> 使用语音识别（Paraformer）的录音文件识别的RESTful API时，请求参数拼写有误。

  <strong>解决方案：</strong> 请参照API文档检查代码。

  #### 未检测到有效语音 <span id="19b94c72fajam" /> <span id="no-input-audio-error" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">NO\_INPUT\_AUDIO\_ERROR</span>
  </div>

  <strong>解决方案：</strong> 若您使用语音识别（Paraformer）实时语音识别，请通过如下方式排查：

  1. 检查是否有音频输入。
  2. 检查音频格式是否正确（支持pcm、wav、mp3、opus、speex、aac、amr等）。

  #### Paraformer 未检测到有效语音 <span id="6e02fbcd28lzd" /> <span id="success-with-no-valid-fragment" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">SUCCESS\_WITH\_NO\_VALID\_FRAGMENT</span>
  </div>

  <strong>原因：</strong> 若您使用语音识别（Paraformer）录音文件识别，识别结果查询接口调用成功，但是VAD模块未检测到有效语音。

  <strong>解决方案：</strong> 请排查录音文件是否包含有效语音，如果都是无效语音（例如纯静音），则没有识别结果是正常现象。

  #### Paraformer 返回的识别结果为空 <span id="bd1d8d669ewjz" /> <span id="asr-response-have-no-words" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">ASR\_RESPONSE\_HAVE\_NO\_WORDS</span>
  </div>

  <strong>原因：</strong> 若您使用语音识别（Paraformer）录音文件识别，识别结果查询接口调用成功，但是最终识别结果为空。

  <strong>解决方案：</strong> 请排查录音文件是否包含有效语音，或有效语音是否都是语气词且开启了顺滑参数`disfluency_removal_enabled`，导致语气词被过滤。

  #### Paraformer 录音文件识别时，待识别文件下载失败 <span id="a96126552cz69" /> <span id="file-download-failed-2-2" /> <span id="file-download-failed-2" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_DOWNLOAD\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请检查录音文件路径是否正确，以及是否可以通过外网访问和下载。

  #### Paraformer 录音文件识别时，文件格式错误 <span id="1e4ec7dd191q9" /> <span id="file-check-failed" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_CHECK\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请检查录音文件是否是单轨/双轨的WAV格式或MP3格式。

  #### Paraformer 录音文件识别时，待识别文件过大 <span id="072211a7080gh" /> <span id="file-too-large-2" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_TOO\_LARGE</span>
  </div>

  <strong>解决方案：</strong> 请检查录音文件大小是否超过2GB，超过则需您对录音文件分段。

  #### Paraformer 录音文件识别时，待识别文件归一化失败 <span id="a4be7d4fb8fwg" /> <span id="file-normalize-failed" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_NORMALIZE\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请检查录音文件是否有损坏，是否可以正常播放。

  #### Paraformer 录音文件识别时，文件解析失败 <span id="25e758c3d5fb7" /> <span id="file-parse-failed" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_PARSE\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请检查录音文件是否有损坏，是否可以正常播放。

  #### Paraformer 录音文件识别时，MKV 解析失败 <span id="287746c3f5l7x" /> <span id="mkv-parse-failed" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">MKV\_PARSE\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请检查录音文件是否损坏，是否可以正常播放。

  #### Paraformer 录音文件识别任务已过期 <span id="19063d730ebu4" /> <span id="file-trans-task-expired" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_TRANS\_TASK\_EXPIRED</span>
  </div>

  <strong>解决方案：</strong> TaskId不存在，或者已过期。请重新提交任务。

  #### Paraformer 录音文件识别时，请求参数 `file_link` 无效 <span id="e2e32b45a4mtw" /> <span id="request-invalid-file-url-value" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">REQUEST\_INVALID\_FILE\_URL\_VALUE</span>
  </div>

  <strong>解决方案：</strong> 请确认`file_url`参数格式是否正确。

  #### Paraformer 录音文件识别时，`Content-Length`检查失败 <span id="19a3ccaec9rxq" /> <span id="content-length-check-failed" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">CONTENT\_LENGTH\_CHECK\_FAILED</span>
  </div>

  <strong>解决方案：</strong> 请检查下载待识别录音文件时，HTTP response中的`content-length`与文件实际大小是否一致。

  #### Paraformer 录音文件识别时，需要下载的文件不存在 <span id="e574897b87w7i" /> <span id="file-404-not-found" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_404\_NOT\_FOUND</span>
  </div>

  <strong>解决方案：</strong> 请检查文件URL是否正确。

  #### Paraformer 无权下载待识别的录音 <span id="d82f1a72f2dok" /> <span id="file-403-forbidden" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_403\_FORBIDDEN</span>
  </div>

  <strong>原因：</strong> 若您使用语音识别（Paraformer）录音文件识别，没有权限下载待识别录音。

  <strong>解决方案：</strong> 请检查文件访问权限。

  #### 录音文件所在的服务不可用 <span id="1d050b1f621sg" /> <span id="file-server-error" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">FILE\_SERVER\_ERROR</span>
  </div>

  <strong>原因：</strong> 若您使用语音识别（Paraformer）录音文件识别，请求的文件所在的服务不可用。

  <strong>解决方案：</strong> 请稍后重试或检查文件服务器状态。

  #### Paraformer 录音文件时长超过 12 小时 <span id="7413b323103ja" /> <span id="audio-duration-too-long" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">AUDIO\_DURATION\_TOO\_LONG</span>
  </div>

  <strong>原因：</strong> 若您使用语音识别（Paraformer）录音文件识别，请求的文件时长超过12小时。

  <strong>解决方案：</strong> 建议将音频进行切分，分多次提交识别任务。可使用FFmpeg等工具切分。

  #### Paraformer 无法读取音频文件信息 <span id="787cf9e8f26pr" /> <span id="decode-error" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">DECODE\_ERROR</span>
  </div>

  <strong>原因：</strong> 若您使用语音识别（Paraformer）录音文件识别，检测音频文件信息失败。

  <strong>解决方案：</strong> 请确认文件下载链接中文件为支持的音频格式。

  #### `qwen-tts-vc-realtime-2025-08-20` 不支持默认音色 <span id="fb8f998860y0r" /> <span id="client-error-qwen-tts-engine-return-error-code-411" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">CLIENT\_ERROR-\[qwen-tts:]Engine return error code: 411</span>
  </div>

  <strong>原因：</strong> 在进行Qwen-TTS实时语音合成时，选用的模型是`qwen-tts-vc-realtime-2025-08-20`，但音色是默认音色。该模型仅支持复刻音色。

  <strong>解决方案：</strong> 请使用通过声音复刻生成的音色，而非默认音色。

  #### 使用语音识别（Paraformer）时，待识别音频无效 <span id="f0fed5b7b4nue" /> <span id="no-valid-audio-error" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">NO\_VALID\_AUDIO\_ERROR</span>
  </div>

  <strong>解决方案：</strong> 请检查音频格式、采样率等是否满足要求。

  #### CosyVoice WebSocket 指令缺少 `input` 或 `input.text` <span id="c73ad195bbx3a" /> <span id="invalidparameter-task-can-not-be-null" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">InvalidParameter: task can not be null</span>
  </div>

  <strong>原因：</strong>使用CosyVoice语音合成WebSocket API时，run-task 指令或 finish-task 指令的 payload 中缺少 input 字段，或 continue-task 指令中缺少 input.text 字段。

  <strong>解决方案：</strong>

  1. 检查 run-task 指令：确保 payload 中包含 `"input": {}`（空对象），不可省略 input 字段。
  2. 检查 continue-task 指令：确保 payload.input 中包含 text 字段，且 text 不为空字符串。
  3. 检查 finish-task 指令：确保 payload 中包含 `"input": {}`。

  #### 实时模型名称有误或模型服务尚未开通 <span id="ws-close-1007-model-not-found" /> <span id="close-code-1007-model-not-found" />

  <div className="error-signature">
    <span className="error-code-name">WebSocket 报错</span>
    <span className="error-code-message">close code 1007 Model not found</span>
  </div>

  <strong>原因：</strong>通过 WebSocket 协议调用实时模型（如 Qwen3-Omni-Flash-Realtime）时，请求中的模型名称错误，或该模型服务尚未开通。服务端以 `close code 1007` 关闭连接，reason 为 `Model not found`。

  <strong>解决方案：</strong>

  - 请对照[模型列表](https://help.aliyun.com/zh/model-studio/models)中的模型名称，检查您输入的模型名称（参数 `model` 的取值）是否正确。实时模型的名称含 `-realtime` 等后缀，不可省略或改写。
  - 请前往[模型广场](https://bailian.console.aliyun.com/model/market)确认该模型服务是否已开通；未开通时请先开通再重试。

  #### Base URL 拼写错误或网络问题 <span id="f2a3b4c5d6e7u" /> <span id="connection-error-2" /> <span id="e1f2a3b4c5d6t" /> <span id="coding-plan" />

  <div className="error-signature">
    <span className="error-code-name">Coding Plan</span>
    <span className="error-code-message">Connection error</span>
  </div>

  <strong>解决方案：</strong> 检查 Base URL 域名拼写及网络连接。

  #### 每 5 小时请求额度已用完 <span id="c5d6e7f8a9b0x" /> <span id="hour-allocated-quota-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">Coding Plan</span>
    <span className="error-code-message">hour allocated quota exceeded</span>
  </div>

  <strong>解决方案：</strong> 等待 5 小时后额度自动恢复。

  #### 每周请求额度已用完 <span id="f8a9b0c1d2e3a" /> <span id="week-allocated-quota-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">Coding Plan</span>
    <span className="error-code-message">week allocated quota exceeded</span>
  </div>

  <strong>解决方案：</strong> 等待至每周一 00:00:00（UTC+8）额度重置。

  #### 每月请求额度已用完 <span id="c1d2e3f4a5b6d" /> <span id="month-allocated-quota-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">Coding Plan</span>
    <span className="error-code-message">month allocated quota exceeded</span>
  </div>

  <strong>解决方案：</strong> 等待至订阅月对应日 00:00:00（UTC+8）额度重置。

  #### 当前并发请求数超出平台动态分配的上限 <span id="f4a5b6c7d8e9g" /> <span id="concurrency-allocated-quota-exceeded" />

  <div className="error-signature">
    <span className="error-code-name">Coding Plan</span>
    <span className="error-code-message">concurrency allocated quota exceeded</span>
  </div>

  <strong>解决方案：</strong> 等待片刻后重试即可。平台会根据整体资源负载动态调整并发上限，高峰时段可能触发此限制。

  #### Coding Plan 因短时间内资源消耗较高触发临时限流 <span id="c7d8e9f0a1b2j" /> <span id="usage-allocated-quota-exceeded-please-try-again-later" />

  <div className="error-signature">
    <span className="error-code-name">Coding Plan</span>
    <span className="error-code-message">usage allocated quota exceeded. please try again later.</span>
  </div>

  <strong>原因：</strong> Coding Plan 除调用次数限制外，还会对短时间内的资源消耗进行综合评估。当系统检测到短时间内资源消耗较高时，会触发临时限流。

  <strong>解决方案：</strong> 通常等待一小时后即可恢复。建议将大型任务拆分为多个小任务，分时段提交。

  ## HappyShrimp <span id="happyshrimp-errors" /> <span id="happyshrimp-音乐生成" />

  创建音乐生成任务失败时，查看响应中的 `code` 和 `message`。查询任务时，即使 HTTP 状态码为 `200`，也需检查 `output.task_status`。若为 `FAILED`，请查看 `output.code` 和 `output.message`。

  #### 请求参数或输入素材不符合要求 <span id="happyshrimp-invalid-parameter" />

  <div className="error-signature">
    <span className="error-code-name">InvalidParameter</span>
  </div>

  <strong>原因：</strong> 参考音频的格式、大小或时长不符合限制，音频地址无法访问，或要求生成的时长超出 10 秒～10 分钟范围。

  <strong>解决方案：</strong> 核对参数和素材后重新提交；若指定了超出范围的时长，请将期望时长调整到支持范围内。

  #### 提示词、歌词或参考音频未通过安全审核 <span id="happyshrimp-data-inspection-failed" />

  <div className="error-signature">
    <span className="error-code-name">DataInspectionFailed</span>
  </div>

  <strong>原因：</strong> 输入内容可能存在内容安全或版权风险。

  <strong>解决方案：</strong> 根据错误信息调整提示词、歌词或更换参考音频后重新提交。若认为判定有误，请提供请求 ID（如有任务 ID，请一并提供）联系服务支持。

  #### 服务处理或音乐生成过程中发生异常 <span id="happyshrimp-internal-error" />

  <div className="error-signature">
    <span className="error-code-name">InternalError</span>
  </div>

  <strong>解决方案：</strong> 稍后重试；若持续失败，请提供任务 ID 和请求 ID 联系服务支持。

  ## Agent API 响应与重试 <span id="agent-error-reference" />

  - **Managed Agents API：** 业务错误返回 `type`、`error.code`、`error.message`、`request_id`，`request_id` 与响应头 `x-request-id` 一致；鉴权与工作空间路由错误由网关返回扁平的 `request_id`、`code`、`message`。使用 `request_id` 定位请求。
  - **Sandbox API：** 错误响应包含 `code`、`message`、`requestID`。兼容 E2B 协议的接口错误结构贴近 E2B 原生定义，参见 [E2B 官方文档](https://docs.e2b.dev/api-reference)。
  - **RAG API：** 统一响应包含 `error.code`、`error.message`、`error.param`、`request_id`。每个响应都带 `request_id`，联系支持时附上该 ID。重试按下表执行。
  - **ParseX API：** 错误响应中的 `request_id`、`code`、`message` 均为 `string`，请求 ID 可用于定位失败请求。
  - **Security API：** 业务错误返回 `type`、`error.code`、`error.message`、`request_id`，`request_id` 与响应头 `x-request-id` 一致；鉴权与工作空间路由错误由网关返回扁平的 `request_id`、`code`、`message`。使用 `request_id` 定位请求。
  - **Flow Agent API：** 两类接口的错误响应约定和 HTTP 状态说明见 [Flow Agent API 错误码](https://help.aliyun.com/zh/model-studio/flow-agent-api-errors)。
  - **Memory API：** HTTP 状态、错误响应示例及重试策略见 [Memory API 错误码](https://help.aliyun.com/zh/model-studio/memory/errors)。

  **RAG API 重试策略：** HTTP 504 最多重试 2 次，其他 5xx 最多重试 3 次，具体间隔见下表。

| 错误类型      | 是否重试 | 间隔与上限                             |
| --------- | ---- | --------------------------------- |
| 4xx（限流除外） | 否    | —                                 |
| 429 限流    | 是    | 按 `Retry-After` 头，或 1s/2s/4s 指数退避 |
| 504 超时    | 是    | 直接重试，最多 2 次                       |
| 其他 5xx    | 是    | 1s/2s/4s，最多 3 次                   |

  #### Sandbox API 响应示例 <span id="sandbox-error-response-example" />

  以下为 Sandbox API 的错误响应示例：

  ```json
  {
    "code": 100004,
    "message": "参数缺失",
    "requestID": "request-id"
  }
  ```
</div>
