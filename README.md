# Georgeprime briefs

Same text as the JSON files. No login required.

- [day.json](day.json) and [day.md](day.md)
- [week.json](week.json) and [week.md](week.md)
- [month.json](month.json) and [month.md](month.md)
- [health.json](health.json)

## day

Day Brief
Window start: 2026-12-11 Europe/Zurich
Horizon: Short term. What matters in the next hours.
Updated: 2026-12-11T22:45:05.872Z

Analysis
Topic: Next hours. A reported Ledger Taproot key leak is the concrete Bitcoin item. Quantum posts are claims, not an immediate action.
Bitcoin: Excellion reports Ledger's Bitcoin app used raw TRNG nonces for Taproot instead of BIP-340 synthetic nonces, and that the bias let attackers recover the private key. He says Anti-Exfil, from Blockstream in 2021, would have prevented it if present before app 2.6.0, which he dates to Nov 2026. Reported step: update to 2.6.0 or later and move bc1p funds. SimplyBitcoin reports an urgent warning for Ledger users with taproot (bc1p) addresses: update firmware and the Bitcoin app to the latest versions. Lopp reports no action is required for CasaHODL users with a Ledger in their quorum. Separately, DocumentingBTC says developers published new code to secure the chain from quantum computers. pete_rizzo_ reports Jack Dorsey said a $40 billion Block will help upgrade Bitcoin for quantum, quoting "we will evaluate new research and support responsible upgrades." He also reports over 4,000 quantum-safe transactions confirmed, no soft fork required, and that the quantum threat is diminishing.
Tesla: None supplied.
What lasts: If the nonce report holds, exposed Taproot keys are the hours-scale issue. Reported response is update, then move bc1p funds, with the Casa quorum exception Lopp flags. Unverified.
What is noise: Quantum breaking headlines, the Block size figure, and "threat is diminishing" wording. Not an action for the next hours.
Open questions: Which app versions and which bc1p funds are exposed? Does an update stop it, or must funds still move? Does the Casa note cover only Casa quorums? What code was published, and what do the reported 4,000 transactions change?

Viral posts:
Bitcoin viral originals since 2026-12-11, views at least 8000:
@DocumentingBTC 2026-12-11 17:44 views=356056
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bill Gates says AI has made it possible to break into Bitcoin’s cryptographic algorithms.
https://x.com/DocumentingBTC/status/2131445082502914156

@saylor 2026-12-11 13:56 views=208786
Bitcoin is secure. Worry about everything else.
https://x.com/saylor/status/2131387588422291860

@DocumentingBTC 2026-12-11 15:19 views=54789
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: The first quantum resistant multi-signature Bitcoin transaction has been sent.
https://x.com/DocumentingBTC/status/2131408545891639517

@Excellion 2026-12-11 01:52 views=48592
If Ledger had implemented Anti-Exfil (from @Blockstream in 2021) in their Bitcoin app before 2.6.0 (released Nov 2026), it wouldn’t have leaked Taproot keys via raw TRNG nonces. Update to 2.6.0+ and move bc1p funds to a 
https://x.com/Excellion/status/2131205348304285842

@BitcoinMagazine 2026-12-11 12:51 views=47048
JUST IN: 🇺🇸 BlackRock bought nearly 5,000 BTC worth $237.6 million for its spot Bitcoin ETF over the last 3 days 👀  The world’s largest asset manager is grabbing cheap sats 🚀
https://x.com/BitcoinMagazine/status/2131371416419442733

@BitcoinMagazine 2026-12-11 15:02 views=42219
JUST IN: Ledger says taproot accounts that sent Bitcoin using its Bitcoin app before version 2.6.0 may be at risk and urges affected users to move funds today.
https://x.com/BitcoinMagazine/status/2131404227486564677

@BitcoinMagazine 2026-12-11 17:38 views=42056
NEW: Bill Gates says AI has “made it possible” to break into Bitcoin’s algorithm…  Meanwhile, the US government says recent AI advances “do not present an immediate and widespread threat” 🤔
https://x.com/BitcoinMagazine/status/2131443469398991314

@Excellion 2026-12-11 02:04 views=40323
Sadly it seems this was indeed the next attack.  Ledger’s Bitcoin app used raw TRNG nonces for Taproot instead of BIP-340 synthetic nonces. The bias let attackers recover the private key. Anti-Exfil would’ve prevented it
https://x.com/Excellion/status/2131208451380678912

@phongle 2026-12-11 19:04 views=38679
AI has made it possible to rebuild and replace Microsoft Office, the cash cow behind a $3 trillion company. That is a far more immediate and existential threat than AI poses to Bitcoin.
https://x.com/phongle/status/2131465037252379114

