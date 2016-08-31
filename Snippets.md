 Snippet of code to get DAY, MONTH, YEAR out of timestamp:
 get_time(X), stamp_date_time(X, date(A,B,C, _,_,_,_,_,_), local).
 A is Year
 B is Month
 C is Day

 Need some means to add days and such to this. Could just add 24 hours worth of seconds to time.
 Yup: D,E,F contain the year, month, and day respectively that we want, piping that back in results in X3 binding to the timestamp in seconds we want.
 get_time(X), X2 is X+(2*86400), stamp_date_time(X, date(A,B,C, _,_,_,_,_,_), local), stamp_date_time(X2, date(D,E,F, _,_,_,_,_,_), local),
 date_time_stamp(date(D,E,F,0,0,0,_,_,_), X3)
