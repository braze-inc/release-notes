<div id='api_qzqsldebrfbr' class='api_div' data-search-keywords='send transactional emails using api-triggered delivery dispatch_id status metadata external_send_id campaign_api_id received_at enqueued_at executed_at sent_at processed_at delivered_at bounced_at aborted_at reason'>
<h1 id="send-transactional-emails-using-api-triggered-delivery">Send transactional emails using API-triggered delivery</h1>
<div class="api_type"><div class="method post ">post</div>
<p>/transactional/v1/campaigns/{campaign_id}/send</p>
</div>

<blockquote>
  <p>Use this endpoint to send immediate, one-off transactional messages to a designated user.</p>
</blockquote>

<p>This endpoint is used alongside the creation of a Braze <a href="/docs/api/api_campaigns/transactional_campaigns">Transactional Email campaign</a> and corresponding campaign ID.</p>

<p><strong>Important:</strong></p>

<p>Transactional Email is currently available as part of select Braze packages. Contact your Braze customer success manager for more details.</p>

<p>Similar to the <a href="/docs/api/endpoints/messaging/send_messages/post_send_triggered_campaigns">Send triggered campaign endpoint</a>, this campaign type allows you to house message content inside of the Braze dashboard while dictating when and to whom a message is sent via your API. Unlike the Send triggered campaign endpoint, which accepts an audience or segment to send messages to, a request to this endpoint must specify a single user either by <code class="language-plaintext highlighter-rouge">external_user_id</code> or <code class="language-plaintext highlighter-rouge">user_alias</code>, as this campaign type is purpose-built for 1:1 messaging of alerts like order confirmations or password resets.</p>

<p>Don’t send transactional email campaigns through <a href="/docs/api/endpoints/messaging/send_messages/post_send_triggered_campaigns"><code class="language-plaintext highlighter-rouge">/campaigns/trigger/send</code></a> or <a href="/docs/api/endpoints/messaging/schedule_messages/post_schedule_triggered_campaigns"><code class="language-plaintext highlighter-rouge">/campaigns/trigger/schedule/create</code></a>. Those endpoints return a <code class="language-plaintext highlighter-rouge">400</code> error for transactional email campaign IDs.</p>

<p><a href="https://documenter.getpostman.com/view/4689407/SVYrsdsG?version=latest#cec874e1-fa51-42a6-9a8d-7fc57d6a63bc">View in Postman</a></p>

<div class="api-reference light-mode" id="endpoint-reference">
  <div id="scalar-messaging_send_messages_post_send_transactional_message"></div>
</div>

