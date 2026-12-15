---
date: '2026-12-14T12:00:00-05:00'
draft: false
title: "The fire alarm is ringing: what should Bitcoin do?"
---

The fire alarm was pulled. We don't know if the fire is actually there, but
whether this is a fire drill or the real thing, Bitcoin is working out how to
survive a break in secp256k1, the elliptic curve behind its signatures. The
break could come from a recently claimed cryptanalytic advance or from a
future quantum computer. AntoineP's proposal pairs a post-quantum hash-based
signature scheme, SHRINCS, with P-521, a NIST curve from around 1999 to 2000,
for use during the transition.[^proposal][^babbush] Whatever you think about
the other aspects of the proposal, the choice of transitional elliptic curve
has gotten a lot of attention. The alternatives that come up often enough to
need answering are staying on secp256k1, the homebrew pair bk383 and bk511
built as proposals for this migration, and Decaf448.

I genuinely trust and appreciate our resident Bitcoin cryptographers, but I
really wanted to understand the pros and cons of other suitable transitional
curves, so I could with confidence agree (or disagree) with this aspect of the
proposal. So I have been porting libsecp256k1, the library Bitcoin Core uses
for its signatures, to several of these curves and measuring what I can, and I
am learning the cryptographic properties of different curves as I go.

## The premise

I believe the best starting frame to think about this is from sipa, who wrote
libsecp256k1:[^sipa]

> "Today's assumption that elliptic curve cryptography has n/2 bits of
> security is based on the assumption that elliptic curves have no exploitable
> structure beyond being a cyclic group. It isn't merely 'n/2 is the best
> known attack' (which is also true), but it is known to be the best we can do
> without exploitable structure. Any improvement beyond n/2 means that
> contrary to our assumptions, there is some exploitable structure in there."

A 256-bit curve is expected to cost an attacker about 2^128 steps to break,
and for an attacker who treats the curve as a featureless object and uses only
its basic operation, that figure is provably the floor.[^generic] "Structure"
means a regularity in the curve's shape that an attacker could get a grip on
instead, and today's assumption is that none of the usable kind exists.

So a replacement curve has to buy a second assumption that survives a break in
the first, which a bigger number on the same kind of curve does not.

## Bigger is not automatically stronger

gmaxwell was asked[^gmaxwell] about "generalizing the Koblitz curve that we
have now to a larger field size." Replying as one of libsecp256k1's authors,
they recommended against it:

> "The K1 curves are a very special degenerate kind of elliptic curve which
> has MUCH more algebraic structure. It provably reduces security against
> generic attack, and only gives a small fixed (20%-ish) performance
> improvement in return... Other kinds of special case curves such as
> supersingular curves, and curves over extension fields have analogous
> "bonus" algebra and in all those cases it has resulted in catastrophic
> breaks-- it's a minor miracle that nothing similar has arose for K1 thus
> far."

"K1" is the family secp256k1 belongs to. A larger member of it is much
stronger against a generic attack, but it rests on the same algebra, so a
break in that algebra would take both down. Neither of the breaks gmaxwell
cites was foreseen when those curves were chosen.

## Homebrew curves: credit where it is due

bk383 and bk511 deserve better than a dismissal. I went looking for problems
with them and found no wrong answer in 4.9 billion checks against independent
implementations, though only one build setting leaked timing on arm64, and
there are some areas of the code that could use more testing. They validate
about 1.85 times cheaper per byte than P-521 at matched security,[^cost] and
their real appeal is that they buy a much wider margin while staying inside
well-understood elliptic curves.

Obviously there is no published cryptanalysis of these particular curves,
though their family, the one gmaxwell describes, has twenty-five years of
it.[^sec2] gmaxwell allows that the family's oddness could cut either way,
since it "might turn out to be accidentally strong against some attack, but
it's inherently weaker against generic attacks and I'd place a bigger bet on
catastrophically weak."[^gmaxwell] On that bet, a larger member of the family
"would not be a conservative choice."

The rest of the critique is about newness. The curve is there partly as a
hedge against SHRINCS, which is itself new, so "It would especially not be
conservative to design a yet again new cryptosystem here." Curve design is
research that serious cryptographers "have largely abandoned" for schemes meant
to resist quantum computers as well, and "no one credible is going to be
designing new curves while the recent advances are not yet disclosed and
thoroughly digested." A widely deployed curve comes with implementations and
"less risk of actually shooting yourself in the foot with an IPR problem,"
meaning a patent. For anyone afraid of being talked out of a sound secp256k1,
gmaxwell's answer is "to hybrid with k1 rather than cook up something new with
who knows what security properties."

