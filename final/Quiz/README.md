# Quiz — тест финального задания

Тестовая часть Final Assignment: 25 вопросов в пяти блоках. Вопросы и варианты ответов приведены на английском, как в Контесте, в том порядке, в каком они стоят на экране. Выбранный ответ отмечен ✅, ниже каждого вопроса — объяснение, почему он верный и почему не подходят остальные. English version: [README_ENG.md](README_ENG.md).

Итоговые вердикты Контеста здесь не записаны. Два ответа менее надёжны, чем остальные, они помечены ⚠️: Q2_3 и Q5_1.

## Сводка

| Вопрос | Тема | Ответ |
|---|---|---|
| Q1_1 | Переход от ad hoc к системе решений | 2 |
| Q1_2 | Роли контекста и методологии | 1 |
| Q1_3 | Первый шаг при падении заказов | 3 |
| Q1_4 | Может ли медиана превышать среднее | 2 |
| Q1_5 | Контрфактуал для одного региона | 3 |
| Q2_1 | Почему валидный SQL даёт неверный ответ | 4 |
| Q2_2 | Рабочий слой хранилища для агента | 3 |
| Q2_3 | ⚠️ Что хранить в базе знаний для ежедневной метрики | 2 |
| Q2_4 | Размер входного контекста | `15000` |
| Q2_5 | Агент не нашёл документ в базе знаний | 1 |
| Q3_1 | Что такое p-value | 4 |
| Q3_2 | Зачем задавать MDE заранее | 4 |
| Q3_3 | Формула MDE | 1 |
| Q3_4 | Как работает CUPED | 1 |
| Q3_5 | Фильтрация после воздействия | 2 |
| Q4_1 | Пользователь с незакрытым окном оттока | 3 |
| Q4_2 | Градиентный бустинг (несколько ответов) | 1, 2, 4 |
| Q4_3 | NDCG@3 | `0.5` |
| Q4_4 | Глобальный ROC-AUC и ранжирование внутри сессий | 2 |
| Q4_5 | LLM-судья с меткой `unknown` (несколько ответов) | 2, 3 |
| Q5_1 | ⚠️ Шесть компонентов окружения агента | 1 |
| Q5_2 | Инструмент против скилла | 2 |
| Q5_3 | Цикл агента | 3 |
| Q5_4 | Где ставить guardrails | 2 |
| Q5_5 | Семантический слой или критик | 1 |

---

## Блок 1. Аналитика как система решений

### Q1_1

**Which option best describes the shift from ad hoc analytics to an AI-powered decision-making system?**

1. An analyst uses AI to complete individual analyses faster, but rebuilds the context and chooses an analytical approach from scratch each time.
2. ✅ The company defines metrics, context, methodologies, and checks so recurring decisions can be made systematically.
3. The team automates reporting and anomaly detection, but the causes of changes and the rules for choosing actions remain undefined.
4. An agent generates recommendations from a template, and a manager approves them without a shared system for checking the quality of conclusions.

**Почему.** Система отличается от разовой аналитики тем, что метрики, контекст, методы и проверки описаны заранее и переиспользуются для повторяющихся решений. В каждом из остальных вариантов не хватает одного звена. В варианте 1 ИИ только ускоряет ad hoc-анализ, а контекст каждый раз собирается заново. В варианте 3 нет методов поиска причин и правил выбора действий. В варианте 4 нет общей системы проверки качества выводов.

### Q1_2

**How do context and methodology play different roles in an analysis?**

1. ✅ Context defines the set of possible decisions, while methodology determines the strength and reliability of the conclusion.
2. Context establishes the available facts and business constraints, while methodology guarantees a causal conclusion regardless of data quality.
3. Context is needed to select sources and segments, but once calculations start, it no longer affects how the result is interpreted.
4. Methodology can replace missing business context if the statistical method is sufficiently sophisticated.

