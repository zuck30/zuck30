# plan.md

the short-drama app for tanzania: from the first day to the final release. built from the discussion in app.md. start date 2026-12-08. all prices in tzs and usd, all weeks counted from the start date. the platform name is papo.

# 0. what is being built

- product: swahili-first micro-drama. vertical 9:16, 60 to 120 second episodes, three beats, a cliffhanger at the end of every one.
- monetization: first ~15 episodes free, then per-episode unlock, weekly vip, or rewarded ads, paid with mobile money.
- platform order: pwa first, react native with expo second.
- market rules: android-first, data-sensitive, mobile-money-first, tzs pricing, 2gb phones as the test device.
- name: papo. chosen 2026-12-08. "papo hapo" means right here, right now, which is what the product sells. papo.co.tz was free at the time of choice and is the domain to register first. candidate tagline: "drama, papo hapo." confirm the tagline when the logo is made.

# 1. decisions already locked

| decision | reason |
|---|---|
| name: papo | short, spells itself over the phone, and means "right now" in the way people already talk |
| pwa first, react native second | prove the hook and the paywall with no app-store cut, then build for retention |
| expo for the react native build | hermes and the new architecture by default, flashlist, reanimated, expo-image, eas build |
| mobile money over play billing | cards are rare in tanzania; clickspesa, selcom, azampay or pesapal |
| hls at 240p / 360p / 480p | data cost is the real objection, not resolution |
| phone number login, not email | otp over sms is how the market signs in |
| tzs pricing, tested | tzs 500 vs tzs 1000 unlock is the first price test |

# 2. phase 0: foundations (week 1 to week 2)

- business: register, tra tax number, check vat threshold.
- legal: tanzania film board classification for the titles, tcra rules for online content, cosota for music and film copyright, pdpa 2022 check (register with the pdpc if personal data is processed at scale).
- contracts: actor agreements covering likeness, voice and ai use; crew agreements; location permissions.
- accounts to open: papo.co.tz + dns (cloudflare), vercel, supabase (or postgres), cloudflare r2 or equivalent for video storage, one payment aggregator (clickpesa / selcom / azampay / pesapal), sms or brevo for otp and receipts, sentry for error monitoring, google play console ($25, phase 6). check papo.app and papo.com too, but .co.tz is the one that matters locally.
- brand: name is done (papo). what is left: logo, poster grid style, tagline. localised shelf names (inheritance, the rich uncle from the city, majini, village vs dar), not werewolf/ceo/mafia.

## brand colors

video apps live in the dark, so the interface is near-black and the brand color is the spark, not the wall. decided 2026-12-08.

| role | value | use |
|---|---|---|
| app background | #0b0b0f | main screen background, lets the video be the brightest thing |
| surface | #16161c | episode cards, lists, sheets |
| text primary | #f5f5f7 | headings and body, readable in sunlight on a cheap panel |
| text secondary | #9a9aa3 | metadata, timestamps |
| primary | #ff5a1f | buttons, links, the papo mark |
| gradient partner | #ff9500 | logo gradient start (top-left), icon gradient, share end-card |
| pressed / deep | #d93e00 | logo gradient end (bottom-right), pressed states, destructive confirmations |
| logo mark | #ffffff | the word papo or a single p on the gradient, white like reelshort's R |
| gold | #f59e0b | vip and paid badges only, paid content should look like money |

the logo is not a separate palette. the icon gradient `linear-gradient(135deg, #ff9500 0%, #ff5a1f 45%, #d93e00 100%)` runs start to end through the three brand spark values above: gradient partner, primary, pressed. one palette, used in two places. the reference is reelshort's icon, a white letter on a pink to red to orange diagonal gradient with a corner label; papo uses the same structure but starts in gold and ends in deep red-orange, so at thumbnail size the two do not read as the same icon.

rules that come with the palette:

