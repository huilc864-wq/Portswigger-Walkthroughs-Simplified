# Cross-Site Scripting (XSS) – PortSwigger Solutions & Testing Reference

## 1. What is XSS?

Cross-Site Scripting (XSS) happens when an application allows untrusted input to become executable JavaScript in another user's browser.

**Simple example:**

```html
<script>alert(1)</script>
```

If the browser executes this JavaScript, the page has an XSS vulnerability.

### Three main types

| Type | Simple explanation |
|---|---|
| Reflected XSS | Input comes from the current request and appears in the immediate response. |
| Stored XSS | Input is saved by the application and displayed later. |
| DOM-based XSS | Client-side JavaScript processes untrusted input through an unsafe DOM operation. |

---

## 2. Important XSS Sources and Sinks

XSS usually follows this pattern:

**Source → Processing → Sink → JavaScript execution**

### Sources: Where does the input come from?

Common sources include:

- `location.search` – URL query parameters.
- `location.hash` – URL fragment after `#`.
- `document.referrer` – Previous page's URL.
- `window.name` – Browser window name.
- `postMessage` data – Messages received from another window.
- Search fields.
- Comment and message fields.
- User profile information.

### Sinks: Where does the input go?

| Sink | What it does |
|---|---|
| `innerHTML` | Parses input as HTML and inserts it into an element. |
| `outerHTML` | Replaces an element with parsed HTML. |
| `document.write()` | Writes HTML into the document. |
| `eval()` | Executes a string as JavaScript. |
| `setTimeout()` | Can execute a string as JavaScript. |
| `setInterval()` | Can execute a string as JavaScript. |
| `element.href` | Sets a link destination. |
| `element.src` | Sets a resource URL. |
| `setAttribute()` | Sets an HTML attribute. |
| jQuery `$()` | Can interpret input as a selector or HTML, depending on usage. |

**Important:** Not every use of these methods creates XSS. The vulnerability depends on whether an attacker controls the input and whether the application handles it safely.

### Important `innerHTML` note

This usually does not execute:

```html
<script>alert(1)</script>
```

However, an HTML element with an event handler can execute:

```html
<img src=x onerror=alert(1)>
```

Why?

1. `innerHTML` parses the input as HTML.
2. The browser creates an image element.
3. The image fails to load.
4. The `onerror` event runs.

---

## 3. Before Testing: Understand the HTML Context

Never choose a payload before understanding where your input appears.

For example:

**HTML body:**

```html
<h1>USER_INPUT</h1>
```

**HTML attribute:**

```html
<input value="USER_INPUT">
```

**JavaScript string:**

```javascript
var search = 'USER_INPUT';
```

**JavaScript URL:**

```html
<a href="USER_INPUT">Click</a>
```

These are different contexts. A payload that works in one may fail in another.

---

# 4. Apprentice Labs

Start here. These labs teach the basic XSS contexts.

## LAB 01 – Reflected XSS into HTML context with nothing encoded

**Concept:** Basic reflected XSS.

**Where:** Search parameter.

**Payload:**

```html
<script>alert(1)</script>
```

**Explanation:**

1. Enter the payload into the search field.
2. The application reflects the search input into the HTML response.
3. The browser interprets the injected script.
4. JavaScript executes.

**Remember:** This is the simplest HTML-body context.

---

## LAB 02 – Stored XSS into HTML context with nothing encoded

**Concept:** Stored XSS.

**Where:** Blog comment form.

**Payload:**

```html
<script>alert(1)</script>
```

**Explanation:**

1. Submit the payload as a comment.
2. The application stores the comment.
3. Open the blog post again.
4. The application displays the stored comment.
5. The browser executes the injected script.

**Difference from reflected XSS:**

- Reflected: Input comes from the current request.
- Stored: Input is saved and displayed later.

---

## LAB 03 – DOM XSS in document.write sink using source location.search

**Concept:** DOM-based XSS using `document.write()`.

**Source:** `location.search`

**Sink:** `document.write()`

**Payload:**

```html
<img src=x onerror=alert(1)>
```

**Explanation:**

1. The application reads a value from the URL.
2. JavaScript passes that value to `document.write()`.
3. The browser interprets the value as HTML.
4. The image fails to load.
5. Its event handler executes.

