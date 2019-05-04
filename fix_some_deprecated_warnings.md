## FindOrCreatePen
```
src/wxmedit/wxmedit.cpp:9602:80: warning: ‘wxPen* wxPenList::FindOrCreatePen(const wxColour&, int, int)’ is deprecated: use wxPENSTYLE_XXX constants [-Wdeprecated-declarations]
                 memdc.SetPen(*wxThePenList->FindOrCreatePen(bgcolor, 1, wxSOLID));
                                                                                ^
In file included from /usr/include/wx-3.1/wx/generic/statusbr.h:18:0,
                 from /usr/include/wx-3.1/wx/statusbr.h:244,
                 from /usr/include/wx-3.1/wx/frame.h:19,
                 from /usr/include/wx-3.1/wx/wx.h:42,
                 from src/wxmedit/wxmedit.h:28,
                 from src/wxmedit/wxmedit.cpp:10:
/usr/include/wx-3.1/wx/pen.h:107:12: note: declared here
     wxPen *FindOrCreatePen(const wxColour& colour, int width, int style)
            ^~~~~~~~~~~~~~~

```
根据提示，查看`/usr/include/wx-3.1/wx/pen.h`第 107 行

修改`src/wxmedit/wxmedit.cpp`第9602行， 将调用`FindOrCreatePen`的参数，由`wxSOLID`改为`wxPENSTYLE_SOLID`

## FindOrCreateFont
```
src/wxmedit/wxm_syntax.cpp:1218:24: warning: ‘wxFont* wxFontList::FindOrCreateFont(int, int, int, int, bool, const wxString&, wxFontEncoding)’ is deprecated: use wxFONT{FAMILY,STYLE,WEIGHT}_XXX constants [-Wdeprecated-declarations]
             nw_FontName);
                        ^
In file included from /usr/include/wx-3.1/wx/window.h:23:0,
                 from /usr/include/wx-3.1/wx/wx.h:38,
                 from src/wxmedit/wxm_lines.h:30,
                 from src/wxmedit/wxm_syntax.h:12,
                 from src/wxmedit/wxm_syntax.cpp:9:
/usr/include/wx-3.1/wx/font.h:554:13: note: declared here
     wxFont *FindOrCreateFont(int pointSize, int family, int style, int weight,
             ^~~~~~~~~~~~~~~~
```
与上面的步骤类似


## wxFont
```
src/wxm/utils.cpp:182:78: warning: ‘wxFont::wxFont(int, int, int, int, bool, const wxString&, wxFontEncoding)’ is deprecated: use wxFONT{FAMILY,STYLE,WEIGHT}_XXX constants [-Wdeprecated-declarations]
  win->SetFont(wxFont(fontsize, wxDEFAULT, wxNORMAL, wxNORMAL, false, fontname));
                                                                              ^
In file included from /usr/include/wx-3.1/wx/font.h:529:0,
                 from /usr/include/wx-3.1/wx/window.h:23,
                 from /usr/include/wx-3.1/wx/wx.h:38,
                 from src/wxm/../wxmedit/wxmedit.h:28,
                 from src/wxm/utils.cpp:14:
/usr/include/wx-3.1/wx/gtk/font.h:89:5: note: declared here
     wxFont(int size,
     ^~~~~~
```
根据代码中提示信息，将 `wxDEFAULT, wxNORMAL, wxNORMAL` 修改为 `wxFONTFAMILY_DEFAULT, wxFONTSTYLE_NORMAL, wxFONTWEIGHT_NORMAL`