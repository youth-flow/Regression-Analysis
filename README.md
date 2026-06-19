# 学生成绩影响因素的回归分析实证研究

> 基于学生学习习惯、生活方式与心理健康数据，使用多元线性回归、LASSO 与 BIC 逐步回归分析学生考试成绩的主要影响因素，并通过非线性项与影响点诊断优化模型。

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Regression](https://img.shields.io/badge/Method-Regression-2E7D32)
![Adjusted R2](https://img.shields.io/badge/Final%20Adj.%20R%C2%B2-0.908-0B7285)

## 项目概览

本项目围绕 Kaggle 数据集 **Student Habits vs Academic Performance** 展开，研究 1000 名学生的学习习惯、生活方式、心理健康和家庭背景等因素与考试成绩之间的关系。

项目采用渐进式建模路径：

1. 对原始数据进行清洗、缺失值填补、分类变量编码与探索性分析；
2. 构建全变量 OLS 基准模型，检查变量显著性、残差结构与共线性；
3. 使用 LASSO 与基于 BIC 的逐步回归进行变量筛选；
4. 在 BIC 精简模型基础上引入学习时间二次项，并结合 Cook's Distance 剔除高影响观测点；
5. 得到解释性更强、诊断表现更稳健的最终优化模型。

## 仓库结构

| 文件 | 说明 |
| --- | --- |
| `student_habits_performance.csv` | 原始学生习惯与成绩数据，共 1000 条样本、16 个字段 |
| `回归分析代码实现.ipynb` | Jupyter Notebook，包含数据预处理、EDA、建模、变量选择与模型诊断 |
| `学生成绩影响因素的回归分析实证研究.pdf` | 完整课程报告 PDF |
| `学生成绩影响因素的回归分析实证研究.doc` | 完整课程报告 Word 文档 |
| `README.md` | 项目说明与复现指南 |

## 数据字段

数据集中因变量为 `exam_score`，主要自变量包括：

| 变量 | 含义 |
| --- | --- |
| `study_hours_per_day` | 每日学习时长 |
| `social_media_hours` | 每日社交媒体使用时长 |
| `netflix_hours` | 每日观看 Netflix 时长 |
| `attendance_percentage` | 出勤率 |
| `sleep_hours` | 每日睡眠时长 |
| `exercise_frequency` | 每周锻炼频率 |
| `mental_health_rating` | 心理健康评分 |
| `diet_quality` | 饮食质量 |
| `parental_education_level` | 家长受教育程度 |
| `internet_quality` | 网络质量 |
| `part_time_job` | 是否兼职 |
| `extracurricular_participation` | 是否参与课外活动 |

## 方法路线

### 1. 数据预处理

- 使用众数填补 `parental_education_level` 的缺失值；
- 删除无预测意义的 `student_id`；
- 对有序分类变量进行映射编码；
- 对名义分类变量进行 One-hot 编码，并删除冗余列以避免虚拟变量陷阱；
- 将布尔变量统一转为数值变量。

### 2. 基准模型

全变量 OLS 模型用于建立基准表现，并辅助识别冗余变量与潜在结构问题。

| 模型 | 变量数量 | Adjusted R² | 主要发现 |
| --- | ---: | ---: | --- |
| 全变量 OLS | 15 | 0.900 | 整体拟合较好，但部分变量不显著 |
| BIC 精简 OLS | 7 | 0.900 | 保留核心行为变量，解释更清晰 |
| 最终优化模型 | 8 | 0.908 | 加入学习时间二次项并剔除 5 个高影响点后表现提升 |

### 3. 变量选择

项目比较了两类变量选择方法：

- **LASSO 回归**：通过正则化压缩变量空间；
- **BIC 逐步回归**：以更严格的信息准则平衡解释力与模型复杂度。

最终采用 BIC 逐步回归筛选出的 7 个核心变量作为主模型基础：

```text
study_hours_per_day
social_media_hours
netflix_hours
attendance_percentage
sleep_hours
exercise_frequency
mental_health_rating
```

### 4. 最终优化模型

由于残差图显示学习时间可能存在非线性关系，最终模型对学习时间进行中心化，并加入平方项：

```text
exam_score =
39.2205
+ 9.7570 * study_hours_centered
- 0.2528 * study_hours_squared
+ 1.9762 * mental_health_rating
+ 2.0287 * sleep_hours
+ 1.5053 * exercise_frequency
+ 0.1561 * attendance_percentage
- 2.2798 * netflix_hours
- 2.5875 * social_media_hours
```

最终模型诊断结果显示：

- Adjusted R² = **0.908**；
- 所有核心变量均在统计上显著；
- VIF 均接近 1，不存在明显多重共线性；
- 残差正态性与随机性较精简线性模型进一步改善；
- 学习时间呈现正向影响，但二次项为负，体现边际收益递减。

## 主要结论

研究结果表明，学生成绩受到学习投入、心理状态和生活习惯的共同影响：

- **学习时间** 是最关键的正向因素，但存在边际收益递减；
- **心理健康评分、睡眠时长、锻炼频率和出勤率** 对成绩有稳定正向影响；
- **社交媒体使用时间和 Netflix 观看时间** 与考试成绩显著负相关；
- 家庭背景和部分分类变量在本数据集中解释力较弱，最终未进入 BIC 精简模型。

这些结果说明，提升成绩不只依赖增加学习时长，还需要关注睡眠、运动、心理健康和娱乐时间管理。

## 如何复现

### 环境要求

建议使用 Python 3.10+。核心依赖如下：

```bash
pip install numpy pandas matplotlib seaborn statsmodels scikit-learn mlxtend jupyter
```

### 运行分析

```bash
jupyter notebook 回归分析代码实现.ipynb
```

打开 Notebook 后按顺序运行所有单元，即可复现：

- 数据读取与预处理；
- 描述性统计与 EDA 图表；
- 全变量 OLS 模型；
- LASSO 变量选择；
- BIC 逐步回归；
- 最终非线性优化模型与诊断图。

## 研究局限

- 数据为横截面调查数据，模型结论主要反映相关关系，不能直接解释因果效应；
- 部分变量来自自评问卷，可能存在主观偏差；
- 当前模型未进一步加入交互项、中介效应或结构方程模型。

## 作者

杨炎新  
浙江大学 管理学院 信息管理与信息系统 2301  
课程：回归分析
