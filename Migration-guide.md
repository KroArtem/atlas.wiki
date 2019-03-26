HtmlElements2 was an intermediate release between old [HtmlElements](https://github.com/yandex-qatools/htmlelements) project and new [Atlas](https://github.com/qameta/atlas)

This guide can help those who switched to HtmlElements2 and now wants to use fresh and supported Atlas.

#### Changes:

0. Changes in dependencies.

Before:
```
<dependency>
    <groupId>io.qameta.htmlelements</groupId>
    <artifactId>htmlelements</artifactId>
    <version>${htmlelements}</version>
</dependency>
```

After:
```    
<dependency>
    <groupId>io.qameta.atlas</groupId>
    <artifactId>atlas-core</artifactId>
    <version>1.5.0</version>
</dependency>
<dependency>
    <groupId>io.qameta.atlas</groupId>
    <artifactId>atlas-webdriver</artifactId>
    <version>1.5.0</version>
</dependency>

```

1. No more `WebPageFactory`.

`WebPageFactory` was supposed to incapsulate params and properties (like polling interval and timeouts), contain listeners and implement PageFactory pattern.

`io.qameta.atlas.core.Atlas` provides more or less the same functionality. It's possible to create `Atlas` instance with appropriate listener. `Atlas` instance can be created with defined `Configuration` where you register `Context` and all extensions needed.

2. Changes in imports.

| Before | After |
| --- | --- |
| `import io.qameta.htmlelements.annotation.Description;` | `???` |
| `import io.qameta.htmlelements.annotation.FindBy;` | `import io.qameta.atlas.webdriver.extension.FindBy;` |
| `import io.qameta.htmlelements.annotation.Param;` timeoutInSeconds = 10, poolingInMillis = 1000 | `import io.qameta.atlas.webdriver.extension.Param;` timeout = 10, polling = 1000 |
| `import io.qameta.htmlelements.extension.Retry;` | `import io.qameta.atlas.core.api.Retry;` |
| `import io.qameta.htmlelements.element.ExtendedList;` | `import io.qameta.atlas.webdriver.ElementsCollection;` |
| `import io.qameta.htmlelements.WebPage;` | `import io.qameta.atlas.webdriver.WebPage;` |


3. No more `ExtendedWebElement`

`ExtendedWebElement` provided some additional methods for elements that eased work with these elements. `waitUntil()`, `should()` methods help to create chains without any `ExpectedCondition` wrappers.

It was possible to extend `ExtendedWebElement` and provide additional methods\extensions that are required for your project:
```
public interface YourExtendedWebElement<T> extends ExtendedWebElement<T> {

    @DoubleClickMethod
    void doubleClick();

    @RightClickMethod
    void rightClick();

    @MiddleClickMethod
    void middleClick();

    @SlowSendText
    void slowSendText(String inputText, int timeoutInMilliseconds);
```

@SlowSendText was an annotation where we implemented extension which was used to handle method with this annotation:

```
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@HandleWith(SlowSendText.Extension.class)
public @interface SlowSendText {

    class Extension implements MethodHandler {

        @Override
        public Object handle(Context context, Object proxy, Method method, Object[] args) throws Throwable {
            String inputText = (String) args[0];
            int timeout = (int) args[1];
            WebBlockMethodHandler handler = (WebBlockMethodHandler) Proxy.getInvocationHandler(proxy);
            WebElement webElement = (WebElement) handler.getUnwrappedObject();
            for(char c : inputText.toCharArray()) {
                webElement.sendKeys(String.valueOf(c));
                sleep(timeout);
            }
            return proxy;
        }
    }

}
```
Now you have to ... ???