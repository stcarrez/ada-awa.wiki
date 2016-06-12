# Wiki module

## Introduction
The <b>Wikis</b> module provides a complete wiki system which allows users to create
their own wiki environment with their wiki pages.

## Events
The <tt>wikis</tt> exposes a number of events which are posted when some action
are performed at the service level.

### wiki-create-page
This event is posted when a new wiki page is created.

### wiki-create-content
This event is posted when a new wiki page content is created.  Each time a wiki page is
modified, a new wiki page content is created and this event is posted.


## Wiki Beans
Several bean types are provided to represent and manage the blogs and their posts.
The blog module registers the bean constructors when it is initialized.
To use them, one must declare a bean definition in the application XML configuration.

## Ada Beans
<table width="100%">
<tr>
<th width="30%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>wikiView</td>
<td>The wiki page with all its information to display it.</td>
</tr>
<tr>
<td>wikiImageInfo</td>
<td>The information about an image used by a wiki page.</td>
</tr>
<tr>
<td>wikiPageInfo</td>
<td>The wiki page information bean gives the various statistics and information about a wiki page.</td>
</tr>
<tr>
<td>wikiFormatList</td>
<td>A localized list of wiki page formats to be used for a f:selectItems</td>
</tr>
<tr>
<td>adminWiki</td>
<td>The list of wikis and pages that the current user can access and update.</td>
</tr>
<tr>
<td>adminWikiSpace</td>
<td>The wiki space bean to create and edit the wiki space configuration.</td>
</tr>
<tr>
<td>wikiPage</td>
<td>The wiki page bean gives the full content and information about a wiki page.</td>
</tr>
<tr>
<td>wikiList</td>
<td>The list of wiki pages.</td>
</tr>
<tr>
<td>wikiVersionList</td>
<td>The list of wiki page versions.</td>
</tr>
<tr>
<td>wikiTagSearch</td>
<td>The wiki tag search bean.</td>
</tr>
<tr>
<td>wikiTagCloud</td>
<td>The list of tags associated with a wiki page entities.</td>
</tr>
<tr>
<td>wikiTags</td>
<td>The wiki tag editor bean.</td>
</tr>
<tr>
<td>wikiPageStats</td>
<td>The counter statistics for a wiki page</td>
</tr>
</table><h3>Permissions</h3><table width="100%">
<tr>
<th width="20%" align="left">Name</th>
<th width="10%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>wiki-space-create</td>
<td>awa_workspace</td>
<td></td>
</tr>
<tr>
<td>wiki-space-update</td>
<td>awa_wiki_space</td>
<td>Grant the edit permission on the wiki space owner only</td>
</tr>
<tr>
<td>wiki-space-delete</td>
<td>awa_wiki_space</td>
<td>Grant the delete permission on the wiki space owner only</td>
</tr>
<tr>
<td>wiki-page-view</td>
<td>awa_wiki_space</td>
<td>Grant the view wiki page permission when the page is public
or when an ACL link exist betwen the user and the wiki space</td>
</tr>
<tr>
<td>wiki-page-create</td>
<td>awa_wiki_space</td>
<td>Grant the create wiki page permission when an ACL link exist betwen the user and the wiki space</td>
</tr>
<tr>
<td>wiki-page-update</td>
<td>awa_wiki_space</td>
<td></td>
</tr>
<tr>
<td>wiki-page-delete</td>
<td>awa_wiki_space</td>
<td></td>
</tr>
</table><h3>Configuration</h3><table width="100%">
<tr>
<th width="30%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>wikis.image_prefix</td>
<td>
The URL base prefix to be used for Wiki images.
</td>
</tr>
<tr>
<td></td>
<td><tt>#{contextPath}/wikis/images/</tt></td>
</tr>
<tr>
<td>wikis.page_prefix</td>
<td>
The URL base prefix to be used for Wiki pages.
</td>
</tr>
<tr>
<td></td>
<td><tt>#{contextPath}/wikis/view/</tt></td>
</tr>
</table>


## Queries
<h4>AWA.Wikis.Models.Wiki_View_Info</h4><p>The information about a wiki page.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the wiki page identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>name</td>
<td>the wiki page name.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>title</td>
<td>the wiki page title.</td>
</tr>
<tr>
<td></td>
<td>Boolean</td>
<td>is_public</td>
<td>whether the wiki is public.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>version</td>
<td>the last version.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>read_count</td>
<td>the number of times the page was displayed.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>date</td>
<td>the wiki page creation date.</td>
</tr>
<tr>
<td></td>
<td>AWA.Wikis.Models.Format_Type</td>
<td>format</td>
<td>the wiki page format.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>content</td>
<td>the wiki page content.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>save_comment</td>
<td>the wiki version comment.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>left_side</td>
<td>the wiki page left side panel.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>right_side</td>
<td>the wiki page right side panel.</td>
</tr>
<tr>
<td></td>
<td>AWA.Wikis.Models.Format_Type</td>
<td>side_format</td>
<td>the wiki side format.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author</td>
<td>the wiki page author.</td>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>acl_id</td>
<td>the acl Id if there is one.</td>
</tr>
</table>



<h4>AWA.Wikis.Models.Wiki_Page_Info</h4><p>The information about a wiki page.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the wiki page identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>name</td>
<td>the wiki page name.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>title</td>
<td>the wiki page title.</td>
</tr>
<tr>
<td></td>
<td>Boolean</td>
<td>is_public</td>
<td>whether the wiki is public.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>last_version</td>
<td>the last version.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>read_count</td>
<td>the read count.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the wiki creation date.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author</td>
<td>the wiki page author.</td>
</tr>
</table>



<h4>AWA.Wikis.Models.Wiki_Version_Info</h4><p>The information about a wiki page version.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the wiki page identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>comment</td>
<td>the wiki page version comment.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the wiki page creation date.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>page_version</td>
<td>the page version.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author</td>
<td>the wiki page author.</td>
</tr>
</table>



<h4>AWA.Wikis.Models.Wiki_Info</h4><p>The list of wikis.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the wiki space identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>name</td>
<td>the wiki name.</td>
</tr>
<tr>
<td></td>
<td>Boolean</td>
<td>is_public</td>
<td>whether the wiki is public.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the wiki creation date.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>page_count</td>
<td>the number of pages in the wiki.</td>
</tr>
</table>




## Model
![](images/awa_wikis_model.png)


----
[Generated by Dynamo](https://github.com/stcarrez/dynamo) from *awa-wikis.ads*
