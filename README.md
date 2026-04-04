# Shenzhen Rental Advisor Skill

An AI agent skill for helping users find the best rental location in Shenzhen through interactive interviews and data-driven recommendations.

## Features

- **Interactive Interview** — Asks about budget, commute destination, room type, move-in timeline, lifestyle preferences, transport mode, and special requirements (pets, toilet type, cleanliness, etc.)
- **District Knowledge** — Covers all major districts: Nanshan, Futian, Luohu, Bao'an, Longgang, Longhua, Yantian with detailed neighborhood info and rent ranges
- **Scoring System** — Rates each area on 5 dimensions (commute 30%, price 25%, cleanliness 20%, amenities 15%, transport 10%) and sorts by weighted score
- **Organized Output** — Groups recommendations by district with distance to workplace, inline images, and links to actual listings
- **Rental Tips** — Includes agency fee info, deposit guidance, scam prevention, and commute tips

## Installation

### For OpenCode Users

Place the `SKILL.md` file in your global skills directory:

```bash
mkdir -p ~/.config/opencode/skills/shenzhen-rental
cp SKILL.md ~/.config/opencode/skills/shenzhen-rental/
```

Or clone this repo and symlink:

```bash
git clone https://github.com/SydYuan/shenzhen-rental-skill.git
ln -s $(pwd)/shenzhen-rental-skill/SKILL.md ~/.config/opencode/skills/shenzhen-rental/SKILL.md
```

### For Other AI Agents

Copy the contents of `SKILL.md` into your agent's skill system prompt or custom instructions.

## Usage

Once installed, simply mention your rental needs in Chinese or English:

- "我想在深圳租个房子"
- "深圳租房推荐"
- "I'm moving to Shenzhen and need help finding a place"

The skill will automatically trigger and guide you through an interview to understand your requirements, then provide ranked recommendations organized by district.

## Output Example

The skill produces output grouped by district, with each area scored and sorted:

| 排名 | 小区 | 类型 | 年代 | 电梯 | 租金 | 评分 | 备注 | 实拍图 |
|------|------|------|------|------|------|------|------|--------|
| 1 | 茶光村（新楼区） | 城中村 | 2018-2023 | 电梯 | 1600-2000 | 8.2 | 5/7号线 新楼干净 | 📷 |

Each district section includes:
- District introduction and distance to workplace
- Table of all matching areas with scores, images, and listing links
- Photo gallery of top recommendations
- Rental tips (fees, deposits, scam prevention)

## File Structure

```
shenzhen-rental-skill/
└── SKILL.md          # Main skill definition file
```

## Scoring Dimensions

| Dimension | Weight | Description |
|-----------|--------|-------------|
| 通勤便利度 | 30% | Distance/time to workplace, road/public transport access |
| 价格性价比 | 25% | How well the area's rent fits the user's budget |
| 环境卫生 | 20% | Cleanliness, pest risk, building age, greenery |
| 周边配套 | 15% | Supermarkets, restaurants, hospitals, parks |
| 交通便利度 | 10% | Metro lines, bus routes, road connectivity |

## License

MIT
