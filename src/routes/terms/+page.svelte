<svelte:head>
	<title>Terms of Service — Fatherless</title>
</svelte:head>

<div class="page">
	<nav>
		<a href="/" class="back">← Back</a>
	</nav>

	<main>
		<h1>Terms of Service</h1>
		<p class="updated">Last updated: February 2026</p>

		<section>
			<h2>1. Acceptance of Terms</h2>
			<p>By downloading, installing, or using Fatherless ("the App"), you agree to be bound by these Terms of Service. If you do not agree, do not use the App.</p>
		</section>

		<section>
			<h2>2. Description of Service</h2>
			<p>Fatherless provides an AI-powered conversational experience designed to simulate fatherly advice and support. The App is intended for entertainment and general guidance purposes only and is not a substitute for professional counseling, therapy, or medical advice.</p>
		</section>

		<section>
			<h2>3. Eligibility</h2>
			<p>You must be at least 13 years of age to use the App. If you are under 18, you must have parental or guardian consent to use the App.</p>
		</section>

		<section>
			<h2>4. User Conduct</h2>
			<p>You agree not to use the App for any unlawful purpose or in any way that could harm, disable, or impair the service. You are responsible for all activity under your account.</p>
		</section>

		<section>
			<h2>5. Subscriptions & Payments</h2>
			<p>Some features may require a paid subscription. Subscriptions are billed through Apple's App Store and are subject to Apple's terms. You can manage or cancel your subscription at any time through your Apple ID settings.</p>
		</section>

		<section>
			<h2>6. Intellectual Property</h2>
			<p>All content, design, and technology in the App are owned by Fatherless and protected by applicable intellectual property laws. You may not copy, modify, or distribute any part of the App without written permission.</p>
		</section>

		<section>
			<h2>7. Disclaimer</h2>
			<p>The App is provided "as is" without warranties of any kind. We do not guarantee the accuracy, completeness, or usefulness of any AI-generated advice. Use the App at your own risk.</p>
		</section>

		<section>
			<h2>8. Limitation of Liability</h2>
			<p>To the fullest extent permitted by law, Fatherless shall not be liable for any indirect, incidental, or consequential damages arising from your use of the App.</p>
		</section>

		<section>
			<h2>9. Changes to Terms</h2>
			<p>We reserve the right to update these Terms at any time. Continued use of the App after changes constitutes acceptance of the new Terms.</p>
		</section>

		<section>
			<h2>10. Contact</h2>
			<p>If you have questions about these Terms, contact us at <a href="mailto:support@fatherless.app">support@fatherless.app</a>.</p>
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

	a {
		color: #a78bfa;
		text-decoration: none;
	}

	a:hover {
		color: #c4b5fd;
	}
</style>