If a break touches the family curves, all three fall together, which in my
starting frame rules the bk curves out as a hedge. Nevertheless I am
sympathetic to the goals of such a homebrewed curve.

## What "a different assumption" means concretely

The algebra gmaxwell describes has a name and a published threshold. Daniel
Bernstein and Tanja Lange give the CM field discriminant a section in their
2024 SafeCurves paper, and set a floor:[^safecurves]

> "SafeCurves requires the absolute value of this complex multiplication field
> discriminant D to be larger than 2^100."

The discriminant measures how much extra symmetry a curve's arithmetic
carries. A small one means a lot of it, which is why secp256k1 has a shortcut
available at all and where gmaxwell's 20 percent comes from. secp256k1's is 3,
the smallest it can be, while those of P-521 and Curve448, the curve under
Decaf448,[^goldilocks] are astronomical. The Brainpool standard sets the same
kind of threshold on a related quantity, requiring a class number above a
million where secp256k1's is one,[^brainpool] and RFC 7748, the document that
specifies Curve448, makes the SafeCurves floor a requirement.[^rfc7748]

None of the sources I have read[^floor] can say, as far as my understanding
goes, what goes wrong if you miss the floor. Bernstein and Lange are explicit
that the risk might run either way,[^safecurves] and they rule out small
discriminants only because the security story is harder to reason about. The
floor is a precaution rather than a theorem, and the best published reason to
treat secp256k1's shape as the thing to get away from.

That leaves P-521 and Decaf448.

## Decaf448: a sound format, left unfinished

The best case for Decaf448 is that it gets what P-521 gets, a curve free of
the extra structure that sets secp256k1 apart, without the distrust attached
to a NIST curve.[^dualec] It is the only candidate both outside secp256k1's
family and not from NIST. Decaf then wraps Curve448 in a prime-order group,
which closes off a real class of programmer mistakes.[^rfc9496] However, the
wrapper does not add hardness, since breaking Decaf448 is the same problem as
breaking the Curve448 underneath it.[^decaf]

In Bitcoin the byte format is a consensus rule. Every node decodes the same
transaction and has to reach the same verdict, or the network splits in two.
RFC 9496 says outright that "There is no function to test whether an elliptic
curve point is a valid internal representation of a group element."[^rfc9496]
Decoding, which turns a key's bytes back into a point, is the only check, so
everything rests on every decoder making the same decisions. The RFC's own
decoder gets them right. My implementation of it, and two releases of the Rust
ed448-goldilocks crate, rejected every bad input I gave them. The danger is a
second implementation that leaves one of its checks out.

Decoding rejects a key if its number is not below the field prime, if the
number is odd (the RFC calls that negative), or if it does not land on the
curve. Leaving out the second or third check shows up within the first few
random inputs. The first guards a slice of inputs so rare, about one in 2^224,
that fuzzing (feeding in huge numbers of random inputs) will never reach it.
secp256k1 has a slice just as rare, and BIP340 ships a test vector from inside
it that a decoder missing the check would accept.[^bip340vectors]

RFC 9496's seven non-canonical vectors come from inside the slice too, and the
RFC says they "exercise these edge cases". But each of them is also odd once
wrapped around, so a decoder that skips the range check and simply reduces the
number still rejects all seven, for the wrong reason.[^vectors] To see whether
that matters in practice, I deleted the one term that makes the range check in
RustCrypto's ed448-goldilocks.[^ed448crate] The result passed every decoding
vector in the RFC and accepted 478 of 2,000 out-of-range keys I generated,
each as a second spelling of a real key. The crate's own tests contain no such
key. A node built on that code would split from the network at the first
transaction carrying one, and none of the published tests would have warned
its authors.

If code builds a curve point outside the group's interface, which the RFC
tells implementations not to allow, the encoder never signals an error either.
Of 400 such points I tried, 194 came out as valid encodings of a different
key.[^rfc9496] That only bites if a library lets callers build points
directly, so it is a smaller hazard, and a mistake in library design rather
than in decoding.

