<div id='api_dmjbqkputppa' class='api_div' data-search-keywords='merge users'>
<h1 id="merge-users">Merge users</h1>
<div class="api_type"><div class="method post ">post</div>
<p>/users/merge</p>
</div>

<blockquote>
  <p>Use this endpoint to merge one user into another user.</p>
</blockquote>

<h2 id="what-this-endpoint-does">What this endpoint does</h2>

<p>The <code class="language-plaintext highlighter-rouge">/users/merge</code> endpoint combines two user profiles into one. For each merge, you specify a user to merge (<code class="language-plaintext highlighter-rouge">identifier_to_merge</code>) and a user to keep (<code class="language-plaintext highlighter-rouge">identifier_to_keep</code>), and reference each one by <code class="language-plaintext highlighter-rouge">external_id</code>, <code class="language-plaintext highlighter-rouge">user_alias</code>, <code class="language-plaintext highlighter-rouge">email</code>, or <code class="language-plaintext highlighter-rouge">phone</code>. Braze merges data from the user to merge into the user to keep, then removes the user to merge.</p>

<p>For most fields, Braze fills empty fields on the user to keep with values from the user to merge. If a field has a value on both profiles, Braze keeps the value on the user to keep. Some values, such as session count and total number of purchases, are summed from both profiles instead. For the full list, see <a href="#merge-behavior">Merge behavior</a>.</p>

<h2 id="when-to-use-this-endpoint">When to use this endpoint</h2>

<p>Use this endpoint when the same person has more than one profile in your workspace and you want to combine those profiles from your own systems. Common situations include:</p>

<ul>
  <li>Both profiles already have an <code class="language-plaintext highlighter-rouge">external_id</code>. The <a href="/docs/api/endpoints/user_data/post_user_identify"><code class="language-plaintext highlighter-rouge">/users/identify</code> endpoint</a> combines an alias-only, email-only, or phone number-only profile with a profile that has an <code class="language-plaintext highlighter-rouge">external_id</code>, and this endpoint also merges profiles that both have an <code class="language-plaintext highlighter-rouge">external_id</code>.</li>
  <li>An unidentified profile belongs to a user you’ve already identified. You can find the unidentified profile by email address or phone number and merge it into the identified user. For examples, see <a href="#use-cases">Use cases</a>.</li>
  <li>A user creates an account or identifies themselves through email sign-up after Braze already has an alias-only profile for them.</li>
  <li>A <a href="/docs/api/endpoints/user_data/post_user_track"><code class="language-plaintext highlighter-rouge">/users/track</code> request</a> created a duplicate profile. If a request includes an <code class="language-plaintext highlighter-rouge">external_id</code> that doesn’t match an existing profile, alongside an <code class="language-plaintext highlighter-rouge">email</code> or <code class="language-plaintext highlighter-rouge">phone</code> that does, Braze creates a new profile instead of updating the existing email-only or phone-only profile.</li>
</ul>

<p>To find and merge duplicates in the Braze dashboard instead, individually, in bulk, or on a daily schedule, see <a href="/docs/user_guide/audience/manage_audience/merge_duplicate_users">Merge duplicate users</a>.</p>

<p><strong>Important:</strong></p>

<p>User merges are difficult to undo. If you’re planning a complex merge across multiple <code class="language-plaintext highlighter-rouge">external_id</code> values or large profile migrations, contact your Braze customer success manager for guidance before you rely on <code class="language-plaintext highlighter-rouge">/users/merge</code>.</p>

<h2 id="why-use-this-endpoint">Why use this endpoint</h2>

<p>Merging keeps each person’s data on a single profile, which helps you maximize the effectiveness of your campaigns and Canvases. The profile you keep gains data from the merged profile that it doesn’t already have, such as custom attributes, custom event and purchase data, device information, and message and message engagement history.</p>

<p>Unlike bulk merging in the dashboard, where Braze finds profiles with matching identifiers and picks the profile to keep based on your tie-resolution settings, this endpoint lets you name the exact user to merge and user to keep for each merge, using identifiers from your own systems. When an <code class="language-plaintext highlighter-rouge">email</code> or <code class="language-plaintext highlighter-rouge">phone</code> identifier matches more than one profile, a <code class="language-plaintext highlighter-rouge">prioritization</code> array tells Braze which profile to use, such as the most recently updated unidentified user.</p>

<h2 id="merge-behavior">Merge behavior</h2>

