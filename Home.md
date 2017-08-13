
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

<html lang="en" xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head profile="http://www.w3.org/2006/03/hcard http://dublincore.org/documents/2008/08/04/dc-ht
ml/">
  <meta http-equiv="Content-Type" content="text/html; charset=us-ascii" />

  <title>Authentication service over TCP</title>

  <style type="text/css" title="Xml2Rfc (sans serif)">
  /*<![CDATA[*/
          a {
          text-decoration: none;
          }
      /* info code from SantaKlauss at http://www.madaboutstyle.com/tooltip2.html */
      a.info {
          /* This is the key. */
          position: relative;
          z-index: 24;
          text-decoration: none;
      }
      a.info:hover {
          z-index: 25;
          color: #FFF; background-color: #900;
      }
      a.info span { display: none; }
      a.info:hover span.info {
          /* The span will display just on :hover state. */
          display: block;
          position: absolute;
          font-size: smaller;
          top: 2em; left: -5em; width: 15em;
          padding: 2px; border: 1px solid #333;
          color: #900; background-color: #EEE;
          text-align: left;
      }
          a.smpl {
          color: black;
          }
          a:hover {
          text-decoration: underline;
          }
          a:active {
          text-decoration: underline;
          }
          address {
          margin-top: 1em;
          margin-left: 2em;
          font-style: normal;
          }
          body {
          color: black;
          font-family: verdana, helvetica, arial, sans-serif;
          font-size: 10pt;
          max-width: 55em;

          }
          cite {
          font-style: normal;
          }
          dd {
          margin-right: 2em;
          }
          dl {
          margin-left: 2em;
          }

          ul.empty {
          list-style-type: none;
          }
          ul.empty li {
          margin-top: .5em;
          }
          dl p {
          margin-left: 0em;
          }
          dt {
          margin-top: .5em;
          }
          h1 {
          font-size: 14pt;
          line-height: 21pt;
          page-break-after: avoid;
          }
          h1.np {
          page-break-before: always;
          }
          h1 a {
          color: #333333;
          }
          h2 {
          font-size: 12pt;
          line-height: 15pt;
          page-break-after: avoid;
          }
          h3, h4, h5, h6 {
          font-size: 10pt;
          page-break-after: avoid;
          }
          h2 a, h3 a, h4 a, h5 a, h6 a {
          color: black;
          }
          img {
          margin-left: 3em;
          }
          li {
          margin-left: 2em;
          margin-right: 2em;
          }
          ol {
          margin-left: 2em;
          margin-right: 2em;
          }
          ol p {
          margin-left: 0em;
          }
          p {
          margin-left: 2em;
          margin-right: 2em;
          }
          pre {
          margin-left: 3em;
          background-color: lightyellow;
          padding: .25em;
          }
          pre.text2 {
          border-style: dotted;
          border-width: 1px;
          background-color: #f0f0f0;
          width: 69em;
          }
          pre.inline {
          background-color: white;
          padding: 0em;
          }
          pre.text {
          border-style: dotted;
          border-width: 1px;
          background-color: #f8f8f8;
          width: 69em;
          }
          pre.drawing {
          border-style: solid;
          border-width: 1px;
          background-color: #f8f8f8;
          padding: 2em;
          }
          table {
          margin-left: 2em;
          }
          table.tt {
          vertical-align: top;
          }
          table.full {
          border-style: outset;
          border-width: 1px;
          }
          table.headers {
          border-style: outset;
          border-width: 1px;
          }
          table.tt td {
          vertical-align: top;
          }
          table.full td {
          border-style: inset;
          border-width: 1px;
          }
          table.tt th {
          vertical-align: top;
          }
          table.full th {
          border-style: inset;
          border-width: 1px;
          }
          table.headers th {
          border-style: none none inset none;
          border-width: 1px;
          }
          table.left {
          margin-right: auto;
          }
          table.right {
          margin-left: auto;
          }
          table.center {
          margin-left: auto;
          margin-right: auto;
          }
          caption {
          caption-side: bottom;
          font-weight: bold;
          font-size: 9pt;
          margin-top: .5em;
          }

          table.header {
          border-spacing: 1px;
          width: 95%;
          font-size: 10pt;
          color: white;
          }
          td.top {
          vertical-align: top;
          }
          td.topnowrap {
          vertical-align: top;
          white-space: nowrap;
          }
          table.header td {
          background-color: gray;
          width: 50%;
          }
          table.header a {
          color: white;
          }
          td.reference {
          vertical-align: top;
          white-space: nowrap;
          padding-right: 1em;
          }
          thead {
          display:table-header-group;
          }
          ul.toc, ul.toc ul {
          list-style: none;
          margin-left: 1.5em;
          margin-right: 0em;
          padding-left: 0em;
          }
          ul.toc li {
          line-height: 150%;
          font-weight: bold;
          font-size: 10pt;
          margin-left: 0em;
          margin-right: 0em;
          }
          ul.toc li li {
          line-height: normal;
          font-weight: normal;
          font-size: 9pt;
          margin-left: 0em;
          margin-right: 0em;
          }
          li.excluded {
          font-size: 0pt;
          }
          ul p {
          margin-left: 0em;
          }

          .comment {
          background-color: yellow;
          }
          .center {
          text-align: center;
          }
          .error {
          color: red;
          font-style: italic;
          font-weight: bold;
          }
          .figure {
          font-weight: bold;
          text-align: center;
          font-size: 9pt;
          }
          .filename {
          color: #333333;
          font-weight: bold;
          font-size: 12pt;
          line-height: 21pt;
          text-align: center;
          }
          .fn {
          font-weight: bold;
          }
          .hidden {
          display: none;
          }
          .left {
          text-align: left;
          }
          .right {
          text-align: right;
          }
          .title {
          color: #990000;
          font-size: 18pt;
          line-height: 18pt;
          font-weight: bold;
          text-align: center;
          margin-top: 36pt;
          }
          .vcardline {
          display: block;
          }
          .warning {
          font-size: 14pt;
          background-color: yellow;
          }


          @media print {
          .noprint {
                display: none;
          }

          a {
                color: black;
                text-decoration: none;
          }

          table.header {
                width: 90%;
          }

          td.header {
                width: 50%;
                color: black;
                background-color: white;
                vertical-align: top;
                font-size: 12pt;
          }

          ul.toc a::after {
                content: leader('.') target-counter(attr(href), page);
          }

          ul.ind li li a {
                content: target-counter(attr(href), page);
          }

          .print2col {
                column-count: 2;
                -moz-column-count: 2;
                column-fill: auto;
          }
          }

          @page {
          @top-left {
                   content: "Internet-Draft";
          }
          @top-right {
                   content: "December 2010";
          }
          @top-center {
                   content: "Abbreviated Title";
          }
          @bottom-left {
                   content: "Doe";
          }
          @bottom-center {
                   content: "Expires June 2011";
          }
          @bottom-right {
                   content: "[Page " counter(page) "]";
          }
          }

          @page:first {
                @top-left {
                  content: normal;
                }
                @top-right {
                  content: normal;
                }
                @top-center {
                  content: normal;
                }
          }
  /*]]>*/
  </style>

  <link href="#rfc.toc" rel="Contents"/>