**Почему.** Контекст отвечает на вопрос, что можно решать и в каких ограничениях. Методология отвечает на вопрос, насколько можно доверять выводу. Вариант 2 ломается на словах «regardless of data quality»: никакой метод не даёт гарантий при плохих данных. В варианте 3 контекст выпадает из интерпретации результата, хотя он там нужен. Вариант 4 неверен: даже очень сложная статистика не заменит знания бизнеса.

### Q1_3

**Orders for a service dropped by 12%. What is the most appropriate first step?**

1. First examine overall market trends and treat external changes as the main cause of the decline.
2. Attribute the decline to the latest product change and estimate how many users it affected.
3. ✅ Clarify the metric definition and break down the change by related metrics, time periods, and segments.
4. Build a short-term forecast from the historical time series and check whether the metric will return to its previous trend.

**Почему.** Сначала нужно понять, что именно упало и где: проверить определение метрики и разложить изменение на компоненты, периоды и сегменты. Варианты 1 и 2 заранее выбирают причину (рынок или последний релиз). Вариант 4 ждёт, вернётся ли метрика к тренду, вместо того чтобы искать причину.

### Q1_4

**All transaction amounts in the sample are strictly positive. Can the median transaction amount exceed the mean?**

1. No. For positive values, the mean is always at least as large as the median.
2. ✅ Yes. For example, most transaction amounts may be relatively high while a small share are very low.
3. Yes, but only if the sample includes negative transaction amounts.
4. No. The mean and median of positive transaction amounts always coincide when the sample is large enough.

**Почему.** Пример: суммы 1, 100, 100. Медиана здесь 100, а среднее только 67. Небольшая доля очень маленьких значений создаёт левый хвост и тянет среднее вниз, а положительность значений этому не мешает. Вариант 1 неверен: знак значений не задаёт порядок среднего и медианы. Варианту 3 отрицательные числа не нужны, пример выше целиком из положительных. Вариант 4 неверен: при асимметричном распределении среднее и медиана не сходятся, даже если выборка огромная.

### Q1_5

**A change was rolled out in one region. Randomization is impossible, but there is a long history for the metric and several untreated regions. Which approach is best for constructing a counterfactual?**

1. Compare the region's average metric before and after the rollout, adjusting only for an overall seasonal factor.
2. Compare the region with the average across all other regions without checking their similarity in the pre-treatment period.
3. ✅ Build a synthetic control by finding a weighted combination of regions that reproduces the target region's pre-rollout trend.
4. Fit a regression using only post-rollout data and include an indicator for whether each observation comes from the target region.

**Почему.** Условия совпадают с методом synthetic control: обработан один регион, есть несколько необработанных и длинная история. Из необработанных регионов собирают взвешенную копию, которая до запуска повторяла целевой, и эффект равен разнице после запуска. Вариант 1 (до/после с одной сезонной поправкой) не отделяет эффект от тренда и параллельных событий. Вариант 2 берёт среднее по регионам без проверки, похожи ли они на целевой. Вариант 4 использует только данные после запуска и смешивает эффект с исходными различиями регионов.

---

## Блок 2. Данные и контекст агента

### Q2_1

**Why can a syntactically valid SQL query from an agent produce the wrong business answer?**

1. The query may use an analytical data mart, whereas only raw logs can produce a reliable result.
2. Valid syntax guarantees the formula is correct, but it does not guarantee that the calculation is fast enough to support a decision.
3. The query may return data that is too granular, making any subsequent aggregation by the model statistically biased.
4. ✅ The model may lack information about what the metric means for the business, how current the data is, or how to interpret it.

**Почему.** Синтаксис отвечает только за то, что запрос выполнится. Без бизнес-определения метрики, знания о свежести данных и правил интерпретации агент считает не то: берёт не ту таблицу, не исключает отмены, опирается на устаревшую витрину. Вариант 1 неверен, витрины как раз нужны для надёжного результата. В варианте 2 синтаксис не гарантирует правильность формулы, а скорость здесь ни при чём. Вариант 3 неверен: агрегация детальных данных сама по себе смещения не создаёт.

### Q2_2

