# Data-quality report

Generated 2026-12-28T06:08:24+00:00 by `python -m observatory.run quality`.
**0 errors, 22 warnings, 3 notes.** Nothing is modified or dropped; flagged rows stay in the raw data.

| level | check | subject | detail |
|---|---|---|---|
| warn | fx_stale | bcv/oficial | last row 2026-11-18T19:27:04+00:00 (947 h ago) |
| warn | low_coverage | farmatodo | 2026-12-17: valid prices for 0/15 configured items (< 80%); layout change or block? |
| warn | low_coverage | farmatodo | 2026-12-20: valid prices for 0/15 configured items (< 80%); layout change or block? |
| warn | low_coverage | locatel | 2026-12-25: valid prices for 11/17 configured items (< 80%); layout change or block? |
| warn | low_coverage | locatel | 2026-12-26: valid prices for 11/17 configured items (< 80%); layout change or block? |
| warn | low_coverage | locatel | 2026-12-27: valid prices for 12/17 configured items (< 80%); layout change or block? |
| warn | low_coverage | sigo | 2026-11-26: valid prices for 0/27 configured items (< 80%); layout change or block? |
| warn | product_missing | locatel/arroz-primor-900g | no valid price on the last 3 collection days (last valid: 2026-12-24, last status: out_of_stock) |
| warn | product_missing | locatel/azucar-amanecer-1kg | no valid price on the last 3 collection days (last valid: 2026-12-24, last status: out_of_stock) |
| warn | product_missing | locatel/ibuprofeno-calox-400-x10 | no valid price on the last 3 collection days (last valid: never, last status: out_of_stock) |
| warn | product_missing | locatel/papel-rosal-plus-300h-4r | no valid price on the last 3 collection days (last valid: 2026-12-24, last status: out_of_stock) |
| warn | product_missing | locatel/sardina-margarita-tomate-170g | no valid price on the last 3 collection days (last valid: 2026-12-24, last status: out_of_stock) |
| warn | product_missing | rio/arroz-primor-900g | no valid price on the last 3 collection days (last valid: 2026-12-17, last status: no_price) |
| warn | same_day_conflict | locatel/jabon-protex-avena-110g | 2026-12-16: valid prices from 1762.75 to 1857.34 on the same day |
| warn | same_day_conflict | rio/aceite-vegetal-vatel-1l | 2026-12-16: valid prices from 3.25 to 3.564 on the same day |
| warn | same_day_conflict | rio/agua-nevada-1-5l | 2026-12-16: valid prices from 1.5334 to 1.7065 on the same day |
| warn | same_day_conflict | rio/azucar-montalban-1kg | 2026-12-16: valid prices from 1.23 to 1.5412 on the same day |
| warn | same_day_conflict | rio/harina-pan-blanca-sg-1kg | 2026-12-16: valid prices from 1.0985 to 1.298 on the same day |
| warn | same_day_conflict | rio/lavaplatos-axion-crema-450g | 2026-12-16: valid prices from 3.85 to 5.0905 on the same day |
| warn | same_day_conflict | rio/leche-polvo-purisima-900g | 2026-12-16: valid prices from 11.99 to 14.3323 on the same day |
| warn | same_day_conflict | rio/mayonesa-mavesa-445g | 2026-12-16: valid prices from 3.49 to 3.8813 on the same day |
| warn | same_day_conflict | rio/papel-rosal-plus-400h-4r | 2026-12-16: valid prices from 2.3 to 2.4866 on the same day |
| info | not_in_basket | farmatodo | 4 items with rows (2026-11-08 to 2026-11-08) are no longer in config/basket.yml; their rows are kept and still enter the index on the days they have |
| info | not_in_basket | locatel | 4 items with rows (2026-11-08 to 2026-11-08) are no longer in config/basket.yml; their rows are kept and still enter the index on the days they have |
| info | not_in_basket | sigo | 3 items with rows (2026-11-08 to 2026-11-08) are no longer in config/basket.yml; their rows are kept and still enter the index on the days they have |