<link href="#rfc.section.1" rel="Chapter" title="1 Introduction"/>
<link href="#rfc.section.1.1" rel="Chapter" title="1.1 Terminology"/>
<link href="#rfc.section.1.2" rel="Chapter" title="1.2 Goals"/>
<link href="#rfc.section.1.3" rel="Chapter" title="1.3 Services"/>
<link href="#rfc.section.1.4" rel="Chapter" title="1.4 Users and permissions"/>
<link href="#rfc.section.2" rel="Chapter" title="2 Protocol Overview"/>
<link href="#rfc.section.2.1" rel="Chapter" title="2.1 Syntax of the queries"/>
<link href="#rfc.section.2.1.1" rel="Chapter" title="2.1.1 Special characters"/>
<link href="#rfc.section.2.2" rel="Chapter" title="2.2 Types of queries"/>
<link href="#rfc.section.2.3" rel="Chapter" title="2.3 Reply data"/>
<link href="#rfc.section.2.3.1" rel="Chapter" title="2.3.1 Failures"/>
<link href="#rfc.section.2.3.2" rel="Chapter" title="2.3.2 Success"/>
<link href="#rfc.section.2.4" rel="Chapter" title="2.4 Queries descriptions"/>
<link href="#rfc.section.2.4.1" rel="Chapter" title="2.4.1 AUTH"/>
<link href="#rfc.section.2.4.2" rel="Chapter" title="2.4.2 USER HAS ACCESS TO"/>
<link href="#rfc.section.2.4.3" rel="Chapter" title="2.4.3 GROUP ADD"/>
<link href="#rfc.section.2.4.4" rel="Chapter" title="2.4.4 GROUP REMOVE"/>
<link href="#rfc.section.2.4.5" rel="Chapter" title="2.4.5 GROUP LIST"/>
<link href="#rfc.section.2.4.6" rel="Chapter" title="2.4.6 GROUP LIST PERMS"/>
<link href="#rfc.section.2.4.7" rel="Chapter" title="2.4.7 GROUP GET PERM"/>
<link href="#rfc.section.2.4.8" rel="Chapter" title="2.4.8 USER LIST"/>
<link href="#rfc.section.2.4.9" rel="Chapter" title="2.4.9 USER ADD"/>
<link href="#rfc.section.2.4.10" rel="Chapter" title="2.4.10 USER REMOVE"/>
<link href="#rfc.section.2.4.11" rel="Chapter" title="2.4.11 USER ADD GROUP"/>
<link href="#rfc.section.2.4.12" rel="Chapter" title="2.4.12 USER REMOVE GROUP"/>
<link href="#rfc.section.2.4.13" rel="Chapter" title="2.4.13 USER LIST GROUP"/>
<link href="#rfc.section.2.4.14" rel="Chapter" title="2.4.14 USER CHANGE PASSWORD"/>
<link href="#rfc.section.3" rel="Chapter" title="3 Permissions"/>
<link href="#rfc.references" rel="Chapter" title="4 References"/>
<link href="#rfc.references.1" rel="Chapter" title="4.1 Normative References"/>
<link href="#rfc.references.2" rel="Chapter" title="4.2 Informative References"/>
<link href="#rfc.authors" rel="Chapter"/>


  <meta name="generator" content="xml2rfc version 2.5.2 - http://tools.ietf.org/tools/xml2rfc"
