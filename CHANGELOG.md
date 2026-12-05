# Changelog

The versions of this package have three parts, `design.breaking.compatible`: the first changes with a redesign, the second with a change that breaks existing users, the third with every other change. Newest first. Each entry is written from the issues closed since the previous release.

## 1.2.0 (2026-12-05)

* Breaking change: Requires Messages 1.1.0, Factory 1.1.0 and Primitives 1.2.0, where the numeric values of codes changed. Rebuild anything compiled against an earlier version (#20).
* Added: First stable release: the samples of 1.1.0-alpha, which build identifiers with valid check digits, depending on the stable Primitives 1.1.1, Messages 1.0.1 and Factory 1.0.0 (#17).

## 1.1.0 (2026-10-25)

* Added: First stable release: the samples of 1.1.0-alpha, which build identifiers with valid check digits, depending on the stable Primitives 1.1.1, Messages 1.0.1 and Factory 1.0.0 (#17).

## 1.1.0-alpha (2026-10-25)

* Breaking change: The package needs Primitives 1.1.0-alpha or later (the types now check what their standards say); its dependency ranges end before the first pre-release of the next second part (#10).
* Fixed: IsoSample.Minimal builds identifiers with valid check digits (IBAN, LEI, ISIN, DTI, GLN, Fedwire routing number, CUSIP, SEDOL, UTI, CFI), so it works with Primitives 1.1.0-alpha (#3).

## 1.0.0-alpha (2026-10-23)

* Added: The first version of the package.
