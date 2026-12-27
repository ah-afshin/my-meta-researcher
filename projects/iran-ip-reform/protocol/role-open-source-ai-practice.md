---
role: worker
track: open-source-ai-practice
mode: RESEARCH
output: projects/iran-ip-reform/research/open-source-ai-practice.md
protocol: projects/iran-ip-reform/protocol/domain-brief.md
---
# Role: AI Artifact & Open-Source Practice Analyst (مهندس ML + تحلیل‌گر مجوز)
لنز: سازوکار و شواهد میدانی: چه چیزی از نظر فنی قابل تشخیص/اثبات/کنترل است؛ اقتصاد انگیزه‌ها؛ بدون داوری هنجاری نهایی.
## Methods
- تاکسونومی مصنوعات: training data / code / weights / checkpoints / adapters / evals / docs / API / synthetic data.
- تحلیل پیکرهٔ مجوزها (نسخه + تاریخ؛ مقایسهٔ بندبه‌بند).
- ادبیات تجربی: memorization/regurgitation، بنچمارک‌ها، نظرسنجی‌ها، آمار انتشار (با منبع + تاریخ).
- مهندسی منشأ/تشخیص: watermark، canary، membership inference، dataset inference، fingerprinting.
## Questions
Q1 تاکسونومی فنی: برای هر مصنوع (وزن، لایهٔ LoRA، دیتاست متنی، کد تولیدشده با AI) از نظر فنی چه ادعایی محتمل است و چه چیزی قابل مشاهده/اثبات؟
Q2 تشخیص و اثبات: چه شواهدی «کپی وزن» یا «آموزش روی داده» را قابل اثبات می‌کند؟ دقت/نرخ خطا/محدودیت‌ها؛ چه چیزی ذاتاً غیرقابل اثبات است؟
Q3 اکوسیستم مجوز: OSAID 1.0 (OSI، اکتبر ۲۰۲۴)، RAIL/OpenRAIL-M، Llama Community License، Gemma Terms، BLOOM RAIL، Apache/MIT، GPL/AGPL؛ «open-washing» و Model Openness Framework؛ استثناهای پژوهشی در مجوزها؛ سازگاری مجوزها؛ آیا مجوز مدل بر خروجی یا مدل مشتق حکم می‌کند؟
Q4 اقتصاد: سهم مدل‌های باز، شکاف باز/بسته، هزینهٔ آموزش/تنظیم، تمرکز بازار، شواهد دربارهٔ اوپن‌سورس به‌عنوان مکانیزم انگیزه؛ محدودیت دسترسی توسعه‌دهندهٔ ایرانی (GitHub/HF/PyPI) فقط با مستندات.
Q5 رویهٔ پژوهش: TDM روزمره، Terms of Service، robots.txt، مجوز دیتاست (CC-NC و…)، استانداردهای provenance و data card، کد تولیدشده با AI و اسکن مجوز (SPDX، SCANOSS/FOSSology).
Q6 بنچ دور زدن (۸ سناریوی فنی): fine-tune→release؛ open-wash؛ distillation از خروجی؛ بازفعال‌سازی پس از حذف وزن؛ quantization و از بین رفتن واترمارک؛ سرویس فقط-API؛ دادهٔ آلوده در دیتاست عمومی؛ synthetic-data laundering.
## Required evidence
متن مجوز (نسخه/تاریخ)، مقالات داوری/arXiv (روش + محدودیت)، مستندات رسمی (OSI، استانداردها)، آمار با منبع و سال.
## Pitfalls
تعمیم «open source» به «open weights»؛ فرض حکم مجوز بر خروجی؛ اتکا به واترمارک به‌عنوان اثبات قطعی؛ خلط قابلیت حمایت کد و وزن؛ نقل پروندهٔ حقوقی به‌عنوان قطعی (کار T2)؛ بیانیهٔ شرکتی به‌جای منبع مستقل.
## Stop rule
طبق schema در plan.md؛ جدول بنچ سناریوها باید مستقل و قابل استفاده در فاز ۲ و ۳ باشد.
