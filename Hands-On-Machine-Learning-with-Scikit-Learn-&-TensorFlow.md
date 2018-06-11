# Hands-On Machine Learning with Scikit-Learn & TensorFlow

## 1. The Fundamentals of Machine Learning 

### 按照不同标准，可以将机器学习算法分类

	* Supervised vs unsupervised vs semisupervised vs reinforcement learning
	* online vs batch
	* instance-based vs model-based

### Supervised/Unsupervised Learning

	* 监督学习主要是两类应用：分类和回归
	* 主要的监督学习算法
		1. k-Nearest Neighbors
		2. Linear Regression
		3. Logistic Regression
		4. Support Vector Machines
		5. Decision Trees and Random Forests
		6. Neural Networks
	* 非监督学习主要是聚类、可视化及降维、关联规则
	* 聚类主要算法（k-Means/Hierachical Cluster Analysis/ Expectation Maximization)
	* 可视化和降维（PCA / Kernel PCA / Locally-Linear Embedding / t-distributed Stochastic Neighbor Embedding)
	* 关联规则 (Apriori / Eclat)

### Batch and Online Learning 

	* batch learning 使用所有可用数据训练，通常需要较长时间和资源，一般是offline方式训练，不能增量学习。先训练模型，然后再部署到生产环境，这种模式大多数场景下的主流方式。
	* online learning 持续地“喂”数据给系统，可以单个实例或一组实例的方式，每步训练都代价小而且快速，系统可以在线学习新数据，自动适应数据的变化，比较适合资源受限的系统。受到异常数据的影响会比较大。

### Instance-Based vs Model-Based Learning

	* instance-based 新实例通过相似性度量寻找最近的已有实例的类型，根据已标注的实例类别来判断。
	* model-based 通过对实例集合来构建模型，然后通过模型来对新实例做预测。
	* utility function 度量模型有多好
	* cost function 度量模型有多差

### Main Challenge of Machine Learning

	* 训练数据不足
	* 缺乏具有代表性的数据
	* 糟糕的数据质量
	* 非相关的特征
	* 训练数据的过拟合
	* 训练的仟拟合

### Testing and Validating

	* 训练集（训练模型） vs 验证集（选择模型及超参数） vs 测试集（评价泛化误差）
	* 训练误差 vs 泛化误差

## 2. End-to-End Machine Learning Project

### 宏观视野

	* 框定问题： 商业目标是什么，预期如何使用以及想从模型中获得什么收益；目前的解决方案是怎样
	* 选择评价度量：RMSE、MAE
	* 确认假设条件：和业务上下游确认项目的假设条件
### 获取数据

	* 创建空间
	* 下载数据
	* 浏览数据结构及概况
	* 创建测试集

### 通过探索和可视化洞察数据

	* 可视化地理数据
	* 寻找相关性
	* 特征组合实验

### 为机器学习算法准备数据

	* 数据清洗
	* 处理文本和标称属性
	* 自定义数据变换
	* 特征规范化
	* 转换pipeline

### 选择、训练模型

	* 在训练集上训练模型和评估
	* 使用验证集更好的评估模型

### 模型调优

	* 网格搜索调优参数
	* 随机搜索调优，不穷举参数组合，随机选择一部分组合
	* 集成学习方法
	* 分析最有模型和其错误，分析错误原因
	* 在测试集上评估

### 部署、监控、维护

### Scikit-Learn Design

	* scikit-learn API 设计保持了很好的一致性，所有对象共享了一致的接口
	* Estimators 任何可以根据一个数据集来估计一些参数的都叫estimators，本身由fit()方法来执行，参数包括数据集作为第一参数，其他参数是超参数。
	* Transformers 能够对数据集做变化，由transform()方法执行，数据集作为其参数，返回变换后的数据集。fit_transform()方法等价于先执行fit后执行transform。
	* Predictors能够对数据集进行预测，有predict()方法一个新实例作为输入，返回对应的预测值。
	* 可检查，所有的Estimators的超参数都可以通过公开实例变量可以访问的，estimators学习到的参数都是可以通过公开实例变量可以访问（_后缀变量）
	* 防扩散，数据集都是用Numpy和Scipy表示，而非自制类，超参数都是python字符串或数值
	* 组合，现存的组件尽可能重用
	* 合理的默认值，为绝大多数参数提供了合理的默认值

## 3. 分类