None of that is a cryptographic weakness per se. The format works as written,
but what surrounds it is unfinished. Eleven years on, the encoding still has
no proof that it is one-to-one, there is no ecosystem behind it, and Bitcoin
would have to write the missing test vectors itself, built from valid keys
rather than drawn at random.

The signature scheme is missing too. Decaf448 defines how to encode scalars,
the plain numbers that serve as private keys, but no key generation or
signature scheme,[^rfc9496] and Ed448, the signature scheme already built on
this curve, derives its private key from a hashed seed,[^rfc8032] so the
tweaks BIP32 adds to derive many addresses from one key can never produce a
usable child of an Ed448 key. Bitcoin would have to write its own scheme,
nonce rule included, meaning how each signature's one-time secret number is
made. That part at least is easier on Decaf448 than on P-521. RFC 9496
describes getting a uniform scalar by reducing a 64-byte string, which one
SHA-512 hash provides, and that is wide enough for Decaf448's 446-bit group,
while P-521 needs more than SHA-512 gives.

## Breaking both curves on purpose

A bad decoder splits the chain, and a bad nonce leaks a key and costs one user
their coins. To see which failures each curve makes more likely, I built the
same small test bench for both and broke them on purpose.

For each curve I wrote a decoder that follows its specification exactly, RFC
9496 for Decaf448 and SEC 1 for P-521, and then variants that each make one
plausible mistake, such as dropping a range check. I fed all of them random
inputs, inputs built to hit each check, and every published test vector I
could find. I also compared their verdicts with shipping libraries, using two
releases of the Rust ed448-goldilocks crate for Decaf448, and OpenSSL and Go
for P-521. For nonces, I signed with nonces drawn from hashes of different
widths and ran the standard lattice attack on the signatures.

Some failures turned out to be common to both curves, so they cancel out.
Porting BIP340's nonce unchanged, a 256-bit SHA-256 hash, leaks the key on
both. I recovered it from three signatures on Decaf448 and from two on P-521,
for 20 keys out of 20 each time. Each curve's decoder can also get its range
check quietly wrong, in a way that only inputs just above the field prime
trigger. Random inputs set it off about once in 2^226 tries on Decaf448, and
only once in 2^521 to 2^535 tries on P-521, depending on how the inputs are
built. On Decaf448, RFC 9496's own invalid encodings miss it, while for P-521,
Go's tests already contain exactly the right vector, which catches the bug
whenever the full suite runs.[^vectors]

Beyond those, Decaf448 adds the result from the previous section. Its
likeliest decoder mistake passes everything published, and a node running that
code would split from the network.

P-521 adds less, and most of it sits in the wallet. The obvious fix for the
nonce, widening it to SHA-512, still leaves it 9 bits short of P-521's 521-bit
order. That leaks a little about the key with every signature. My attack could
not turn 80 such signatures into the key, so it is a weakness I could not
exploit. On the decoder side, P-521's likeliest mistake, dropping the range
check outright, is already caught by NIST's vectors, by Go's tests, and by any
fuzzer that sets the first byte correctly. Its quiet bug appears only if a
decoder tests whether the number fits in 521 bits instead of whether it is
below the prime, and two test vectors cover the two keys it affects.

P-521 also has more ecosystem already catching these mistakes, and Go's full
test run catches even its quiet bug. The two decoders I compared against,
OpenSSL and Go, are separate codebases, and both rejected every bad key I gave
them, including x = p. Decaf448 has nothing equivalent that I could find. The
two library releases I could test share one Rust codebase, and neither
release's tests contain a single out-of-range key. A mistake in a P-521
decoder has more places to be caught before it reaches a node.

So, counting only what each curve adds, Decaf448 brings a consensus failure
that I could demonstrate and that its own specification's tests miss. P-521
brings a wallet weakness, a nonce that leaks 9 bits per signature, that my
attack could not exploit with up to 80 signatures. It also brings a narrower
decoder hole. P-521 comes out ahead on consensus safety and on existing
tooling, Decaf448 comes out ahead on the nonce, and both need the same kind of
fix written into the BIP. A chain split costs more than a wallet bug, so I
would rather ship P-521, as long as its BIP spells out how to make the nonce
and which malformed keys to reject, which I'm sure it will.

## So: P-521

gmaxwell's post goes on to make the strongest case for P-521:

> "I believe inclusion of a larger curve as an option is critical and 521r is
> the obvious choice"

