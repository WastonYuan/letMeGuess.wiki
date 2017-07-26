Welcome to the letMeGuess wiki!

***

1. etl

1.1异常travel_time过滤(考虑最近道路与最近时间)

输入：data/origin/*

输出: data/mid/etl/data
(data/mid/etl.data存储格式与gy_contest_link_traveltime_training_data.txt 相同)

***

2. feat

2.1时间特征
2.2道路特征

输入:
1.data/origin
2.data/mid/etl.data

输出:data/mid/feat.data(见code)


***

3. train

3.1每个links训练一个xgb model并调参数

输入：data/mid
输出：data/mid/model_[linkid].model

***