/>
  <link rel="schema.dct" href="http://purl.org/dc/terms/" />

  <meta name="dct.creator" content="Poulet, A." />
  <meta name="dct.identifier" content="urn:ietf:id:auth-service" />
  <meta name="dct.issued" scheme="ISO8601" content="2017-8-11" />
  <meta name="dct.abstract" content="This standard aims to create a secure and simple user auth
entication process and verification of her permissions on the resources of an organization.  It
 is similar to the LDAP in this context, but much simplier." />
  <meta name="description" content="This standard aims to create a secure and simple user authe
ntication process and verification of her permissions on the resources of an organization.  It
is similar to the LDAP in this context, but much simplier." />

</head>

<body>

  <table class="header">
    <tbody>

        <tr>
  <td class="left">Network Working Group</td>
  <td class="right">A. Poulet</td>
</tr>
<tr>
  <td class="left">Internet-Draft</td>
  <td class="right">University of Kent</td>
</tr>
<tr>
  <td class="left">Intended status: Informational</td>
  <td class="right">August 11, 2017</td>
</tr>
<tr>
  <td class="left">Expires: February 12, 2018</td>
  <td class="right"></td>
</tr>


    </tbody>
  </table>

  <p class="title">Authentication service over TCP<br />
  <span class="filename">auth-service</span></p>

  <h1 id="rfc.abstract">
  <a href="#rfc.abstract">Abstract</a>
</h1>
<p>This standard aims to create a secure and simple user authentication process and verificatio
n of her permissions on the resources of an organization.  It is similar to the LDAP in this co
ntext, but much simplier.</p>
<h1 id="rfc.status">
  <a href="#rfc.status">Status of This Memo</a>
</h1>
<p>This Internet-Draft is submitted in full conformance with the provisions of BCP 78 and BCP 7
9.</p>
<p>Internet-Drafts are working documents of the Internet Engineering Task Force (IETF).  Note t
hat other groups may also distribute working documents as Internet-Drafts.  The list of current
 Internet-Drafts is at http://datatracker.ietf.org/drafts/current/.</p>
<p>Internet-Drafts are draft documents valid for a maximum of six months and may be updated, re
placed, or obsoleted by other documents at any time.  It is inappropriate to use Internet-Draft
s as reference material or to cite them other than as "work in progress."</p>
<p>This Internet-Draft will expire on February 12, 2018.</p>
<h1 id="rfc.copyrightnotice">
  <a href="#rfc.copyrightnotice">Copyright Notice</a>