The reason given is migration capacity. Stateful SHRINCS, the compact form
where the signer must track how many times it has signed, needs
hardware-wallet support that does not exist yet,[^gmaxwell] so early migration
will use the stateless form:

> "521r is only twice the size of k1, or 3x if hybrided with it... Stateless
> shrincs is ~29 times larger than 521r (or 20 times larger than a 521r/256k1
> hybrid)."

That size eats the block space needed to move people, and gmaxwell calls a
migration 20 times slower "not a reasonable choice". A slow migration is a
security problem, because every coin sits on secp256k1 until it moves,
including the time it takes to specify, review and ship a scheme. Of the new
curves, P-521 is the most ready to migrate to, which shortens that wait. Its
Bitcoin signature scheme is still unwritten, but its arithmetic and libraries
already exist, and because its private key is a plain scalar, "things like
BIP32 derrivation just work for it" once the hash is widened for the 521-bit
order and keys grow to 67 bytes. The other new curves need most of that built
first. Small holders lose most if the compact option comes late, because the
rush then happens while stateless SHRINCS is the only safe destination, and a
$20 output facing a $20 fee is, as gmaxwell notes, "just as gone as if a
crypto break got them."

On the mathematics, P-521 carries none of secp256k1's extra symmetry and
clears the SafeCurves floor by hundreds of bits. Its prime, 2^521 - 1, is the
only Mersenne prime anywhere near that size, so whoever designed the curve had
no choice to make there. Its twist, the curve an invalid input lands you on,
is roughly 120 bits harder to attack than secp256k1's, and the cofactor I
computed for it, the small factor in its size, matches NIST's published value
exactly,[^sp800186] which is the only external check on any number in this
work.

P-521 is 3.60 times more expensive per byte to validate than secp256k1,[^cost]
and its prime has the most special form of any candidate, whether you count
how short a formula it is, how many 1 bits it has, or how its neighbors
factor.[^safecurves] I can't make sense of that property in either direction.
So while P-521 costs more to validate, it holds up on mathematics, with none
of secp256k1's extra structure; on migration, with existing libraries, working
BIP32 and signatures a fraction of SHRINCS's size; and on tooling, with tests
and independent decoders that already catch its likeliest mistakes.

## What the hybrid options could look like

The typical hybrid is two ordinary signatures sent side by side, one on each
curve, and the spend is valid only if both check, so a thief has to break both
curves. Together they come to 196 bytes, 64 for secp256k1 and 132 for
P-521,[^adiabat] which matches gmaxwell's "3x".

adiabat proposed a tighter version.[^adiabat] A Schnorr signature, the kind
Bitcoin has used since Taproot,[^bip340] is normally a point `R` and a number
`s`, tied together by a hash `e` of the point, the public key and the message.
In adiabat's version each curve computes its own hash, `e2` for secp256k1 and
`e5` for P-521, and both halves then answer to one shared challenge:

```
e  = hash(e2, e5)
s2 = k2 + e*x2
s5 = k5 + e*x5
```

Here each `x` is a private key and each `k` a fresh secret number. The
signature is `(s2, s5, e)`, which is 32 bytes for `s2`, 66 for `s5` and 32 for
`e`, 130 in all. The verifier rebuilds each `R` from `s`, `e` and the public
key, recomputes the two hashes, and checks that they combine to `e`. sipa is
"relatively sure that is fine, including the fact that a 256-bit e hash
suffices." AdamISZ asked whether it is "just bog-standard AND of sigma
protocols," a combination whose security is a textbook result, and gmaxwell
pointed out that it is the trick already used to link the ring signatures in
Confidential Transactions, a scheme that hides transaction amounts, with a
different curve on each side.

In exchange, neither half is a standard signature any more, since each one's
challenge depends on the other curve. It also gives up batch validation
(checking many signatures at once), which needs every `R` in hand. BIP340
sends `R` for that reason, as "there are no elliptic curve operations inside
the hashes,"[^bip340] and sipa notes that the shared-challenge scheme raises
the cost of validating each byte.

gmaxwell suggested a middle path for P-521, keeping `(R, s)` on the wire so
batch validation survives and taking the saving only in storage, since
"consensus only knows about r,s, but if e is 256 bits you can store e,s
instead and decompress it to r,s later." For the secp256k1 half they would
keep the plain form, because "preserving k1 use is a paranoid just in case,
maybe best if its unmodified in terms of making people feel safe." In
gmaxwell's view the saving is worth revisiting in a later upgrade if secp256k1
turns out to have meaningful security left, and a waste of time if it does
not.

