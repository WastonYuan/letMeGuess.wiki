比赛链接：https://tianchi.aliyun.com/competition/introduction.htm?spm=5176.100066.0.0.3f6e7d83JQwooH&raceId=231598
初赛截至日期：8.12
比赛截至之前大家可以自行提交，8月初组织大家组队（如果有望进入复赛的话\xiao cry）


***

1. etl

1.1异常travel_time过滤(考虑最近道路与最近时间)

输入：data/origin/*

输出: data/mid/etl.data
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

3. train_evaluate

3.1每个links训练两个XGBmodel并调参数(一个为5月份特征数据训练出的model(用于评估)一个为全数据训练的model)

输入：data/mid/feats
输出：data/mid/model/[linkid].model, data/mid/model/evaluate_[linkid].model

***

4. evalute

4.1

输入: 1.data/mid/model 2.data/origin/gy_contest_link_info.txt
输出: data/res/output.data ＋ double(最后预测数据与五月份8:00-10:00的MAPE值)

***



