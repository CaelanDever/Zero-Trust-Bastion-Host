<!--
  Zero-Trust Bastion Host (CentOS on Linode)
  Paste this entire HTML into your GitHub README.md. GitHub renders HTML in Markdown.
  All code blocks, anchors, and screenshot placeholders are ready to use.
-->

<h1 id="title">🔐 Zero-Trust Bastion Host (CentOS on Linode)</h1>

<p><strong>Goal:</strong> Build a production-grade Zero-Trust Bastion (jump box) with SSH key-only access, restricted sudo via <code>/etc/sudoers.d</code>, full auditing (<code>auditd</code>), brute-force throttling (<code>fail2ban</code>), and an optional 2FA layer (Google Authenticator PAM).</p>

<img width="365" height="166" alt="fail2ban-client status sshd" src="https://github.com/user-attachments/assets/64f71e2d-7f01-4b20-ac58-035340b36c85" />


<p><strong>Why it matters:</strong> Bastions are the gatekeepers to private infrastructure. Hardening this entry point demonstrates real-world DevOps/SRE/SecOps capability that hiring managers actually look for.</p>

<ul>
  <li>🔑 SSH hardening — key-only, no root login, optional IP allowlisting</li>
  <li>🧰 Least-privilege sudo policies via <code>/etc/sudoers.d</code></li>
  <li>📜 Auditing with <code>auditd</code> (track SSH &amp; sudo changes)</li>
  <li>🛡️ Intrusion throttling with <code>fail2ban</code></li>
  <li>🔐 Bonus: 2FA via Google Authenticator (PAM)</li>
</ul>

<hr>

<h2 id="summary">⚡ 30-Second Summary</h2>
<p>I deploy a CentOS bastion on Linode, harden SSH to key-only (no passwords, no root login), restrict sudo with command whitelists, enable auditing for SSH/sudo changes, throttle brute-force attempts with Fail2Ban, and optionally add 2FA with Google Authenticator PAM. This mirrors how real enterprises secure jump hosts used by DevOps/SRE/SecOps teams.</p>

<hr>

<h2 id="architecture-fit">Where This Fits (Architecture)</h2>
<p>The bastion is the authenticated jump point into private subnets (databases, app servers, k8s nodes). In a broader Zero-Trust architecture, this integrates with:</p>
<ul>
  <li>Cloud firewall/VPC rules restricting inbound SSH to the bastion</li>
  <li>Centralized logging/SIEM (Splunk/ELK) ingesting auditd + auth logs</li>
  <li>Secrets management (IAM/SSO/hardware tokens) &amp; MFA</li>
  <li>Configuration-as-code (Ansible/Terraform) for repeatable hardening</li>
</ul>

<hr>

<h2 id="prereqs">Prerequisites</h2>
<ul>
  <li>A Linode account &amp; ability to create a CentOS instance</li>
  <li>Your local SSH public key (<code>~/.ssh/id_ed25519.pub</code> or <code>id_rsa.pub</code>)</li>
  <li>Terminal access (macOS/Linux/WSL) and basic Linux familiarity</li>
</ul>

<hr>

<h2 id="steps">Implementation — Step by Step</h2>

<h3 id="step0">Step 0 — Create CentOS Linode &amp; Base Access</h3>
<p><strong>What:</strong> Provision a CentOS Linode, attach your SSH key at creation, and log in.</p>
<pre><code class="language-bash"># From your workstation
ssh -i ~/.ssh/id_ed25519 root@&lt;LINODE_PUBLIC_IP&gt;

# Patch and set hostname
yum -y update
hostnamectl set-hostname bastion-prod-01
</code></pre>
<p><strong>Why:</strong> Start from a patched baseline and give the host a clear identity for logs/audits.</p>
<p><strong>How (real world):</strong> You’ll later automate all of this with Terraform + cloud-init + Ansible.</p>

<p><strong>Troubleshooting:</strong> If SSH fails, verify Linode firewall and local egress allow outbound TCP 22.</p>

<hr>

<h3 id="step1">Step 1 — Non-Root Admin &amp; Disable Root SSH</h3>
<p><strong>What:</strong> Create a named admin, install your key, and disable root SSH &amp; password logins.</p>
<pre><code class="language-bash"># Create user
useradd -m -s /bin/bash caeadmin
mkdir -p /home/caeadmin/.ssh
chmod 700 /home/caeadmin/.ssh

# Add your public key
cat &lt;&lt;'EOF' &gt;/home/caeadmin/.ssh/authorized_keys
ssh-ed25519 AAAA...your_public_key_here...
EOF
chmod 600 /home/caeadmin/.ssh/authorized_keys
chown -R caeadmin:caeadmin /home/caeadmin/.ssh

# Temporary sudo (refine in Step 3)
usermod -aG wheel caeadmin

