=== Easy Text-to-Speech ===
Contributors:      handyplugins, m_uysl
Tags:              text-to-speech, voice, audio, accessibility, speech
Requires at least: 5.7
Tested up to:      7.2
Requires PHP:      7.2.5
Stable tag:        1.3
License:           GPLv3
License URI:       https://www.gnu.org/licenses/gpl-3.0.html

Easy Text-to-Speech is a powerful, user-friendly WordPress plugin designed to transform your textual content into high-quality synthesized speech.

== Description ==

Easy Text-to-Speech effortlessly transforms your website's written content into spoken audio, making your site more accessible, engaging, and inclusive. This WordPress plugin integrates cutting-edge text-to-speech technology from top-tier services such as Amazon Polly, OpenAI, and ElevenLabs.

Whether you're looking to reach a broader audience, including those with visual impairments, or simply enhance the user experience with audio, this plugin provides an easy solution.

= Key Features =

- **Diverse Technology Options:** Choose between Amazon Polly, OpenAI, and ElevenLabs for access to industry-leading text-to-speech technology, allowing you to select the best voice for your content.
- **Effortless Integration:** Works seamlessly with both WordPress's Classic and Block Editors, making it simple to add audio to your posts, pages, and articles.
- **Broad Accessibility:** Make your content accessible to those with visual impairments or those who prefer auditory learning experiences, expanding your audience.
- **Intuitive User Interface:** A clean, user-friendly interface that allows for a quick and straightforward setup, no technical expertise required.
- **Customizable Audio Experience:** Choose from multiple voice options and adjust speech settings to match your website's tone and style.

With Easy Text-to-Speech, you can make your content more accessible and engaging, offering a spoken version of your text and providing a richer experience for all visitors.

= PRO Features 🔊 =

Unlock the full potential of Easy Text-to-Speech Pro with exclusive premium features:

- **OpenAI Integration:** Harness OpenAI's state-of-the-art text-to-speech technology for crystal-clear, highly natural audio outputs.
- **ElevenLabs Integration:** Enjoy ElevenLabs' exceptional, lifelike voice synthesis for a truly natural-sounding experience.
- **Deepgram Integration:** Leverage Deepgram's advanced AI-powered text-to-speech technology for fast, accurate, and expressive voice synthesis.
- **Premium Support:** Receive dedicated, responsive support to help with any queries or issues quickly and efficiently.
- **Ad-Free Experience:** Access an ad-free interface within the plugin’s admin, providing a more focused and streamlined user experience.
- **Exclusive Voices & Features:** Get access to additional premium voices, enhanced customization options, and other advanced features designed to take your content to the next level.