**Important:** The vulnerability exists in client-side JavaScript.

---

## LAB 04 – DOM XSS in innerHTML sink using source location.search

**Concept:** DOM-based XSS using `innerHTML`.

**Source:** `location.search`

**Sink:** `innerHTML`

**Payload:**

```html
<img src=x onerror=alert(1)>
```

**Explanation:**

1. The application reads the search parameter.
2. JavaScript inserts it into an element using `innerHTML`.
3. The browser creates the image element.
4. The image fails to load.
5. The event handler executes.

**Remember:** `innerHTML` parses HTML, but inserted script elements generally do not execute.

---

## LAB 05 – DOM XSS in jQuery anchor href attribute sink using location.search source

**Concept:** DOM-based XSS involving jQuery and an anchor's `href`.

**Important terms:**

- Source: URL input.
- Sink: Anchor `href`.
- Dangerous URL scheme: `javascript:`.

**Basic concept:**

An application takes an untrusted URL value and assigns it to a link.

If the application does not validate the destination correctly, an unsafe JavaScript URL may be accepted.

**Remember:** Assigning a URL to `href` is not automatically vulnerable. The browser's handling of the URL and the application's validation matter.

---

## LAB 06 – DOM XSS in jQuery selector sink using a hashchange event

**Concept:** DOM-based XSS involving jQuery selectors.

**Source:** `location.hash`

**Important terms:**

- URL fragment: The part after `#`.
- `hashchange`: Event triggered when the URL fragment changes.
- jQuery selector: Used to select HTML elements.

**Explanation:**

1. The application reads the URL fragment.
2. It processes the value when the hash changes.
3. The value is passed into a jQuery selector.
4. Unsafe handling can cause HTML interpretation.

**Remember:** A URL fragment is not automatically dangerous. The important part is how JavaScript processes it.

---

# 5. Practitioner Labs

These labs teach context breakout, filtering, JavaScript strings, and framework-related XSS.

## LAB 07 – Reflected XSS into attribute with angle brackets HTML-encoded

**Concept:** Attribute breakout.

**Example HTML context:**

```html
<input value="USER_INPUT">
```

**Payload:**

```html
" autofocus onfocus=alert(1) x="
```

**Explanation:**

1. The first `"` closes the existing attribute value.
2. `autofocus` attempts to focus the input automatically.
3. `onfocus` defines JavaScript to run when the input receives focus.
4. `x="` helps repair the remaining HTML.

**Important:** Angle brackets are encoded, so injecting a new HTML tag is not necessary.

---

## LAB 08 – Stored XSS into anchor href attribute with double quotes HTML-encoded

**Concept:** Stored XSS inside an `href` attribute.

**Important idea:**

An anchor element can contain a JavaScript URL:

```html
<a href="javascript:alert(1)">Click</a>
```

**Explanation:**

1. The application stores user-controlled input.
2. The input is later placed inside an anchor's `href`.
3. If the application does not safely validate the URL scheme, the link can become dangerous.
4. The JavaScript runs when the link is activated.

---

## LAB 09 – Reflected XSS into a JavaScript string with single quote and backslash escaped

**Concept:** Breaking out of a JavaScript string.

**Example context:**

```javascript
var search = 'USER_INPUT';
```

**Basic payload:**

```javascript
'-alert(1)-'
```

**Explanation:**

1. The first `'` attempts to close the existing string.
2. `alert(1)` executes as JavaScript.
3. The remaining characters help preserve valid JavaScript syntax.

**Important:** This example demonstrates the basic idea. If the application escapes quotes or backslashes, the exact behavior changes.

---

## LAB 10 – Reflected XSS into a JavaScript string with angle brackets HTML encoded

**Concept:** JavaScript string breakout.

**Example context:**

```javascript
var search = 'USER_INPUT';
```

**Important idea:**

Even if HTML tags are encoded, JavaScript string injection may still be possible.

**Explanation:**

1. Identify the JavaScript string containing your input.
2. Check which quotation marks are used.
3. Determine how the application escapes special characters.
4. Check whether the resulting JavaScript remains executable.

**Remember:** HTML encoding does not automatically make JavaScript strings safe.

---

## LAB 11 – Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

