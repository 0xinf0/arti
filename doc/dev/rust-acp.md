# Proposal

## Problem statement

```
<!-- Start with a concise description of the problem you're trying to solve. Don't talk about possible solutions yet. -->
```

Right now, there is a big incongruence in `std::time::SystemTime` compared to
its sister types, namely the lack of limit constants such as `SystemTime::MIN`
and `SystemTime::MAX`, which happen to be present in most other types the Rust
standard library offers.

More absurdly, `SystemTime` does however offer methods implying an (internal)
existence of these types, namely `SystemTime::checked_add` and
`SystemTime::checked_sub`.  Those methods make it immediately evident, that
these types have limits, which are not exposed however.

In order for a better consistency with the remaining standard library, this ACP
proposes the inclusion, or better say public exposure, of these limits.

## Motivating examples or use cases

```
<!-- Next add any motivating examples. Examples should ideally be real world examples, or minimized versions of the real world example in scenarios where the motivating code is not open source. Don't propose changes you think might *hypothetically* be useful; real use cases help make sure we have the right design. -->
```

#### Minimal example

```rust
use std::time::{Duration, SystemTime};

fn main() {
    // Query document from database and tolerate a clock skew of 3 minutes.
    //
    // Oh no! 😥
    // Unfortunately, we have to use `now` and just ignore a clock skew in the
    // case this is not representable, because the standard library offers no
    // way to obtain the lower and upper bound of `SystemTime`, which we could
    // use instead and would serve as a better way to handle clock skews instead
    // of not handling them at all or panic'ing using unwrap.
    let now = SystemTime::now();
    let lower = now.checked_sub(Duration::from_secs(180)).unwrap_or(now);
    let upper = now.checked_add(Duration::from_secs(180)).unwrap_or(now);
}
```

#### Practical example

