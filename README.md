#  تحليل بيانات نتائج الطلاب 

هذا عرض لبيانات الطلاب نظهر فيه العَلاقة بين نتائج الطلاب النهائية و الكثير من الأمور الاجتماعية مثل دخل الأسرة و تعليم الوالدين و جودة المعلمين و نسب الحضور.
في الأصل هذا العرض هو عرض خاص لمادة تحليل البيانات في جامعة الملك فيصل .


# مصادر البيانات

البيانات المستخدمة هي مجموعة [معامل قياس أداء الطلاب](https://www.kaggle.com/datasets/fatihyavuzz/studentperformancefactors) و هي مجموعة بيانات تشمل :
- ساعات الدراسة : عدد الساعات الدراسة أسبوعياً.
- الحضور : النسبة الحضور لفصول الدراسية.
- مشاركة الوالدين : مقادر مشاركة الوالدين في تعليم الطالب (منخفض، متوسط، مرتفع).
- توفر الموارد : مدى توفر الموارد التعليمية (منخفض، متوسط، مرتفع).
- الأنشطة اللاصفية : المشاركة في الأنشطة اللاصفية (نعم، لا).
- ساعات النوم : متوسط عدد ساعات النوم في الليلة .
- الدرجات السابقة : درجات الاختبارات السابقة.
- مستوى الدافع : مستوى دافعية الطالب (منخفض، متوسط، مرتفع).
- توفر الإنترنت : توفر الإنترنت (نعم، لا).
- جلسات التدريس الخصوصي : عدد جلسات التدريس الخصوصي التي يحضرها الطالب شهرياً.
- دخل الأسرة : مستوى دخل الأسرة (منخفض، متوسط، مرتفع).
- جودة المعلم : جودة المعلمين (منخفض، متوسط، مرتفع).
- نوع المدرسة : نوع المدرسة التي يلتحق بها الطالب (حكومية، خاصة).
- تأثير الأقران : تأثير الأقران على الأداء الأكاديمي (إيجابي، محايد، سلبي).
- النشاط البدني : متوسط عدد ساعات النشاط البدني أسبوعياً
- صعوبات التعلم : وجود صعوبات في التعلم (نعم، لا).
- المستوى التعليمي للوالدين : أعلى مستوى تعليمي للوالدين (الثانوية، الكلية، الدراسات العليا).
- المسافة من المنزل : المسافة بين المنزل والمدرسة (قريبة، معتدلة، بعيدة).
- النوع : نوع الطالب (ذكر، أنثى).

استخدمت هذه المعلومات لحساب درجات الطلاب النهائية .


# آلية العمل 

بدأنا بعرض البيانات و بيان مواطن العيوب فيها و وصف بياناتها  و من ثم قدمنا وصفً إحصائيًا للبيانات و البيانات المفقودة و آليات تعويضها .

من ثم بدائنا بفرض فرضيات وهم :
- الأولى : يؤثر توفر الإنترنت على نتائج الاختبارات  .
- الثانية : يؤثر تعليم الوالدين على نتائج الاختبارات .
- الثالثة : توجد علاقة واضحة بين عدد ساعات الدراسة و نتائج الاختبارات .
- الرابعة : يؤثر دخل الأسرة على نتائج الاختبارات .
- الخامسة : يؤثر حضور المحاضرات على نتائج الاختبارات النهائي

و من ثم أثبتنا صحة كل فرضية من خلال الاختبارات الإحصائية الرسومات التوضيحة . من ثم دربنا النماذج لأجل المقارنة بين نتائجها .
# نماذج تعلم الآلة 

دُرِّب على البيانات ست نماذج مختلفة و هم :
- الغابة العشوائية  .
-  XGB .
- الانحدار الخطي .
- الانحدار الخطي المعزز .
- متجهات الدعم . 
- و شبكة عصبية بسيطة .

و قرن بين النماذج عن طريق متوسط الخطأ و مربع متوسط الخطأ و ما شابه و كانت النتائج :

<Figure size 1400x800 with 4 Axes><img width="1387" height="790" alt="image" src="https://github.com/user-attachments/assets/fc559b5c-df4c-447d-8eb0-23f070772d18" />

لتجربة أفضل نموذج منهم انظر هذا [المشروع](github.com/baselCS/student_performance_app) 





---

## Student Performance Data Analysis

This is a presentation of student data illustrating the relationship between final student scores and several socio-economic factors such as family income, parental education, teacher quality, and attendance rates. Originally, this presentation is a specific project for the Data Analysis course at King Faisal University.

## Data Sources

[cite_start]The data used is the **[Student Performance Factors]** dataset [cite: 965-967], which includes:

* **Hours\_Studied**: Number of hours spent studying per week.
* **Attendance**: Percentage of classes attended.
* **Parental\_Involvement**: Level of parental involvement in the student's education (Low, Medium, High).
* **Access\_to\_Resources**: Availability of educational resources (Low, Medium, High).
* **Extracurricular\_Activities**: Participation in extracurricular activities (Yes, No).
* **Sleep\_Hours**: Average number of hours of sleep per night.
* **Previous\_Scores**: Scores from previous exams.
* **Motivation\_Level**: Student's level of motivation (Low, Medium, High).
* **Internet\_Access**: Availability of internet access (Yes, No).
* **Tutoring\_Sessions**: Number of tutoring sessions attended per month.
* **Family\_Income**: Family income level (Low, Medium, High).
* **Teacher\_Quality**: Quality of the teachers (Low, Medium, High).
* **School\_Type**: Type of school attended (Public, Private).
* **Peer\_Influence**: Influence of peers on academic performance (Positive, Neutral, Negative).
* **Physical\_Activity**: Average number of hours of physical activity per week.
* **Learning\_Disabilities**: Presence of learning disabilities (Yes, No).
* **Parental\_Education\_Level**: Highest education level of parents (High School, College, Postgraduate).
* **Distance\_from\_Home**: Distance from home to school (Near, Moderate, Far).
* **Gender**: Gender of the student (Male, Female).

This information was used to calculate the students' final exam scores.

## Methodology (Work Flow)

We began by exploring the data, identifying its shortcomings (limitations), and describing its characteristics. Subsequently, we provided a statistical description of the data, including missing data and the mechanisms for handling them (imputation).

We then proceeded to formulate hypotheses, which are:

* **Hypothesis 1**: Internet access affects exam scores.
* **Hypothesis 2**: Parental education level affects exam scores.
* **Hypothesis 3**: There is a clear correlation between the number of study hours and exam scores.
* **Hypothesis 4**: Family income affects exam scores.
* **Hypothesis 5**: Class attendance affects the final exam score.

We then validated the correctness of each hypothesis through statistical tests (e.g., T-tests, ANOVA) and illustrative visualizations. Finally, we trained the models in order to compare their results.

## Machine Learning Models

Six different models were trained on the data:

* **Random Forest** (Regression).
* **XGBoost** (Gradient Boosting).
* **Linear Regression** (Ordinary Least Squares - OLS).
* **Stochastic Gradient Descent (SGD) Regression**.
* **Support Vector Machines (SVR)**.
* **Simple Neural Network (ANN)**.

The models were compared using metrics such as Mean Absolute Error (MAE), Mean Squared Error (MSE), and similar metrics. The results were:



<Figure size 1400x800 with 4 Axes><img width="1387" height="790" alt="image" src="https://github.com/user-attachments/assets/0fde5ec0-2ec6-4454-8192-efee2210f57c" />


to test the best model go to [reop](github.com/baselCS/student_performance_app)
