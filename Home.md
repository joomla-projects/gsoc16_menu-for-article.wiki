# Introduction
In Joomla 1.0 it was possible in the administrator back-end to create a menu link to an article from within the article edit view. But Joomla 3.x lack with this feature. Content-Createmenulink plugin recreates the old memories of creating menu item directly from the component view.

This documentation explains how this plugin improves the menu item workflow that differs from old menu item workflow. Separate instruction are also pointed out for admin or developer to enable and make there components compatible with the plugin.

# Old vs New workflow
### Old workflow(For com_content component)
1. Navigate to Content > Articles.

2. Create a new article.

3. Navigate to Menus > Some Menu.

4. Create a new menu item. 
     * Choose a menu item type (Single Article) in the pop-up
     * Choose an article to link to (the article you just created)

5. Save the menu item

### New workflow using Content-Createmenulink plugin(For com_content component)
1. Navigate to Extensions > Plugin.

2. Enable Content-Createmenulink plugin if it is disabled.

3. Navigate to Content > 
        
