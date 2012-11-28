The [DROID (Digital Record and Object Identification)](http://digital-preservation.github.com/droid/) tool reports formats that are maintained by [PRONOM](http://www.nationalarchives.gov.uk/aboutapps/pronom/), which reinvented a form of content negotiation that needs to be reverse engineered.

## Descriptions of file formats:

When the DROID output uses format identifier `263`, the page source of http://www.nationalarchives.gov.uk/pronom/fmt/263 contains the form data that can used to obtain XML or CSV descriptions of the format:

```
<form action=​"/​PRONOM/​Format/​proFormatDetailListAction.aspx" id=​"frmSaveAs" name=​"SaveAs" method=​"post">​
  <input type=​"hidden" id=​"hidSaveFormAction" name=​"strAction"       value>​
  <input type=​"hidden"                        name=​"strFileFormatID" value=​"1001">
​</form>​
```

The following curl command will retrieve an XML description of format `263`. The same can be done for CSV by changing the value of `strAction`. Unfortunately, the `strFileFormatID` does not match the format identifier, so we have to work through the HTML page to determine the command. The following command is one line; remove the `\`.

```
curl -F strAction='Save As XML' -F strFileFormatID=1001 \
http://www.nationalarchives.gov.uk/PRONOM/Format/proFormatDetailListAction.aspx
```


Using the same pattern as above, the following POST will obtain the description of format http://www.nationalarchives.gov.uk/pronom/fmt/17

```
curl -F strAction='Save As XML' -F strFileFormatID=616 \
http://www.nationalarchives.gov.uk/PRONOM/Format/proFormatDetailListAction.aspx
```