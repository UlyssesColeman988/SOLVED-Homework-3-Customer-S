Download Link: https://assignmentchef.com/product/SOLVED-Homework-3-Customer-S

<p></p>
<p>
	<span><strong>MKT 566</strong></span><strong><span></span></strong> 
</p>
<p>
	<strong><span>Homework&nbsp;3 - Customer&nbsp;Segmentation&nbsp;with&nbsp;Clustering</span></strong> 
</p>
<p>
	<strong>Context</strong> 
</p>
<p>
	You are acting as analytics&nbsp;consultants for&nbsp;a&nbsp;retail&nbsp;company.&nbsp;The&nbsp;company&nbsp;has&nbsp;collected&nbsp;data&nbsp;on&nbsp;its customers,&nbsp;including&nbsp;demographics,&nbsp;spending&nbsp;patterns,&nbsp;and&nbsp;behavior.&nbsp;Management&nbsp;wants&nbsp;to&nbsp;better <span>understand&nbsp;its customer&nbsp;base and design targeted&nbsp;marketing campaigns&nbsp;aimed&nbsp;at&nbsp;increasing&nbsp;sales.&nbsp;Your&nbsp;task&nbsp;is&nbsp;to&nbsp;analyze&nbsp;the&nbsp;dataset,&nbsp;segment&nbsp;customers&nbsp;using&nbsp;clustering&nbsp;techniques,&nbsp;and&nbsp;provide </span><span>recommendations&nbsp;on&nbsp;how&nbsp;the&nbsp;company&nbsp;should&nbsp;act&nbsp;on&nbsp;your&nbsp;insights.&nbsp;For&nbsp;example,&nbsp;which&nbsp;type&nbsp;of&nbsp;products &nbsp;should&nbsp;be&nbsp;recommended&nbsp;to&nbsp;different&nbsp;customer&nbsp;segments? How&nbsp;should&nbsp;marketing&nbsp;campaigns&nbsp;be&nbsp;tailored&nbsp;to different&nbsp;segments&nbsp;based&nbsp;on&nbsp;their&nbsp;shopping&nbsp;behavior&nbsp;and&nbsp;demographics?</span> 
</p>
<p>
	<strong>Dataset</strong> 
</p>
<p>
	For this assignment,&nbsp;use the dataset&nbsp;provided here.&nbsp;Read the&nbsp;data&nbsp;directly&nbsp;into&nbsp;your&nbsp;R&nbsp;or&nbsp;Python&nbsp;using&nbsp;the&nbsp;URL&nbsp;link&nbsp;above.
</p>
<p>
	The&nbsp;dataset&nbsp;contains&nbsp;information&nbsp;on&nbsp;2240 customers&nbsp;and&nbsp;their&nbsp;purchasing&nbsp;behavior.&nbsp;The&nbsp;dataset&nbsp;contains 29 variables,&nbsp;including customer demographics&nbsp;(Year_Birth,&nbsp;Education, Marital_Status,&nbsp;Income,&nbsp;Kidhome,&nbsp;Teenhome),&nbsp;purchase&nbsp;history&nbsp;(MntWines, MntMeatProducts,&nbsp;etc.),&nbsp;marketing&nbsp;responses (AcceptedCmp1–AcceptedCmp5),&nbsp;and other&nbsp;behavioral indicators.
</p>
<p>
	The&nbsp;full&nbsp;set&nbsp;of&nbsp;variables&nbsp;and&nbsp;their&nbsp;descriptions&nbsp;is&nbsp;the&nbsp;following:
</p>
<p>
	<span>. &nbsp;Id:&nbsp;Unique&nbsp;identifier&nbsp;for&nbsp;each&nbsp;individual&nbsp;in&nbsp;the&nbsp;dataset.</span> 
</p>
<p>
	. &nbsp;Year_Birth:&nbsp;The&nbsp;birth year&nbsp;of the&nbsp;individual.