</h1>
<p>Copyright (c) 2017 IETF Trust and the persons identified as the document authors.  All right
s reserved.</p>
<p>This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Do
cuments (http://trustee.ietf.org/license-info) in effect on the date of publication of this doc
ument.  Please review these documents carefully, as they describe your rights and restrictions
with respect to this document.  Code Components extracted from this document must include Simpl
ified BSD License text as described in Section 4.e of the Trust Legal Provisions and are provid
ed without warranty as described in the Simplified BSD License.</p>
<h1 id="rfc.section.1"><a href="#rfc.section.1">1.</a> <a href="#introduction" id="introduction
">Introduction</a></h1>
<h1 id="rfc.section.1.1"><a href="#rfc.section.1.1">1.1.</a> <a href="#terminology" id="termino
logy">Terminology</a></h1>
<p id="rfc.section.1.1.p.1">In this document, the key words &#8220;MUST&#8221;, &#8220;MUST NOT
&#8221;, &#8220;REQUIRED&#8221;, &#8220;SHALL&#8221;, &#8220;SHALL NOT&#8221;, &#8220;SHOULD&#8
221;, &#8220;SHOULD NOT&#8221;, &#8220;RECOMMENDED&#8221;, &#8220;MAY&#8221;, and &#8220;OPTION
AL&#8221; are to be interpreted as described in BCP 14, RFC 2119 <a href="#RFC2119">[RFC2119]</
a>.</p>
<p/>

<ul>
  <li>client: A TCP endpoint that MUST connect to the Auth service.</li>
  <li>server: A TCP endpoint that MUST receive connection from clients.</li>
  <li>secure client: A client connected using SSL.</li>
  <li>secure server: A server using SSL.</li>
  <li>query: Messages sent to the server by the client.</li>
  <li>reply: Messages returned after a query from the server to the client.</li>
</ul>
<h1 id="rfc.section.1.2"><a href="#rfc.section.1.2">1.2.</a> <a href="#goals" id="goals">Goals<
/a></h1>
<p id="rfc.section.1.2.p.1">In lots of projects it is required to have a authentication system,
 in order to authorize users to do some actions, and identify them for logging purposes. This i
s a critical security issue because an error in it cost money, trust, and privacy. Furthermore,
 it is very interesting for some parties to have a centralized authentication system shared for
 several services.</p>
<p id="rfc.section.1.2.p.2">The goal of the Auth service is to provide a clear, secure, and sim
ple authentication interface and authorization manager. It is a TCP server that SHOULD provide
a SSL connection, on which an user must be able to authenticate, and request access to a resour
ce.</p>
<p id="rfc.section.1.2.p.3">The Auth service does not intend to replace security check on the s
ervices that use it. It is an annular similar to the LDAP services, but using a much simpler qu
ery language and installation.</p>
<h1 id="rfc.section.1.3"><a href="#rfc.section.1.3">1.3.</a> <a href="#services" id="services">
Services</a></h1>
<p id="rfc.section.1.3.p.1">The Auth service provides two mains features: The authentication of
 user and the permissions management of the resources, based on the access of a user.</p>
<h1 id="rfc.section.1.4"><a href="#rfc.section.1.4">1.4.</a> <a href="#users-and-permissions" i
d="users-and-permissions">Users and permissions</a></h1>
<p id="rfc.section.1.4.p.1">The users SHOULD BE identified using a couple username and password
.  They MUST also belong to groups. Those groups MUST have a list of permissions.  A permission
 MUST be a couple of resource and right.</p>
<h1 id="rfc.section.2"><a href="#rfc.section.2">2.</a> <a href="#protocol-overview" id="protoco
l-overview">Protocol Overview</a></h1>
<h1 id="rfc.section.2.1"><a href="#rfc.section.2.1">2.1.</a> <a href="#syntax-of-the-queries" i
d="syntax-of-the-queries">Syntax of the queries</a></h1>
<p id="rfc.section.2.1.p.1">Queries MUST follow the grammar defined bellow:</p>
<pre>
SEP          = ":"
WORD_FIRST   = &lt;any alphanumeric ASCII character&gt;
WORD_ANY     = WORD_FIRST / &lt;ASCII US, unit separator, underscore&gt; / "-"
WORD         = WORD_FIRST WORD_ANY *
ANY          = &lt;any unicode character&gt;
ANY_STR      = ANY ANY *
SPACE        = &lt;ASCII SP, space&gt;

PARAMETERS   = ( WORD SPACE ) * ( ANY_STR ) ?
QUERY_WORDS  = WORD SPACE ( WORD SPACE ) *
QUERY        = QUERY_WORDS ( SEP PARAMETERS ) ?

JSON         = &lt;Json object, defined in RFC7159&gt; / "\"" ANY_STR "\""
SUCCESS      = "success"
FAILURE      = "failure"
SUCCESS_DATA = ( SPACE JSON ) ?
FAILURE_DATA = ( SPACE ANY * ) ?
REPLY        = ( SUCCESS SUCCESS_DATA / FAILURE FAILURE_DATA )
</pre>
<h1 id="rfc.section.2.1.1"><a href="#rfc.section.2.1.1">2.1.1.</a> <a href="#special-characters
" id="special-characters">Special characters</a></h1>
<p id="rfc.section.2.1.1.p.1">There are some special characters that MUST have a special behavi
our in the server:</p>
<p/>

<ul>
  <li><samp>\*</samp>: it MUST match with &#8220;any string&#8221;. It is for the query <samp>U
SER HAS ACCESS TO</samp> and <samp>USER GET PERM</samp>. Example: if a path <samp>/public*</sam
p> is defined, <samp>USER HAS ACCESS TO : user /public/any</samp> must matches.</li>
  <li><samp>$</samp>: it MUST match with &#8220;any word&#8221;, with the same behaviour than <
samp>\*</samp></li>
  <li><samp>~</samp>: it MUST be replaced with the username of the current authenticated user w
hen matching queries. Example: <samp>/public/~/\*</samp> for the user &#8220;root&#8221; is equ
al to <samp>/public/root/\*</samp>.</li>
  <li><samp>\a</samp>: it SHOULD be replaced with the username of the current authenticated use
r when writing the query.</li>
</ul>
<h1 id="rfc.section.2.2"><a href="#rfc.section.2.2">2.2.</a> <a href="#types-of-queries" id="ty
pes-of-queries">Types of queries</a></h1>
<p id="rfc.section.2.2.p.1">There are 3 mains types of query: AUTH, USER, GROUP.  They begin wi
th the associated word.  Other queries MAY be added to extend the language but they MUST NOT be
gin with AUTH, USER, or GROUP.</p>
<h1 id="rfc.section.2.3"><a href="#rfc.section.2.3">2.3.</a> <a href="#reply-data" id="reply-da
ta">Reply data</a></h1>
<h1 id="rfc.section.2.3.1"><a href="#rfc.section.2.3.1">2.3.1.</a> <a href="#failures" id="fail
ures">Failures</a></h1>
<p id="rfc.section.2.3.1.p.1">If the query fails, a string that describes the problem MAY also
be added.  There is 3 reasons of failures:</p>
<p/>

<ol>
  <li>The client is not connected (no AUTH query has been successful)</li>
  <li>The query contains an error (missing : for example)</li>
  <li>The query returns a boolean &#8220;success&#8221; or &#8220;failure&#8221;</li>
</ol>
<h1 id="rfc.section.2.3.2"><a href="#rfc.section.2.3.2">2.3.2.</a> <a href="#success" id="succe
ss">Success</a></h1>
<p id="rfc.section.2.3.2.p.1">If the query returns a success, it is sometimes followed by a Jso
n object, for the read operations (such as USER LIST, etc.).</p>
<h1 id="rfc.section.2.4"><a href="#rfc.section.2.4">2.4.</a> <a href="#queries-descriptions" id
="queries-descriptions">Queries descriptions</a></h1>
<p id="rfc.section.2.4.p.1">In the replies, we only handle success data and boolean replies.  F
ailure MAY occurs in any reply for the same reasons.</p>
<p id="rfc.section.2.4.p.2">There are 3 replies possible:</p>
<p/>

<ol>
  <li>Boolean: either &#8220;success&#8221; or &#8220;failure&#8221;. A failure MAY not be an e
rror of syntax or connection.</li>
  <li>None: &#8220;success&#8221; or &#8220;failure&#8221;. A failure MUST be an error of synta
x or connection.</li>
  <li>Specified: other replies MAY be a failure (like None) but the &#8220;success&#8221; reply
 is followed by more data.</li>
</ol>
<h1 id="rfc.section.2.4.1"><a href="#rfc.section.2.4.1">2.4.1.</a> <a href="#auth" id="auth">AU
TH</a></h1>
<p id="rfc.section.2.4.1.p.1">Query: <samp>AUTH</samp></p>
<p id="rfc.section.2.4.1.p.2">Parameters: <samp>&lt;username&gt; &lt;password&gt;</samp></p>
<p id="rfc.section.2.4.1.p.3">Replies: Boolean</p>
<p id="rfc.section.2.4.1.p.4">Example: <samp>AUTH : root toor</samp></p>
<h1 id="rfc.section.2.4.2"><a href="#rfc.section.2.4.2">2.4.2.</a> <a href="#user-has-access-to
" id="user-has-access-to">USER HAS ACCESS TO</a></h1>
<p id="rfc.section.2.4.2.p.1">Query: USER HAS ACCESS TO</p>
<p id="rfc.section.2.4.2.p.2">Parameters: <samp>&lt;username&gt; &lt;perm&gt; &lt;resource&gt;<
/samp></p>
<p id="rfc.section.2.4.2.p.3">Replies: Boolean</p>
<p id="rfc.section.2.4.2.p.4">Example: <samp>USER HAS ACCESS TO : root write https://url/some/p
ath</samp></p>
<h1 id="rfc.section.2.4.3"><a href="#rfc.section.2.4.3">2.4.3.</a> <a href="#group-add" id="gro
up-add">GROUP ADD</a></h1>
<p id="rfc.section.2.4.3.p.1">Query: <samp>GROUP ADD</samp></p>
<p id="rfc.section.2.4.3.p.2">Parameters: <samp>&lt;group&gt; &lt;perm&gt; &lt;resource&gt;</sa
mp></p>
<p id="rfc.section.2.4.3.p.3">Replies: None</p>
<p id="rfc.section.2.4.3.p.4">Example: <samp>GROUP ADD : guest read /public*</samp></p>
<h1 id="rfc.section.2.4.4"><a href="#rfc.section.2.4.4">2.4.4.</a> <a href="#group-remove" id="
group-remove">GROUP REMOVE</a></h1>
<p id="rfc.section.2.4.4.p.1">Query: <samp>GROUP REMOVE</samp></p>
<p id="rfc.section.2.4.4.p.2">Parameters: <samp>&lt;group&gt;</samp></p>
<p id="rfc.section.2.4.4.p.3">Replies: None</p>
<p id="rfc.section.2.4.4.p.4">Example: <samp>GROUP REMOVE : guest</samp></p>
<h1 id="rfc.section.2.4.5"><a href="#rfc.section.2.4.5">2.4.5.</a> <a href="#group-list" id="gr
oup-list">GROUP LIST</a></h1>
<p id="rfc.section.2.4.5.p.1">Query: <samp>GROUP LIST</samp></p>
<p id="rfc.section.2.4.5.p.2">Replies: an array of groups, quoted <samp>success ["root", "admin
"]</samp></p>
<p id="rfc.section.2.4.5.p.3">Example: `GROUP LIST</p>
<h1 id="rfc.section.2.4.6"><a href="#rfc.section.2.4.6">2.4.6.</a> <a href="#group-list-perms"
id="group-list-perms">GROUP LIST PERMS</a></h1>
<p id="rfc.section.2.4.6.p.1">Query: <samp>GROUP LIST PERMS</samp></p>
<p id="rfc.section.2.4.6.p.2">Parameters: <samp>&lt;group&gt;</samp></p>
<p id="rfc.section.2.4.6.p.3">Replies: an associated array of resources and rights <samp>succes
s {"/private" =&gt; "write", "/public" =&gt; "read"}</samp></p>
<p id="rfc.section.2.4.6.p.4">Example: <samp>GROUP LIST PERMS : guest</samp></p>
<h1 id="rfc.section.2.4.7"><a href="#rfc.section.2.4.7">2.4.7.</a> <a href="#group-get-perm" id
="group-get-perm">GROUP GET PERM</a></h1>
<p id="rfc.section.2.4.7.p.1">Query: GROUP GET PERM</p>
<p id="rfc.section.2.4.7.p.2">Parameters: <samp>&lt;group&gt; &lt;resource&gt;</samp></p>
<p id="rfc.section.2.4.7.p.3">Reply: a right (permission value) quoted <samp>success "write"</s
amp></p>
<p id="rfc.section.2.4.7.p.4">Example: <samp>GROUP GET PERM : guest /public/some</samp></p>
<p id="rfc.section.2.4.7.p.5">Example: <samp>GROUP GET PERM : guest /private/some</samp></p>
<h1 id="rfc.section.2.4.8"><a href="#rfc.section.2.4.8">2.4.8.</a> <a href="#user-list" id="use
r-list">USER LIST</a></h1>
<p id="rfc.section.2.4.8.p.1">Query: USER LIST</p>
<p id="rfc.section.2.4.8.p.2">Replies: an array of users, quoted <samp>success ["root", "guest"
]</samp></p>
<p id="rfc.section.2.4.8.p.3">Example: <samp>USER LIST</samp></p>
<h1 id="rfc.section.2.4.9"><a href="#rfc.section.2.4.9">2.4.9.</a> <a href="#user-add" id="user
-add">USER ADD</a></h1>
<p id="rfc.section.2.4.9.p.1">Query: USER ADD</p>
<p id="rfc.section.2.4.9.p.2">Parameters: <samp>&lt;username&gt; &lt;password&gt;</samp></p>
<p id="rfc.section.2.4.9.p.3">Replies: None</p>
<p id="rfc.section.2.4.9.p.4">Example: <samp>USER ADD : guestuser guestpassword</samp></p>
<h1 id="rfc.section.2.4.10"><a href="#rfc.section.2.4.10">2.4.10.</a> <a href="#user-remove" id
="user-remove">USER REMOVE</a></h1>
<p id="rfc.section.2.4.10.p.1">Query: USER REMOVE</p>
<p id="rfc.section.2.4.10.p.2">Parameters: <samp>&lt;username&gt;</samp></p>
<p id="rfc.section.2.4.10.p.3">Replies: None</p>
<p id="rfc.section.2.4.10.p.4">Example: <samp>USER REMOVE guestuser</samp></p>
<h1 id="rfc.section.2.4.11"><a href="#rfc.section.2.4.11">2.4.11.</a> <a href="#user-add-group"
 id="user-add-group">USER ADD GROUP</a></h1>
<p id="rfc.section.2.4.11.p.1">Query: USER ADD GROUP</p>
<p id="rfc.section.2.4.11.p.2">Parameters: <samp>&lt;username&gt; &lt;group&gt;</samp></p>
<p id="rfc.section.2.4.11.p.3">Replies: None</p>
<p id="rfc.section.2.4.11.p.4">Example: <samp>USER ADD GROUP : guestuser guest</samp></p>
<h1 id="rfc.section.2.4.12"><a href="#rfc.section.2.4.12">2.4.12.</a> <a href="#user-remove-gro
up" id="user-remove-group">USER REMOVE GROUP</a></h1>
<p id="rfc.section.2.4.12.p.1">Query: USER REMOVE GROUP</p>
<p id="rfc.section.2.4.12.p.2">Parameters: <samp>&lt;username&gt; &lt;group&gt;</samp></p>
<p id="rfc.section.2.4.12.p.3">Replies: None</p>
<p id="rfc.section.2.4.12.p.4">Example: <samp>USER REMOVE GROUP : guestuser guest</samp></p>
<h1 id="rfc.section.2.4.13"><a href="#rfc.section.2.4.13">2.4.13.</a> <a href="#user-list-group
" id="user-list-group">USER LIST GROUP</a></h1>
<p id="rfc.section.2.4.13.p.1">Query: USER LIST GROUP</p>
<p id="rfc.section.2.4.13.p.2">Parameters: <samp>&lt;username&gt;</samp></p>
<p id="rfc.section.2.4.13.p.3">Replies: an array of groups, quoted <samp>success ["root", "admi
n"]</samp></p>
<p id="rfc.section.2.4.13.p.4">Example: <samp>USER LIST GROUP : guestuser</samp></p>
<h1 id="rfc.section.2.4.14"><a href="#rfc.section.2.4.14">2.4.14.</a> <a href="#user-change-pas
sword" id="user-change-password">USER CHANGE PASSWORD</a></h1>
<p id="rfc.section.2.4.14.p.1">Query: USER CHANGE PASSWORD</p>
<p id="rfc.section.2.4.14.p.2">Parameters: <samp>&lt;username&gt; &lt;newpassword&gt;</samp></p
>
<p id="rfc.section.2.4.14.p.3">Replies: None</p>
<p id="rfc.section.2.4.14.p.4">Example: <samp>USER CHANGE PASSWORD : guest newguestpassword</sa
mp></p>
<h1 id="rfc.section.3"><a href="#rfc.section.3">3.</a> <a href="#permissions" id="permissions">
Permissions</a></h1>
<p id="rfc.section.3.p.1">Any connected user can send queries to the server, which MUST respond
 with &#8220;success&#8221; or &#8220;failure&#8221;. It might be a &#8220;failure&#8221; becau
se the user might not have the correct rights on the server.</p>
<p id="rfc.section.3.p.2">When the server receive a query from a connected user, it MUST verify
 if the user has access to this query.</p>
<p id="rfc.section.3.p.3">We RECOMMEND to manage the permissions by verifying that the user has
 access to the resource equal to the query with &#8220;write&#8221;. Thus the server whould exe
cute a operation very similar to &#8220;USER AS ACCESS TO : connected_user_name QUERY&#8221;.</
p>
<h1 id="rfc.references"><a href="#rfc.references">4.</a> References</h1>
<h1 id="rfc.references.1"><a href="#rfc.references.1">4.1.</a> Normative References</h1>
<table>
  <tbody>
    <tr>
      <td class="reference">
        <b id="RFC2119">[RFC2119]</b>
      </td>
      <td class="top"><a>Bradner, S.</a>, "<a href="http://tools.ietf.org/html/rfc2119">Key wor
ds for use in RFCs to Indicate Requirement Levels</a>", BCP 14, RFC 2119, DOI 10.17487/RFC2119,
 March 1997.</td>
    </tr>
  </tbody>
</table>
<h1 id="rfc.references.2"><a href="#rfc.references.2">4.2.</a> Informative References</h1>
<table>
  <tbody>
    <tr>
      <td class="reference">
        <b id="RFC7159">[RFC7159]</b>
      </td>
      <td class="top"><a>Bray, T.</a>, "<a href="http://tools.ietf.org/html/rfc7159">The JavaSc
ript Object Notation (JSON) Data Interchange Format</a>", RFC 7159, DOI 10.17487/RFC7159, March
 2014.</td>
    </tr>
  </tbody>
</table>
<h1 id="rfc.authors">
  <a href="#rfc.authors">Author's Address</a>
</h1>
<div class="avoidbreak">
  <address class="vcard">
        <span class="vcardline">
          <span class="fn">Arthur Poulet</span>
          <span class="n hidden">
                <span class="family-name">Poulet</span>
          </span>
        </span>
        <span class="org vcardline">University of Kent</span>
        <span class="adr">

          <span class="vcardline">
                <span class="locality"></span>
                <span class="region"></span>
                <span class="code"></span>
          </span>
          <span class="country-name vcardline"></span>
        </span>
        <span class="vcardline">EMail: <a href="mailto:agp8@kent.ac.uk">agp8@kent.ac.uk</a></span>

  </address>
</div>

  <hr class="noprint" />
  <h1 class="np" id="rfc.toc"><a href="#rfc.toc">Table of Contents</a></h1>
  <ul class="toc">

        <li>1.   <a href="#rfc.section.1">Introduction</a></li>
<ul><li>1.1.   <a href="#rfc.section.1.1">Terminology</a></li>
<li>1.2.   <a href="#rfc.section.1.2">Goals</a></li>
<li>1.3.   <a href="#rfc.section.1.3">Services</a></li>
<li>1.4.   <a href="#rfc.section.1.4">Users and permissions</a></li>
</ul><li>2.   <a href="#rfc.section.2">Protocol Overview</a></li>
<ul><li>2.1.   <a href="#rfc.section.2.1">Syntax of the queries</a></li>
<ul><li>2.1.1.   <a href="#rfc.section.2.1.1">Special characters</a></li>
</ul><li>2.2.   <a href="#rfc.section.2.2">Types of queries</a></li>
<li>2.3.   <a href="#rfc.section.2.3">Reply data</a></li>
<ul><li>2.3.1.   <a href="#rfc.section.2.3.1">Failures</a></li>
<li>2.3.2.   <a href="#rfc.section.2.3.2">Success</a></li>
</ul><li>2.4.   <a href="#rfc.section.2.4">Queries descriptions</a></li>
<ul><li>2.4.1.   <a href="#rfc.section.2.4.1">AUTH</a></li>
<li>2.4.2.   <a href="#rfc.section.2.4.2">USER HAS ACCESS TO</a></li>
<li>2.4.3.   <a href="#rfc.section.2.4.3">GROUP ADD</a></li>
<li>2.4.4.   <a href="#rfc.section.2.4.4">GROUP REMOVE</a></li>
<li>2.4.5.   <a href="#rfc.section.2.4.5">GROUP LIST</a></li>
<li>2.4.6.   <a href="#rfc.section.2.4.6">GROUP LIST PERMS</a></li>
<li>2.4.7.   <a href="#rfc.section.2.4.7">GROUP GET PERM</a></li>
<li>2.4.8.   <a href="#rfc.section.2.4.8">USER LIST</a></li>
<li>2.4.9.   <a href="#rfc.section.2.4.9">USER ADD</a></li>
<li>2.4.10.   <a href="#rfc.section.2.4.10">USER REMOVE</a></li>
<li>2.4.11.   <a href="#rfc.section.2.4.11">USER ADD GROUP</a></li>
<li>2.4.12.   <a href="#rfc.section.2.4.12">USER REMOVE GROUP</a></li>
<li>2.4.13.   <a href="#rfc.section.2.4.13">USER LIST GROUP</a></li>
<li>2.4.14.   <a href="#rfc.section.2.4.14">USER CHANGE PASSWORD</a></li>
</ul></ul><li>3.   <a href="#rfc.section.3">Permissions</a></li>
<li>4.   <a href="#rfc.references">References</a></li>
<ul><li>4.1.   <a href="#rfc.references.1">Normative References</a></li>
<li>4.2.   <a href="#rfc.references.2">Informative References</a></li>
</ul><li><a href="#rfc.authors">Author's Address</a></li>


  </ul>



</body>
</html>
