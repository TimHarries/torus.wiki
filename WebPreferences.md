%META:TOPICINFO{author="JohnRowe" date="1214926354" format="1.1"
reprev="1.13" version="1.13"}%

# %WEB% Web Preferences

The following settings are ***web preferences*** of the
[](%WEB%.%HOMETOPIC%) web. These preferences overwrite the ***site-level
preferences*** in
[%TWIKIWEB%.%WIKIPREFSTOPIC%](%TWIKIWEB%.%WIKIPREFSTOPIC%) and
[%LOCALSITEPREFS%](%LOCALSITEPREFS%), and can be overwritten by ***user
preferences*** (your personal topic, eg: .TWikiGuest in the
[](%MAINWEB%.%HOMETOPIC%) web).

## Web Preferences Settings

These settings override the defaults for this web only. See [full list
of defaults with
explanation](%TWIKIWEB%.TWikiPreferences#DefaultWebPreferences). Many of
the settings below are commented out. Remove the \# sign to enable a
local customisation.

  - List of topics of the %WEB% web:
      - \#Set WEBTOPICLIST = 

\<div style='background-color: %WEBBGCOLOR%;float: right'\>
 %WEBBGCOLOR%  \</div\>

  - Web-specific background color: (Pick a lighter one of the
    .StandardColors).
      - Set WEBBGCOLOR = \#6699cc
      - ***Note:*** This setting is automatically configured when you
        create a web

<!-- end list -->

  - Image, URL and alternate tooltip text of web's logo.  
    ***Note:*** Don't add your own local logos to the .TWikiLogos topic;
    create your own logos topic instead.
      - \#Set WEBLOGOIMG = 
      - \#Set WEBLOGOURL = 
      - \#Set WEBLOGOALT = 

<!-- end list -->

  - List this web in the .SiteMap. If you want the web listed, then set
    SITEMAPLIST to `on`, do not set NOSEARCHALL, and add the "what" and
    "use to..." description for the site map. Use links that include the
    name of the web, i.e. %WEB%.Topic links.  
    ***Note:*** Unlike other variables, the setting of SITEMAPLIST is
    **not** inherited from parent webs. It has to be set in **every**
    web that is to be listed in the .SiteMap  
      - Set SITEMAPLIST = on
      - Set SITEMAPWHAT = Torus stuff
      - Set SITEMAPUSETO = ...collaborate on Torus
      - ***Note:*** Above settings are automatically configured when you
        create a web

<!-- end list -->

  - Exclude web from a `web="all"` search: (Set to `on` for hidden
    webs).
      - Set NOSEARCHALL =
      - ***Note:*** This setting is automatically configured when you
        create a web

<!-- end list -->

  - Prevent automatic linking of [WikiWords](%TWIKIWEB%.WikiWords) and
    acronyms (if set to `on`); link WikiWords (if empty); can be
    overwritten by web preferences:
      - \#Set NOAUTOLINK = 
      - ***Note:*** You can still use the `[<nop>[...][...]]` syntax to
        link topics if you disabled WikiWord linking. The `<noautolink>
        ... </noautolink>` syntax can be used to prevents links within a
        block of text.

<!-- end list -->

  - Default template for **new topics** for this web:
      - WebTopicEditTemplate: Default template for new topics in this
        web. (Site-level is used if topic does not
        exist)
      - [%TWIKIWEB%.WebTopicEditTemplate](%TWIKIWEB%.WebTopicEditTemplate):
        Site-level default topic template

<!-- end list -->

  - Comma separated list of **forms** that can be attached to topics in
    this web. See .TWikiForms for more information.
      - Set WEBFORMS =

<!-- end list -->

  - Users or groups who ***are not*** / ***are*** allowed to ***view***
    / ***change*** / ***rename*** topics in the %WEB% web: (See
    .TWikiAccessControl). Remove the \# to enable any of these settings.
    Remember that an empty setting is a valid setting; setting
    DENYWEBVIEW to nothing means that anyone can view the web.
      - \#Set DENYWEBVIEW =
      - Set ALLOWWEBVIEW = .TWikiAdminGroup, .TorusGroup
      - \#Set DENYWEBCHANGE =
      - Set ALLOWWEBCHANGE = .TWikiAdminGroup, .TorusGroup
      - \#Set DENYWEBRENAME =
      - Set ALLOWWEBRENAME = .TWikiAdminGroup

<!-- end list -->

  - Users or groups allowed to change or rename this %TOPIC% topic:
    (e.g., .TWikiAdminGroup)
      - Set ALLOWTOPICCHANGE = .TWikiAdminGroup
      - Set ALLOWTOPICRENAME = .TWikiAdminGroup

<!-- end list -->

  - Web preferences that are **not** allowed to be overridden by user or
    topic preferences:
      - Set FINALPREFERENCES = NOSEARCHALL, ATTACHFILESIZELIMIT,
        WIKIWEBMASTER, WEBCOPYRIGHT, WEBTOPICLIST, DENYWEBVIEW,
        ALLOWWEBVIEW, DENYWEBCHANGE, ALLOWWEBCHANGE, DENYWEBRENAME,
        ALLOWWEBRENAME

%TWIKIWEB%.WebPreferencesHelp

%META:FILEATTACHMENT{name="logo.gif" attr="" autoattached="1" comment=""
date="1214925720" path="logo.gif" size="2545" user="UnknownUser"
version=""}% %META:FILEATTACHMENT{name="favicon.ico" attr=""
autoattached="1" comment="" date="1214925720" path="favicon.ico"
size="1406" user="UnknownUser" version=""}%
