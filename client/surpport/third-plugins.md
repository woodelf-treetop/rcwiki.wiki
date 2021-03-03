## 第三方插件

### 插件修改记录：
#### NGUI
> 1. [UILabel增加keepCharCount属性](#NGUI_UILabel)

### 插件详细：
#### NGUI
<span id="NGUI_UILabel">1. UILabel增加keepCharCount属性</span>
> 控制UILable按照字符换行(**true**)或者单词换行(**false,默认值**);
>
>**UILabel.cs**
>```csharp
>[HideInInspector] [SerializeField] bool mKeepCharCount = false;
>public bool keepCharCount {
>	get { return mKeepCharCount; }
>	set {
>		mKeepCharCount = value;
>		MarkAsChanged();
>		ProcessAndRequest();
>		if (onTextChanged != null) onTextChanged();
>		if (autoResizeBoxCollider) ResizeCollider();
>	}
>}
>void ProcessText (bool legacyMode, bool full)
>{
>//...
>	// Wrap the text
>	bool fits = NGUIText.WrapText(mText, out mProcessedText, keepCharCount);
>//...
>}
>```
>**UILabelInspector.cs**
>```csharp
>protected override bool ShouldDrawProperties()
>{
>//...
>	sp = NGUIEditorTools.DrawProperty("KeepCharCount", serializedObject, "mKeepCharCount",GUILayout.Width(100f));
>//...
>}
>```