<p>The following behavior is true for all Braze features that <strong>are not</strong> powered by Snowflake. User merges won’t be reflected for the <strong>Messaging History</strong> tab, Segment Extensions, Query Builder, and Currents.</p>

<p><strong>Important:</strong></p>

<p>The endpoint does not guarantee the sequence of <code class="language-plaintext highlighter-rouge">merge_updates</code> objects being updated.</p>

<p>This endpoint merges the following fields if they’re not found on the target user.</p>

<ul>
  <li>First name</li>
  <li>Last name</li>
  <li>Email addresses (unless they are <a href="/docs/user_guide/data/infrastructure/field_level_encryption">encrypted</a>)</li>
  <li>Gender</li>
  <li>Date of birth</li>
  <li>Phone number</li>
  <li>Time zone</li>
  <li>Home city</li>
  <li>Country</li>
  <li>Language</li>
  <li>Device information</li>
  <li>Session count (the sum of sessions from both profiles)</li>
  <li>Date of first session (Braze picks the earlier date of the two dates)</li>
  <li>Date of last session (Braze picks the later date of the two dates)</li>
  <li>Custom attributes (Braze retains existing custom attributes on the target profile and includes custom attributes that didn’t exist on the target profile)</li>
  <li>Custom event and purchase event data</li>
  <li>Custom event and purchase event properties for “X times in Y days” segmentation (where X&lt;=50 and Y&lt;=30)</li>
  <li>Segmentable custom events summary
    <ul>
      <li>Event count (the sum from both profiles)</li>
      <li>Event first occurred (Braze picks the earlier date of the two dates)</li>
      <li>Event last occurred (Braze picks the later date of the two dates)</li>
    </ul>
  </li>
  <li>In-app purchase total in cents (the sum from both profiles)</li>
  <li>Total number of purchases (the sum from both profiles)</li>
  <li>Date of first purchase (Braze picks the earlier date of the two dates)</li>
  <li>Date of last purchase (Braze picks the later date of the two dates)</li>
  <li>App summaries (only for apps that exist on both user profiles)</li>
  <li>Last_X_at fields (Braze updates the fields if the orphaned profile fields are more recent)</li>
  <li>Campaign interaction data (Braze picks the most recent date fields)</li>
  <li>Workflow summaries (Braze picks the most recent date fields)</li>
  <li>Message and message engagement history</li>
</ul>

<p>Braze merges session data only if the app exists on both user profiles. If an app exists only on the user to merge, Braze doesn’t add its app summary to the target user. The profile’s total session count, date of first session, and date of last session still merge.</p>

<p><strong>Note:</strong></p>

<p>When merging users, using the <code class="language-plaintext highlighter-rouge">/users/merge</code> endpoint works the same way as using the <a href="https://js.appboycdn.com/web-sdk/latest/doc/modules/braze.html#changeuser"><code class="language-plaintext highlighter-rouge">changeUser()</code> method</a>.</p>

<p>Braze handles three user types differently when merging: users marked for deletion, test users, and Global Control Group users. For details, see <a href="/docs/user_guide/audience/manage_audience/merge_duplicate_users/merge_behavior">User merge behavior</a>.</p>

<h3 id="custom-event-date-and-purchase-event-date-behavior">Custom event date and purchase event date behavior</h3>

<p>These merged fields update “for X events in Y days” filters. For purchase events, these filters include “number of purchases in Y days” and “money spent in last Y days”.</p>

<h2 id="building-your-request">Building your request</h2>

<p>Up to 50 merges may be specified per request. This endpoint is asynchronous.</p>

<p>The request body depends on your use case. Each merge update identifies the user to merge and the user to keep by <code class="language-plaintext highlighter-rouge">external_id</code>, <code class="language-plaintext highlighter-rouge">user_alias</code>, <code class="language-plaintext highlighter-rouge">email</code>, or <code class="language-plaintext highlighter-rouge">phone</code>, and an <code class="language-plaintext highlighter-rouge">email</code> or <code class="language-plaintext highlighter-rouge">phone</code> identifier also requires a <code class="language-plaintext highlighter-rouge">prioritization</code> array. In the reference, select a use case from the example list at the bottom of the request sample, next to <strong>Test Request</strong>, to see its request body. For an explanation of each use case, see <a href="#use-cases">Use cases</a>. To learn which fields Braze merges, see <a href="#merge-behavior">Merge behavior</a>.</p>

