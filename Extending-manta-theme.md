Although, Manta theme provide lots of customization options to its users. However, each user has different needs and to cater to those needs, we have made manta extremely flexible.

Manta theme is built with extensive use of *Hooks* and *Template parts*. The purpose of using them is simple, let the end user to modify a theme without actually editing the themes files (via child themes). With hooks and template parts, you can completely customize the theme to your liking or needs.

Hooks are a part of WordPress itself and are of two types:
* Actions : These are places in the code where a developer says: “I'm at this milestone if you want to do anything now's your chance”.
* Filters : These are where the developer says: “I've just calculated this thing if you want to do anything to this value now's your chance”.

In simple words, Actions hooks are like empty spaces provided at a particular location to place your code. For example, if we say a hook ‘X’ is fired before site footer, it means, hook ‘X’ is an empty space just before site footer. You can place your custom code there and that code will always execute just before site footer display.

Filter hooks on the other hand, gives power to change value of a variable. For example, we have a variable $my_name and its value is ‘Site Name’. Now, if we say a hook ‘Y’ filters value of $my_name, it means you can change value of $my_name from ‘Site Name’ to anything else without touching theme core codes using filter Y.

Hooks are very flexible and works without any overwriting, and all customizations are self-contained as a function or plugin. However, hooks are relatively difficult to understand and working with them is a bit difficult for novice users. There are higher chances of making mistakes and get frustrated.

Templates are what Manta uses to put the different parts of a page together. Each template part is a separate file contains mainly HTML markup and little bit of PHP. They are very easy and safe to use. You just have to copy a template file from parent theme to child theme and start making changes in them. It is best suited for a novice user. However, it is relatively less flexible and can work only if you are using a child theme.

Manta uses both hooks and template parts. Actually manta use template parts using hooks (manta use hooks to call/load template parts). This gives you the best of both worlds. 

Their are many added benefits of this method as well,
1. Use Action hooks to easily show, hide or move template part (HTML markup) within the page.
2. Use Action hooks to easily add content above or below any given template part (HTML markup).
3. Use template parts in child theme to override similar file in the parent theme.

We use hooks to load template parts or WordPress core functions for page markup. All template parts for displaying various sections of the page are available in /template-parts folder. Create a exactly similar empty folder structure for template parts in your child theme, copy and paste any file that you want to change in appropriate folder. Any file in your child theme folder will override similar file in parent theme.

All hooked loading functions are available in /lib/classes/display.php. List of all available Action and filter hooks are as follows,