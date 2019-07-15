First, create an `ArrayList` of special days that you would like to highlight:  
`ArrayList<SpecialDayOfWeek> specialDayOfWeeks = new ArrayList<>();`  

Next, create an ArrayList of Integer objects that defines which day you would like to highlight, the integers must be from the Calendar static constants(eg. `Calendar.THURSDAY`, `Calendar.SATURDAY`):  
```
//First set of special days
ArrayList<Integer> specialDays = new ArrayList<>();
specialDays.add(Calendar.THURSDAY);  
specialDays.add(Calendar.TUESDAY);  

//Second set of special days
ArrayList<Integer> specialDays2 = new ArrayList<>();  
specialDays2.add(Calendar.SATURDAY);  
specialDays2.add(Calendar.SUNDAY);
```

Then, add these create a SpecialDayOfWeek object and add it to the list at step 1:    
```
specialDayOfWeeks.add(new SpecialDayOfWeek(specialDays, R.color.orange, true));
specialDayOfWeeks.add(new SpecialDayOfWeek(specialDays2, R.color.red, true));
```
In this example, the first set of special blue will be passed in with my orange color resource id, and the second set is passed in with my red color resource id. The final `highlightDays` boolean will indicate whether to highlight the date of the day also, otherwise if false, it will only highlight the "THU" and "TUE" words on top of the calendar.