**[Discover more and upgrade to Easy Text-to-Speech Pro](https://handyplugins.co/easy-text-to-speech/)**

== Privacy Policy and Third-Party Service Disclosure ==

Easy Text-to-Speech uses third-party services such as Amazon Polly, OpenAI, and ElevenLabs for text-to-speech conversion. For more details on how these services handle your data, please refer to their respective privacy policies:

* [AWS Data Privacy Center](https://aws.amazon.com/compliance/data-privacy/)
* [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy)
* [ElevenLabs Privacy Policy](https://elevenlabs.io/privacy)
* [Deepgram Privacy Policy](https://deepgram.com/privacy)

== Contributing & Bug Report ==
We welcome bug reports, feature requests, and pull requests! Feel free to contribute on [GitHub](https://github.com/HandyPlugins/easy-text-to-speech/).

== Documentation ==
Comprehensive documentation can be found at [https://handyplugins.co/docs-category/easy-text-to-speech/](https://handyplugins.co/docs-category/easy-text-to-speech/).

== More from HandyPlugins ==

If Easy Text-to-Speech is helpful on your site, you may also want to explore our other WordPress plugins:

* [Powered Cache](https://poweredcache.com/) – Caching and optimization for WordPress to help improve PageSpeed and Core Web Vitals.
* [Magic Login Pro](https://handyplugins.co/magic-login-pro/) – Easy, secure, and passwordless authentication for WordPress.
* [SessionQuota Pro](https://handyplugins.co/sessionquota-pro/) – Limit concurrent sessions in WordPress.
* [Stream Integration Pro](https://handyplugins.co/stream-integration-pro/) – Upload, sync, restore, and manage WordPress videos with Cloudflare Stream.
* [Handywriter](https://handyplugins.co/handywriter/) – AI-powered writing assistant for WordPress.
* [PaddlePress PRO](https://handyplugins.co/paddlepress-pro/) – Paddle plugin for WordPress.
* [WP Accessibility Toolkit](https://handyplugins.co/wp-accessibility-toolkit/) – Tools to help make your WordPress site more accessible.

== Installation ==

1. Upload the entire `/easy-text-to-speech` directory to the `/wp-content/plugins/` directory.
2. Activate the plugin via the 'Plugins' menu in WordPress.
3. Configure the settings and start converting text to speech on your site!

== Frequently Asked Questions ==

= Does it work with the classic editor? =
Yes, Easy Text-to-Speech is fully compatible with both Classic and Block editors.

= Can I use it with my custom post types? =
Absolutely! You can use this plugin with any custom post types on your site.

= Where do I get my Amazon Polly API key? =
Follow the instructions on our [installation guide](https://handyplugins.co/docs/easy-text-to-speech-installation-configuration/) to get your Amazon Polly API key.

== Screenshots ==

1. **Settings Page** – Overview of the plugin’s configuration options.
2. **Block Editor Integration** – Demonstrates integration with the block editor for easy audio conversion.

== Changelog ==

= 1.3 (November 28, 2026) =
* Security: Added capability checks to the voice list request and restricted it to supported AWS regions.
* Security: The Text to Speech button and modal are shown only to users with the required role.
* Fixed - Text containing "&" or "<" (e.g. "Q&A" in the post title) failing with SSML enabled.
* Fixed - Fatal error on failed Amazon Polly requests; AWS error messages are now shown instead of saving the error as an audio file.
* Fixed - Selected text being ignored in the block editor (iframed editor canvas), sending the whole post instead.
* Fixed - The AI disclosure was added to every MP3 inserted in the classic editor, not only to generated audio.
* Fixed - The installer running on every request on network-activated multisite installs.
* Fixed - Fatal error in wp-admin when the role selected in settings no longer exists.
* Fixed - A new AWS access key could be ignored on save when it started with the same characters as the old one.
* Fixed - Empty audio being inserted when a Pro-only provider is selected.
* Fixed - Audio not being inserted into classic editors without TinyMCE, and selection handling with multiple editors.
* Fixed - Untranslatable strings due to wrong text domains.
* Improved - Editor scripts are loaded only on post edit screens.
* Improved - Increased the Amazon Polly request timeout for long texts.
* Updated plugin dependencies
* Tested with WordPress 7.2

= 1.2.1 (August 17, 2026) =
* Tested with WordPress 7.1
* Updated plugin dependencies

= 1.2 (March 03, 2026) =
* Added Deepgram integration (UI).
* Tested with WordPress 7.0
* Updated plugin dependencies

= 1.1.2 (October 22, 2025) =
* Tested with WordPress 6.9
* Updated plugin dependencies

= 1.1.1 (July 21, 2025) =
* Do not show TTS button on Elementor.
* Dependency updates.

= 1.1 (April 12, 2025) =
* Add post title when no particular text is selected.
* Dependency updates.
* Tested WP 6.8

= 1.0.3 (September 23, 2024) =
* Use wp-block-editor instead of wp-edit-post for block editor.
* Dependency updates.

= 1.0.2 (September 20, 2024) =
* Add multiple TinyMCE editor support.
* Fixed - ACF compatibility issue.

= 1.0.1 (September 17, 2024) =
* Fixed - Don't add TTS button for frontend TinyMCE editor.
* Dependency updates.

= 1.0 (May 17, 2024) =
* First release

== Upgrade Notice ==
