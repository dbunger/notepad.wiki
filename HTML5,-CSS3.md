- https://pragprog.com/titles/bhh52e/source_code
- Images with IE8, re-download after 30d, https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/

===

- https://github.com/afarkas/html5shiv, get some HTML5 in pre-IE9
- CSS clear, https://developer.mozilla.org/en-US/docs/Web/CSS/clear, exclude element from floating, continue below

===

- https://modernizr.com, yep/nope
- autofocus input type attribute
- placeholder attribute
- autocomplete="off" for passwords
- pattern="...some regex..." with title="explaining the regex"
- styling with ":valid" ":invalid" pseudo classes
- fallback for non-5 browsers: https://github.com/hyperform/hyperform
```
     test: Modernizr.pattern && Modernizr.required,
```
- CSS3 selectors, hierarchy, select by attribute, pseudoclass
```
     li​ > ​span​​[contenteditable]​:hover, 
```
- select closest, store ajax url in custom data attribute
```
     var​ resourceURL = $(this).closest(​"ul"​).attr(​"data-url"​);
```
- nice
```
     $(​"#edit_profile_link"​).hide();
     ​var​ status = $(​"#status"​);​
     $(​"span[contenteditable]"​).blur(​function​(){
​       ​var​ field = $(this).attr(​"id"​);​
       ​var​ value = $(this).text();

​   ​    ​var​ resourceURL = $(this).closest(​"ul"​).attr(​"data-url"​);​

   ​    $.ajax({​
         url: resourceURL,​
         dataType: ​"json"​,​
         method: ​"PUT"​,​
         data: field + ​"="​ + value,​
         success: ​function​(data){
​           status.html(​"The record was saved."​);​
         },
         error: ​function​(data){​
           status.html(​"The record failed to save."​);​
         }
​       });​
    });​
```