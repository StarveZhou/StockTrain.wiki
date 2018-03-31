## API for users
+ `set_benchmark(code)`
+ `set_order_cost(cost, type, ref=None)`
+ `set_option(op_name, op_value)`
+ `run_daily(trade, run_tp="every_bar")`
+ `set_date(start_date='2018-01-01', end_date='2018-03-01')`
+ `attribute_history(security, count, unit="1d", fields=['open', 'close', 'high', 'low', 'volume'], skip_pause=True, df=True, fq='pre')`
+ `order_value(security, value, style=None, side='long', pindex=0)`
+ `order_target(security, value, style=None, side='long', pindex=0)`
+ `record(**kwargs)`
+ `log.info(s)`
+ `log.reset()`
