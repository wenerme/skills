---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://platform.minimaxi.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

# 对话补全

> 通过兼容 OpenAI Chat Completions API 的接口调用 MiniMax 模型生成回复，支持流式与非流式。



## OpenAPI

````yaml api-reference/text/api/openapi-chat-openai.json POST /v1/chat/completions
openapi: 3.1.0
info:
  title: MiniMax Text API OpenAI
  description: MiniMax 文本生成 API，支持对话补全与流式输出。
  license:
    name: MIT
  version: 1.0.0
servers:
  - url: https://api.minimax.cn
security:
  - bearerAuth: []
paths:
  /v1/chat/completions:
    post:
      tags:
        - Text Generation
      summary: Text Generation OpenAI
      operationId: chatCompletionOpenAI
      parameters:
        - name: Content-Type
          in: header
          required: true
          description: 请求体的媒介类型，请设置为 `application/json`，确保请求数据的格式为 JSON
          schema:
            type: string
            enum:
              - application/json
            default: application/json
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ChatCompletionReq'
            examples:
              深度思考:
                value:
                  model: MiniMax-M4
                  thinking:
                    type: adaptive
                  messages:
                    - role: user
                      content: 9.11 和 9.9 哪个更大？
                  max_completion_tokens: 500
                  reasoning_effort: max
              图片理解:
                value:
                  model: MiniMax-M4
                  thinking:
                    type: adaptive
                  messages:
                    - role: user
                      content:
                        - type: text
                          text: 这张图片的内容是什么？
                        - type: image_url
                          image_url:
                            url: >-
                              https://filecdn.minimax.chat/public/fe9d04da-f60e-444d-a2e0-18ae743add33.jpeg
                  max_completion_tokens: 500
                  reasoning_effort: max
              视频理解:
                value:
                  model: MiniMax-M4
                  thinking:
                    type: adaptive
                  messages:
                    - role: user
                      content:
                        - type: text
                          text: 这个视频里发生了什么？
                        - type: video_url
                          video_url:
                            url: >-
                              https://filecdn.minimax.chat/public/ee8c1648-21f1-41b7-8397-65022d22ffe5.mp4
                  max_completion_tokens: 500
                  reasoning_effort: max
              流式:
                value:
                  model: MiniMax-M4
                  thinking:
                    type: adaptive
                  messages:
                    - role: user
                      content:
                        - type: text
                          text: 这张图片的内容是什么？
                        - type: image_url
                          image_url:
                            url: >-
                              https://filecdn.minimax.chat/public/fe9d04da-f60e-444d-a2e0-18ae743add33.jpeg
                  stream: true
                  max_completion_tokens: 500
                  reasoning_effort: max
              工具调用:
                value:
                  model: MiniMax-M4
                  messages:
                    - role: user
                      content: 旧金山现在天气怎么样？
                  tools:
                    - type: function
                      function:
                        name: get_weather
                        description: Get the current weather for a given location.
                        parameters:
                          type: object
                          properties:
                            location:
                              type: string
                              description: >-
                                The city and state/country, e.g. San Francisco,
                                US
                          required:
                            - location
                  reasoning_effort: max
              JSON 模式:
                value:
                  model: MiniMax-M4
                  reasoning_effort: low
                  max_completion_tokens: 512
                  messages:
                    - role: system
                      content: 你是一个严格输出 JSON 格式结果的助手。
                    - role: user
                      content: 请用 JSON 返回法国的首都和货币。
                  response_format:
                    type: json_object
              工具选择:
                value:
                  model: MiniMax-M4
                  reasoning_effort: low
                  max_completion_tokens: 512
                  messages:
                    - role: user
                      content: 旧金山现在天气怎么样？
                  tools:
                    - type: function
                      function:
                        name: get_weather
                        description: Get the current weather for a given location.
                        parameters:
                          type: object
                          properties:
                            location:
                              type: string
                              description: >-
                                The city and state/country, e.g. San Francisco,
                                US
                          required:
                            - location
                  tool_choice:
                    type: function
                    function:
                      name: get_weather
        required: true
      responses:
        '200':
          description: ''
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ChatCompletionResp'
              examples:
                深度思考:
                  value:
                    id: 066b36619b147e326d17053cccdef70f
                    choices:
                      - finish_reason: stop
                        index: 0
                        message:
                          content: >-
                            **9.9 更大。**


                            比较方法很简单：把小数位数对齐：


                            - 9.11 = 9.11

                            - 9.90 = 9.9


                            整数部分都是 9，所以比较小数部分：90 > 11，因此 **9.9 > 9.11**。


                            ---


                            这是一个经典的小数比较问题，容易被混淆的原因在于：如果按**字符串**逐字符比较，"9.9"中的 '9'
                            会大于 "9.11"中的 '1'，从而得出相反的结论。但在**数值**上，9.9 = 9.90 显然大于
                            9.11。
                          reasoning_content: >-
                            The user is asking which is larger: 9.11 or 9.9.


                            Let me compare these two numbers:

                            - 9.11

                            - 9.9 = 9.90


                            Comparing 9.11 and 9.90:

                            - The integer parts are both 9.

                            - Compare the decimal parts: 11 vs 90 (treating as
                            cents: 0.11 vs 0.90)

                            - 90 > 11, so 9.9 > 9.11


                            This is actually a famous question that is sometimes
                            used to trick people who might confuse string
                            comparison with numerical comparison (since "9.11" >
                            "9.9" as strings, but numerically 9.9 > 9.11).


                            The answer is straightforward: 9.9 is larger.
                          role: assistant
                          name: MiniMax AI
                          audio_content: ''
                    created: 1780220769
                    model: MiniMax-M4
                    object: chat.completion
                    usage:
                      total_tokens: 473
                      total_characters: 0
                      prompt_tokens: 170
                      completion_tokens: 303
                      prompt_tokens_details:
                        cached_tokens: 157
                    input_sensitive: false
                    output_sensitive: false
                    input_sensitive_type: 0
                    output_sensitive_type: 0
                    output_sensitive_int: 0
                    base_resp:
                      status_code: 0
                      status_msg: ''
                图片理解:
                  value:
                    id: 066a2a568140d42ba2020cec72d592c0
                    choices:
                      - finish_reason: stop
                        index: 0
                        message:
                          content: |-
                            这张图片是一张温馨的人像摄影作品，画面内容如下：

                            **主体人物：**
                            - 一个可爱的小女孩，大约3-5岁左右
                            - 她有一头蓬松的棕色卷发，额前有可爱的刘海
                            - 有着大大的棕绿色眼睛，目光清澈明亮
                            - 嘴角微微上扬，展露出甜美、纯真的微笑
                            - 脸颊丰满，皮肤白皙光滑，透着孩童特有的红润

                            **服装：**
                            - 身穿一件米白色或奶油色的连衣裙
                            - 衣领和肩部有精致的蕾丝花边装饰，带有荷叶边设计
                            - 显得十分优雅可爱

                            **构图与光线：**
                            - 这是一张特写肖像照，聚焦于女孩的面部表情
                            - 采用柔和的暖色调光线，营造出温馨梦幻的氛围
                            - 背景是模糊的暖棕色调，采用了浅景深（背景虚化）效果
                            - 整体呈现出油画般的质感，画风柔和、温暖

                            整张照片充满了童真和纯朴之美，捕捉到了小女孩天真烂漫的瞬间。
                          reasoning_content: >-
                            The user is asking in Chinese what the content of
                            this image is. Let me describe the image in detail
                            in Chinese.
                          role: assistant
                          name: MiniMax AI
                          audio_content: ''
                    created: 1780152150
                    model: MiniMax-M4
                    object: chat.completion
                    usage:
                      total_tokens: 1604
                      total_characters: 0
                      prompt_tokens: 1365
                      completion_tokens: 239
                      prompt_tokens_details:
                        cached_tokens: 114
                    input_sensitive: false
                    output_sensitive: false
                    input_sensitive_type: 0
                    output_sensitive_type: 0
                    output_sensitive_int: 0
                    base_resp:
                      status_code: 0
                      status_msg: ''
                视频理解:
                  value:
                    id: 066b4556dd449d59fdfbc602ba47bec9
                    choices:
                      - finish_reason: stop
                        index: 0
                        message:
                          content: >-
                            The video shows a cat walking on a diving board. It
                            then proceeds to jump off, performing a flip before
                            plunging into the water below.
                          reasoning_content: >-
                            The user wants me to describe the events in the
                            provided video.


                            1.  **Analyze the initial state (0.0s - 0.1s):** A
                            cat is walking on a diving board. The background
                            shows an Olympic setting, specifically London 2012,
                            with the rings and "London 2012" text visible. There
                            are spectators in the stands. A person is standing
                            at the end of the board.


                            2.  **Observe the action (0.1s - 0.2s):** The cat
                            continues to walk confidently along the diving
                            board. It approaches the end of the board. The
                            person at the end moves out of the way.


                            3.  **Identify the climax (0.2s - 0.3s):** The cat
                            reaches the end of the diving board, leaps off, and
                            begins a mid-air rotation. It tucks its body,
                            performing a dive.


                            4.  **Observe the resolution (0.3s - 0.4s):** The
                            cat completes its dive, extending its body to enter
                            the water headfirst. It creates a splash upon entry.


                            5.  **Synthesize the description:**
                                *   Start with the setting: A cat on a diving board at an Olympic venue (London 2012).
                                *   Describe the main action: The cat walks to the end of the board.
                                *   Describe the jump: The cat performs a flip or dive off the board.
                                *   Describe the conclusion: The cat enters the water, creating a splash.

                            6.  **Refine the language:** Make it sound natural
                            and descriptive. "A cat is seen walking on a diving
                            board..." "It then proceeds to jump off..."
                            "...performing a flip before plunging into the water
                            below." This covers all the key elements observed in
                            the video clip.
                          role: assistant
                          name: MiniMax AI
                          audio_content: ''
                    created: 1780224598
                    model: MiniMax-M4
                    object: chat.completion
                    usage:
                      total_tokens: 2647
                      total_characters: 0
                      prompt_tokens: 2243
                      completion_tokens: 404
                      prompt_tokens_details:
                        cached_tokens: 114
                    input_sensitive: false
                    output_sensitive: false
                    input_sensitive_type: 0
                    output_sensitive_type: 0
                    output_sensitive_int: 0
                    base_resp:
                      status_code: 0
                      status_msg: ''
                工具调用:
                  value:
                    id: 066b13db03518f86c2e3c9b073c04272
                    choices:
                      - finish_reason: tool_calls
                        index: 0
                        message:
                          content: 我来帮你查询旧金山的当前天气。
                          reasoning_content: >-
                            The user is asking about the current weather in San
                            Francisco. I should use the get_weather tool to
                            fetch this information.
                          role: assistant
                          name: MiniMax AI
                          tool_calls:
                            - id: call_function_p4iiqtpnh5bj_1
                              type: function
                              function:
                                name: get_weather
                                arguments: '{"location": "San Francisco, US"}'
                              index: 0
                          audio_content: ''
                    created: 1780211931
                    model: MiniMax-M4
                    object: chat.completion
                    usage:
                      total_tokens: 477
                      total_characters: 0
                      prompt_tokens: 411
                      completion_tokens: 66
                      prompt_tokens_details:
                        cached_tokens: 114
                    input_sensitive: false
                    output_sensitive: false
                    input_sensitive_type: 0
                    output_sensitive_type: 0
                    output_sensitive_int: 0
                    base_resp:
                      status_code: 0
                      status_msg: ''
                JSON 模式:
                  value:
                    id: 07819bd3f5ec07f05db7bc2e4c8066ea
                    choices:
                      - finish_reason: stop
                        index: 0
                        message:
                          content: '{"首都":"巴黎","货币":"欧元"}'
                          role: assistant
                          name: MiniMax AI
                          audio_content: ''
                          reasoning_content: >-
                            We need answer Chinese JSON. Capital Paris, currency
                            euro. Strict single object.
                    created: 1798465747
                    model: MiniMax-M4
                    object: chat.completion
                    usage:
                      total_tokens: 272
                      total_characters: 0
                      prompt_tokens: 245
                      completion_tokens: 27
                      completion_tokens_details:
                        reasoning_tokens: 18
                      prompt_tokens_details:
                        cached_tokens: 180
                    input_sensitive: false
                    output_sensitive: false
                    input_sensitive_type: 0
                    output_sensitive_type: 0
                    output_sensitive_int: 0
                    base_resp:
                      status_code: 0
                      status_msg: ''
                工具选择:
                  value:
                    id: 0781b11792a197ef312cb1b388375d5a
                    choices:
                      - finish_reason: tool_calls
                        index: 0
                        message:
                          role: assistant
                          name: MiniMax AI
                          tool_calls:
                            - id: call_function_8m8pir5e7wus_1
                              type: function
                              function:
                                name: get_weather
                                arguments: '{"location": "San Francisco, US"}'
                              index: 0
                          audio_content: ''
                    created: 1798471191
                    model: MiniMax-M4
                    object: chat.completion
                    usage:
                      total_tokens: 531
                      total_characters: 0
                      prompt_tokens: 500
                      completion_tokens: 31
                      prompt_tokens_details:
                        cached_tokens: 496
                    input_sensitive: false
                    output_sensitive: false
                    input_sensitive_type: 0
                    output_sensitive_type: 0
                    output_sensitive_int: 0
                    base_resp:
                      status_code: 0
                      status_msg: ''
            text/event-stream:
              schema:
                $ref: '#/components/schemas/ChatCompletionChunk'
              examples:
                流式:
                  value:
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            reasoning_content: The user
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            reasoning_content: ' is asking in Chinese what the content of this image is. Let me describe the image in detail.'
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              这张图片是一个小女孩的肖像特写照片。

                              **图片内容描述：**

                              - **
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |
                              人物**：照片中是一个大约3-5岁的小女孩，她正面面对镜头
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              - **外貌特征**：
                                - 棕色的波浪卷发，前面有
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              齐刘海，头发似乎在顶部扎了起来
                                - 大大的浅褐色/
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              榛色眼睛，眼神清澈明亮
                                - 皮肤白皙，脸颊微微泛红
                               
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |2-
                               - 嘴角带着温柔、腼腆的微笑
                              - **服装**：身穿一件白色
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: 或米色的连衣裙，肩部有精致的蕾丝褶皱装饰，领口也
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              带有蕾丝花边
                              - **背景**：背景是柔和的暖灰色调，营造出温馨
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              的氛围
                              - **光线**：采用了柔和的暖色调光线，类似于经典肖像画的
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: 打光方式（类似伦勃朗光），光从一侧照在女孩脸上
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - index: 0
                          delta:
                            content: |-
                              ，突出了她的面部轮廓和发丝的光泽
                              - **整体风格**：照片具有油画般的质感
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices:
                        - finish_reason: stop
                          index: 0
                          delta:
                            content: ，色彩温暖，是一张非常经典的儿童肖像摄影作品
                            role: assistant
                            name: MiniMax AI
                            audio_content: ''
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                      input_sensitive: false
                      output_sensitive: false
                      input_sensitive_type: 0
                      output_sensitive_type: 0
                      output_sensitive_int: 0
                    - id: 066a2db7cb70134c45f5d6443d434c2c
                      choices: []
                      created: 1780153015
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage:
                        total_tokens: 1528
                        prompt_tokens: 1251
                        completion_tokens: 277
                        prompt_tokens_details:
                          cached_tokens: 114
                        completion_tokens_details:
                          reasoning_tokens: 70
                流式工具调用:
                  value:
                    - id: 066b13db03518f86c2e3c9b073c04272
                      choices:
                        - index: 0
                          delta:
                            role: assistant
                            reasoning_content: >-
                              The user is asking about the current weather in
                              San Francisco. I should call the get_weather tool.
                      created: 1780211931
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                    - id: 066b13db03518f86c2e3c9b073c04272
                      choices:
                        - index: 0
                          delta:
                            role: assistant
                            tool_calls:
                              - index: 0
                                id: call_function_p4iiqtpnh5bj_1
                                type: function
                                function:
                                  name: get_weather
                                  arguments: '{"location":'
                      created: 1780211931
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                    - id: 066b13db03518f86c2e3c9b073c04272
                      choices:
                        - index: 0
                          delta:
                            role: assistant
                            tool_calls:
                              - index: 0
                                function:
                                  arguments: ' "San Francisco, US"}'
                      created: 1780211931
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                    - id: 066b13db03518f86c2e3c9b073c04272
                      choices:
                        - index: 0
                          delta:
                            role: assistant
                          finish_reason: tool_calls
                      created: 1780211931
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage: null
                    - id: 066b13db03518f86c2e3c9b073c04272
                      choices: []
                      created: 1780211931
                      model: MiniMax-M4
                      object: chat.completion.chunk
                      usage:
                        total_tokens: 489
                        prompt_tokens: 418
                        completion_tokens: 71
                        prompt_tokens_details:
                          cached_tokens: 114
                        completion_tokens_details:
                          reasoning_tokens: 28
