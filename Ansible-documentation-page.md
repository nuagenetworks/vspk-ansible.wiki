<div class="section" id="nuage-vspk-manage-nuage-vsp-environments">
<span id="nuage-vspk"></span><h1>nuage_vspk - Manage Nuage VSP environments<a class="headerlink" href="#nuage-vspk-manage-nuage-vsp-environments" title="Permalink to this headline">¶</a></h1>
<div class="versionadded">
<p><span class="versionmodified">New in version 2.2.</span></p>
</div>
<div class="contents local topic" id="contents">
<ul class="simple">
<li><a class="reference internal" href="#synopsis" id="id1">Synopsis</a></li>
<li><a class="reference internal" href="#requirements-on-host-that-executes-module" id="id2">Requirements (on host that executes module)</a></li>
<li><a class="reference internal" href="#options" id="id3">Options</a></li>
<li><a class="reference internal" href="#examples" id="id4">Examples</a></li>
<li><a class="reference internal" href="#return-values" id="id5">Return Values</a></li>
<li><a class="reference internal" href="#notes" id="id6">Notes</a><ul>
<li><a class="reference internal" href="#status" id="id7">Status</a></li>
<li><a class="reference internal" href="#support" id="id8">Support</a></li>
</ul>
</li>
</ul>
</div>
<div class="section" id="synopsis">
<h2><a class="toc-backref" href="#id1">Synopsis</a><a class="headerlink" href="#synopsis" title="Permalink to this headline">¶</a></h2>
<ul class="simple">
<li>Manage or find Nuage VSP entities, this includes create, update, delete, assign, unassign and find, with all supported properties.</li>
</ul>
</div>
<div class="section" id="requirements-on-host-that-executes-module">
<h2><a class="toc-backref" href="#id2">Requirements (on host that executes module)</a><a class="headerlink" href="#requirements-on-host-that-executes-module" title="Permalink to this headline">¶</a></h2>
<blockquote>
<div><ul class="simple">
<li>Supports Nuage VSP 4.0Rx</li>
<li>Proper VSPK-Python installed for your Nuage version</li>
<li>Tested with VSP 4.0R7 and VSPK-Python 4.0.7</li>
</ul>
</div></blockquote>
</div>
<div class="section" id="options">
<h2><a class="toc-backref" href="#id3">Options</a><a class="headerlink" href="#options" title="Permalink to this headline">¶</a></h2>
<table border=1 cellpadding=4>
<tr>
<th class="head">parameter</th>
<th class="head">required</th>
<th class="head">default</th>
<th class="head">choices</th>
<th class="head">comments</th>
</tr>
        <tr>
<td>api_enterprise<br/><div style="font-size: small;"></div></td>
<td>yes</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The enterprise to connect to the Nuage VSP environment (example csp).</div></td></tr>
        <tr>
<td>api_password<br/><div style="font-size: small;"></div></td>
<td>yes</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The password to connect to the Nuage VSP environment (example csproot).</div></td></tr>
        <tr>
