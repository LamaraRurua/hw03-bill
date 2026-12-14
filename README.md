# hw03-bill

const billText = "87";
const friends = 4;
const wallet = 25;

// 1. billText-ის რიცხვად ქცევა
const bill = Number(billText);

// 2. ნაშთის პოვნა და თითოეული მეგობრის მთელი წილის დათვლა
const leftover = bill % friends;
const share = (bill - leftover) / friends; // მთელი წილი (21)
console.log("ნაშთი:", leftover);
console.log("თითოეულის წილი:", share);

// 3. მეგობრების რაოდენობის ლუწ-კენტობის შემოწმება (მხოლოდ === გამოყენებით)
const isEven = friends % 2 === 0;
console.log("მეგობრების რაოდენობა ლუწია:", isEven);
// 4. ორი პირობის გაერთიანება && ოპერატორით
const canPay = wallet >= share && bill > 0;
console.log("საკმარისი თანხაა და ანგარიში 0-ზე მეტია:", canPay);

// 5. Number("ten")-ის დაბეჭდვა და ახსნა
console.log(Number("ten")); 
/* კონსოლში გამოჩნდება NaN (Not-a-Number), რადგან ტექსტი "ten" 
 სიტყვიერი ჩანაწერია და JavaScript-ს არ შეუძლია მისი რიცხვად გარდაქმნა.*/

terminal
--------------------------------------
PS D:\LAMARA\10X\10xdav3> node bill.js
ნაშთი: 3
თითოეულის წილი: 21
მეგობრების რაოდენობა ლუწია: true
საკმარისი თანხაა და ანგარიში 0-ზე მეტია: true
NaN