## P-521's seed, and where it came from

P-521's curve coefficient, one of the numbers in its equation, is the SHA-1
hash of a published starting value, the seed, and that derivation reproduces
bit for bit. Where the seed itself came from was documented nowhere, which was
the standing objection to the curve. Michael Scott was complaining about it in
1999, asking of the unexplained seeds, "Do they want to be
distrusted?"[^scott]

That question was answered in October 2026.[^seeds] The seeds are the output
of the C library's `drand48` random number generator, seeded with a Unix
timestamp, and P-521's is a clock reading from 1997-08-08. I reproduced it by
calling `srand48(871002724)` and drawing one byte per call, and candidate 1136
is `D09E8800291CB85396CC6717393284AAA0DA64BA`, the published seed exactly.
Filippo Valsorda, who set up the bounty for this, verified it with an
independent implementation.[^valsorda]

Valsorda puts a generous ceiling on how much room that left whoever picked the
curve:

> "Even if the NSA had been free to pick any timestamp in 1997–98 and any of
> the first 16 prime-order candidates (which generously accounts for the
> unexplained rejections), they would have had barely 30 bits of freedom. Not
> enough to intentionally target a hypothetical small class of weak curves,
> not enough to embed any kind of NOBUS backdoor."

The most concrete proposal for how a seed could have been rigged, from
Bernstein and Lange, relied on 70 bits of freedom,[^valsorda] and Valsorda
writes that the findings "completely rule out the technique." One loose end is
that the procedure discarded roughly half the seeds that pass every known
test, for a reason nobody has identified, which is what the allowance for
unexplained rejections covers. The other is P-521's base point, the fixed
starting point every key is computed from, which is still unexplained, as is
secp256k1's. Valsorda counts this as completing a "rehabilitation arc" for the
NIST curves and now recommends them over Curve25519.

A curve here needs structure that can be argued harmless and parameters
somebody can account for. Until last October those pulled apart, and choosing
meant deciding which worry to carry. Now P-521 and secp256k1 both have an
accounted-for prime and coefficient and an unexplained base point, so what
still separates them is secp256k1's extra structure.

## What about sticking with old faithful?

If the premise is wrong, this collapses in secp256k1's favor. Should the
cryptanalytic result behind the urgency turn out to be false, or real but not
structural, then secp256k1 is the cheapest option, the most audited, and
native to every existing Bitcoin standard, and nothing above is worth its
migration cost.

Even then, Bitcoin spending routinely reveals a public key that an earlier
transaction already published, and a published key cannot be unpublished.
Attacks against many keys at once cost less per key than attacking one, so
that accumulated exposure works as a standing discount for an attacker rather
than a risk that arrives with the break. And if the break is structural and
touches this family, retention is unfortunately the option with no fallback.

## Going down the cryptographic rabbit hole

If you start reading academic cryptography papers like I did, it helps to ask
of any claim in this area whether it is a theorem or the absence of a known
attack. Nearly everything protecting real money is the second kind. No one has
proved that factoring is hard, or that recovering an elliptic-curve private
key from its public key is hard, and an unconditional proof of either would
settle a famous open question in computer science. Anyone claiming proof that
one curve beats another really has a rationale and a base set of assumptions.

Try that on the choice Bitcoin already made. Satoshi never said why it was
secp256k1, but the curve came from SEC 2, a 2000 standard that picked its
parameters for speed, rated random curves as more conservative, and listed
secp521r1 in the same document.[^sec2] Whatever the reason, the choice rested
on two unproved assumptions. One was that the curve's extra structure bought
speed and nothing an attacker could use, and the other that quantum computers
would stay out of reach.

Whether we consciously knew it or not, Satoshi designed a cryptosystem that we
decided to opt into. Now we are the ones in front of the same list, with the
first assumption in doubt and the second the reason for this migration. It's
hard to agree on reality when not all the evidence is clear, but beyond the
evidence we need to agree on the base assumptions that drive our decisions,
since this time we opt into them consciously, and on how many of them can fail
at once before the money is lost.

## Notes

