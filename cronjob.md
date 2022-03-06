
 # Task Scheduling 
 <div dir="rtl" align="right">
   امکان اجرای روال ها و توابع را  به شکل های زیر فراهم می کند:

- در تاریخ/زمان ثابت، 

- در فواصل زمانی تکرارشونده 

- یا یک بار پس از یک بازه زمانی مشخص. 

در دنیای لینوکس، این کار اغلب توسط بسته هایی مانند `cron` در سطح سیستم عامل انجام می شود. برای برنامه‌های `Node.js`، بسته‌های مختلفی وجود دارد که عملکردی شبیه به `cron` را شبیه‌سازی می‌کنند. `Nest` بسته `nestjs/schedule@` را ارائه می دهد که با بسته `Node-cron` محبوب `Node.js` ادغام می شود. ما این بسته را  به بحث خواهیم گذاشت.
 # نصب و راه اندازی

 برای شروع استفاده از آن، ابتدا وابستگی های مورد نیاز را نصب می کنیم:
   <div dir="ltr" align="left">

```js
 npm install --save @nestjs/schedule

 npm install --save-dev @types/cron
```
</div>

 برای فعال کردن `task scheduling`، `ScheduleModule`  در`AppModule`  و به شکل`()forRoot`  مطابق زیر اجرا کنید:
  <div dir="ltr" align="left">

```js
import { Module } from '@nestjs/common';

import { ScheduleModule } from '@nestjs/schedule';

@Module({

  imports: [
    ScheduleModule.forRoot()
  ],

})

export class AppModule {}

```
</div>

 به وسیله`()forRoot`  مقداردهی اولیه زمان‌بندی و هر گونه کار، زمان‌بندی و بازه‌های زمانی اعلامی `cron` را که در برنامه شما وجود دارد، ثبت می‌کند. 

# cronjobs

. یک `cronjob` یک تابع دلخواه  را برای اجرای خودکار زمانبندی می کند. `Cronjobs`  می توانند اجرا شوند:
  
  . یک بار، در تاریخ/زمان مشخص.
          
 . به صورت مکرر؛ می توانند در یک لحظه مشخص در یک بازه زمانی مشخص اجرا شوند (به عنوان مثال، یک بار در ساعت، یک بار در هفته، یک بار در هر 5 دقیقه)

یک `cronjob` را با  `()Cron@` اعلام کنید
 دکوراتور قبل از تعریف روش حاوی کدی که باید اجرا شود، به شرح زیر است:
   <div dir="ltr" align="left">

```js
import { Injectable, Logger } from '@nestjs/common';

import { Cron } from '@nestjs/schedule';

@Injectable()

export class TasksService {

  private readonly logger = new Logger(TasksService.name);

  @Cron('45 * * * * *')

  handleCron() {

    this.logger.debug('Called when the current second is 45');

  }
}
```
</div>

 در این مثال، متد `()handleCron` هر بار که ثانیه فعلی 45 باشد فراخوانی می‌شود. به عبارت دیگر، متد یک بار در دقیقه و در علامت 45 ثانیه اجرا می‌شود.

-دکوراتور `()Cron@`  از تمام الگوهای استاندارد `cron`  پشتیبانی می کند:

. ستاره (به عنوان مثال *)

. محدوده (به عنوان مثال 3،5-1)

