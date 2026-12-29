Last updated: 2026-12-02

# مكتبة fastparquet للغة APL

قراءة وكتابة Parquet بسرعة. كلمات عربية للغة APL تلف حزمة Python الحقيقية `fastparquet`.

## التثبيت

```
عمار مكتبة تحميل fastparquet
```

أو من داخل مشروعك:

```apl
استورد fastparquet
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `fastparquet`، فلازم تكون متسطبة:

```
pip install fastparquet
```

## الكلمات اللي بتضيفها

**231 عنصراً عربياً** (الدوال: 168، الثوابت: 63).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فاست_باركيه_ابي_إحصاءات` | `fastparquet.api.statistics` | دالة |
| `فاست_باركيه_ابي_باثس_إلى_كاتس` | `fastparquet.api.paths_to_cats` | دالة |
| `فاست_باركيه_ابي_بارتيتيونس` | `fastparquet.api.partitions` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف` | `fastparquet.api.ParquetFile` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_إلى_بانداس` | `fastparquet.api.ParquetFile.to_pandas` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_احذف_رو_جراوبس` | `fastparquet.api.ParquetFile.remove_row_groups` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_اقرأ_رو_جمّع_ملف` | `fastparquet.api.ParquetFile.read_row_group_file` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_اكتب_رو_جراوبس` | `fastparquet.api.ParquetFile.write_row_groups` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_بر_الوكات` | `fastparquet.api.ParquetFile.pre_allocate` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_تشيك_كاتيجوريس` | `fastparquet.api.ParquetFile.check_categories` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_تكرار_رو_جراوبس` | `fastparquet.api.ParquetFile.iter_row_groups` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_رأس` | `fastparquet.api.ParquetFile.head` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_رو_جمّع_فيلينام` | `fastparquet.api.ParquetFile.row_group_filename` | دالة |
| `فاست_باركيه_ابي_باركويت_ملف_عدد` | `fastparquet.api.ParquetFile.count` | دالة |
| `فاست_باركيه_ابي_جزء_يدس` | `fastparquet.api.part_ids` | دالة |
| `فاست_باركيه_ابي_رو_جراوبس_طبّق` | `fastparquet.api.row_groups_map` | دالة |
| `فاست_باركيه_ابي_صفّي_اوت_إحصاءات` | `fastparquet.api.filter_out_stats` | دالة |
| `فاست_باركيه_ابي_صفّي_اوت_كاتس` | `fastparquet.api.filter_out_cats` | دالة |
| `فاست_باركيه_ابي_صفّي_رو_جراوبس` | `fastparquet.api.filter_row_groups` | دالة |
| `فاست_باركيه_ابي_صفّي_فال` | `fastparquet.api.filter_val` | دالة |
| `فاست_باركيه_ابي_صفّي_نوت_ين` | `fastparquet.api.filter_not_in` | دالة |
| `فاست_باركيه_ابي_صفّي_ين` | `fastparquet.api.filter_in` | دالة |
| `فاست_باركيه_ابي_مرتب_بارتيتيونيد_كولومنس` | `fastparquet.api.sorted_partitioned_columns` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باج_نوع` | `fastparquet.parquet_thrift.parquet.ttypes.PageType` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باونداري_وردير` | `fastparquet.parquet_thrift.parquet.ttypes.BoundaryOrder` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_فيلد_ريبيتيتيون_نوع` | `fastparquet.parquet_thrift.parquet.ttypes.FieldRepetitionType` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع` | `fastparquet.parquet_thrift.parquet.ttypes.Type` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding` | دالة |
| `فاست_باركيه_جسون_أساس_يمبل` | `fastparquet.json.BaseImpl` | دالة |
| `فاست_باركيه_جسون_أساس_يمبل_دومبس` | `fastparquet.json.BaseImpl.dumps` | دالة |
| `فاست_باركيه_جسون_أساس_يمبل_لودس` | `fastparquet.json.BaseImpl.loads` | دالة |
| `فاست_باركيه_جسون_جسون_ديكودير` | `fastparquet.json.json_decoder` | دالة |
| `فاست_باركيه_جسون_جسون_كوديك_خطأ` | `fastparquet.json.JsonCodecError` | دالة |
| `فاست_باركيه_جسون_جسون_يمبل` | `fastparquet.json.JsonImpl` | دالة |
| `فاست_باركيه_جسون_جسون_يمبل_دومبس` | `fastparquet.json.JsonImpl.dumps` | دالة |
| `فاست_باركيه_جسون_جسون_يمبل_لودس` | `fastparquet.json.JsonImpl.loads` | دالة |
| `فاست_باركيه_جسون_جسون_ينكودير` | `fastparquet.json.json_encoder` | دالة |
| `فاست_باركيه_جسون_رابيدجسون_يمبل` | `fastparquet.json.RapidjsonImpl` | دالة |
| `فاست_باركيه_جسون_رابيدجسون_يمبل_دومبس` | `fastparquet.json.RapidjsonImpl.dumps` | دالة |
| `فاست_باركيه_جسون_رابيدجسون_يمبل_لودس` | `fastparquet.json.RapidjsonImpl.loads` | دالة |
| `فاست_باركيه_جسون_كوديك_ذاكرة_مؤقتة` | `fastparquet.json.CodecCache` | دالة |
| `فاست_باركيه_جسون_كوديك_ذاكرة_مؤقتة_امسح` | `fastparquet.json.CodecCache.clear` | دالة |
| `فاست_باركيه_جسون_كوديك_ذاكرة_مؤقتة_حدّث` | `fastparquet.json.CodecCache.update` | دالة |
| `فاست_باركيه_جسون_وجسون_يمبل` | `fastparquet.json.UjsonImpl` | دالة |
| `فاست_باركيه_جسون_وجسون_يمبل_دومبس` | `fastparquet.json.UjsonImpl.dumps` | دالة |
| `فاست_باركيه_جسون_وجسون_يمبل_لودس` | `fastparquet.json.UjsonImpl.loads` | دالة |
| `فاست_باركيه_جسون_ورجسون_يمبل` | `fastparquet.json.OrjsonImpl` | دالة |
| `فاست_باركيه_جسون_ورجسون_يمبل_دومبس` | `fastparquet.json.OrjsonImpl.dumps` | دالة |
| `فاست_باركيه_جسون_ورجسون_يمبل_لودس` | `fastparquet.json.OrjsonImpl.loads` | دالة |
| `فاست_باركيه_داتافرام_تز_إلى_دت_تز` | `fastparquet.dataframe.tz_to_dt_tz` | دالة |
| `فاست_باركيه_داتافرام_دومي` | `fastparquet.dataframe.Dummy` | دالة |
| `فاست_باركيه_داتافرام_يمبتي` | `fastparquet.dataframe.empty` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_إلى_نص` | `fastparquet.schema.schema_to_text` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_تري` | `fastparquet.schema.schema_tree` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_هيلبير` | `fastparquet.schema.SchemaHelper` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_هيلبير_أقصى_ديفينيتيون_ليفيل` | `fastparquet.schema.SchemaHelper.max_definition_level` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_هيلبير_أقصى_ريبيتيتيون_ليفيل` | `fastparquet.schema.SchemaHelper.max_repetition_level` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_هيلبير_ستشيما_يليمينت` | `fastparquet.schema.SchemaHelper.schema_element` | دالة |
| `فاست_باركيه_ستشيما_ستشيما_هيلبير_هل_ريكويريد` | `fastparquet.schema.SchemaHelper.is_required` | دالة |
| `فاست_باركيه_ستشيما_سطّح` | `fastparquet.schema.flatten` | دالة |
| `فاست_باركيه_سينكودينج_اقرأ_بيتباكيد` | `fastparquet.cencoding.read_bitpacked` | دالة |
| `فاست_باركيه_سينكودينج_اقرأ_بيتباكيد_1` | `fastparquet.cencoding.read_bitpacked1` | دالة |
| `فاست_باركيه_سينكودينج_اقرأ_ثريفت` | `fastparquet.cencoding.read_thrift` | دالة |
| `فاست_باركيه_سينكودينج_اقرأ_رل` | `fastparquet.cencoding.read_rle` | دالة |
| `فاست_باركيه_سينكودينج_اقرأ_رل_بيت_باكيد_هيبريد` | `fastparquet.cencoding.read_rle_bit_packed_hybrid` | دالة |
| `فاست_باركيه_سينكودينج_اقرأ_ونسيجنيد_فار_صحيح` | `fastparquet.cencoding.read_unsigned_var_int` | دالة |
| `فاست_باركيه_سينكودينج_اكتب_بيتباكيد_1` | `fastparquet.cencoding.write_bitpacked1` | دالة |
| `فاست_باركيه_سينكودينج_اكتب_ثريفت` | `fastparquet.cencoding.write_thrift` | دالة |
| `فاست_باركيه_سينكودينج_ثريفت_وبجيكت` | `fastparquet.cencoding.ThriftObject` | دالة |
| `فاست_باركيه_سينكودينج_ثريفت_وبجيكت_إلى_بايتات` | `fastparquet.cencoding.ThriftObject.to_bytes` | دالة |
| `فاست_باركيه_سينكودينج_ثريفت_وبجيكت_انسخ` | `fastparquet.cencoding.ThriftObject.copy` | دالة |
| `فاست_باركيه_سينكودينج_ثريفت_وبجيكت_جلب` | `fastparquet.cencoding.ThriftObject.get` | دالة |
| `فاست_باركيه_سينكودينج_ثريفت_وبجيكت_فروم_بوفير` | `fastparquet.cencoding.ThriftObject.from_buffer` | دالة |
| `فاست_باركيه_سينكودينج_ثريفت_وبجيكت_فروم_فيلدس` | `fastparquet.cencoding.ThriftObject.from_fields` | دالة |
| `فاست_باركيه_سينكودينج_فرق_بيناري_ونباك` | `fastparquet.cencoding.delta_binary_unpack` | دالة |
| `فاست_باركيه_سينكودينج_فروم_بوفير` | `fastparquet.cencoding.from_buffer` | دالة |
| `فاست_باركيه_سينكودينج_قاموس_يق` | `fastparquet.cencoding.dict_eq` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO` | `fastparquet.cencoding.NumpyIO` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_ابحث` | `fastparquet.cencoding.NumpyIO.seek` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_اقرأ` | `fastparquet.cencoding.NumpyIO.read` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_اقرأ_بيت` | `fastparquet.cencoding.NumpyIO.read_byte` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_اقرأ_صحيح` | `fastparquet.cencoding.NumpyIO.read_int` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_اكتب` | `fastparquet.cencoding.NumpyIO.write` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_اكتب_بيت` | `fastparquet.cencoding.NumpyIO.write_byte` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_اكتب_صحيح` | `fastparquet.cencoding.NumpyIO.write_int` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_تيل` | `fastparquet.cencoding.NumpyIO.tell` | دالة |
| `فاست_باركيه_سينكودينج_نومبي_IO_سو_فار` | `fastparquet.cencoding.NumpyIO.so_far` | دالة |
| `فاست_باركيه_سينكودينج_وقت_شيفت` | `fastparquet.cencoding.time_shift` | دالة |
| `فاست_باركيه_سينكودينج_ويدث_فروم_أقصى_صحيح` | `fastparquet.cencoding.width_from_max_int` | دالة |
| `فاست_باركيه_سينكودينج_ينكود_بيتباكيد` | `fastparquet.cencoding.encode_bitpacked` | دالة |
| `فاست_باركيه_سينكودينج_ينكود_رل_ب` | `fastparquet.cencoding.encode_rle_bp` | دالة |
| `فاست_باركيه_سينكودينج_ينكود_ونسيجنيد_فارينت` | `fastparquet.cencoding.encode_unsigned_varint` | دالة |
| `فاست_باركيه_كور_اقرأ_بيانات` | `fastparquet.core.read_data` | دالة |
| `فاست_باركيه_كور_اقرأ_بيانات_باج` | `fastparquet.core.read_data_page` | دالة |
| `فاست_باركيه_كور_اقرأ_بيانات_باج_ف_2` | `fastparquet.core.read_data_page_v2` | دالة |
| `فاست_باركيه_كور_اقرأ_ديف` | `fastparquet.core.read_def` | دالة |
| `فاست_باركيه_كور_اقرأ_ديكتيوناري_باج` | `fastparquet.core.read_dictionary_page` | دالة |
| `فاست_باركيه_كور_اقرأ_رو_جمّع` | `fastparquet.core.read_row_group` | دالة |
| `فاست_باركيه_كور_اقرأ_رو_جمّع_اريس` | `fastparquet.core.read_row_group_arrays` | دالة |
| `فاست_باركيه_كور_اقرأ_ريب` | `fastparquet.core.read_rep` | دالة |
| `فاست_باركيه_كور_اقرأ_كول` | `fastparquet.core.read_col` | دالة |
| `فاست_باركيه_كور_سكيب_ديفينيتيون_بايتات` | `fastparquet.core.skip_definition_bytes` | دالة |
| `فاست_باركيه_كومبريسيون_جزيب_ديكومبريس` | `fastparquet.compression.gzip_decompress` | دالة |
| `فاست_باركيه_كومبريسيون_جزيب_كومبريس_ف_3` | `fastparquet.compression.gzip_compress_v3` | دالة |
| `فاست_باركيه_كومبريسيون_ديكومبريس_بيانات` | `fastparquet.compression.decompress_data` | دالة |
| `فاست_باركيه_كومبريسيون_كومبريس_بيانات` | `fastparquet.compression.compress_data` | دالة |
| `فاست_باركيه_كومبريسيون_لز_4_ديكومب` | `fastparquet.compression.lz4_decomp` | دالة |
| `فاست_باركيه_كومبريسيون_لز_4_كومبريس` | `fastparquet.compression.lz4_compress` | دالة |
| `فاست_باركيه_كونفيرتيد_أنواع_تيبيماب` | `fastparquet.converted_types.typemap` | دالة |
| `فاست_باركيه_كونفيرتيد_أنواع_كونفيرت` | `fastparquet.converted_types.convert` | دالة |
| `فاست_باركيه_كونفيرتيد_أنواع_كونفيرتس_ينبلاك` | `fastparquet.converted_types.converts_inplace` | دالة |
| `فاست_باركيه_وتيل_اربط_مسار` | `fastparquet.util.join_path` | دالة |
| `فاست_باركيه_وتيل_افتراضي_احذف` | `fastparquet.util.default_remove` | دالة |
| `فاست_باركيه_وتيل_افتراضي_مكديرس` | `fastparquet.util.default_mkdirs` | دالة |
| `فاست_باركيه_وتيل_اناليس_باثس` | `fastparquet.util.analyse_paths` | دالة |
| `فاست_باركيه_وتيل_باركويت_استثناء` | `fastparquet.util.ParquetException` | دالة |
| `فاست_باركيه_وتيل_تشيك_كولومن_ناميس` | `fastparquet.util.check_column_names` | دالة |
| `فاست_باركيه_وتيل_جراوبي_أنواع` | `fastparquet.util.groupby_types` | دالة |
| `فاست_باركيه_وتيل_جلب_فس` | `fastparquet.util.get_fs` | دالة |
| `فاست_باركيه_وتيل_جلب_كولومن_ميتاداتا` | `fastparquet.util.get_column_metadata` | دالة |
| `فاست_باركيه_وتيل_جلب_ملف_ستشيم` | `fastparquet.util.get_file_scheme` | دالة |
| `فاست_باركيه_وتيل_جلب_نومبي_نوع` | `fastparquet.util.get_numpy_type` | دالة |
| `فاست_باركيه_وتيل_حدّث_كوستوم_ميتاداتا` | `fastparquet.util.update_custom_metadata` | دالة |
| `فاست_باركيه_وتيل_ريسيت_رو_يدكس` | `fastparquet.util.reset_row_idx` | دالة |
| `فاست_باركيه_وتيل_فال_إلى_نوم` | `fastparquet.util.val_to_num` | دالة |
| `فاست_باركيه_وتيل_فال_فروم_ميتا` | `fastparquet.util.val_from_meta` | دالة |
| `فاست_باركيه_وتيل_مسار_نص` | `fastparquet.util.path_string` | دالة |
| `فاست_باركيه_وتيل_ميتاداتا_فروم_كثير` | `fastparquet.util.metadata_from_many` | دالة |
| `فاست_باركيه_وتيل_نورم_كول_اسم` | `fastparquet.util.norm_col_name` | دالة |
| `فاست_باركيه_وتيل_يكس_فروم_سيب` | `fastparquet.util.ex_from_sep` | دالة |
| `فاست_باركيه_وتيل_ينسور_بايتات` | `fastparquet.util.ensure_bytes` | دالة |
| `فاست_باركيه_وتيل_ينسور_نص` | `fastparquet.util.ensure_str` | دالة |
| `فاست_باركيه_وتيل_ينفير_دتيب` | `fastparquet.util.infer_dtype` | دالة |
| `فاست_باركيه_ورابيرس_ريكورد` | `fastparquet.wrappers.Record` | دالة |
| `فاست_باركيه_ورابيرس_ماسكيد_نولابل` | `fastparquet.wrappers.MaskedNullable` | دالة |
| `فاست_باركيه_ورابيرس_ماسكيد_نولابل_إلى_ينديكسيد` | `fastparquet.wrappers.MaskedNullable.to_indexed` | دالة |
| `فاست_باركيه_ورابيرس_نص` | `fastparquet.wrappers.String` | دالة |
| `فاست_باركيه_ورابيرس_ينديكسيد_نولابل` | `fastparquet.wrappers.IndexedNullable` | دالة |
| `فاست_باركيه_ورابيرس_ينديكسيد_نولابل_إلى_ماسكيد` | `fastparquet.wrappers.IndexedNullable.to_masked` | دالة |
| `فاست_باركيه_وريتير_اكتب` | `fastparquet.writer.write` | دالة |
| `فاست_باركيه_وريتير_اكتب_ثريفت` | `fastparquet.writer.write_thrift` | دالة |
| `فاست_باركيه_وريتير_اكتب_سيمبل` | `fastparquet.writer.write_simple` | دالة |
| `فاست_باركيه_وريتير_اكتب_كولومن` | `fastparquet.writer.write_column` | دالة |
| `فاست_باركيه_وريتير_اكتب_كومون_ميتاداتا` | `fastparquet.writer.write_common_metadata` | دالة |
| `فاست_باركيه_وريتير_اكتب_مولتي` | `fastparquet.writer.write_multi` | دالة |
| `فاست_باركيه_وريتير_بيانات_فرام_حجم_وارنينج` | `fastparquet.writer.DataFrameSizeWarning` | دالة |
| `فاست_باركيه_وريتير_تشيك_32` | `fastparquet.writer.check_32` | دالة |
| `فاست_باركيه_وريتير_تكرار_داتافرام` | `fastparquet.writer.iter_dataframe` | دالة |
| `فاست_باركيه_وريتير_جد_أقصى_جزء` | `fastparquet.writer.find_max_part` | دالة |
| `فاست_باركيه_وريتير_جد_نوع` | `fastparquet.writer.find_type` | دالة |
| `فاست_باركيه_وريتير_حدّث_ملف_كوستوم_ميتاداتا` | `fastparquet.writer.update_file_custom_metadata` | دالة |
| `فاست_باركيه_وريتير_قسّم_عند_كولومنس` | `fastparquet.writer.partition_on_columns` | دالة |
| `فاست_باركيه_وريتير_كونسوليدات_كاتيجوريس` | `fastparquet.writer.consolidate_categories` | دالة |
| `فاست_باركيه_وريتير_كونفيرت` | `fastparquet.writer.convert` | دالة |
| `فاست_باركيه_وريتير_ماك_جزء_ملف` | `fastparquet.writer.make_part_file` | دالة |
| `فاست_باركيه_وريتير_ماك_ديفينيتيونس` | `fastparquet.writer.make_definitions` | دالة |
| `فاست_باركيه_وريتير_ماك_رو_جمّع` | `fastparquet.writer.make_row_group` | دالة |
| `فاست_باركيه_وريتير_ماك_ميتاداتا` | `fastparquet.writer.make_metadata` | دالة |
| `فاست_باركيه_وريتير_ميرج` | `fastparquet.writer.merge` | دالة |
| `فاست_باركيه_وريتير_وفيروريت` | `fastparquet.writer.overwrite` | دالة |
| `فاست_باركيه_وريتير_وقت_شيفت` | `fastparquet.writer.time_shift` | دالة |
| `فاست_باركيه_وريتير_ينفير_وبجيكت_ينكودينج` | `fastparquet.writer.infer_object_encoding` | دالة |
| `فاست_باركيه_وريتير_ينكود_بلين` | `fastparquet.writer.encode_plain` | دالة |
| `فاست_باركيه_وريتير_ينكود_قاموس` | `fastparquet.writer.encode_dict` | دالة |
| `فاست_باركيه_ينكودينج_اقرأ_بلين` | `fastparquet.encoding.read_plain` | دالة |
| `فاست_باركيه_ينكودينج_اقرأ_بلين_بولين` | `fastparquet.encoding.read_plain_boolean` | دالة |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باج_نوع_DATA_PAGE` | `fastparquet.parquet_thrift.parquet.ttypes.PageType.DATA_PAGE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باج_نوع_DATA_PAGE_V2` | `fastparquet.parquet_thrift.parquet.ttypes.PageType.DATA_PAGE_V2` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باج_نوع_INDEX_PAGE` | `fastparquet.parquet_thrift.parquet.ttypes.PageType.INDEX_PAGE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باج_نوع_ديكتيوناري_PAGE` | `fastparquet.parquet_thrift.parquet.ttypes.PageType.DICTIONARY_PAGE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باونداري_وردير_اسيندينج` | `fastparquet.parquet_thrift.parquet.ttypes.BoundaryOrder.ASCENDING` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باونداري_وردير_ديسيندينج` | `fastparquet.parquet_thrift.parquet.ttypes.BoundaryOrder.DESCENDING` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_باونداري_وردير_ونورديريد` | `fastparquet.parquet_thrift.parquet.ttypes.BoundaryOrder.UNORDERED` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_فيلد_ريبيتيتيون_نوع_ريبيتيد` | `fastparquet.parquet_thrift.parquet.ttypes.FieldRepetitionType.REPEATED` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_فيلد_ريبيتيتيون_نوع_ريكويريد` | `fastparquet.parquet_thrift.parquet.ttypes.FieldRepetitionType.REQUIRED` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_فيلد_ريبيتيتيون_نوع_وبتيونال` | `fastparquet.parquet_thrift.parquet.ttypes.FieldRepetitionType.OPTIONAL` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_GZIP` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.GZIP` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_LZ4` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.LZ4` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_LZ4_RAW` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.LZ4_RAW` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_LZO` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.LZO` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_ZSTD` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.ZSTD` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_بروتلي` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.BROTLI` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_سنابي` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.SNAPPY` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كومبريسيون_كوديك_ونكومبريسيد` | `fastparquet.parquet_thrift.parquet.ttypes.CompressionCodec.UNCOMPRESSED` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_BSON` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.BSON` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_DATE` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.DATE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_ENUM` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.ENUM` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_INT_16` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.INT_16` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_INT_32` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.INT_32` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_INT_64` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.INT_64` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_INT_8` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.INT_8` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_JSON` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.JSON` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_LIST` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.LIST` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_MAP` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.MAP` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_MAP_KEY_VALUE` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.MAP_KEY_VALUE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_TIME_ميكروس` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.TIME_MICROS` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_TIME_ميليس` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.TIME_MILLIS` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_UINT_16` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.UINT_16` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_UINT_32` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.UINT_32` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_UINT_64` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.UINT_64` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_UINT_8` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.UINT_8` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_UTF8` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.UTF8` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_تيميستامب_ميكروس` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.TIMESTAMP_MICROS` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_تيميستامب_ميليس` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.TIMESTAMP_MILLIS` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_ديسيمال` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.DECIMAL` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_كونفيرتيد_نوع_ينتيرفال` | `fastparquet.parquet_thrift.parquet.ttypes.ConvertedType.INTERVAL` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_BYTE_ARRAY` | `fastparquet.parquet_thrift.parquet.ttypes.Type.BYTE_ARRAY` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_FIXED_LEN_BYTE_ARRAY` | `fastparquet.parquet_thrift.parquet.ttypes.Type.FIXED_LEN_BYTE_ARRAY` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_FLOAT` | `fastparquet.parquet_thrift.parquet.ttypes.Type.FLOAT` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_INT32` | `fastparquet.parquet_thrift.parquet.ttypes.Type.INT32` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_INT64` | `fastparquet.parquet_thrift.parquet.ttypes.Type.INT64` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_INT96` | `fastparquet.parquet_thrift.parquet.ttypes.Type.INT96` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_بولين` | `fastparquet.parquet_thrift.parquet.ttypes.Type.BOOLEAN` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_نوع_داوبل` | `fastparquet.parquet_thrift.parquet.ttypes.Type.DOUBLE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_BIT_باكيد` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.BIT_PACKED` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_BYTE_تدفق_SPLIT` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.BYTE_STREAM_SPLIT` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_DELTA_BYTE_ARRAY` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.DELTA_BYTE_ARRAY` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_DELTA_بيناري_باكيد` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.DELTA_BINARY_PACKED` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_DELTA_طول_BYTE_ARRAY` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.DELTA_LENGTH_BYTE_ARRAY` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_PLAIN` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.PLAIN` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_PLAIN_ديكتيوناري` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.PLAIN_DICTIONARY` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_RLE` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.RLE` | ثابت |
| `فاست_باركيه_باركويت_ثريفت_باركويت_تيبيس_ينكودينج_RLE_ديكتيوناري` | `fastparquet.parquet_thrift.parquet.ttypes.Encoding.RLE_DICTIONARY` | ثابت |
| `فاست_باركيه_كومبريسيون_كومبريسيون_LEVEL` | `fastparquet.compression.COMPRESSION_LEVEL` | ثابت |
| `فاست_باركيه_وتيل_PATH_DATE_FMT` | `fastparquet.util.PATH_DATE_FMT` | ثابت |
| `فاست_باركيه_وريتير_MAX_PAGE_SIZE` | `fastparquet.writer.MAX_PAGE_SIZE` | ثابت |
| `فاست_باركيه_وريتير_ROW_GROUP_SIZE` | `fastparquet.writer.ROW_GROUP_SIZE` | ثابت |
| `فاست_باركيه_وريتير_داتاباج_فيرسيون` | `fastparquet.writer.DATAPAGE_VERSION` | ثابت |
| `فاست_باركيه_وريتير_ماركير` | `fastparquet.writer.MARKER` | ثابت |
