<script lang="ts">
	const appStoreUrl = 'https://apps.apple.com'; // Replace with your actual App Store link
</script>

<svelte:head>
	<title>Fatherless — Your AI Dad</title>
	<meta name="description" content="Ask your AI Dad for advice. Available now on iOS." />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
</svelte:head>

<div class="page">
	<main>
		<h1 class="logo">Fatherless</h1>
		<p class="tagline">Your AI Dad</p>

		<a href={appStoreUrl} class="app-store-btn" target="_blank" rel="noopener noreferrer">
			<svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20">
				<path d="M18.71 19.5C17.88 20.74 17 21.95 15.66 21.97C14.32 21.99 13.89 21.18 12.37 21.18C10.84 21.18 10.37 21.95 9.1 21.99C7.79 22.03 6.8 20.68 5.96 19.47C4.25 16.97 2.94 12.45 4.7 9.39C5.57 7.87 7.13 6.91 8.82 6.88C10.1 6.86 11.32 7.75 12.11 7.75C12.89 7.75 14.37 6.68 15.92 6.84C16.57 6.87 18.39 7.1 19.56 8.82C19.47 8.88 17.39 10.1 17.41 12.63C17.44 15.65 20.06 16.66 20.09 16.67C20.06 16.74 19.67 18.11 18.71 19.5ZM13 3.5C13.73 2.67 14.94 2.04 15.94 2C16.07 3.17 15.6 4.35 14.9 5.19C14.21 6.04 13.07 6.7 11.95 6.61C11.8 5.46 12.36 4.26 13 3.5Z"/>
			</svg>
			<div class="btn-text">
				<span class="btn-small">Download on the</span>
				<span class="btn-large">App Store</span>
			</div>
		</a>

		<!-- iPhone Mockup -->
		<div class="phone">
			<div class="phone-notch"></div>
			<img src="/IMG_1456 2.PNG" alt="Fatherless App Screenshot" class="phone-img" />
			<div class="phone-bar"></div>
		</div>
	</main>

	<footer>
		<div class="footer-links">
			<a href="/support">Support</a>
			<a href="/terms">Terms</a>
			<a href="/privacy">Privacy</a>
		</div>
		<div class="social-links">
			<a href="https://twitter.com" target="_blank" rel="noopener noreferrer" aria-label="Twitter">
				<svg viewBox="0 0 24 24" fill="currentColor" width="18" height="18"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
			</a>
			<a href="https://instagram.com" target="_blank" rel="noopener noreferrer" aria-label="Instagram">
				<svg viewBox="0 0 24 24" fill="currentColor" width="18" height="18"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/></svg>
			</a>
			<a href="https://tiktok.com" target="_blank" rel="noopener noreferrer" aria-label="TikTok">
				<svg viewBox="0 0 24 24" fill="currentColor" width="18" height="18"><path d="M12.525.02c1.31-.02 2.61-.01 3.91-.02.08 1.53.63 3.09 1.75 4.17 1.12 1.11 2.7 1.62 4.24 1.79v4.03c-1.44-.05-2.89-.35-4.2-.97-.57-.26-1.1-.59-1.62-.93-.01 2.92.01 5.84-.02 8.75-.08 1.4-.54 2.79-1.35 3.94-1.31 1.92-3.58 3.17-5.91 3.21-1.43.08-2.86-.31-4.08-1.03-2.02-1.19-3.44-3.37-3.65-5.71-.02-.5-.03-1-.01-1.49.18-1.9 1.12-3.72 2.58-4.96 1.66-1.44 3.98-2.13 6.15-1.72.02 1.48-.04 2.96-.04 4.44-.99-.32-2.15-.23-3.02.37-.63.41-1.11 1.04-1.36 1.75-.21.51-.15 1.07-.14 1.61.24 1.64 1.82 3.02 3.5 2.87 1.12-.01 2.19-.66 2.77-1.61.19-.33.4-.67.41-1.06.1-1.79.06-3.57.07-5.36.01-4.03-.01-8.05.02-12.07z"/></svg>
			</a>
		</div>
	</footer>
</div>

<style>
	:global(*) {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
	}

	:global(html, body) {
		height: 100%;
		background: #000;
		color: #fff;
		font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
		overflow-x: hidden;
	}

	.page {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		background: #000;
	}

	main {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 3rem 1.5rem 2rem;
		gap: 2rem;
	}

	.logo {
		font-size: clamp(2.5rem, 9vw, 4rem);
		font-weight: 700;
		letter-spacing: -0.02em;
		background: linear-gradient(135deg, #fff 0%, #c4b5fd 50%, #a78bfa 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		line-height: 1.1;
		text-align: center;
	}

	.tagline {
		font-size: clamp(1rem, 3vw, 1.2rem);
		color: rgba(255, 255, 255, 0.45);
		font-weight: 400;
		text-align: center;
		margin-top: -0.75rem;
	}

	/* ─── iPhone Mockup ─── */
	.phone {
		width: 240px;
		background: #1a1a2e;
		border-radius: 36px;
		border: 3px solid #333;
		position: relative;
		overflow: hidden;
		box-shadow: 0 30px 80px rgba(0, 0, 0, 0.7);
	}

	.phone-notch {
		width: 100px;
		height: 24px;
		background: #000;
		border-radius: 0 0 18px 18px;
		margin: 0 auto;
		position: relative;
		z-index: 2;
	}

	.phone-img {
		width: 100%;
		display: block;
		margin-top: -24px;
	}

	.phone-bar {
		width: 100px;
		height: 4px;
		background: rgba(255, 255, 255, 0.25);
		border-radius: 4px;
		margin: 6px auto 10px;
	}

	/* ─── App Store Button ─── */
	.app-store-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		padding: 0.7rem 1.6rem;
		border: 1.5px solid rgba(255, 255, 255, 0.25);
		border-radius: 12px;
		background: transparent;
		color: #fff;
		text-decoration: none;
		transition: all 0.25s ease;
		cursor: pointer;
	}

	.app-store-btn:hover {
		background: rgba(255, 255, 255, 0.06);
		border-color: rgba(255, 255, 255, 0.45);
		transform: translateY(-1px);
	}

	.btn-text {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		line-height: 1.2;
	}

	.btn-small {
		font-size: 0.55rem;
		font-weight: 400;
		letter-spacing: 0.02em;
	}

	.btn-large {
		font-size: 1.1rem;
		font-weight: 600;
	}

	/* ─── Footer ─── */
	footer {
		width: 100%;
		padding: 1.5rem 2rem 2rem;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
	}

	.footer-links {
		display: flex;
		gap: 1.75rem;
	}

	.footer-links a {
		color: rgba(255, 255, 255, 0.4);
		text-decoration: none;
		font-size: 0.8rem;
		font-weight: 500;
		transition: color 0.2s ease;
	}

	.footer-links a:hover {
		color: #fff;
	}

	.social-links {
		display: flex;
		gap: 1.25rem;
	}

	.social-links a {
		color: rgba(255, 255, 255, 0.35);
		transition: color 0.2s ease;
		display: flex;
	}

	.social-links a:hover {
		color: #fff;
	}
</style>
