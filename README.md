# Titanic 生还预测：五模型堆叠与错误分析

这是我在 Kaggle Titanic 竞赛中的建模项目。最终提交的 Kaggle 分数为 **0.79904**，该分数来自我的竞赛提交记录。代码可用公开的 Titanic 竞赛 `train.csv` 和 `test.csv` 重新生成[提交文件](submission_five_enhanced_male_peer.csv)。

## 项目内容

- [完整 Notebook](titanic_stacking.ipynb) 包含数据预处理、八轮分层五折验证、全量重训和提交文件生成。
- [建模报告 PDF](report/泰坦尼克号生还预测最终建模报告.pdf) 与 [Word 版](report/泰坦尼克号生还预测最终建模报告.docx) 介绍有效的迭代、错误分析、代码实现和可视化。
- [最终提交 CSV](submission_five_enhanced_male_peer.csv) 包含 418 行 `PassengerId,Survived` 预测。

## 方法与结果

1. 清理两条缺失 `Embarked` 的训练记录。年龄按拟合折中的 `Title × Pclass` 中位数填补，保留缺失标记。票价取 `log1p`。
2. 从姓名、客舱和票号提取头衔、客舱首字母、票号前缀与同票人数，并构造家庭规模及三等舱女性交互。
3. 用 SVC、LDA、KNN、GaussianNB 和 ExtraTrees 生成五列折外概率。使用 `C=0.1` 的逻辑回归作为元模型。
4. 对满足条件的男性，依据训练部分中已经知道的同票或近似家庭成员结局调整生还赔率。
5. 八轮分层五折的平均准确率为 **83.30%**。这是重复使用同一批训练乘客得到的本地验证结果，Kaggle 评分来自另一批测试乘客。

报告中的配对验证显示，增强输入相对原五模型在 7112 条折外记录中净多答对 38 次。最后的男性同行者规则在本地验证中净少答对 2 次，在 418 条提交预测中只改判 1 人。最终提交作为项目最高分版本保留。

## 运行方法

1. 从 [Kaggle Titanic 竞赛数据页](https://www.kaggle.com/competitions/titanic/data) 下载 `train.csv` 和 `test.csv`，放在本项目根目录。
2. 使用 Python 3.11 创建环境并安装依赖。

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. 从项目根目录打开 `titanic_stacking.ipynb`，顺序运行所有单元。第 07 块重复训练 40 次，运行时间会较长。第 08 块重新拟合全量数据，在根目录写出 `submission_five_enhanced_male_peer.csv`。已有同名文件时，代码会先逐行比对结果。

原始竞赛数据可按上面的链接下载。仓库保存模型代码、报告和提交结果。

## 复现环境

本次使用 Python 3.11、NumPy 2.4.4、pandas 3.0.5、scikit-learn 1.9.1。固定随机种子和各模型参数写在 Notebook 中。代码允许在当前目录、用户 Downloads 目录或 Kaggle 竞赛数据目录读取 CSV。

本项目是机器学习练习与竞赛作品。报告中的线上 0.79904 为提交反馈，本地指标由 Notebook 计算。