. مراحل (به عنوان مثال 2/*)

 در مثال بالا * * * * *45 را به دکوراتور پاس دادیم. کلید زیر نشان می دهد که هر موقعیت در رشته الگوی cron چگونه تفسیر می شود:
   <div dir="ltr" align="left">


```js
*   *  *  *  *  * 
|   |  |  |  |  |
|   |  |  |  | day of week
|   |  |  | months
|   |  | day of month
|   | hours
| minutes
seconds (optional)
```
</div>

 چند نمونه از نمونه های کرون عبارتند از:
   <div dir="ltr" align="left">

```js
* * * * * *	every second 

45 * * * * *	every minute, on the 45th second

*/45 * * * * *	every 45 second

0 10 * * * *	every hour, at the start of the 10th minute

0 */30 9-17 * * *	every 30 minutes between 9am and 5pm

0 30 11 * * 1-5	Monday to Friday at 11:30am
```
</div>

پکیج  `nestjs/schedule@` یک  `enum`  با الگوهای  `cron`   ارائه می دهد. می توانید از این  `enum` به صورت زیر استفاده کنید:
  <div dir="ltr" align="left">

```js
import { Injectable, Logger } from '@nestjs/common';

import { Cron, CronExpression } from '@nestjs/schedule';


@Injectable()

export class TasksService {

  private readonly logger = new Logger(TasksService.name);

  @Cron(CronExpression.EVERY_30_SECONDS)
  handleCron() {

    this.logger.debug('Called every 30 seconds');

  }
}
```
</div>

در این مثال، متد  `()handleCron` هر 30 ثانیه فراخوانی می شود.

  از طرف دیگر، می توانید یک آبجکت  Date جاوا اسکریپت را به دکوراتور `()Cron@ ` ارائه دهید. انجام این کار باعث می شود کار دقیقا یک بار در تاریخ مشخص شده اجرا شود.

از محاسبات تاریخ جاوا اسکریپت برای `task scheduling` نسبت به تاریخ فعلی استفاده کنید. برای مثال،
  <div dir="ltr" align="left">

```js
 @Cron(new Date(Date.now() + 10 * 1000))  
 ```
 </div>

  برنامه‌ریزی یک کار برای اجرای ۱۰ ثانیه پس از شروع برنامه.

 همچنین، می‌توانید گزینه‌های اضافی را به عنوان پارامتر دوم به دکوراتور `()Cron@` ارائه کنید.

Name:

برای دسترسی و کنترل یک `cronjob` پس از اعلام آن مفید است.

:timeZone

منطقه زمانی اجرا را مشخص کنید. با این کار زمان واقعی نسبت به منطقه زمانی شما تغییر می کند. اگر منطقه زمانی نامعتبر باشد، خطا رخ می دهد. می‌توانید تمام مناطق زمانی موجود در وب‌سایت `Moment Zone` را بررسی کنید.

:utcOffset

این به شما امکان می دهد به جای استفاده از پارامتر `timeZone`، `offset` منطقه زمانی خود را مشخص کنید.
  <div dir="ltr" align="left">

```js
import { Injectable } from '@nestjs/common';

import { Cron, CronExpression } from '@nestjs/schedule';

@Injectable()

export class NotificationService {

  @Cron('* * 0 * * *', {
    name: 'notifications',
    timeZone: 'Europe/Paris',
  })

  triggerNotifications() {}

}
```
</div>

شما می توانید پس از اعلام یک `cronjob` به آن دسترسی داشته باشید و آن را کنترل کنید، یا به صورت پویا یک ) `cronjob` جایی که الگوی `cron` آن در زمان اجرا تعریف می شود) با `Dynamic API` ایجاد کنید. 
. برای دسترسی به یک `cronjob`  اعلانی از طریق `API`، باید کار را با یک نام با ارسال ویژگی `name` در یک آبجکت به عنوان گزینه اختیاری به عنوان آرگومان دوم دکوراتور مرتبط کنید.

 # Dynamic cron jobs
با استفاده از `SchedulerRegistry API` از هر کجای کد خود به وسیله نام به یک نمونه `CronJob` مراجعه کنید. ابتدا `SchedulerRegistry` را با استفاده از تزریق `constractor` استاندارد تزریق کنید:
  <div dir="ltr" align="left">

```js
constructor(private schedulerRegistry: SchedulerRegistry) {}
```
</div>

`SchedulerRegistry` را از پکیج `@nestjs/schedule`  وارد کنید.

سپس از آن در کلاس به صورت زیر استفاده کنید. فرض کنید `cronjob` با اعلان زیر ایجاد شده است:
  <div dir="ltr" align="left">

```js
@Cron('* * 8 * * *', {
  name: 'notifications',
})

triggerNotifications() {}
```
</div>

با استفاده از موارد زیر به این  `job` دسترسی پیدا کنید:
  <div dir="ltr" align="left">

```js
const job = this.schedulerRegistry.getCronJob('notifications');

job.stop();

console.log(job.lastDate());

```
</div>

 متد `()getCronJob` ، `cronjob`    نامگذاری شده را برمی گرداند. شی  `CronJob` برگشتی دارای متدهای زیر است:
 
+ stop() 

کاری را که برای اجرا برنامه ریزی شده است متوقف می کند.

+ start() 

کاری را که متوقف شده است مجدداً راه اندازی می کند.

+ setTime (time: CronTime)

یک کار را متوقف می کند، زمان جدیدی را برای آن تعیین می کند و سپس آن را شروع می کند.

+ lastDate()

 نمایش رشته ای از آخرین تاریخ اجرای یک کار را برمی گرداند

+ nextDates(count: number)

 آرایه ای به طول count ، شامل کارهایی که تاریخ اجرای آنها هنوز فرا نرسیده است.
 
+ toDate()

تاریخ ها را به خالت خوانا تبدیل می کند

 با استفاده از متد `()SchedulerRegistry.addCronJob` یک `cron job` جدید به صورت پویا به صورت زیر ایجاد کنید:
   <div dir="ltr" align="left">

```js
addCronJob(name: string, seconds: string) {

  const job = new CronJob(

      `${seconds} * * * * *`
      , () => {
    this.logger.warn(
        `time (${seconds}) for job ${name} to run!`
        );
  });

  this.schedulerRegistry.addCronJob(name, job);
  job.start();

  this.logger.warn(

    `job ${name} added for each minute at ${seconds} seconds!`,
  );

}
```
</div>

در این کد از آبجکت `CronJob`  از پکیج `cron`  برای ایجاد  `cronjob` استفاده می کنیم. `Constractor` 
`CronJob` یک الگوی  `cron`  درست مانند دکوریتور `cron@` را به عنوان اولین آرگومان خود می گیرد و یک `callback`  را برای اجرای زمانی که تایمر `cron` به عنوان آرگومان دوم خود اجرا می کند.

 متد `()SchedulerRegistry.addCronJob`  دو آرگومان می گیرد:
 
  نامی برای `CronJob`  و خود شیء `CronJob`

- فراموش نکنید که `SchedulerRegistry`  را قبل از دسترسی به آن تزریق کنید. `CronJob`  را از پکیج `cron`  وارد کنید.

با استفاده از روش `()SchedulerRegistry.deleteCronJob`  یک `cron job`  نامگذاری شده را به صورت زیر حذف کنید:
  <div dir="ltr" align="left">

```js
deleteCron(name: string) {

  this.schedulerRegistry.deleteCronJob(name);
  this.logger.warn(`job ${name} deleted!`);

}

```
</div>

 تمام `cronjob`  را با استفاده از متد `()SchedulerRegistry.getCronJobs ` به صورت زیر فهرست کنید:
  <div dir="ltr" align="left">
  
```js
getCrons() {

  const jobs = this.schedulerRegistry.getCronJobs();
  jobs.forEach((value, key, map) => {
    let next;
    try {
      next = value.nextDates().toDate();
    } catch (e) {
      next = 'error: next fire date is in the past!';
    }
    this.logger.log(`job: ${key} -> next: ${next}`);
  });

}
```
</div>

متد  `()getCronJobs`  یک `map` را برمی گرداند. در این کد، روی  `map` تکرار می‌کنیم و سعی می‌کنیم به متد  `()nextDates` هر  `CronJob` دسترسی پیدا کنیم. در `CronJob API`، اگر  یک `job` قبلا اجرا شده باشد و تاریخ اجرای بعد در آینده نداشته باشد، یک  `throws an exception` ایجاد می کند.



</div>