<td>api_url<br/><div style="font-size: small;"></div></td>
<td>yes</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The URL to connect to the Nuage VSP environment (example https://10.0.0.1:8443).</div></td></tr>
        <tr>
<td>api_username<br/><div style="font-size: small;"></div></td>
<td>yes</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The username to connect to the Nuage VSP environment (example csproot).</div></td></tr>
        <tr>
<td>command<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul><li>find</li><li>change_password</li></ul></td>
    <td><div>Specifies a command to be executed.</div><div>With <em>command=find</em>, if <em>parent_id</em> and <em>parent_type</em> are defined, it will only search within the parent. Otherwise, if allowed, will search in the root object.</div><div>With <em>command=find</em>, if <em>id</em> is specified, it will only return the single entity matching the id.</div><div>With <em>command=find</em>, otherwise, if <em>match_filter</em> is define, it will use that filter to search.</div><div>With <em>command=find</em>, otherwise, if <em>properties</em> are defined, it will do an AND search using all properties.</div><div>With <em>command=change_password</em>, a password of a user can be changed. Warning - In case the password is the same as the existing, it will throw an error.</div><div>Either <em>state</em> or <em>command</em> needs to be defined, both can not be defined at the same time.</div></td></tr>
        <tr>
<td>id<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The ID of the entity you want to work on.</div><div>In combination with <em>command=find</em>, it will only return the single entity.</div><div>In combination with <em>state</em>, it will either update or delete this entity.</div><div>Will take precedence over <em>match_filter</em> and <em>properties</em> whenever an entity needs to be found.</div></td></tr>
        <tr>
<td>match_filter<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul></ul></td>
    <td><div>A filter used when looking (both in <em>command</em> and <em>state</em> for entities, in the format the Nuage VSP API expects.</div><div>If <em>match_filter</em> is defined, it will take precedence over the <em>properties</em>, but not on the <em>id</em></div></td></tr>
        <tr>
<td>parent_id<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The ID of the parent of the entity you want to work on.</div><div>When <em>state</em> is specified, the entity will be gathered from this parent, if it exists, unless an <em>id</em> is specified.</div><div>When <em>command=find</em> is specified, the entity will be searched for in this parent, unless an <em>id</em> is specified.</div><div>If specified, <em>parent_type</em> also needs to be specified.</div></td></tr>
        <tr>
<td>parent_type<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The type of parent the ID is specified for (example Enterprise).</div><div>This should match the objects CamelCase class name in VSPK-Python.</div><div>This Class name can be found on <a href='https://nuagenetworks.github.io/vspkdoc/html/index.html'>https://nuagenetworks.github.io/vspkdoc/html/index.html</a>.</div><div>If specified, <em>parent_id</em> also needs to be specified.</div></td></tr>
        <tr>
<td>properties<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul></ul></td>
    <td><div>Properties are the key, value pairs of the different properties an entity has.</div><div>If no <em>id</em> and no <em>match_filter</em> is specified, these are used to find or determine if the entity exists.</div></td></tr>
        <tr>
<td>state<br/><div style="font-size: small;"></div></td>
<td>no</td>
<td></td>
    <td><ul><li>present</li><li>absent</li></ul></td>
    <td><div>Specifies the desired state of the entity.</div><div>If <em>state=present</em>, in case the entity already exists, will update the entity if it is needed.</div><div>If <em>state=present</em>, in case the relationship with the parent is a member relationship, will assign the entity as a member of the parent, if needed.</div><div>If <em>state=absent</em>, in case the relationship with the parent is a member relationship, will unassign the entity as a member of the parent, if needed.</div><div>Either <em>state</em> or <em>command</em> needs to be defined, both can not be defined at the same time.</div></td></tr>
        <tr>
<td>type<br/><div style="font-size: small;"></div></td>
<td>yes</td>
<td></td>
    <td><ul></ul></td>
    <td><div>The type of entity you want to work on (example Enterprise).</div><div>This should match the objects CamelCase class name in VSPK-Python.</div><div>This Class name can be found on <a href='https://nuagenetworks.github.io/vspkdoc/html/index.html'>https://nuagenetworks.github.io/vspkdoc/html/index.html</a>.</div></td></tr>
    </table>
</br></div>
<div class="section" id="examples">
<h2><a class="toc-backref" href="#id4">Examples</a><a class="headerlink" href="#examples" title="Permalink to this headline">¶</a></h2>
<blockquote>
<div><div class="highlight-YAML+Jinja"><div class="highlight"><pre><span></span><span class="c1"># This can be executed as a single role, with the following vars</span>
<span class="c1"># vars:</span>
<span class="c1">#   nuage_api_username: csproot</span>
<span class="c1">#   nuage_api_password: csproot</span>
<span class="c1">#   nuage_api_enterprise: csp</span>
<span class="c1">#   nuage_api_url: https://10.0.0.254:8443</span>
<span class="c1">#   enterprise_name: Ansible-Enterprise</span>
<span class="c1">#   enterprise_new_name: Ansible-Updated-Enterprise</span>

<span class="c1"># Creating a new enterprise</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Create Enterprise</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">present</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">enterprise_name</span> <span class="cp">}}</span><span class="s">-basic&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">register</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_enterprise</span>

<span class="c1"># Checking if an Enterprise with the new name already exists</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Check if an Enterprise exists with the new name</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">command</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">find</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">enterprise_new_name</span> <span class="cp">}}</span><span class="s">-basic&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">ignore_errors</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">yes</span>
  <span class="l l-Scalar l-Scalar-Plain">register</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_check_enterprise</span>

<span class="c1"># Updating an enterprise&#39;s name</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Update Enterprise name</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_enterprise.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">present</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">enterprise_new_name</span> <span class="cp">}}</span><span class="s">-basic&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">when</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_check_enterprise | failed</span>

<span class="c1"># Creating a User in an Enterprise</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Create admin user</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">User</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_enterprise.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">present</span>
    <span class="l l-Scalar l-Scalar-Plain">match_filter</span><span class="p p-Indicator">:</span> <span class="s">&quot;userName</span><span class="nv"> </span><span class="s">==</span><span class="nv"> </span><span class="s">&#39;ansible-admin&#39;&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">email</span><span class="p p-Indicator">:</span> <span class="s">&quot;ansible@localhost.local&quot;</span>
      <span class="l l-Scalar l-Scalar-Plain">first_name</span><span class="p p-Indicator">:</span> <span class="s">&quot;Ansible&quot;</span>
      <span class="l l-Scalar l-Scalar-Plain">last_name</span><span class="p p-Indicator">:</span> <span class="s">&quot;Admin&quot;</span>
      <span class="l l-Scalar l-Scalar-Plain">password</span><span class="p p-Indicator">:</span> <span class="s">&quot;ansible-password&quot;</span>
      <span class="l l-Scalar l-Scalar-Plain">user_name</span><span class="p p-Indicator">:</span> <span class="s">&quot;ansible-admin&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">register</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_user</span>

<span class="c1"># Updating password for User</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Update admin password</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">User</span>
    <span class="l l-Scalar l-Scalar-Plain">id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_user.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">command</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">change_password</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">password</span><span class="p p-Indicator">:</span> <span class="s">&quot;ansible-new-password&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">ignore_errors</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">yes</span>

<span class="c1"># Finding a group in an enterprise</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Find Administrators group in Enterprise</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Group</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_enterprise.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">command</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">find</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="s">&quot;Administrators&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">register</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_group</span>

<span class="c1"># Assign the user to the group</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Assign admin user to administrators</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">User</span>
    <span class="l l-Scalar l-Scalar-Plain">id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_user.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_group.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Group</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">present</span>

<span class="c1"># Creating multiple DomainTemplates</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Create multiple DomainTemplates</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">DomainTemplate</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_enterprise.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">present</span>
    <span class="l l-Scalar l-Scalar-Plain">properties</span><span class="p p-Indicator">:</span>
      <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">item</span> <span class="cp">}}</span><span class="s">&quot;</span>
      <span class="l l-Scalar l-Scalar-Plain">description</span><span class="p p-Indicator">:</span> <span class="s">&quot;Created</span><span class="nv"> </span><span class="s">by</span><span class="nv"> </span><span class="s">Ansible&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">with_items</span><span class="p p-Indicator">:</span>
    <span class="p p-Indicator">-</span> <span class="s">&quot;Template-1&quot;</span>
    <span class="p p-Indicator">-</span> <span class="s">&quot;Template-2&quot;</span>

<span class="c1"># Finding all DomainTemplates</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Fetching all DomainTemplates</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">DomainTemplate</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_enterprise.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">command</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">find</span>
  <span class="l l-Scalar l-Scalar-Plain">register</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_domain_templates</span>

<span class="c1"># Deleting all DomainTemplates</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Deleting all found DomainTemplates</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">DomainTemplate</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">absent</span>
    <span class="l l-Scalar l-Scalar-Plain">id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">item.ID</span> <span class="cp">}}</span><span class="s">&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">with_items</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_domain_templates.entities</span> <span class="cp">}}</span><span class="s">&quot;</span>
  <span class="l l-Scalar l-Scalar-Plain">when</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">nuage_domain_templates.entities is defined</span>

