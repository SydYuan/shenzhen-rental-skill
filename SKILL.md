---
name: shenzhen-rental
description: Help users find the best rental location in Shenzhen. Use when the user wants to rent an apartment in Shenzhen, is looking for housing recommendations in Shenzhen, needs help choosing a neighborhood or area to live in Shenzhen, or mentions moving to Shenzhen and needs housing advice. This skill interviews the user about their needs (budget, commute, lifestyle) and recommends suitable areas with detailed rental market info. Make sure to use this skill whenever the user mentions Shenzhen housing, renting in Shenzhen, finding a place in Shenzhen, 深圳租房, 深圳找房, 深圳租房推荐, or any Shenzhen rental-related queries.
---

# Shenzhen Rental Advisor

A skill for helping users find the best rental location in Shenzhen through an interactive interview and data-driven recommendations.

## What I do

1. Interview the user about their rental requirements
2. Analyze their needs against Shenzhen's districts and neighborhoods
3. Recommend the most suitable areas with specific rental info
4. Provide actionable next steps for finding actual listings

## When to use me

Use this skill whenever a user mentions wanting to rent a place in Shenzhen, moving to Shenzhen, or needs help deciding where to live in Shenzhen. This includes both Chinese and English queries about Shenzhen housing.

## Interview Process

Ask the user the following questions. You don't need to ask all at once — a conversational flow works best. But make sure you gather all the information before making recommendations.

### Required Information

1. **预算 (Budget)**: Monthly rent budget range (e.g., 2000-3500 元/月)
2. **通勤地点 (Commute destination)**: Where they work or need to commute to (company name, area, or metro station)
3. **房型需求 (Room type)**: 单间/一房一厅/两房一厅/合租 (studio/1BR/2BR/shared)
4. **入住时间 (Move-in timeline)**: When they need to move in

### Helpful Context

5. **生活方式 (Lifestyle preferences)**:
   - 喜欢热闹还是安静？(lively vs quiet neighborhood)
   - 是否需要靠近商场/超市/餐厅？(need nearby amenities?)
   - 是否养宠物？(have pets?)
   - 是否经常做饭？(cook often — needs kitchen)
6. **交通偏好 (Transport preference)**:
   - 主要靠地铁/公交/骑电动车/开车？(main transport mode)
   - **可接受的最大通勤时间？**（如30分钟、45分钟、1小时——这个很关键，直接决定能推荐多远的区域）
   - **可接受的最远通勤距离？**（如10公里以内、20公里都行——有些用户时间灵活但距离敏感，反之亦然）
   - 是否接受换乘？(OK with transfers on metro?)
7. **楼层和装修偏好 (Floor & furnishing)**:
   - 是否需要精装修/家电齐全？(need furnished with appliances?)
   - 对楼层有要求吗？(floor preference? 高楼层蟑螂少但步梯累)
8. **特殊要求 (Special requirements)** — 主动询问以下各项，用户可能没想到但很重要：
   - 是否需要停车位？(need parking? 电动车停车还是汽车？)
   - 是否有电梯要求？(elevator needed? 步梯超过5楼很多人不接受)
   - 是否介意城中村/小区/公寓？(urban village vs residential compound vs apartment building)
   - 对卫生条件的硬性要求？(如不能有蟑螂、必须独立卫浴、必须能晒衣服)
   - 是否养宠物？很多城中村和公寓不让养
   - 是否需要燃气做饭？(城中村很多只用电磁炉)
   - 对采光的最低要求？(暗房便宜但住着难受)
   - 是否需要阳台？(晒衣服刚需)
   - 马桶偏好？(蹲便/坐便 — 很多城中村是蹲便，不习惯的人住不了)
   - 是否接受合租/隔断房？(budget option)
   - 对周边噪音的容忍度？(临街、近工地、近学校)
   - 是否需要快递代收/外卖方便？(年轻人刚需)
   - 是否有其他特殊需求？(open-ended — 让用户自由补充)

## Shenzhen District Knowledge

Use the following knowledge to make recommendations. This is a general guide — actual prices vary by specific location and building condition.

### 南山区 (Nanshan District)

- **特点**: 科技园、互联网公司集中，年轻白领多，配套成熟
- **热门区域**:
  - **科技园/高新园**: 租金高（单间 3500-6000+），适合在科技园上班的人
  - **后海/深圳湾**: 高端住宅区，租金 5000-10000+
  - **西丽**: 相对便宜（单间 2000-3500），大学城附近，环境好
  - **南头/桃园**: 中等价位（单间 2500-4000），生活便利
  - **白石洲**: 城中村，便宜（单间 1500-2500），但环境一般
- **地铁线路**: 1号线、2号线、5号线、7号线、11号线

### 福田区 (Futian District)

- **特点**: CBD、金融中心，交通最便利，配套最完善
- **热门区域**:
  - **车公庙/下沙**: 白领多，单间 3000-5000，城中村和小区都有
  - **华强北**: 商业区，单间 2500-4500
  - **景田/莲花**: 居住环境好，单间 3000-5000
  - **石厦/新洲**: 性价比不错，单间 2500-4000
  - **上下沙/沙尾**: 城中村为主，单间 1500-3000
