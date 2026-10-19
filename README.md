# Javascript

Learning About Javascript

Javascript Statement

- A computer program is a list of instructions to be executed by a computer

- computerကိုခိုင်းစေတဲ့ညွှန်ကြားချက်တွေကို statementလို့ခေါ်နိုင်

- Javascript Statementတွေကို values,operators,expression,keywords,commentတွေနဲ့ဖွဲ့စည်းထား

-Built in ပါလာတာမဟုတ်ဘဲကိုယ်တိုင်ထည့်သွင်းအသုံးပြုတဲ့အရာတွေမှန်သမျှကိုvalueလို့ပြောနိုင်

- computerကိုoperatingလုပ်နိုင်အောင်ခိုင်းစေနိုင်တဲ့အရာတွေကိုopearaorလို့ခေါ်နိုင်

- Javascriptရဲ့statementတွေကိုseperateလုပ်ပေးနိုင်အောင်semicolonသုံးနိုင်

- Javascriptကmultiple spaceတွေကိုignoreလုပ်နိုင်

- Javascirpt statementတွေကိုcurly bracketကိုအသုံးပြုပြီးcode blockထဲမှာgroupလုပ်နိုင်

Javascript Variable

- Dataတွေကိုသိမ်းဆည်းထားနိုင်တဲ့အရာကိုvariableလို့ခေါ်နိုင်

- ES6 versionမှာvariableကြေညာတဲ့အခါletနဲ့const use

- let => variableကိုdeclareလုပ်ပြီးရင်တောင်တန်ဖိုးကိုreasignပြန်လုပ်နိုင်

- const => variableကိုdeclareလုပ်ပြီးရင်valueကိုreasignပြန်လုပ်ခွင့်မရှိ

- Naming Convention ၄မျိုးရှိ (camelCase,PascalCase,kebab-case,snake_case)

- camelCase => first wordကိုအသေးနဲ့သုံးပြီး , second wordအစကိုအကြီးသုံး

- PascalCase => wordတွေအကုန်လုံးကိုအကြီးသုံး

- kebab-case => wordတွေကြားမှာ - ကိုအသုံးပြု

- snake*case => wordတွေကြားမှာ * ကိုအသုံးပြု

- JSမှာ (A-Z,a-z),can use $ , can use \_ and case sensitive

Data Type

- Java Scriptမှာdatatypeလို့ပြောတာနဲ့အကြမ်းဖျင်းအားဖြင့်2မျိုးရှိ (primary datatype,object datatype)
- primary datatype(5)မျိုးရှိ (string,number,boolean,null,underfined,symbol)
- object datatype(2)မျိုးရှိ (Object,Array,Function)

Number DataType

-JavascriptမှာNumberမှန်သမျှကိုnumber datatypeလို့ခေါ်နိုင်

Array

- Arrayကိုကြေညာတဲ့constအသုံးပြုခြင်းကပိုကောင်း
- မတူညီတဲ့valueတွေကိုvariableတစ်ခုထဲမှာသိမ်းဆည်းနိုင်တဲ့datatype
- valueတစ်ခုချင်းဆီကိုindex numအသုံးပြုပြီးခေါ်ယူအသုံးပြုနိုင်

Object

- Objectကိုကြေညာတဲ့အခါconstအသုံးပြုခြင်းကပိုကောင်း
- key,valueပုံစံနဲ့သိမ်း,
- keyကိုအသုံးပြုပြီးvalueကိုaccessလုပ်နိုင်,overrideလုပ်နိုင်

Arayyနဲ့Objectမှာconstအသုံးပြုထားတာတောင်တန်ဖိုးကချိန်းလို့ရနိုင်

