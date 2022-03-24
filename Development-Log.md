11.28
修改记录：

* 增加航线列表查询的filter，将返回航线信息中的flight_ids字段名改为airline_id，将航线列表对应字段flights改为airlines（我们强迫症是这样的！）
* 新增API：城市、航空公司、航班、机场
* 注意：返回信息可以有多余字段，但必要的字段不可缺少

11.30
修改记录：
* 修改了flight中的flght -> flght tikets -> tickets
* flight initial 需要更多的数据，且与GET需要的信息有不同：航空公司，机场，航线，飞机全部需要**主码**，不需要all_tickets
* airport的api

12.7
修改记录
* airport 主码对应为{city_id}, {airId} 共同决定
* 增加flight修改的json格式

12.10 
* 增加了flight的查询条件说明

12.14 前端需求
* 当前航班查询有问题
- [ ] 需要详细问题，我这里了测试是正确的。。。（传回的数据为中文名字，可否满足）
* 当前按照机场id查询所有与该机场所在的城市相关的航线有问题，接口为`http://tcyhost.xyz:8668/api/core/airline?airport_id=ZPPP`
- [ ] 修改了当机场id不存时的问题（传回的数据全部为中文名字）
* 机场查询`http://tcyhost.xyz:8668/api/core/airport`需要实现两个filter，按照机场所在城市和机场名查询机场
- [ ] 已实现
* 需要实现从token查询用户本人信息的接口
- [ ] 须更改url 为api/core/check，猜测是和api/core/user/user_id 混了
* 用户本人行程记录查询有bug
- [ ] 同需要反馈 
* 需要实现一个增删查工作人员的接口，将三类工作人员合在一起进行操作，增加一个type字段进行区分三类工作人员，并且需要实现一个filter，根据航班id查询航班对应的工作人员

- [ ] 已完成 url见下

* 飞机的票务信息当前还没有对应的实现
- [ ] 目前这个model是一个吉祥物，可以通过航线的剩余座位分成商务/经济完成（现在已经可以返回商务以及经济的票价）
- [ ] 已实现，增加了两个属性删除了一个属性，删除了patch中对剩余票数的修改。（url已经更改）
* 需要实现一个查询当前用户身份的接口：未登录/管理员/普通用户，若没有token，或者token过期，则为未登录，否则根据token判定用户身份。
- [ ] 整合到了 api/core/check，其中增加auth字符段：
- 若未登录返回错误
- 若普通用户返回False
- 若管理员霸霸返回True


### 12.16更新需求
* 当前按照机场id查询所有与该机场所在的城市相关的航线，接口为`http://tcyhost.xyz:8668/api/core/airline?airport_id=ZPPP`，应该不止返回从该机场出发的航线，还应该返回到达该机场的航线