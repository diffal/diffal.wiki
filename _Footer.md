 به مشکل خوردم به محض دریافت نتیجه توی صفحه تصحیح میشهhtmlدوستان برای استفاده از تگ های
# هدف استفاده

و ایجاد تغییرات در آن یا استفاده از آنها استفاده میشود  (id,class,...)با شناسه های مشخص query با هدف دریافت cheerio 
# نحوه نصب
: کافیست عبارت زیررا در ترمینال تایپ کنید cheerio جهت نصب

`npm install cheerio`

# html نحوه دریافت
استفاده میکنیم `html` برای نمونه ما از یک کد

<pre>
`
<ul class="products">
  <li class="Cars"> pride </li>
  <li class="Real_Estate"> home </li>
</ul>;
`
</pre>

![the html query](https://user-images.githubusercontent.com/85103119/158368794-9f23e59e-8798-4d72-9c71-0624f42cea63.JPG)

 .متد را به عنوان آرگمان دریافت میکنیم `load`با استفاده از دستور
<pre>
const product= cheerio.load(`<ul class="products">
  <li class="Cars"> pride </li>
  <li class="Real_Estate"> home </li>
</ul>`)
console.log(pretty(product.html()));  //for log html structure  // The pretty for show clean code

</pre>



:است `html` نتیجه بدست آمده یک ساختار

![the html](https://user-images.githubusercontent.com/85103119/158369847-27ec8169-1b1d-42cc-85fd-9454a22e4971.JPG)

# انتخاب یک عنصر مشخص
پشتیبانی میکنند cssهایcommon از `class`,`id`و `element`
  حال برای  انتخاب یک عنصر نام آن را در یک متغییر ریخته و لاگ میگیریم
<pre>
const index = product('.car')
    console.log(index.html())
</pre>

 است"pride"که همانطور که مشخص است مقدار خروجی آن 

قبل از نام موجودیت دریافتی "." قرار داده شود  ❕

# نمونه استفاده 
<pre>
const axios = require("axios");
const cheerio = require("cheerio");

const url = "https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3"; //لینک

async function scrapeData() {
    try {

        const { data } = await axios.get(url); //دریافت آدرس url

        const mark = cheerio.load(data); // load استفاده از 

        const listItems = mark(".plainlist ul li"); //گشتن روی موجودیت مشخص

        const countries = [];

        listItems.each((index,el) => { // برای مشخص کردن عناصر درون آرایه index و el المان  

            const country = { name: "", iso3: "" }; // مقدار های دریافتی 

            country.name = mark(el).children("a").text(); //   اصلی هستن div  همان تگ های زیر مجموعه children  مقادیر داخل
            country.iso3 = mark(el).children("span").text();

            countries.push(country); // countries ریختن مقادیر در  
        });
        console.dir(countries);// گرفتن از آرایه log 
        
    } catch (err) {
        console.error(err);
    }
}

scrapeData();

</pre>

که نمونه خروجی آن بصورت زیر است

![نمونه خروجی](https://user-images.githubusercontent.com/85103119/158418965-0275ceb0-af70-4159-96ca-9130fc2ec3dd.JPG)


