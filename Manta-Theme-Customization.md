All of the theme options for Manta Theme are built right into the native WordPress Theme Customizer. To start customizing the appearance and style of your site, navigate to **Appearance -> Customize**.

The Customizer options are shown side-by-side with a preview of your website, so you can test the effect of changes in real time. To make changes, all you have to do is select each of the available options and edit their settings.

Once you’ve made the changes you want, you must click the **Save & Publish** button. Until this is clicked, none of the changes are reflected in the live website. This means you can play to your heart’s content without your visitors seeing your experiments.

Following are theme customizer options,
1. Theme Specific options,
   1. Most of the theme specific options are available in a single "Theme Options" panel.
   2. Additionally theme also gives options to show/Hide site title and site description individually in Site Identity Panel.
   3. Theme specific options within 'Theme Panel' are divided into 6 logical sections, Colors, Typography, Layout, Dimensions, Blog and copyright.
2. Default WordPress options like Site logo, Header image, background image etc. are also supported by Manta.

### Colors

Manta theme provide options to customize colors of several theme components.
1. Background color: You can set custom background color that will typically display behind the content area of your site. Note: In some cases, the Background Color can be set here but it won't show on the site if a Background Image is also being used since the background color is located "behind" the background image.
2. Site Title color: This options will change color of Your site title.
3. Body text color: This option will change color of blog content, Header and footer menu items, Site description, Page Navigation etc.
4. Link color: Change color of links **except** Header & footer menus, site and post titles, pagination and navigation links.
5. Link Hover color: Change hover color of site links **except** Site and post title links.
6. Post title color: Change color of Post/Page titles (both linked and non linked)

### Typography

Options to change theme typography.
1. Body Font Family: Choose among 23 available Google fonts for body text font (everything except HTML heading i.e., H1, H2 etc.)
2. Heading Font Family: Change Google font family of HTML heading and site title(heading or not).
3. Mobile Base Font Size: Base font size is the font size of the main content text of your site. Size of all other site elements will change proportionately. This option will change font sizes for mobile and tablet screen size only (Screen size less than or equals to 1024px).
4. Desktop Base Font Size: This option will change font sizes for Desktop and Laptop screen size only (Screen size greater than 1024px).
5. Base Line Height: Line height is a very important part in theme typography, it is an important factor in maintaining site's vertical rhythm. You can change overall theme line height with this options. However, Line height of some of the components like, Blockquote etc. will remain unchanged with this option.

### Layout

Options to change theme layout.
1. Overall Site Layout: You can choose among full width and boxed layout for overall site.
2. Header Items Alignments: You can right, left or center align you header components like, Site branding (logo, title and description), Header menu and Header widgets. Center layout will vertically stack all items on one another. Default layout will be left aligned.
3. Main Menu Alignment: You can right, left or center align Main menu items with this option.
4. Footer items Alignment : You can right, left or center align you footer components like, Footer menu, Copyright text and Theme credit. Default layout will be center aligned. Copyright text and theme credit will always stacked on one another irrespective of option selected.
5. You can choose to make main menu sticky on scroll(Main menu will stick on upper edge of browser content area on scroll). By default main menu will be sticky on scroll.
6. Thumbnail Display Option: Various sites have different requirements for thumbnail layout display. With this option you can customize how featured images should be displayed on archive or index pages. You should use **Regenerate Thumbnails** WordPress plugin to properly resize all previously uploaded featured images(uploaded before Manta theme was active). All image sizes and displays are self explanatory, however, smaller thumbnails will become full width large thumbnails on mobile/Tablet screen sizes, ensure using larger (minimum 640px wide) images for smaller thumbnails, so that they look good on all screen sizes.
7. Global content Layout: Change overall content sidebar layout for your site.
   1. Available layout options will be as per active sidebar widget areas.
   2. If both primary and secondary sidebar are not active(do not have any widget to display), only two options i.e., Overall Content(No Sidebar) and Overall content Full width will be visible.
   3. If primary sidebar is active(have at least one widget assigned to it), Additional, Content-sidebar and Sidebar-Content option will become available.
   4. If both primary and secondary sidebars are active, then three additional options namely, Content-Sidebar-Sidebar, Sidebar-Sidebar-Content, Sidebar-Content-Sidebar will be available. *Note:* Both primary and secondary sidebar must be active in order to display secondary sidebar. Active secondary sidebar will not be visible if Primary sidebar is not active.
   5. If no options selected, default layout options are, "Full width (No sidebar)" if no sidebar is active. "Content-Sidebar" if Primary Sidebar is active. "Sidebar-Content-Sidebar" if both primary and secondary sidebar are active.
8. You can choose to have separate layouts for (index/archive/search) and Single posts and Single pages. To do this, click on **Different layout for posts/pages**. Immediately you will see two additional options to choose separate layout options for single post and page. By default they will be same as Global layout.
9. You can choose to have separate layouts for one individual post/page. On post edit screen, you will see layout options in right sidebar. Choose an appropriate layout. However, **Different layout for posts/pages** option must be checked. Otherwise global layout will be visible irrespective of option selected.

### Dimensions

Change Overall site width, primary sidebar and secondary width.
1. Site widths are only applicable for desktop/laptop screen sizes (Screen size greater than 1024px)
2. "Overall Site Width" option will change overall site width. **Note:** Overall site width will fallback to theme default site width if device screen size is less than chosen overall site width. Click on Reset icon to reset overall site width to theme default.
3. "Primary Sidebar Width" will change width of primary sidebar. Main content width will be automatically adjusted to accommodate changed primary sidebar width. Obviously, this option will only work if primary sidebar is active.
4. "Secondary Sidebar Width" will change width of secondary sidebar. Main content width will be automatically adjusted to accommodate changed secondary sidebar width. Obviously, this option will only work if secondary sidebar is active.

### Blog

Blog specific customization options,
1. You can switch between displaying post excerpt or full content on Home or Archive pages by choosing "Excerpt Or Full Content". **Note:** if you have used `<!--more-->` tag for individual post,
   1. Only excerpt up to 40 (or up to customized excerpt length) will be visible. 'Excerpt' customizer option will supersede `<!--more-->` tag.
   2.  `<!--more-->` tag will supersede 'Full Content' option. It means if 'Full Content' customizer option is selected and `<!--more-->` tag is used for individual post, excerpt up to `<!--more-->` tag will be shown.
   3. If there is no `<!--more-->` tag for a post, 'Full Content' or 'Excerpt' will be shown on home or archive page, based on customizer option selected.
2. With "Excerpt Length" customizer option, you can change number of words to be shown as post excerpt on home, archive or search pages. Obviously, this option will not work if "Full Content" option is selected.
3. Option "Change Excerpt Read More text" to customize read more text while displaying excerpts.
4. With "Display thumbnail image on single posts" option, you can chose to show or hide featured image on individual single posts and with "Full Content" display on home or archive pages.

### Copyright

Customize site specific Copyright text.
1. You can change Copyright text using this option. This option will not take HTML characters. To write '©' symbol just copy and paste this symbol in Copyright textbox.
2. You can right multiple lines or paragraphs in this text box.