</p>
<p>
	. &nbsp;Education: The&nbsp;highest&nbsp;level&nbsp;of&nbsp;education&nbsp;attained&nbsp;by&nbsp;the&nbsp;individual.
</p>
<p>
	. &nbsp;Marital_Status:&nbsp;The&nbsp;marital&nbsp;status&nbsp;of&nbsp;the&nbsp;individual.
</p>
<p>
	. &nbsp;Income:&nbsp;The&nbsp;annual&nbsp;income&nbsp;of&nbsp;the&nbsp;individual.
</p>
<p>
	. &nbsp;Kidhome:&nbsp;The&nbsp;number&nbsp;of&nbsp;young&nbsp;children&nbsp;in&nbsp;the&nbsp;household.
</p>
<p>
	. &nbsp;Teenhome: The&nbsp;number&nbsp;of&nbsp;teenagers&nbsp;in&nbsp;the&nbsp;household.
</p>
<p>
	. &nbsp;Dt_Customer: The&nbsp;date&nbsp;when&nbsp;the&nbsp;customer&nbsp;was&nbsp;first&nbsp;enrolled&nbsp;or&nbsp;became&nbsp;a&nbsp;part&nbsp;of&nbsp;the&nbsp;company&nbsp;Is database.
</p>
<p>
	. &nbsp;Recency: The&nbsp;number&nbsp;of&nbsp;days&nbsp;since&nbsp;the&nbsp;last&nbsp;purchase&nbsp;or&nbsp;interaction.
</p>
<p>
	.&nbsp;&nbsp;MntWines: The&nbsp;amount&nbsp;spent&nbsp;on&nbsp;wines.
</p>
<p>
	.&nbsp;&nbsp;Mnt&nbsp;Fruits: The&nbsp;amount&nbsp;spent&nbsp;on&nbsp;fruits.
</p>
<p>
	. &nbsp;Mnt&nbsp;Meat&nbsp;Products:&nbsp;The&nbsp;amount&nbsp;spent&nbsp;on&nbsp;meat&nbsp;products.