<span class="c1"># Unassign user from group</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Unassign admin user to administrators</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">User</span>
    <span class="l l-Scalar l-Scalar-Plain">id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_user.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_group.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">parent_type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Group</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">absent</span>

<span class="c1"># Deleting an enterprise</span>
<span class="p p-Indicator">-</span> <span class="l l-Scalar l-Scalar-Plain">name</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Delete Enterprise</span>
  <span class="l l-Scalar l-Scalar-Plain">connection</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">local</span>
  <span class="l l-Scalar l-Scalar-Plain">nuage_vspk</span><span class="p p-Indicator">:</span>
    <span class="l l-Scalar l-Scalar-Plain">auth</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_auth</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">type</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">Enterprise</span>
    <span class="l l-Scalar l-Scalar-Plain">id</span><span class="p p-Indicator">:</span> <span class="s">&quot;</span><span class="cp">{{</span> <span class="nv">nuage_enterprise.id</span> <span class="cp">}}</span><span class="s">&quot;</span>
    <span class="l l-Scalar l-Scalar-Plain">state</span><span class="p p-Indicator">:</span> <span class="l l-Scalar l-Scalar-Plain">absent</span>
</pre></div>
</div>
</div></blockquote>
</div>
<div class="section" id="return-values">
<h2><a class="toc-backref" href="#id5">Return Values</a><a class="headerlink" href="#return-values" title="Permalink to this headline">¶</a></h2>
<p>Common return values are documented here <a class="reference internal" href="https://docs.ansible.com/ansible/common_return_values.html"><span class="doc">Return Values</span></a>, the following are the fields unique to this module:</p>
<table border=1 cellpadding=4>
<tr>
<th class="head">name</th>
<th class="head">description</th>
<th class="head">returned</th>
<th class="head">type</th>
<th class="head">sample</th>
</tr>

    <tr>
    <td> entities </td>
    <td> A list of entities handled. Each element is the to_dict() of the entity. </td>
    <td align=center> On state=present and find, with only one element in case of state=present or find=one. </td>
    <td align=center> list </td>
    <td align=center> [{'status': 'RUNNING', 'assocEntityType': 'DOMAIN', 'parameters': None, 'command': 'BEGIN_POLICY_CHANGES', 'entityScope': 'ENTERPRISE', 'parentType': 'domain', 'lastUpdatedBy': '8a6f0e20-a4db-4878-ad84-9cc61756cd5e', 'externalID': None, 'result': None, 'lastUpdatedDate': 1487515656000, 'parentID': 'a22fddb9-3da4-4945-bd2e-9d27fe3d62e0', 'owner': '8a6f0e20-a4db-4878-ad84-9cc61756cd5e', 'progress': 0.0, 'creationDate': 1487515656000, 'ID': 'acabc435-3946-4117-a719-b8895a335830"'}] </td>
