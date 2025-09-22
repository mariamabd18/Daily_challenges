#include <iostream>
#include <string>
#include <vector>
using namespace std;
int main(){
    string name,lang;
    cout<<" choose language (en/ ar):"<<endl;
    cin>>lang;
    cin.ignore();
    vector<string> challenges_en={
        "Read 10 pages from a book  ",
        "Run for 15 minutes",
        "Write every thing happend in your day in your diary ",
        "Help your mother in any work  around the house",
        " Watch a video to develop your skills",
        "Drink 8 glassesof water",
        "Hug your mom or your dad and tell them you love them",
        "Keep calm for a day ",
        "Get out with your friends and have fun",
        "Go to the gym",
        "Do any hoppy for an hour",
        " Help a stranger",
        " Meditate for 10 minutes",
        "Stay away from the phone for 5 hours",
        " Arrange your room",
        " Go to the beach and spend your day there",
        "Do whatever you have to do",
        " Save some of your money",
        "Sleep early tonight ",
        "Smile at  everyone you see ",
        "Study any useful course",
        "Spend your vacation with your family",
        " Donate to any poor person ",
        "Write a supportive notes and distribute it",
        " Listen to the Quran for an hour",
        "Stretch out on your bed for 15 minutes ",
        " Cook for yourself ",
        "learn 5 new English words ",
        "Call afamily member",
        "listen to podcast"
        
    };
    vector<string> notes_en = {
    "Good job!",
    "Well done!",
    "Nice work!",
    "Keep it up!",
    "Proud of you!",
    "Great effort!",
    "Awesome!",
    "Super!",
    "Excellent!",
    "Brilliant!",
    "Perfect!",
    "Fantastic!",
    "Amazing!",
    "Cool!",
    "Wonderful!",
    "Strong move!",
    "Nice progress!",
    "Great step!",
    "You're doing well!",
    "Keep going!",
    "Lovely!",
    "Impressive!",
    "Good spirit!",
    "You did it!",
    "Nice try!",
    "Smart choice!",
    "Great focus!",
    "Way to go!",
    "Top work!",
    "Keep shining!"
};
    vector<string> challenges_ar = {
    "اقرأ 10 صفحات من كتاب",
    "اجري 15 دقيقة",
    "اكتب كل ما حدث في يومك في مذكرتك",
    "ساعد والدتك في أي عمل داخل البيت",
    "شاهد فيديو لتطوير مهاراتك",
    "اشرب 8 أكواب مياه",
    "احتضن والدك أو والدتك وقُل لهم إنك تحبهم",
    "حافظ على هدوئك طوال اليوم",
    "اخرج مع أصدقائك واستمتع بوقتك",
    "اذهب إلى الجيم",
    "مارس أي هواية لمدة ساعة",
    "ساعد شخص غريب",
    "تأمل لمدة 10 دقائق",
    "ابتعد عن الهاتف لمدة 5 ساعات",
    "رتب غرفتك",
    "اذهب إلى الشاطئ واقضِ يومك هناك",
    "قم بأي شيء يجب عليك فعله",
    "وفّر بعض من أموالك",
    "نم مبكرًا الليلة",
    "ابتسم لكل من تراه",
    "ادرس أي كورس مفيد",
    "اقضِ عطلتك مع عائلتك",
    "تبرع لأي شخص محتاج",
    "اكتب ملاحظات داعمة ووزعها",
    "استمع للقرآن لمدة ساعة",
    "استرخِ على سريرك لمدة 15 دقيقة",
    "اطبخ لنفسك",
    "تعلم 5 كلمات إنجليزية جديدة",
    "اتصل بأحد أفراد العائلة",
    "استمع لبودكاست"
};
vector<string> notes_ar = {
    "برافو",
    "هايل",
    "ممتاز",
    "استمر",
    "فخور بيك",
    "شغل جامد",
    "رائع",
    "الله ينور",
    "تمام",
    "تحفة",
    "عظمة",
    "مبدع",
    "خطوة حلوة",
    "جميل جدًا",
    "قوي",
    "تقدم رائع",
    "خطوة عظيمة",
    "ماشية صح",
    "كمّل",
    "إيجابي",
    "مبهر",
    "روح حلوة",
    "عملت اللي عليك",
    "محاولة ممتازة",
    "اختيار ذكي",
    "تركيز عالي",
    "برافو عليك",
    "قمة",
    "منوّر",
    "اشطر شطور"
};
int day;
cout<< " Enter the day number (1-30):"<<endl;
cin>>day;
if( day>=1 &&day<=30){
    if(lang=="en"){
        cout<< "Hello "<< name <<"!"<<endl;
        cout<<"Day "<< day <<"challenge:"<<challenges_en[day-1]<<endl;
        string done;
        cout<<"type 'done' if you finished: "<<endl;
        cin>>done;
        if(done=="done")
        cout<<notes_en[day-1]<<endl;
        else
        cout<<"try again tomorrow!"<<endl;
        
    }
    else if (lang == "ar") {
        cout << "مرحبًا " << name << "!" << endl;
        cout << "تحدي اليوم " << day << ": " << challenges_ar[day - 1] << endl;
        string done;
        cout << "اكتب 'done' لو خلصت التحدي: " << endl;
        cin >> done;
        if (done == "done") cout << notes_ar[day - 1] << endl;
        else cout << "حاول بكرة تاني!" << endl;
    }
} else {
    cout << "من فضلك اختار رقم من 1 لـ 30." << endl;
}
   return 0;
}
    
    
    