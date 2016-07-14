                                    Archangel 2.4.3 Error Report Form

**Report ID:** Meow001

**Reporter Name:** Meowasaurus

**Date/Time:** 00:53 , 15/07-2016

**Error Severity:** Low to medium (?)

**What type of error occurred?:** Holy Priest Talent, Empowered Healing's binding heal 10% boost dosn't work. GH and Flash part works fine.


**What was the actual result vs. the expected result?:** I did the math;

_Formula:_ ('base healing' + 'HSE' * 'Cast_time_coefficient' + 'Empowered Healing' * 'HSE') * 'Spiritual healing talent'

_Actual:_ (1190 + 2466 * 1.5 / 3.5)*1.1 = 2435  (+/- 163 range)

_Expected:_ (1190 + 2466 * 1.5 / 3.5 + 0.1*2466)*1.1 = 2697  (+/- 163 range)

The 2471 is the one that matches with ingame testing.
http://i.imgur.com/VLWN9Wy.png