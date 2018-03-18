### Gekko Strategies

To run japonicus you must select a strat via `--strat <strategy>`, where `<strategy>` corresponds to any working strategy present on gekko `strategies` folder.
The settings ranges for given strategy must be present as a key on `configStrategies.py`. A random strategy may be also selected with `-r` arg.

Those strategies present in a fresh clone of gekko are no good, ditch them. 
With genetic algorithm optimization, those strats can get to a level of profit that is above the market base price change 
for given period. Even then, that power will be only shown at the dataset it was optimized for, so the settings
will fail on different candlesticks which include real time trading.

A good thing to do is to create a strategy that combines two indicators, IE you buy when both results are above buying thresolds,
you sell when both are below selling thresholds. So dual or even triple indicator strategies are a good path to go.
Strategy must go beyond simple logic of indicator results on thresholds to have
meaningfun results.

Custom strategies should be added to configStrat.py, by strategy name.


#### Notable Strategies

Some custom strategies for which japonicus got settings covered:

https://github.com/Gab0/gekko-supertrend-strategy/ by dodo33. Original strat uses TA-Lib ATR indicator.
Modified on this fork for usability with GA. Remember to put the native indicator `ATR.js`on correspondent folder. 
That strategy does not get very good results.

https://github.com/tommiehansen/gekko_tools by tommiehansen. A couple of multiple indicator strategies, they use
tulind so backtests can take awhile, but HEY thats some good strats of high trading rate and high profit.

https://github.com/xFFFFF/Gekko-strategies A repo with a bunch of strategies found on the internetz by xFFFFF. There is a database of backtesting info on various markets for those strats, so check out and see what is viable and what is nocive.

#### Preparing Strategies

In order to use a strategy you made or found in the depths of the internetz under japonicus, mind the following:

```
1) Of course the strat shall not have hardcoded settings. All indicators and conditionals should feed directly from this.settings of the strategy.
2) TA-Lib or TUlind indicators can be used, but are not recommended cause they slow down backtests, going to about halfspeed of native indicators. Try to use native gekko indicators.
3) PRs of strats that work on japonicus are welcome @ https://github.com/Gab0/gekko-adapted-strategies.
```