[^proposal]: AntoineP, the proposal under discussion.
    <https://delvingbitcoin.org/t/3338/1>

[^babbush]: Ryan Babbush, Craig Gidney, Dan Boneh and others, *Securing
    Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource
    Estimates and Mitigations*, arXiv:2603.28846v2, 2026. It concludes that
    against a quantum attacker the security benefits of large elliptic curves
    are at best partial and temporary. <https://arxiv.org/abs/2603.28846v2>

[^sipa]: sipa, on what the n/2 assumption rests on.
    <https://delvingbitcoin.org/t/3588/29>

[^gmaxwell]: gmaxwell on K1 structure, on 521r as the obvious choice, on
    migration capacity, on BIP32 derivation, and on hybridizing with k1.
    <https://delvingbitcoin.org/t/3559/12>

[^cost]: Validation cost, measured. reardencode at
    <https://delvingbitcoin.org/t/3338/135> and instagibbs at
    <https://delvingbitcoin.org/t/3338/98>

[^safecurves]: Daniel J. Bernstein and Tanja Lange, *Safe curves for
    elliptic-curve cryptography*, 2024-08-09. Section 2.2 on special primes,
    section 6 on the CM field discriminant, section 7 on rigidity, and the
    closing position quoted here.
    <https://cr.yp.to/papers/safecurves-20240809.pdf>