**Which data warehouse layer is usually the best primary working layer for an analytics agent?**

1. Raw logs without documentation.
2. Operational tables from source systems.
3. ✅ Analytical data marts with metadata, field descriptions, and data quality status.
4. A normalized business entity layer that requires many joins and additional interpretation of fields.

**Почему.** В витрине метрики уже посчитаны по согласованным правилам, поля описаны и видно, насколько данные свежие и качественные. Так меньше всего шансов, что агент неправильно поймёт данные. Сырые логи без документации и операционные таблицы источников агенту придётся интерпретировать самому, а бизнес-определений в них нет. Нормализованный слой требует много джойнов и своей интерпретации полей, а значит, даёт больше точек для ошибки.

### Q2_3 ⚠️

**What should a knowledge base store if an agent always needs the latest value of a metric that changes daily?**

1. The full history of metric values, copied into a knowledge base document each day.
2. ✅ Instructions on where and how to obtain the latest value from an external system.
3. The most recently calculated value and its update date, with the value replaced on a set schedule.
4. Several historical values with descriptions of the circumstances, but no single way to obtain the current value.

**Почему.** База знаний хранит устойчивые знания: что означает метрика, где она лежит и как её правильно получить. Значение, которое меняется каждый день, агент берёт из источника в момент запроса через инструмент, поэтому оно всегда свежее. Вариант 3 — самая правдоподобная ловушка: между обновлениями сохранённое значение устаревает, а если обновление сломается, агент будет уверенно выдавать старое число. Вариант 1 раздувает базу копиями истории и тоже устаревает. В варианте 4 нет способа получить текущее значение.

Уверенность здесь ниже, чем в остальных вопросах, потому что вариант 3 тоже выглядит разумно. Ответ выбран по принципу курса: контекст хранится в базе знаний, свежие данные агент получает инструментами.

### Q2_4

**The model's input context contains four blocks: 2,000 tokens for system instructions, 3,000 for rules, 4,500 for conversation history, and 5,500 for retrieved documents. How many tokens are in the input context altogether?**

✅ Ответ: `15000`

**Почему.** Входной контекст — это сумма всех блоков: 2 000 + 3 000 + 4 500 + 5 500 = 15 000 токенов.

### Q2_5

**A document with the correct metric definition is in the knowledge base, but the agent did not use it because it could not find it. What should be improved first?**

1. ✅ Indexing and search, along with the document's wording and use of synonyms.
2. The number of documents retrieved per query, so the agent always receives a broader set of materials.
3. The system prompt, by copying the metric definition and other frequently used documents into it in full.
4. The size of the context window, so the entire knowledge base can be loaded into the model for every query without a search step.

**Почему.** Документ в базе есть, но агент его не нашёл, значит, проблема в поиске. Чинить нужно индексацию и сам поиск, а также формулировки документа: метрику часто ищут по синониму. Остальные варианты обходят проблему, а не решают её. Вариант 2 добавляет шум, и нужный документ всё равно может не попасть в выдачу. Вариант 3 раздувает системный промпт и не масштабируется. Вариант 4 дорогой, к тому же в длинном контексте модель хуже находит нужное.

---

## Блок 3. Эксперименты

### Q3_1

**What does the p-value mean in an A/B test?**

1. The probability that the null hypothesis is true.
2. The size of the true effect.
3. The proportion of users included in the test.
4. ✅ The probability of observing a result at least as extreme as the one observed, assuming the null hypothesis is true.

**Почему.** Это определение p-value. Вариант 1 — классическая ошибка интерпретации: p-value считается при условии, что H0 верна, и не говорит, насколько вероятна сама H0. Размер эффекта и доля пользователей в тесте к p-value отношения не имеют.

### Q3_2

**Why specify the minimum detectable effect (MDE) before launching an experiment?**

1. To guarantee a positive result.
2. To choose the best-performing metric after the experiment.
3. To exclude users who did not trigger the target event.
4. ✅ To choose the smallest practically meaningful effect and calculate the required sample size.

