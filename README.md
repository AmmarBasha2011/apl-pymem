Last updated: 2026-12-07

# مكتبة pymem للغة APL

مكتبة pymem للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pymem`.

## التثبيت

```
عمار مكتبة تحميل pymem
```

أو من داخل مشروعك:

```apl
استورد pymem
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pymem`، فلازم تكون متسطبة:

```
pip install Pymem
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 152، الثوابت: 61).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيميم_استثناء_بروسيس_خطأ` | `pymem.exception.ProcessError` | دالة |
| `بيميم_استثناء_بروسيس_نوت_فاوند` | `pymem.exception.ProcessNotFound` | دالة |
| `بيميم_استثناء_بيميم_اليجنمينت_خطأ` | `pymem.exception.PymemAlignmentError` | دالة |
| `بيميم_استثناء_بيميم_خطأ` | `pymem.exception.PymemError` | دالة |
| `بيميم_استثناء_بيميم_ميموري_خطأ` | `pymem.exception.PymemMemoryError` | دالة |
| `بيميم_استثناء_بيميم_نوع_خطأ` | `pymem.exception.PymemTypeError` | دالة |
| `بيميم_استثناء_كاولد_نوت_افتح_بروسيس` | `pymem.exception.CouldNotOpenProcess` | دالة |
| `بيميم_استثناء_ميموري_اقرأ_خطأ` | `pymem.exception.MemoryReadError` | دالة |
| `بيميم_استثناء_ميموري_اكتب_خطأ` | `pymem.exception.MemoryWriteError` | دالة |
| `بيميم_استثناء_وين_API_خطأ` | `pymem.exception.WinAPIError` | دالة |
| `بيميم_باتيرن_باتيرن_سكان_كل` | `pymem.pattern.pattern_scan_all` | دالة |
| `بيميم_باتيرن_باتيرن_سكان_مودول` | `pymem.pattern.pattern_scan_module` | دالة |
| `بيميم_باتيرن_سكان_باتيرن_باج` | `pymem.pattern.scan_pattern_page` | دالة |
| `بيميم_بتيبيس_ريموت_بوينتير` | `pymem.ptypes.RemotePointer` | دالة |
| `بيميم_بروسيس_أساس_مودول` | `pymem.process.base_module` | دالة |
| `بيميم_بروسيس_أغلق_هاندل` | `pymem.process.close_handle` | دالة |
| `بيميم_بروسيس_افتح` | `pymem.process.open` | دالة |
| `بيميم_بروسيس_افتح_ثريد` | `pymem.process.open_thread` | دالة |
| `بيميم_بروسيس_افتح_مين_ثريد` | `pymem.process.open_main_thread` | دالة |
| `بيميم_بروسيس_بروسيس_فروم_اسم` | `pymem.process.process_from_name` | دالة |
| `بيميم_بروسيس_بروسيس_فروم_يد` | `pymem.process.process_from_id` | دالة |
| `بيميم_بروسيس_جلب_بروسيس_توكين` | `pymem.process.get_process_token` | دالة |
| `بيميم_بروسيس_جلب_بيثون_دل` | `pymem.process.get_python_dll` | دالة |
| `بيميم_بروسيس_جلب_لويد` | `pymem.process.get_luid` | دالة |
| `بيميم_بروسيس_ضبط_ديبوج_بريفيليج` | `pymem.process.set_debug_privilege` | دالة |
| `بيميم_بروسيس_قائمة_بروسيسيس` | `pymem.process.list_processes` | دالة |
| `بيميم_بروسيس_مودول_فروم_اسم` | `pymem.process.module_from_name` | دالة |
| `بيميم_بروسيس_هل_64_بيت` | `pymem.process.is_64_bit` | دالة |
| `بيميم_بروسيس_هل_و_64` | `pymem.process.is_wow64` | دالة |
| `بيميم_بروسيس_ينجيكت_دل_فروم_انسي` | `pymem.process.inject_dll_from_ansi` | دالة |
| `بيميم_بروسيس_ينجيكت_دل_فروم_مسار` | `pymem.process.inject_dll_from_path` | دالة |
| `بيميم_بروسيس_ينوم_بروسيس_ثريد` | `pymem.process.enum_process_thread` | دالة |
| `بيميم_بروسيس_ينوم_بروسيس_مودول` | `pymem.process.enum_process_module` | دالة |
| `بيميم_بيميم` | `pymem.Pymem` | دالة |
| `بيميم_بيميم_أغلق_بروسيس` | `pymem.Pymem.close_process` | دالة |
| `بيميم_بيميم_افتح_بروسيس_فروم_اسم` | `pymem.Pymem.open_process_from_name` | دالة |
| `بيميم_بيميم_افتح_بروسيس_فروم_يد` | `pymem.Pymem.open_process_from_id` | دالة |
| `بيميم_بيميم_اقرأ_بايتات` | `pymem.Pymem.read_bytes` | دالة |
| `بيميم_بيميم_اقرأ_حرف` | `pymem.Pymem.read_char` | دالة |
| `بيميم_بيميم_اقرأ_داوبل` | `pymem.Pymem.read_double` | دالة |
| `بيميم_بيميم_اقرأ_شورت` | `pymem.Pymem.read_short` | دالة |
| `بيميم_بيميم_اقرأ_صحيح` | `pymem.Pymem.read_int` | دالة |
| `بيميم_بيميم_اقرأ_عشري` | `pymem.Pymem.read_float` | دالة |
| `بيميم_بيميم_اقرأ_كتيب` | `pymem.Pymem.read_ctype` | دالة |
| `بيميم_بيميم_اقرأ_لونج` | `pymem.Pymem.read_long` | دالة |
| `بيميم_بيميم_اقرأ_لونجلونج` | `pymem.Pymem.read_longlong` | دالة |
| `بيميم_بيميم_اقرأ_منطقي` | `pymem.Pymem.read_bool` | دالة |
| `بيميم_بيميم_اقرأ_نص` | `pymem.Pymem.read_string` | دالة |
| `بيميم_بيميم_اقرأ_وتشار` | `pymem.Pymem.read_uchar` | دالة |
| `بيميم_بيميم_اقرأ_وشورت` | `pymem.Pymem.read_ushort` | دالة |
| `بيميم_بيميم_اقرأ_ولونج` | `pymem.Pymem.read_ulong` | دالة |
| `بيميم_بيميم_اقرأ_ولونجلونج` | `pymem.Pymem.read_ulonglong` | دالة |
| `بيميم_بيميم_اقرأ_وينت` | `pymem.Pymem.read_uint` | دالة |
| `بيميم_بيميم_اكتب_بايتات` | `pymem.Pymem.write_bytes` | دالة |
| `بيميم_بيميم_اكتب_حرف` | `pymem.Pymem.write_char` | دالة |
| `بيميم_بيميم_اكتب_داوبل` | `pymem.Pymem.write_double` | دالة |
| `بيميم_بيميم_اكتب_شورت` | `pymem.Pymem.write_short` | دالة |
| `بيميم_بيميم_اكتب_صحيح` | `pymem.Pymem.write_int` | دالة |
| `بيميم_بيميم_اكتب_عشري` | `pymem.Pymem.write_float` | دالة |
| `بيميم_بيميم_اكتب_كتيب` | `pymem.Pymem.write_ctype` | دالة |
| `بيميم_بيميم_اكتب_لونج` | `pymem.Pymem.write_long` | دالة |
| `بيميم_بيميم_اكتب_لونجلونج` | `pymem.Pymem.write_longlong` | دالة |
| `بيميم_بيميم_اكتب_منطقي` | `pymem.Pymem.write_bool` | دالة |
| `بيميم_بيميم_اكتب_نص` | `pymem.Pymem.write_string` | دالة |
| `بيميم_بيميم_اكتب_وتشار` | `pymem.Pymem.write_uchar` | دالة |
| `بيميم_بيميم_اكتب_وشورت` | `pymem.Pymem.write_ushort` | دالة |
| `بيميم_بيميم_اكتب_ولونج` | `pymem.Pymem.write_ulong` | دالة |
| `بيميم_بيميم_اكتب_ولونجلونج` | `pymem.Pymem.write_ulonglong` | دالة |
| `بيميم_بيميم_اكتب_وينت` | `pymem.Pymem.write_uint` | دالة |
| `بيميم_بيميم_الوكات` | `pymem.Pymem.allocate` | دالة |
| `بيميم_بيميم_باتيرن_سكان_كل` | `pymem.Pymem.pattern_scan_all` | دالة |
| `بيميم_بيميم_باتيرن_سكان_مودول` | `pymem.Pymem.pattern_scan_module` | دالة |
| `بيميم_بيميم_بدء_ثريد` | `pymem.Pymem.start_thread` | دالة |
| `بيميم_بيميم_تشيك_و_64` | `pymem.Pymem.check_wow64` | دالة |
| `بيميم_بيميم_ريسولف_وفسيتس` | `pymem.Pymem.resolve_offsets` | دالة |
| `بيميم_بيميم_فري` | `pymem.Pymem.free` | دالة |
| `بيميم_بيميم_قائمة_مودوليس` | `pymem.Pymem.list_modules` | دالة |
| `بيميم_بيميم_هل_64_بيت` | `pymem.Pymem.is_64_bit` | دالة |
| `بيميم_بيميم_ينجيكت_بيثون_شيلكود` | `pymem.Pymem.inject_python_shellcode` | دالة |
| `بيميم_بيميم_ينجيكت_بيثون_ينتيربريتير` | `pymem.Pymem.inject_python_interpreter` | دالة |
| `بيميم_ثريد_ثريد` | `pymem.thread.Thread` | دالة |
| `بيميم_ديسابل_ديبريكاتيد_وارنينجس` | `pymem.disable_deprecated_warnings` | دالة |
| `بيميم_ريساورسيس_ادفابي_32_موك_وبجيكت` | `pymem.ressources.advapi32.MockObject` | دالة |
| `بيميم_ريساورسيس_بسابي_موك_وبجيكت` | `pymem.ressources.psapi.MockObject` | دالة |
| `بيميم_ريساورسيس_ستروكتور_LUID` | `pymem.ressources.structure.LUID` | دالة |
| `بيميم_ريساورسيس_ستروكتور_LUID_AND_اتريبوتيس` | `pymem.ressources.structure.LUID_AND_ATTRIBUTES` | دالة |
| `بيميم_ريساورسيس_ستروكتور_LUID_AND_اتريبوتيس_جلب_اسم` | `pymem.ressources.structure.LUID_AND_ATTRIBUTES.get_name` | دالة |
| `بيميم_ريساورسيس_ستروكتور_LUID_AND_اتريبوتيس_هل_ينابليد` | `pymem.ressources.structure.LUID_AND_ATTRIBUTES.is_enabled` | دالة |
| `بيميم_ريساورسيس_ستروكتور_LUID_AND_اتريبوتيس_ينابل` | `pymem.ressources.structure.LUID_AND_ATTRIBUTES.enable` | دالة |
| `بيميم_ريساورسيس_ستروكتور_NT_TIB` | `pymem.ressources.structure.NT_TIB` | دالة |
| `بيميم_ريساورسيس_ستروكتور_SE_TOKEN_بريفيليج` | `pymem.ressources.structure.SE_TOKEN_PRIVILEGE` | دالة |
| `بيميم_ريساورسيس_ستروكتور_SMALL_TEB` | `pymem.ressources.structure.SMALL_TEB` | دالة |
| `بيميم_ريساورسيس_ستروكتور_TIB_UNION` | `pymem.ressources.structure.TIB_UNION` | دالة |
| `بيميم_ريساورسيس_ستروكتور_TOKEN` | `pymem.ressources.structure.TOKEN` | دالة |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_بريفيليجيس` | `pymem.ressources.structure.TOKEN_PRIVILEGES` | دالة |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_بريفيليجيس_جلب_اري` | `pymem.ressources.structure.TOKEN_PRIVILEGES.get_array` | دالة |
| `بيميم_ريساورسيس_ستروكتور_بروسيس` | `pymem.ressources.structure.PROCESS` | دالة |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_ينتري_32` | `pymem.ressources.structure.ProcessEntry32` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ثريد_BASIC_ينفورماتيون` | `pymem.ressources.structure.THREAD_BASIC_INFORMATION` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ثريد_كونتيكست` | `pymem.ressources.structure.ThreadContext` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ثريد_ينتري_32` | `pymem.ressources.structure.ThreadEntry32` | دالة |
| `بيميم_ريساورسيس_ستروكتور_سيستيم_INFO` | `pymem.ressources.structure.SYSTEM_INFO` | دالة |
| `بيميم_ريساورسيس_ستروكتور_سيكوريتي_اتريبوتيس` | `pymem.ressources.structure.SECURITY_ATTRIBUTES` | دالة |
| `بيميم_ريساورسيس_ستروكتور_فلوتينج_SAVE_AREA` | `pymem.ressources.structure.FLOATING_SAVE_AREA` | دالة |
| `بيميم_ريساورسيس_ستروكتور_فيليتيم` | `pymem.ressources.structure.FILETIME` | دالة |
| `بيميم_ريساورسيس_ستروكتور_كلينت_ID` | `pymem.ressources.structure.CLIENT_ID` | دالة |
| `بيميم_ريساورسيس_ستروكتور_مودول_ينتري_32` | `pymem.ressources.structure.ModuleEntry32` | دالة |
| `بيميم_ريساورسيس_ستروكتور_مودولينفو` | `pymem.ressources.structure.MODULEINFO` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ميموري_BASIC_ينفورماتيون32` | `pymem.ressources.structure.MEMORY_BASIC_INFORMATION32` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ميموري_BASIC_ينفورماتيون64` | `pymem.ressources.structure.MEMORY_BASIC_INFORMATION64` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ميموري_STATE` | `pymem.ressources.structure.MEMORY_STATE` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ميموري_TYPES` | `pymem.ressources.structure.MEMORY_TYPES` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون` | `pymem.ressources.structure.MEMORY_PROTECTION` | دالة |
| `بيميم_ريساورسيس_ستروكتور_ينوم_بروسيس_مودول_EX` | `pymem.ressources.structure.EnumProcessModuleEX` | دالة |
| `بيميم_ريساورسيس_كيرنيل_32_موك_وبجيكت` | `pymem.ressources.kernel32.MockObject` | دالة |
| `بيميم_ريساورسيس_موك_وبجيكت` | `pymem.ressources.MockObject` | دالة |
| `بيميم_ريساورسيس_نتدل_موك_وبجيكت` | `pymem.ressources.ntdll.MockObject` | دالة |
| `بيميم_ميموري_اقرأ_بايتات` | `pymem.memory.read_bytes` | دالة |
| `بيميم_ميموري_اقرأ_حرف` | `pymem.memory.read_char` | دالة |
| `بيميم_ميموري_اقرأ_داوبل` | `pymem.memory.read_double` | دالة |
| `بيميم_ميموري_اقرأ_شورت` | `pymem.memory.read_short` | دالة |
| `بيميم_ميموري_اقرأ_صحيح` | `pymem.memory.read_int` | دالة |
| `بيميم_ميموري_اقرأ_عشري` | `pymem.memory.read_float` | دالة |
| `بيميم_ميموري_اقرأ_كتيب` | `pymem.memory.read_ctype` | دالة |
| `بيميم_ميموري_اقرأ_لونج` | `pymem.memory.read_long` | دالة |
| `بيميم_ميموري_اقرأ_لونجلونج` | `pymem.memory.read_longlong` | دالة |
| `بيميم_ميموري_اقرأ_منطقي` | `pymem.memory.read_bool` | دالة |
| `بيميم_ميموري_اقرأ_نص` | `pymem.memory.read_string` | دالة |
| `بيميم_ميموري_اقرأ_وتشار` | `pymem.memory.read_uchar` | دالة |
| `بيميم_ميموري_اقرأ_وشورت` | `pymem.memory.read_ushort` | دالة |
| `بيميم_ميموري_اقرأ_ولونج` | `pymem.memory.read_ulong` | دالة |
| `بيميم_ميموري_اقرأ_ولونجلونج` | `pymem.memory.read_ulonglong` | دالة |
| `بيميم_ميموري_اقرأ_وينت` | `pymem.memory.read_uint` | دالة |
| `بيميم_ميموري_اكتب_بايتات` | `pymem.memory.write_bytes` | دالة |
| `بيميم_ميموري_اكتب_حرف` | `pymem.memory.write_char` | دالة |
| `بيميم_ميموري_اكتب_داوبل` | `pymem.memory.write_double` | دالة |
| `بيميم_ميموري_اكتب_شورت` | `pymem.memory.write_short` | دالة |
| `بيميم_ميموري_اكتب_صحيح` | `pymem.memory.write_int` | دالة |
| `بيميم_ميموري_اكتب_عشري` | `pymem.memory.write_float` | دالة |
| `بيميم_ميموري_اكتب_كتيب` | `pymem.memory.write_ctype` | دالة |
| `بيميم_ميموري_اكتب_لونج` | `pymem.memory.write_long` | دالة |
| `بيميم_ميموري_اكتب_لونجلونج` | `pymem.memory.write_longlong` | دالة |
| `بيميم_ميموري_اكتب_منطقي` | `pymem.memory.write_bool` | دالة |
| `بيميم_ميموري_اكتب_نص` | `pymem.memory.write_string` | دالة |
| `بيميم_ميموري_اكتب_وتشار` | `pymem.memory.write_uchar` | دالة |
| `بيميم_ميموري_اكتب_وشورت` | `pymem.memory.write_ushort` | دالة |
| `بيميم_ميموري_اكتب_ولونج` | `pymem.memory.write_ulong` | دالة |
| `بيميم_ميموري_اكتب_ولونجلونج` | `pymem.memory.write_ulonglong` | دالة |
| `بيميم_ميموري_اكتب_وينت` | `pymem.memory.write_uint` | دالة |
| `بيميم_ميموري_الوكات_ميموري` | `pymem.memory.allocate_memory` | دالة |
| `بيميم_ميموري_فري_ميموري` | `pymem.memory.free_memory` | دالة |
| `بيميم_ميموري_فيرتوال_كويري` | `pymem.memory.virtual_query` | دالة |
| `بيميم_ريساورسيس_ستروكتور_MAX_مودول_نامي32` | `pymem.ressources.structure.MAX_MODULE_NAME32` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_PTR_SIZE` | `pymem.ressources.structure.PTR_SIZE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_SE_TOKEN_بريفيليج_SE_بريفيليج_USED_FOR_اكسيس` | `pymem.ressources.structure.SE_TOKEN_PRIVILEGE.SE_PRIVILEGE_USED_FOR_ACCESS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_SE_TOKEN_بريفيليج_SE_بريفيليج_ريموفيد` | `pymem.ressources.structure.SE_TOKEN_PRIVILEGE.SE_PRIVILEGE_REMOVED` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_SE_TOKEN_بريفيليج_SE_بريفيليج_ينابليد` | `pymem.ressources.structure.SE_TOKEN_PRIVILEGE.SE_PRIVILEGE_ENABLED` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_SE_TOKEN_بريفيليج_SE_بريفيليج_ينابليد_BY_افتراضي` | `pymem.ressources.structure.SE_TOKEN_PRIVILEGE.SE_PRIVILEGE_ENABLED_BY_DEFAULT` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_SIZE_OF_80387_ريجيستيرس` | `pymem.ressources.structure.SIZE_OF_80387_REGISTERS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_ALL_اكسيس` | `pymem.ressources.structure.TOKEN.TOKEN_ALL_ACCESS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_QUERY` | `pymem.ressources.structure.TOKEN.TOKEN_QUERY` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_QUERY_ساورك` | `pymem.ressources.structure.TOKEN.TOKEN_QUERY_SOURCE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_ادجوست_افتراضي` | `pymem.ressources.structure.TOKEN.TOKEN_ADJUST_DEFAULT` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_ادجوست_بريفيليجيس` | `pymem.ressources.structure.TOKEN.TOKEN_ADJUST_PRIVILEGES` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_ادجوست_جراوبس` | `pymem.ressources.structure.TOKEN.TOKEN_ADJUST_GROUPS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_ادجوست_سيسيونيد` | `pymem.ressources.structure.TOKEN.TOKEN_ADJUST_SESSIONID` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_اسيجن_بريماري` | `pymem.ressources.structure.TOKEN.TOKEN_ASSIGN_PRIMARY` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_دوبليكات` | `pymem.ressources.structure.TOKEN.TOKEN_DUPLICATE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_TOKEN_يمبيرسونات` | `pymem.ressources.structure.TOKEN.TOKEN_IMPERSONATE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_TOKEN_ستاندارد_ريغتس_ريكويريد` | `pymem.ressources.structure.TOKEN.STANDARD_RIGHTS_REQUIRED` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_READ_كونترول` | `pymem.ressources.structure.PROCESS.READ_CONTROL` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_WRITE_DAC` | `pymem.ressources.structure.PROCESS.WRITE_DAC` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_WRITE_OWNER` | `pymem.ressources.structure.PROCESS.WRITE_OWNER` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_احذف` | `pymem.ressources.structure.PROCESS.DELETE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_ALL_اكسيس` | `pymem.ressources.structure.PROCESS.PROCESS_ALL_ACCESS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_DUP_هاندل` | `pymem.ressources.structure.PROCESS.PROCESS_DUP_HANDLE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_QUERY_ليميتيد_ينفورماتيون` | `pymem.ressources.structure.PROCESS.PROCESS_QUERY_LIMITED_INFORMATION` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_QUERY_ينفورماتيون` | `pymem.ressources.structure.PROCESS.PROCESS_QUERY_INFORMATION` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_SET_QUOTA` | `pymem.ressources.structure.PROCESS.PROCESS_SET_QUOTA` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_SET_ينفورماتيون` | `pymem.ressources.structure.PROCESS.PROCESS_SET_INFORMATION` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_VM_READ` | `pymem.ressources.structure.PROCESS.PROCESS_VM_READ` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_VM_WRITE` | `pymem.ressources.structure.PROCESS.PROCESS_VM_WRITE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_VM_وبيراتيون` | `pymem.ressources.structure.PROCESS.PROCESS_VM_OPERATION` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_إنشاء_بروسيس` | `pymem.ressources.structure.PROCESS.PROCESS_CREATE_PROCESS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_إنشاء_ثريد` | `pymem.ressources.structure.PROCESS.PROCESS_CREATE_THREAD` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_تيرمينات` | `pymem.ressources.structure.PROCESS.PROCESS_TERMINATE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_بروسيس_سوسبيند_ريسوم` | `pymem.ressources.structure.PROCESS.PROCESS_SUSPEND_RESUME` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_ستاندارد_ريغتس_ريكويريد` | `pymem.ressources.structure.PROCESS.STANDARD_RIGHTS_REQUIRED` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_بروسيس_سينتشرونيز` | `pymem.ressources.structure.PROCESS.SYNCHRONIZE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ماكسيموم_سوبورتيد_يكستينسيون` | `pymem.ressources.structure.MAXIMUM_SUPPORTED_EXTENSION` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_STATE_MEM_FREE` | `pymem.ressources.structure.MEMORY_STATE.MEM_FREE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_STATE_MEM_ديكوميت` | `pymem.ressources.structure.MEMORY_STATE.MEM_DECOMMIT` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_STATE_MEM_ريسيرف` | `pymem.ressources.structure.MEMORY_STATE.MEM_RESERVE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_STATE_MEM_ريليس` | `pymem.ressources.structure.MEMORY_STATE.MEM_RELEASE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_STATE_MEM_كوميت` | `pymem.ressources.structure.MEMORY_STATE.MEM_COMMIT` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_TYPES_MEM_IMAGE` | `pymem.ressources.structure.MEMORY_TYPES.MEM_IMAGE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_TYPES_MEM_بريفات` | `pymem.ressources.structure.MEMORY_TYPES.MEM_PRIVATE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_TYPES_MEM_مابيد` | `pymem.ressources.structure.MEMORY_TYPES.MEM_MAPPED` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_GUARD` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_GUARD` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_ريدوريت` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_READWRITE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_ريدونلي` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_READONLY` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_نوكاتش` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_NOCACHE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_نوكسيس` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_NOACCESS` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_وريتيكوبي` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_WRITECOPY` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_وريتيكومبين` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_WRITECOMBINE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_يكسيكوت` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_EXECUTE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_يكسيكوت_READ` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_EXECUTE_READ` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_يكسيكوت_ريدوريت` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_EXECUTE_READWRITE` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ميموري_بروتيكتيون_PAGE_يكسيكوت_وريتيكوبي` | `pymem.ressources.structure.MEMORY_PROTECTION.PAGE_EXECUTE_WRITECOPY` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ينوم_بروسيس_مودول_EX_LIST_مودوليس_32BIT` | `pymem.ressources.structure.EnumProcessModuleEX.LIST_MODULES_32BIT` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ينوم_بروسيس_مودول_EX_LIST_مودوليس_64BIT` | `pymem.ressources.structure.EnumProcessModuleEX.LIST_MODULES_64BIT` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ينوم_بروسيس_مودول_EX_LIST_مودوليس_ALL` | `pymem.ressources.structure.EnumProcessModuleEX.LIST_MODULES_ALL` | ثابت |
| `بيميم_ريساورسيس_ستروكتور_ينوم_بروسيس_مودول_EX_LIST_مودوليس_افتراضي` | `pymem.ressources.structure.EnumProcessModuleEX.LIST_MODULES_DEFAULT` | ثابت |
