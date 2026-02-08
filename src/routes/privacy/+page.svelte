<svelte:head>
	<title>Privacy Policy — Fatherless</title>
</svelte:head>

<div class="page">
	<nav>
		<a href="/" class="back">← Back</a>
	</nav>

	<main>
		<h1>Privacy Policy</h1>
		<p class="updated">Last updated: February 2026</p>

		<section>
			<h2>1. Information We Collect</h2>
			<p>We may collect the following types of information when you use Fatherless:</p>
			<ul>
				<li>Account information (email address, display name)</li>
				<li>Usage data (conversations, session duration, feature usage)</li>
				<li>Device information (device type, operating system, app version)</li>
			</ul>
		</section>

		<section>
			<h2>2. How We Use Your Information</h2>
			<p>We use the information we collect to:</p>
			<ul>
				<li>Provide and improve the App experience</li>
				<li>Personalize your conversations</li>
				<li>Send important service updates</li>
				<li>Analyze usage to improve our AI</li>
			</ul>
		</section>

		<section>
			<h2>3. Data Storage & Security</h2>
			<p>Your data is stored securely using industry-standard encryption. We implement appropriate technical and organizational measures to protect your personal information against unauthorized access, alteration, or destruction.</p>
		</section>

		<section>
			<h2>4. Third-Party Services</h2>
			<p>We may use third-party services for analytics, payment processing, and AI infrastructure. These services have their own privacy policies governing the use of your information.</p>
		</section>

		<section>
			<h2>5. Data Retention</h2>
			<p>We retain your data for as long as your account is active or as needed to provide services. You can request deletion of your data at any time by contacting us.</p>
		</section>

		<section>
			<h2>6. Children's Privacy</h2>
			<p>The App is not intended for children under 13. We do not knowingly collect personal information from children under 13. If we learn we have collected such information, we will delete it promptly.</p>
		</section>

		<section>
			<h2>7. Your Rights</h2>
			<p>You have the right to:</p>
			<ul>
				<li>Access your personal data</li>
				<li>Request correction of inaccurate data</li>
				<li>Request deletion of your data</li>
				<li>Opt out of marketing communications</li>
			</ul>
		</section>

		<section>
			<h2>8. Changes to This Policy</h2>
			<p>We may update this Privacy Policy from time to time. We will notify you of any material changes by posting the updated policy in the App.</p>
		</section>

		<section>
			<h2>9. Contact Us</h2>
			<p>If you have questions about this Privacy Policy, contact us at <a href="mailto:support@fatherless.app">support@fatherless.app</a>.</p>
		</section>
	</main>
</div>

<style>
	:global(*) {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
	}

	:global(html, body) {
		background: #000;
		color: #fff;
		font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
	}

	.page {
		min-height: 100vh;
		background: #000;
		padding: 2rem 1.5rem 4rem;
		max-width: 640px;
		margin: 0 auto;
	}

	nav {
		margin-bottom: 3rem;
	}

	.back {
		color: rgba(255, 255, 255, 0.5);
		text-decoration: none;
		font-size: 0.9rem;
		transition: color 0.2s;
	}

	.back:hover {
		color: #fff;
	}

	h1 {
		font-size: 2.5rem;
		font-weight: 700;
		margin-bottom: 0.5rem;
		letter-spacing: -0.02em;
	}

	.updated {
		color: rgba(255, 255, 255, 0.3);
		font-size: 0.85rem;
		margin-bottom: 2.5rem;
	}

	section {
		margin-bottom: 2rem;
	}

	h2 {
		font-size: 1.1rem;
		font-weight: 600;
		margin-bottom: 0.75rem;
		color: rgba(255, 255, 255, 0.9);
	}

	p {
		color: rgba(255, 255, 255, 0.5);
		line-height: 1.7;
		font-size: 0.95rem;
	}

	ul {
		list-style: none;
		margin-top: 0.75rem;
	}

	li {
		color: rgba(255, 255, 255, 0.5);
		font-size: 0.95rem;
		line-height: 1.7;
		padding-left: 1rem;
		position: relative;
	}

	li::before {
		content: '·';
		position: absolute;
		left: 0;
		color: rgba(255, 255, 255, 0.3);
		font-weight: 700;
	}

	a {
		color: #a78bfa;
		text-decoration: none;
	}

	a:hover {
		color: #c4b5fd;
	}
</style>
