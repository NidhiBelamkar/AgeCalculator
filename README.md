Step 1: Get the user's date of birth
let birthDate = new Date(userInput.value);

Suppose the user enters:

30-08-2006

JavaScript stores it as a date object.

Step 2: Take out the day, month and year
let d1 = birthDate.getDate();
let m1 = birthDate.getMonth() + 1;
let y1 = birthDate.getFullYear();

Now the values become

d1 = 30
m1 = 8
y1 = 2006

+1 is needed because JavaScript counts months from 0.

Month	JavaScript value
January	0
February	1
March	2
...	...
August	7

So we add 1 to make August become 8.

Step 3: Get today's date

Suppose today is

09-07-2026

Then

let today = new Date();

let d2 = today.getDate();
let m2 = today.getMonth() + 1;
let y2 = today.getFullYear();

becomes

d2 = 9
m2 = 7
y2 = 2026
Step 4: Variables to store the answer
let d3, m3, y3;

These will contain the final age.

d3 = days
m3 = months
y3 = years
Step 5: Calculate years
y3 = y2 - y1;

Example

2026 - 2006 = 20

So

y3 = 20

But wait...

The birthday hasn't come yet!

Today's month is July.

Birthday month is August.

So the person isn't 20 yet.

They are still 19.

That is why the next if statement exists.

Step 6: Check months
if (m2 >= m1)

This asks:

Has this year's birthday month already arrived?

Example

Today's month

July = 7

Birth month

August = 8

Now

7 >= 8

False

So JavaScript goes into the else.

else{
    y3--;
    m3 = 12 + m2 - m1;
}
First line
y3--;

means

20 becomes 19

because the birthday hasn't happened yet.

Second line
m3 = 12 + 7 - 8;

becomes

11 months

So now

19 years
11 months
Step 7: Calculate days

Now compare the days.

Today's day

9

Birthday

30

Check

if(d2 >= d1)

becomes

9 >= 30

False

Again we must borrow.

Exactly like subtraction in maths.

Example

   09
- 30

You cannot subtract.

Borrow 1 month.

Step 8: Borrow days
m3--;

One month was borrowed.

So

11 months

becomes

10 months

Now

d3 = getDaysInMonth(y1,m1)+d2-d1;

Let's understand this slowly.

What is
getDaysInMonth(y1,m1)

It returns

How many days are there in the birth month?

For August

31

So

31 + 9 - 30

equals

10

Therefore

19 years
10 months
10 days

(Depending on the current date and month length, the exact day count changes.)

Why do we need getDaysInMonth()?

Imagine someone is born on

31 January

Next month is February.

February has

28 or 29 days

We cannot always borrow 30 or 31.

So JavaScript checks the month's actual number of days.

function getDaysInMonth(year,month){
    return new Date(year,month,0).getDate();
}

Examples

getDaysInMonth(2026,2)

returns

28
getDaysInMonth(2024,2)

returns

29

because 2024 is a leap year.

This condition
if(m3 < 0){
    m3 = 11;
    y3--;
}

Why?

Sometimes after borrowing days,

Months become -1

Example

0 months

Borrow one month

-1 month

We cannot have

19 years
-1 month

So we convert it into

18 years
11 months
Final Result
result.innerHTML =
`You are <span>${y3}</span> years,
<span>${m3}</span> months,
and <span>${d3}</span> days old.`;

This simply displays the calculated values on the webpage.

For example, if:

y3 = 19
m3 = 10
d3 = 9

it becomes:

You are 19 years, 10 months, and 9 days old.
The whole logic in one sentence
Get the birth date.
Get today's date.
Subtract the years.
If the birthday month hasn't arrived yet, subtract 1 year.
Subtract the months.
If today's day is smaller than the birth day, borrow 1 month and calculate the remaining days.
Display the final years, months, and days.