<p><strong>Important:</strong></p>

<p>To send a request from the reference, select <strong>Test Request</strong> and enter your own REST API key in the <strong>Bearer Token</strong> field. The documentation site doesn’t save the key, and your browser sends the request straight to the Braze REST API. The request runs against your workspace and merges real user profiles, so use a key for a test workspace. For more information, see <a href="/docs/api/using_openapi_specs">Using Braze OpenAPI specs</a>.</p>

<p><a href="https://documenter.getpostman.com/view/4689407/SVYrsdsG?version=latest#d262b86d-cf84-46e2-b9d0-f882bb7078de">View in Postman</a></p>

<div class="api-reference light-mode" id="endpoint-reference">
  <div id="scalar-users_merge"></div>
</div>

<script>
  (function () {
    // Update the integrity hash whenever the pinned version changes.
    var scalarSrc = "https://cdn.jsdelivr.net/npm/@scalar/api-reference@1.76.2/dist/browser/standalone.js";
    var scalarIntegrity = "sha384-mCh2A/B6vkfhiHyzwBZm7lbFmEK5fE/96Kbtk+RH1zei1P/XEt0I2MCiG6WfZdor";
    var specUrl = "/docs/assets/api/openapi/users_merge.yaml";
    var baseUrl = "/docs";
    var mountSelector = "#" + "scalar-users_merge";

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

<h2 id="use-cases">Use cases</h2>

<p>Each of the following use cases matches the option with the same name in the example list in the reference, where you can view its request body. The example list also includes request bodies for other use cases, such as merging by phone number or by user alias.</p>

<h3 id="merging-unidentified-user">Merging unidentified user</h3>

<p>The following request merges the most recently updated unidentified user with email address <code class="language-plaintext highlighter-rouge">john.smith@example.com</code> into the user with an external ID <code class="language-plaintext highlighter-rouge">john</code>. In this example, using <code class="language-plaintext highlighter-rouge">most_recently_updated</code> filters the query to one unidentified user. So, if there are two unidentified users with this email address, only one is merged into the user with an external ID <code class="language-plaintext highlighter-rouge">john</code>.</p>

<h3 id="merging-unidentified-user-into-identified-user">Merging unidentified user into identified user</h3>

<p>This next example merges the most recently updated unidentified user with email address <code class="language-plaintext highlighter-rouge">john.smith@example.com</code> into the most recently updated identified user with email address <code class="language-plaintext highlighter-rouge">john.smith@example.com</code>.</p>

<p>Using <code class="language-plaintext highlighter-rouge">most_recently_updated</code> filters the queries to one user (one unidentified user for <code class="language-plaintext highlighter-rouge">identifier_to_merge</code>, and one identified user for the <code class="language-plaintext highlighter-rouge">identifier_to_keep</code>).</p>

<h3 id="merging-an-unidentified-user-without-including-the-most_recently_updated-prioritization">Merging an unidentified user without including the most_recently_updated prioritization</h3>

<p>If there are two unidentified users with the email address <code class="language-plaintext highlighter-rouge">john.smith@example.com</code>, this example request doesn’t merge any users because there are two unidentified users with that email address. This request only works if there is only one unidentified user with the email address <code class="language-plaintext highlighter-rouge">john.smith@example.com</code>.</p>

<h3 id="multiple-merges-in-one-request-external-id-email-and-user-alias">Multiple merges in one request (external ID, email, and user alias)</h3>

<p>This request body shows the pattern of the request, with one merge each by external ID, email address, and user alias.</p>

<h2 id="troubleshooting">Troubleshooting</h2>

<p>If a success response was returned but the merged user is still searchable, the merge may not be complete yet. A successful response confirms the request was accepted, but the merge operation involves two steps: merging the profiles and then removing the source profile. Because of this, the <code class="language-plaintext highlighter-rouge">identifier_to_merge</code> profile may remain searchable in the dashboard for a short period after a successful response. This is expected behavior—wait a few minutes and then verify the merge is complete.</p>

<p>If the merged user still exists after several minutes, verify that the identifiers in your request are correct and belong to users in the same workspace as the API key used for the request.</p>

<p>You can <a href="/docs/assets/api/openapi/users_merge.yaml">download the OpenAPI document</a> and use it to validate schemas. To learn how, see <a href="/docs/api/openapi_schema_validation/">Use OpenAPI schemas for request validation</a>.</p>

</div>
