# C. Честные рекомендации

Решение — ноутбук [yambda_homework_student.ipynb](yambda_homework_student.ipynb) с сохранёнными выводами (Yambda-50M, 2000 пользователей). Условие — [STATEMENT.md](STATEMENT.md).

- **Метрики:** NDCG@k по пользователям с несколькими позитивами, ROC AUC через средние ранги без sklearn, group AUC.
- **Утечки:** временное разбиение train → valid → test с паузой 30 минут, `compute_aggregate` по истории до cutoff, `leak_check` (будущее удалено / item_id будущего перемешаны). Утекают `item_pop_total` и `user_item_recency_days`. С утечкой задним числом NDCG 0.730, в момент прогноза 0.274, честные признаки 0.397.
- **LLM-агент:** режим `app` (ответы модели в `MANUAL_ANSWERS`), 5 попыток: 4 accepted, 1 no_gain; NDCG на valid 0.397 → 0.445.
- **Test (открыт один раз):** NDCG@10 0.3975 → 0.4567, Δ = +0.059, 95% CI парного bootstrap [0.043; 0.075], 623 пользователя.

Результат в Контесте: **100/100**.
