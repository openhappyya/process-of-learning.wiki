方法一：使用response对象的sendRedirect()方法
public void response.sendRedirect(String location)
throws IOException 

方法二：
   String site = new String("http://www.runoob.com");
   response.setStatus(response.SC_MOVED_TEMPORARILY);
   response.setHeader("Location", site); 