</p>

	<p>
		. &nbsp;Mnt&nbsp;Fish&nbsp;Products:&nbsp;The&nbsp;amount&nbsp;spent&nbsp;on&nbsp;fish&nbsp;products.
	</p>
	<p>
		. &nbsp;Mnt&nbsp;Sweet&nbsp;Products:&nbsp;The&nbsp;amount&nbsp;spent&nbsp;on&nbsp;sweet&nbsp;products.
	</p>
	<p>
		. &nbsp;Mnt&nbsp;GoldProds:&nbsp;The&nbsp;amount&nbsp;spent&nbsp;on&nbsp;gold&nbsp;products.
	</p>
	<p>
		. &nbsp;NumDealsPurchases: The&nbsp;number&nbsp;of&nbsp;purchases&nbsp;made&nbsp;with&nbsp;a&nbsp;discount&nbsp;or&nbsp;as&nbsp;part&nbsp;of&nbsp;a&nbsp;deal.
	</p>
	<p>
		. &nbsp;NumWeb&nbsp;Purchases: The&nbsp;number&nbsp;of&nbsp;purchases&nbsp;made through&nbsp;the&nbsp;company&nbsp;Is&nbsp;website.
	</p>
	<p>
		. &nbsp;NumCatalogPurchases: The&nbsp;number&nbsp;of&nbsp;purchases&nbsp;made&nbsp;through&nbsp;catalogs.
	</p>
	<p>
		. &nbsp;NumStorePurchases: The&nbsp;number&nbsp;of&nbsp;purchases&nbsp;made&nbsp;in&nbsp;physical&nbsp;stores.
	</p>
	<p>
		. &nbsp;NumWebVisitsMonth: The&nbsp;number&nbsp;of visits&nbsp;to&nbsp;the&nbsp;company&nbsp;Is&nbsp;website&nbsp;in&nbsp;a&nbsp;month.
	</p>
	<p>
		. &nbsp;Accepted&nbsp;Cmp3:&nbsp;Binary&nbsp;indicator&nbsp;(1 or&nbsp;0) whether&nbsp;the&nbsp;individual&nbsp;accepted&nbsp;the&nbsp;third&nbsp;marketing campaign.
	</p>
	<p>
		. &nbsp;Accepted&nbsp;Cmp4:&nbsp;Binary&nbsp;indicator&nbsp;(1 or&nbsp;0) whether&nbsp;the&nbsp;individual&nbsp;accepted&nbsp;the&nbsp;fourth&nbsp;marketing campaign.
	</p>
	<p>
		. &nbsp;Accepted&nbsp;Cmp5:&nbsp;Binary&nbsp;indicator&nbsp;(1 or&nbsp;0) whether&nbsp;the&nbsp;individual&nbsp;accepted&nbsp;the&nbsp;fifth&nbsp;marketing campaign.
	</p>
	<p>
		. &nbsp;Accepted&nbsp;Cmp1:&nbsp;Binary&nbsp;indicator&nbsp;(1 or&nbsp;0) whether&nbsp;the&nbsp;individual&nbsp;accepted&nbsp;the&nbsp;first&nbsp;marketing campaign.
	</p>
	<p>
		. &nbsp;Accepted&nbsp;Cmp2:&nbsp;Binary&nbsp;indicator&nbsp;(1 or&nbsp;0) whether&nbsp;the&nbsp;individual&nbsp;accepted&nbsp;the&nbsp;second&nbsp;marketing campaign.
	</p>
	<p>
		. &nbsp;Complain:&nbsp;Binary indicator&nbsp;(1 or&nbsp;0) whether&nbsp;the&nbsp;individual&nbsp;has&nbsp;made&nbsp;a&nbsp;complaint.
	</p>
	<p>
		. &nbsp;Z_Cost&nbsp;Contact: A&nbsp;constant&nbsp;cost&nbsp;associated&nbsp;with&nbsp;contacting&nbsp;a&nbsp;customer.
	</p>
	<p>
		. &nbsp;Z_Revenue: A&nbsp;constant&nbsp;revenue&nbsp;associated&nbsp;with&nbsp;a&nbsp;successful&nbsp;campaign&nbsp;response.
	</p>
	<p>
		. &nbsp;Response:&nbsp;Binary indicator&nbsp;(1 or&nbsp;0)&nbsp;whether&nbsp;the&nbsp;individual&nbsp;responded to&nbsp;the&nbsp;marketing&nbsp;campaign.
	</p>
	<p>
		<strong>Tasks</strong> 
	</p>
	<p>
		1.&nbsp;Data Cleaning &amp; Preparation
	</p>
	<p>
		. &nbsp;Inspect&nbsp;the&nbsp;dataset&nbsp;for&nbsp;missing&nbsp;values,&nbsp;duplicates,&nbsp;and&nbsp;outliers.
	</p>
	<p>
		. &nbsp;Handle&nbsp;missing&nbsp;Income&nbsp;values&nbsp;appropriately&nbsp;(drop&nbsp;or&nbsp;impute).
	</p>
	<p>
		. &nbsp;Remove&nbsp;unrealistic&nbsp;birth years&nbsp;(e.g.,&nbsp;customers older&nbsp;than&nbsp;100).
	</p>
	<p>
		. &nbsp;Drop columns&nbsp;Z_CostContact,&nbsp;Z_Revenue&nbsp;as they&nbsp;are&nbsp;constants&nbsp;and&nbsp;not&nbsp;useful&nbsp;for&nbsp;analysis.
	</p>
	<p>
		. &nbsp;Convert <b>Dt</b><b>_</b><b>Customer</b><b> </b>to&nbsp;datetime&nbsp;format.&nbsp;Create&nbsp;a&nbsp;Tenure&nbsp;variable&nbsp;(number&nbsp;of&nbsp;years&nbsp;as&nbsp;a customer).
	</p>
	<p>
		. &nbsp;Consolidate rare categories&nbsp;in&nbsp;Marital_Status and&nbsp;ensure&nbsp;Education&nbsp;is&nbsp;properly&nbsp;encoded.
	</p>
	<p>
		.&nbsp;&nbsp;Engineer&nbsp;new features:
	</p>
	<p>
		 Age&nbsp;= current year –&nbsp;Year_Birth
	</p>
	<p>
		 Children&nbsp;= Kidhome&nbsp;+ Teenhome
	</p>


	<p>
		 TotalSpend&nbsp;= sum&nbsp;of&nbsp;all&nbsp;product&nbsp;spending&nbsp;variables
	</p>
	<p>
		 TotalPurchases&nbsp;= sum of all purchase&nbsp;channel&nbsp;variables
	</p>
	<p>
		. &nbsp;Standardize/scale&nbsp;all&nbsp;numerical&nbsp;features&nbsp;before&nbsp;clustering.&nbsp;Explain&nbsp;why&nbsp;scaling&nbsp;is&nbsp;important.
	</p>
	<p>
		. &nbsp;Provide a summary&nbsp;table&nbsp;of&nbsp;the&nbsp;cleaned&nbsp;dataset&nbsp;(rows,&nbsp;columns,&nbsp;and&nbsp;new&nbsp;variables).
	</p>
	<p>
		2.&nbsp;Exploratory Data Analysis&nbsp;(EDA)
	</p>
	<p>
		. &nbsp;Report&nbsp;descriptive&nbsp;statistics&nbsp;for&nbsp;key&nbsp;variables.
	</p>
	<p>
		. &nbsp;Explore&nbsp;correlations&nbsp;between&nbsp;numerical&nbsp;variables&nbsp;(e.g.,&nbsp;income,&nbsp;age, total&nbsp;spend).&nbsp;HINT:&nbsp;You&nbsp;don't&nbsp;want to include highly correlated variables when doing&nbsp;clustering.
	</p>
	<p>
		. &nbsp;Create&nbsp;plots&nbsp;to&nbsp;explore&nbsp;distributions&nbsp;(e.g.,&nbsp;income,&nbsp;age,&nbsp;total&nbsp;spend).
	</p>
	<p>
		. &nbsp;Comment&nbsp;on&nbsp;notable&nbsp;trends&nbsp;or&nbsp;outliers.
	</p>
	<p>
		3.&nbsp;Clustering
	</p>
	<p>
		. &nbsp;Choose a set&nbsp;of&nbsp;variables&nbsp;for&nbsp;clustering&nbsp;(e.g.,&nbsp;you&nbsp;can&nbsp;focus&nbsp;on&nbsp;variables&nbsp;like&nbsp;income&nbsp;and
	</p>
	<p>
		demographics).&nbsp;HINT:&nbsp;Note that variables need to be numeric so if you plan to use categorical&nbsp;variables, you will need to convert them to numeric first (e.g., one-hot encoding or dummies).
	</p>
	<p>
		. &nbsp;Apply K-means clustering on the&nbsp;set&nbsp;of variables&nbsp;you&nbsp;chose.
	</p>
	<p>
		. &nbsp;Use&nbsp;the&nbsp;elbow&nbsp;curve&nbsp;method&nbsp;to&nbsp;determine&nbsp;the&nbsp;number&nbsp;of&nbsp;optimal&nbsp;clusters.
	</p>
	<p>
		. &nbsp;Report&nbsp;the&nbsp;final&nbsp;number&nbsp;of&nbsp;clusters&nbsp;chosen&nbsp;and&nbsp;explain&nbsp;your&nbsp;reasoning.
	</p>
	<p>
		. &nbsp;Report&nbsp;the&nbsp;size&nbsp;of&nbsp;each&nbsp;cluster&nbsp;(i.e.,&nbsp;number&nbsp;of&nbsp;customers&nbsp;in&nbsp;each&nbsp;cluster).
	</p>
	<p>
		. &nbsp;Compute and&nbsp;report the cluster&nbsp;mean&nbsp;values&nbsp;of&nbsp;each&nbsp;variable&nbsp;used&nbsp;in&nbsp;the&nbsp;clustering&nbsp;analysis&nbsp;(HINT: This will help with clustering interpretation).
	</p>
	<p>
		4.&nbsp;Dimensionality Reduction&nbsp;(PCA) and cluster visualization
	</p>
	<p>
		.&nbsp;&nbsp;Run&nbsp;PCA for visualization of your&nbsp;clusters.
	</p>
	<p>
		. &nbsp;Report&nbsp;the&nbsp;proportion&nbsp;of&nbsp;variance&nbsp;explained&nbsp;by&nbsp;the&nbsp;first&nbsp;two&nbsp;principal&nbsp;components.
	</p>
	<p>
		. &nbsp;Explore&nbsp;the&nbsp;loadings&nbsp;of&nbsp;the&nbsp;first&nbsp;two&nbsp;PCA&nbsp;components:&nbsp;which&nbsp;original&nbsp;variables&nbsp;contribute&nbsp;most?&nbsp;.&nbsp;&nbsp;Plot the clusters&nbsp;in two dimensions&nbsp;using&nbsp;PC1 and&nbsp;PC2
	</p>
	<p>
		. &nbsp;Comment on&nbsp;how well-separated the&nbsp;clusters&nbsp;appear&nbsp;in&nbsp;the&nbsp;PCA&nbsp;p&nbsp;lot.
	</p>
	<p>
		5. Cluster&nbsp;Profiling Interpretation
	</p>
	<p>
		. &nbsp;Interpret&nbsp;the&nbsp;clusters&nbsp;based&nbsp;on&nbsp;the&nbsp;original&nbsp;variables.
	</p>
	<p>
		. &nbsp;Assign managerial labels to&nbsp;each cluster&nbsp;(e.g.,&nbsp;“&nbsp;Young&nbsp;Budget&nbsp;Families,”&nbsp;“&nbsp;High&nbsp;Income&nbsp;–&nbsp;Low&nbsp;Spending”).
	</p>
	<p>
		. &nbsp;Describe&nbsp;the&nbsp;key&nbsp;characteristics&nbsp;of&nbsp;each&nbsp;cluster&nbsp;beyond&nbsp;the&nbsp;variables&nbsp;used&nbsp;for&nbsp;clustering.&nbsp;Do&nbsp;you observe&nbsp;specific&nbsp;spending&nbsp;behavior&nbsp;or&nbsp;marketing&nbsp;response?.
	</p>
	<p>
		6.&nbsp;Regression Analysis
	</p>
	<p>
		. &nbsp;Choose one or&nbsp;more&nbsp;outcome&nbsp;variable&nbsp;of&nbsp;interest&nbsp;(e.g.,&nbsp;TotalSpend,&nbsp;NumWebPurchases).
	</p>
	<p>
		. &nbsp;Run a&nbsp;regression&nbsp;model where&nbsp;the&nbsp;dependent&nbsp;variable&nbsp;is&nbsp;your&nbsp;chosen&nbsp;outcome,&nbsp;and&nbsp;the&nbsp;main&nbsp;independent&nbsp;variable&nbsp;is&nbsp;the&nbsp;cluster&nbsp;assignment&nbsp;(i.e.,&nbsp;include&nbsp;cluster&nbsp;dummies).
	</p>
	<p>
		. &nbsp;Interpret&nbsp;the&nbsp;regression&nbsp;coefficients:&nbsp;how&nbsp;does&nbsp;customer&nbsp;shopping&nbsp;behavior&nbsp;differ&nbsp;across&nbsp;clusters?&nbsp;. &nbsp;Discuss&nbsp;how&nbsp;regression&nbsp;results&nbsp;complement&nbsp;your&nbsp;clustering&nbsp;analysis.
	</p>

