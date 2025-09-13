<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>امتحان الطلاب</title>
    <style>
        body { font-family: Arial, sans-serif; direction: rtl; background: #f9f9f9; }
        .container { width: 70%; margin: auto; padding: 20px; background: #fff; border-radius: 10px; box-shadow: 0 0 10px #aaa; }
        h2 { text-align: center; color: #333; }
        .question { margin: 20px 0; }
        .btn { display: block; width: 100%; padding: 10px; margin-top: 20px; background: #4CAF50; color: white; border: none; border-radius: 5px; cursor: pointer; }
        .btn:hover { background: #45a049; }
        #result { text-align: center; font-size: 18px; margin-top: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <h2>تسجيل الدخول للامتحان</h2>
        <form id="loginForm">
            <label>ادخل اسمك:</label>
            <input type="text" id="studentName" required style="width:100%; padding:10px; margin:10px 0;">
            <button type="submit" class="btn">ابدأ الامتحان</button>
        </form>

        <form id="quizForm" style="display:none;">
            <h2>امتحان الطلاب</h2>

            <div class="question">
                <p>1- أي من الأفعال التالية فعل مضارع؟</p>
                <label><input type="radio" name="q1" value="كتبَ"> كتبَ</label><br>
                <label><input type="radio" name="q1" value="يلعبُ"> يلعبُ</label><br>
                <label><input type="radio" name="q1" value="اذهبْ"> اذهبْ</label><br>
                <label><input type="radio" name="q1" value="قرأ"> قرأ</label>
            </div>

            <div class="question">
                <p>2- اختر الفعل المضارع المرفوع من الجمل التالية:</p>
                <label><input type="radio" name="q2" value="لن يدرسَ الطالبُ"> لن يدرسَ الطالبُ</label><br>
                <label><input type="radio" name="q2" value="يكتبُ الطالبُ الدرسَ"> يكتبُ الطالبُ الدرسَ</label><br>
                <label><input type="radio" name="q2" value="لم يذهبِ الولدُ"> لم يذهبِ الولدُ</label><br>
                <label><input type="radio" name="q2" value="سيذهبَ أحمدُ"> سيذهبَ أحمدُ</label>
            </div>

            <div class="question">
                <p>3- أي أداة من الأدوات التالية تستخدم لـ نصب الفعل المضارع؟</p>
                <label><input type="radio" name="q3" value="لم"> لم</label><br>
                <label><input type="radio" name="q3" value="لن"> لن</label><br>
                <label><input type="radio" name="q3" value="لمّا"> لمّا</label><br>
                <label><input type="radio" name="q3" value="لا"> لا</label>
            </div>

            <div class="question">
                <p>4- اختر الفعل المضارع المجزوم من الأمثلة التالية:</p>
                <label><input type="radio" name="q4" value="يقرأُ الولدُ الدرسَ"> يقرأُ الولدُ الدرسَ</label><br>
                <label><input type="radio" name="q4" value="لم يلعبْ الأطفالُ"> لم يلعبْ الأطفالُ</label><br>
                <label><input type="radio" name="q4" value="سيكتبُ الطالبُ الواجبَ"> سيكتبُ الطالبُ الواجبَ</label><br>
                <label><input type="radio" name="q4" value="لن يذهبَ أحمدُ"> لن يذهبَ أحمدُ</label>
            </div>

            <div class="question">
                <p>5- أكمل الجملة بالفعل المضارع المناسب: "الطلابُ ____ الدرسَ غدًا."</p>
                <label><input type="radio" name="q5" value="كتبوا"> كتبوا</label><br>
                <label><input type="radio" name="q5" value="يقرأون"> يقرأون</label><br>
                <label><input type="radio" name="q5" value="اقرأ"> اقرأ</label><br>
                <label><input type="radio" name="q5" value="قرأ"> قرأ</label>
            </div>

            <div class="question">
                <p>6- أي من الفعل المضارع يدل على المستقبل؟</p>
                <label><input type="radio" name="q6" value="يلعبُ"> يلعبُ</label><br>
                <label><input type="radio" name="q6" value="كتبَ"> كتبَ</label><br>
                <label><input type="radio" name="q6" value="سيزورُ"> سيزورُ</label><br>
                <label><input type="radio" name="q6" value="اذهبْ"> اذهبْ</label>
            </div>

            <div class="question"><p>7- اختر الفعل المضارع الصحيح مع أداة الجزم: "لم ____ الولدُ الدرسَ."</p>
                <label><input type="radio" name="q7" value="يكتبُ"> يكتبُ</label><br>
                <label><input type="radio" name="q7" value="يكتبْ"> يكتبْ</label><br>
                <label><input type="radio" name="q7" value="يكتبَ"> يكتبَ</label><br>
                <label><input type="radio" name="q7" value="كتبَ"> كتبَ</label>
            </div>

            <div class="question">
                <p>8- أي من الجمل التالية تحتوي على فعل مضارع منصوب؟</p>
                <label><input type="radio" name="q8" value="يدرسُ الطالبُ الدرسَ"> يدرسُ الطالبُ الدرسَ</label><br>
                <label><input type="radio" name="q8" value="لن ينجحَ الطالبُ"> لن ينجحَ الطالبُ</label><br>
                <label><input type="radio" name="q8" value="لم يلعبْ الولدُ"> لم يلعبْ الولدُ</label><br>
                <label><input type="radio" name="q8" value="يلعبُ الأطفالُ في الحديقة"> يلعبُ الأطفالُ في الحديقة</label>
            </div>

            <div class="question">
                <p>9- اختر الفعل المضارع المناسب: "أريد أن ____ أصدقائي اليوم."</p>
                <label><input type="radio" name="q9" value="ألعب"> ألعب</label><br>
                <label><input type="radio" name="q9" value="لعبت"> لعبت</label><br>
                <label><input type="radio" name="q9" value="يلعب"> يلعب</label><br>
                <label><input type="radio" name="q9" value="لعب"> لعب</label>
            </div>

            <div class="question">
                <p>10- أي من الفعل المضارع يبدأ بـ "تـ"؟</p>
                <label><input type="radio" name="q10" value="يدرسُ"> يدرسُ</label><br>
                <label><input type="radio" name="q10" value="تدرسُ"> تدرسُ</label><br>
                <label><input type="radio" name="q10" value="أقرأُ"> أقرأُ</label><br>
                <label><input type="radio" name="q10" value="نلعبُ"> نلعبُ</label>
            </div>

            <button type="submit" class="btn">إرسال الامتحان</button>
        </form>

        <div id="result"></div>
    </div>

    <script>
        const loginForm = document.getElementById("loginForm");
        const quizForm = document.getElementById("quizForm");
        const resultDiv = document.getElementById("result");
        let studentName = "";

        // الإجابات الصحيحة
        const answers = {
            q1: "يلعبُ",
            q2: "يكتبُ الطالبُ الدرسَ",
            q3: "لن",
            q4: "لم يلعبْ الأطفالُ",
            q5: "يقرأون",
            q6: "سيزورُ",
            q7: "يكتبْ",
            q8: "لن ينجحَ الطالبُ",
            q9: "ألعب",
            q10: "تدرسُ"
        };

        // الدخول للامتحان
        loginForm.addEventListener("submit", function(e) {
            e.preventDefault();
            studentName = document.getElementById("studentName").value;
            loginForm.style.display = "none";
            quizForm.style.display = "block";
        });

        // حساب النتيجة
        quizForm.addEventListener("submit", function(e) {
            e.preventDefault();
            let score = 0;
            let total = Object.keys(answers).length;

            for (let q in answers) {
                let selected = document.querySelector(`input[name="${q}"]:checked`);
                if (selected && selected.value === answers[q]) {
                    score++;
                }
            }

            resultDiv.innerHTML = `<h3>الطالب: ${studentName}</h3>
                                   <p>عدد الإجابات الصحيحة: ${score}</p>
                                   <p>عدد الإجابات الخاطئة: ${total - score}</p>
                                   <p>النتيجة النهائية: ${score} / ${total}</p>`;
        });
    </script>
</body>
</html>
