# pona-verified-asn1-slides-2020

Slide deck for the same work as [[pona-verified-asn1-2020]]; see
`pona-verified-asn1-2020.md`. It does add material the paper lacks, all folded into the
main note: the ASN1C `BOOLEAN_decode_ber` C listing showing the decoder storing whatever
single octet it is given, the BER clauses that make this correct for BER and wrong for DER
(§8.2.1 one contents octet, §8.2.2 TRUE is any non-zero value at the sender's option), and
the roundtrip theorem stated in the only direction available for a non-canonical encoding
— decode after encode, not encode after decode.
