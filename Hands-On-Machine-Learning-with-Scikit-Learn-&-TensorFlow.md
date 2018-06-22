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

### 性能指标

	* 通过交叉验证评估准确性accuracy
	* 混淆矩阵
		1. 精度 precision = tp / (tp + fp)
		2. 召回率 recall = tp / (tp + fn) 
		3. PR曲线
		4. F1 = 2 * precision * recall / ( precision + recall ) 偏好于精度和召回率比较均衡的情况
		5. ROC曲线（真正例比率与假正例比率的关系）AUC面积
		6. PR曲线与ROC曲线的关系：PR曲线适用于正例比较稀少或者更关注假正例而不是假负例；ROC则正好相反。
		
### 多分类

	* 有些算法天然支持多分类（Random forest、naive bayes），其他的只支持二分类（svm、线性分类器）
	* one-versus-all 训练多个二分类模型，每个分类器负责识别一类
	* one-versus-one 每个模型负责识别类别中的一种组合，训练N分类问题，需要 n * (n - 1) / 2个分类器。对SVM这类算法来说，适合训练多个小数据量的分类器，而不适合训练大数据量的少数几个分类器；对其他大多数算法来说，都比较适合OVA。

### 错误分析

	* 针对模型分类错误的case进行分析，结合可视化，能比较直观，也能加深对数据的理解

### 多标签分类
	分类输出多个标签值

### 多输出分类


## 4. 训练模型

### 线性回归
### 梯度下降

	* 梯度下降是一种适用于很多寻找最优解的通用最优化算法，主要的思想是通过迭代的方式微调参数来最小化损失函数。梯度下降的一个重要的超参数就是学习率，学习率太小会导致收敛慢；学习率太大会导致不收敛，不能得到最优解。对代价函数存在洞、山脊型，高原型等异性，不能得到全局最优解，RMSE函数是凸函数，可以得到全局最优解。梯度下降算法对代价函数的特征的度量很敏感，各特征的度量单位不一致会导致梯度下降算法收敛速度
	* 批量梯度下降：需要一次性计算所有实例的偏导数
	* 随机梯度下降：随机选择一个实例，基于该实例计算梯度，可以针对大规模数据集训练，速度比较快，但不易获得最优解，也比较容易从局部最优跳出。在训练初期可以采用较大的学习率，在后期逐级减小学习率（learning schedule）
	* 微批梯度下降：基于一个小的随机数据集计算梯度，可以利用硬件的矩阵运算能力加速，居于批量和随机之间。

### 多项式回归

	多项式模型可以拟合数据的非线性关系，也可以发现特征之间的关系。

### 学习曲线

	随着训练数据集大小的变化，模型的性能在训练集和验证集上的变化趋势。
	bias 偏差是由于模型假设错误导致的泛化误差，通常是欠拟合导致的。
	variance 方差是训练数据中大量小的变化过度敏感导致的错误，一个具有高自由度模型通常具有高方差导致过拟合数据。
	irreducible error 数据本身噪声导致的，通常只能通过清理数据来降低这部分数据。
	
### 正则化线性模型

	* Ridge regression 正则化项是参数的平方求和，通过超参数控制正则化幅度。
	* Lasso regression 正则化项是参数的绝对值求和，通过超参数控制正则化幅度。
	* Elastic Net 是ridge和lasso的中间地带，通过组合ridge和lasso正则化项，通过参数来调节两种正则化项的比例
	* Early Stop 当模型的验证集的错误指标低于指定的值，就立即停止训练。

### 逻辑回归

	* 与线性模型直接输出结果不同，逻辑回归输出的是结果的logit，logit就是sigmod函数。

## 5. SVM

### 线性SVM分类

	* suppor vectors是指svm的决策边界的实例，而增加更多的实例并不会影响决策边界，off the street完全由决策边界上的实例决定。
	* svm对特征的度量是敏感的，所以在训练前必须归一化处理。
	* 如果训练数据不是线性可分，就无法使用hard margin classification。soft margin classification的目标是尽可能保证street最大的同时要尽量减少落入street或者另一边的实例个数。
	* scikit-learn中通过超参数C来控制边界和冲突实例平衡，linearSVC比SVC更快；另一种选择是SGDClassifier,它可以处理不能完全加载入内存的数据，但收敛比linearSVC更慢。

### 非线性SVM分类

	* 处理非线性一种方法是增加多项式特征是一种简单的而且非常有效的方案，但是多项式的次数太低不能处理非常复杂的数据集，而次数过高产生组合爆炸创造巨大的特征数量使模型训练过慢。
	* SVM提供了一种神奇的数学方案，核函数技巧，能起到增加多项式特征的效果，但实际上被不需要增加特征。由于没有实际增加特征，不会产生特征组合爆炸的问题。
	* 另一种处理非线性问题的增加一些使用相似性函数计算的特征，相似性函数衡量每个实例与一些特定的landmark近似程度。但计算大数据量时，存在新增特征的计算代价高昂的问题。
	* 使用核函数，在不增加新特性的情况下，可以获得类似使用相似性函数特征的效果，比如高斯RBF函数。还有string kernels用于文本分类和DNA序列。
	* LinearSVC计算复杂度大概为O(m*n),不支持超过内存容量的数据集训练，需要归一化，不能使用核函数。SGDClassifier计算复杂度O(m*n),支持超过内存容量的数据集训练，需要归一化，不能使用核函数。SVC计算复杂度O(m*m*n)至O(m*m*m*n)之间，O(m*n),不支持超过内存容量的数据集训练，需要归一化，可以使用核函数。
	* SVC适用于小数据集，特别是稀疏数据，数据量变大后，训练速度很慢。