# Harden SSH
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/^#\?PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config
echo "AllowUsers caeadmin" &gt;&gt; /etc/ssh/sshd_config
systemctl restart sshd
</code></pre>
<p><strong>Why:</strong> Personal accounts + key-only auth = accountability and removal of a whole attack class.</p>
<p><strong>How (real world):</strong> Auditors and CIS benchmarks require this pattern.</p>
<img width="326" height="238" alt="sshconfig" src="https://github.com/user-attachments/assets/8d03857a-9b20-4b3b-b49f-2de1120cb718" />
<p><strong>Troubleshooting:</strong> Keep your root session open while testing <code>ssh caeadmin@IP</code> in a new terminal. If it fails, revert using the open root session and <code>sshd_config.bak</code>.</p>

<hr>

<h3 id="step2">Step 2 — Extra SSH Hardening (Port, Banner, IP Allowlist)</h3>
<p><strong>What:</strong> Add friction by changing the port, set a legal banner, and optionally allowlist source IPs with <code>firewalld</code>.</p>
<pre><code class="language-bash"># Change port and add banner
sed -i 's/^#\?Port .*/Port 2222/' /etc/ssh/sshd_config
echo "Banner /etc/issue.net" &gt;&gt; /etc/ssh/sshd_config
echo "Authorized access only. Activity may be monitored and logged." &gt;/etc/issue.net
systemctl restart sshd

# Optional: IP allowlist (replace with your source IPs)
yum -y install firewalld
systemctl enable --now firewalld
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="&lt;YOUR_OFFICE_IP/32&gt;" port protocol="tcp" port="2222" accept'
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="&lt;TEMP_HOME_IP/32&gt;" port protocol="tcp" port="2222" accept'
firewall-cmd --reload

# Verify
firewall-cmd --list-all
</code></pre>
<p><strong>Why:</strong> Reduces noise and satisfies legal notification requirements.</p>
<p><strong>How (real world):</strong> Many orgs only allow SSH from corporate egress IPs or via VPN.</p>
<img width="408" height="184" alt="listall" src="https://github.com/user-attachments/assets/0eb8ae41-09da-4096-a216-54b8f107efb7" />

<p><strong>Troubleshooting:</strong> If locked out, use Linode’s serial/LISH console to revert changes.</p>

<hr>

<h3 id="step3">Step 3 — Sudoers (Least Privilege via <code>/etc/sudoers.d</code>)</h3>
<p><strong>What:</strong> Whitelist only the commands the admin truly needs. Validate syntax with <code>visudo</code>.</p>
<pre><code class="language-bash">visudo   # validate global syntax

# Create dedicated policy
cat &gt;/etc/sudoers.d/10-caeadmin &lt;&lt;'EOF'
# Allow specific read-only diagnostics without password
caeadmin ALL=(ALL) NOPASSWD: /usr/bin/systemctl status *, /usr/bin/journalctl -xe

# For everything else, require normal authentication (or deny)
# Defaults!caeadmin !authenticate   # uncomment to deny all other sudo
EOF

chmod 440 /etc/sudoers.d/10-caeadmin
visudo -c   # final validation
</code></pre>
<p><strong>Why:</strong> Shrinks blast radius if an account or key is compromised.</p>
<p><strong>How (real world):</strong> Auditors review these files for privilege creep; treat them as code (PRs + reviews).</p>
<img width="831" height="389" alt="sudo-l" src="https://github.com/user-attachments/assets/9ff563d8-7d5c-4a61-bd4e-c184b8f78b94" />
<img width="230" height="32" alt="sudoers" src="https://github.com/user-attachments/assets/6b08dad7-965d-49ac-a30c-be8cf6c6e168" />


<p><strong>Troubleshooting:</strong> A bad sudoers file can block sudo. Keep a root shell open until <code>visudo -c</code> passes.</p>

<hr>

<h3 id="step4">Step 4 — <code>auditd</code> Rules &amp; Queries</h3>
<p><strong>What:</strong> Track changes to sensitive files and auth logs; query by audit <em>keys</em>.</p>
<pre><code class="language-bash">yum -y install audit
systemctl enable --now auditd

# Example rules: track sudo/SSH config and auth logs
cat &gt;/etc/audit/rules.d/hardening.rules &lt;&lt;'EOF'
-w /etc/sudoers -p wa -k sudoers_change
-w /etc/sudoers.d/ -p wa -k sudoers_change
-w /etc/ssh/sshd_config -p wa -k ssh_config_change
-w /var/log/secure -p r -k auth_logs
EOF

augenrules --load
systemctl restart auditd

# Inspect by key
auditctl -l
ausearch -k ssh_config_change --format text | tail -n 50
</code></pre>
<p><strong>Why:</strong> You need forensics and accountability when incidents occur.</p>
<p><strong>How (real world):</strong> Forward these logs to a central SIEM for correlation and alerting.</p>
<img width="211" height="47" alt="auditctl" src="https://github.com/user-attachments/assets/8e3a911f-4445-48f0-9424-38a734078cb8" />