[^adiabat]: adiabat, *Shorter combined secp256k1+p-521 signatures*, with
    replies from sipa (#3), AdamISZ (#5, #9) and gmaxwell (#8). The
    post's table gives 186 bytes for the plain pair, but its own component
    sizes, 64 and 132, add to 196. <https://delvingbitcoin.org/t/3493/1>

[^bip340]: BIP340, *Schnorr Signatures for secp256k1*, the "Schnorr
    signature variant" paragraph of the Design section, on the `(e, s)` and
    `(R, s)` formulations.
    <https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki>

[^bip340vectors]: BIP340's test vectors, index 14: a public key equal to
    secp256k1's field prime plus one. It wraps to x = 1, which is on the
    curve, so a decoder missing the range check accepts it and fails the test.
    <https://github.com/bitcoin/bips/blob/master/bip-0340/test-vectors.csv>

[^vectors]: Decaf448 decoding is RFC 9496 section 5.3.1, and its
    invalid-encoding vectors are Appendix B.2. P-521 decoding is SEC 1 v2.0
    sections 2.3.4 and 2.3.6. For P-521 I checked Wycheproof at commit
    cb2308fa, whose x = p cases in the secp521r1 ECDH files (tcIds 645 to
    649) all fail the curve equation for an unrelated reason; NIST's FIPS
    186-4 and 186-2 public key validation vectors; and the OpenSSL and
    BoringSSL test trees as of December 2026. The one Go test that catches
    it is TestInvalidCoordinates in crypto/elliptic, which Go's -short mode
    limits to P-256.
    <https://www.rfc-editor.org/rfc/rfc9496.txt>
    <https://www.secg.org/sec1-v2.pdf>
    <https://github.com/C2SP/wycheproof>
    <https://github.com/golang/go/blob/go1.25.3/src/crypto/elliptic/elliptic_test.go#L272>

[^ed448crate]: RustCrypto's ed448-goldilocks 0.14.0-pre.15,
    `CompressedDecaf::decompress` in `src/decaf/points.rs`, where the range
    check is the single term `s_encoding_is_canonical`. The crate's decaf
    tests try only `[1u8; 56]` and `[2u8; 56]` as invalid keys.
    <https://crates.io/crates/ed448-goldilocks/0.14.0-pre.15>

[^seeds]: Anthropic Frontier Red Team, *The origins of the NIST ECDSA curve
    seeds*, 2026-10-16. Reproduction code is inline on that page under CC0 1.0
    Universal. I re-ran the P-521 derivation against the published seed and it
    matches. The post states that B-163's seed, and the base points of P-224,
    P-256, P-384 and P-521, remain unexplained.
    <https://www.anthropic.com/research/ecdsa-curve-origins>

[^valsorda]: Filippo Valsorda, *The NIST Elliptic Curves Seeds Bounty Has
    Been Claimed*, 2026-10-16. Source of the 30-bit bound, the 70-bit figure
    for the Bernstein-Lange technique, and the unexplained rejections.
    <https://words.filippo.io/seeds-solved/>

[^goldilocks]: Mike Hamburg, *Ed448-Goldilocks, a new elliptic curve*, ePrint
    2015/625. RFC 7748 section 4.2 defines Curve448 and the 4-isogenous
    edwards448, which it identifies with Goldilocks.
    <https://www.shiftleft.org/papers/goldilocks/goldilocks.pdf>

[^rfc7748]: RFC 7748, Appendix A, criterion 3, which credits SafeCurves for
    the floor it sets. <https://www.rfc-editor.org/rfc/rfc7748.txt>

[^rfc9496]: RFC 9496, section 1, on the protocol tweaks a cofactor forces,
    section 8, on the absence of a validity test for Decaf448 points,
    section 5.4, on scalar encoding and on reducing a 64-byte string to a
    uniform scalar, and section 6, on keeping internal representations
    behind the group's interface.
    <https://www.rfc-editor.org/rfc/rfc9496.txt>

[^rfc8032]: RFC 8032, section 5.2.5 on Ed448 key generation and section 5.2.6
    on signing. <https://www.rfc-editor.org/rfc/rfc8032.txt>

[^floor]: The sources read on this point: Bernstein and Lange's SafeCurves
    paper and RFC 7748, both cited above, and the three below. Steven D.
    Galbraith and Pierrick Gaudry, *Recent progress on the elliptic curve
    discrete logarithm problem*, ePrint 2015/1022.
    <https://eprint.iacr.org/2015/1022> Eric Brier and Marc Joye, *Fast Point
    Multiplication on Elliptic Curves Through Isogenies*, AAECC 2003, LNCS
    2643, section 2. <https://marcjoye.github.io/papers/BJ03isog.pdf> David
    Jao, Stephen Miller and Ramarathnam Venkatesan, *Do All Elliptic Curves of
    the Same Order Have the Same Difficulty of Discrete Log?*, ASIACRYPT 2005.
    <https://arxiv.org/abs/math/0411378>

[^dualec]: The background to that distrust is Dual_EC_DRBG, a NIST random
    number generator whose default elliptic-curve points came with no stated
    provenance. In September 2013 NIST strongly recommended that it no longer
    be used. Bernstein, Lange and Niederhagen explain how its back door works
    and the reports that it was part of an NSA effort to subvert standards.
    The concern was the generator's points, not the curves' own parameters.
    NIST, *Supplemental ITL Bulletin for September 2013*.
    <https://csrc.nist.gov/csrc/media/publications/shared/documents/itl-bulletin/itlbul2013-09-supplemental.pdf>
    Daniel J. Bernstein, Tanja Lange and Ruben Niederhagen, *Dual EC: A
    Standardized Back Door*, 2015.
    <https://projectbullrun.org/dual-ec/documents/dual-ec-20150731.pdf>

[^decaf]: Mike Hamburg, *Decaf: Eliminating cofactors through point
    compression*, a minor revision of the CRYPTO 2015 paper. Section 4.6
    states that the discrete logarithm problem is equivalent across the curve
    models and omits the proofs.
    <https://www.shiftleft.org/papers/decaf/decaf.pdf>

[^generic]: Steven D. Galbraith and Pierrick Gaudry, *Recent progress on
    the elliptic curve discrete logarithm problem*, on Shoup's lower bound for
    generic algorithms. <https://eprint.iacr.org/2015/1022>

[^sp800186]: NIST SP 800-186, section 3.2.1.5, which gives the order of
    P-521's quadratic twist as h1n1 with h1 = 5·7·69697531·635884237.
    <https://doi.org/10.6028/NIST.SP.800-186>

[^scott]: Michael Scott, posting to sci.crypt on 17 June 1999 in a thread on
    NIST's newly announced curves. The quoted question is the post's closing
    line. <https://groups.google.com/g/sci.crypt/c/mFMukSsORmI/m/FpbHDQ6hM_MJ>

[^brainpool]: The Brainpool class-number requirement is quoted here as
    Bernstein and Lange report it in section 6, not from the Brainpool
    document itself.

[^sec2]: Certicom Research, *SEC 2: Recommended Elliptic Curve Domain
    Parameters*, version 1.0, 2000-09-20. Section 2.1 on how the Koblitz
    parameters were chosen and on verifiably random parameters.
    <https://www.secg.org/SEC2-Ver-1.0.pdf>
