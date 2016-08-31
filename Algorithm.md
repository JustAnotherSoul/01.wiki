
% SM-2 Algorithm (SuperMemo v2)
 I(1) = 1
 I(2) = 6
 I(n) = I(n-1)*EF
 EF' = EF - 0.8 + 0.28*q - 0.02 * q * q
 Where q = 0 -> Incorrect response, No memory
 	q = 1 -> Incorrect response, Remembered
 	q = 2 -> Incorrect response, Correct response seemed easy to remember
 	q = 3 -> Correct, recalled with serious difficulty
 	q = 4 -> Correct, recalled with hesitation
 	q = 5 -> Perfect response
 If q < 3 reset I(n) to n = 1, and leave EF alone.

 Repeat any item where q  <  4 until q  =  4
 Record format: Key, Value, I(n), EF, Date 
 