<script>
  (function () {
    // Update the integrity hash whenever the pinned version changes.
    var scalarSrc = "https://cdn.jsdelivr.net/npm/@scalar/api-reference@1.76.2/dist/browser/standalone.js";
    var scalarIntegrity = "sha384-mCh2A/B6vkfhiHyzwBZm7lbFmEK5fE/96Kbtk+RH1zei1P/XEt0I2MCiG6WfZdor";
    var specUrl = "/docs/assets/api/openapi/messaging_send_messages_post_send_transactional_message.yaml";
    var baseUrl = "/docs";
    var mountSelector = "#" + "scalar-messaging_send_messages_post_send_transactional_message";

    // Scalar renders tooltips in its own containers at the end of <body>.
    var brandVariables = [
      ".api-reference.light-mode, .api-reference .light-mode, body > .scalar-app {",
      "  --scalar-color-accent: #801ed7;",
      "  --scalar-color-1: #212123;",
      "  --scalar-color-2: #475467;",
      "  --scalar-border-color: #dddde2;",
      "  --scalar-font: \"Aribau Grotesk API Reference\", \"Aribau Grotesk Regular Fallback\", Arial, Helvetica, sans-serif;",
      "  --scalar-font-code: \"Roboto Mono\", \"Roboto Mono Fallback\", monospace;",
      "}"
    ].join("\n");

    function loadScalar() {
      if (window.Scalar && typeof window.Scalar.createApiReference === "function") {
        return Promise.resolve(window.Scalar);
      }
      if (!window.__brazeScalarPromise) {
        window.__brazeScalarPromise = new Promise(function (resolve, reject) {
          var script = document.createElement("script");
          script.src = scalarSrc;
          script.integrity = scalarIntegrity;
          script.crossOrigin = "anonymous";
          script.addEventListener("load", function () { resolve(window.Scalar); });
          script.addEventListener("error", reject);
          document.body.appendChild(script);
        });
      }
      return window.__brazeScalarPromise;
    }

    function countLeadingSpaces(line) {
      var match = line.match(/^ */);
      return match ? match[0].length : 0;
    }

    function isBlockScalarKey(line) {
      return /^(\s*)(?:"[^"]+"|'[^']+'|[A-Za-z0-9_.-]+):\s*[|>][+-]?\s*$/.test(line);
    }

    function isYamlKeyLine(trimmedLine, indent, blockIndent) {
      if (indent > blockIndent) { return false; }
      if (/^(?:"[^"]+"|'[^']+'|[A-Za-z0-9_.-]+):\s*/.test(trimmedLine)) { return true; }
      if (/^-\s+(?:"[^"]+"|'[^']+'|[A-Za-z0-9_.-]+):\s*/.test(trimmedLine)) { return true; }
      return false;
    }

    function sanitizeYamlBlockScalars(rawYaml) {
      var lines = rawYaml.replace(/\r\n/g, "\n").split("\n");
      var blockIndent = null;
      var contentIndent = null;

      for (var i = 0; i < lines.length; i += 1) {
        var line = lines[i];
        var trimmed = line.trim();
        var indent = countLeadingSpaces(line);

        if (blockIndent !== null) {
          if (trimmed === "") {
            continue;
          }

          if (isYamlKeyLine(trimmed, indent, blockIndent)) {
            blockIndent = null;
            contentIndent = null;
          } else if (indent < contentIndent) {
            lines[i] = " ".repeat(contentIndent) + trimmed;
            continue;
          }
        }

        if (blockIndent === null && isBlockScalarKey(line)) {
          blockIndent = indent;
          contentIndent = indent + 2;
        }
      }

      return lines.join("\n");
    }

    // Liquid is disabled for the YAML assets, so resolve the site.baseurl
    // token here before Scalar renders the Markdown links.
    function loadSpec() {
      return fetch(specUrl, { credentials: "same-origin" }).then(function (response) {
        if (!response.ok) { throw new Error("Failed to load " + specUrl); }
        return response.text();
      }).then(function (rawSpec) {
        var withBaseUrl = rawSpec.replace(/\{\{\s*site\.baseurl\s*\}\}/g, baseUrl);
        return sanitizeYamlBlockScalars(withBaseUrl);
      });
    }

    // Every spec lists the docs home page as `info.license`, which Scalar shows
    // as a "Braze Documentation" link that repeats the site navigation.
    function withoutLicense(specText) {
      return specText.replace(/^ {2}license:\n(?: {4}.*\n)*/m, "");
    }

    function specTitle(specText) {
      var match = specText.match(/^ {2}title: (.*)$/m);
      return match ? match[1].trim() : "";
    }

    // The page already shows the endpoint name as its title, so the spec title
    // labels the intro instead, and the operation summary is dropped so Scalar
    // heads the operation with its route.
    function forReference(specText) {
      return withoutLicense(specText)
        .replace(/^ {2}title: .*$/m, "  title: About this endpoint")
        .replace(/^( {4}(?:get|post|put|patch|delete):\n) {6}summary: .*\n/m, "$1");
    }

    // The REST API answers CORS preflight requests only for GET and POST, so a
    // browser can't send PUT, PATCH, or DELETE.
    function usesPreflightedMethod(specText) {
      return /^ {4}(put|patch|delete):\s*$/m.test(specText);
    }

    // Lists the description headings, request body, and responses in the page
    // TOC. Scalar's own title and operation headings are left out.
    // Scalar's headings sit under the page h1, so screen readers hear them one
    // level deeper: the intro title and the operation route at level 2, the
    // description headings at their tag level plus one, and Body and Responses
    // at level 3.
    function markTocHeadings(root, title) {
      var signature = [];
      var main = root.querySelector("main[aria-label]");
      if (main && title) { main.setAttribute("aria-label", "API documentation for " + title); }
      root.querySelectorAll("h1").forEach(function (heading) {
        heading.setAttribute("role", "heading");
        heading.setAttribute("aria-level", "2");
      });
      root.querySelectorAll('h2[id*="/description/"], h3[id*="/description/"]').forEach(function (heading) {
        var level = Number(heading.tagName.charAt(1));
        heading.setAttribute("role", "heading");
        heading.setAttribute("aria-level", String(level + 1));
        heading.setAttribute("data-toc-level", String(level));
        heading.setAttribute("data-toc-label", heading.textContent.trim());
        signature.push(heading.id);
      });
      root.querySelectorAll('h3:not([id*="/description/"])').forEach(function (heading) {
        heading.setAttribute("role", "heading");
        heading.setAttribute("aria-level", "2");
      });
      root.querySelectorAll("h4").forEach(function (heading) {
        var text = heading.textContent.trim();
        var section = /^Body\b/.test(text) ? { id: "endpoint-request-body", label: "Request body" }
          : text === "Responses" ? { id: "endpoint-responses", label: "Responses" }
          : null;
        heading.setAttribute("role", "heading");
        heading.setAttribute("aria-level", "3");
        if (section) {
          heading.id = section.id;
          heading.setAttribute("data-toc-level", "2");
          heading.setAttribute("data-toc-label", section.label);
          signature.push(section.id);
        }
      });
      return signature.join(",");
    }

    function headingSlug(text) {
      return text.trim().toLowerCase().replace(/[^\w\- ]+/g, "").replace(/ /g, "-");
    }

    // Finds the element a fragment points to: an element with that id, or a
    // description heading whose Scalar id ends in that slug or whose text
    // slugs to it.
    function findAnchorTarget(root, fragment) {
      if (!fragment) { return null; }
      var exact = document.getElementById(fragment);
      if (exact) { return exact; }
      var headings = root.querySelectorAll('[id*="/description/"]');
      for (var i = 0; i < headings.length; i += 1) {
        var heading = headings[i];
        if (heading.id.split("/description/").pop() === fragment || headingSlug(heading.textContent) === fragment) {
          return heading;
        }
      }
      return null;
    }

    function scrollToFragment(root, fragment) {
      var target = findAnchorTarget(root, fragment);
      if (target && root.contains(target)) {
        target.scrollIntoView();
        return true;
      }
      return false;
    }

    function resolveFragmentLinks(root) {
      document.addEventListener("click", function (evt) {
        var link = evt.target && evt.target.closest ? evt.target.closest('a[href^="#"]') : null;
        if (!link) { return; }
        var fragment = decodeURIComponent(link.getAttribute("href").substring(1));
        if (!fragment || document.getElementById(fragment)) { return; }
        if (scrollToFragment(root, fragment)) {
          evt.preventDefault();
          history.pushState(null, "", "#" + encodeURIComponent(fragment));
        }
      });
      window.addEventListener("hashchange", function () {
        scrollToFragment(root, decodeURIComponent(window.location.hash.substring(1)));
      });
    }

    function syncTocWithReference(root, title) {
      var lastSignature = "";
      var settleTimer = null;
      new MutationObserver(function () {
        clearTimeout(settleTimer);
        settleTimer = setTimeout(function () {
          var signature = markTocHeadings(root, title);
          if (signature === lastSignature) { return; }
          var isFirstRender = lastSignature === "";
          lastSignature = signature;
          document.dispatchEvent(new CustomEvent("api-reference:rendered"));
          if (isFirstRender && window.location.hash) {
            scrollToFragment(root, decodeURIComponent(window.location.hash.substring(1)));
          }
        }, 200);
      }).observe(root, { childList: true, subtree: true });
    }

    // Log engagement to Braze via the Web SDK loaded site-wide in analytics.html.
    // Tracking must never break the page, so guard every call.
    function brazeLog(eventName, properties) {
      try {
        if (window.braze && typeof window.braze.logCustomEvent === "function") {
          window.braze.logCustomEvent(eventName, properties || {});
          if (typeof window.braze.requestImmediateDataFlush === "function") {
            window.braze.requestImmediateDataFlush();
          }
        }
      } catch (err) { /* no-op */ }
    }

    // Readers can type their own values into the Test Request window, and its
    // buttons repeat the request URL, so labels from outside the reference drop URLs.
    function labelOf(el, fromReference) {
      var text = (el.getAttribute("aria-label") || el.innerText || el.textContent || "").replace(/\s+/g, " ").trim();
      if (!fromReference) { text = text.replace(/https?:\/\/\S*/g, "").trim(); }
      return text.slice(0, 80);
    }

    function statusOf(el) {
      var match = (el.textContent || "").match(/\b([1-5](?:\d\d|XX))\b/);
      return match ? match[1] : "";
    }

    function referenceEvent(name, properties) {
      var props = {
        page_url: window.location.pathname,
        page_title: document.title,
        spec: specUrl.split("/").pop()
      };
      Object.keys(properties || {}).forEach(function (key) { props[key] = properties[key]; });
      brazeLog(name, props);
    }

    var openMenu = "";
    var testRequestEndpoint = "";

    function trackOption(target) {
      var label = labelOf(target, openMenu === "server");
      if (openMenu === "server") {
        referenceEvent("api_server_selected", { server: label });
      } else if (openMenu === "code_language") {
        referenceEvent("api_code_language_selected", { language: label });
      } else if (openMenu === "request_example") {
        referenceEvent("api_request_example_selected", { example: label });
      } else if (openMenu === "schema_variant") {
        referenceEvent("api_schema_variant_selected", { variant: label });
      } else {
        referenceEvent("api_test_request_button_clicked", { button: label });
      }
      openMenu = "";
    }

    function inResponses(target) {
      var heading = document.getElementById("endpoint-responses");
      return !!heading && !!(heading.compareDocumentPosition(target) & Node.DOCUMENT_POSITION_FOLLOWING);
    }

    function trackTestRequestClick(target) {
      var label = labelOf(target, false);
      openMenu = "test_request";
      if (target.tagName === "INPUT") { return; }
      if (/^Send\b/.test(label)) {
        referenceEvent("api_send_request_clicked", { endpoint: testRequestEndpoint });
      } else if (/^Close Client/.test(label)) {
        referenceEvent("api_close_test_request_clicked", { endpoint: testRequestEndpoint });
      } else if (target.getAttribute("role") === "tab") {
        referenceEvent("api_test_request_tab_clicked", { tab: label });
      } else {
        referenceEvent("api_test_request_button_clicked", { button: label });
      }
    }

    function trackReferenceButton(target) {
      var label = labelOf(target, true);
      openMenu = "";
      if (target.classList.contains("scalar-card-checkbox-input")) {
        referenceEvent("api_response_schema_toggle_clicked", { shown: target.checked });
      } else if (target.tagName === "INPUT" || target.classList.contains("ask-agent-scalar-send")) {
        return;
      } else if (target.classList.contains("show-api-client-button")) {
        var endpoint = target.textContent.match(/\((\w+) ([^)]+)\)/);
        testRequestEndpoint = endpoint ? endpoint[1].toUpperCase() + " " + endpoint[2] : "";
        referenceEvent("api_test_request_clicked", { endpoint: testRequestEndpoint });
      } else if (/^Server:/.test(label)) {
        openMenu = "server";
        referenceEvent("api_server_menu_clicked");
      } else if (target.classList.contains("client-libraries__select") || target.getAttribute("data-testid") === "client-picker") {
        openMenu = "code_language";
        referenceEvent("api_code_language_menu_clicked");
      } else if (target.classList.contains("client-libraries")) {
        referenceEvent("api_code_language_clicked", { language: label });
      } else if (target.getAttribute("data-testid") === "example-picker") {
        openMenu = "request_example";
        referenceEvent("api_request_example_menu_clicked");
      } else if (target.classList.contains("composition-selector")) {
        openMenu = "schema_variant";
        referenceEvent("api_schema_variant_menu_clicked");
      } else if (target.classList.contains("anchor-copy-button") || target.classList.contains("copy-link-trailing")) {
        referenceEvent("api_copy_link_clicked", { target: label });
      } else if (label === "Copy as Markdown") {
        referenceEvent("api_copy_as_markdown_clicked");
      } else if (target.classList.contains("security-requirement-badge") || /^Authentication Required/.test(label)) {
        referenceEvent("api_authentication_details_clicked");
      } else if (target.classList.contains("parameter-item-trigger") && inResponses(target)) {
        referenceEvent("api_response_details_clicked", { status: statusOf(target) });
      } else if (target.classList.contains("parameter-item-trigger")) {
        referenceEvent("api_parameter_details_clicked", { parameter: label });
      } else if (target.getAttribute("role") === "tab" && target.classList.contains("tab")) {
        referenceEvent("api_response_example_tab_clicked", { status: statusOf(target) });
      } else {
        referenceEvent("api_reference_button_clicked", { button: label });
      }
    }

    var specForDownload = "";

    // Scalar's download button exports the spec as rendered, with the intro
    // title and without the summary and license, so it saves the spec as written.
    function downloadSpec() {
      var link = document.createElement("a");
      link.href = URL.createObjectURL(new Blob([specForDownload], { type: "application/yaml" }));
      link.download = specUrl.split("/").pop();
      document.body.appendChild(link);
      link.click();
      link.remove();
      setTimeout(function () { URL.revokeObjectURL(link.href); }, 0);
    }

    // The Swagger-era event names stay, so existing reports keep working.
    function trackReferenceClicks() {
      if (window.__openapiTrackingBound) { return; }
      window.__openapiTrackingBound = true;
      document.addEventListener("click", function (evt) {
        var target = evt.target && evt.target.closest ? evt.target.closest("a, button, [role=option], input") : null;
        if (!target) { return; }
        var inReference = !!target.closest(".api-reference");
        var inScalar = inReference || !!target.closest(".scalar-app");
        var page = window.location.pathname;
        var href = target.getAttribute("href") || "";
        var label = target.getAttribute("aria-label") || "";
        if (href.indexOf("/assets/api/openapi/") !== -1 || /^Download OpenAPI Document/.test(label)) {
          if (inReference && !href && specForDownload) {
            evt.preventDefault();
            evt.stopPropagation();
            downloadSpec();
          }
          brazeLog("docs_api_spec_download_click", { spec_url: href || specUrl, page: page });
        } else if (href.indexOf("/api/openapi_schema_validation") !== -1) {
          brazeLog("docs_api_validation_guide_click", { page: page });
        } else if (inReference && /^Copy .+ code$/.test(label)) {
          brazeLog("docs_api_copy_code_click", {
            block_type: /JSON/.test(label) ? "response" : "request",
            spec: specUrl.split("/").pop(),
            page: page
          });
        } else if (!inScalar) {
          return;
        } else if (target.tagName === "A" && href.indexOf("/braze_support") !== -1) {
          referenceEvent("api_braze_support_clicked", { link_url: href });
        } else if (target.tagName === "A") {
          referenceEvent("api_reference_link_clicked", {
            link_url: inReference ? href : href.split("?")[0],
            link_text: labelOf(target, inReference)
          });
        } else if (target.getAttribute("role") === "option") {
          trackOption(target);
        } else if (target.closest(".scalar-app-layout")) {
          trackTestRequestClick(target);
        } else if (inReference) {
          trackReferenceButton(target);
        }
      }, true);
      document.addEventListener("submit", function (evt) {
        if (evt.target && evt.target.closest && evt.target.closest(".api-reference .agent-button-container")) {
          referenceEvent("api_ask_ai_agent_submitted");
        }
      }, true);
      document.addEventListener("keydown", function (evt) {
        if (evt.key === "Enter" && (evt.metaKey || evt.ctrlKey) && evt.target && evt.target.closest && evt.target.closest(".scalar-app-layout")) {
          referenceEvent("api_send_request_clicked", { endpoint: testRequestEndpoint, via: "shortcut" });
        }
      }, true);
    }

    trackReferenceClicks();

    Promise.all([loadScalar(), loadSpec()]).then(function (results) {
      var root = document.querySelector(mountSelector);
      specForDownload = results[1];
      syncTocWithReference(root, specTitle(results[1]));
      resolveFragmentLinks(root);
      results[0].createApiReference(mountSelector, {
        content: forReference(results[1]),
        layout: "modern",
        showSidebar: false,
        hideSearch: true,
        hideModels: true,
        orderSchemaPropertiesBy: "preserve",
        documentDownloadType: "yaml",
        defaultHttpClient: { targetKey: "shell", clientKey: "curl" },
        telemetry: false,
        persistAuth: false,
        hideClientButton: true,
        hideTestRequestButton: usesPreflightedMethod(results[1]),
        hideDarkModeToggle: true,
        forceDarkModeState: "light",
        showDeveloperTools: "never",
        urlRouting: false,
        withDefaultFonts: false,
        customCss: brandVariables
      });
    }).catch(function (error) {
      console.error("[api-reference]", error);
    });
  })();
</script>

<h2 id="transactional-http-event-postback">Transactional HTTP event postback</h2>

<p>All transactional emails are complemented with event status postbacks sent as an HTTP request back to your specified URL. This will allow you to evaluate the message status in real-time and take action to reach the user on another channel if the message goes undelivered, or fallback to an internal system if Braze is experiencing latency.</p>

<p>You can associate these updates with individual messages using unique identifiers:</p>

<ul>
  <li><code class="language-plaintext highlighter-rouge">dispatch_id</code>: A unique ID Braze automatically generates for each message.</li>
  <li><code class="language-plaintext highlighter-rouge">external_send_id</code>: A custom identifier you provide, such as an order number, to match updates with your internal systems.</li>
</ul>

<p>For example, If you include <code class="language-plaintext highlighter-rouge">external_send_id: 1234</code> in the request when sending an order confirmation email, all subsequent event postbacks for that email—like <code class="language-plaintext highlighter-rouge">Sent</code> or <code class="language-plaintext highlighter-rouge">Delivered</code>—will include <code class="language-plaintext highlighter-rouge">external_send_id: 1234</code>. This allows you to confirm whether the customer for order #1234 received their order confirmation email.</p>

<h3 id="setting-up-postbacks">Setting up postbacks</h3>

<p>In your Braze dashboard:</p>

<ol>
  <li>Go to <strong>Settings</strong> &gt; <strong>Email Preferences</strong>.</li>
  <li>Under <strong>Transactional Event Status Postback</strong>, enter the URL where Braze should send status updates for your transactional emails.</li>
  <li>Test the postback.</li>
</ol>

<p><img src="/docs/assets/img/transactional_webhook_url.png?567829e92a620f3227cb64ce58d3f634" alt="Transactional Event Status Postback URL field in Email Preferences." /></p>

<h3 id="postback-body">Postback body</h3>

<div class="language-json highlighter-rouge"><div class="highlight"><pre class="highlight"><code><table class="rouge-table"><tbody><tr><td class="rouge-gutter gl"><pre class="lineno">1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
</pre></td><td class="rouge-code"><pre><span class="p">{</span><span class="w">
  </span><span class="nl">"dispatch_id"</span><span class="p">:</span><span class="w"> </span><span class="err">(string</span><span class="p">,</span><span class="w"> </span><span class="err">a</span><span class="w"> </span><span class="err">randomly-generated</span><span class="w"> </span><span class="err">unique</span><span class="w"> </span><span class="err">ID</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">instance</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">this</span><span class="w"> </span><span class="err">send)</span><span class="p">,</span><span class="w">
  </span><span class="nl">"status"</span><span class="p">:</span><span class="w"> </span><span class="err">(string</span><span class="p">,</span><span class="w"> </span><span class="err">Current</span><span class="w"> </span><span class="err">status</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">message</span><span class="w"> </span><span class="err">from</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">following</span><span class="w"> </span><span class="err">message</span><span class="w"> </span><span class="err">status</span><span class="w"> </span><span class="err">table</span><span class="p">,</span><span class="w">
  </span><span class="nl">"metadata"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(object</span><span class="p">,</span><span class="w"> </span><span class="err">additional</span><span class="w"> </span><span class="err">information</span><span class="w"> </span><span class="err">relating</span><span class="w"> </span><span class="err">to</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">execution</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">an</span><span class="w"> </span><span class="err">event)</span><span class="w">
   </span><span class="p">{</span><span class="w">
     </span><span class="nl">"external_send_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(string</span><span class="p">,</span><span class="w"> </span><span class="err">If</span><span class="w"> </span><span class="err">provided</span><span class="w"> </span><span class="err">at</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">time</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">request</span><span class="p">,</span><span class="w"> </span><span class="err">Braze</span><span class="w"> </span><span class="err">will</span><span class="w"> </span><span class="err">pass</span><span class="w"> </span><span class="err">your</span><span class="w"> </span><span class="err">internal</span><span class="w"> </span><span class="err">identifier</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">this</span><span class="w"> </span><span class="err">send</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">all</span><span class="w"> </span><span class="err">postbacks)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"campaign_api_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(string</span><span class="p">,</span><span class="w"> </span><span class="err">API</span><span class="w"> </span><span class="err">identifier</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">this</span><span class="w"> </span><span class="err">transactional</span><span class="w"> </span><span class="err">campaign)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"received_at"</span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">when</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">request</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">received</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">Braze</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"sent"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"enqueued_at"</span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">when</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">request</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">enqueued</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">Braze</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"sent"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"executed_at"</span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">when</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">request</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">processed</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">Braze</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"sent"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"sent_at"</span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">of</span><span class="w"> </span><span class="err">when</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">request</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">sent</span><span class="w"> </span><span class="err">to</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">ESP</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">Braze</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"sent"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"processed_at"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">event</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">processed</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">ESP</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"processed"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"delivered_at"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">event</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">delivered</span><span class="w"> </span><span class="err">to</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">user's</span><span class="w"> </span><span class="err">inbox</span><span class="w"> </span><span class="err">provider</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"processed"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"bounced_at"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">event</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">bounced</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">user's</span><span class="w"> </span><span class="err">inbox</span><span class="w"> </span><span class="err">provider</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"bounced"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"aborted_at"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(ISO</span><span class="w"> </span><span class="mi">8601</span><span class="w"> </span><span class="err">DateTime</span><span class="w"> </span><span class="err">string</span><span class="p">,</span><span class="w"> </span><span class="err">Timestamp</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">event</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">Aborted</span><span class="w"> </span><span class="err">by</span><span class="w"> </span><span class="err">Braze</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"aborted"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
     </span><span class="nl">"reason"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="err">(string</span><span class="p">,</span><span class="w"> </span><span class="err">The</span><span class="w"> </span><span class="err">reason</span><span class="w"> </span><span class="err">Braze</span><span class="w"> </span><span class="err">or</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">Inbox</span><span class="w"> </span><span class="err">provider</span><span class="w"> </span><span class="err">was</span><span class="w"> </span><span class="err">unable</span><span class="w"> </span><span class="err">to</span><span class="w"> </span><span class="err">process</span><span class="w"> </span><span class="err">this</span><span class="w"> </span><span class="err">message</span><span class="w"> </span><span class="err">to</span><span class="w"> </span><span class="err">the</span><span class="w"> </span><span class="err">user</span><span class="p">,</span><span class="w"> </span><span class="err">only</span><span class="w"> </span><span class="err">included</span><span class="w"> </span><span class="err">for</span><span class="w"> </span><span class="err">events</span><span class="w"> </span><span class="err">with</span><span class="w"> </span><span class="s2">"aborted"</span><span class="w"> </span><span class="err">or</span><span class="w"> </span><span class="s2">"bounced"</span><span class="w"> </span><span class="err">status)</span><span class="p">,</span><span class="w">
   </span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">
</span></pre></td></tr></tbody></table></code></pre></div></div>

<h4 id="message-status">Message status</h4>

<table class="reset-td-br-1 reset-td-br-2" aria-label="Message status">
  <thead>
    <tr>
      <th>Status</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">sent</code></td>
      <td>Message successfully dispatched to a Braze email sending partner</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">processed</code></td>
      <td>Email sending partner has successfully received and prepared the message for sending to the user’s inbox provider</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">aborted</code></td>
      <td>Braze was unable to successfully dispatch the message due to the user not having an emailable address, or Liquid abort logic was called in the message body. All aborted events include a <code class="language-plaintext highlighter-rouge">reason</code> field within the metadata object indicating why the message was aborted</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">delivered</code></td>
      <td>Message was accepted by the user’s email inbox provider</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">bounced</code></td>
      <td>Message was rejected by the user’s email inbox provider. All bounced events include a <code class="language-plaintext highlighter-rouge">reason</code> field within the metadata object reflecting the bounce error code provided by the inbox provider</td>
    </tr>
  </tbody>
</table>

<h3 id="example-postback">Example postback</h3>
<div class="language-json highlighter-rouge"><div class="highlight"><pre class="highlight"><code><table class="rouge-table"><tbody><tr><td class="rouge-gutter gl"><pre class="lineno">1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
</pre></td><td class="rouge-code"><pre><span class="w">
</span><span class="err">//</span><span class="w"> </span><span class="err">Sent</span><span class="w"> </span><span class="err">Event</span><span class="w">
</span><span class="p">{</span><span class="w">
    </span><span class="nl">"dispatch_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"acf471119f7449d579e8089032003ded"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"status"</span><span class="p">:</span><span class="w"> </span><span class="s2">"sent"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"metadata"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
      </span><span class="nl">"received_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:58:41.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"enqueued_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:58:41.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"executed_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:58:41.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"sent_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:58:42.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"campaign_api_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"417220e4-5a2a-b634-7f7d-9ec891532368"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"external_send_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="s2">"34a2ceb3cf6184132f3d816e9984269a"</span><span class="w">
    </span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">

</span><span class="err">//</span><span class="w"> </span><span class="err">Processed</span><span class="w"> </span><span class="err">Event</span><span class="w">
</span><span class="p">{</span><span class="w">
    </span><span class="nl">"dispatch_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"acf471119f7449d579e8089032003ded"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"status"</span><span class="p">:</span><span class="w"> </span><span class="s2">"processed"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"metadata"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
      </span><span class="nl">"processed_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:58:42.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"campaign_api_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"417220e4-5a2a-b634-7f7d-9ec891532368"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"external_send_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="s2">"34a2ceb3cf6184132f3d816e9984269a"</span><span class="w">
    </span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">

</span><span class="err">//</span><span class="w"> </span><span class="err">Aborted</span><span class="w">
</span><span class="p">{</span><span class="w">
    </span><span class="nl">"dispatch_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"acf471119f7449d579e8089032003ded"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"status"</span><span class="p">:</span><span class="w"> </span><span class="s2">"aborted"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"metadata"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
      </span><span class="nl">"reason"</span><span class="p">:</span><span class="w"> </span><span class="s2">"User not emailable"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"aborted_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T19:04:51.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"campaign_api_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"417220e4-5a2a-b634-7f7d-9ec891532368"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"external_send_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="s2">"34a2ceb3cf6184132f3d816e9984269a"</span><span class="w">
    </span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">

</span><span class="err">//</span><span class="w"> </span><span class="err">Delivered</span><span class="w"> </span><span class="err">Event</span><span class="w">
</span><span class="p">{</span><span class="w">
    </span><span class="nl">"dispatch_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"acf471119f7449d579e8089032003ded"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"status"</span><span class="p">:</span><span class="w"> </span><span class="s2">"delivered"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"metadata"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
      </span><span class="nl">"delivered_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:27:32.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"campaign_api_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"417220e4-5a2a-b634-7f7d-9ec891532368"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"external_send_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="s2">"34a2ceb3cf6184132f3d816e9984269a"</span><span class="w">
    </span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">

</span><span class="err">//</span><span class="w"> </span><span class="err">Bounced</span><span class="w"> </span><span class="err">Event</span><span class="w">
</span><span class="p">{</span><span class="w">
    </span><span class="nl">"dispatch_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"acf471119f7449d579e8089032003ded"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"status"</span><span class="p">:</span><span class="w"> </span><span class="s2">"bounced"</span><span class="p">,</span><span class="w">
    </span><span class="nl">"metadata"</span><span class="p">:</span><span class="w"> </span><span class="p">{</span><span class="w">
      </span><span class="nl">"bounced_at"</span><span class="p">:</span><span class="w"> </span><span class="s2">"2020-08-31T18:58:43.000+00:00"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"reason"</span><span class="p">:</span><span class="w"> </span><span class="s2">"550 5.1.1 The email account that you tried to reach does not exist"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"campaign_api_id"</span><span class="p">:</span><span class="w"> </span><span class="s2">"417220e4-5a2a-b634-7f7d-9ec891532368"</span><span class="p">,</span><span class="w">
      </span><span class="nl">"external_send_id"</span><span class="w"> </span><span class="p">:</span><span class="w"> </span><span class="s2">"34a2ceb3cf6184132f3d816e9984269a"</span><span class="w">
    </span><span class="p">}</span><span class="w">
</span><span class="p">}</span><span class="w">

</span></pre></td></tr></tbody></table></code></pre></div></div>

<h2 id="troubleshooting">Troubleshooting</h2>

<p>The endpoint may also return an error code and a human-readable message in some cases, most of which are validation errors. Here are some common errors you may get when making invalid requests.</p>

<table class="reset-td-br-1 reset-td-br-2" aria-label="Troubleshooting">
  <thead>
    <tr>
      <th>Error</th>
      <th>Troubleshooting</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">The campaign is not a transactional campaign. Only transactional campaigns may use this endpoint</code></td>
      <td>The campaign ID provided is not for a transactional campaign.</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">The external reference has been queued.  Please retry to obtain send_id.</code></td>
      <td>The external_send_id has been created recently, try a new external_send_id if you are intending to send a new message.</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Campaign does not exist</code></td>
      <td>The campaign ID provided does not correspond to an existing campaign.</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">The campaign is archived. Unarchive the campaign to ensure trigger requests will take effect.</code></td>
      <td>The campaign ID provided corresponds to an archived campaign.</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">The campaign is paused. Resume the campaign to ensure trigger requests will take effect.</code></td>
      <td>The campaign ID provided corresponds to a paused campaign.</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">campaign_id must be a string of the campaign api identifier</code></td>
      <td>The campaign ID provided is not a valid format.</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Error authenticating credentials</code></td>
      <td>The API key provided is invalid</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">Invalid whitelisted IPs </code></td>
      <td>The IP address sending the request is not on the IP whitelist (if it is being used)</td>
    </tr>
    <tr>
      <td><code class="language-plaintext highlighter-rouge">You do not have permission to access this resource</code></td>
      <td>The API key used does not have permission to take this action</td>
    </tr>
  </tbody>
</table>

<p>This endpoint doesn’t return <code class="language-plaintext highlighter-rouge">429</code> responses when you exceed your transactional allotment. For allotment, SLA, and response header details, see <a href="#rate-limit">Rate limit</a>.</p>

<p>You can <a href="/docs/assets/api/openapi/messaging_send_messages_post_send_transactional_message.yaml">download the OpenAPI document</a> and use it to validate schemas. To learn how, see <a href="/docs/api/openapi_schema_validation/">Use OpenAPI schemas for request validation</a>.</p>

</div>