<p>
	7.&nbsp;Managerial Recommendations
</p>
<p>
	. &nbsp;Based on the cluster&nbsp;and&nbsp;regression&nbsp;analyses,&nbsp;suggest&nbsp;at&nbsp;least&nbsp;three actionable&nbsp;marketing&nbsp;strategies&nbsp;(e.g., targeted&nbsp;promotions, differentiated&nbsp;campaigns,&nbsp;product&nbsp;bundling).
</p>
<p>
	. &nbsp;Connect&nbsp;your&nbsp;recommendations&nbsp;directly&nbsp;to&nbsp;the&nbsp;analysis&nbsp;you&nbsp;performed.
</p>
<p>
	8.&nbsp;AI&nbsp;Log
</p>
<p>
	. &nbsp;Briefly describe&nbsp;any&nbsp;use&nbsp;of AI&nbsp;tools&nbsp;(e.g.,&nbsp;Chat&nbsp;GPT,&nbsp;Copilot)&nbsp;in&nbsp;completing&nbsp;this&nbsp;assignment&nbsp;in&nbsp;the&nbsp;R&nbsp;Markdown or&nbsp;Python&nbsp;Notebook.
</p>
<p>
	. &nbsp;Submit an additional file&nbsp;(text/Word&nbsp;file)&nbsp;or&nbsp;URL&nbsp;pointing&nbsp;to&nbsp;the&nbsp;conversation&nbsp;with&nbsp;any&nbsp;AI tools&nbsp;(e.g., Chat&nbsp;GPT,&nbsp;Copilot)&nbsp;used to complete this&nbsp;homework.