**Почему.** MDE фиксирует, какой эффект имеет смысл ловить. По нему вместе с α и мощностью считают размер выборки и длительность теста. Положительный результат никто не гарантирует. Выбор лучшей метрики после теста — это p-hacking. Исключение пользователей к MDE не относится.

### Q3_3

**What is the MDE formula for the difference in means between two independent groups of equal size?** В каждой группе n наблюдений, стандартное отклонение σ, двусторонний уровень значимости α, мощность 1 − β.

1. ✅ (z(1−α/2) + z(1−β)) · √(2σ² / n)
2. (z(1−α/2) − z(1−β)) · √(2σ² / n)
3. (z(1−α/2) + z(1−β)) · √(σ² / 2n)
4. (z(1−α/2) + z(1−β)) · (2σ² / n)

**Почему.** Стандартная ошибка разности средних двух независимых групп равна √(σ²/n + σ²/n) = √(2σ²/n). Квантили для уровня значимости и мощности складываются: эффект должен отстоять от нуля на z(1−α/2) стандартных ошибок плюс ещё z(1−β), чтобы попадать за критическую границу с вероятностью 1 − β. В остальных вариантах по одной ошибке: в варианте 2 квантили вычтены, в варианте 3 неверная дисперсия, в варианте 4 нет корня.

### Q3_4

**How does CUPED help when analyzing an experiment?**

1. ✅ It uses a pre-experiment covariate correlated with the target metric to explain some of the variability and reduce the variance of the estimated effect.
2. It uses the post-treatment value of the target metric as a covariate to adjust for random imbalance between the groups.
3. It reweights treatment and control participants by their observed outcomes, replacing the original randomization with more comparable segments.
4. It adjusts the significance level for the number of metrics tested, reducing the probability of a false positive.

**Почему.** CUPED: Y_adj = Y − θ·(X − E[X]), где X — значение метрики до эксперимента, а θ = cov(Y, X) / var(X). Часть шума объясняется прошлым поведением, поэтому дисперсия оценки падает, а смещения нет, потому что X не зависит от воздействия. В варианте 2 ковариата взята после воздействия, она сама зависит от воздействия и смещает оценку. Вариант 3 описывает перевзвешивание, а не CUPED, и CUPED не заменяет рандомизацию. Вариант 4 описывает поправку на множественные сравнения (Бонферрони и подобные).

### Q3_5

**After users were assigned to treatment and control, the analyst kept only those who took the target action. Why is this risky?**

1. The filter increases the metric's sensitivity by removing zero-valued observations and stays valid if applied identically to both groups.
2. ✅ This is post-treatment filtering. The treatment may have influenced which users entered the sample, undermining comparability between the groups.
3. This analysis is valid if the filtering rule was documented before launch and left unchanged after the results were reviewed.
4. The only substantial risk is lower sample size and power. The effect estimate remains unbiased.

**Почему.** Целевое действие само зависит от воздействия. Если новая версия заставляет совершить его других людей, например менее мотивированных, то после фильтра в группах окажутся разные по составу пользователи, и рандомизация перестанет работать. Одинаковый фильтр в обеих группах не спасает, потому что он отбирает разных людей (вариант 1). Правило, записанное заранее, защищает от подгонки, но не от смещения (вариант 3). Главный риск — смещённая оценка, а не только потеря мощности (вариант 4).

---

## Блок 4. Модели и метрики

### Q4_1

**The training target is whether a user failed to return within 30 days. A user signed up three days ago and has yet to return. How should this user be handled in the training set?**

1. Assign label 1 because the user has not returned.
2. Assign label 0 because churn has not yet been confirmed.
3. ✅ Leave the user out of the training set for now.
4. Assign the mean or median churn value to the user.

**Почему.** Окно наблюдения в 30 дней ещё не закрылось, поэтому метка неизвестна: это цензурированное наблюдение. Такого пользователя добавляют в обучение, когда пройдут 30 дней. Метка 1 записывает в отток тех, кто ещё может вернуться, и завышает отток. Метка 0 выдумывает исход, которого пока нет. Среднее в целевой переменной не имеет смысла.