- the player chrome stays pure dark with no brand color. the video is the color.
- primary buttons (unlock, pay, continue) are #ff5a1f fill with white text. white on #ff5a1f is about 3.4:1, so white only at button size, 16px bold or larger, never for body copy.
- #ff5a1f on #0b0b0f is about 5.6:1 and passes aa for large text and buttons.
- gold fails contrast as text on white, so gold stays for icons and badges.
- the app icon is the gradient (#ff9500 to #ff5a1f to #d93e00) with a white papo mark. the black square with an orange mark is the fallback for favicon, notification icon and adaptive icon background only.
- every tiktok and reels cut ends on an orange card with the papo wordmark, because that is the only brand real estate inside a vertical video.

## colors that were passed over

| option | palette | why it was passed over |
|---|---|---|
| drama crimson | #e11d48 with #f43f5e | the category standard, every short-drama app is red or pink. safe but forgettable, papo would blend in next to reelshort and dramabox |
| dar sunset | #f59e0b gold to #ef4444 red with #4c1d95 evening purple | cinematic and local, but three colors to keep disciplined and gold as text on white fails contrast |
| daladala yellow | #facc15 with black | maximum visibility, but yellow floods the ui badly. it works as a black icon with a yellow mark, not as the app |

gate A: the papo brand (logo and tagline), contracts and at least one payment aggregator account are done. nothing shoots without signed likeness rights.

# 3. phase 1: content pilot (week 1 to week 4, runs parallel to phase 0)

| week | work |
|---|---|
| 1 | pick one genre, write 10 episodes, cast 3 actors, lock one reusable location |
| 2 | shoot 5 episodes, 7 to 10 shooting days, 1080p capture, backup power, two connections |
| 3 | edit, sound design, burned subtitles, poster frames, 9:16 |
| 4 | finish to 15 free episodes, localise titles and thumbnails |

- ai is used for posters, ad cuts, dubbing and fantasy shots, not for the faces in the dialogue scenes. tools and links for the whole pipeline: section 15.
- pipeline per episode: script to beat sheet to shot list to shoot to edit to publish. shot list lives as a csv so re-edits are cheap.

gate B: the first 5 seconds work with the sound off. if they do not, fix the hook before anything is built.

# 4. phase 2: pwa build (week 3 to week 6)

stack: next.js on vercel, supabase for auth and data, cloudflare r2 for video with signed urls, hls.js in the player, one payment aggregator for checkout, sms otp for login.

| module | scope |
|---|---|
| auth | phone number, sms otp, session, no email required |
| player | hls 240p/360p/480p, data-saver toggle, poster first, only the next episode preloads |
| catalog | shelves, episode list, search, continue watching |
| paywall | unlock per episode, weekly vip, season pass; tzs pricing from config, not hard-coded |
| checkout | mobile money via aggregator, webhook verification, sms receipt, retry on failure |
| admin | upload episode, set free or paid, set price, see revenue and completion |
| analytics | install source, episode 1 to 5 completion, paywall view to paid, repeat unlock |
| perf | loads under 3s on a 3g phone, pwa manifest, install prompt, web push for episode drops |

delivery: vercel preview deploy per pull request, a staging domain with test pricing, seed data from the pilot.

gate C: staging checkout completes with real money end to end, and the home feed scrolls without jank on a mid-tier android.

# 5. phase 3: soft launch (week 7 to week 8)

- 15 free episodes live, paywall at episode 15.
- price test: tzs 500 unlock vs tzs 1000 unlock, split by new visitor.
- distribution: tiktok and instagram reels with the best 30 to 45 second cut, whatsapp status, one radio or tv mention, influencer codes with revenue share. the name on every cut is papo.
- capture: whatsapp number on every share path, a channel for episode drops.

# 6. phase 4: measure and decide (week 9 to week 12)

| metric | read at |
|---|---|
| cost per install | week 12, by channel |
| episode 1 to 5 completion | week 4 and week 12 |
| paywall view to paid | week 12 |
| repeat unlock, d7 retention | week 12 |
| arpu and revenue per episode | week 12 |

gate D (week 12): scale if there are paying users coming back without paid ads, and revenue per season clears the content cost. otherwise cut spend, keep the pwa, and rework the hook or the price. this is the only kill switch that matters.

# 7. phase 5: react native with expo (month 3 to month 4)

- expo sdk + typescript, new architecture and hermes enabled (`newArchEnabled: true`), flashlist for every list, expo-image for images, reanimated for anything that moves.
- native modules: mobile money sdk, sms or otp, background playback, offline download of one or two episodes, expo-notifications for push, sqlite for local state.
- the backend is the same one the pwa uses. one api, two clients. no second database.
- performance budget: 60fps scroll on a 2gb android go device, cold start under 2s, aab under 25mb.
- build: eas build for development and preview, expo-updates for javascript-only fixes, never for native changes.

gate E: 60fps scroll, cold start under 2s, and checkout works on a real 2gb device with real mobile money.

# 8. phase 6: final deployment (month 4 to month 5)

## 8a. ship the apk from your own site first

like reelshort does: a direct download from the site, plus the pwa. no store policy risk, no billing policy risk, and mobile money stays the checkout. this is the primary channel in tanzania.

## 8b. google play second

- play console: $25, identity verification, developer name.
- build: `eas build --platform android --profile production` producing an aab.
- listing: title "papo", short and full description built from the tagline, 4 to 8 phone screenshots, feature graphic, category (entertainment), content rating questionnaire, data safety form, privacy policy url, support email.
- policy note: play requires its own billing for in-app digital goods. either price coins through play billing where it works, or keep digital goods on the web checkout and treat the store build as the free storefront. decide before submission, not after the rejection.
- rollout: internal testing, then closed, then open, then production at 10% to 50% to 100% staged rollout. crash rate under 1% before each step up.
- monitoring: sentry on both clients, revenue webhook alerts, a daily completion report.

## 8c. launch checklist

- [ ] privacy policy and terms urls live
- [ ] data safety form matches what is actually collected
- [ ] content rating filed, 18+ if the dramas require it
- [ ] otp and receipts tested on vodacom, yas and airtel numbers
- [ ] refund and failed-payment paths tested
- [ ] rollback plan: previous build retained, ota disabled if native changed
- [ ] support inbox and whatsapp line staffed

# 9. phase 7: scale (month 5 onward)

- telco bundles: zero-rated or bundled video with vodacom, yas, airtel, halotel. this is the single biggest reach unlock.
- expand the language set: swahili first, then kenya, uganda, rwanda with the same cuts and new dubs.
- content cadence: one season at a time, 40 to 60 episodes, kill or renew it based on the data.
- revenue mix target: mobile money unlocks 60 to 80%, telco rev share 10 to 20%, ads and sponsors 10 to 20%.

# 10. budget (rough)

| line | pilot (5 episodes) | season (40 to 60) |
|---|---|---|
| content | $2k to $6k | $5k to $15k leaning on ai, $10k to $30k live action |
| tools and hosting | $50 to $100 / month | $200 to $500 / month |
| sms otp and receipts | $50 to $100 | $200 to $500 |
| ads test | $300 to $1000 | scaled to what the data proves |
| play console | $25 once | $25 once |
| contingency | 15% | 15% |

# 11. team

- solo: product, backend, pwa, mobile, analytics.
- contract: editor, sound, 3 actors, one camera operator for the pilot, poster and ad creative.
- rule: no new hire until gate D passes.

# 12. risks

| risk | mitigation |
|---|---|
| content does not hook | gate B before build spend; kill by week 12 |
| mobile money payments fail | aggregator webhook + sms receipt + retry; two aggregators if volume allows |
| data cost kills retention | 240p default, poster-first, data saver, telco bundle in phase 7 |
| play store policy rejection | apk from own site is the primary channel anyway |
| piracy | watermark, weekly release, last 2 episodes stay paid |
| power and bandwidth | backup power, two connections, 1080p capture delivered at 480p |

# 13. timeline at a glance

| when | phase | gate |
|---|---|---|
| week 1 to 2 | foundations | A: papo brand, contracts, aggregator |
| week 1 to 4 | content pilot | B: hook works silent |
| week 3 to 6 | pwa build | C: staging checkout real |
| week 7 to 8 | soft launch, price test | |
| week 9 to 12 | measure | D: scale or stop |
| month 3 to 4 | react native with expo | E: 60fps on 2gb |
| month 4 to 5 | final deployment | checklist 8c |
| month 5 onward | scale, telco bundles | |

# 14. definition of done

the app is deployed when: papo is live as a pwa and installable, the papo apk downloads from the site, the play store build is in staged rollout under the name papo, mobile money completes on all three networks, sentry is quiet, the daily completion report arrives, and there is a rollback that has been tested once.

# 15. tools and links

every tool named in this plan, with its website. the ai production tools are the pipeline from app.md section 4: keyframes first, then image-to-video, never text-to-video for faces. openart is in as the first stop for posters, keyframes and quick image-to-video tests, several models in one place. paid tools need a usd card; the local/open stack (comfyui and the open models) runs on rented gpus and local installs.

| category | tool | website | use in papo |
|---|---|---|---|
| keyframes / posters | [OpenArt](https://openart.ai) | [https://openart.ai](https://openart.ai) | posters, keyframes, image-to-video tests; several models in one place |
| keyframes / posters | [Flux (Black Forest Labs)](https://blackforestlabs.ai) | [https://blackforestlabs.ai](https://blackforestlabs.ai) | keyframes |
| keyframes / posters | [SDXL (Stability AI)](https://stability.ai) | [https://stability.ai](https://stability.ai) | keyframes, inpaint/outpaint |
| keyframes / posters | [Midjourney](https://www.midjourney.com) | [https://www.midjourney.com](https://www.midjourney.com) | keyframes, style tests |
| keyframes / posters | [Ideogram](https://ideogram.ai) | [https://ideogram.ai](https://ideogram.ai) | keyframes, poster text |
| keyframes / posters | [Kling Image](https://klingai.com) | [https://klingai.com](https://klingai.com) | keyframes |
| keyframes / posters | [Imagen (Google)](https://deepmind.google/technologies/imagen/) | [https://deepmind.google/technologies/imagen/](https://deepmind.google/technologies/imagen/) | keyframes |
| image-to-video | [Kling](https://klingai.com) | [https://klingai.com](https://klingai.com) | image-to-video, main api pick |
| image-to-video | [Runway Gen-4](https://runwayml.com) | [https://runwayml.com](https://runwayml.com) | image-to-video |
| image-to-video | [Luma](https://lumalabs.ai) | [https://lumalabs.ai](https://lumalabs.ai) | image-to-video |
| image-to-video | [Hailuo (MiniMax)](https://www.minimax.io) | [https://www.minimax.io](https://www.minimax.io) | image-to-video |
| image-to-video | [Google Veo](https://deepmind.google/models/veo/) | [https://deepmind.google/models/veo/](https://deepmind.google/models/veo/) | image-to-video |
| image-to-video | [OpenAI Sora](https://sora.com) | [https://sora.com](https://sora.com) | image-to-video tests |
| image-to-video | [Pika](https://pika.art) | [https://pika.art](https://pika.art) | image-to-video tests |
| image-to-video | [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | [https://github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) | local/open graph: flux to wan i2v to rife to upscale |
| image-to-video | [Wan 2.x](https://github.com/Wan-Video/Wan2.1) | [https://github.com/Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1) | open image-to-video, rented gpu |
| image-to-video | [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | [https://github.com/Tencent-Hunyuan/HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | open image-to-video, rented gpu |
| image-to-video | [LTX-Video](https://github.com/Lightricks/LTX-Video) | [https://github.com/Lightricks/LTX-Video](https://github.com/Lightricks/LTX-Video) | open image-to-video, rented gpu |
| image-to-video | [CogVideoX](https://github.com/THUDM/CogVideoX) | [https://github.com/THUDM/CogVideoX](https://github.com/THUDM/CogVideoX) | open image-to-video, rented gpu |
| image-to-video | [Mochi](https://github.com/genmoai/mochi) | [https://github.com/genmoai/mochi](https://github.com/genmoai/mochi) | open image-to-video, rented gpu |
| voice / lipsync / music | [ElevenLabs](https://elevenlabs.io) | [https://elevenlabs.io](https://elevenlabs.io) | tts, sfx |
| voice / lipsync / music | [MiniMax](https://www.minimax.io) | [https://www.minimax.io](https://www.minimax.io) | tts voices |
| voice / lipsync / music | [Fish Audio](https://fish.audio) | [https://fish.audio](https://fish.audio) | tts |
| voice / lipsync / music | [OpenAI TTS](https://openai.com) | [https://openai.com](https://openai.com) | tts fallback |
| voice / lipsync / music | [Hedra](https://www.hedra.com) | [https://www.hedra.com](https://www.hedra.com) | lipsync |
| voice / lipsync / music | [HeyGen](https://www.heygen.com) | [https://www.heygen.com](https://www.heygen.com) | lipsync |
| voice / lipsync / music | [Sync.so](https://sync.so) | [https://sync.so](https://sync.so) | lipsync |
| voice / lipsync / music | [LatentSync](https://github.com/bytedance/LatentSync) | [https://github.com/bytedance/LatentSync](https://github.com/bytedance/LatentSync) | local lipsync |
| voice / lipsync / music | [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) | [https://github.com/Rudrabha/Wav2Lip](https://github.com/Rudrabha/Wav2Lip) | local lipsync |
| voice / lipsync / music | [Suno](https://suno.com) | [https://suno.com](https://suno.com) | music |
| voice / lipsync / music | [Udio](https://www.udio.com) | [https://www.udio.com](https://www.udio.com) | music |
| voice / lipsync / music | [Freesound](https://freesound.org) | [https://freesound.org](https://freesound.org) | sfx library |
| edit / finish | [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) | [https://www.blackmagicdesign.com/products/davinciresolve](https://www.blackmagicdesign.com/products/davinciresolve) | edit, grade, 9:16 timeline |
| edit / finish | [CapCut](https://www.capcut.com) | [https://www.capcut.com](https://www.capcut.com) | edit, ad cuts, burned subtitles |
| edit / finish | [Premiere Pro](https://www.adobe.com/products/premiere.html) | [https://www.adobe.com/products/premiere.html](https://www.adobe.com/products/premiere.html) | edit alternative |
| edit / finish | [Topaz Video AI](https://www.topazlabs.com) | [https://www.topazlabs.com](https://www.topazlabs.com) | upscale |
| edit / finish | [RIFE](https://github.com/hzwer/ECCV2022-RIFE) | [https://github.com/hzwer/ECCV2022-RIFE](https://github.com/hzwer/ECCV2022-RIFE) | frame interpolation |
| edit / finish | [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | [https://github.com/xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | upscale (local/open) |
| edit / finish | [Whisper](https://github.com/openai/whisper) | [https://github.com/openai/whisper](https://github.com/openai/whisper) | subtitle drafts, fix names by hand |
| app stack | [Next.js](https://nextjs.org) | [https://nextjs.org](https://nextjs.org) | pwa (phase 2) |
| app stack | [Vercel](https://vercel.com) | [https://vercel.com](https://vercel.com) | hosting, preview deploys |
| app stack | [Supabase](https://supabase.com) | [https://supabase.com](https://supabase.com) | auth and data (phase 2) |
| app stack | [Cloudflare R2](https://www.cloudflare.com/products/r2/) | [https://www.cloudflare.com/products/r2/](https://www.cloudflare.com/products/r2/) | video storage, signed urls |
| app stack | [HLS.js](https://github.com/video-dev/hls.js) | [https://github.com/video-dev/hls.js](https://github.com/video-dev/hls.js) | player, 240p/360p/480p |
| app stack | [Expo](https://expo.dev) | [https://expo.dev](https://expo.dev) | react native, eas build (phase 5) |
| app stack | [Sentry](https://sentry.io) | [https://sentry.io](https://sentry.io) | error monitoring |
| app stack | [Brevo](https://www.brevo.com) | [https://www.brevo.com](https://www.brevo.com) | sms otp and receipts option |
| app stack | [ClickPesa](https://clickpesa.com) | [https://clickpesa.com](https://clickpesa.com) | mobile money aggregator option |
| app stack | [Selcom](https://selcom.net) | [https://selcom.net](https://selcom.net) | mobile money aggregator option |
| app stack | [Azampay](https://azampay.co.tz) | [https://azampay.co.tz](https://azampay.co.tz) | mobile money aggregator option |
| app stack | [Pesapal](https://www.pesapal.com) | [https://www.pesapal.com](https://www.pesapal.com) | mobile money aggregator option |