### SVM回归

	* svm分类是在控制margin violation的实例个数的同时，尽量将实例区分在margin的两侧
	* svm回归是在控制margin violation实例个数的同事，尽量将实例拟合在margin的范围内

### 背后的原理

	* 线性svm分类主要是要找到一个超平面能将数据集进行线性分类
	* 训练目标是要在满足线性可分的条件下，使得超平面的向量二范式最小化
	* hard margin 和soft margin都是带有线性约束条件的二次凸优化问题，这个是有解析解的。
	* 对偶问题是指受限的优化问题（原始问题）可能可以表示成一个不同的但相关的问题（对偶问题）。对偶问题的解通常给出了原始问题的下届，但在一定条件下，可以给出和原始问题同样的解。
	* 核化SVM，kernel是一种能够不计算变换的情况下，利用原始向量a与b的点积来计算核函数f(a)与f(b)的点积的函数

	
## 6. 决策树

### 纯度度量指标

	* 只要有gini系数和信息熵两种度量方法，ID3是使用信息熵，C4.5使用信息增益率，CART使用的是gini系数
	* gini系数计算稍微更快一些，gini系数倾向于与将最频繁的类划分为独立的分支，而信息熵的树相对来说更平衡。

### 计算复杂度

	* 决策树的预测复杂度是O(log(m))，训练的复杂度是O(n*m*log(m))，其中m是特征个数

### 正则项

	* 可以通过控制数的最大层数、叶子节点最少样本数、叶子节点最小样本比率、分裂节点最小样本数、叶子节点最大数、分裂特征最大数等参数来控制。

## 7. 集成学习

### Bootstrap（Bagging和Pasting）

	* 集成学习可以用不同的算法训练多个模型，也可以用同一个算法使用不同的训练数据（训练集的随机子集）
	* 对样本空间进行有放回的采样称为bagging，不放回的采样称为pasting，bagging也可以随机采样特征而不是采样样本

### 随机森林

	* 随机森林可以通过随机选择一部分特征来作为分裂依据，甚至进一步，在选择分裂阈值时选择随机值来加强随机性。这种称为Extra-Trees
	* 决策树的越底层的节点，重要性越低，可以通过模型参数输出特征的重要性指标

### Boosting
	
	* boosting的原理将多个弱分类器组合在一起称为一个强分类器，主要有adaBoost和Gradient Boosting
	* AdaBoost在训练下一个分类器时，将分类错误的样本的权重加大
	* Gradient Boosting 是通过拟合上一轮模型的样本的残差来训练新的模型
	* AdaBoost和Gradient Boosting都是顺序训练的模型，无法并行训练
	
### Stacking

	* 将训练集分为多份，利用一部分样本训练一组预测器，再利用这组预测器对剩余样本的预测值作为下一级训练数据样本来训练一组预测器。一种堆叠的方式。	
	
## 8. 降维	
	
### 降维的主要方法

	* 投影，样本集一般并不会均匀分布于维度空间，样本大部分维度的取值都是常量，而另外一部分通常都是高度相关的，所以样本其实是在高维空间中的一个低维子空间中
	* manifold learning d维的manifold是n维的子空间，但保留了本地相似性

### PCA

	* 在将数据投影到低维超平面是，需要选择合适的超平面，一个合理的选择就是保留数据的最大量的变化
	* PCA识别出对数据变化量最大的坐标轴，可以通过svd矩阵分解来求解矩阵的主成分
	* 在满足表达数据主要变化（95%），尽量减少主成分的个数

### Kernel PCA
	* 执行复杂的非线性的投影可以用核函数技巧
	* 缺乏直接评价度量指标，只能通过分类和回归的指标来选择超参数。

### LLE

	* LocallyLinear Embedding 另一种非线性降维技巧
	* 通过观察临近的节点线性关系，然后寻找在低维空间中最大限度的保留这种关系

### 其他降维算法

	* Multidimensional Scaling (MDS)
	* Isomap
	* t-Distributed Stochastic Neighbor Embedding (t-SNE)
	* Linear Discriminant Analysis (LDA)

## 9. 安装运行TensorFlow

	* TensorFlow程序通常由两部分组成，一个是构建计算图（computation graph）这个阶段叫construction phase；execution phase通常循环执行训练步骤，逐步优化参数。
	* graph中的node的值，TensorFlow自动判断node依赖哪些node，先对依赖的node求值，在计算当前node值
	* 输入、输出的多维数组被称为tensors

## 10. 人工神经网络介绍


	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	