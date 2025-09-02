Here is a list of shortcodes available in the hugo theme.  
Note that blocks with `{{<name>}}` render with plain text while `{{%name%}}` render in markdown. For more information, check the [Hugo documentation](https://gohugo.io/content-management/shortcodes/#notation)
## Rawhtml
Render HTML withing markdown
```html
{{<rawhtml>}}
	<p> Your html code here! <p>
{{</rawhtml>}}
```
## Notes
Exactly like GitHub's [Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)
> [!NOTE]
> ```html
> {{% note %}}  
> Your text  
> {{% /note %}}
> ```
Same for every other type of alert
## Spoiler
```html
{{% spoiler "This text will be in the summary html-tag" %}}
This text will be in the detail html-tag
{{% /spoiler %}}
```
## Youtube-Embed
A cookie compliant youtube embed
```html
{{<youtube-embed "BL8uRJYDmMQ">}}
```
## Discord-Invite
A discord style invite without guild data:
```html
{{<discordinvite "jGhNxpd">}}
```
To load the data, a load-discordinvite button has to be present on the site as well:
```html
{{<load-discordinvite>}}
```