</p>
<p>
	. &nbsp;Summaries&nbsp;or&nbsp;screenshots&nbsp;are&nbsp;not&nbsp;sufficient&nbsp;— the&nbsp;entire&nbsp;conversation&nbsp;must&nbsp;be&nbsp;included&nbsp;to&nbsp;receive credit.
</p>
<p>
	Deliverables
</p>
<p>
	. &nbsp;Submit your work as either&nbsp;an&nbsp;R Markdown file&nbsp;(.&nbsp;Rmd)&nbsp;or&nbsp;Python&nbsp;Notebook&nbsp;(.&nbsp;ipynb).
</p>
<p>
	.&nbsp;&nbsp;Include all code,&nbsp;plots,&nbsp;and explanations.
</p>
<p>
	.&nbsp;&nbsp;Ensure your work&nbsp;is&nbsp;reproducible.
</p>
<p>
	Rubric (100 points total)
</p>
<p>
	.&nbsp;&nbsp;Data Cleaning &amp;&nbsp;Preparation&nbsp;(20&nbsp;points)
</p>
<p>
	.&nbsp;&nbsp;Exploratory&nbsp;Data Analysis&nbsp;(15 points)
</p>
<p>
	.&nbsp;&nbsp;Clustering&nbsp;(15 points)
</p>
<p>
	.&nbsp;&nbsp;PCA &amp; Visualization&nbsp;(10 points)
</p>
<p>
	.&nbsp;&nbsp;Cluster&nbsp;Interpretation&nbsp;(10 points)
</p>
<p>
	.&nbsp;&nbsp;Regression Analysis&nbsp;(10 points)
</p>
<p>
	.&nbsp;&nbsp;Managerial&nbsp;Recommendations&nbsp;(5 points)
</p>
<p>
	.&nbsp;&nbsp;AI&nbsp;Log&nbsp;(5 points)
</p>
<p>
	. &nbsp;Reproducibility&nbsp;&amp; Code&nbsp;Quality&nbsp;(10&nbsp;points)&nbsp;Total:&nbsp;100&nbsp;points
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com