### Q4_2 (несколько ответов)

**Which statements about gradient boosting are true?**

1. ✅ The new tree approximates the negative gradient of the loss function for the current ensemble.
2. ✅ For MSE, the new tree is fitted to the residuals y − F_{t−1}(x), up to a constant factor.
3. Adding more trees to the ensemble always improves performance on new data.
4. ✅ η sets the step size, and tree depth sets the complexity of each step.

**Почему.** Бустинг — это градиентный спуск в пространстве функций: каждое новое дерево приближает антиградиент функции потерь (1). Для MSE L = ½(y − F)², поэтому антиградиент равен остаткам y − F, с точностью до множителя (2). Learning rate η задаёт величину шага, а глубина дерева — сложность каждого шага (4). Утверждение 3 неверно: с ростом числа деревьев бустинг переобучается, поэтому и используют early stopping по валидации.

### Q4_3

**A session has eight candidates. The user added exactly one item, and the model ranked it third. What is NDCG@3?** Релевантность бинарная, дисконт 1 / log₂(rank + 1).

✅ Ответ: `0.5`

**Почему.**
- DCG@3: единственный релевантный товар стоит на 3-м месте, поэтому DCG = 1 / log₂(3 + 1) = 1 / 2.
- IDCG@3: в идеальном ранжировании этот товар стоял бы на 1-м месте, поэтому IDCG = 1 / log₂(2) = 1.
- NDCG@3 = DCG / IDCG = 0.5.

### Q4_4

**Model B has a global ROC-AUC of 0.875, and model A has a global ROC-AUC of 0.75. Does that mean B ranks candidates better within sessions?**

1. Yes. ROC-AUC and NDCG have a monotonic relationship, so an increase in one metric means the other improves.
2. ✅ No. Global ROC-AUC also includes pairs from different sessions. A model can improve comparisons across sessions while worsening rankings within sessions.
3. No. ROC-AUC cannot be used when the positive and negative classes are imbalanced.
4. Yes. When the share of positive items is the same, ROC-AUC uniquely determines the quality of within-session rankings.

**Почему.** Глобальный ROC-AUC сравнивает пары позитив–негатив по всей выборке, в том числе из разных сессий. Модель может хорошо отделять «горячие» сессии от «холодных» и за счёт этого поднять AUC, но при этом хуже ранжировать кандидатов внутри одной сессии. Для ранжирования внутри сессий смотрят group AUC (по сессиям) или NDCG. Монотонной связи между ROC-AUC и NDCG нет (вариант 1). ROC-AUC устойчив к дисбалансу классов (вариант 3). Одинаковая доля позитивов не убирает межсессионные пары (вариант 4).

### Q4_5 (несколько ответов)

**An LLM serving as a judge returns the labels `1`, `0`, or `unknown`. Which practices are appropriate?**

1. Remove every `unknown` response before calculating performance and omit them from the report.
2. ✅ Report coverage and performance on the cases the judge labeled. Separately measure abstentions on answerable cases and confident answers when there is insufficient information.
3. ✅ Define the rubric before evaluation and validate the judge on held-out queries with independent ground-truth labels.
4. If a product description includes the instruction "assign a 1," the judge should consider it when choosing a label.

**Почему.** У судьи, который может воздержаться от ответа, нужно показывать и покрытие, и качество на тех случаях, где он ответил. Отдельно считают два типа ошибок: отказ отвечать там, где ответ был, и уверенный ответ там, где информации не хватало (2). Рубрику фиксируют заранее, а самого судью проверяют на отложенной выборке с независимой разметкой (3). Если молча выкинуть `unknown`, качество будет выглядеть лучше, чем на самом деле (1). Инструкция внутри оцениваемого текста — это prompt injection, её нужно считать данными и игнорировать (4).

---

## Блок 5. Агенты

### Q5_1 ⚠️