**Concept:** Multiple layers of encoding and escaping.

**Important terms:**

- HTML encoding
- JavaScript escaping
- String termination
- Backslash handling

**Explanation:**

The application attempts to protect the JavaScript string by escaping special characters.

However, you must understand how the browser processes the final response, not just what the original request contained.

**Remember:** Inspect the final HTML and JavaScript response in Burp.

---

## LAB 12 – Reflected XSS in a JavaScript URL with some characters blocked

**Concept:** JavaScript URL context.

**Example:**

```html
<a href="javascript:alert(1)">Click</a>
```

**Explanation:**

1. The application places user-controlled input inside `href`.
2. The browser interprets the URL scheme.
3. If an unsafe `javascript:` URL is accepted, JavaScript can execute when the link is activated.

**Important:** This is different from injecting a script tag into the HTML body.

---

## LAB 13 – Reflected XSS in a JavaScript URL with double quotes and backslash escaped

**Concept:** JavaScript URL context with character restrictions.

**Explanation:**

1. Identify the URL attribute.
2. Determine which characters are escaped.
3. Inspect the final attribute value.
4. Understand how the browser interprets the resulting URL.

**Remember:** Do not assume that a blocked character makes the entire context safe.

---

## LAB 14 – Reflected XSS into HTML context with most tags and attributes blocked

**Concept:** Filter and WAF bypass.

**Important tools:**

- Burp Repeater
- Burp Intruder
- PortSwigger XSS Cheat Sheet

**Explanation:**

1. Start with a harmless test value.
2. Check how the application handles HTML tags.
3. Determine which tags and attributes are accepted.
4. Compare successful and unsuccessful responses.
5. Confirm execution in the lab browser.

**Remember:** A blocked payload does not automatically mean that the underlying input is safe.

---

## LAB 15 – Reflected XSS into HTML context with all tags blocked except custom ones

**Concept:** Custom HTML elements and event handlers.

**Important idea:**

A browser can recognize custom HTML elements.

A custom element can have an event handler, and the event can execute when its conditions are met.

**Key concepts:**

- Custom HTML tags
- Event handlers
- `onfocus`
- `tabindex`
- URL fragments

**Remember:** This lab demonstrates that blocking standard HTML tags is not a complete XSS defense.

---

## LAB 16 – Stored XSS into onclick event handler with angle brackets and double quotes HTML-encoded and single quotes escaped

**Concept:** JavaScript inside an HTML event-handler attribute.

**Example context:**

```html
<button onclick="var name='USER_INPUT'">Click</button>
```

**Explanation:**

1. The application stores user input.
2. The input is later placed inside an event-handler attribute.
3. The browser processes the HTML attribute.
4. JavaScript processes the code inside the attribute.
5. Unsafe escaping can allow the JavaScript context to be broken.

**Important:** HTML attribute encoding and JavaScript string escaping are separate requirements.

---

# 6. Additional DOM and Framework Concepts

These are useful topics to study after the main Apprentice and Practitioner labs.

## AngularJS / Client-side template injection

**Important concept:** AngularJS expressions.

Example expression:

```javascript
{{ 7 * 7 }}
```

If the page evaluates the expression and displays `49`, the framework is processing user-controlled template syntax.

**What to learn:**

- `ng-app`
- AngularJS expressions
- Client-side template injection
- AngularJS sandbox
- Difference between template injection and ordinary HTML injection

**Important:** Not every AngularJS expression injection automatically leads to XSS.

## JavaScript string context

Example:

```javascript
var search = 'USER_INPUT';
```

You must understand:

- Single-quoted strings.
- Double-quoted strings.
- Backticks and template literals.
- JavaScript escaping.
- HTML parsing versus JavaScript parsing.

Example of a template literal:

```javascript
var message = `Hello ${username}`;
```

The `${...}` section evaluates a JavaScript expression.

---

# 7. Important Payload Reference

These are basic proof-of-concept examples for understanding the different contexts in the Academy labs.

| Context | Example |
|---|---|
| HTML body | `<script>alert(1)</script>` |
| HTML body using an event | `<img src=x onerror=alert(1)>` |
| SVG event | `<svg onload=alert(1)>` |
| Attribute breakout | `" autofocus onfocus=alert(1) x="` |
| JavaScript string | `'-alert(1)-'` |
| JavaScript URL | `javascript:alert(1)` |
| DOM HTML insertion | `<img src=x onerror=alert(1)>` |

