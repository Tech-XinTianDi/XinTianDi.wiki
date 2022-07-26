<html xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
<head>

<meta name=Generator content="Microsoft Excel">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
x\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]-->
<style>
<!--.font0
	{color:#000000;
	font-size:12.0pt;
	font-family:宋体;
	font-weight:400;
	font-style:normal;
	text-decoration:none;}
.font1
	{color:#000000;
	font-size:12.0pt;
	font-family:宋体;
	font-weight:700;
	font-style:normal;
	text-decoration:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-left:1px;
	padding-right:1px;
	mso-ignore:padding;
	color:#000000;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:宋体;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	mso-number-format:General;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	text-align:general;
	vertical-align:middle;
	white-space:nowrap;
	mso-rotate:0;
	mso-protection:locked visible;}
.et2
	{font-weight:700;
	mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;}
.et3
	{mso-generic-font-family:auto;
	mso-font-charset:134;
	border:.5pt solid #000000;}
-->
</style>
</head>
<body>
<!--StartFragment-->


编号 | 分类 | 微服务/组件名称 | 作用 | 技术栈 | 负责人 | 开发成员
-- | -- | -- | -- | -- | -- | --
1 | 业务模块 | 文件管理系统 | 文件管理 | 图像识别 | Achilles | Sheng
2 | 业务模块 | 客户管理系统 | 客户管理 | Redis、MySQL、Sharding Sphere | Chasel/Achilles | Chun/Sheng
3 | 业务模块 | 数据可视化服务 | 数据仓库计算结果可视化 |  | Edward | 
4 | 大数据模块 | 文件存储系统 | 支持文件管理系统 | Hadoop | Chasel | 
5 | 大数据模块 | Elastic Search服务 | 支持客户管理系统 | ElasticSearch + Kafka | Chasel/Achilles | 
6 | 大数据模块 | 数据仓库（离线计算） | 支持数据可视化服务 | HBase + Spark + Kafka | Chasel/Edward | 
7 | 大数据模块 | 数据仓库（实时计算计算） | 支持数据可视化服务 | Flink + Kafka | Achilles/Edward | 
8 | 辅助模块 | 数据库版本管理工具 | 支持客户管理系统 | 开源数据库版本管理工具Flyway | Chasel | 
9 | 辅助模块 | 后端接口自动化测试 | 自动化测试 | Python Selenium | Achilles | 


<!--EndFragment-->
</body>

</html>