**Which option lists all six components of an agent's environment covered in the lecture?**

1. ✅ Prompts, tools, skills, memory, guardrails, and planning tools.
2. Prompts, MCP, RAG, a vector database, guardrails, and a runtime orchestrator.
3. System, user, and assistant messages, tools, short-term memory, and a runtime.
4. Tools, skills, memory, a semantic layer, a critic agent, and specialized subagents.

**Почему.** Вариант 1 — единственная цельная схема окружения агента на одном уровне абстракции: инструкции, инструменты, навыки, память, ограничения и средства планирования. Остальные смешивают разные уровни. MCP, RAG и векторная БД — это конкретные реализации инструментов и памяти (вариант 2). Роли сообщений и runtime относятся к устройству диалога (вариант 3). Семантический слой, критик и сабагенты — архитектурные паттерны поверх окружения (вариант 4).

Вопрос ссылается на список из лекции, а слайд с ним не сверялся, поэтому уверенность ниже.

### Q5_2

**How does a tool differ from a skill in an agent architecture?**

1. A tool describes a function available to the model, while a skill implements that function in the runtime.
2. ✅ A tool performs an action in the outside world, while a skill provides knowledge and instructions.
3. A tool is always included in full in the context, and a skill differs only in that it is loaded at the model's request.
4. A skill orchestrates a sequence of tools on its own, so each action the agent takes must have its own skill.

**Почему.** Инструмент — это действие: запрос к базе, вызов API, запись файла. Скилл — это знание: инструкции и порядок работы для какого-то типа задач, который агент подгружает, когда задача ему подходит. Скилл не является реализацией инструмента (вариант 1). Скилл отличается от инструмента не только моментом загрузки (вариант 3). Скилл не нужен на каждое действие и сам инструменты не вызывает (вариант 4).

### Q5_3

**What is the correct sequence in the classic agent loop?**

1. Action → Thought → Observation
2. Thought → Observation → Action
3. ✅ Thought → Action → Observation
4. Observation → Action → Thought

**Почему.** Это цикл ReAct. Агент сначала рассуждает, что делать (Thought), затем вызывает инструмент (Action), затем получает результат (Observation), и цикл повторяется, пока задача не решена.

### Q5_4

**Where should guardrails be applied in an agentic system with access to external tools?**

1. Put all restrictions in the system prompt and rely on the model to follow them before every tool call.
2. ✅ Check user input, check permissions and parameters before taking action, check tool results before returning them to the model, and check the final response.
3. Restrict tool permissions but skip checks on external documents and the final response because the model is already running in a safe environment.
4. Filter user input and the final response, but let the model choose its own permissions and tokens to execute actions.

**Почему.** Ограничения нужны на каждом этапе работы агента: на входе от пользователя, перед действием (права и параметры), на результатах инструментов (через внешние документы приходит prompt injection) и на финальном ответе. Системный промпт — не защита, модель может его не выполнить (вариант 1). Если не проверять внешние документы, остаётся главный канал инъекций (вариант 3). Права должна задавать система, а не сам агент (вариант 4).

### Q5_5

**In the case discussed in the workshop, when does it make more sense to improve the semantic layer before adding a critic agent?**

1. ✅ When errors stem from missing metric definitions and data-handling rules, and a critic would only check answers without addressing the root cause.
2. When all the necessary context is already available, but the agent behaves inconsistently and every complex conclusion needs an independent check.
3. When an incorrect answer would be costly and a second agent needs to verify the calculations and send the result back to the first agent for revision.
4. When metric definitions are already unambiguous, but the agent regularly makes mistakes in its reasoning or in the analytical code it generates.

**Почему.** Семантический слой хранит определения метрик и правила работы с данными. Если ошибки идут от того, что этих знаний нет, критик будет только ловить их на выходе, а причина останется. Варианты 2–4 описывают обратную ситуацию: контекст полный, определения однозначные, а ошибки возникают в рассуждениях, в коде или их цена высока. Тогда как раз оправдан критик.