<p><strong>Troubleshooting:</strong> If <code>augenrules</code> complains, check YAML-like spacing and flags.</p>

<hr>

<h3 id="step5">Step 5 — <code>fail2ban</code> for SSH</h3>
<p><strong>What:</strong> Throttle brute-force attempts and keep your logs clean.</p>
<pre><code class="language-bash">yum -y install epel-release
yum -y install fail2ban

cat &gt;/etc/fail2ban/jail.local &lt;&lt;'EOF'
[sshd]
enabled  = true
port     = 2222
filter   = sshd
logpath  = /var/log/secure
maxretry = 5
findtime = 600
bantime  = 3600
ignoreip = 127.0.0.1/8
EOF

systemctl enable --now fail2ban
fail2ban-client status sshd
</code></pre>
<p><strong>Why:</strong> It slows attackers and reduces alert fatigue.</p>
<p><strong>How (real world):</strong> Combine with cloud firewalls and SIEM alerts for layered defense.</p>
<img width="365" height="166" alt="fail2ban-client status sshd" src="https://github.com/user-attachments/assets/e363beb5-82d3-4c72-a58c-6b5fd1e0ce54" />


<p><strong>Troubleshooting:</strong> If jail doesn’t start, confirm <code>logpath</code> matches your distro’s auth log.</p>

<hr>

<h3 id="step6">Step 6 (Bonus) — 2FA via Google Authenticator (PAM)</h3>
<p><strong>What:</strong> Add a time-based one-time password (TOTP) factor to SSH logins.</p>
<pre><code class="language-bash">yum -y install epel-release
yum -y install google-authenticator qrencode

# Initialize for the target user
su - caeadmin
google-authenticator -t -d -f -r 3 -R 30 -w 3 -Q UTF8 -l Bastion-Prod-01

# Show QR in terminal (or copy the secret)
qrencode -t ANSIUTF8 &lt; ~/.google_authenticator
</code></pre>

<p><strong>PAM &amp; SSHD config:</strong></p>
<pre><code class="language-bash"># PAM: /etc/pam.d/sshd
echo "auth required pam_google_authenticator.so nullok" &gt;&gt; /etc/pam.d/sshd

# SSHD settings
sed -i 's/^#\?ChallengeResponseAuthentication.*/ChallengeResponseAuthentication yes/' /etc/ssh/sshd_config
sed -i 's/^#\?KbdInteractiveAuthentication.*/KbdInteractiveAuthentication yes/' /etc/ssh/sshd_config
sed -i 's/^#\?UsePAM.*/UsePAM yes/' /etc/ssh/sshd_config

systemctl restart sshd
</code></pre>
<p><strong>Why:</strong> 2FA significantly reduces the risk of credential replay.</p>
<p><strong>How (real world):</strong> Often used as a bridge to hardware tokens or federated SSO.</p>

<p><strong>Troubleshooting:</strong> Keep a root/LISH console open during rollout. <code>nullok</code> lets non-enrolled users in until you finish enrollment.</p>

<hr>

<h2 id="best-practices">Best Practices</h2>
<ul>
  <li>Centralize logs to a SIEM; don’t rely on a single host’s disk.</li>
  <li>Enforce per-user SSH keys with rotation and expiration.</li>
  <li>Treat <code>/etc/sudoers.d</code> as code (PRs, reviews, and change history).</li>
  <li>Use both Linode Cloud Firewall and host <code>firewalld</code> — defense in depth.</li>
  <li>Limit bastion’s outbound access; use it <em>only</em> as a jump point.</li>
</ul>

<hr>

<h2 id="cleanup">Cleanup / Fresh Start</h2>
<p>When done testing, cleanly remove components or delete the Linode to stop billing.</p>
<pre><code class="language-bash"># Optional: remove packages and configs
yum -y remove fail2ban google-authenticator qrencode || true
rm -f /etc/audit/rules.d/hardening.rules
augenrules --load
systemctl restart auditd

# Restore original SSH config if you backed it up
mv -f /etc/ssh/sshd_config.bak /etc/ssh/sshd_config 2>/dev/null || true
systemctl restart sshd

# Remove test user (careful!)
userdel -r caeadmin 2>/dev/null || true

# Optionally delete the Linode instance and Cloud Firewall rules
</code></pre>

<hr>

<h2 id="wrapup">🎉 What I Accomplished</h2>
<ul>
  <li>Deployed a CentOS bastion on Linode with SSH key-only authentication</li>
  <li>Disabled root SSH, set legal banner, moved SSH to port <code>2222</code></li>
  <li>Applied least-privilege sudo via <code>/etc/sudoers.d</code></li>
  <li>Enabled <code>auditd</code> rules to track SSH/sudo changes</li>
  <li>Added <code>fail2ban</code> to throttle brute-force attempts</li>
  <li>Implemented optional 2FA (Google Authenticator via PAM)</li>
</ul>

<hr>

<p align="right"><a href="#title">↑ Back to top</a></p>
