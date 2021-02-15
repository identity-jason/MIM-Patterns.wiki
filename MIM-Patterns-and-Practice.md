# Overview
## Why Read this Document?

In the early days of Microsoft Identity, there was only the Sync Engine and the
solutions we were building were relatively simple in terms of their requirements
– it was entirely possible to deliver a complete project in hours rather than
days and often there would only be a single consultant involved in the project
from start to finish.

As client’s have adopted identity, their requirements have grown more
sophisticated and complex and the options we have in terms of the Sync Engine
have now been extended out to include the Portal and it is increasingly common
to have a substantial and multi-disciplinary team involved across the lifecycle
of the project.

This document is part of the process of tackling this increase in complexity by
defining common terms and patterns that occur within MIM projects so that we
have a common language that we can employ and share internally and with clients
that increases the clarity and rigor of communication and documentation – much
as the original “GOF” Design Patterns have improved practices in software
development.

An upfront apology – much of this is likely to be familiar or basic material
however it is included for completeness and reference purposes when a more
complex pattern can be classified as a special case of a more ‘standard’ pattern
rather than as a comment on the ‘lamentable state of MIM consultants these
days’.

Similarly, this is not meant to be a prescriptive document and where
implementation details are provided these can be safely ignored or adapted as
meets the solution to hand as there are often alternate implementations for any
given scenario that are equally if not more valid.

## Structure of this document

This document is eventually intended to cover the main components of MIM (Sync and Portal), define a set of common terms and ‘patterns’ in use within MIM solutions and attempts to classify them by defining the following core features – while the first four of these will generally be present across most patterns, others may be added or ignored as necessary.

| Section        | Description                                                                                                               |
|----------------|---------------------------------------------------------------------------------------------------------------------------|
| Definition     | How the Pattern is defined – this should allow for recognition of existing Patterns and be used when setting out new uses |
| Examples       | High level examples of how the Pattern could be used                                                                      |
| Where to use   | Additional Guidance on when this pattern is appropriate for use                                                           |
| Notes          | Any notes or additional information that is useful when considering or applying the Pattern.                              |
| Implementation | Suggestions for implementing this Pattern                                                                                 |
| Warnings       | Warnings and potential pitfalls to watch out for                                                                          |
| Advanced Uses  | Additional uses to consider – may refer to other patterns                                                                 |