In [arti](https://arti.torproject.org), the official Tor re-implementation in
Rust, we are storing various network documents in an SQLite database with
timestamps stored as seconds since the epoch in the tables.  Besides this, we
also have to perform artihmetic upon the `SystemTime::now()` return value, as we
are willing to tolerate small clock skews there.
Using `Add<Duration> for SystemTime` is unacceptable due to the fact that it may
`panic`.  Similarly, `SystemTime::checked_add()` is not nice either, because if
it fails, there is no sane/useful value to `unwrap_or` to, meaning the
application would have to fail on an error that does not have to be critical
in nature -- those trivial failures should not be able to undermine the Tor
network by crashing a fundamental pillar of it.

The following module contains an example of this, but other parts of the code
base are affected by this too:
<https://gitlab.torproject.org/tpo/core/arti/-/blob/70bef2ab911239ed2a13ec1a6cfc0009f8031bef/crates/tor-dirserver/src/mirror/operation.rs>

## Solution sketch

```
<!--
If you have a sketch of a concrete solution, please include it here. You don't have to have all the details worked out, but it should be enough to convey the idea.

If you want to quickly check whether *any* some solution to the problem would be acceptable, you can delete this section.
-->
```

See <https://github.com/rust-lang/rust/pull/148825> which already contains a
working solution.

## Alternatives

```
<!--
Please also discuss alternative solutions to the problem. Include any reasoning for why you didn't suggest those as the primary solution.

Could this be written using existing APIs? If so, roughly what would that look like? Why does it need to be different? Could this be done as a crate on crates.io?
-->
```

#### A correct algorithm

```rust
pub static MAX_SYSTEM_TIME: LazyLock<SystemTime> =
    LazyLock::new(|| find_system_time_limit(SystemTime::checked_add));

pub static MIN_SYSTEM_TIME: LazyLock<SystemTime> =
    LazyLock::new(|| find_system_time_limit(SystemTime::checked_sub));

/// An algorithm that calulates the maximum/minimum [`SystemTime`].
///
/// It works by ± a large duration onto [`SystemTime::UNIX_EPOCH`], until this
/// operation fails, in which case this large duration will be halved, until it
/// reached `1ns`, in which case the algorithm will terminate if another ±
/// fails.
/// 
/// `f` should usually be one of the following:
/// * [`SystemTime::checked_add()`]
/// * [`SystemTime::checked_sub()`]
fn find_system_time_limit<F>(f: F) -> SystemTime
where
    F: Fn(&SystemTime, Duration) -> Option<SystemTime>,
{
    const INITIAL_STEP: Duration = Duration::new(1_000_000_000_000_000_000, 0);
    const ONE_NS: Duration = Duration::new(0, 1);

    let mut step = INITIAL_STEP;
    let mut limit = SystemTime::UNIX_EPOCH;
    loop {
        match f(&limit, step) {
            Some(st) => limit = st,
            None => {
                if step == ONE_NS {
                    break;
                } else {
                    step = cmp::max(step / 2, ONE_NS);
                }
            }
        }
    }

    limit
}
```

This algorithm takes about 10ms and about 1100 iterations on my Apple M2 Max CPU
running macOS.  However, implementing this outside the standard library comes
with various downsides:
* Pointless waste of runtime and CPU cycles for a constant that is known anyways.
* Differing performance based on the value of `INITIAL_STEP`.
* Additional burden for developers only to obtain something internally known anyways.

#### Using `Duration`

`std::time::Duration` already has a `Duration::ZERO` and `Duration::MAX` serving
as proper lower and upper limits, including a `Duration::saturating_add()` and
`Duration::saturating_sub()`.  If one were to use `Duration` as a replacement
for `SystemTime`, these problems could be solved.

Personally, I am against this, because it is semantically incorrect.  `Duration`
was made to represent, well, a duration, a relative delta between two points in
time.  `SystemTime` on the other hand, was made to represent the time of the
operating system, which comes with its own features and attributes.

Of course, one could abuse `Duration` as a `SystemTime`, by using the epoch as
the lower part of the delta, but this feels just wrong.

Also, this is non-trivial if one is to represent times before the epoch.

#### The chrono approach

The famous `chrono` crate sets it to an
[arbitrary value](https://docs.rs/chrono/0.4.42/chrono/struct.NaiveDate.html#associatedconstant.MAX)
hoping it will be representable on every operating system, despite it being
potentially possible to have room for even higher values.  This is not a real
physical maximum but in my opinion a rather desperate approach to find a
practical solution without having to worry too much about operating system specifics.

#### The unportable approach

Write your own constant for the hypothetical `SystemTime::MAX` and
`SystemTime::MIN` and use `#[cfg]` directives, thereby doing something that
should be the responsibility of the standard library.

Personally, I am not a fan of this approach.  It requires constant care and
maintenance.

## Links and related work

```
<!-- Provide links to any <https://internals.rust-lang.org> thread(s), github issues, approaches to this problem in other languages/libraries, or similar supporting information. -->
```

* rust-lang/rust#100141
* rust-lang/rust#133525
* rust-lang/rust#105762
* rust-lang/rust#71224
* rust-lang/rust#45448
* rust-lang/rust#52555
* rust-lang/rust#148825

## What happens now?

This issue contains an API change proposal (or ACP) and is part of the libs-api team [feature lifecycle]. Once this issue is filed, the libs-api team will review open proposals as capability becomes available. Current response times do not have a clear estimate, but may be up to several months.

[feature lifecycle]: https://std-dev-guide.rust-lang.org/development/feature-lifecycle.html

## Possible responses

The libs team may respond in various different ways. First, the team will consider the *problem* (this doesn't require any concrete solution or alternatives to have been proposed):

- We think this problem seems worth solving, and the standard library might be the right place to solve it.
- We think that this probably doesn't belong in the standard library.

Second, if there's a concrete solution:

- We think this specific solution looks roughly right, approved, you or someone else should implement this. (Further review will still happen on the subsequent implementation PR.)
- We're not sure this is the right solution, and the alternatives or other materials don't give us enough information to be sure about that. Here are some questions we have that aren't answered, or rough ideas about alternatives we'd want to see discussed.
