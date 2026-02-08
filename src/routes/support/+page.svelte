<svelte:head>
	<title>Support — Fatherless</title>
</svelte:head>

<div class="page">
	<nav>
		<a href="/" class="back">← Back</a>
	</nav>

	<main>
		<h1>Support</h1>

		<section>
			<h2>Contact Us</h2>
			<p>Having an issue or need help? Reach out to us and we'll get back to you as soon as possible.</p>
			<a href="mailto:support@fatherless.app" class="email-link">support@fatherless.app</a>
		</section>

		<section>
			<h2>FAQ</h2>

			<div class="faq">
				<h3>What is Fatherless?</h3>
				<p>Fatherless is an AI-powered app that gives you a dad figure to talk to. Whether you need advice, encouragement, or just someone to listen — Big Man is here for you.</p>
			</div>

			<div class="faq">
				<h3>How do I start a conversation?</h3>
				<p>Just open the app and tap "Tap to talk." Big Man will respond to you in real-time with voice.</p>
			</div>

			<div class="faq">
				<h3>Is my data private?</h3>
				<p>Yes. We take your privacy seriously. See our <a href="/privacy">Privacy Policy</a> for details.</p>
			</div>

			<div class="faq">
				<h3>How do I cancel my subscription?</h3>
				<p>You can manage or cancel your subscription anytime through your Apple ID settings in the App Store.</p>
			</div>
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
		margin-bottom: 2.5rem;
		letter-spacing: -0.02em;
	}

	section {
		margin-bottom: 2.5rem;
	}

	h2 {
		font-size: 1.25rem;
		font-weight: 600;
		margin-bottom: 1rem;
		color: rgba(255, 255, 255, 0.9);
	}

	p {
		color: rgba(255, 255, 255, 0.5);
		line-height: 1.7;
		font-size: 0.95rem;
	}

	.email-link {
		display: inline-block;
		margin-top: 1rem;
		color: #a78bfa;
		text-decoration: none;
		font-weight: 500;
		transition: color 0.2s;
	}

	.email-link:hover {
		color: #c4b5fd;
	}

	.faq {
		margin-bottom: 1.5rem;
		padding-bottom: 1.5rem;
		border-bottom: 1px solid rgba(255, 255, 255, 0.08);
	}

	.faq:last-child {
		border-bottom: none;
	}

	h3 {
		font-size: 1rem;
		font-weight: 600;
		margin-bottom: 0.5rem;
		color: #fff;
	}

	.faq a {
		color: #a78bfa;
		text-decoration: none;
	}

	.faq a:hover {
		color: #c4b5fd;
	}
</style>
