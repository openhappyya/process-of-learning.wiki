用Date对象可以获取当前日期和时间，用toString()的方法就可以了，可以一直刷新当前时间

使用SimpleDateFormat格式化日期：SimpleDateFormat ft = 
   new SimpleDateFormat ("yyyy-MM-dd HH:mm:ss");
   out.print( "<h2 align=\"center\">" + ft.format(dNow) + "</h2>");