**Important:** These are examples, not universal payloads. Always identify the context first.

---

# 8. How to Test XSS Using Burp Suite

## Step 1 – Find input points

Look for:

- Search parameters.
- `returnPath`.
- URL fragments.
- Comment fields.
- Message fields.
- Profile information.
- Form inputs.

## Step 2 – Send the request to Repeater

1. Open Burp Proxy.
2. Find the request in HTTP history.
3. Right-click it.
4. Select **Send to Repeater**.

## Step 3 – Test reflection

Replace the input with a unique string:

```text
xsstest123
```

Send the request.

Search the response for:

```text
xsstest123
```

If it appears, inspect the surrounding HTML or JavaScript.

## Step 4 – Identify the context

Ask yourself:

1. Is the input between HTML tags?
2. Is it inside an HTML attribute?
3. Is it inside a JavaScript string?
4. Is it inside an `href` or `src`?
5. Is client-side JavaScript processing it?

## Step 5 – Inspect the sink

For DOM-based XSS:

1. Open the browser Developer Tools.
2. Inspect the relevant JavaScript.
3. Search for the input source.
4. Identify the sink receiving the input.
5. Determine whether the application safely handles it.

## Step 6 – Confirm execution

Use a harmless proof of concept such as:

```javascript
alert(1)
```

For certain Academy labs, `print()` is also accepted.

---

# 9. Common Mistakes

1. **Using the same payload everywhere**

   Different contexts require different approaches.

2. **Ignoring quotation marks**

   You must understand whether the input is inside single or double quotes.

3. **Confusing reflected XSS with DOM XSS**

   Reflected XSS is about how the server returns input. DOM XSS is about how client-side JavaScript processes input.

4. **Assuming `innerHTML` executes script tags**

   Inserted script elements generally do not execute through `innerHTML`.

5. **Ignoring JavaScript escaping**

   HTML encoding and JavaScript escaping are not interchangeable.

6. **Testing only the HTTP response**

   DOM-based XSS may happen after the browser executes JavaScript.

7. **Assuming every dangerous-looking sink is exploitable**

   The source, transformations, sink, and browser behavior all matter.

---

# 10. Beginner Testing Checklist

- [ ] Identify all input parameters.
- [ ] Test whether input is reflected.
- [ ] Inspect the response context.
- [ ] Identify HTML attributes.
- [ ] Identify JavaScript strings.
- [ ] Identify DOM sources.
- [ ] Identify DOM sinks.
- [ ] Check how special characters are encoded.
- [ ] Check whether event handlers are allowed.
- [ ] Confirm execution using a harmless proof of concept.
- [ ] Record the source, sink, context, and result.

---

# 11. Key Takeaways

1. XSS is about untrusted input becoming executable browser content.
2. Always identify the source and sink.
3. Reflected XSS comes from the current request.
4. Stored XSS comes from previously saved input.
5. DOM-based XSS happens through client-side JavaScript.
6. `innerHTML` and `document.write()` can interpret input as HTML.
7. `eval()` can execute input as JavaScript.
8. HTML attributes and JavaScript strings require different handling.
9. Encoding must match the output context.
10. A successful XSS test requires actual execution, not simply seeing your input in the response.

---

## Official PortSwigger References

- Cross-site scripting: https://portswigger.net/web-security/cross-site-scripting
- Reflected XSS: https://portswigger.net/web-security/cross-site-scripting/reflected
- Stored XSS: https://portswigger.net/web-security/cross-site-scripting/stored
- DOM-based XSS: https://portswigger.net/web-security/cross-site-scripting/dom-based
- XSS contexts: https://portswigger.net/web-security/cross-site-scripting/contexts
- XSS Cheat Sheet: https://portswigger.net/web-security/cross-site-scripting/cheat-sheet

**Recommended order:** Complete the basic reflected and stored labs first, then the `document.write()` and `innerHTML` DOM labs, followed by attribute and JavaScript-string contexts. Leave the filter-bypass and AngularJS topics until you understand the basics.