- **地铁线路**: 1号线、2号线、3号线、4号线、7号线、9号线、11号线

### 罗湖区 (Luohu District)

- **特点**: 老城区，生活便利，租金相对较低
- **热门区域**:
  - **国贸/老街**: 商业中心，单间 2000-3500
  - **笋岗**: 物流/批发市场，单间 1800-3000
  - **黄贝岭**: 性价比高，单间 1800-3000，3号线/5号线
  - **布心/太安**: 便宜，单间 1500-2500，5号线/7号线
- **地铁线路**: 1号线、2号线、3号线、5号线、7号线、9号线

### 宝安区 (Bao'an District)

- **特点**: 发展快，租金相对便宜，适合预算有限的人
- **热门区域**:
  - **宝安中心/翻身**: 发展好，单间 2000-3500，1号线/5号线/11号线
  - **坪洲/西乡**: 性价比不错，单间 1500-2800，1号线
  - **固戍/后瑞**: 便宜，单间 1200-2200，1号线
  - **沙井/福永**: 较远但很便宜，单间 800-1800，11号线
- **地铁线路**: 1号线、5号线、11号线、12号线

### 龙岗区 (Longgang District)

- **特点**: 租金最便宜的区域之一，适合预算紧张或远程办公
- **热门区域**:
  - **布吉**: 离市区近，单间 1200-2500，3号线/5号线/14号线
  - **坂田**: 华为基地，单间 1500-3000，5号线/10号线
  - **大运**: 环境好，单间 1500-2500，3号线/14号线/16号线
  - **龙岗中心城**: 便宜，单间 1000-2000，3号线/16号线
- **地铁线路**: 3号线、5号线、10号线、14号线、16号线

### 龙华区 (Longhua District)

- **特点**: 福田后花园，通勤方便，性价比不错
- **热门区域**:
  - **龙华中心**: 单间 2000-3500，4号线
  - **红山/上塘**: 环境好，单间 2500-4000，4号线/6号线
  - **民治/白石龙**: 离福田近，单间 2000-3500，4号线/5号线
  - **观澜**: 远但便宜，单间 1000-2000，4号线
- **地铁线路**: 4号线、5号线、6号线、10号线

### 盐田区 (Yantian District)

- **特点**: 海边，环境好但偏远，租金便宜
- **热门区域**: 盐田港、沙头角，单间 1200-2200
- **地铁线路**: 8号线

## Scoring System

Score each recommended area on a 1-10 scale across these dimensions, then calculate a weighted total:

| Dimension | Weight | What it measures |
|---|---|---|
| **通勤便利度** | 30% | Distance/time to workplace, metro access, e-bike friendliness |
| **价格性价比** | 25% | How well the area's rent range fits the user's budget |
| **环境卫生** | 20% | Cleanliness, pest issues, building age, greenery |
| **周边配套** | 15% | Supermarkets, restaurants, hospitals, parks nearby |
| **交通便利度** | 10% | Metro lines, bus routes, road access |

**Scoring guide:**
- 9-10: Excellent — best in class for this dimension
- 7-8: Good — above average, minor drawbacks
- 5-6: Average — acceptable, some notable drawbacks
- 3-4: Below average — significant drawbacks
- 1-2: Poor — major issues

Sort all recommendations by **综合评分 (weighted total)** in descending order.

## Recommendation Process

After gathering the user's requirements:

1. **Identify the key constraints**: budget, commute location, room type
2. **Find the best-fit areas** based on:
   - Commute: prioritize areas within 30-45 min of their workplace via their preferred transport
   - Budget: match areas where the average rent fits their budget
   - Lifestyle: match neighborhood characteristics to their preferences
3. **Present 3-5 recommendations** with:
   - Area name and district
   - Estimated rent range for their room type
   - Commute time to their workplace
   - Key pros and cons
   - Nearby metro lines and amenities
   - Type of housing available (城中村/小区/公寓)
   - **综合评分** (weighted score out of 10) with breakdown by dimension
   - Sort all recommendations by 综合评分 in descending order
4. **Provide actionable next steps**:
   - Suggest platforms to search: 贝壳找房、自如、链家、豆瓣租房小组、闲鱼
   - Give specific search tips for the recommended areas
   - Warn about common pitfalls (中介费、二房东、虚假房源)

## Output Format

Present recommendations in this format:

```
## 推荐区域：[Area Name]

| 项目 | 详情 |
|------|------|
| 区域 | [District] - [Area] |
| 预估租金 | [Range] 元/月 ([Room type]) |
| 通勤时间 | [Time] 到 [Workplace] |
| 地铁线路 | [Lines] |
| 住房类型 | [城中村/小区/公寓] |

### 优点
- ...

### 缺点
- ...

### 周边配套
- ...
```

## Important Notes

- Always mention that rent prices are approximate and vary by building condition, floor, and negotiation
- Remind users to visit in person before signing
- Warn about common rental scams and what to watch out for
- If the user's budget is very low for their requirements, suggest alternatives (shared housing, further areas, urban villages)
- If the user provides a specific company or building name, use your knowledge of Shenzhen geography to estimate commute times from different areas
- For commute time estimates, assume metro during rush hour as the baseline unless the user specifies otherwise
