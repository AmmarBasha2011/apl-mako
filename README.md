# مكتبة mako للغة APL

قوالب النصوص. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mako`.

## التثبيت

```
عمار مكتبة تحميل mako
```

أو من داخل مشروعك:

```apl
استورد mako
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mako`، فلازم تكون متسطبة:

```
pip install mako
```

## الكلمات اللي بتضيفها

**238 عنصراً عربياً** (الدوال: 235، الثوابت: 3).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ماكو_است_ارجومينت_قائمة` | `mako.ast.ArgumentList` | دالة |
| `ماكو_است_بيثون_فراجمينت` | `mako.ast.PythonFragment` | دالة |
| `ماكو_است_بيثون_كود` | `mako.ast.PythonCode` | دالة |
| `ماكو_است_فونكتيون_ارجس` | `mako.ast.FunctionArgs` | دالة |
| `ماكو_است_فونكتيون_ديكل` | `mako.ast.FunctionDecl` | دالة |
| `ماكو_است_فونكتيون_ديكل_جلب_ارجومينت_يكسبريسيونس` | `mako.ast.FunctionDecl.get_argument_expressions` | دالة |
| `ماكو_بارسيتري_استدعاء_تاج` | `mako.parsetree.CallTag` | دالة |
| `ماكو_بارسيتري_استدعاء_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.CallTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_استدعاء_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.CallTag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_استدعاء_ناميسباك_تاج` | `mako.parsetree.CallNamespaceTag` | دالة |
| `ماكو_بارسيتري_استدعاء_ناميسباك_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.CallNamespaceTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_استدعاء_ناميسباك_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.CallNamespaceTag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_باج_تاج` | `mako.parsetree.PageTag` | دالة |
| `ماكو_بارسيتري_باج_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.PageTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_بلوك_تاج` | `mako.parsetree.BlockTag` | دالة |
| `ماكو_بارسيتري_بلوك_تاج_جلب_ارجومينت_يكسبريسيونس` | `mako.parsetree.BlockTag.get_argument_expressions` | دالة |
| `ماكو_بارسيتري_بلوك_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.BlockTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_بلوك_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.BlockTag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_تاج` | `mako.parsetree.Tag` | دالة |
| `ماكو_بارسيتري_تاج_جلب_تشيلدرين` | `mako.parsetree.Tag.get_children` | دالة |
| `ماكو_بارسيتري_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.Tag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_تاج_هل_روت` | `mako.parsetree.Tag.is_root` | دالة |
| `ماكو_بارسيتري_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.Tag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_تضمين_تاج` | `mako.parsetree.IncludeTag` | دالة |
| `ماكو_بارسيتري_تضمين_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.IncludeTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_تضمين_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.IncludeTag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_تيمبلات_نود` | `mako.parsetree.TemplateNode` | دالة |
| `ماكو_بارسيتري_تيمبلات_نود_جلب_تشيلدرين` | `mako.parsetree.TemplateNode.get_children` | دالة |
| `ماكو_بارسيتري_ديف_تاج` | `mako.parsetree.DefTag` | دالة |
| `ماكو_بارسيتري_ديف_تاج_جلب_ارجومينت_يكسبريسيونس` | `mako.parsetree.DefTag.get_argument_expressions` | دالة |
| `ماكو_بارسيتري_ديف_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.DefTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_ديف_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.DefTag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_كود` | `mako.parsetree.Code` | دالة |
| `ماكو_بارسيتري_كود_ديكلاريد_يدينتيفيرس` | `mako.parsetree.Code.declared_identifiers` | دالة |
| `ماكو_بارسيتري_كود_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.Code.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_كومينت` | `mako.parsetree.Comment` | دالة |
| `ماكو_بارسيتري_كونترول_سطر` | `mako.parsetree.ControlLine` | دالة |
| `ماكو_بارسيتري_كونترول_سطر_جلب_تشيلدرين` | `mako.parsetree.ControlLine.get_children` | دالة |
| `ماكو_بارسيتري_كونترول_سطر_ديكلاريد_يدينتيفيرس` | `mako.parsetree.ControlLine.declared_identifiers` | دالة |
| `ماكو_بارسيتري_كونترول_سطر_هل_تيرناري` | `mako.parsetree.ControlLine.is_ternary` | دالة |
| `ماكو_بارسيتري_كونترول_سطر_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.ControlLine.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_ناميسباك_تاج` | `mako.parsetree.NamespaceTag` | دالة |
| `ماكو_بارسيتري_ناميسباك_تاج_ديكلاريد_يدينتيفيرس` | `mako.parsetree.NamespaceTag.declared_identifiers` | دالة |
| `ماكو_بارسيتري_نص` | `mako.parsetree.Text` | دالة |
| `ماكو_بارسيتري_نص_تاج` | `mako.parsetree.TextTag` | دالة |
| `ماكو_بارسيتري_نص_تاج_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.TextTag.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_نود` | `mako.parsetree.Node` | دالة |
| `ماكو_بارسيتري_نود_اكسيبت_فيسيتور` | `mako.parsetree.Node.accept_visitor` | دالة |
| `ماكو_بارسيتري_نود_جلب_تشيلدرين` | `mako.parsetree.Node.get_children` | دالة |
| `ماكو_بارسيتري_يكسبريسيون` | `mako.parsetree.Expression` | دالة |
| `ماكو_بارسيتري_يكسبريسيون_ديكلاريد_يدينتيفيرس` | `mako.parsetree.Expression.declared_identifiers` | دالة |
| `ماكو_بارسيتري_يكسبريسيون_ونديكلاريد_يدينتيفيرس` | `mako.parsetree.Expression.undeclared_identifiers` | دالة |
| `ماكو_بارسيتري_ينهيريت_تاج` | `mako.parsetree.InheritTag` | دالة |
| `ماكو_بيبارسير_بارس` | `mako.pyparser.parse` | دالة |
| `ماكو_بيبارسير_بارس_فونك` | `mako.pyparser.ParseFunc` | دالة |
| `ماكو_بيبارسير_بارس_فونك_فيسيت_فونكتيون_ديف` | `mako.pyparser.ParseFunc.visit_FunctionDef` | دالة |
| `ماكو_بيبارسير_جد_صف` | `mako.pyparser.FindTuple` | دالة |
| `ماكو_بيبارسير_جد_صف_فيسيت_صف` | `mako.pyparser.FindTuple.visit_Tuple` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس` | `mako.pyparser.FindIdentifiers` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_اسم` | `mako.pyparser.FindIdentifiers.visit_Name` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_اسيجن` | `mako.pyparser.FindIdentifiers.visit_Assign` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_جينيراتور_يكسب` | `mako.pyparser.FindIdentifiers.visit_GeneratorExp` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_ضبط_كومب` | `mako.pyparser.FindIdentifiers.visit_SetComp` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_فور` | `mako.pyparser.FindIdentifiers.visit_For` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_فونكتيون_ديف` | `mako.pyparser.FindIdentifiers.visit_FunctionDef` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_قائمة_كومب` | `mako.pyparser.FindIdentifiers.visit_ListComp` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_قاموس_كومب` | `mako.pyparser.FindIdentifiers.visit_DictComp` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_كلاس_ديف` | `mako.pyparser.FindIdentifiers.visit_ClassDef` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_لامبدا` | `mako.pyparser.FindIdentifiers.visit_Lambda` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_يكسيبت_هاندلير` | `mako.pyparser.FindIdentifiers.visit_ExceptHandler` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_يمبورت` | `mako.pyparser.FindIdentifiers.visit_Import` | دالة |
| `ماكو_بيبارسير_جد_يدينتيفيرس_فيسيت_يمبورت_فروم` | `mako.pyparser.FindIdentifiers.visit_ImportFrom` | دالة |
| `ماكو_بيبارسير_يكسبريسيون_جينيراتور` | `mako.pyparser.ExpressionGenerator` | دالة |
| `ماكو_بيبارسير_يكسبريسيون_جينيراتور_قيمة` | `mako.pyparser.ExpressionGenerator.value` | دالة |
| `ماكو_بيجين_ادجوست_وهيتيسباك` | `mako.pygen.adjust_whitespace` | دالة |
| `ماكو_بيجين_بيثون_برينتير` | `mako.pygen.PythonPrinter` | دالة |
| `ماكو_بيجين_بيثون_برينتير_أغلق` | `mako.pygen.PythonPrinter.close` | دالة |
| `ماكو_بيجين_بيثون_برينتير_اكتب_بلانكس` | `mako.pygen.PythonPrinter.write_blanks` | دالة |
| `ماكو_بيجين_بيثون_برينتير_اكتب_يندينتيد_بلوك` | `mako.pygen.PythonPrinter.write_indented_block` | دالة |
| `ماكو_بيجين_بيثون_برينتير_بدء_ساورك` | `mako.pygen.PythonPrinter.start_source` | دالة |
| `ماكو_بيجين_بيثون_برينتير_وريتيلين` | `mako.pygen.PythonPrinter.writeline` | دالة |
| `ماكو_بيجين_بيثون_برينتير_وريتيلينيس` | `mako.pygen.PythonPrinter.writelines` | دالة |
| `ماكو_تيمبلات_تيمبلات` | `mako.template.Template` | دالة |
| `ماكو_تيمبلات_تيمبلات_جلب_ديف` | `mako.template.Template.get_def` | دالة |
| `ماكو_تيمبلات_تيمبلات_ذاكرة_مؤقتة` | `mako.template.Template.cache` | دالة |
| `ماكو_تيمبلات_تيمبلات_ريسيرفيد_ناميس` | `mako.template.Template.reserved_names` | دالة |
| `ماكو_تيمبلات_تيمبلات_ريندير` | `mako.template.Template.render` | دالة |
| `ماكو_تيمبلات_تيمبلات_ريندير_كونتيكست` | `mako.template.Template.render_context` | دالة |
| `ماكو_تيمبلات_تيمبلات_ريندير_ونيكود` | `mako.template.Template.render_unicode` | دالة |
| `ماكو_تيمبلات_تيمبلات_قائمة_ديفس` | `mako.template.Template.list_defs` | دالة |
| `ماكو_تيمبلات_تيمبلات_يملك_ديف` | `mako.template.Template.has_def` | دالة |
| `ماكو_تيمبلات_ديف_تيمبلات` | `mako.template.DefTemplate` | دالة |
| `ماكو_تيمبلات_ديف_تيمبلات_جلب_ديف` | `mako.template.DefTemplate.get_def` | دالة |
| `ماكو_تيمبلات_مودول_تيمبلات` | `mako.template.ModuleTemplate` | دالة |
| `ماكو_تيمبلات_مودول_معلومات` | `mako.template.ModuleInfo` | دالة |
| `ماكو_تيمبلات_مودول_معلومات_جلب_مودول_ساورك_ميتاداتا` | `mako.template.ModuleInfo.get_module_source_metadata` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة` | `mako.cache.Cache` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_بوت` | `mako.cache.Cache.put` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_جلب` | `mako.cache.Cache.get` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_جلب_ور_إنشاء` | `mako.cache.Cache.get_or_create` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ضبط` | `mako.cache.Cache.set` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_يمبل` | `mako.cache.CacheImpl` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_يمبل_جلب` | `mako.cache.CacheImpl.get` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_يمبل_جلب_ور_إنشاء` | `mako.cache.CacheImpl.get_or_create` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_يمبل_ضبط` | `mako.cache.CacheImpl.set` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_يمبل_ينفاليدات` | `mako.cache.CacheImpl.invalidate` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينفاليدات` | `mako.cache.Cache.invalidate` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينفاليدات_بودي` | `mako.cache.Cache.invalidate_body` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينفاليدات_ديف` | `mako.cache.Cache.invalidate_def` | دالة |
| `ماكو_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينفاليدات_كلوسور` | `mako.cache.Cache.invalidate_closure` | دالة |
| `ماكو_رونتيم_تيمبلات_ناميسباك` | `mako.runtime.TemplateNamespace` | دالة |
| `ماكو_رونتيم_سوبورتس_كالير` | `mako.runtime.supports_caller` | دالة |
| `ماكو_رونتيم_كابتور` | `mako.runtime.capture` | دالة |
| `ماكو_رونتيم_كالير_ستاك` | `mako.runtime.CallerStack` | دالة |
| `ماكو_رونتيم_كونتيكست` | `mako.runtime.Context` | دالة |
| `ماكو_رونتيم_كونتيكست_اسحب_كالير` | `mako.runtime.Context.pop_caller` | دالة |
| `ماكو_رونتيم_كونتيكست_اكتب` | `mako.runtime.Context.write` | دالة |
| `ماكو_رونتيم_كونتيكست_بوش_كالير` | `mako.runtime.Context.push_caller` | دالة |
| `ماكو_رونتيم_كونتيكست_جلب` | `mako.runtime.Context.get` | دالة |
| `ماكو_رونتيم_كونتيكست_مفاتيح` | `mako.runtime.Context.keys` | دالة |
| `ماكو_رونتيم_كونتيكست_وريتير` | `mako.runtime.Context.writer` | دالة |
| `ماكو_رونتيم_لوب_ستاك` | `mako.runtime.LoopStack` | دالة |
| `ماكو_رونتيم_لوب_كونتيكست` | `mako.runtime.LoopContext` | دالة |
| `ماكو_رونتيم_لوب_كونتيكست_دورة` | `mako.runtime.LoopContext.cycle` | دالة |
| `ماكو_رونتيم_مودول_ناميسباك` | `mako.runtime.ModuleNamespace` | دالة |
| `ماكو_رونتيم_ناميسباك` | `mako.runtime.Namespace` | دالة |
| `ماكو_رونتيم_ناميسباك_اتر` | `mako.runtime.Namespace.attr` | دالة |
| `ماكو_رونتيم_ناميسباك_تضمين_ملف` | `mako.runtime.Namespace.include_file` | دالة |
| `ماكو_رونتيم_ناميسباك_جلب_تيمبلات` | `mako.runtime.Namespace.get_template` | دالة |
| `ماكو_رونتيم_ناميسباك_جلب_مخزّن` | `mako.runtime.Namespace.get_cached` | دالة |
| `ماكو_رونتيم_ناميسباك_جلب_ناميسباك` | `mako.runtime.Namespace.get_namespace` | دالة |
| `ماكو_رونتيم_ونديفينيد` | `mako.runtime.Undefined` | دالة |
| `ماكو_فيلتيرس_XML_ينتيتي_يسكابير` | `mako.filters.XMLEntityEscaper` | دالة |
| `ماكو_فيلتيرس_XML_ينتيتي_يسكابير_ونيسكاب` | `mako.filters.XMLEntityEscaper.unescape` | دالة |
| `ماكو_فيلتيرس_XML_ينتيتي_يسكابير_يسكاب` | `mako.filters.XMLEntityEscaper.escape` | دالة |
| `ماكو_فيلتيرس_XML_ينتيتي_يسكابير_يسكاب_ينتيتيس` | `mako.filters.XMLEntityEscaper.escape_entities` | دالة |
| `ماكو_فيلتيرس_تريم` | `mako.filters.trim` | دالة |
| `ماكو_فيلتيرس_ديكود` | `mako.filters.Decode` | دالة |
| `ماكو_فيلتيرس_كسمل_يسكاب` | `mako.filters.xml_escape` | دالة |
| `ماكو_فيلتيرس_هتملينتيتيريبلاك_يرورس` | `mako.filters.htmlentityreplace_errors` | دالة |
| `ماكو_فيلتيرس_ورل_يسكاب` | `mako.filters.url_escape` | دالة |
| `ماكو_كمد_فارسبليت` | `mako.cmd.varsplit` | دالة |
| `ماكو_كمد_كمدلين` | `mako.cmd.cmdline` | دالة |
| `ماكو_كوديجين_كومبيل` | `mako.codegen.compile` | دالة |
| `ماكو_كوديجين_لوب_فاريابل` | `mako.codegen.LoopVariable` | دالة |
| `ماكو_كوديجين_لوب_فاريابل_فيسيت_كود` | `mako.codegen.LoopVariable.visitCode` | دالة |
| `ماكو_كوديجين_لوب_فاريابل_فيسيت_كونترول_سطر` | `mako.codegen.LoopVariable.visitControlLine` | دالة |
| `ماكو_كوديجين_لوب_فاريابل_فيسيت_يكسبريسيون` | `mako.codegen.LoopVariable.visitExpression` | دالة |
| `ماكو_كوديجين_مانجل_ماكو_لوب` | `mako.codegen.mangle_mako_loop` | دالة |
| `ماكو_كومبات_ارج_سبيك` | `mako.compat.ArgSpec` | دالة |
| `ماكو_كومبات_استثناء_اس` | `mako.compat.exception_as` | دالة |
| `ماكو_كومبات_استثناء_اسم` | `mako.compat.exception_name` | دالة |
| `ماكو_كومبات_حمّل_مودول` | `mako.compat.load_module` | دالة |
| `ماكو_كومبات_يمبورتليب_ميتاداتا_جلب` | `mako.compat.importlib_metadata_get` | دالة |
| `ماكو_كومبات_ينسبيكت_جيتارجسبيك` | `mako.compat.inspect_getargspec` | دالة |
| `ماكو_لوكوب_تيمبلات_كوليكتيون` | `mako.lookup.TemplateCollection` | دالة |
| `ماكو_لوكوب_تيمبلات_كوليكتيون_ادجوست_وري` | `mako.lookup.TemplateCollection.adjust_uri` | دالة |
| `ماكو_لوكوب_تيمبلات_كوليكتيون_جلب_تيمبلات` | `mako.lookup.TemplateCollection.get_template` | دالة |
| `ماكو_لوكوب_تيمبلات_كوليكتيون_فيلينام_إلى_وري` | `mako.lookup.TemplateCollection.filename_to_uri` | دالة |
| `ماكو_لوكوب_تيمبلات_كوليكتيون_يملك_تيمبلات` | `mako.lookup.TemplateCollection.has_template` | دالة |
| `ماكو_لوكوب_تيمبلات_لوكوب` | `mako.lookup.TemplateLookup` | دالة |
| `ماكو_لوكوب_تيمبلات_لوكوب_ادجوست_وري` | `mako.lookup.TemplateLookup.adjust_uri` | دالة |
| `ماكو_لوكوب_تيمبلات_لوكوب_بوت_تيمبلات` | `mako.lookup.TemplateLookup.put_template` | دالة |
| `ماكو_لوكوب_تيمبلات_لوكوب_بوت_نص` | `mako.lookup.TemplateLookup.put_string` | دالة |
| `ماكو_لوكوب_تيمبلات_لوكوب_جلب_تيمبلات` | `mako.lookup.TemplateLookup.get_template` | دالة |
| `ماكو_لوكوب_تيمبلات_لوكوب_فيلينام_إلى_وري` | `mako.lookup.TemplateLookup.filename_to_uri` | دالة |
| `ماكو_ليكسير_ليكسير` | `mako.lexer.Lexer` | دالة |
| `ماكو_ليكسير_ليكسير_ألحق_نود` | `mako.lexer.Lexer.append_node` | دالة |
| `ماكو_ليكسير_ليكسير_بارس` | `mako.lexer.Lexer.parse` | دالة |
| `ماكو_ليكسير_ليكسير_بارس_ونتيل_نص` | `mako.lexer.Lexer.parse_until_text` | دالة |
| `ماكو_ليكسير_ليكسير_ديكود_راو_تدفق` | `mako.lexer.Lexer.decode_raw_stream` | دالة |
| `ماكو_ليكسير_ليكسير_طابق` | `mako.lexer.Lexer.match` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_بيثون_بلوك` | `mako.lexer.Lexer.match_python_block` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_بيرسينت` | `mako.lexer.Lexer.match_percent` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_تاج_بدء` | `mako.lexer.Lexer.match_tag_start` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_تاج_نهاية` | `mako.lexer.Lexer.match_tag_end` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_ريج` | `mako.lexer.Lexer.match_reg` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_كومينت` | `mako.lexer.Lexer.match_comment` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_كونترول_سطر` | `mako.lexer.Lexer.match_control_line` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_نص` | `mako.lexer.Lexer.match_text` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_نهاية` | `mako.lexer.Lexer.match_end` | دالة |
| `ماكو_ليكسير_ليكسير_طابق_يكسبريسيون` | `mako.lexer.Lexer.match_expression` | دالة |
| `ماكو_وتيل_LRU_ذاكرة_مؤقتة` | `mako.util.LRUCache` | دالة |
| `ماكو_وتيل_LRU_ذاكرة_مؤقتة_ضبط_افتراضي` | `mako.util.LRUCache.setdefault` | دالة |
| `ماكو_وتيل_LRU_ذاكرة_مؤقتة_قيم` | `mako.util.LRUCache.values` | دالة |
| `ماكو_وتيل_إلى_قائمة` | `mako.util.to_list` | دالة |
| `ماكو_وتيل_اقرأ_بيثون_ملف` | `mako.util.read_python_file` | دالة |
| `ماكو_وتيل_اقرأ_ملف` | `mako.util.read_file` | دالة |
| `ماكو_وتيل_بارس_ينكودينج` | `mako.util.parse_encoding` | دالة |
| `ماكو_وتيل_بلوجين_لودير` | `mako.util.PluginLoader` | دالة |
| `ماكو_وتيل_بلوجين_لودير_حمّل` | `mako.util.PluginLoader.load` | دالة |
| `ماكو_وتيل_بلوجين_لودير_ريجيستير` | `mako.util.PluginLoader.register` | دالة |
| `ماكو_وتيل_حدّث_غلاف` | `mako.util.update_wrapper` | دالة |
| `ماكو_وتيل_ضبط_ليك_قاموس` | `mako.util.SetLikeDict` | دالة |
| `ماكو_وتيل_ضبط_ليك_قاموس_اتحاد` | `mako.util.SetLikeDict.union` | دالة |
| `ماكو_وتيل_فاست_ينكودينج_بوفير` | `mako.util.FastEncodingBuffer` | دالة |
| `ماكو_وتيل_فاست_ينكودينج_بوفير_ترونكات` | `mako.util.FastEncodingBuffer.truncate` | دالة |
| `ماكو_وتيل_فاست_ينكودينج_بوفير_جيتفالوي` | `mako.util.FastEncodingBuffer.getvalue` | دالة |
| `ماكو_وتيل_فيريفي_ديريكتوري` | `mako.util.verify_directory` | دالة |
| `ماكو_وتيل_مرتب_قاموس_ريبر` | `mako.util.sorted_dict_repr` | دالة |
| `ماكو_وتيل_ميمويزيد_بروبيرتي` | `mako.util.memoized_property` | دالة |
| `ماكو_وتيل_ميمويزيد_ينستانسيميثود` | `mako.util.memoized_instancemethod` | دالة |
| `ماكو_يكست_اوتوهاندلير_اوتوهاندلير` | `mako.ext.autohandler.autohandler` | دالة |
| `ماكو_يكست_بابيلبلوجين_بابيل_ماكو_يكستراكتور` | `mako.ext.babelplugin.BabelMakoExtractor` | دالة |
| `ماكو_يكست_بابيلبلوجين_بابيل_ماكو_يكستراكتور_بروسيس_بيثون` | `mako.ext.babelplugin.BabelMakoExtractor.process_python` | دالة |
| `ماكو_يكست_بابيلبلوجين_يكستراكت` | `mako.ext.babelplugin.extract` | دالة |
| `ماكو_يكست_بريبروسيسورس_كونفيرت_كومينتس` | `mako.ext.preprocessors.convert_comments` | دالة |
| `ماكو_يكست_بيجمينتبلوجين_سينتاكس_هيغليغت` | `mako.ext.pygmentplugin.syntax_highlight` | دالة |
| `ماكو_يكست_بيجمينتبلوجين_ماكو_جافاسكريبت_ليكسير` | `mako.ext.pygmentplugin.MakoJavascriptLexer` | دالة |
| `ماكو_يكست_بيجمينتبلوجين_ماكو_كس_ليكسير` | `mako.ext.pygmentplugin.MakoCssLexer` | دالة |
| `ماكو_يكست_بيجمينتبلوجين_ماكو_كسمل_ليكسير` | `mako.ext.pygmentplugin.MakoXmlLexer` | دالة |
| `ماكو_يكست_بيجمينتبلوجين_ماكو_ليكسير` | `mako.ext.pygmentplugin.MakoLexer` | دالة |
| `ماكو_يكست_بيجمينتبلوجين_ماكو_هتمل_ليكسير` | `mako.ext.pygmentplugin.MakoHtmlLexer` | دالة |
| `ماكو_يكست_بيكير_ذاكرة_مؤقتة_بيكير_ذاكرة_مؤقتة_يمبل` | `mako.ext.beaker_cache.BeakerCacheImpl` | دالة |
| `ماكو_يكست_بيكير_ذاكرة_مؤقتة_بيكير_ذاكرة_مؤقتة_يمبل_بوت` | `mako.ext.beaker_cache.BeakerCacheImpl.put` | دالة |
| `ماكو_يكست_بيكير_ذاكرة_مؤقتة_بيكير_ذاكرة_مؤقتة_يمبل_جلب` | `mako.ext.beaker_cache.BeakerCacheImpl.get` | دالة |
| `ماكو_يكست_بيكير_ذاكرة_مؤقتة_بيكير_ذاكرة_مؤقتة_يمبل_جلب_ور_إنشاء` | `mako.ext.beaker_cache.BeakerCacheImpl.get_or_create` | دالة |
| `ماكو_يكست_بيكير_ذاكرة_مؤقتة_بيكير_ذاكرة_مؤقتة_يمبل_ينفاليدات` | `mako.ext.beaker_cache.BeakerCacheImpl.invalidate` | دالة |
| `ماكو_يكست_توربوجيرس_TG_بلوجين` | `mako.ext.turbogears.TGPlugin` | دالة |
| `ماكو_يكست_توربوجيرس_TG_بلوجين_حمّل_تيمبلات` | `mako.ext.turbogears.TGPlugin.load_template` | دالة |
| `ماكو_يكست_توربوجيرس_TG_بلوجين_ريندير` | `mako.ext.turbogears.TGPlugin.render` | دالة |
| `ماكو_يكست_يكستراكت_ميساج_يكستراكتور` | `mako.ext.extract.MessageExtractor` | دالة |
| `ماكو_يكست_يكستراكت_ميساج_يكستراكتور_بروسيس_ملف` | `mako.ext.extract.MessageExtractor.process_file` | دالة |
| `ماكو_يكست_يكستراكت_ميساج_يكستراكتور_يكستراكت_نوديس` | `mako.ext.extract.MessageExtractor.extract_nodes` | دالة |
| `ماكو_يكسيبتيونس_اسم_كونفليكت_خطأ` | `mako.exceptions.NameConflictError` | دالة |
| `ماكو_يكسيبتيونس_توب_ليفيل_لوكوب_استثناء` | `mako.exceptions.TopLevelLookupException` | دالة |
| `ماكو_يكسيبتيونس_تيمبلات_لوكوب_استثناء` | `mako.exceptions.TemplateLookupException` | دالة |
| `ماكو_يكسيبتيونس_رونتيم_استثناء` | `mako.exceptions.RuntimeException` | دالة |
| `ماكو_يكسيبتيونس_ريتش_تراسيباك` | `mako.exceptions.RichTraceback` | دالة |
| `ماكو_يكسيبتيونس_سينتاكس_استثناء` | `mako.exceptions.SyntaxException` | دالة |
| `ماكو_يكسيبتيونس_كومبيل_استثناء` | `mako.exceptions.CompileException` | دالة |
| `ماكو_يكسيبتيونس_ماكو_استثناء` | `mako.exceptions.MakoException` | دالة |
| `ماكو_يكسيبتيونس_نص_خطأ_تيمبلات` | `mako.exceptions.text_error_template` | دالة |
| `ماكو_يكسيبتيونس_هتمل_خطأ_تيمبلات` | `mako.exceptions.html_error_template` | دالة |
| `ماكو_يكسيبتيونس_ونسوبورتيد_خطأ` | `mako.exceptions.UnsupportedError` | دالة |
| `ماكو_بيبارسير_يكسبريسيون_فيلينام` | `mako.pyparser.EXPRESSION_FILENAME` | ثابت |
| `ماكو_رونتيم_STOP_رينديرينج` | `mako.runtime.STOP_RENDERING` | ثابت |
| `ماكو_كوديجين_MAGIC_رقم` | `mako.codegen.MAGIC_NUMBER` | ثابت |
