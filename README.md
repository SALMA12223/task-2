# task-2
const myName = "salma";
let age = 19;
const city = "alex";
let favfood = "banny";
const birthdate = "2007-09-06";
let score = 0;
let nickname = "nabicro";
let Student = true;
const idStudent = 2520475;
const country = "Egypt";

console.log(myName);
console.log(age);
console.log(city);
console.log(favfood);
console.log(birthdate);
console.log(score);
console.log(nickname);
console.log(Student);
console.log(idStudent);
console.log(country);

/*
  مقارنة بين var و let و const:

  1. إعادة التعيين (Reassignment):
     - var: نقدر نعدل على قيمتها عادي بعد التعريف.
     - let: نقدر نعدل على قيمتها عادي بعد التعريف (الملاحظة: في كلامك قلتي إن let ما ينفعش تتغير، لكن في الحقيقة let بتتقبل التعديل عادي، واللي مش بيقبل التعديل بعد التعريف هو const وبيطلع TypeError).
     - const: ما ينفعش أغير قيمتها بعد التعريف وهيديني error.

  2. إعادة التعريف (Redeclar):
     - var: ينفع أعدل عليها وينفع أعرف نفس الاسم تاني.
     - let و const: هيديني خطأ نحوي (SyntaxError) لو حاولت أعرف نفس الاسم تاني.

  3. الوصول قبل التعريف (Access before declare):
     - var: بيديني undefined.
     - let و const: بيديني error (ReferenceError).

  4. الإضافة للـ window:
     - var: بينفع يتضاف عادي على الـ window.
     - let و const: ما ينفعش يتضافوا على الـ window.
*/