@adam3us 2026-12-11 13:47 views=34353
new draft paper "Hologram ZK-based rescue for Casascius coins" from @blksresearch @blockstream research by @olkurbatov @DmKjUA @kravchenkopo on how to reclaim UTXOs with ZKP proof of knowledge of the minikey (physical bi
https://x.com/adam3us/status/2131385366766661648

@Strategy 2026-12-11 20:30 views=34029
A fortress balance sheet, built on Bitcoin. $45B of liquid assets against $6.7B of debt, a higher ratio than any Mag 7 company. $MSTR
https://x.com/Strategy/status/2131486783762210870

@APompliano 2026-12-11 18:19 views=33286
Bitcoin is the same asset it was a year ago.  The macro environment, AI industry, and public narratives have changed, but bitcoin is still producing block-after-block.  Anyone who liked it at $125,000 should love it at $
https://x.com/APompliano/status/2131453870761017534

@jamesob 2026-12-11 19:45 views=32641
Hashcover: a proposal to safeguard Bitcoin from an ECC break with minimal risk.  ---  An important step for Bitcoin is generalizing its security beyond a single crypto system. While we are not aware of any substantiated 
https://x.com/jamesob/status/2131475522525831211

@DocumentingBTC 2026-12-11 00:55 views=31696
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bitcoin developers publish new code to secure the blockchain from quantum computers.
https://x.com/DocumentingBTC/status/2131191131639828822

@BitcoinMagazine 2026-12-11 13:45 views=28189
JUST IN: World's largest crypto exchange Binance says "there is no public evidence that today's quantum computers can break the signatures that secure Bitcoin" 👀  "Users do not need to move their assets"
https://x.com/BitcoinMagazine/status/2131384841950077192

@BitcoinMagazine 2026-12-11 19:38 views=27955
JUST IN: More than 600,000 BTC have moved to addresses with hidden public keys since the NSA’s December 2nd encryption warning, according to Galaxy Research 👀  That’s more than 3% of all Bitcoin 💥
https://x.com/BitcoinMagazine/status/2131473815972827501

@BitcoinMagazine 2026-12-11 16:37 views=24168
JUST IN: 🇺🇸 FDIC Board has approved a final rule to implement requirements of the GENIUS Act, taking effect January 18 👀
https://x.com/BitcoinMagazine/status/2131428103562142065

@jackmallers 2026-12-11 17:57 views=22976
The Fed hiked rates. We passed it straight back to Bitcoiners.  @Strike now pays 3.85% on cash, paid in bitcoin or dollars. Individuals and businesses.  If the Fed is going to make massive policy errors, we might as well
https://x.com/jackmallers/status/2131448192105406578

@jackmallers 2026-12-11 20:11 views=20853
Lost my bitcoins in a boating accident. These dolphins broke Elliptic Curve Cryptography
https://x.com/jackmallers/status/2131481961017364734

@Strategy 2026-12-11 15:05 views=20713
Strategy found Bitcoin in 2020 amid fear, uncertainty, and doubt. $MSTR
https://x.com/Strategy/status/2131405099276665126

@BitcoinMagazine 2026-12-11 14:17 views=20657
JUST IN: Michael Saylor says "Bitcoin is secure. Worry about everything else." 👀
https://x.com/BitcoinMagazine/status/2131392989402443781

@pete_rizzo_ 2026-12-11 00:46 views=17967
BREAKING: BILLIONAIRE JACK DORSEY JUST SAID $40 BILLION BLOCK WILL ACTIVELY HELP UPGRADE #BITCOIN FOR QUANTUM  “WE WILL EVALUATE NEW RESEARCH AND SUPPORT RESPONSIBLE UPGRADES”  BLOCK IS AS WE SPEAK ASSISTING EFFORTS TO P
https://x.com/pete_rizzo_/status/2131188912366166016

@BitcoinMagazine 2026-12-11 18:11 views=16775
JUST IN: Bitcoin Core contributor jarolrod says they completed what he believes is the first post-quantum SHRINCS multisig transaction 👀  Developers are moving with insane speed 👏
https://x.com/BitcoinMagazine/status/2131451916903133642

@DocumentingBTC 2026-12-11 11:59 views=15804
The CRAZY reason AI might not hack Bitcoin
https://x.com/DocumentingBTC/status/2131358190218715505

@pete_rizzo_ 2026-12-11 12:11 views=15596
BREAKING: 🇦🇷 ARGENTINA'S GOVERNMENT JUST SENT CONGRESS A BILL THAT WOULD LET CITIZENS USE #BITCOIN AS COLLATERAL FOR LOANS  46,000,000 ARGENTINES COULD SOON BORROW AGAINST THEIR BTC WITHOUT SELLING IT  ABSOLUTELY MASSIVE
https://x.com/pete_rizzo_/status/2131361326903525521

@BitcoinMagazine 2026-12-11 14:41 views=15532
LIVE: BTC Faces Record 10th Straight Down Week, Devs Accelerate Post-Quantum Proposal | BMTV Dec. 11, 2026 https://x.com/i/broadcasts/2nQXXLrmblgKLa
https://x.com/BitcoinMagazine/status/2131398970148573336

@dotkrueger 2026-12-11 16:12 views=14868
Whether you personally like it or not, Bitcoin will upgrade.   The custodians, exchanges, miners and devs will endorse.  This is going to happen.
https://x.com/dotkrueger/status/2131421800466960751

@BitBoxSwiss 2026-12-11 08:42 views=13707
We can confirm that BitBox devices are not affected by what appears to be a Taproot related security issue in another manufacturers hardware wallets.
https://x.com/BitBoxSwiss/status/2131308523342516437

@TFTC21 2026-12-11 16:33 views=12346
LIVE: Bitcoin's Curve Ball | Rabbit Hole Recap at PubKey w/ @MartyBent, @tpacchia, @intangiblecoins & @Rob1Ham https://x.com/i/broadcasts/2brvmQEaoZbbaX
https://x.com/TFTC21/status/2131427184359145514

@pete_rizzo_ 2026-12-11 03:10 views=10674
JUST IN: OVER 4,000 QUANTUM-SAFE #BITCOIN TRANSACTIONS HAVE NOW BEEN CONFIRMED ON THE BLOCKCHAIN   NO SOFT FORK OR UPGRADE REQUIRED  THE QUANTUM THREAT IS DIMINISHING BY THE DAY  DON’T BELIEVE THE FUD. HODL 🔥
https://x.com/pete_rizzo_/status/2131224955698176437

@lopp 2026-12-11 13:13 views=10406
2 months to flatten the elliptic curve. 🫠
https://x.com/lopp/status/2131376859753390477

@pete_rizzo_ 2026-12-11 19:07 views=9038
JUST IN: 🇦🇪 ABU DHABI'S SECURITIES EXCHANGE JUST LAUNCHED ITS FIRST-EVER #BITCOIN ETF  THE MIDDLE EAST’S RICHEST CAPITAL MARKET NOW HAS DIRECT ACCESS TO BTC  BILLIONS ARE ABOUT TO FLOW  HERE WE GO 🚀
https://x.com/pete_rizzo_/status/2131465915116278153

@lopp 2026-12-11 01:58 views=8389
No action is required by @CasaHODL users who have a Ledger device in their quorum. https://x.com/robertjfclarke/status/2131155113192329631
https://x.com/lopp/status/2131207051296514305

@SimplyBitcoin 2026-12-11 03:14 views=8192
URGENT: 🚨 Security warning for Ledger users storing Bitcoin in a taproot (bc1p…) address.     You should immediately:   1️⃣ Update your Ledger: firmware and the Bitcoin app to the latest versions. If your device is runni
https://x.com/SimplyBitcoin/status/2131226009907196195

Tesla watched accounts, originals since then. Views at least 8000, or views unknown:
@Tesla 2026-12-10 23:24Z views=649509
See your contribution to a world of amazing abundance this year Passport for your vehicle & Recharged for your home now rolling out in the Tesla app https://t.co/hjkKP8sEVb
https://x.com/Tesla/status/2131168125748216296

@SawyerMerritt 2026-12-11 01:41Z views=205680
53 new Tesla Semi trucks spotted in Nevada. https://t.co/OMylxVlcpZ
https://x.com/SawyerMerritt/status/2131202658601967660

@SawyerMerritt 2026-12-10 23:43Z views=123376
New details about Tesla’s Cybercab rollout in Miami were revealed at tonight’s launch party: • There are currently 200 Cybercabs in the active fleet in Miami, with another ~100 being added tomorrow (300 total). • Thousands more will be added in the coming months • Tesla is
https://x.com/SawyerMerritt/status/2131172877269348369

@SawyerMerritt 2026-12-10 23:19Z views=95930
Cybercab launch party tonight in Miami https://t.co/MjZoLXVY3c
https://x.com/SawyerMerritt/status/2131166951905116280

@SawyerMerritt 2026-12-11 18:16Z views=92400
Elon on the New York Post report today that said he wanted a large premium for Tesla and a discount for SpaceX in the merger negotiations:
https://x.com/SawyerMerritt/status/2131453151102243009

@SawyerMerritt 2026-12-11 17:51Z views=74261
Cybercab production is cooking right now https://t.co/Bi73GXzi8j
https://x.com/SawyerMerritt/status/2131446707921834416

@SawyerMerritt 2026-12-11 14:36Z views=68289
The first Cybercab deliveries to customers for personal use are around the corner!
https://x.com/SawyerMerritt/status/2131397786151288848

@SawyerMerritt 2026-12-11 04:29Z views=55224
Tesla’s Robotaxi app is now ranked #1 in the Travel category on Apple’s App Store in the U.S. following today’s launch of Cybercab rides in Miami. https://t.co/Cs92LUAtgi
https://x.com/SawyerMerritt/status/2131244917993222234

@SawyerMerritt 2026-12-11 20:37Z views=40282
My SpaceX Raptor V3 bell just arrived. It's really nice. • 7" tall • Weighs 2.6 lbs (1,180g) • Metal • 1:16 scale "Created to celebrate the liftoff of SpaceX's historic IPO on June 12, 2026, the Raptor Bell commemorates SpaceX's achievements as the company building the https://t.co/XEArjUU73k
https://x.com/SawyerMerritt/status/2131488513979752462

@Teslarati 2026-12-11 03:11Z views=13991
I'd really love a Free Roam mode with FSD that lets us control upcoming Navigation with Grok via voice. Sometimes I just really want to sit in my Tesla and have it drive me around, vibe out to music and the ambient lighting
https://x.com/Teslarati/status/2131225235470836108

@Teslarati 2026-12-11 15:05Z views=13732
Looks like there was a Tesla Cybercab in an accident last night Here’s images of the accident scene; no details have been released https://t.co/uytbuOu9xM
https://x.com/Teslarati/status/2131405108756050146

@TeslaNerdDE 2026-12-11 16:22Z views=12396
🚨 Die neue Reality View aus FSD v15 könnte in der EU 🇪🇺 sogar Pflicht sein 👀 @NotAnFSDTracker hat sich das genauer angeschaut, und einige ihrer Funktionen sind laut den UNECE Regeln tatsächlich vorgeschrieben 📜 Tesla baut also nicht einfach nur eine schönere Visualisierung, https://t.co/oSZ1kCEGAJ
https://x.com/TeslaNerdDE/status/2131424364155314328

@Teslarati 2026-12-11 15:21Z views=11062
Mixing it up this morning and trying out Map View on Tesla FSD v15.0.3 https://t.co/octPt5nAlv
https://x.com/Teslarati/status/2131409121769644530

@Teslarati 2026-12-10 23:24Z views=10114
Teslas are the safest cars in the world!
https://x.com/Teslarati/status/2131168283462078876

@Teslarati 2026-12-11 19:17Z views=8068
Elon comments on rumours surrounding the Tesla-SpaceX merger:
https://x.com/Teslarati/status/2131468482495869218

## week

Week Brief
Window start: 2026-12-07 Europe/Zurich
Horizon: Medium term. What has stayed loud this week.
Updated: 2026-12-11T22:45:10.255Z

Analysis
Topic: Quantum fear around Bitcoin stayed loud across several days, not one spike.
Bitcoin: From Dec 7 to Dec 11, posts kept returning to quantum computers and Bitcoin keys. Pompliano said the fear is overblown. Rizzo reported that Olaoluwa Osuntokun published quantum-safe code for BTC, and said he helped build Lightning. Adam Back said Bitcoin was early, with an intense 18 month research drive, and that SHRINCS has been live on a Bitcoin layer 2 for 9 months. He pointed readers to BTCconsortium. Saylor said Bitcoin is secure and to worry about everything else. He also said AI will take a job long before it takes Bitcoin. Bitcoin Magazine and DocumentingBTC both reported a Google Quantum AI estimate: 13 quantum computers, which do not currently exist, to crack one key in about 21 seconds. TheBlueMatt said proof of a 256k1 break before protective action can mean revealing the algorithm. Bitcoin Magazine also reported BitGo's 100 BTC bounty is still up, with quantum and AI said not to move the coins yet. Separately, Strategy reported buying 500 BTC and holding 853,000 BTC as of 12/6/26. One post said crashes let committed holders in. These are claims in posts, not verified facts.
Tesla: No Tesla originals in the supplied posts.
What lasts: Quantum security is the only subject that repeated across days and accounts. Medium term, the open split is threat timing versus code and layer 2 work already claimed.
What is noise: One crash line, one bounty headline, one Strategy print. One day is not a trend.
Open questions: Is the reported code on Bitcoin, on a layer 2, or only announced? Do those 13 machines exist? If revealing a 256k1 break is part of the risk, what evidence would justify a change?

Viral posts:
Bitcoin viral originals since 2026-12-07, views at least 8000:
@APompliano 2026-12-08 19:25 views=3919666
Quantum computing is the new FUD for crypto.  Here’s why the fear is overblown.
https://x.com/APompliano/status/2130383216242511964

@pete_rizzo_ 2026-12-07 08:47 views=485374
LEGENDARY #BITCOIN DEVELOPER OLAOLUWA OSUNTOKUN JUST PUBLISHED QUANTUM-SAFE CODE FOR BTC  WHILE EVERYONE WAS ARGUING ONLINE, HE WAS WRITING CODE  THE MAN WHO HELPED BUILD THE LIGHTNING NETWORK IS NOW BUILDING BTC'S QUANT
https://x.com/pete_rizzo_/status/2129860354540753336

@DocumentingBTC 2026-12-11 17:44 views=366368
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bill Gates says AI has made it possible to break into Bitcoin’s cryptographic algorithms.
https://x.com/DocumentingBTC/status/2131445082502914156

@Strategy 2026-12-07 13:02 views=226153
Strategy has acquired 500 $BTC and repurchased $293M of $STRC. As of 12/6/26, we hold 853,000 BTC and $4.5B of USD Assets. $MSTR https://www.strategy.com/press/strategy-acquires-500-btc-and-repurchases-293-million-of-str
https://x.com/Strategy/status/2129924483293266298

@saylor 2026-12-11 13:56 views=208786
Bitcoin is secure. Worry about everything else.
https://x.com/saylor/status/2131387588422291860

@TheBlueMatt 2026-12-10 14:05 views=207231
For those asking for proof of some kind of 256k1 break before Bitcoin takes any protective action - its worth recognizing that the act of proving such an algorithm exists (by revealing it, or revealing it via a potential
https://x.com/TheBlueMatt/status/2131027485630533720

@adam3us 2026-12-09 09:29 views=206566
bitcoin was early, pre-emptive on quantum, with an intense 18mo R&D drive. SHRINCS has been live on BTC layer2 for 9m already. bitcoin is ahead, which is how despite being the highest value, most conservative bitcoin lea
https://x.com/adam3us/status/2130595727034179690

@BitcoinMagazine 2026-12-09 13:06 views=165615
JUST IN: Google Quantum AI researchers estimate it would take 13 quantum computers (which do not currently exist) to crack a single Bitcoin key in about 21 seconds. 👀
https://x.com/BitcoinMagazine/status/2130650193112477887

@100trillionUSD 2026-12-08 12:31 views=148115
Bitcoin crashes are important  Crashes allow newcomers to enter. $120k+ feels like you missed it, $40k feels like an opportunity  Crashes flush out the quick buck tourists. You want investors that share the bitcoin visio
https://x.com/100trillionUSD/status/2130279097930600608

@saylor 2026-12-09 14:48 views=145757
AI will take your job long before it takes your Bitcoin.
https://x.com/saylor/status/2130676081732788502

@DocumentingBTC 2026-12-09 12:50 views=131434
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Google researches discover it would take 13 quantum computers, that do not exist yet, connected together to break a single Bitcoin key.
https://x.com/DocumentingBTC/status/2130646233857638692

@BitcoinMagazine 2026-12-08 20:45 views=130032
NEW: BitGo says CEO Mike Belshe’s 100 BTC bounty is still up for grabs for anyone who can steal it with AI or quantum computing 👀  “Quantum and AI can’t move your bitcoin, yet. 100 BTC is still sitting at that public add
https://x.com/BitcoinMagazine/status/2130403457932710291

@BitcoinMagazine 2026-12-10 18:07 views=129749
JUST IN: BitGo CEO Mike Belshe says they are leaving the 100 BTC in the public AI-hack bounty wallet 👀  “We’re gonna leave them there for foreseeable future. We don’t see any reason to move them...I guess at this point w
https://x.com/BitcoinMagazine/status/2131088315902243219

@adam3us 2026-12-09 13:15 views=126250
for investors interested in bitcoin security, follow the industry association providing guidance and information on bitcoin security, post-quantum, AI from an institutional outlook. follow @BTCconsortium launch members w
https://x.com/adam3us/status/2130652434112381070

@TheBlueMatt 2026-12-09 14:37 views=123999
Regarding the desires for a “choose your own adventure” approach to Bitcoin cryptography migration:  We want people to migrate to safety. We can’t just look at the “let me make my own decisions” response but also have to
https://x.com/TheBlueMatt/status/2130673100710924623

@adam3us 2026-12-08 13:22 views=117953
SHRINCS is optimized Lamport, hash-based sigs like NIST SLH-DSA. quantum has no advantage against hashes over classical (other than obvious O(n^{1/2}) from entangled q-bits, IFF they can be built at scale).  TL;DR: SHRIN
https://x.com/adam3us/status/2130292032170041812

@saylor 2026-12-07 13:02 views=117831
Strategy has acquired 500 $BTC and repurchased $293M of $STRC. As of 12/6/26, we hold 853,000 BTC and $4.5B of USD Assets. $MSTR https://www.strategy.com/press/strategy-acquires-500-btc-and-repurchases-293-million-of-str
https://x.com/saylor/status/2129924626583023969

@BitcoinMagazine 2026-12-08 18:22 views=111164
BREAKING: Anthropic will ban Claude users from working on breaking cryptography 👀
https://x.com/BitcoinMagazine/status/2130367369851621682

@BitcoinMagazine 2026-12-08 13:33 views=110841
JUST IN: Cypherpunk Adam Back says the SHRINCS proposal is "the robust long-term defense" against both AI and quantum threats 👀
https://x.com/BitcoinMagazine/status/2130294668080685075

@saylor 2026-12-08 14:13 views=101130
We’re living through the Quantum Panic. The irony is that investors are fleeing Bitcoin, the world’s most secure monetary network, for less secure alternatives. For those with a long time horizon, the opportunity is to b
https://x.com/saylor/status/2130304706975072369

@adam3us 2026-12-08 06:12 views=97043
rapid slide cryptanalytic risk is on complex algebraic hardness assumptions. and that's the limitation with ECC, LATTICE, RSA they lack lower bound hardness proofs. SHRINCS is non-algebraic, simple to understand, dates b
https://x.com/adam3us/status/2130183760930849022

@BitcoinMagazine 2026-12-10 19:18 views=93116
JUST IN: A Bitcoin Improvement Proposal for the post-quantum signature scheme SHRINCS has been submitted 👀
https://x.com/BitcoinMagazine/status/2131106312100454561

@pete_rizzo_ 2026-12-07 15:20 views=92206
BREAKING: BLACKROCK, FIDELITY, COINBASE AND STRATEGY JUST ANNOUNCED THEY WILL HELP FUND #BITCOIN'S QUANTUM UPGRADE  THEY ARE COMMITTING THEIR OWN ENGINEERS AND CRYPTOGRAPHERS TO ROLL IT OUT  THE BIGGEST MONEY ON EARTH IS
https://x.com/pete_rizzo_/status/2129959271722844212

@natbrunell 2026-12-08 19:00 views=92044
This year I ended up in the hospital, and the itemized bill showed I'd been charged twice for the same doctor thinking, once at a "moderate" rate and once at a "high" rate. Each one cost more than $1,200, and I never wou
https://x.com/natbrunell/status/2130377113903456304

@pete_rizzo_ 2026-12-10 13:17 views=88941
BREAKING: 🇺🇸 $28 BILLION EXCHANGE GIANT COINBASE JUST ANNOUNCED 100% OF THE #BITCOIN THEY HOLD WILL BE QUANTUM RESISTANT BY NEXT MONTH  "THERE IS NO IMMEDIATE RISK, BUT THE TIME TO UPDATE IS NOW"  AMERICA'S LARGEST EXCHA
https://x.com/pete_rizzo_/status/2131015353450762419

@Strategy 2026-12-08 16:58 views=82413
Bitcoin is global Digital Capital. $BTC
https://x.com/Strategy/status/2130346170765435180

@phongle 2026-12-07 15:26 views=81140
$MSTR ranks in the top 5 most traded stocks in the inaugural overnight session.
https://x.com/phongle/status/2129960765637394796

@Excellion 2026-12-10 19:04 views=81047
If Blue Matt continues to be the main communicator for the Bitcoin quantum workgroup, nothing’s happening in 2027.
https://x.com/Excellion/status/2131102731771527532

@APompliano 2026-12-07 13:56 views=80394
Bitcoin's market cap is below $1 trillion.  Talk about deep value territory.
https://x.com/APompliano/status/2129938030299349216

@BitcoinMagazine 2026-12-09 16:38 views=79866
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs recorded $632 million in net inflows over the past two trading sessions, as BTC jumps back above $50,000. 👀  Bullish! 🚀
https://x.com/BitcoinMagazine/status/2130703588384977346

@DocumentingBTC 2026-12-07 12:47 views=79012
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Elon Musk says Bitcoin has “plenty of time” to upgrade its cryptography against super intelligence and become quantum-proof.  "There is no need to panic. Bitcoin will be fine."
https://x.com/DocumentingBTC/status/2129920653033636035

@BitcoinMagazine 2026-12-10 13:50 views=77372
JUST IN: Coinbase announces they're aiming to make all their stored Bitcoin quantum-resistant by January 19 👀  “Coinbase has been preparing for this for years. Now it’s about accelerating our efforts.” 👏
https://x.com/BitcoinMagazine/status/2131023795846832558

@BitcoinMagazine 2026-12-07 20:20 views=76933
JUST IN: 🇸🇬 Singapore public company BitFuFu disclosed adding 347 Bitcoin to their treasury through mining operations. 👀      They now hold 1,801 Bitcoin 🚀
https://x.com/BitcoinMagazine/status/2130034826035990770

@BitcoinMagazine 2026-12-10 12:04 views=74480
JUST IN: 🇯🇵 Japanese public company Remixpoint says they will redirect surplus cash to buy up to ¥500 million of additional Bitcoin  Asia is buying the dip 👏
https://x.com/BitcoinMagazine/status/2130996984265990217

@adam3us 2026-12-07 09:56 views=74089
can we please not do the stupid thing: "PQ/AI risk, buy my shitcoin" pretty please. bitcoin is doing the adult conservative thing here, it's silly to pick a fight with bitcoins prudent timely approach when you're sitting
https://x.com/adam3us/status/2129877647631220996

@BitcoinMagazine 2026-12-09 15:35 views=73333
JUST IN: A Bitcoin miner from 2009 has moved 19,300 BTC since December 3rd, but none went to exchanges, according to Cairos Research.  "Transfers appear consistent with moving coins into newer wallets amid quantum securi
https://x.com/BitcoinMagazine/status/2130687726211252236

@APompliano 2026-12-07 12:45 views=70951
Bitcoin has erased almost all of its weekend losses.  Volatility works in both directions.  People love it when volatility helps them, but hate it when volatility goes against them.  Regardless of your view, just remembe
https://x.com/APompliano/status/2129920125012677098

@BitcoinMagazine 2026-12-07 14:12 views=70948
JUST IN: 🇺🇸 Public companies Strategy and Strive bought a combined 1,258 Bitcoin worth $58.6 million! 🚀    Strategy: 500 BTC  Strive: 758 BTC
https://x.com/BitcoinMagazine/status/2129942142131093749

@DocumentingBTC 2026-12-09 20:28 views=70221
Let us explain Bitcoin’s quantum-proof plan
https://x.com/DocumentingBTC/status/2130761421671874986

@BitcoinMagazine 2026-12-09 20:03 views=70052
JUST IN: Strike CEO Jack Mallers says the AI and quantum threat to Bitcoin is "largely overblown" 👀  "Bitcoin's gonna turn it into an opportunity where we're gonna take it, make Bitcoin the most AI resistant and quantum 
https://x.com/BitcoinMagazine/status/2130755276236341300

@BitcoinMagazine 2026-12-07 15:21 views=67581
JUST IN: The Bitcoin Security Consortium now supports "the plan to prioritize availability of post-quantum signatures in Bitcoin." 👀  "Members will help fund, review, and test these proposals, while respecting the indepe
https://x.com/BitcoinMagazine/status/2129959531237249043

@CaitlinLong_ 2026-12-09 16:45 views=67094
holy cow!
https://x.com/CaitlinLong_/status/2130705406683140559

@BitcoinMagazine 2026-12-08 12:08 views=66543
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs took in $214 million in net inflows yesterday 👀
https://x.com/BitcoinMagazine/status/2130273324735611068

@BitcoinMagazine 2026-12-07 16:36 views=65677
JUST IN: AnchorWatch CEO Rob Hamilton says a post-quantum Bitcoin upgrade "could be done well before the end of next year."  "I think there's a world where Bitcoin could even have this upgrade and activation done before 
https://x.com/BitcoinMagazine/status/2129978309241156047

@Strategy 2026-12-07 16:43 views=64804
Bitcoin's long track record is one of resilience and improvement. We remain confident in the community's ability to adapt if and when necessary. $BTC
https://x.com/Strategy/status/2129980231909822576

@BitcoinMagazine 2026-12-09 12:13 views=63364
JUST IN: Bitcoin developers release a revised quantum upgrade plan, to keep the original secp256k1 curve in hybrid signatures for "additive security" 👀
https://x.com/BitcoinMagazine/status/2130636965905412555

@Strategy 2026-12-09 18:17 views=62985
Our Reserve is nearly 7x our convertible debt. Our nearest put, $1.0B in September 2027, is covered over 40x. $MSTR
https://x.com/Strategy/status/2130728468769890726

@Strategy 2026-12-09 16:12 views=60743
In an age of abundance, the hardest asset prevails. $BTC
https://x.com/Strategy/status/2130697039063437705

@BitcoinMagazine 2026-12-08 16:10 views=58947
JUST IN 🇺🇸 SEC issues a new statement on proposed rules for broker-dealers to hold Bitcoin and crypto assets for customers.  "Today’s proposal represents another step forward in developing a comprehensive regulatory fram
https://x.com/BitcoinMagazine/status/2130334249156825476

@BitcoinMagazine 2026-12-09 14:27 views=57862
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs took in $418.2 million in net inflows yesterday 🚀
https://x.com/BitcoinMagazine/status/2130670799656772093

@DocumentingBTC 2026-12-10 14:24 views=57064
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Architect of Bitcoin’s cryptographic core software, Peter Wuille issues new statement on the quantum proof development plan:  “I do want to be realistic here. A migration away from secp256k1 is an extremely amb
https://x.com/DocumentingBTC/status/2131032284023152870

@DocumentingBTC 2026-12-07 16:14 views=55602
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: BlackRock, Fidelity, Coinbase, Strategy, and Block together signed a letter of support for the developers of Bitcoin to build quantum resistant updates to the protocol.
https://x.com/DocumentingBTC/status/2129972735581508042

@DocumentingBTC 2026-12-11 15:19 views=54789
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: The first quantum resistant multi-signature Bitcoin transaction has been sent.
https://x.com/DocumentingBTC/status/2131408545891639517

@pete_rizzo_ 2026-12-09 17:50 views=54646
BREAKING: 🇸🇪 SWEDEN’S NATIONAL CYBER SECURITY AGENCY AND ARMED FORCES JUST CO-AUTHORED A PAPER ON #BITCOIN QUANTUM  THEY REVEALED A SINGLE QUANTUM COMPUTER IS STILL TOO SLOW TO BREAK BTC  THE SWEDISH MILITARY IS OFFICIAL
https://x.com/pete_rizzo_/status/2130721869141553161

@BitcoinMagazine 2026-12-08 17:19 views=54443
JUST IN: 🇺🇸 UBS is teaming up with Galaxy to help eligible U.S. wealth clients move their Bitcoin into exchange traded products. 👀
https://x.com/BitcoinMagazine/status/2130351656696951160

@MartyBent 2026-12-10 15:11 views=54225
The rapidity with which we went from "AI labs have allegedly discovered a weakness in ECC" to having two very fleshed out bills set to go through the house that would KYC people leveraging open weight models is such an o
https://x.com/MartyBent/status/2131044207758364999

@BitcoinMagazine 2026-12-07 17:44 views=54054
NEW: 🇺🇸 Strive's latest purchase of 758 BTC has made them the 2nd largest public Bitcoin treasury company!  They now hold 44,210 BTC currently worth $2.09 billion 🚀
https://x.com/BitcoinMagazine/status/2129995497167585645

@BitcoinMagazine 2026-12-08 00:09 views=53935
JUST IN: Bitcoin developers release a comprehensive plan to add advanced cryptography to Bitcoin in order to counter threats from quantum and AI 👀
https://x.com/BitcoinMagazine/status/2130092280170057966

@BitcoinMagazine 2026-12-10 15:11 views=52553
JUST IN: Experimental post-quantum transactions have now been signed using ledger and Foundation Bitcoin hardware wallets. 👀  "The tests ran on SHRINCSnet with reported signing times of about 1 minute on a ledger and und
https://x.com/BitcoinMagazine/status/2131044227534729439

@BitcoinMagazine 2026-12-10 17:04 views=52114
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs saw $177.1 million in net inflows yesterday.  The three day winning streak has now recorded a positive $809.3 million 🚀
https://x.com/BitcoinMagazine/status/2131072680698781751

@adam3us 2026-12-07 18:53 views=51522
SHRINCS is coming... bullish.
https://x.com/adam3us/status/2130012843936506322

@RobinSeyr 2026-12-07 17:47 views=51221
SATA crashing further to $74 STRC stable above $90  This confirms:  -> Buybacks work  -> Yield increases don’t
https://x.com/RobinSeyr/status/2129996339421544559

@BitcoinMagazine 2026-12-08 15:04 views=51066
JUST IN: Bitcoin developers have published a design to upgrade the network's cryptography against AI and quantum threats 👀  "The proposal would add stronger digital signatures and a required quantum resistant backup." 👏
https://x.com/BitcoinMagazine/status/2130317708982194412

@peterktodd 2026-12-08 13:51 views=50469
The general story in the cryptography community has been that Anthropic proved that the seeds for secp256r1, etc. weren't NSA backdoors; they "only" skipped over a few valid parameters without explanation.  But that 100%
https://x.com/peterktodd/status/2130299198197072041

@TheBlueMatt 2026-12-09 11:11 views=49766
I appreciate all the bitcoiners who’ve been reaching out to ask how they can help with our proposal.  While we don’t know the details, I think it would be a *massive* unnecessary risk to ignore statements claiming to, an
https://x.com/TheBlueMatt/status/2130621271125926290

@Excellion 2026-12-11 01:52 views=48592
If Ledger had implemented Anti-Exfil (from @Blockstream in 2021) in their Bitcoin app before 2.6.0 (released Nov 2026), it wouldn’t have leaked Taproot keys via raw TRNG nonces. Update to 2.6.0+ and move bc1p funds to a 
https://x.com/Excellion/status/2131205348304285842

@DocumentingBTC 2026-12-07 14:11 views=48539
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Inventor of BitTorrent, Bram Cohen publishes new optimizations for Bitcoin quantum resistant hash-based signatures. By using only hash functions, they are far smaller than ~8KB standards and improve practicalit
https://x.com/DocumentingBTC/status/2129941993446953215

@APompliano 2026-12-08 14:02 views=48115
There is lots of negative sentiment in markets right now.  But the technologies of the future will continue to create value for investors.  I enjoyed talking to @RiggsReport about SpaceX, Tesla, Bitcoin, and AOC.  $SPCX 
https://x.com/APompliano/status/2130301980509888963

@natbrunell 2026-12-07 15:48 views=47272
Bitcoin crashed below $41k in what I'm calling the Quantum Panic of 2026.  What did AI actually discover? Is your Bitcoin safe? Can the network upgrade in time? And should Satoshi's coins be frozen?  Separating fact from
https://x.com/natbrunell/status/2129966248880730412

@BitcoinMagazine 2026-12-11 12:51 views=47048
JUST IN: 🇺🇸 BlackRock bought nearly 5,000 BTC worth $237.6 million for its spot Bitcoin ETF over the last 3 days 👀  The world’s largest asset manager is grabbing cheap sats 🚀
https://x.com/BitcoinMagazine/status/2131371416419442733

@saifedean 2026-12-07 10:10 views=46620
How I deal with the threat of quantum AI magic breaking bitcoin:  1- Reading Will Durant's The Story of Civilization  2- Eating steak  3- Stacking discounted sats vacated by hysterics who freaked out over CO2 & Covid  Th
https://x.com/saifedean/status/2129881316174794978

@DocumentingBTC 2026-12-07 15:52 views=46591
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: First recorded video in history of a cryptographic hardware wallet device being used to send quantum resistant Bitcoin transactions
https://x.com/DocumentingBTC/status/2129967317761311025

@jamesob 2026-12-08 01:38 views=45615
Here's what you need to internalize: there is a massive psychological operation going on right now to convince everyone that ECC is broken. This op will likely continue indefinitely, and I would guess that no conclusive 
https://x.com/jamesob/status/2130114794271240287

@lopp 2026-12-07 16:01 views=45504
The authoritarians are going to try to ban advanced math again.  In the 1990s they called it munitions export controls on cryptography.  In the 2020s they'll call it AI Safety.
https://x.com/lopp/status/2129969432764285432

@pete_rizzo_ 2026-12-10 17:33 views=43723
BREAKING: 🇺🇸 LABOR DEPARTMENT JUST PUBLISHED THE FINAL RULE TO ALLOW #BITCOIN IN 401(K)s  EFFECTIVE FEBRUARY 2027  $13 TRILLION IN RETIREMENT MONEY IS HEADING FOR BTC  ABSOLUTE GAMECHANGER 🔥
https://x.com/pete_rizzo_/status/2131079770146320845

@BitcoinMagazine 2026-12-11 15:02 views=42219
JUST IN: Ledger says taproot accounts that sent Bitcoin using its Bitcoin app before version 2.6.0 may be at risk and urges affected users to move funds today.
https://x.com/BitcoinMagazine/status/2131404227486564677

@BitcoinMagazine 2026-12-11 17:38 views=42056
NEW: Bill Gates says AI has “made it possible” to break into Bitcoin’s algorithm…  Meanwhile, the US government says recent AI advances “do not present an immediate and widespread threat” 🤔
https://x.com/BitcoinMagazine/status/2131443469398991314

@DocumentingBTC 2026-12-08 18:24 views=41798
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Anthropic to ban Claude users from attempting to break the cryptography of Bitcoin.
https://x.com/DocumentingBTC/status/2130367991896277172

@callebtc 2026-12-10 09:10 views=41350
bitcoin-stealing worm is propagating through primal web app  https://njump.to/nevent1qqsr2x75qntx9qj7rz09fytsk4nya34vnpfh9ga92lcukk99vaj0vnqpzamhxue69uhhyetvv9ujuurjd9kkzmpwdejhgtczyzamthdqu92k09ulq4p5q77uyqeadu9mkv8hy5f
https://x.com/callebtc/status/2130953355539136547

@APompliano 2026-12-08 14:50 views=40936
"I know that bitcoin, since I have been following it, is the Undertaker gif...then when you least expect it...it goes higher than it has ever been."  @stoolpresidente with better emotional control than most dudes on Wall
https://x.com/APompliano/status/2130314092581728648

@darosior 2026-12-09 03:43 views=40561
Additive security with time-tested secp256k1 makes sense.
https://x.com/darosior/status/2130508590343725497

@Excellion 2026-12-11 02:04 views=40323
Sadly it seems this was indeed the next attack.  Ledger’s Bitcoin app used raw TRNG nonces for Taproot instead of BIP-340 synthetic nonces. The bias let attackers recover the private key. Anti-Exfil would’ve prevented it
https://x.com/Excellion/status/2131208451380678912

@phongle 2026-12-11 19:04 views=38679
AI has made it possible to rebuild and replace Microsoft Office, the cash cow behind a $3 trillion company. That is a far more immediate and existential threat than AI poses to Bitcoin.
https://x.com/phongle/status/2131465037252379114

@APompliano 2026-12-09 15:16 views=38549
I sat down with @polinapompliano and talked through the quantum and AI cyber fears behind bitcoin's sell-off, ETF outflows, the Fed's expected rate hike under Kevin Warsh, and Elon Musk's push to merge SpaceX and Tesla. 
https://x.com/APompliano/status/2130682931295215897

@DocumentingBTC 2026-12-09 14:55 views=38452
You NEED to understand how Bitcoin updates
https://x.com/DocumentingBTC/status/2130677816865817029

@BitcoinMagazine 2026-12-07 04:01 views=38232
NEW: Elon Musk says Bitcoin has “plenty of time” to address the threat of AI cracking its cryptography 👀  “You can always solve this problem by adding more bits.”
https://x.com/BitcoinMagazine/status/2129788289511236021

@DocumentingBTC 2026-12-09 11:44 views=38092
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: 5,000 new quantum secure Bitcoin transactions have been sent on the blockchain.
https://x.com/DocumentingBTC/status/2130629722115899903

@pete_rizzo_ 2026-12-10 15:21 views=37827
JUST IN: 🇦🇷 PRESIDENT MILEI JUST SIGNED A LAW BANNING ARGENTINA'S CENTRAL BANK FROM PRINTING MONEY TO PAY THE GOVERNMENT'S BILLS  "WE ARE PUTTING AN END TO A 91-YEAR OLD SCAM"  THE PESO LOST ALMOST ALL ITS VALUE TO THE P
https://x.com/pete_rizzo_/status/2131046708222038342

@DocumentingBTC 2026-12-10 17:14 views=37235
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bitcoin mined in May of 2009 were just sent on the blockchain to more secure wallet addresses by the user. These are some of the oldest coins ever mined in the history of Bitcoin.
https://x.com/DocumentingBTC/status/2131075123331674358

@callebtc 2026-12-08 10:25 views=36132
Since we're all discussing the origins of NIST curve parameters and whether NSA might have slipped in a backdoor: Earlier this year, Anthropic discovered the origins of the NIST P-192, P-224, P-256, P-384, and P-521 seed
https://x.com/callebtc/status/2130247279571341641

@adam3us 2026-12-11 13:47 views=34353
new draft paper "Hologram ZK-based rescue for Casascius coins" from @blksresearch @blockstream research by @olkurbatov @DmKjUA @kravchenkopo on how to reclaim UTXOs with ZKP proof of knowledge of the minikey (physical bi
https://x.com/adam3us/status/2131385366766661648

@BitcoinMagazine 2026-12-08 19:34 views=34227
JUST IN: Finney Foundation’s Conner Brown says Bitcoin is ready to rise to the occasion as quantum and AI concerns mount.  “That is what we’ve been explaining to people in DC...Bitcoin is prepared for this moment” 👏
https://x.com/BitcoinMagazine/status/2130385564792664156

@Strategy 2026-12-11 20:30 views=34029
A fortress balance sheet, built on Bitcoin. $45B of liquid assets against $6.7B of debt, a higher ratio than any Mag 7 company. $MSTR
https://x.com/Strategy/status/2131486783762210870

@APompliano 2026-12-11 18:19 views=33286
Bitcoin is the same asset it was a year ago.  The macro environment, AI industry, and public narratives have changed, but bitcoin is still producing block-after-block.  Anyone who liked it at $125,000 should love it at $
https://x.com/APompliano/status/2131453870761017534

@jamesob 2026-12-11 19:45 views=32641
Hashcover: a proposal to safeguard Bitcoin from an ECC break with minimal risk.  ---  An important step for Bitcoin is generalizing its security beyond a single crypto system. While we are not aware of any substantiated 
https://x.com/jamesob/status/2131475522525831211

@DocumentingBTC 2026-12-11 00:55 views=31696
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bitcoin developers publish new code to secure the blockchain from quantum computers.
https://x.com/DocumentingBTC/status/2131191131639828822

@APompliano 2026-12-08 01:12 views=31099
The government will never stop printing money and the bitcoin miners will never stop producing blocks of transactions.  Everything else is FUD.
https://x.com/APompliano/status/2130108270387868032

@pete_rizzo_ 2026-12-08 15:03 views=30717
BREAKING: 🇺🇸 THE TRUMP ADMINISTRATION JUST APPROVED #BITCOIN FOR 401(K) RETIREMENT PLANS  TRILLIONS IN RETIREMENT MONEY CAN NOW FLOW INTO BTC   THIS IS MASSIVE 🔥
https://x.com/pete_rizzo_/status/2130317428538085812

@pete_rizzo_ 2026-12-07 14:29 views=29558
BREAKING: BITTORRENT CREATOR BRAM COHEN JUST UNVEILED A NEW QUANTUM-SAFE SIGNATURE DESIGN FOR #BITCOIN  HE BUILT IT OVER THE WEEKEND  HIS VERSION CAN MAKE BTC’S QUANTUM-SAFE SIGNATURES DRAMATICALLY SMALLER  THE CODE IS A
https://x.com/pete_rizzo_/status/2129946432312316148

@DocumentingBTC 2026-12-10 12:19 views=29422
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: The first quantum resistant Bitcoin transaction sent on the Lightning Network
https://x.com/DocumentingBTC/status/2131000796820935134

@APompliano 2026-12-07 00:48 views=29385
Those who harness the power of bitcoin and AI for the next decade will have a significant advantage.  Both technologies are built on the foundation of computational power, which is the most valuable commodity in modern s
https://x.com/APompliano/status/2129739726852632985

@DocumentingBTC 2026-12-09 02:10 views=28508
Don’t buy bitcoin, it will crash!
https://x.com/DocumentingBTC/status/2130485129336225936

@BitcoinMagazine 2026-12-11 13:45 views=28189
JUST IN: World's largest crypto exchange Binance says "there is no public evidence that today's quantum computers can break the signatures that secure Bitcoin" 👀  "Users do not need to move their assets"
https://x.com/BitcoinMagazine/status/2131384841950077192

@BitcoinMagazine 2026-12-11 19:38 views=27955
JUST IN: More than 600,000 BTC have moved to addresses with hidden public keys since the NSA’s December 2nd encryption warning, according to Galaxy Research 👀  That’s more than 3% of all Bitcoin 💥
https://x.com/BitcoinMagazine/status/2131473815972827501

@DocumentingBTC 2026-12-07 14:40 views=27946
Do not buy bitcoin, it will CRASH!
https://x.com/DocumentingBTC/status/2129949066130038822

@Excellion 2026-12-07 20:31 views=27649
Satoshi is locked in a cell. He is alive, dead, and jailed all at once, and nobody outside can tell which. Quantum computers mean the cell never opens. Before taking a stance on his coins, ask which Satoshi you are assum
https://x.com/Excellion/status/2130037513188466741

@Blockstream 2026-12-07 19:45 views=27459
SHRINCS is the hash-based post-quantum signature scheme that @blksresearch has been developing for Bitcoin, compact stateful signatures for normal use plus a robust stateless fallback, all resting on SHA-256.  Keep testi
https://x.com/Blockstream/status/2130025895272546566

@APompliano 2026-12-09 03:20 views=27300
They are going to print so much damn money.  This is a bitcoin commercial and most people just don’t realize it yet.
https://x.com/APompliano/status/2130502787469553722

@DocumentingBTC 2026-12-10 03:40 views=27296
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bitcoin mined in May of 2009 just moved on the blockchain for the first time. These are among the oldest coins ever moved in history.
https://x.com/DocumentingBTC/status/2130870360430248135

@jackmallers 2026-12-09 19:03 views=26965
A week ago they said AI and quantum would break Bitcoin. Today Bitcoin is working toward consensus on a quantum-resistant and AI-resistant upgrade.  Cloudflare can upgrade but Bitcoin can't? Please.  You come at the king
https://x.com/jackmallers/status/2130740217409581328

@darosior 2026-12-10 16:22 views=25766
People keep misunderstanding narrow-EC disabling (and Tripwire), and end up making a semantic error in proposing an "opt in Tripwire", which defeats the whole purpose.  I think this was well illustrated in an exchange be
https://x.com/darosior/status/2131062082070061130

@Strategy 2026-12-07 21:40 views=25658
Bitcoin is high-energy capital. Our balance sheet is engineered to harness it. $MSTR $STRC
https://x.com/Strategy/status/2130054812427338061

@pete_rizzo_ 2026-12-08 07:21 views=25065
JUST IN: ODDS NOW NEARLY 60% BLACKROCK TALKS #BITCOIN AND CRYPTO IN ITS NEXT EARNINGS CALL  THE WORLD'S LARGEST ASSET MANAGER KNOWS WHAT'S COMING  THE BEAR MARKET WILL END. CRYPTO WILL RISE  DON'T SELL YOUR BTC TO WALL S
https://x.com/pete_rizzo_/status/2130200957770170467

@pete_rizzo_ 2026-12-10 19:01 views=24712
BREAKING: #BITCOIN CORE DEVELOPERS JUST PUBLISHED A FORMAL BIP TO UPGRADE BTC WITH POST-QUANTUM SIGNATURES  THE FULL SPEC AND REFERENCE CODE FOR SHRINCS, A HASH-BASED POST-QUANTUM SCHEME, IS NOW AVAILABLE  THE SMARTES MI
https://x.com/pete_rizzo_/status/2131101969246806199

@BitcoinMagazine 2026-12-07 19:13 views=24664
JUST IN: 🇯🇵 Japan public company Remixpoint bought 127.5 Bitcoin worth $6 million 👀  They now hold 1,641 BTC 🚀
https://x.com/BitcoinMagazine/status/2130017983032705293

@jimmysong 2026-12-08 15:00 views=24601
Soft fork proposals are good. It's great to discuss all the mechanisms and tradeoffs. The problem with the current PQ discussion is that we have too little information.  Again, PQ UTXOs are already available. The soft fo
https://x.com/jimmysong/status/2130316616969699446

@DocumentingBTC 2026-12-08 12:43 views=24591
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: These Bitcoin open source developers propose a new update to protect the blockchain against future quantum computers and AI hacks.   — Pieter Wuille (Widely considered the most influential Bitcoin engineer sinc
https://x.com/DocumentingBTC/status/2130282136452104437

@BitcoinMagazine 2026-12-11 16:37 views=24168
JUST IN: 🇺🇸 FDIC Board has approved a final rule to implement requirements of the GENIUS Act, taking effect January 18 👀
https://x.com/BitcoinMagazine/status/2131428103562142065

@murchandamus 2026-12-09 18:19 views=23621
Regarding NSA backdoor on P-521:
https://x.com/murchandamus/status/2130729012637139315

@pete_rizzo_ 2026-12-08 19:45 views=23419
JUST IN: $4 BILLION GALAXY DIGITAL JUST TOLD BLOOMBERG “#BITCOIN WILL UPGRADE FOR QUANTUM FASTER THAN BIG BANKS”  “PEOPLE ARE GONNA BE VERY SURPRISED HOW FAST BTC UPGRADES”  STRATEGY, COINBASE, BLACKROCK AND OTHER INDUST
https://x.com/pete_rizzo_/status/2130388435970240992

Tesla watched accounts, originals since then. Views at least 8000, or views unknown:
@Tesla 2026-12-08 20:01Z views=3828051
https://t.co/Fe64GZ6Dv8
https://x.com/Tesla/status/2130392430231093463

@Tesla 2026-12-09 23:44Z views=830152
🧘‍♀️
https://x.com/Tesla/status/2130810759110369508

@Tesla 2026-12-07 18:42Z views=799026
Light at the end of the tunnel 📸 @Tescammobility https://t.co/s04xb3K0Au
https://x.com/Tesla/status/2130009964563644433

@Tesla 2026-12-10 22:11Z views=763495
FSD v15 preventing T-bone accident
https://x.com/Tesla/status/2131149852444954871

@Tesla 2026-12-07 21:59Z views=734454
FSD Supervised lets you arrive relaxed
https://x.com/Tesla/status/2130059749333033339

@FredLambert 2026-12-07 19:30Z views=670647
I suspect Elon Musk has developed a fetish for humiliation. https://t.co/7QVjJygvOO
https://x.com/FredLambert/status/2130022081802752472

@Tesla 2026-12-10 23:24Z views=649509
See your contribution to a world of amazing abundance this year Passport for your vehicle & Recharged for your home now rolling out in the Tesla app https://t.co/hjkKP8sEVb
https://x.com/Tesla/status/2131168125748216296

@SawyerMerritt 2026-12-11 01:41Z views=205680
53 new Tesla Semi trucks spotted in Nevada. https://t.co/OMylxVlcpZ
https://x.com/SawyerMerritt/status/2131202658601967660

@SawyerMerritt 2026-12-10 23:43Z views=123376
New details about Tesla’s Cybercab rollout in Miami were revealed at tonight’s launch party: • There are currently 200 Cybercabs in the active fleet in Miami, with another ~100 being added tomorrow (300 total). • Thousands more will be added in the coming months • Tesla is
https://x.com/SawyerMerritt/status/2131172877269348369

@SawyerMerritt 2026-12-10 23:19Z views=95943
Cybercab launch party tonight in Miami https://t.co/MjZoLXVY3c
https://x.com/SawyerMerritt/status/2131166951905116280

@SawyerMerritt 2026-12-11 18:16Z views=92400
Elon on the New York Post report today that said he wanted a large premium for Tesla and a discount for SpaceX in the merger negotiations:
https://x.com/SawyerMerritt/status/2131453151102243009

@SawyerMerritt 2026-12-11 17:51Z views=74261
Cybercab production is cooking right now https://t.co/Bi73GXzi8j
https://x.com/SawyerMerritt/status/2131446707921834416

@SawyerMerritt 2026-12-11 14:36Z views=68289
The first Cybercab deliveries to customers for personal use are around the corner!
https://x.com/SawyerMerritt/status/2131397786151288848

@SawyerMerritt 2026-12-11 04:29Z views=55224
Tesla’s Robotaxi app is now ranked #1 in the Travel category on Apple’s App Store in the U.S. following today’s launch of Cybercab rides in Miami. https://t.co/Cs92LUAtgi
https://x.com/SawyerMerritt/status/2131244917993222234

@SawyerMerritt 2026-12-11 20:37Z views=40282
My SpaceX Raptor V3 bell just arrived. It's really nice. • 7" tall • Weighs 2.6 lbs (1,180g) • Metal • 1:16 scale "Created to celebrate the liftoff of SpaceX's historic IPO on June 12, 2026, the Raptor Bell commemorates SpaceX's achievements as the company building the https://t.co/XEArjUU73k
https://x.com/SawyerMerritt/status/2131488513979752462

@FredLambert 2026-12-08 16:10Z views=38885
Again. I'm telling you. He can't stop himself. Here's another self-own. https://t.co/y4FUfKxnfv
https://x.com/FredLambert/status/2130334146006315019

@FredLambert 2026-12-07 02:57Z views=30552
Elon Musk can’t do interviews with real journalists because he would have to be pressed on his many lies, including lying about his relationship with Epstein. Instead, he sits down with Russian asset Tim Pool. Brillant. https://t.co/qEKecns7qO
https://x.com/FredLambert/status/2129772292674867680

@FredLambert 2026-12-10 15:14Z views=15209
Elon Musk is SpaceX and SpaceX didn’t want to pay a premium for $TSLA stock. Tesla shareholders have already missed on about 50% gains compared to the market in the past 5 years because it’s super overvalued based on promises that keep slipping. Elon Musk didn’t want to pay
https://x.com/FredLambert/status/2131045007209455919

@Teslarati 2026-12-11 03:11Z views=13991
I'd really love a Free Roam mode with FSD that lets us control upcoming Navigation with Grok via voice. Sometimes I just really want to sit in my Tesla and have it drive me around, vibe out to music and the ambient lighting
https://x.com/Teslarati/status/2131225235470836108

@Teslarati 2026-12-11 15:05Z views=13732
Looks like there was a Tesla Cybercab in an accident last night Here’s images of the accident scene; no details have been released https://t.co/uytbuOu9xM
https://x.com/Teslarati/status/2131405108756050146

@TeslaNerdDE 2026-12-11 16:22Z views=12396
🚨 Die neue Reality View aus FSD v15 könnte in der EU 🇪🇺 sogar Pflicht sein 👀 @NotAnFSDTracker hat sich das genauer angeschaut, und einige ihrer Funktionen sind laut den UNECE Regeln tatsächlich vorgeschrieben 📜 Tesla baut also nicht einfach nur eine schönere Visualisierung, https://t.co/oSZ1kCEGAJ
https://x.com/TeslaNerdDE/status/2131424364155314328

@Teslarati 2026-12-11 15:21Z views=11062
Mixing it up this morning and trying out Map View on Tesla FSD v15.0.3 https://t.co/octPt5nAlv
https://x.com/Teslarati/status/2131409121769644530

@Teslarati 2026-12-10 23:24Z views=10114
Teslas are the safest cars in the world!
https://x.com/Teslarati/status/2131168283462078876

@TeslaNerdDE 2026-12-10 21:28Z views=9965
Will uns Elon etwas damit sagen? 🤔🔥
https://x.com/TeslaNerdDE/status/2131138926845079978

@Teslarati 2026-12-11 19:17Z views=8068
Elon comments on rumours surrounding the Tesla-SpaceX merger:
https://x.com/Teslarati/status/2131468482495869218

## month

Month Brief
Window start: 2026-12-01 Europe/Zurich
Horizon: Long term. What this month is about.
Updated: 2026-12-11T22:45:14.425Z

Analysis
Topic: Quantum fear versus reported work on quantum-resistant Bitcoin. Tesla's chip fab dates sit beside that, not inside it. One-day spikes are not the month.
Bitcoin: Posts only, not checked. Pompliano calls quantum computing the new FUD and says the fear is overblown. Rizzo reports Yale and NYU cryptographers sent a quantum-safe mainnet transaction, no soft fork, hash-based signatures, under 20 seconds on a laptop, locking real BTC. He also reports Olaoluwa Osuntokun published quantum-safe code. DocumentingBTC says the first quantum-proof Bitcoin transactions were sent. Adam Back says an AI/PQ upgrade is in progress, with a proposal set targeted for the end of January, a 10-person Blockstream research team on PQ for 18 months, and SHRINCS live on a Bitcoin layer 2 for 9 months. Mallers says Bitcoin is not broken and that Bitcoin Core developers are targeting January 2027 for draft post-quantum signature proposals. Bitcoin Magazine reports a Google Quantum AI estimate of 13 quantum computers, which it says do not exist, to crack one key in about 21 seconds. TheBlueMatt questions waiting for proof of a 256k1 break before protective action. The post cuts off. PlanB says he still believes in the 4-year cycle and writes Bitcoin $44k Below 200w MA and Realized Price, casting 2026 AI/QC fear as another cycle scare. Strategy says it bought 500 BTC, repurchased $293M of STRC, and as of 12/6/26 holds 853,000 BTC and $4.5B of USD assets.
Tesla: Separate. Tesla says the Giga Texas chip fab will commission machinery in the first half of 2027, first test chip around June, volume production still targeting late 2028, and Terafab at full scale across 100M sq ft. The line stops after 2032. A shareholder note says the mission is abundance, done sustainably, responsibly, and safely. One post says FSD Supervised lets you arrive relaxed.
What lasts: Whether the reported mainnet send, Osuntokun's code, SHRINCS, and the two proposal dates become shipped changes. Strategy's stated 853,000 BTC if later confirmed. Tesla's fab dates through late 2028.
What is noise: Emergency tone, FUD labels, repeated cycle lines, a cut-off argument, a yoga emoji, a textless high-view Tesla post, and a photo caption, Light at the end of the tunnel. Views show attention, not truth.
Open questions: Can the claimed mainnet send be reproduced? What did Osuntokun publish? Are the end-of-January proposals and the January 2027 drafts the same work? What is the rest of the 256k1 point? Do the Strategy figures match a filing? What follows 2032 in the fab post?

Viral posts:
Bitcoin viral originals since 2026-12-01, views at least 8000:
@APompliano 2026-12-08 19:25 views=3919666
Quantum computing is the new FUD for crypto.  Here’s why the fear is overblown.
https://x.com/APompliano/status/2130383216242511964

@pete_rizzo_ 2026-12-05 13:25 views=498360
BREAKING: YALE AND NYU CRYPTOGRAPHERS JUST SENT A QUANTUM-SAFE #BITCOIN TRANSACTION ON MAINNET  NO SOFT FORK NEEDED  SIGNS IN UNDER 20 SECONDS ON A LAPTOP  THEY LOCKED REAL BTC WITH HASH-BASED SIGNATURES  THE QUANTUM THR
https://x.com/pete_rizzo_/status/2129205397953319250

@pete_rizzo_ 2026-12-07 08:47 views=485374
LEGENDARY #BITCOIN DEVELOPER OLAOLUWA OSUNTOKUN JUST PUBLISHED QUANTUM-SAFE CODE FOR BTC  WHILE EVERYONE WAS ARGUING ONLINE, HE WAS WRITING CODE  THE MAN WHO HELPED BUILD THE LIGHTNING NETWORK IS NOW BUILDING BTC'S QUANT
https://x.com/pete_rizzo_/status/2129860354540753336

@adam3us 2026-12-05 05:52 views=472251
Bitcoin is working on AI/PQ upgrade, with target set of proposals end jan. @blockstream has a 10 person team from @blksresearch working on PQ for the last 18months, so the heavy lifting is already done. https://x.com/n1c
https://x.com/adam3us/status/2129091466794586353

@DocumentingBTC 2026-12-11 17:44 views=366368
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Bill Gates says AI has made it possible to break into Bitcoin’s cryptographic algorithms.
https://x.com/DocumentingBTC/status/2131445082502914156

@100trillionUSD 2026-12-05 17:42 views=314634
I still believe in the 4-year cycle  Bitcoin $44k Below 200w MA and Realized Price  Same shit, different pile: 2026 AI/QC fear 2022 Luna/3AC blowup + FTX default 2018 ICO crackdown + Faketoshi BSV fork 2014 MtGox default
https://x.com/100trillionUSD/status/2129270098309312586

@DocumentingBTC 2026-12-06 12:10 views=309125
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: First quantum-proof Bitcoin transactions have been sent on the blockchain.
https://x.com/DocumentingBTC/status/2129549116510232783

@Strategy 2026-12-07 13:02 views=226153
Strategy has acquired 500 $BTC and repurchased $293M of $STRC. As of 12/6/26, we hold 853,000 BTC and $4.5B of USD Assets. $MSTR https://www.strategy.com/press/strategy-acquires-500-btc-and-repurchases-293-million-of-str
https://x.com/Strategy/status/2129924483293266298

@saylor 2026-12-11 13:56 views=208786
Bitcoin is secure. Worry about everything else.
https://x.com/saylor/status/2131387588422291860

@TheBlueMatt 2026-12-10 14:05 views=207231
For those asking for proof of some kind of 256k1 break before Bitcoin takes any protective action - its worth recognizing that the act of proving such an algorithm exists (by revealing it, or revealing it via a potential
https://x.com/TheBlueMatt/status/2131027485630533720

@adam3us 2026-12-09 09:29 views=206593
bitcoin was early, pre-emptive on quantum, with an intense 18mo R&D drive. SHRINCS has been live on BTC layer2 for 9m already. bitcoin is ahead, which is how despite being the highest value, most conservative bitcoin lea
https://x.com/adam3us/status/2130595727034179690

@100trillionUSD 2026-12-06 15:36 views=184673
Same shit, different pile:  2026 AI/QC fud + Binance hack 2022 Luna/3AC blowup + FTX default 2018 ICO crackdown + Faketoshi BSV fork 2014 MtGox default + Bitstamp hack  Notice the leading role of government and their med
https://x.com/100trillionUSD/status/2129600975337930939

@jackmallers 2026-12-05 20:12 views=172867
Emergency Press Conference: Bitcoin isn't broken and is preparing to become quantum-proof money.  Bitcoin Core developers are targeting January 2027 for draft proposals to add post-quantum signatures.  As a community, le
https://x.com/jackmallers/status/2129307977270055165

@BitcoinMagazine 2026-12-09 13:06 views=165627
JUST IN: Google Quantum AI researchers estimate it would take 13 quantum computers (which do not currently exist) to crack a single Bitcoin key in about 21 seconds. 👀
https://x.com/BitcoinMagazine/status/2130650193112477887

@lopp 2026-12-05 13:44 views=155368
Bitcoin is being transferred from weak hands to strong hands, as happens in every bear market.  Those who panicked are going to feel pretty bad when they realize the cryptography securing the network is nowhere near bein
https://x.com/lopp/status/2129210186480939206

@100trillionUSD 2026-12-08 12:31 views=148115
Bitcoin crashes are important  Crashes allow newcomers to enter. $120k+ feels like you missed it, $40k feels like an opportunity  Crashes flush out the quick buck tourists. You want investors that share the bitcoin visio
https://x.com/100trillionUSD/status/2130279097930600608

@saylor 2026-12-09 14:48 views=145757
AI will take your job long before it takes your Bitcoin.
https://x.com/saylor/status/2130676081732788502

@DocumentingBTC 2026-12-09 12:50 views=131434
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Google researches discover it would take 13 quantum computers, that do not exist yet, connected together to break a single Bitcoin key.
https://x.com/DocumentingBTC/status/2130646233857638692

@BitcoinMagazine 2026-12-08 20:45 views=130032
NEW: BitGo says CEO Mike Belshe’s 100 BTC bounty is still up for grabs for anyone who can steal it with AI or quantum computing 👀  “Quantum and AI can’t move your bitcoin, yet. 100 BTC is still sitting at that public add
https://x.com/BitcoinMagazine/status/2130403457932710291

@BitcoinMagazine 2026-12-10 18:07 views=129749
JUST IN: BitGo CEO Mike Belshe says they are leaving the 100 BTC in the public AI-hack bounty wallet 👀  “We’re gonna leave them there for foreseeable future. We don’t see any reason to move them...I guess at this point w
https://x.com/BitcoinMagazine/status/2131088315902243219

@APompliano 2026-12-05 17:19 views=126849
I want to take a moment to say “Thank You” to every bitcoin developer.  They don’t get nearly enough praise and credit.  These intelligent, hardworking devs have ensured bitcoin continued to thrive from inception till to
https://x.com/APompliano/status/2129264502608683213

@adam3us 2026-12-09 13:15 views=126250
for investors interested in bitcoin security, follow the industry association providing guidance and information on bitcoin security, post-quantum, AI from an institutional outlook. follow @BTCconsortium launch members w
https://x.com/adam3us/status/2130652434112381070

@TheBlueMatt 2026-12-09 14:37 views=123999
Regarding the desires for a “choose your own adventure” approach to Bitcoin cryptography migration:  We want people to migrate to safety. We can’t just look at the “let me make my own decisions” response but also have to
https://x.com/TheBlueMatt/status/2130673100710924623

@adam3us 2026-12-08 13:22 views=117953
SHRINCS is optimized Lamport, hash-based sigs like NIST SLH-DSA. quantum has no advantage against hashes over classical (other than obvious O(n^{1/2}) from entangled q-bits, IFF they can be built at scale).  TL;DR: SHRIN
https://x.com/adam3us/status/2130292032170041812

@saylor 2026-12-07 13:02 views=117831
Strategy has acquired 500 $BTC and repurchased $293M of $STRC. As of 12/6/26, we hold 853,000 BTC and $4.5B of USD Assets. $MSTR https://www.strategy.com/press/strategy-acquires-500-btc-and-repurchases-293-million-of-str
https://x.com/saylor/status/2129924626583023969

@pete_rizzo_ 2026-12-06 19:55 views=117559
#BITCOIN DEVELOPER HUNTER BEAST JUST STAYED UP FOR 24 HOURS STRAIGHT TO DEFEND BTC FROM QUANTUM  HE RELEASED A FULL PLAN TO UPGRADE BTC TO PROTECT AGAINST QUANTUM ATTACKS  HE HAS BEEN WORKING FULL TIME FOR YEARS TO FIND 
https://x.com/pete_rizzo_/status/2129665932771381464

@APompliano 2026-12-06 16:11 views=112528
Bitcoin is backed by the single most valuable commodity in the world.  Compute.  It is the world's most secure and decentralized computer network.   If you don't think that is valuable, you should sell all of your AI sto
https://x.com/APompliano/status/2129609750346371379

@BitcoinMagazine 2026-12-08 18:22 views=111164
BREAKING: Anthropic will ban Claude users from working on breaking cryptography 👀
https://x.com/BitcoinMagazine/status/2130367369851621682

@BitcoinMagazine 2026-12-08 13:33 views=110841
JUST IN: Cypherpunk Adam Back says the SHRINCS proposal is "the robust long-term defense" against both AI and quantum threats 👀
https://x.com/BitcoinMagazine/status/2130294668080685075

@callebtc 2026-12-05 18:37 views=110826
my hunch is that they will reveal that P-256 has only 85-bit security and that it will take >1000 years and >$1T to crack just a single bitcoin address.  I don't want to sound like a degen but I'm convinced this is a gen
https://x.com/callebtc/status/2129284009805123675

@clavicular 2026-12-05 04:53 views=102532
Bitcoin is down 20% since this tweet  Bitcoiners cannot fathom that they unironically bought numbers on a screen secured by badly understood math. They also did not research that most of their "investment returns" on the
https://x.com/clavicular/status/2129076785207717905

@callebtc 2026-12-05 16:40 views=101756
bitcoin is back in hardcore mode.  cryptography, security, decentralization.  a very welcome shift back from the groupthink influencer idiocracy and morlizing purity tests that has plagued this space for so long.  feels 
https://x.com/callebtc/status/2129254645721690459

@saylor 2026-12-08 14:13 views=101130
We’re living through the Quantum Panic. The irony is that investors are fleeing Bitcoin, the world’s most secure monetary network, for less secure alternatives. For those with a long time horizon, the opportunity is to b
https://x.com/saylor/status/2130304706975072369

@DocumentingBTC 2026-12-06 14:24 views=100826
Bitcoin is officially the ‘quantum proof money’.
https://x.com/DocumentingBTC/status/2129582781718245693

@BitcoinMagazine 2026-12-06 14:51 views=100807
NEW: Elon Musk agrees that Bitcoin is "EXTREMELY safe." 👏
https://x.com/BitcoinMagazine/status/2129589668802916492

@adam3us 2026-12-08 06:12 views=97043
rapid slide cryptanalytic risk is on complex algebraic hardness assumptions. and that's the limitation with ECC, LATTICE, RSA they lack lower bound hardness proofs. SHRINCS is non-algebraic, simple to understand, dates b
https://x.com/adam3us/status/2130183760930849022

@blocktrainer 2026-12-05 17:36 views=96592
🚨 NEUES STATEMENT VON OPENAI UND ANTHROPIC!  Die beiden KI-Unternehmen haben soeben in einer gemeinsamen Stellungnahme bestätigt, dass sie in den vergangenen Monaten unabhängig voneinander mithilfe ihrer noch unveröffent
https://x.com/blocktrainer/status/2129268652658897394

@APompliano 2026-12-05 02:19 views=94391
Trump is probably cooking up a bitcoin tweet for the weekend.  I don’t think he can help himself.  Will tell us Satoshi told him to do it.
https://x.com/APompliano/status/2129037971903148086

@BitcoinMagazine 2026-12-10 19:18 views=93116
JUST IN: A Bitcoin Improvement Proposal for the post-quantum signature scheme SHRINCS has been submitted 👀
https://x.com/BitcoinMagazine/status/2131106312100454561

@pete_rizzo_ 2026-12-07 15:20 views=92206
BREAKING: BLACKROCK, FIDELITY, COINBASE AND STRATEGY JUST ANNOUNCED THEY WILL HELP FUND #BITCOIN'S QUANTUM UPGRADE  THEY ARE COMMITTING THEIR OWN ENGINEERS AND CRYPTOGRAPHERS TO ROLL IT OUT  THE BIGGEST MONEY ON EARTH IS
https://x.com/pete_rizzo_/status/2129959271722844212

@natbrunell 2026-12-08 19:00 views=92044
This year I ended up in the hospital, and the itemized bill showed I'd been charged twice for the same doctor thinking, once at a "moderate" rate and once at a "high" rate. Each one cost more than $1,200, and I never wou
https://x.com/natbrunell/status/2130377113903456304

@pete_rizzo_ 2026-12-10 13:17 views=88941
BREAKING: 🇺🇸 $28 BILLION EXCHANGE GIANT COINBASE JUST ANNOUNCED 100% OF THE #BITCOIN THEY HOLD WILL BE QUANTUM RESISTANT BY NEXT MONTH  "THERE IS NO IMMEDIATE RISK, BUT THE TIME TO UPDATE IS NOW"  AMERICA'S LARGEST EXCHA
https://x.com/pete_rizzo_/status/2131015353450762419

@adam3us 2026-12-05 15:04 views=87828
up with @cryptomanran on bitcoin's AI/PQ proposed BIP; SHRINCS etc https://x.com/cryptomanran/status/2129212898664698019?a=baK07y_7EJhkMcLlevM&s=20
https://x.com/adam3us/status/2129230400065008043

@therationalroot 2026-12-05 14:00 views=87375
The 4-Year Cycle. #Bitcoin
https://x.com/therationalroot/status/2129214353056379311

@pete_rizzo_ 2026-12-06 02:08 views=85169
BREAKING: RICH DAD, POOR DAD AUTHOR ROBERT KIYOSAKI JUST ANNOUNCED HE HAS SOLD ALL HIS #BITCOIN  “I AM 100% OUT OF CRYPTO”  HE IS SELLING AN ABSOLUTE GENERATIONAL BOTTOM BECAUSE OF FAKE AI FUD  WHAT AN EMBARRASSMENT 💀
https://x.com/pete_rizzo_/status/2129397413110849666

@Strategy 2026-12-08 16:58 views=82413
Bitcoin is global Digital Capital. $BTC
https://x.com/Strategy/status/2130346170765435180

@phongle 2026-12-07 15:26 views=81140
$MSTR ranks in the top 5 most traded stocks in the inaugural overnight session.
https://x.com/phongle/status/2129960765637394796

@Excellion 2026-12-10 19:04 views=81047
If Blue Matt continues to be the main communicator for the Bitcoin quantum workgroup, nothing’s happening in 2027.
https://x.com/Excellion/status/2131102731771527532

@APompliano 2026-12-07 13:56 views=80394
Bitcoin's market cap is below $1 trillion.  Talk about deep value territory.
https://x.com/APompliano/status/2129938030299349216

@BitcoinMagazine 2026-12-09 16:38 views=79866
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs recorded $632 million in net inflows over the past two trading sessions, as BTC jumps back above $50,000. 👀  Bullish! 🚀
https://x.com/BitcoinMagazine/status/2130703588384977346

@DocumentingBTC 2026-12-07 12:47 views=79012
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Elon Musk says Bitcoin has “plenty of time” to upgrade its cryptography against super intelligence and become quantum-proof.  "There is no need to panic. Bitcoin will be fine."
https://x.com/DocumentingBTC/status/2129920653033636035

@BitcoinMagazine 2026-12-10 13:50 views=77372
JUST IN: Coinbase announces they're aiming to make all their stored Bitcoin quantum-resistant by January 19 👀  “Coinbase has been preparing for this for years. Now it’s about accelerating our efforts.” 👏
https://x.com/BitcoinMagazine/status/2131023795846832558

@BitcoinMagazine 2026-12-07 20:20 views=76933
JUST IN: 🇸🇬 Singapore public company BitFuFu disclosed adding 347 Bitcoin to their treasury through mining operations. 👀      They now hold 1,801 Bitcoin 🚀
https://x.com/BitcoinMagazine/status/2130034826035990770

@BitcoinMagazine 2026-12-10 12:04 views=74480
JUST IN: 🇯🇵 Japanese public company Remixpoint says they will redirect surplus cash to buy up to ¥500 million of additional Bitcoin  Asia is buying the dip 👏
https://x.com/BitcoinMagazine/status/2130996984265990217

@adam3us 2026-12-07 09:56 views=74089
can we please not do the stupid thing: "PQ/AI risk, buy my shitcoin" pretty please. bitcoin is doing the adult conservative thing here, it's silly to pick a fight with bitcoins prudent timely approach when you're sitting
https://x.com/adam3us/status/2129877647631220996

@BitcoinMagazine 2026-12-09 15:35 views=73333
JUST IN: A Bitcoin miner from 2009 has moved 19,300 BTC since December 3rd, but none went to exchanges, according to Cairos Research.  "Transfers appear consistent with moving coins into newer wallets amid quantum securi
https://x.com/BitcoinMagazine/status/2130687726211252236

@callebtc 2026-12-06 00:29 views=72764
libsecp384k1: a complete, zero-dependency C port of Bitcoin Core's libsecp256k1 scaled from 256-bit ECC / SHA-256 to 384-bit ECC / SHA-384 (~192-bit classical security)  With ECDSA, ECDH, Schnorr, MuSig2, and Silent Paym
https://x.com/callebtc/status/2129372502728008176

@APompliano 2026-12-07 12:45 views=70951
Bitcoin has erased almost all of its weekend losses.  Volatility works in both directions.  People love it when volatility helps them, but hate it when volatility goes against them.  Regardless of your view, just remembe
https://x.com/APompliano/status/2129920125012677098

@BitcoinMagazine 2026-12-07 14:12 views=70948
JUST IN: 🇺🇸 Public companies Strategy and Strive bought a combined 1,258 Bitcoin worth $58.6 million! 🚀    Strategy: 500 BTC  Strive: 758 BTC
https://x.com/BitcoinMagazine/status/2129942142131093749

@DocumentingBTC 2026-12-09 20:28 views=70221
Let us explain Bitcoin’s quantum-proof plan
https://x.com/DocumentingBTC/status/2130761421671874986

@APompliano 2026-12-05 19:27 views=70070
The AI cyber risks are completely overblown.  OpenAI and Anthropic just announced the recent advancements “aren’t an immediate threat to the public.”  Stocks and bitcoin can proceed higher now.
https://x.com/APompliano/status/2129296588614832391

@BitcoinMagazine 2026-12-09 20:03 views=70052
JUST IN: Strike CEO Jack Mallers says the AI and quantum threat to Bitcoin is "largely overblown" 👀  "Bitcoin's gonna turn it into an opportunity where we're gonna take it, make Bitcoin the most AI resistant and quantum 
https://x.com/BitcoinMagazine/status/2130755276236341300

@BitcoinMagazine 2026-12-07 15:21 views=67581
JUST IN: The Bitcoin Security Consortium now supports "the plan to prioritize availability of post-quantum signatures in Bitcoin." 👀  "Members will help fund, review, and test these proposals, while respecting the indepe
https://x.com/BitcoinMagazine/status/2129959531237249043

@CaitlinLong_ 2026-12-09 16:45 views=67094
holy cow!
https://x.com/CaitlinLong_/status/2130705406683140559

@BitcoinMagazine 2026-12-08 12:08 views=66543
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs took in $214 million in net inflows yesterday 👀
https://x.com/BitcoinMagazine/status/2130273324735611068

@BitcoinMagazine 2026-12-07 16:36 views=65677
JUST IN: AnchorWatch CEO Rob Hamilton says a post-quantum Bitcoin upgrade "could be done well before the end of next year."  "I think there's a world where Bitcoin could even have this upgrade and activation done before 
https://x.com/BitcoinMagazine/status/2129978309241156047

@Strategy 2026-12-07 16:43 views=64804
Bitcoin's long track record is one of resilience and improvement. We remain confident in the community's ability to adapt if and when necessary. $BTC
https://x.com/Strategy/status/2129980231909822576

@BitcoinMagazine 2026-12-09 12:13 views=63364
JUST IN: Bitcoin developers release a revised quantum upgrade plan, to keep the original secp256k1 curve in hybrid signatures for "additive security" 👀
https://x.com/BitcoinMagazine/status/2130636965905412555

@Strategy 2026-12-09 18:17 views=62985
Our Reserve is nearly 7x our convertible debt. Our nearest put, $1.0B in September 2027, is covered over 40x. $MSTR
https://x.com/Strategy/status/2130728468769890726

@Strategy 2026-12-09 16:12 views=60743
In an age of abundance, the hardest asset prevails. $BTC
https://x.com/Strategy/status/2130697039063437705

@BitcoinMagazine 2026-12-08 16:10 views=58947
JUST IN 🇺🇸 SEC issues a new statement on proposed rules for broker-dealers to hold Bitcoin and crypto assets for customers.  "Today’s proposal represents another step forward in developing a comprehensive regulatory fram
https://x.com/BitcoinMagazine/status/2130334249156825476

@BitcoinMagazine 2026-12-09 14:27 views=57862
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs took in $418.2 million in net inflows yesterday 🚀
https://x.com/BitcoinMagazine/status/2130670799656772093

@DocumentingBTC 2026-12-10 14:24 views=57064
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Architect of Bitcoin’s cryptographic core software, Peter Wuille issues new statement on the quantum proof development plan:  “I do want to be realistic here. A migration away from secp256k1 is an extremely amb
https://x.com/DocumentingBTC/status/2131032284023152870

@callebtc 2026-12-05 18:12 views=56075
some quick math on different bitcoin PQ migration scenarios  - bitcoin has 162M UTXOs - a full migration needs around 19-24 GB of block space - migrating the entire UTXO set would take 104-164 days if 100% of block space
https://x.com/callebtc/status/2129277771314557043

@pete_rizzo_ 2026-12-05 16:45 views=55981
LEGENDARY STANFORD CRYPTOGRAPHER DAN BONEH JUST SAID THERE IS ABSOLUTELY NO REASON FOR #BITCOIN TO PANIC OVER QUANTUM   "IF YOU THINK QUANTUM IS GOING TO AFFECT THE SECURITY OF BLOCKCHAINS, YOU'RE WRONG"  “THE WORLD TODA
https://x.com/pete_rizzo_/status/2129255729622344019

@APompliano 2026-12-05 15:04 views=55957
This week @jvisserlabs and I discuss Bitcoin's crash, the quantum risk, and AI cyber fears.  We also discuss being long AGI and short ASI, switching between AI models, how we use Grok @bot, Jensen Huang's hearing, and wh
https://x.com/APompliano/status/2129230513910980902

@DocumentingBTC 2026-12-07 16:14 views=55602
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: BlackRock, Fidelity, Coinbase, Strategy, and Block together signed a letter of support for the developers of Bitcoin to build quantum resistant updates to the protocol.
https://x.com/DocumentingBTC/status/2129972735581508042

@DocumentingBTC 2026-12-11 15:19 views=54789
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: The first quantum resistant multi-signature Bitcoin transaction has been sent.
https://x.com/DocumentingBTC/status/2131408545891639517

@pete_rizzo_ 2026-12-09 17:50 views=54646
BREAKING: 🇸🇪 SWEDEN’S NATIONAL CYBER SECURITY AGENCY AND ARMED FORCES JUST CO-AUTHORED A PAPER ON #BITCOIN QUANTUM  THEY REVEALED A SINGLE QUANTUM COMPUTER IS STILL TOO SLOW TO BREAK BTC  THE SWEDISH MILITARY IS OFFICIAL
https://x.com/pete_rizzo_/status/2130721869141553161

@BitcoinMagazine 2026-12-08 17:19 views=54443
JUST IN: 🇺🇸 UBS is teaming up with Galaxy to help eligible U.S. wealth clients move their Bitcoin into exchange traded products. 👀
https://x.com/BitcoinMagazine/status/2130351656696951160

@MartyBent 2026-12-10 15:11 views=54225
The rapidity with which we went from "AI labs have allegedly discovered a weakness in ECC" to having two very fleshed out bills set to go through the house that would KYC people leveraging open weight models is such an o
https://x.com/MartyBent/status/2131044207758364999

@pete_rizzo_ 2026-12-05 18:18 views=54099
BREAKING: ANTHROPIC JUST CONFIRMED ITS AI DISCOVERIES DO NOT IMPACT #BITCOIN OR ANY OF ITS CORE CRYPTOGRAPHY  DISCLOSURES POSE “NO IMMEDIATE THREAT TO THE PUBLIC   BTC WILL UPGRADE. FUD WILL PASS   HERE WE GO 🚀
https://x.com/pete_rizzo_/status/2129279167745413574

@BitcoinMagazine 2026-12-07 17:44 views=54054
NEW: 🇺🇸 Strive's latest purchase of 758 BTC has made them the 2nd largest public Bitcoin treasury company!  They now hold 44,210 BTC currently worth $2.09 billion 🚀
https://x.com/BitcoinMagazine/status/2129995497167585645

@pete_rizzo_ 2026-12-06 11:50 views=53936
BREAKING: #BITCOIN DEVELOPERS JUST RELEASED A STRONGER VERSION OF ITS CORE CRYPTO LIBRARY  SECP384K1 WOULD INCREASE THE COST OF A QUANTUM ATTACK ON BTC   IT WOULD MAKE IT HARDER FOR ANY QUANTUM ATTACKER TO STEAL REAL MON
https://x.com/pete_rizzo_/status/2129543878344851749

@BitcoinMagazine 2026-12-08 00:09 views=53935
JUST IN: Bitcoin developers release a comprehensive plan to add advanced cryptography to Bitcoin in order to counter threats from quantum and AI 👀
https://x.com/BitcoinMagazine/status/2130092280170057966

@pete_rizzo_ 2026-12-06 13:25 views=53833
BREAKING: BILLIONAIRE MICHAEL SAYLOR JUST ANNOUNCED STRATEGY IS BUYING MORE #BITCOIN  HE IS BUYING THE ABSOLUTE GENERATIONAL BOTTOM   LET’S F*CKING GO 🚀
https://x.com/pete_rizzo_/status/2129567813295800827

@lopp 2026-12-05 17:57 views=53570
Joint statement TL;DR  "Researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet... These findings... aren't an immediate threat to the public."  GFY, vague c
https://x.com/lopp/status/2129273885850050956

@Strategy 2026-12-06 18:12 views=53039
Bitcoin’s cryptography remains secure. The fear is louder than the threat. $BTC
https://x.com/Strategy/status/2129640073285218731

@BitcoinMagazine 2026-12-10 15:11 views=52553
JUST IN: Experimental post-quantum transactions have now been signed using ledger and Foundation Bitcoin hardware wallets. 👀  "The tests ran on SHRINCSnet with reported signing times of about 1 minute on a ledger and und
https://x.com/BitcoinMagazine/status/2131044227534729439

@BitcoinMagazine 2026-12-10 17:04 views=52114
JUST IN: 🇺🇸 U.S. Spot Bitcoin ETFs saw $177.1 million in net inflows yesterday.  The three day winning streak has now recorded a positive $809.3 million 🚀
https://x.com/BitcoinMagazine/status/2131072680698781751

@MartyBent 2026-12-06 14:13 views=51714
That was a wild coordinated attack on bitcoin via the frontier labs, big tech, and the NSA.  Honey badger don't care.
https://x.com/MartyBent/status/2129580097887732123

@adam3us 2026-12-07 18:53 views=51522
SHRINCS is coming... bullish.
https://x.com/adam3us/status/2130012843936506322

@RobinSeyr 2026-12-07 17:47 views=51221
SATA crashing further to $74 STRC stable above $90  This confirms:  -> Buybacks work  -> Yield increases don’t
https://x.com/RobinSeyr/status/2129996339421544559

@BitcoinMagazine 2026-12-08 15:04 views=51066
JUST IN: Bitcoin developers have published a design to upgrade the network's cryptography against AI and quantum threats 👀  "The proposal would add stronger digital signatures and a required quantum resistant backup." 👏
https://x.com/BitcoinMagazine/status/2130317708982194412

@APompliano 2026-12-06 16:24 views=50945
Jordi Visser says Bitcoin's quantum test is here:  "We are accomplishing things with AI that humans didn't think were possible before."  "That makes any math problem at risk."  "The problem with this one, and why I think
https://x.com/APompliano/status/2129612975027982675

@peterktodd 2026-12-08 13:51 views=50469
The general story in the cryptography community has been that Anthropic proved that the seeds for secp256r1, etc. weren't NSA backdoors; they "only" skipped over a few valid parameters without explanation.  But that 100%
https://x.com/peterktodd/status/2130299198197072041

@natbrunell 2026-12-05 13:38 views=50448
Cem thinks the next big opportunity in Bitcoin comes "when it is washed out and people have completely gotten to a point of throwing in the towel."   His says we’re not there yet. His advice is to stay liquid enough that
https://x.com/natbrunell/status/2129208800360169946

@lopp 2026-12-06 12:49 views=49822
For future reference:  Someone who ACTUALLY breaks a cryptographic algorithm can almost always publish a simple, independently verifiable demonstration of the break WITHOUT revealing the method used to achieve it.  Don't
https://x.com/lopp/status/2129558874923352096

@TheBlueMatt 2026-12-09 11:11 views=49766
I appreciate all the bitcoiners who’ve been reaching out to ask how they can help with our proposal.  While we don’t know the details, I think it would be a *massive* unnecessary risk to ignore statements claiming to, an
https://x.com/TheBlueMatt/status/2130621271125926290

@Excellion 2026-12-11 01:52 views=48592
If Ledger had implemented Anti-Exfil (from @Blockstream in 2021) in their Bitcoin app before 2.6.0 (released Nov 2026), it wouldn’t have leaked Taproot keys via raw TRNG nonces. Update to 2.6.0+ and move bc1p funds to a 
https://x.com/Excellion/status/2131205348304285842

@pete_rizzo_ 2026-12-05 02:40 views=48589
BREAKING: TRILLIONAIRE ELON MUSK JUST SAID #BITCOIN WILL GO QUICKLY HIGHER ONCE IT UPGRADES FOR QUANTUM  THE WORLD’S RICHEST PEOPLE ARE ALL IN UNANIMOUS AGREEMENT  THE SMARTEST DEVELOPERS IN THE WORLD WILL SOLVE THIS PRO
https://x.com/pete_rizzo_/status/2129043138480161202

@DocumentingBTC 2026-12-07 14:11 views=48539
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Inventor of BitTorrent, Bram Cohen publishes new optimizations for Bitcoin quantum resistant hash-based signatures. By using only hash functions, they are far smaller than ~8KB standards and improve practicalit
https://x.com/DocumentingBTC/status/2129941993446953215

@APompliano 2026-12-08 14:02 views=48115
There is lots of negative sentiment in markets right now.  But the technologies of the future will continue to create value for investors.  I enjoyed talking to @RiggsReport about SpaceX, Tesla, Bitcoin, and AOC.  $SPCX 
https://x.com/APompliano/status/2130301980509888963

@natbrunell 2026-12-07 15:48 views=47272
Bitcoin crashed below $41k in what I'm calling the Quantum Panic of 2026.  What did AI actually discover? Is your Bitcoin safe? Can the network upgrade in time? And should Satoshi's coins be frozen?  Separating fact from
https://x.com/natbrunell/status/2129966248880730412

@BitcoinMagazine 2026-12-11 12:51 views=47048
JUST IN: 🇺🇸 BlackRock bought nearly 5,000 BTC worth $237.6 million for its spot Bitcoin ETF over the last 3 days 👀  The world’s largest asset manager is grabbing cheap sats 🚀
https://x.com/BitcoinMagazine/status/2131371416419442733

@DocumentingBTC 2026-12-06 16:44 views=46778
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: New research finds more than 90%-96% of all Bitcoin value could be updated in just 5 days to quantum-proof addresses.
https://x.com/DocumentingBTC/status/2129617891297267862

@saifedean 2026-12-07 10:10 views=46620
How I deal with the threat of quantum AI magic breaking bitcoin:  1- Reading Will Durant's The Story of Civilization  2- Eating steak  3- Stacking discounted sats vacated by hysterics who freaked out over CO2 & Covid  Th
https://x.com/saifedean/status/2129881316174794978

@DocumentingBTC 2026-12-07 15:52 views=46591
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: First recorded video in history of a cryptographic hardware wallet device being used to send quantum resistant Bitcoin transactions
https://x.com/DocumentingBTC/status/2129967317761311025

@jamesob 2026-12-08 01:38 views=45615
Here's what you need to internalize: there is a massive psychological operation going on right now to convince everyone that ECC is broken. This op will likely continue indefinitely, and I would guess that no conclusive 
https://x.com/jamesob/status/2130114794271240287

@lopp 2026-12-07 16:01 views=45504
The authoritarians are going to try to ban advanced math again.  In the 1990s they called it munitions export controls on cryptography.  In the 2020s they'll call it AI Safety.
https://x.com/lopp/status/2129969432764285432

@DocumentingBTC 2026-12-05 00:31 views=45026
Why Bitcoin didn’t worry about quantum hacks
https://x.com/DocumentingBTC/status/2129010698504310987

@pete_rizzo_ 2026-12-10 17:33 views=43723
BREAKING: 🇺🇸 LABOR DEPARTMENT JUST PUBLISHED THE FINAL RULE TO ALLOW #BITCOIN IN 401(K)s  EFFECTIVE FEBRUARY 2027  $13 TRILLION IN RETIREMENT MONEY IS HEADING FOR BTC  ABSOLUTE GAMECHANGER 🔥
https://x.com/pete_rizzo_/status/2131079770146320845

@BitcoinMagazine 2026-12-11 15:02 views=42219
JUST IN: Ledger says taproot accounts that sent Bitcoin using its Bitcoin app before version 2.6.0 may be at risk and urges affected users to move funds today.
https://x.com/BitcoinMagazine/status/2131404227486564677

@Excellion 2026-12-05 08:49 views=42086
There’s no way to know for certain which coins are Satoshi’s. The Patoshi pattern is just an estimate from early mining data, not proof. That aside, this is about all vulnerable coins, not just his. Nothing should be don
https://x.com/Excellion/status/2129136091554877556

@BitcoinMagazine 2026-12-11 17:38 views=42056
NEW: Bill Gates says AI has “made it possible” to break into Bitcoin’s algorithm…  Meanwhile, the US government says recent AI advances “do not present an immediate and widespread threat” 🤔
https://x.com/BitcoinMagazine/status/2131443469398991314

@DocumentingBTC 2026-12-08 18:24 views=41798
₿𝗥𝗘𝗔𝗞𝗜𝗡𝗚: Anthropic to ban Claude users from attempting to break the cryptography of Bitcoin.
https://x.com/DocumentingBTC/status/2130367991896277172

@callebtc 2026-12-10 09:10 views=41350
bitcoin-stealing worm is propagating through primal web app  https://njump.to/nevent1qqsr2x75qntx9qj7rz09fytsk4nya34vnpfh9ga92lcukk99vaj0vnqpzamhxue69uhhyetvv9ujuurjd9kkzmpwdejhgtczyzamthdqu92k09ulq4p5q77uyqeadu9mkv8hy5f
https://x.com/callebtc/status/2130953355539136547

@APompliano 2026-12-08 14:50 views=40936
"I know that bitcoin, since I have been following it, is the Undertaker gif...then when you least expect it...it goes higher than it has ever been."  @stoolpresidente with better emotional control than most dudes on Wall
https://x.com/APompliano/status/2130314092581728648

@MartyBent 2026-12-05 16:23 views=40747
Here's how it's going to go down:    - Many are going to kvetch over freezing Satoshis coins and posture as if BlackRock/MSTR/COIN will ensure that they're successfully frozen and they'll also posture that it's obvious t
https://x.com/MartyBent/status/2129250412058259495

@darosior 2026-12-09 03:43 views=40561
Additive security with time-tested secp256k1 makes sense.
https://x.com/darosior/status/2130508590343725497

Tesla watched accounts, originals since then. Views at least 8000, or views unknown:
@Tesla 2026-12-08 20:01Z views=3828051
https://t.co/Fe64GZ6Dv8
https://x.com/Tesla/status/2130392430231093463

@Tesla 2026-12-03 21:43Z views=2113387
Our Chip Fab at Giga Texas will commission machinery in the first half of 2027, with the first test chip around June. Volume production still targeting late 2028. At full scale, Terafab will stretch across 100M sq ft as the largest building of any kind on Earth. After 2032, it https://t.co/tRqJM3Mvv1
https://x.com/Tesla/status/2128606123565748272

@Tesla 2026-12-09 23:44Z views=830152
🧘‍♀️
https://x.com/Tesla/status/2130810759110369508

@Tesla 2026-12-07 18:42Z views=799026
Light at the end of the tunnel 📸 @Tescammobility https://t.co/s04xb3K0Au
https://x.com/Tesla/status/2130009964563644433

@Tesla 2026-12-03 21:43Z views=775585
Thank you to our shareholders for being a part of this mission with us – we’re building a world of amazing abundance & we’re doing it sustainably, responsibly & safely
https://x.com/Tesla/status/2128606169279397978

@Tesla 2026-12-10 22:11Z views=763495
FSD v15 preventing T-bone accident
https://x.com/Tesla/status/2131149852444954871

@Tesla 2026-12-07 21:59Z views=734454
FSD Supervised lets you arrive relaxed
https://x.com/Tesla/status/2130059749333033339

@FredLambert 2026-12-07 19:30Z views=670647
I suspect Elon Musk has developed a fetish for humiliation. https://t.co/7QVjJygvOO
https://x.com/FredLambert/status/2130022081802752472

@Tesla 2026-12-10 23:24Z views=649509
See your contribution to a world of amazing abundance this year Passport for your vehicle & Recharged for your home now rolling out in the Tesla app https://t.co/hjkKP8sEVb
https://x.com/Tesla/status/2131168125748216296

@SawyerMerritt 2026-12-11 01:41Z views=205680
53 new Tesla Semi trucks spotted in Nevada. https://t.co/OMylxVlcpZ
https://x.com/SawyerMerritt/status/2131202658601967660

@SawyerMerritt 2026-12-10 23:43Z views=123376
New details about Tesla’s Cybercab rollout in Miami were revealed at tonight’s launch party: • There are currently 200 Cybercabs in the active fleet in Miami, with another ~100 being added tomorrow (300 total). • Thousands more will be added in the coming months • Tesla is
https://x.com/SawyerMerritt/status/2131172877269348369

@SawyerMerritt 2026-12-10 23:19Z views=95943
Cybercab launch party tonight in Miami https://t.co/MjZoLXVY3c
https://x.com/SawyerMerritt/status/2131166951905116280

@SawyerMerritt 2026-12-11 18:16Z views=92400
Elon on the New York Post report today that said he wanted a large premium for Tesla and a discount for SpaceX in the merger negotiations:
https://x.com/SawyerMerritt/status/2131453151102243009

@SawyerMerritt 2026-12-11 17:51Z views=74261
Cybercab production is cooking right now https://t.co/Bi73GXzi8j
https://x.com/SawyerMerritt/status/2131446707921834416

@SawyerMerritt 2026-12-11 14:36Z views=68289
The first Cybercab deliveries to customers for personal use are around the corner!
https://x.com/SawyerMerritt/status/2131397786151288848

@SawyerMerritt 2026-12-11 04:29Z views=55224
Tesla’s Robotaxi app is now ranked #1 in the Travel category on Apple’s App Store in the U.S. following today’s launch of Cybercab rides in Miami. https://t.co/Cs92LUAtgi
https://x.com/SawyerMerritt/status/2131244917993222234

@SawyerMerritt 2026-12-11 20:37Z views=40282
My SpaceX Raptor V3 bell just arrived. It's really nice. • 7" tall • Weighs 2.6 lbs (1,180g) • Metal • 1:16 scale "Created to celebrate the liftoff of SpaceX's historic IPO on June 12, 2026, the Raptor Bell commemorates SpaceX's achievements as the company building the https://t.co/XEArjUU73k
https://x.com/SawyerMerritt/status/2131488513979752462

@FredLambert 2026-12-08 16:10Z views=38885
Again. I'm telling you. He can't stop himself. Here's another self-own. https://t.co/y4FUfKxnfv
https://x.com/FredLambert/status/2130334146006315019

@FredLambert 2026-12-07 02:57Z views=30552
Elon Musk can’t do interviews with real journalists because he would have to be pressed on his many lies, including lying about his relationship with Epstein. Instead, he sits down with Russian asset Tim Pool. Brillant. https://t.co/qEKecns7qO
https://x.com/FredLambert/status/2129772292674867680

@teslamag 2026-12-02 07:05Z views=15993
Aktuell: Tesla-Assistent TAD muss laut EU-Kommission vor Zulassung verändert werden https://t.co/qWdQLuTprP
https://x.com/teslamag/status/2128022757220696289

@FredLambert 2026-12-10 15:14Z views=15209
Elon Musk is SpaceX and SpaceX didn’t want to pay a premium for $TSLA stock. Tesla shareholders have already missed on about 50% gains compared to the market in the past 5 years because it’s super overvalued based on promises that keep slipping. Elon Musk didn’t want to pay
https://x.com/FredLambert/status/2131045007209455919

@Teslarati 2026-12-11 03:11Z views=13991
I'd really love a Free Roam mode with FSD that lets us control upcoming Navigation with Grok via voice. Sometimes I just really want to sit in my Tesla and have it drive me around, vibe out to music and the ambient lighting
https://x.com/Teslarati/status/2131225235470836108

@Teslarati 2026-12-11 15:05Z views=13732
Looks like there was a Tesla Cybercab in an accident last night Here’s images of the accident scene; no details have been released https://t.co/uytbuOu9xM
https://x.com/Teslarati/status/2131405108756050146

@FredLambert 2026-12-05 19:49Z views=12405
I wonder if Tesla counts those miles in its fully driverless mileage counter
https://x.com/FredLambert/status/2129302070062710841

@TeslaNerdDE 2026-12-11 16:22Z views=12396
🚨 Die neue Reality View aus FSD v15 könnte in der EU 🇪🇺 sogar Pflicht sein 👀 @NotAnFSDTracker hat sich das genauer angeschaut, und einige ihrer Funktionen sind laut den UNECE Regeln tatsächlich vorgeschrieben 📜 Tesla baut also nicht einfach nur eine schönere Visualisierung, https://t.co/oSZ1kCEGAJ
https://x.com/TeslaNerdDE/status/2131424364155314328

@Teslarati 2026-12-11 15:21Z views=11062
Mixing it up this morning and trying out Map View on Tesla FSD v15.0.3 https://t.co/octPt5nAlv
https://x.com/Teslarati/status/2131409121769644530

@Teslarati 2026-12-10 23:24Z views=10114
Teslas are the safest cars in the world!
https://x.com/Teslarati/status/2131168283462078876

@TeslaNerdDE 2026-12-10 21:28Z views=9965
Will uns Elon etwas damit sagen? 🤔🔥
https://x.com/TeslaNerdDE/status/2131138926845079978

@Teslarati 2026-12-11 19:17Z views=8068
Elon comments on rumours surrounding the Tesla-SpaceX merger:
https://x.com/Teslarati/status/2131468482495869218

