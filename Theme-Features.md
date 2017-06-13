In addition to basic theme features, Manta also provides a few additional features to the theme. These additional features help enhance user experience and improve website effectiveness.

1. Presently there are three theme specific features available,
   1. Featured Posts: This feature enable to display your featured posts in a unique way. To make a post 'Featured', you just have to set that post as 'Sticky Posts' from post edit screen. Featured posts will be displayed on home page on top of main content area. You can display up to 3 featured posts using this feature.  
   2. SVG font icons: Font icons are required feature these days. They provide symbolic representation for web content. Manta Theme uses SVG font icons. SVG icons are more reliable, accessibility compliant, better display and font loading uses minimum resource. However, their are only few icons we use in Manta theme to make theme load faster.
   3. Schema Markup: This script put general schema markup in page/post’s HTML code. Schema markup is code (semantic vocabulary) that you put on your website to help the search engines return more informative results for users.
2. These features are enabled by default and work seamlessly with core theme as integral part of it. However, due to any particular reason if you do not wish to use all or any of the features (for example, you want to use FontAwsome in place of SVG icons used), you can simply deactivate them using following code at the end of your child theme's function.php file.
```
function manta_remove_support() {

/*
Delete any feature(s) name from below line that you do not want to use.
i.e., To remove 'schema' feature,  use 'return array( 'featured', 'fonticons' );'
*/
return array( 'schema', 'featured', 'fonticons' );
}
add_filter( 'manta_theme_support', 'manta_remove_support' );
```