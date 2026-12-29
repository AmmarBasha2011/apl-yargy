Last updated: 2026-12-06

# مكتبة yargy للغة APL

مكتبة yargy للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `yargy`.

## التثبيت

```
عمار مكتبة تحميل yargy
```

أو من داخل مشروعك:

```apl
استورد yargy
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `yargy`، فلازم تكون متسطبة:

```
pip install yargy
```

## الكلمات اللي بتضيفها

**282 عنصراً عربياً** (الدوال: 259، الثوابت: 23).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يارجي_ابي_اند` | `yargy.api.and_` | دالة |
| `يارجي_ابي_بريبار_برودوكتيون_عنصر` | `yargy.api.prepare_production_item` | دالة |
| `يارجي_ابي_رول` | `yargy.api.rule` | دالة |
| `يارجي_ابي_نوت` | `yargy.api.not_` | دالة |
| `يارجي_ابي_ور` | `yargy.api.or_` | دالة |
| `يارجي_بارسير_بارسير` | `yargy.parser.Parser` | دالة |
| `يارجي_بارسير_بارسير_بريديكت` | `yargy.parser.Parser.predict` | دالة |
| `يارجي_بارسير_بارسير_تشارت` | `yargy.parser.Parser.chart` | دالة |
| `يارجي_بارسير_بارسير_جد` | `yargy.parser.Parser.find` | دالة |
| `يارجي_بارسير_بارسير_سكان` | `yargy.parser.Parser.scan` | دالة |
| `يارجي_بارسير_بارسير_طابق` | `yargy.parser.Parser.match` | دالة |
| `يارجي_بارسير_بارسير_فيندال` | `yargy.parser.Parser.findall` | دالة |
| `يارجي_بارسير_بارسير_كومبليت` | `yargy.parser.Parser.complete` | دالة |
| `يارجي_بارسير_بارسير_مطابقات` | `yargy.parser.Parser.matches` | دالة |
| `يارجي_بارسير_بارسير_يكستراكت` | `yargy.parser.Parser.extract` | دالة |
| `يارجي_بارسير_بريبار_تريس` | `yargy.parser.prepare_trees` | دالة |
| `يارجي_بارسير_بريبار_ريسولفيد_مطابقات` | `yargy.parser.prepare_resolved_matches` | دالة |
| `يارجي_بارسير_بريبار_طابق` | `yargy.parser.prepare_match` | دالة |
| `يارجي_بارسير_بريبار_مطابقات` | `yargy.parser.prepare_matches` | دالة |
| `يارجي_بارسير_تشارت` | `yargy.parser.Chart` | دالة |
| `يارجي_بارسير_تشارت_مطابقات` | `yargy.parser.Chart.matches` | دالة |
| `يارجي_بارسير_حالة` | `yargy.parser.State` | دالة |
| `يارجي_بارسير_طابق` | `yargy.parser.Match` | دالة |
| `يارجي_بارسير_كولومن` | `yargy.parser.Column` | دالة |
| `يارجي_بارسير_كولومن_ألحق` | `yargy.parser.Column.append` | دالة |
| `يارجي_بارسير_كولومن_حدّث_فهرس` | `yargy.parser.Column.update_index` | دالة |
| `يارجي_بارسير_كولومن_مطابقات` | `yargy.parser.Column.matches` | دالة |
| `يارجي_بارسير_كونتيكست` | `yargy.parser.Context` | دالة |
| `يارجي_بريديكاتيس_بانك_تاج` | `yargy.predicates.bank.tag` | دالة |
| `يارجي_بريديكاتيس_بانك_تاج_فعّل` | `yargy.predicates.bank.tag.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_تاج_محمول` | `yargy.predicates.bank.TagPredicate` | دالة |
| `يارجي_بريديكاتيس_بانك_توكينيز` | `yargy.predicates.bank.tokenize` | دالة |
| `يارجي_بريديكاتيس_بانك_جت` | `yargy.predicates.bank.gte` | دالة |
| `يارجي_بريديكاتيس_بانك_جرام` | `yargy.predicates.bank.gram` | دالة |
| `يارجي_بريديكاتيس_بانك_جرام_فعّل` | `yargy.predicates.bank.gram.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_جرام_محمول` | `yargy.predicates.bank.GramPredicate` | دالة |
| `يارجي_بريديكاتيس_بانك_جرام_محمول_كونسترين` | `yargy.predicates.bank.GramPredicate.constrain` | دالة |
| `يارجي_بريديكاتيس_بانك_ديكتيوناري` | `yargy.predicates.bank.dictionary` | دالة |
| `يارجي_بريديكاتيس_بانك_ديكتيوناري_فعّل` | `yargy.predicates.bank.dictionary.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_ديكتيوناري_محمول` | `yargy.predicates.bank.DictionaryPredicate` | دالة |
| `يارجي_بريديكاتيس_بانك_صحيح` | `yargy.predicates.bank.true` | دالة |
| `يارجي_بريديكاتيس_بانك_صحيح_ريكويريد` | `yargy.predicates.bank.int_required` | دالة |
| `يارجي_بريديكاتيس_بانك_طول_يق` | `yargy.predicates.bank.length_eq` | دالة |
| `يارجي_بريديكاتيس_بانك_فعّل` | `yargy.predicates.bank.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_كاسيليس` | `yargy.predicates.bank.caseless` | دالة |
| `يارجي_بريديكاتيس_بانك_كوستوم` | `yargy.predicates.bank.custom` | دالة |
| `يارجي_بريديكاتيس_بانك_كوستوم_فعّل` | `yargy.predicates.bank.custom.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_كوستوم_محمول` | `yargy.predicates.bank.CustomPredicate` | دالة |
| `يارجي_بريديكاتيس_بانك_لت` | `yargy.predicates.bank.lte` | دالة |
| `يارجي_بريديكاتيس_بانك_مورف_ريكويريد` | `yargy.predicates.bank.morph_required` | دالة |
| `يارجي_بريديكاتيس_بانك_موك_توكينيزير` | `yargy.predicates.bank.mock_tokenizer` | دالة |
| `يارجي_بريديكاتيس_بانك_موك_كونتيكست` | `yargy.predicates.bank.mock_context` | دالة |
| `يارجي_بريديكاتيس_بانك_نورماليزيد` | `yargy.predicates.bank.normalized` | دالة |
| `يارجي_بريديكاتيس_بانك_نورماليزيد_فعّل` | `yargy.predicates.bank.normalized.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_نوع` | `yargy.predicates.bank.type` | دالة |
| `يارجي_بريديكاتيس_بانك_نوع_فعّل` | `yargy.predicates.bank.type.activate` | دالة |
| `يارجي_بريديكاتيس_بانك_نوع_محمول` | `yargy.predicates.bank.TypePredicate` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_تيتل` | `yargy.predicates.bank.is_title` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_سينجل` | `yargy.predicates.bank.is_single` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_سينجل_كونسترين` | `yargy.predicates.bank.is_single.constrain` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_سينجل_هل_سينجل` | `yargy.predicates.bank.is_single.is_single` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_كابيتاليزيد` | `yargy.predicates.bank.is_capitalized` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_لوير` | `yargy.predicates.bank.is_lower` | دالة |
| `يارجي_بريديكاتيس_بانك_هل_وبير` | `yargy.predicates.bank.is_upper` | دالة |
| `يارجي_بريديكاتيس_بانك_يق` | `yargy.predicates.bank.eq` | دالة |
| `يارجي_بريديكاتيس_بانك_ين` | `yargy.predicates.bank.in_` | دالة |
| `يارجي_بريديكاتيس_بانك_ين_كاسيليس` | `yargy.predicates.bank.in_caseless` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_اند_محمول` | `yargy.predicates.constructors.AndPredicate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_اند_محمول_وبيراتور` | `yargy.predicates.constructors.AndPredicate.operator` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_باراميتير_محمول` | `yargy.predicates.constructors.ParameterPredicate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_باراميتير_محمول_ستشيم` | `yargy.predicates.constructors.ParameterPredicateScheme` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_بريديكاتيس_كومبوسيتيون` | `yargy.predicates.constructors.PredicatesComposition` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_بريديكاتيس_كومبوسيتيون_فعّل` | `yargy.predicates.constructors.PredicatesComposition.activate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول` | `yargy.predicates.constructors.Predicate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_ريبيتابل` | `yargy.predicates.constructors.Predicate.repeatable` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_ستشيم` | `yargy.predicates.constructors.PredicateScheme` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_ستشيم_فعّل` | `yargy.predicates.constructors.PredicateScheme.activate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_طابق` | `yargy.predicates.constructors.Predicate.match` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_فعّل` | `yargy.predicates.constructors.Predicate.activate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_كونسترين` | `yargy.predicates.constructors.Predicate.constrain` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_ناميد` | `yargy.predicates.constructors.Predicate.named` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_وبتيونال` | `yargy.predicates.constructors.Predicate.optional` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_محمول_ينتيربريتاتيون` | `yargy.predicates.constructors.Predicate.interpretation` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_نوت_محمول` | `yargy.predicates.constructors.NotPredicate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_نوت_محمول_فعّل` | `yargy.predicates.constructors.NotPredicate.activate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_هل_محمول` | `yargy.predicates.constructors.is_predicate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_ور_محمول` | `yargy.predicates.constructors.OrPredicate` | دالة |
| `يارجي_بريديكاتيس_كونستروكتورس_ور_محمول_وبيراتور` | `yargy.predicates.constructors.OrPredicate.operator` | دالة |
| `يارجي_بيبيلينيس_بيبيلين` | `yargy.pipelines.Pipeline` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_2` | `yargy.pipelines.pipeline` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_BNF_رول` | `yargy.pipelines.PipelineBNFRule` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_BNF_رول_بريديكت` | `yargy.pipelines.PipelineBNFRule.predict` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_BNF_رول_بويلد_فهرس` | `yargy.pipelines.PipelineBNFRule.build_index` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_برودوكتيون` | `yargy.pipelines.PipelineProduction` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_ستشيم` | `yargy.pipelines.PipelineScheme` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_ستشيم_جلب_مفتاح` | `yargy.pipelines.PipelineScheme.get_key` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_ستشيم_فعّل` | `yargy.pipelines.PipelineScheme.activate` | دالة |
| `يارجي_بيبيلينيس_بيبيلين_فعّل` | `yargy.pipelines.Pipeline.activate` | دالة |
| `يارجي_بيبيلينيس_كاسيليس_بيبيلين` | `yargy.pipelines.CaselessPipeline` | دالة |
| `يارجي_بيبيلينيس_كاسيليس_بيبيلين_2` | `yargy.pipelines.caseless_pipeline` | دالة |
| `يارجي_بيبيلينيس_كاسيليس_بيبيلين_BNF_رول` | `yargy.pipelines.CaselessPipelineBNFRule` | دالة |
| `يارجي_بيبيلينيس_كاسيليس_بيبيلين_BNF_رول_بريديكت` | `yargy.pipelines.CaselessPipelineBNFRule.predict` | دالة |
| `يارجي_بيبيلينيس_كاسيليس_بيبيلين_ستشيم` | `yargy.pipelines.CaselessPipelineScheme` | دالة |
| `يارجي_بيبيلينيس_مفتاح` | `yargy.pipelines.Key` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين` | `yargy.pipelines.MorphPipeline` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين_2` | `yargy.pipelines.morph_pipeline` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين_BNF_رول` | `yargy.pipelines.MorphPipelineBNFRule` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين_BNF_رول_بريديكت` | `yargy.pipelines.MorphPipelineBNFRule.predict` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين_BNF_رول_بويلد_فهرس` | `yargy.pipelines.MorphPipelineBNFRule.build_index` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين_ستشيم` | `yargy.pipelines.MorphPipelineScheme` | دالة |
| `يارجي_بيبيلينيس_مورف_بيبيلين_ستشيم_جلب_مفتاح` | `yargy.pipelines.MorphPipelineScheme.get_key` | دالة |
| `يارجي_تاجير_باس_تاجير` | `yargy.tagger.PassTagger` | دالة |
| `يارجي_تاجير_تاجير` | `yargy.tagger.Tagger` | دالة |
| `يارجي_تاجير_تاجير_تشيك_تاج` | `yargy.tagger.Tagger.check_tag` | دالة |
| `يارجي_تاجير_تاجيرس_كومبوسيتيون` | `yargy.tagger.TaggersComposition` | دالة |
| `يارجي_تاجير_تاجيرس_كومبوسيتيون_تشيك_تاج` | `yargy.tagger.TaggersComposition.check_tag` | دالة |
| `يارجي_تري_ترانسفورماتورس_ابلي_ريلاتيونس_ترانسفورماتور` | `yargy.tree.transformators.ApplyRelationsTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_ابلي_ريلاتيونس_ترانسفورماتور_فيسيت_ليف` | `yargy.tree.transformators.ApplyRelationsTransformator.visit_Leaf` | دالة |
| `يارجي_تري_ترانسفورماتورس_بروبوجات_يمبتي_ترانسفورماتور` | `yargy.tree.transformators.PropogateEmptyTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_بروبوجات_يمبتي_ترانسفورماتور_فيسيت_تشيلدرين` | `yargy.tree.transformators.PropogateEmptyTransformator.visit_children` | دالة |
| `يارجي_تري_ترانسفورماتورس_بروبوجات_يمبتي_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.PropogateEmptyTransformator.visit_Node` | دالة |
| `يارجي_تري_ترانسفورماتورس_تري_ترانسفورماتور` | `yargy.tree.transformators.TreeTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_تري_ترانسفورماتور_فيسيت_ليف` | `yargy.tree.transformators.TreeTransformator.visit_Leaf` | دالة |
| `يارجي_تري_ترانسفورماتورس_تري_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.TreeTransformator.visit_Node` | دالة |
| `يارجي_تري_ترانسفورماتورس_دوت_تري_ترانسفورماتور` | `yargy.tree.transformators.DotTreeTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_دوت_تري_ترانسفورماتور_فيسيت_ليف` | `yargy.tree.transformators.DotTreeTransformator.visit_Leaf` | دالة |
| `يارجي_تري_ترانسفورماتورس_دوت_تري_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.DotTreeTransformator.visit_Node` | دالة |
| `يارجي_تري_ترانسفورماتورس_ريلاتيونس_ترانسفورماتور` | `yargy.tree.transformators.RelationsTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_ريلاتيونس_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.RelationsTransformator.visit_Node` | دالة |
| `يارجي_تري_ترانسفورماتورس_كيب_ينتيربريتاتيون_نوديس_ترانسفورماتور` | `yargy.tree.transformators.KeepInterpretationNodesTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_كيب_ينتيربريتاتيون_نوديس_ترانسفورماتور_سطّح` | `yargy.tree.transformators.KeepInterpretationNodesTransformator.flatten` | دالة |
| `يارجي_تري_ترانسفورماتورس_كيب_ينتيربريتاتيون_نوديس_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.KeepInterpretationNodesTransformator.visit_Node` | دالة |
| `يارجي_تري_ترانسفورماتورس_ينبلاك_تري_ترانسفورماتور` | `yargy.tree.transformators.InplaceTreeTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_ينبلاك_تري_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.InplaceTreeTransformator.visit_Node` | دالة |
| `يارجي_تري_ترانسفورماتورس_ينتيربريتاتيون_ترانسفورماتور` | `yargy.tree.transformators.InterpretationTransformator` | دالة |
| `يارجي_تري_ترانسفورماتورس_ينتيربريتاتيون_ترانسفورماتور_فيسيت_ليف` | `yargy.tree.transformators.InterpretationTransformator.visit_Leaf` | دالة |
| `يارجي_تري_ترانسفورماتورس_ينتيربريتاتيون_ترانسفورماتور_فيسيت_نود` | `yargy.tree.transformators.InterpretationTransformator.visit_Node` | دالة |
| `يارجي_تري_كونستروكتورس_بفس_تري` | `yargy.tree.constructors.bfs_tree` | دالة |
| `يارجي_تري_كونستروكتورس_تري` | `yargy.tree.constructors.Tree` | دالة |
| `يارجي_تري_كونستروكتورس_تري_ترانسفورم` | `yargy.tree.constructors.Tree.transform` | دالة |
| `يارجي_تري_كونستروكتورس_تري_كونسترين` | `yargy.tree.constructors.Tree.constrain` | دالة |
| `يارجي_تري_كونستروكتورس_تري_والك` | `yargy.tree.constructors.Tree.walk` | دالة |
| `يارجي_تري_كونستروكتورس_تري_ينتيربريت` | `yargy.tree.constructors.Tree.interpret` | دالة |
| `يارجي_تري_كونستروكتورس_دفس_تري` | `yargy.tree.constructors.dfs_tree` | دالة |
| `يارجي_تري_كونستروكتورس_ليف` | `yargy.tree.constructors.Leaf` | دالة |
| `يارجي_تري_كونستروكتورس_نود` | `yargy.tree.constructors.Node` | دالة |
| `يارجي_تري_كونستروكتورس_نود_اتاتشيد` | `yargy.tree.constructors.Node.attached` | دالة |
| `يارجي_تري_كونستروكتورس_هل_ليف` | `yargy.tree.constructors.is_leaf` | دالة |
| `يارجي_تشيك_اسيرت_جريتير_يكوالس` | `yargy.check.assert_greater_equals` | دالة |
| `يارجي_تشيك_اسيرت_سوبكلاس` | `yargy.check.assert_subclass` | دالة |
| `يارجي_تشيك_اسيرت_نوت_يمبتي` | `yargy.check.assert_not_empty` | دالة |
| `يارجي_تشيك_اسيرت_نوع` | `yargy.check.assert_type` | دالة |
| `يارجي_تشيك_اسيرت_يكوالس` | `yargy.check.assert_equals` | دالة |
| `يارجي_توكين_اربط_توكينس` | `yargy.token.join_tokens` | دالة |
| `يارجي_توكين_اربط_نورماليزيد_توكينس` | `yargy.token.join_normalized_tokens` | دالة |
| `يارجي_توكين_اربط_ينفليكتيد_توكينس` | `yargy.token.join_inflected_tokens` | دالة |
| `يارجي_توكين_تاج_توكين` | `yargy.token.TagToken` | دالة |
| `يارجي_توكين_توكين` | `yargy.token.Token` | دالة |
| `يارجي_توكين_توكين_تاجيد` | `yargy.token.Token.tagged` | دالة |
| `يارجي_توكين_توكين_مورفيد` | `yargy.token.Token.morphed` | دالة |
| `يارجي_توكين_جلب_توكينس_سبان` | `yargy.token.get_tokens_span` | دالة |
| `يارجي_توكين_فورمات_توكينس` | `yargy.token.format_tokens` | دالة |
| `يارجي_توكين_مورف_تاج_توكين` | `yargy.token.MorphTagToken` | دالة |
| `يارجي_توكين_مورف_تاج_توكين_كونسترينيد` | `yargy.token.MorphTagToken.constrained` | دالة |
| `يارجي_توكين_مورف_توكين` | `yargy.token.MorphToken` | دالة |
| `يارجي_توكين_مورف_توكين_تاجيد` | `yargy.token.MorphToken.tagged` | دالة |
| `يارجي_توكين_مورف_توكين_كونسترينيد` | `yargy.token.MorphToken.constrained` | دالة |
| `يارجي_توكين_نورماليز_توكين` | `yargy.token.normalize_token` | دالة |
| `يارجي_توكين_هل_تاج_توكين` | `yargy.token.is_tag_token` | دالة |
| `يارجي_توكين_هل_توكين` | `yargy.token.is_token` | دالة |
| `يارجي_توكين_هل_مورف_توكين` | `yargy.token.is_morph_token` | دالة |
| `يارجي_توكين_ينفليكت_توكين` | `yargy.token.inflect_token` | دالة |
| `يارجي_توكينيزير_توكين_رول` | `yargy.tokenizer.TokenRule` | دالة |
| `يارجي_توكينيزير_توكينيزير` | `yargy.tokenizer.Tokenizer` | دالة |
| `يارجي_توكينيزير_توكينيزير_أضف_روليس` | `yargy.tokenizer.Tokenizer.add_rules` | دالة |
| `يارجي_توكينيزير_توكينيزير_احذف_أنواع` | `yargy.tokenizer.Tokenizer.remove_types` | دالة |
| `يارجي_توكينيزير_توكينيزير_تشيك_نوع` | `yargy.tokenizer.Tokenizer.check_type` | دالة |
| `يارجي_توكينيزير_توكينيزير_ريسيت` | `yargy.tokenizer.Tokenizer.reset` | دالة |
| `يارجي_توكينيزير_توكينيزير_قسّم` | `yargy.tokenizer.Tokenizer.split` | دالة |
| `يارجي_توكينيزير_توكينيزير_كومبيل` | `yargy.tokenizer.Tokenizer.compile` | دالة |
| `يارجي_توكينيزير_مورف_توكينيزير` | `yargy.tokenizer.MorphTokenizer` | دالة |
| `يارجي_دوت_جراف` | `yargy.dot.Graph` | دالة |
| `يارجي_دوت_جراف_أضف_نود` | `yargy.dot.Graph.add_node` | دالة |
| `يارجي_دوت_جراف_أضف_يدج` | `yargy.dot.Graph.add_edge` | دالة |
| `يارجي_دوت_جراف_يد` | `yargy.dot.Graph.id` | دالة |
| `يارجي_دوت_دوت_2_سفج` | `yargy.dot.dot2svg` | دالة |
| `يارجي_دوت_دوت_ترانسفورماتور` | `yargy.dot.DotTransformator` | دالة |
| `يارجي_دوت_دوت_ترانسفورماتور_ستيل` | `yargy.dot.DotTransformator.style` | دالة |
| `يارجي_دوت_ستيل` | `yargy.dot.style` | دالة |
| `يارجي_دوت_ستيل_كوت` | `yargy.dot.style.quote` | دالة |
| `يارجي_دوت_نود` | `yargy.dot.Node` | دالة |
| `يارجي_دوت_يدج` | `yargy.dot.Edge` | دالة |
| `يارجي_ريكورد_ريكورد` | `yargy.record.Record` | دالة |
| `يارجي_ريلاتيونس_بانك_جنك_ريلاتيون` | `yargy.relations.bank.gnc_relation` | دالة |
| `يارجي_ريلاتيونس_بانك_جيندير_ريلاتيون` | `yargy.relations.bank.gender_relation` | دالة |
| `يارجي_ريلاتيونس_بانك_رقم_ريلاتيون` | `yargy.relations.bank.number_relation` | دالة |
| `يارجي_ريلاتيونس_بانك_كاس_ريلاتيون` | `yargy.relations.bank.case_relation` | دالة |
| `يارجي_ريلاتيونس_جراف_توكين_ريلاتيونس_جراف` | `yargy.relations.graph.TokenRelationsGraph` | دالة |
| `يارجي_ريلاتيونس_جراف_توكين_ريلاتيونس_جراف_أضف` | `yargy.relations.graph.TokenRelationsGraph.add` | دالة |
| `يارجي_ريلاتيونس_جراف_توكين_ريلاتيونس_جراف_فاليدات` | `yargy.relations.graph.TokenRelationsGraph.validate` | دالة |
| `يارجي_ريلاتيونس_جراف_توكين_ريلاتيونس_جراف_كونسترين` | `yargy.relations.graph.TokenRelationsGraph.constrain` | دالة |
| `يارجي_ريلاتيونس_جراف_ريلاتيونس_جراف` | `yargy.relations.graph.RelationsGraph` | دالة |
| `يارجي_ريلاتيونس_جراف_ريلاتيونس_جراف_أضف` | `yargy.relations.graph.RelationsGraph.add` | دالة |
| `يارجي_ريلاتيونس_جراف_يدج` | `yargy.relations.graph.Edge` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_اند_ريلاتيون` | `yargy.relations.constructors.AndRelation` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_اند_ريلاتيون_وبيراتور` | `yargy.relations.constructors.AndRelation.operator` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_ريلاتيون` | `yargy.relations.constructors.Relation` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_ريلاتيونس_كومبوسيتيون` | `yargy.relations.constructors.RelationsComposition` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_مين` | `yargy.relations.constructors.Main` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_نوت_ريلاتيون` | `yargy.relations.constructors.NotRelation` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_هل_ريلاتيون` | `yargy.relations.constructors.is_relation` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_ور_ريلاتيون` | `yargy.relations.constructors.OrRelation` | دالة |
| `يارجي_ريلاتيونس_كونستروكتورس_ور_ريلاتيون_وبيراتور` | `yargy.relations.constructors.OrRelation.operator` | دالة |
| `يارجي_سبان_جلب_نيكستس` | `yargy.span.get_nexts` | دالة |
| `يارجي_سبان_ريسولف_سبانس` | `yargy.span.resolve_spans` | دالة |
| `يارجي_سبان_سبان` | `yargy.span.Span` | دالة |
| `يارجي_سبان_سبان_حجم` | `yargy.span.span_size` | دالة |
| `يارجي_فيسيتور_ترانسفورماتورس_كومبوسيتيون` | `yargy.visitor.TransformatorsComposition` | دالة |
| `يارجي_فيسيتور_فيسيتور` | `yargy.visitor.Visitor` | دالة |
| `يارجي_فيسيتور_فيسيتور_ريسولف_ميثود` | `yargy.visitor.Visitor.resolve_method` | دالة |
| `يارجي_فيسيتور_فيسيتور_فيسيت` | `yargy.visitor.Visitor.visit` | دالة |
| `يارجي_مورف_بريبار_فورم` | `yargy.morph.prepare_form` | دالة |
| `يارجي_مورف_بيمورفي_2_311_هوتفيكس` | `yargy.morph.pymorphy2_311_hotfix` | دالة |
| `يارجي_مورف_جرامس` | `yargy.morph.Grams` | دالة |
| `يارجي_مورف_جيندير` | `yargy.morph.Gender` | دالة |
| `يارجي_مورف_رقم` | `yargy.morph.Number` | دالة |
| `يارجي_مورف_فورم` | `yargy.morph.Form` | دالة |
| `يارجي_مورف_فورم_ينفليكت` | `yargy.morph.Form.inflect` | دالة |
| `يارجي_مورف_كاس` | `yargy.morph.Case` | دالة |
| `يارجي_مورف_مخزّن_مورف_اناليزير` | `yargy.morph.CachedMorphAnalyzer` | دالة |
| `يارجي_مورف_مورف_اناليزير` | `yargy.morph.MorphAnalyzer` | دالة |
| `يارجي_مورف_مورف_اناليزير_تشيك_جرام` | `yargy.morph.MorphAnalyzer.check_gram` | دالة |
| `يارجي_مورف_مورف_اناليزير_نورماليزيد` | `yargy.morph.MorphAnalyzer.normalized` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_فونكتيون_فونكتيون_نورماليزير` | `yargy.interpretation.normalizer.FunctionFunctionNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_فونكتيون_نورماليزير` | `yargy.interpretation.normalizer.FunctionNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_فونكتيون_نورماليزير_كوستوم` | `yargy.interpretation.normalizer.FunctionNormalizer.custom` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_كوستوم_نورماليزير` | `yargy.interpretation.normalizer.CustomNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_كونست_نورماليزير` | `yargy.interpretation.normalizer.ConstNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_مورف_فونكتيون_نورماليزير` | `yargy.interpretation.normalizer.MorphFunctionNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_مورف_نورماليزير` | `yargy.interpretation.normalizer.MorphNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_نورماليزيد_نورماليزير` | `yargy.interpretation.normalizer.NormalizedNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_نورماليزيد_نورماليزير_كوستوم` | `yargy.interpretation.normalizer.NormalizedNormalizer.custom` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_نورماليزير` | `yargy.interpretation.normalizer.Normalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_ينفليكتيد_نورماليزير` | `yargy.interpretation.normalizer.InflectedNormalizer` | دالة |
| `يارجي_ينتيربريتاتيون_نورماليزير_ينفليكتيد_نورماليزير_كوستوم` | `yargy.interpretation.normalizer.InflectedNormalizer.custom` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_اتريبوت_نتيجة` | `yargy.interpretation.interpretator.AttributeResult` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_اتريبوت_نورماليزير_ينتيربريتاتور` | `yargy.interpretation.interpretator.AttributeNormalizerInterpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_اتريبوت_ينتيربريتاتور` | `yargy.interpretation.interpretator.AttributeInterpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_بريبار_اتريبوت_ينتيربريتاتور` | `yargy.interpretation.interpretator.prepare_attribute_interpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_بريبار_توكين_ينتيربريتاتور` | `yargy.interpretation.interpretator.prepare_token_interpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_بريبار_رول_ينتيربريتاتور` | `yargy.interpretation.interpretator.prepare_rule_interpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_سلسلة` | `yargy.interpretation.interpretator.Chain` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_فاكت_نتيجة` | `yargy.interpretation.interpretator.FactResult` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_فاكت_ينتيربريتاتور` | `yargy.interpretation.interpretator.FactInterpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_نورماليزير_نتيجة` | `yargy.interpretation.interpretator.NormalizerResult` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_نورماليزير_ينتيربريتاتور` | `yargy.interpretation.interpretator.NormalizerInterpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_ينتيربريتاتور` | `yargy.interpretation.interpretator.Interpretator` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_ينتيربريتاتور_نتيجة` | `yargy.interpretation.interpretator.InterpretatorResult` | دالة |
| `يارجي_ينتيربريتاتيون_ينتيربريتاتور_ينتيربريتاتور_ينبوت` | `yargy.interpretation.interpretator.InterpretatorInput` | دالة |
| `يارجي_بريديكاتيس_بانك_INT` | `yargy.predicates.bank.INT` | ثابت |
| `يارجي_تري_ترانسفورماتورس_BLUE` | `yargy.tree.transformators.BLUE` | ثابت |
| `يارجي_تري_ترانسفورماتورس_GREEN` | `yargy.tree.transformators.GREEN` | ثابت |
| `يارجي_توكينيزير_EOL` | `yargy.tokenizer.EOL` | ثابت |
| `يارجي_توكينيزير_INT` | `yargy.tokenizer.INT` | ثابت |
| `يارجي_توكينيزير_LATIN` | `yargy.tokenizer.LATIN` | ثابت |
| `يارجي_توكينيزير_LEFT_كوتيس` | `yargy.tokenizer.LEFT_QUOTES` | ثابت |
| `يارجي_توكينيزير_OTHER` | `yargy.tokenizer.OTHER` | ثابت |
| `يارجي_توكينيزير_PUNCT` | `yargy.tokenizer.PUNCT` | ثابت |
| `يارجي_توكينيزير_RIGHT_كوتيس` | `yargy.tokenizer.RIGHT_QUOTES` | ثابت |
| `يارجي_توكينيزير_جينيرال_كوتيس` | `yargy.tokenizer.GENERAL_QUOTES` | ثابت |
| `يارجي_توكينيزير_روسيان` | `yargy.tokenizer.RUSSIAN` | ثابت |
| `يارجي_توكينيزير_كوتيس` | `yargy.tokenizer.QUOTES` | ثابت |
| `يارجي_دوت_BLUE` | `yargy.dot.BLUE` | ثابت |
| `يارجي_دوت_GRAY` | `yargy.dot.GRAY` | ثابت |
| `يارجي_دوت_GREEN` | `yargy.dot.GREEN` | ثابت |
| `يارجي_دوت_PIPE` | `yargy.dot.PIPE` | ثابت |
| `يارجي_دوت_RED` | `yargy.dot.RED` | ثابت |
| `يارجي_دوت_بوربل` | `yargy.dot.PURPLE` | ثابت |
| `يارجي_دوت_داركجري` | `yargy.dot.DARKGRAY` | ثابت |
| `يارجي_دوت_سيلفير` | `yargy.dot.SILVER` | ثابت |
| `يارجي_دوت_ورانج` | `yargy.dot.ORANGE` | ثابت |
| `يارجي_مورف_CACHE_SIZE` | `yargy.morph.CACHE_SIZE` | ثابت |
