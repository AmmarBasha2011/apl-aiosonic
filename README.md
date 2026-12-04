# مكتبة aiosonic للغة APL

مكتبة aiosonic للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `aiosonic`.

## التثبيت

```
عمار مكتبة تحميل aiosonic
```

أو من داخل مشروعك:

```apl
استورد aiosonic
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `aiosonic`، فلازم تكون متسطبة:

```
pip install aiosonic
```

## الكلمات اللي بتضيفها

**246 عنصراً عربياً** (الدوال: 217، الثوابت: 29).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يوسونيك_أساس_كلينت_أساس_كلينت` | `aiosonic.base_client.BaseClient` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_احذف` | `aiosonic.base_client.BaseClient.delete` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_باتش` | `aiosonic.base_client.BaseClient.patch` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_بروسيس_ريسبونس` | `aiosonic.base_client.BaseClient.process_response` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_بروسيس_ريكويست` | `aiosonic.base_client.BaseClient.process_request` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_بروسيس_ريكويست_ورل` | `aiosonic.base_client.BaseClient.process_request_url` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_بوت` | `aiosonic.base_client.BaseClient.put` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_بوست` | `aiosonic.base_client.BaseClient.post` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_جلب` | `aiosonic.base_client.BaseClient.get` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_خيارات` | `aiosonic.base_client.BaseClient.options` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_رأس` | `aiosonic.base_client.BaseClient.head` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_ريكويست` | `aiosonic.base_client.BaseClient.request` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_ميرج_بارامس` | `aiosonic.base_client.BaseClient.merge_params` | دالة |
| `يوسونيك_أساس_كلينت_أساس_كلينت_ميرج_هيديرس` | `aiosonic.base_client.BaseClient.merge_headers` | دالة |
| `يوسونيك_أنواع_SSE_يفينت` | `aiosonic.types.SSEEvent` | دالة |
| `يوسونيك_اوث_اوث` | `aiosonic.auth.Auth` | دالة |
| `يوسونيك_اوث_اوث_ابلي` | `aiosonic.auth.Auth.apply` | دالة |
| `يوسونيك_اوث_باسيك_اوث` | `aiosonic.auth.BasicAuth` | دالة |
| `يوسونيك_اوث_باسيك_اوث_ابلي` | `aiosonic.auth.BasicAuth.apply` | دالة |
| `يوسونيك_اوث_بيرير_اوث` | `aiosonic.auth.BearerAuth` | دالة |
| `يوسونيك_اوث_بيرير_اوث_ابلي` | `aiosonic.auth.BearerAuth.apply` | دالة |
| `يوسونيك_اوث_ريسولف_اوث` | `aiosonic.auth.resolve_auth` | دالة |
| `يوسونيك_اوث_نورماليز_اوثس` | `aiosonic.auth.normalize_auths` | دالة |
| `يوسونيك_بروكسي_بروكسي` | `aiosonic.proxy.Proxy` | دالة |
| `يوسونيك_بروكسي_بروكسي_فروم_ورل` | `aiosonic.proxy.Proxy.from_url` | دالة |
| `يوسونيك_بروكسي_بروكسي_فروم_ينفيرونمينت` | `aiosonic.proxy.proxy_from_environment` | دالة |
| `يوسونيك_بولس_أساس_بول` | `aiosonic.pools.BasePool` | دالة |
| `يوسونيك_بولس_أساس_بول_اكوير` | `aiosonic.pools.BasePool.acquire` | دالة |
| `يوسونيك_بولس_أساس_بول_ريليس` | `aiosonic.pools.BasePool.release` | دالة |
| `يوسونيك_بولس_أساس_بول_فري_كونس` | `aiosonic.pools.BasePool.free_conns` | دالة |
| `يوسونيك_بولس_أساس_بول_كلينوب` | `aiosonic.pools.BasePool.cleanup` | دالة |
| `يوسونيك_بولس_أساس_بول_هل_كل_فري` | `aiosonic.pools.BasePool.is_all_free` | دالة |
| `يوسونيك_بولس_بول_إعداد` | `aiosonic.pools.PoolConfig` | دالة |
| `يوسونيك_بولس_سمارت_بول` | `aiosonic.pools.SmartPool` | دالة |
| `يوسونيك_بولس_سمارت_بول_اكوير` | `aiosonic.pools.SmartPool.acquire` | دالة |
| `يوسونيك_بولس_سمارت_بول_ريليس` | `aiosonic.pools.SmartPool.release` | دالة |
| `يوسونيك_بولس_سمارت_بول_فري_كونس` | `aiosonic.pools.SmartPool.free_conns` | دالة |
| `يوسونيك_بولس_سمارت_بول_كلينوب` | `aiosonic.pools.SmartPool.cleanup` | دالة |
| `يوسونيك_بولس_سمارت_بول_هل_كل_فري` | `aiosonic.pools.SmartPool.is_all_free` | دالة |
| `يوسونيك_بولس_سيكليك_كويوي_بول` | `aiosonic.pools.CyclicQueuePool` | دالة |
| `يوسونيك_بولس_سيكليك_كويوي_بول_اكوير` | `aiosonic.pools.CyclicQueuePool.acquire` | دالة |
| `يوسونيك_بولس_سيكليك_كويوي_بول_ريليس` | `aiosonic.pools.CyclicQueuePool.release` | دالة |
| `يوسونيك_بولس_سيكليك_كويوي_بول_فري_كونس` | `aiosonic.pools.CyclicQueuePool.free_conns` | دالة |
| `يوسونيك_بولس_سيكليك_كويوي_بول_كلينوب` | `aiosonic.pools.CyclicQueuePool.cleanup` | دالة |
| `يوسونيك_بولس_سيكليك_كويوي_بول_هل_كل_فري` | `aiosonic.pools.CyclicQueuePool.is_all_free` | دالة |
| `يوسونيك_بولس_هتب_2_مولتيبليكس_بول` | `aiosonic.pools.Http2MultiplexPool` | دالة |
| `يوسونيك_بولس_هتب_2_مولتيبليكس_بول_اكوير` | `aiosonic.pools.Http2MultiplexPool.acquire` | دالة |
| `يوسونيك_بولس_هتب_2_مولتيبليكس_بول_ريليس` | `aiosonic.pools.Http2MultiplexPool.release` | دالة |
| `يوسونيك_بولس_هتب_2_مولتيبليكس_بول_فري_كونس` | `aiosonic.pools.Http2MultiplexPool.free_conns` | دالة |
| `يوسونيك_بولس_هتب_2_مولتيبليكس_بول_كلينوب` | `aiosonic.pools.Http2MultiplexPool.cleanup` | دالة |
| `يوسونيك_بولس_هتب_2_مولتيبليكس_بول_هل_كل_فري` | `aiosonic.pools.Http2MultiplexPool.is_all_free` | دالة |
| `يوسونيك_بولس_وس_بول` | `aiosonic.pools.WsPool` | دالة |
| `يوسونيك_بولس_وس_بول_اكوير` | `aiosonic.pools.WsPool.acquire` | دالة |
| `يوسونيك_بولس_وس_بول_ريليس` | `aiosonic.pools.WsPool.release` | دالة |
| `يوسونيك_بولس_وس_بول_فري_كونس` | `aiosonic.pools.WsPool.free_conns` | دالة |
| `يوسونيك_بولس_وس_بول_كلينوب` | `aiosonic.pools.WsPool.cleanup` | دالة |
| `يوسونيك_بولس_وس_بول_هل_كل_فري` | `aiosonic.pools.WsPool.is_all_free` | دالة |
| `يوسونيك_تكب_هيلبيرس_تكب_كيباليف` | `aiosonic.tcp_helpers.tcp_keepalive` | دالة |
| `يوسونيك_تكب_هيلبيرس_تكب_نوديلي` | `aiosonic.tcp_helpers.tcp_nodelay` | دالة |
| `يوسونيك_تكب_هيلبيرس_كيباليف_أعلام` | `aiosonic.tcp_helpers.keepalive_flags` | دالة |
| `يوسونيك_ريسولفير_اسينك_ريسولفير` | `aiosonic.resolver.AsyncResolver` | دالة |
| `يوسونيك_ريسولفير_اسينك_ريسولفير_أغلق` | `aiosonic.resolver.AsyncResolver.close` | دالة |
| `يوسونيك_ريسولفير_اسينك_ريسولفير_ريسولف` | `aiosonic.resolver.AsyncResolver.resolve` | دالة |
| `يوسونيك_ريسولفير_ثريديد_ريسولفير` | `aiosonic.resolver.ThreadedResolver` | دالة |
| `يوسونيك_ريسولفير_ثريديد_ريسولفير_أغلق` | `aiosonic.resolver.ThreadedResolver.close` | دالة |
| `يوسونيك_ريسولفير_ثريديد_ريسولفير_ريسولف` | `aiosonic.resolver.ThreadedResolver.resolve` | دالة |
| `يوسونيك_ريسولفير_جلب_لوب` | `aiosonic.resolver.get_loop` | دالة |
| `يوسونيك_ريسولفير_مجرد_ريسولفير` | `aiosonic.resolver.AbstractResolver` | دالة |
| `يوسونيك_ريسولفير_مجرد_ريسولفير_أغلق` | `aiosonic.resolver.AbstractResolver.close` | دالة |
| `يوسونيك_ريسولفير_مجرد_ريسولفير_ريسولف` | `aiosonic.resolver.AbstractResolver.resolve` | دالة |
| `يوسونيك_س_إعداد_ريكويست_إعداد` | `aiosonic.sse_config.RequestConfig` | دالة |
| `يوسونيك_س_إعداد_ريكويست_إعداد_ويث_هيديرس_انسخ` | `aiosonic.sse_config.RequestConfig.with_headers_copy` | دالة |
| `يوسونيك_س_كلينت_SSE_كلينت` | `aiosonic.sse_client.SSEClient` | دالة |
| `يوسونيك_س_كلينت_SSE_كلينت_كونيكت` | `aiosonic.sse_client.SSEClient.connect` | دالة |
| `يوسونيك_س_كلينت_SSE_كونيكتيون` | `aiosonic.sse_client.SSEConnection` | دالة |
| `يوسونيك_س_كلينت_SSE_كونيكتيون_أغلق` | `aiosonic.sse_client.SSEConnection.close` | دالة |
| `يوسونيك_ستروكتوريس_كاس_ينسينسيتيف_قاموس` | `aiosonic.structures.CaseInsensitiveDict` | دالة |
| `يوسونيك_ستروكتوريس_كاس_ينسينسيتيف_قاموس_انسخ` | `aiosonic.structures.CaseInsensitiveDict.copy` | دالة |
| `يوسونيك_ستروكتوريس_كاس_ينسينسيتيف_قاموس_لوير_عناصر` | `aiosonic.structures.CaseInsensitiveDict.lower_items` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت` | `aiosonic.client.HTTPClient` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_احذف` | `aiosonic.client.HTTPClient.delete` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_اكلوس` | `aiosonic.client.HTTPClient.aclose` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_انتظار_ريكويستس` | `aiosonic.client.HTTPClient.wait_requests` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_باتش` | `aiosonic.client.HTTPClient.patch` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_بوت` | `aiosonic.client.HTTPClient.put` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_بوست` | `aiosonic.client.HTTPClient.post` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_تدفق` | `aiosonic.client.HTTPClient.stream` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_جلب` | `aiosonic.client.HTTPClient.get` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_خيارات` | `aiosonic.client.HTTPClient.options` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_رأس` | `aiosonic.client.HTTPClient.head` | دالة |
| `يوسونيك_كلينت_HTTP_كلينت_ريكويست` | `aiosonic.client.HTTPClient.request` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس` | `aiosonic.client.HttpResponse` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_اقرأ_تشونكس` | `aiosonic.client.HttpResponse.read_chunks` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_اكلوس` | `aiosonic.client.HttpResponse.aclose` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_تكرار_أسطر` | `aiosonic.client.HttpResponse.iter_lines` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_تكرار_بايتات` | `aiosonic.client.HttpResponse.iter_bytes` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_جسون` | `aiosonic.client.HttpResponse.json` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_ريس_فور_ستاتوس` | `aiosonic.client.HttpResponse.raise_for_status` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_كونتينت` | `aiosonic.client.HttpResponse.content` | دالة |
| `يوسونيك_كلينت_هتب_ريسبونس_نص` | `aiosonic.client.HttpResponse.text` | دالة |
| `يوسونيك_كلينت_هتب_هيديرس` | `aiosonic.client.HttpHeaders` | دالة |
| `يوسونيك_كومبريسيون_باونديد_ديكومبريسور` | `aiosonic.compression.BoundedDecompressor` | دالة |
| `يوسونيك_كومبريسيون_باونديد_ديكومبريسور_فلوش` | `aiosonic.compression.BoundedDecompressor.flush` | دالة |
| `يوسونيك_كومبريسيون_باونديد_ديكومبريسور_فيد` | `aiosonic.compression.BoundedDecompressor.feed` | دالة |
| `يوسونيك_كومبريسيون_جلب_ديكومبريسور` | `aiosonic.compression.get_decompressor` | دالة |
| `يوسونيك_كومبريسيون_ديكومبريس_باونديد` | `aiosonic.compression.decompress_bounded` | دالة |
| `يوسونيك_كومبريسيون_ديكومبريس_بودي` | `aiosonic.compression.decompress_body` | دالة |
| `يوسونيك_كونيكتورس_TCP_كونيكتور` | `aiosonic.connectors.TCPConnector` | دالة |
| `يوسونيك_كونيكتورس_TCP_كونيكتور_اكوير` | `aiosonic.connectors.TCPConnector.acquire` | دالة |
| `يوسونيك_كونيكتورس_TCP_كونيكتور_انتظار_فري_بول` | `aiosonic.connectors.TCPConnector.wait_free_pool` | دالة |
| `يوسونيك_كونيكتورس_TCP_كونيكتور_بعد_اكوير` | `aiosonic.connectors.TCPConnector.after_acquire` | دالة |
| `يوسونيك_كونيكتورس_TCP_كونيكتور_ريليس` | `aiosonic.connectors.TCPConnector.release` | دالة |
| `يوسونيك_كونيكتورس_TCP_كونيكتور_كلينوب` | `aiosonic.connectors.TCPConnector.cleanup` | دالة |
| `يوسونيك_كونيكتيون_جلب_افتراضي_سل_كونتيكست` | `aiosonic.connection.get_default_ssl_context` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون` | `aiosonic.connection.Connection` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_أغلق` | `aiosonic.connection.Connection.close` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_اقرأ` | `aiosonic.connection.Connection.read` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_اكتب` | `aiosonic.connection.Connection.write` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_بلوك_ونتيل_اقرأ_تشونكس` | `aiosonic.connection.Connection.block_until_read_chunks` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_ريدلين` | `aiosonic.connection.Connection.readline` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_ريدونتيل` | `aiosonic.connection.Connection.readuntil` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_ريديكساكتلي` | `aiosonic.connection.Connection.readexactly` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_ريليس` | `aiosonic.connection.Connection.release` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_ريوس` | `aiosonic.connection.Connection.reuse` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_كونيكت` | `aiosonic.connection.Connection.connect` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_كيب_اليف` | `aiosonic.connection.Connection.keep_alive` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_هتب_2_ريكويست` | `aiosonic.connection.Connection.http2_request` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_وبجراد` | `aiosonic.connection.Connection.upgrade` | دالة |
| `يوسونيك_كونيكتيون_كونيكتيون_ينسور_ريليسيد` | `aiosonic.connection.Connection.ensure_released` | دالة |
| `يوسونيك_مهلة_تيمياوتس` | `aiosonic.timeout.Timeouts` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_فورم` | `aiosonic.multipart.MultipartForm` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_فورم_أضف_فيلد` | `aiosonic.multipart.MultipartForm.add_field` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_فورم_أضف_ملف` | `aiosonic.multipart.MultipartForm.add_file` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_فورم_جلب_بودي_حجم` | `aiosonic.multipart.MultipartForm.get_body_size` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_فورم_جلب_بوفير` | `aiosonic.multipart.MultipartForm.get_buffer` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_فورم_جلب_هيديرس` | `aiosonic.multipart.MultipartForm.get_headers` | دالة |
| `يوسونيك_مولتيبارت_مولتيبارت_ملف` | `aiosonic.multipart.MultipartFile` | دالة |
| `يوسونيك_هتب_2_هتب_2_إعداد` | `aiosonic.http2.Http2Config` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير` | `aiosonic.http2.Http2Handler` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير_تشيك_إلى_اكتب` | `aiosonic.http2.Http2Handler.check_to_write` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير_ريدير_ت` | `aiosonic.http2.Http2Handler.reader_t` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير_ريكويست` | `aiosonic.http2.Http2Handler.request` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير_سيند_بودي` | `aiosonic.http2.Http2Handler.send_body` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير_كلينوب` | `aiosonic.http2.Http2Handler.cleanup` | دالة |
| `يوسونيك_هتب_2_هتب_2_هاندلير_هاندل_يفينتس` | `aiosonic.http2.Http2Handler.handle_events` | دالة |
| `يوسونيك_هتب_بارسير_أضف_هيدير` | `aiosonic.http_parser.add_header` | دالة |
| `يوسونيك_هتب_بارسير_أضف_هيديرس` | `aiosonic.http_parser.add_headers` | دالة |
| `يوسونيك_هتب_بارسير_بارس_هيديرس_مكرر` | `aiosonic.http_parser.parse_headers_iterator` | دالة |
| `يوسونيك_هتب_بارسير_سيتوب_بودي_ريكويست` | `aiosonic.http_parser.setup_body_request` | دالة |
| `يوسونيك_هتب_بارسير_فاليدات_هيدير` | `aiosonic.http_parser.validate_header` | دالة |
| `يوسونيك_هتب_بارسير_هيديرس_مكرر` | `aiosonic.http_parser.headers_iterator` | دالة |
| `يوسونيك_هتبكس_كلينت_إلى_بروكسي` | `aiosonic.httpx_client.to_proxy` | دالة |
| `يوسونيك_هتبكس_كلينت_إلى_تيمياوتس` | `aiosonic.httpx_client.to_timeouts` | دالة |
| `يوسونيك_هتبكس_كلينت_اسينك_كلينت` | `aiosonic.httpx_client.AsyncClient` | دالة |
| `يوسونيك_هتبكس_كلينت_اسينك_كلينت_اكلوس` | `aiosonic.httpx_client.AsyncClient.aclose` | دالة |
| `يوسونيك_هتبكس_كلينت_اسينك_كلينت_بروسيس_ريكويست` | `aiosonic.httpx_client.AsyncClient.process_request` | دالة |
| `يوسونيك_هتبكس_كلينت_اسينك_كلينت_تدفق` | `aiosonic.httpx_client.AsyncClient.stream` | دالة |
| `يوسونيك_هتبكس_كلينت_اسينك_كلينت_ريكويست` | `aiosonic.httpx_client.AsyncClient.request` | دالة |
| `يوسونيك_هتبكس_كلينت_اسينك_كلينت_ميرج_هيديرس` | `aiosonic.httpx_client.AsyncClient.merge_headers` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس` | `aiosonic.httpx_client.Response` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_اريد` | `aiosonic.httpx_client.Response.aread` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_اكلوس` | `aiosonic.httpx_client.Response.aclose` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_جسون` | `aiosonic.httpx_client.Response.json` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_ريس_فور_ستاتوس` | `aiosonic.httpx_client.Response.raise_for_status` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_يتير_أسطر` | `aiosonic.httpx_client.Response.aiter_lines` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_يتير_بايتات` | `aiosonic.httpx_client.Response.aiter_bytes` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_يتير_راو` | `aiosonic.httpx_client.Response.aiter_raw` | دالة |
| `يوسونيك_هتبكس_كلينت_ريسبونس_يتير_نص` | `aiosonic.httpx_client.Response.aiter_text` | دالة |
| `يوسونيك_هتبكس_كلينت_ريكويست` | `aiosonic.httpx_client.Request` | دالة |
| `يوسونيك_هتبكس_كلينت_وس_كلينت_افتراضي` | `aiosonic.httpx_client.UseClientDefault` | دالة |
| `يوسونيك_وتيلس_اربط_ورل` | `aiosonic.utils.join_url` | دالة |
| `يوسونيك_وتيلس_افتراضي_بورت` | `aiosonic.utils.default_port` | دالة |
| `يوسونيك_وتيلس_بارس_لينك_هيدير` | `aiosonic.utils.parse_link_header` | دالة |
| `يوسونيك_وتيلس_ميرج_بارامس` | `aiosonic.utils.merge_params` | دالة |
| `يوسونيك_وتيلس_ورل_ويثاوت_وسيرينفو` | `aiosonic.utils.url_without_userinfo` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_بروتوكول_هاندلير` | `aiosonic.web_socket_client.ProtocolHandler` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_بروتوكول_هاندلير_ديكود` | `aiosonic.web_socket_client.ProtocolHandler.decode` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_بروتوكول_هاندلير_ينكود` | `aiosonic.web_socket_client.ProtocolHandler.encode` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ميساج` | `aiosonic.web_socket_client.Message` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ميساج_إنشاء_بيناري` | `aiosonic.web_socket_client.Message.create_binary` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ميساج_إنشاء_نص` | `aiosonic.web_socket_client.Message.create_text` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ميساج_نوع` | `aiosonic.web_socket_client.MessageType` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كلينت` | `aiosonic.web_socket_client.WebSocketClient` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كلينت_كونيكت` | `aiosonic.web_socket_client.WebSocketClient.connect` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون` | `aiosonic.web_socket_client.WebSocketConnection` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_أغلق` | `aiosonic.web_socket_client.WebSocketConnection.close` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_إيقاف_كيب_اليف` | `aiosonic.web_socket_client.WebSocketConnection.stop_keep_alive` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_بدء_كيب_اليف` | `aiosonic.web_socket_client.WebSocketConnection.start_keep_alive` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_بينج` | `aiosonic.web_socket_client.WebSocketConnection.ping` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_ريسيف_بايتات` | `aiosonic.web_socket_client.WebSocketConnection.receive_bytes` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_ريسيف_بروتوكول` | `aiosonic.web_socket_client.WebSocketConnection.receive_protocol` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_ريسيف_بونج` | `aiosonic.web_socket_client.WebSocketConnection.receive_pong` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_ريسيف_جسون` | `aiosonic.web_socket_client.WebSocketConnection.receive_json` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_ريسيف_نص` | `aiosonic.web_socket_client.WebSocketConnection.receive_text` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_سيند_بايتات` | `aiosonic.web_socket_client.WebSocketConnection.send_bytes` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_سيند_بروتوكول` | `aiosonic.web_socket_client.WebSocketConnection.send_protocol` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_سيند_جسون` | `aiosonic.web_socket_client.WebSocketConnection.send_json` | دالة |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_سيند_نص` | `aiosonic.web_socket_client.WebSocketConnection.send_text` | دالة |
| `يوسونيك_يكسيبتيونس_HTTP_ستاتوس_خطأ` | `aiosonic.exceptions.HTTPStatusError` | دالة |
| `يوسونيك_يكسيبتيونس_SSE_بارسينج_خطأ` | `aiosonic.exceptions.SSEParsingError` | دالة |
| `يوسونيك_يكسيبتيونس_SSE_كونيكتيون_خطأ` | `aiosonic.exceptions.SSEConnectionError` | دالة |
| `يوسونيك_يكسيبتيونس_أساس_مهلة` | `aiosonic.exceptions.BaseTimeout` | دالة |
| `يوسونيك_يكسيبتيونس_أقصى_ريديريكتس` | `aiosonic.exceptions.MaxRedirects` | دالة |
| `يوسونيك_يكسيبتيونس_اقرأ_مهلة` | `aiosonic.exceptions.ReadTimeout` | دالة |
| `يوسونيك_يكسيبتيونس_تدفق_كونسوميد` | `aiosonic.exceptions.StreamConsumed` | دالة |
| `يوسونيك_يكسيبتيونس_ديكومبريسيون_خطأ` | `aiosonic.exceptions.DecompressionError` | دالة |
| `يوسونيك_يكسيبتيونس_ريسبونس_نوت_اقرأ` | `aiosonic.exceptions.ResponseNotRead` | دالة |
| `يوسونيك_يكسيبتيونس_ريكويست_مهلة` | `aiosonic.exceptions.RequestTimeout` | دالة |
| `يوسونيك_يكسيبتيونس_كونيكت_مهلة` | `aiosonic.exceptions.ConnectTimeout` | دالة |
| `يوسونيك_يكسيبتيونس_كونيكتيون_بول_اكوير_مهلة` | `aiosonic.exceptions.ConnectionPoolAcquireTimeout` | دالة |
| `يوسونيك_يكسيبتيونس_كونيكتيون_ديسكونيكتيد` | `aiosonic.exceptions.ConnectionDisconnected` | دالة |
| `يوسونيك_يكسيبتيونس_ميسينج_ريدير_استثناء` | `aiosonic.exceptions.MissingReaderException` | دالة |
| `يوسونيك_يكسيبتيونس_ميسينج_وريتير_استثناء` | `aiosonic.exceptions.MissingWriterException` | دالة |
| `يوسونيك_يكسيبتيونس_ميسينج_يفينت` | `aiosonic.exceptions.MissingEvent` | دالة |
| `يوسونيك_يكسيبتيونس_هتب_بارسينج_خطأ` | `aiosonic.exceptions.HttpParsingError` | دالة |
| `يوسونيك_يكسيبتيونس_ويب_سوكيت_ميساج_تو_بيج` | `aiosonic.exceptions.WebSocketMessageTooBig` | دالة |
| `يوسونيك_يكسيبتيونس_يوسونيك_خطأ` | `aiosonic.exceptions.AiosonicError` | دالة |
| `يوسونيك_CRLF` | `aiosonic.CRLF` | ثابت |
| `يوسونيك_افتراضي_MAX_MSG_SIZE` | `aiosonic.DEFAULT_MAX_MSG_SIZE` | ثابت |
| `يوسونيك_افتراضي_MAX_ديكومبريسيد_SIZE` | `aiosonic.DEFAULT_MAX_DECOMPRESSED_SIZE` | ثابت |
| `يوسونيك_اوث_TYPE_تشيكينج` | `aiosonic.auth.TYPE_CHECKING` | ثابت |
| `يوسونيك_فيرسيون` | `aiosonic.VERSION` | ثابت |
| `يوسونيك_فيرسيون_فيرسيون` | `aiosonic.version.VERSION` | ثابت |
| `يوسونيك_كلينت_CRLF` | `aiosonic.client.CRLF` | ثابت |
| `يوسونيك_كلينت_افتراضي_MAX_ديكومبريسيد_SIZE` | `aiosonic.client.DEFAULT_MAX_DECOMPRESSED_SIZE` | ثابت |
| `يوسونيك_كلينت_فيرسيون` | `aiosonic.client.VERSION` | ثابت |
| `يوسونيك_كومبريسيون_GZIP_WBITS` | `aiosonic.compression.GZIP_WBITS` | ثابت |
| `يوسونيك_كومبريسيون_MAX_WBITS` | `aiosonic.compression.MAX_WBITS` | ثابت |
| `يوسونيك_كومبريسيون_افتراضي_MAX_ديكومبريسيد_SIZE` | `aiosonic.compression.DEFAULT_MAX_DECOMPRESSED_SIZE` | ثابت |
| `يوسونيك_كومبريسيون_ديفلات_WBITS` | `aiosonic.compression.DEFLATE_WBITS` | ثابت |
| `يوسونيك_كونيكتورس_TYPE_تشيكينج` | `aiosonic.connectors.TYPE_CHECKING` | ثابت |
| `يوسونيك_هتب_2_TYPE_تشيكينج` | `aiosonic.http2.TYPE_CHECKING` | ثابت |
| `يوسونيك_هتب_بارسير_TYPE_تشيكينج` | `aiosonic.http_parser.TYPE_CHECKING` | ثابت |
| `يوسونيك_هتبكس_كلينت_افتراضي_MAX_ريديريكتس` | `aiosonic.httpx_client.DEFAULT_MAX_REDIRECTS` | ثابت |
| `يوسونيك_هتبكس_كلينت_افتراضي_مهلة` | `aiosonic.httpx_client.DEFAULT_TIMEOUT` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_CRLF` | `aiosonic.web_socket_client.CRLF` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_افتراضي_MAX_MSG_SIZE` | `aiosonic.web_socket_client.DEFAULT_MAX_MSG_SIZE` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_وبكود_CLOSE` | `aiosonic.web_socket_client.WebSocketConnection.OPCODE_CLOSE` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_وبكود_PING` | `aiosonic.web_socket_client.WebSocketConnection.OPCODE_PING` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_وبكود_PONG` | `aiosonic.web_socket_client.WebSocketConnection.OPCODE_PONG` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_وبكود_TEXT` | `aiosonic.web_socket_client.WebSocketConnection.OPCODE_TEXT` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_وبكود_بيناري` | `aiosonic.web_socket_client.WebSocketConnection.OPCODE_BINARY` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويب_سوكيت_كونيكتيون_وبكود_كونتينواتيون` | `aiosonic.web_socket_client.WebSocketConnection.OPCODE_CONTINUATION` | ثابت |
| `يوسونيك_ويب_سوكيت_كلينت_ويبسوكيت_GUID` | `aiosonic.web_socket_client.WEBSOCKET_GUID` | ثابت |
| `يوسونيك_ويبسوكيت_GUID` | `aiosonic.WEBSOCKET_GUID` | ثابت |
| `يوسونيك_يكسيبتيونس_TYPE_تشيكينج` | `aiosonic.exceptions.TYPE_CHECKING` | ثابت |