- JS Engineကsource codeကိုလာဖတ်တဲ့အခါ တန်ဖိုးတွေကို memory 2မျိုးပေါ်မှာသိမ်း
- Stack Memory , Heap Memory
- primitive data typeဆိုရင်stack memoryပေါ်မှာသိမ်းထား
- Object Data Typeတွေဆိုရင်သူ့ရဲ့variableကိုတော့stackပေါ်မှာသိမ်းထားပြီး valueတွေကိုတော့Heap Memoryပေါ်မှာသိမ်းထားပြီးသူ့ရဲ့addressကိုstackမှာသိမ်းထား ဒါကြောင့်constသုံးထားပြီးobject data typeတွေရဲ့valueကချိန်းလို့ရခြင်းဖြစ်

Javascript Operators

-Arimatic Operator (+,-,\*,/,etc...)
-assignment Operator(=,+=,-=,etc...)
-Logical Operator(!,|,&&)
-Comparison Operator (<,>,!=,==,>=,<=,etc...)

Function

- Functionဆိုတာ particular taskတွေကိုပြုလုပ်နိုင်ရန်အသုံးပြုသော code blockတစ်ခု
- Functionတစ်ခုအလုပ်လုပ်ရန်အတွက်သူ့ကိုခေါ်သုံးရန်လို
- JSမှာFunctionတစ်ခုတည်ဆောက်ရန် ် function keyworkသုံး သူ့နောက်မှာnameထည့် ပြီးရင်parenthese() ပြီးရင်statementတွေကို{}ထဲမှာရေး
- Parameter => parentheses()ထဲမှာvariableတစ်ခုအနေနဲ့အလုပ်လုပ် functionပြန်ခေါ်သုံးတဲ့အခါ ထည့်ထားတဲ့အရေအတွက်အတိုင်းပြန်ထည့်ပေးရန်လို
- Arguments => parentheses()ထဲမှာကြေညာထားတဲ့parameterအတွက်ထည့်ပေးတဲ့valueကိုargumentsလို့ခေါ်
- return => functionတစ်ခုကနေတန်ဖိုးတစ်ခုreturnပြန်ပေးချင်တဲ့အသုံး returnသည်functionတစ်ခုရဲ့last statementတစ်ခု
- default parameter => parentheses()ထဲparameterပေးတဲ့အခါdefault valueထည့်ပြီးလုပ်နိုင် , functionပြန်ခေါ်သုံးလို့argumentမပေးထားဘူးဆိုdefaultကိုသုံးမယ်ပေးထားရင်ပေးထားတဲ့အတိုင်းပဲသုံးတယ်
- function expression => functionကိုvariableတစ်ခုထဲမှာasignလုပ်ပြီးအသုံးပြုခြင်း (const run = function(){})
  functionလို့ကြေညာပြီးမှdata typeပြောင်းသွားတာမျိုးမဖြစ်သင့်တဲ့အတွက် constနဲ့ကြေညာတာပိုကောင်း

Scope

- Javascriptမှာscope4မျိုးရှိ block scope,function scope(local scope),global scope

Looping

-for loop => for(state1,state2,state3){expression}
statement2ကconditionကTrueဖြစ်နေသရွေ့loopကအလုပ်လုပ်
eg => for(i=1,i < 5,i++){console.log('Hello World')}
state1ကပထမဆုံးတစ်ကြိမ်ပဲrun,state3ကcode block executeပြီးသွားတိုင်းအလုပ်လုပ်

-ArrayကိုLoopပတ်ရန်for of,for inအသုံးပြုနိုင်
for of (arrayထဲကvalueတွေကိုပြန်ပေး)
for in (arrayထဲကindex numကိုပြန်ပေး) (objectမှာသုံးမယ်ဆိုရင်keyပြန်ပေး)

-break =>Loopကိုရပ်ချင်တဲ့အခါသုံး
-continue => လက်ရှိရောက်နေတဲ့loopကိုရပ်ချင်ရင်သုံး

Day 8 of Learning JS

Module
-JSတွေကိုfileတစ်ခုထဲမှာမရေးပဲfileတွေခွဲပြီးရေးခြင်း module folderထဲမှာjs fileတွေထည့်ထား, html fileမှာscript moduleကိုသုံးရန်လို srcမှာapp.jsကိုထည့်,moduleနဲ့runရန်live serverလို