components:
  schemas:
    ChatCompletionReq:
      type: object
      required:
        - model
        - messages
      properties:
        model:
          type: string
          description: 模型 ID。各模型输入模态与参数支持请参阅[模型对比](/guides/text-models-matrix)。
          enum:
            - MiniMax-M4
            - MiniMax-M4-Highspeed
            - MiniMax-M3.1-Flash
            - DeepSeek-Flash
            - MiniMax-M3
        messages:
          type: array
          description: >-
            包含对话历史的消息列表。支持文本、图片、视频和工具调用；各模型输入模态请参阅[模型对比](/guides/text-models-matrix)。
          items:
            $ref: '#/components/schemas/Message'
        thinking:
          type: object
          description: 控制深度思考行为。各模型默认状态与开关支持请参阅[模型对比](/guides/text-models-matrix)。
          properties:
            type:
              type: string
              enum:
                - disabled
                - adaptive
                - enabled
              default: adaptive
              description: >-
                thinking 控制类型：`adaptive`、`enabled` 或
                `disabled`，各模型支持情况详见[模型对比](/guides/text-models-matrix)。
          required: []
        reasoning_effort:
          type: string
          description: >-
            调节思考深度档位（`low`、`medium`、`high`、`xhigh`、`max`、`none`）。各模型默认档位与支持情况详见[模型对比](/guides/text-models-matrix)。
          enum:
            - low
            - medium
            - high
            - xhigh
            - max
            - none
        stream:
          type: boolean
          description: 是否使用流式传输，默认为 `false`。设置为 `true` 后，响应将分批返回。
          default: false
        stream_options:
          type: object
          description: 流式响应选项。
          properties:
            include_usage:
              type: boolean
              default: false
              description: 是否在流式响应中包含 token 用量。
        max_completion_tokens:
          type: integer
          format: int64
          description: >-
            指定生成内容长度的上限（Token 数）；思考 token
            计入此上限。各模型默认值与上限请参阅[模型对比](/guides/text-models-matrix)。
          minimum: 1
        temperature:
          type: number
          format: double
          description: 采样温度参数。各模型支持情况请参阅[模型对比](/guides/text-models-matrix)。
          default: 1
        top_p:
          type: number
          format: double
          description: 核采样概率阈值参数。各模型支持情况请参阅[模型对比](/guides/text-models-matrix)。
          default: 0.95
        tools:
          type: array
          description: 工具定义列表，当前支持 function 工具。
          items:
            type: object
            properties:
              type:
                type: string
                enum:
                  - function
                description: 工具类型，固定为 function。
              function:
                type: object
                properties:
                  name:
                    type: string
                    description: 函数名称。
                  description:
                    type: string
                    description: 函数描述。
                  parameters:
                    type: object
                    description: 函数参数 JSON Schema。
                required:
                  - name
                  - parameters
            required:
              - type
              - function
        tool_choice:
          description: >-
            控制模型调用工具的策略。完整工具选择策略（`none`、`auto`、`required` 及指定函数）仅 `MiniMax-M4`
            支持；其他模型仅支持默认的 `auto` 行为，传入其他值不生效。使用 `MiniMax-M4` 时，传入不支持的
            `tool_choice` 值、函数名为空，或使用 `required`/指定函数但未在 `tools`
            中声明对应函数，将返回参数错误（`2013`）。
          oneOf:
            - title: 模式字符串
              type: string
              enum:
                - none
                - auto
                - required
              description: >-
                `none`：不调用任何工具，直接生成回复（仅 `MiniMax-M4` 支持）；`auto`：由模型自主决定是否调用工具（传入
                `tools` 时默认）；`required`：强制模型至少调用一个 `tools` 中声明的函数工具（仅
                `MiniMax-M4` 支持）。
            - title: 指定函数
              type: object
              description: 强制模型调用指定名称的函数工具（仅 `MiniMax-M4` 支持）。该函数必须在 `tools` 中已声明。
              required:
                - type
                - function
              properties:
                type:
                  type: string
                  enum:
                    - function
                  description: 固定为 `function`。
                function:
                  type: object
                  required:
                    - name
                  properties:
                    name:
                      type: string
                      description: 要强制调用的函数名称，须在 `tools` 中已声明。
        parallel_tool_calls:
          type: boolean
          default: true
          description: >-
            是否允许模型在单轮回复中并行调用多个工具，默认 `true`。设为 `false` 时限制单轮最多调用一个工具（当
            `tool_choice` 为 `none` 时不生效）。仅 `MiniMax-M4` 支持；其他模型传入会被忽略。
        response_format:
          type: object
          description: >-
            控制模型输出格式。`json_object` 模式仅 `MiniMax-M4` 支持，开启后约束模型输出合法的 JSON
            对象；其他模型传入 `json_object` 会被忽略。
          required:
            - type
          properties:
            type:
              type: string
              enum:
                - text
                - json_object
              default: text
              description: >-
                输出格式类型：`text` 为默认文本输出；`json_object` 为 JSON 对象输出（仅 `MiniMax-M4`
                支持）。
        max_tokens:
          type: integer
          format: int64
          deprecated: true
          description: 旧版生成长度限制参数。已弃用，请改用 `max_completion_tokens`。
          minimum: 1
    ChatCompletionResp:
      type: object
      properties:
        id:
          type: string
          description: 本次响应的唯一 ID
        choices:
          type: array
          description: 响应选择列表
          items:
            type: object
            properties:
              finish_reason:
                type: string
                description: 生成停止的原因：`stop`、`length`、`content_filter` 或 `tool_calls`。
                enum:
                  - stop
                  - length
                  - content_filter
                  - tool_calls
              index:
                type: integer
                description: 选项的索引，从 0 开始
              message:
                type: object
                description: 模型生成的完整回复
                required:
                  - content
                  - role
                properties:
                  content:
                    type: string
                    description: 文本回复内容
                  reasoning_content:
                    type: string
                    description: 思考内容。深度思考是自适应的，模型在简单轮次可能不思考，此时响应中不会出现该字段，读取前请先判空。
                  role:
                    type: string
                    description: 角色，固定为 `assistant`
                    enum:
                      - assistant
                  tool_calls:
                    type: array
                    description: >-
                      模型生成的工具调用列表。仅当 `finish_reason` 为 `tool_calls` 时返回。下一轮请求需在
                      assistant 消息中原样回带这些调用，并为每个调用追加一条 `role: tool` 消息，其
                      `tool_call_id` 取自此处的 `id`。
                    items:
                      $ref: '#/components/schemas/ToolCall'
        created:
          type: integer
          format: int64
          description: 响应创建的 Unix 时间戳（秒）
        model:
          type: string
          description: 本次请求使用的模型 ID
        object:
          type: string
          description: 对象类型，非流式固定为 `chat.completion`。
          enum:
            - chat.completion
        usage:
          $ref: '#/components/schemas/Usage'
        input_sensitive:
          type: boolean
          description: 输入内容是否命中敏感词。如果输入内容严重违规，接口会返回内容违规错误信息，回复内容为空
        input_sensitive_type:
          type: integer
          format: int64
          description: >-
            输入命中敏感词类型，当input_sensitive为true时返回。取值为以下其一：1 严重违规；2 色情；3 广告；4 违禁；5
            谩骂；6 暴恐；7 其他
        output_sensitive:
          type: boolean
          description: 输出内容是否命中敏感词。如果输出内容严重违规，接口会返回内容违规错误信息，回复内容为空
        output_sensitive_type:
          type: integer
          format: int64
          description: 输出命中敏感词类型
        base_resp:
          type: object
          description: 错误状态码和详情
          properties:
            status_code:
              type: integer
              format: int64
              description: |-
                状态码

                - `1000`: 未知错误
                - `1001`: 请求超时
                - `1002`: 触发限流
                - `1004`: 鉴权失败
                - `1008`: 余额不足
                - `1013`: 服务内部错误
                - `1027`: 输出内容错误
                - `1039`:  Token 超出限制
                - `2013`: 参数错误

                更多内容可查看 [错误码查询列表](/api-reference/errorcode) 了解详情
            status_msg:
              type: string
              description: 错误详情
    ChatCompletionChunk:
      type: object
      description: >-
        流式响应（SSE）单个事件体，每帧以 `data: {...}` 推送。正常分片中 `choices` 含增量 `delta` 且
        `usage` 为 `null`；当请求设置 `stream_options.include_usage: true` 时，会在
        `finish_reason` 帧之后额外推送一个 `choices` 为空数组 `[]` 且包含完整 `usage` 的统计尾帧。
      properties:
        id:
          type: string
          description: 本次响应的唯一 ID。
        choices:
          type: array
          description: >-
            流式响应选择列表。当开启 `stream_options.include_usage: true` 时，最后一条仅承载 `usage`
            的统计尾帧中该数组为空 `[]`。
          items:
            type: object
            properties:
              index:
                type: integer
                description: 选项的索引，从 0 开始。
              delta:
                $ref: '#/components/schemas/ChatCompletionChunkDelta'
              finish_reason:
                type: string
                nullable: true
                description: >-
                  生成停止的原因，未结束时省略或为 `null`：`stop`（自然结束）、`length`（达到
                  `max_completion_tokens`
                  上限）、`tool_calls`（模型发起工具调用）、`content_filter`（命中内容安全过滤）。
                enum:
                  - stop
                  - length
                  - content_filter
                  - tool_calls
        created:
          type: integer
          format: int64
          description: 响应创建的 Unix 时间戳（秒）。
        model:
          type: string
          description: 本次请求使用的模型 ID。
        object:
          type: string
          description: 对象类型，固定为 `chat.completion.chunk`。
          enum:
            - chat.completion.chunk
        usage:
          description: >-
            Token 使用情况。普通增量帧中为 `null`；仅当请求开启 `stream_options.include_usage:
            true` 时，在最终 `choices: []` 尾帧中返回完整统计。
          oneOf:
            - $ref: '#/components/schemas/Usage'
            - type: 'null'
        input_sensitive:
          type: boolean
          description: 输入内容是否命中敏感词。
        input_sensitive_type:
          type: integer
          format: int64
          description: 输入命中敏感词类型。
        output_sensitive:
          type: boolean
          description: 输出内容是否命中敏感词。
        output_sensitive_type:
          type: integer
          format: int64
          description: 输出命中敏感词类型。
    Message:
      type: object
      required:
        - role
      properties:
        role:
          type: string
          enum:
            - system
            - user
            - assistant
            - tool
          description: 消息发送者的角色。
        name:
          type: string
          description: 发送者的名称。若同一类型的角色有多个，须提供具体名称以区分
        content:
          oneOf:
            - type: string
              description: 文本消息内容
            - type: array
              description: 多模态消息内容块。支持文本、图片和视频输入。
              items:
                $ref: '#/components/schemas/MessageContentPart'
          description: >-
            消息内容。支持文本、图片和视频内容块。


            **多模态输入限制**

            - URL / Base64 方式传入：视频文件 ≤ 50 MB，图片文件 ≤ 10 MB，请求体 ≤ 128 MB。

            - 使用 Files API 上传：在 `content` 中以 `mm_file://{file_id}` 形式引用，单个视频最大
            512 MB。

            - 单次请求的 `messages`（含历史轮次）累计最多 200 张图片、20 个视频。

            - 图片和视频的宽、高须大于 0，宽高比不超过 200:1。

            - 视频必须包含视频轨（纯音频文件不支持），时长大于 0 且不超过 30 分钟。

            - 抽帧数按 `round(时长 × fps / 2) × 2` 计算，须不少于 2 且不超过视频实际总帧数；`时长 × fps` 小于
            1 时一定无法满足，`fps` 高于视频本身的帧率时通常也无法满足。

            - 视频像素总量 `缩放后单帧宽 × 缩放后单帧高 × 抽帧数 / 2` 不超过 301,056,000。单帧按 `detail` 或
            `max_long_side_pixel` 缩放，长边上限：`low` 504、`default` 672、`high` 1288。
        tool_calls:
          type: array
          description: assistant 消息中的工具调用列表。
          items:
            $ref: '#/components/schemas/ToolCall'
        tool_call_id:
          type: string
          description: >-
            工具调用 ID。当 `role` 为 `tool` 时必填，取值为上一轮 assistant 消息中 `tool_calls`
            内对应一项的 `id`，用于将本条工具返回结果与具体的工具调用关联。其他角色下该字段会被忽略。
    ToolCall:
      type: object
      required:
        - id
        - type
        - function
      description: assistant 消息中模型生成的工具调用。
      properties:
        id:
          type: string
          description: 工具调用 ID，由模型生成。
        type:
          type: string
          enum:
            - function
          description: 工具调用类型。当前仅支持 `function`。
        function:
          type: object
          required:
            - name
            - arguments
          properties:
            name:
              type: string
              description: 待调用函数名称。
            arguments:
              type: string
              description: 函数入参，JSON 格式字符串。
    Usage:
      type: object
      description: 本次请求的 Token 使用情况统计。
      properties:
        prompt_tokens:
          type: integer
          description: 输入消耗的 Token 数。
        completion_tokens:
          type: integer
          description: 输出消耗的 Token 数（含思考 Token）。
        total_tokens:
          type: integer
          description: 消耗的总 Token 数。
        prompt_tokens_details:
          type: object
          description: 输入 Token 细分统计。
          properties:
            cached_tokens:
              type: integer
              description: 命中 Prompt 缓存的输入 Token 数。
        completion_tokens_details:
          type: object
          description: 输出 Token 细分统计。
          properties:
            reasoning_tokens:
              type: integer
              description: 深度思考消耗的 Token 数。
    ChatCompletionChunkDelta:
      type: object
      description: >-
        流式单帧增量对象。不同阶段只包含对应的载荷字段，并非每一帧都有 `content`：思考阶段返回 `reasoning_content`（或
        `reasoning_details`），正文阶段返回 `content`，工具调用阶段返回 `tool_calls`，终止帧可能仅含
        `role` 或为空对象。
      properties:
        role:
          type: string
          description: 角色，固定为 `assistant`。
          enum:
            - assistant
        content:
          type: string
          description: 增量文本内容；仅在正文输出阶段返回，思考或工具调用帧中通常省略。
        reasoning_content:
          type: string
          description: 增量思考内容；仅在深度思考阶段返回，未思考或其他阶段省略。
        reasoning_details:
          type: array
          description: 结构化思考详情增量列表；仅在对应模型/配置返回思考详情时出现。
          items:
            $ref: '#/components/schemas/ReasoningDetail'
        tool_calls:
          type: array
          description: 增量工具调用列表；仅在模型触发工具调用时返回。
          items:
            $ref: '#/components/schemas/ToolCallDelta'
    MessageContentPart:
      type: object
      required:
        - type
      description: 多模态消息内容块。每个内容块通过 `type` 声明类型，仅填写与该类型匹配的字段。
      properties:
        type:
          type: string
          enum:
            - text
            - image_url
            - video_url
          description: |-
            内容块类型：
            - `text`：文本块
            - `image_url`：图片输入
            - `video_url`：视频输入
        text:
          type: string
          description: 文本内容（当 `type` 为 `text` 时）。
        image_url:
          type: object
          description: |-
            图片输入（当 `type` 为 `image_url` 时）。单张图片最大 10 MB。

            **支持的图片格式**

            | 格式 | 常见拓展名 | MIME Type |
            | :-- | :-- | :-- |
            | JPEG | .jpg, .jpeg | image/jpeg |
            | PNG | .png | image/png |
            | GIF | .gif | image/gif |
            | WEBP | .webp | image/webp |
          required:
            - url
          properties:
            url:
              type: string
              description: 图片 URL 或 Base64 data URL。
            detail:
              type: string
              enum:
                - low
                - default
                - high
              default: default
              description: |-
                控制图片解析分辨率，默认值为 default。

                单张图片粗略 token 用量估算：

                | detail | 粗略 token 用量 |
                | :-- | :-- |
                | low | 通常为几百 token，最高约 600 |
                | default | 通常约 1k-3k token，最高约 5k |
                | high | 通常为数千 token，最高约 15k+ |

                实际用量取决于图片尺寸和内容；请以响应中的 usage 或可用的 token 计数接口为准。
            max_long_side_pixel:
              type: integer
              minimum: 1
              description: 图片最长边像素限制。
        video_url:
          type: object
          description: >-
            视频输入（当 `type` 为 `video_url` 时）。


            **支持的视频格式**


            | 格式 | 常见拓展名 | MIME Type |

            | :-- | :-- | :-- |

            | MP4 | .mp4 | video/mp4 |

            | AVI | .avi | video/avi 或 video/x-msvideo |

            | MOV | .mov | url 传入视频：对象存储请设置 Content-Type 为
            video/quicktime；base64 编码：请使用 video/mov，即
            data:video/mov;base64,<BASE64_ENCODING> |

            | MKV | .mkv | video/x-matroska |
          required:
            - url
          properties:
            url:
              type: string
              description: >-
                视频 URL、Base64 data URL，或形如 `mm_file://{file_id}` 的 Files API
                引用。`file_id`
                需先通过[文件上传](/api-reference/file-management-upload)接口上传视频后获取。URL 或
                Base64 视频最大 50 MB；Files API 视频最大 512 MB。
            detail:
              type: string
              enum:
                - low
                - default
                - high
              default: default
              description: 控制视频抽帧分辨率，默认值为 default。
            fps:
              type: number
              minimum: 0.2
              maximum: 5
              default: 2
              description: |-
                视频抽帧频率。默认值为 2，范围 [0.2, 5]。
                - 取值越高：对画面变化越敏感，token 花费高、速度慢。
                - 取值越低：token 花费少、速度快，但对画面变化迟钝。
            max_long_side_pixel:
              type: integer
              minimum: 1
              description: 视频单帧最长边像素限制。
    ReasoningDetail:
      type: object
      description: 结构化思考内容块（开启思考分离或特定模型策略时返回）。
      properties:
        type:
          type: string
          enum:
            - reasoning.text
            - reasoning.summary
            - reasoning.encrypted
          description: 思考块类型。
        id:
          type: string
          description: 思考块 ID。
        format:
          type: string
          description: 思考块格式标识。
        index:
          type: integer
          description: 思考块索引。
        text:
          type: string
          description: 思考文本内容（`type` 为 `reasoning.text` 时返回）。
        signature:
          type: string
          description: 思考块签名（如适用）。
        summary:
          type: string
          description: 思考摘要内容（`type` 为 `reasoning.summary` 时返回）。
        data:
          type: string
          description: 加密思考载荷（`type` 为 `reasoning.encrypted` 时返回）。
    ToolCallDelta:
      type: object
      required:
        - index
      description: >-
        流式工具调用增量项。同一个工具调用通过 `index` 关联：首个分片携带 `id`、`type` 与
        `function.name`，后续分片仅携带 `index` 与 `function.arguments` 增量片段，客户端需按
        `index` 拼接后再解析 JSON。
      properties:
        index:
          type: integer
          description: 当前工具调用在本次回复中的索引，从 0 开始。
        id:
          type: string
          description: 工具调用 ID（仅在首个分片返回）。
        type:
          type: string
          enum:
            - function
          description: 工具调用类型，固定为 `function`（仅在首个分片返回）。
        function:
          type: object
          description: 函数调用增量信息。
          properties:
            name:
              type: string
              description: 待调用函数名称（仅在首个分片返回）。
            arguments:
              type: string
              description: 函数入参的 JSON 字符串片段。
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |-
        `HTTP: Bearer Auth`
         - Security Scheme Type: http
         - HTTP Authorization Scheme: Bearer API_key，用于验证账户信息，可在 [账户管理>接口密钥](https://platform.minimax.cn/user-center/basic-information/interface-key) 中查看

````