</tr>
        <tr>
    <td> id </td>
    <td> The id of the entity that was found, created, updated or assigned. </td>
    <td align=center> On state=present and command=find in case one entity was found. </td>
    <td align=center> string </td>
    <td align=center> bae07d8d-d29c-4e2b-b6ba-621b4807a333 </td>
</tr>

</table>
</br></br></div>
<div class="section" id="notes">
<h2><a class="toc-backref" href="#id6">Notes</a><a class="headerlink" href="#notes" title="Permalink to this headline">¶</a></h2>
<div class="admonition note">
<p class="first admonition-title">Note</p>
<p class="last">Check mode is supported, but with some caveats. It will not do any changes, and if possible try to determine if it is able do what is requested. In case a parent id is provided from a previous task, it might be empty and if a search is possible on root, it will do so, which can impact performance.</p>
</div>
<div class="section" id="status">
<h3><a class="toc-backref" href="#id7">Status</a><a class="headerlink" href="#status" title="Permalink to this headline">¶</a></h3>
<p>This module is flagged as <strong>preview</strong> which means that it is not guaranteed to have a backwards compatible interface.</p>
</div>
<div class="section" id="support">
<h3><a class="toc-backref" href="#id8">Support</a><a class="headerlink" href="#support" title="Permalink to this headline">¶</a></h3>
<p>This module is community maintained without core committer oversight.</p>
<p>For more information on what this means please read <a class="reference internal" href="https://docs.ansible.com/ansible/modules_support.html"><span class="doc">Module Support</span></a></p>
<p>For help in developing on modules, should you be so inclined, please read <a class="reference internal" href="https://docs.ansible.com/ansible/community.html"><span class="doc">Community Information &amp; Contributing</span></a>, <a class="reference internal" href="https://docs.ansible.com/ansible/dev_guide/developing_test_pr.html"><span class="doc">Helping Testing PRs</span></a> and <a class="reference internal" href="https://docs.ansible.com/ansible/dev_guide/developing_modules.html"><span class="doc">Developing Modules</span></a>.</p>
</div>
</div>
</div>