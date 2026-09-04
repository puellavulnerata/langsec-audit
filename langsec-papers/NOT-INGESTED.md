# Not ingested: the workshop video recordings

The upstream IEEE LangSec workshop archive carries talk recordings alongside the papers
and slides. They are deliberately absent from `langsec-papers/`: 32 files, 1.97 GB against
23 MB for the rest of the corpus at the time they were considered, and nothing in the
ingest procedure can read them. Adding them to git history is not reversible without a
rewrite, and every clone would pay for them forever.

Every talk listed here has its paper, its slide deck, or both in the corpus, so nothing
bibliographic is lost — only the recording. They remain at their upstream location; fetch
one individually if a claim ever turns on what was said rather than what was written.

Hashes are SHA-256 of the upstream file, recorded so a future run can recognise them
rather than re-deciding. `MANIFEST.tsv` deliberately does not list them: the manifest is
the corpus dedup index, and a row there would assert a file the repository does not have.

| SHA-256 (first 16) | size | path in the upstream archive |
| --- | --- | --- |
| `0d9d8b6c8d14e1df` | 242M | `spw17/keynote/perry_metzger_slow_but_steady.mkv` |
| `388cf7a7cd795bd1` | 63M | `spw17/video/anantharaman_locasto_ciocarlie_lindqvist_building_hardened_internet-of-things_clients_with_language-theoretic_security.mkv` |
| `8abbf9dfbeb4d221` | 56M | `spw17/video/baset_denning_ide_plugins_for_detecting_input-validation_vulnerabilities.mkv` |
| `f154ee494fa78e5d` | 135M | `spw17/video/bazhaniuk_how_the_bios_assures_its_handling_of_inputs.mkv` |
| `88f102dcd4d4b6d5` | 85M | `spw17/video/bieschke_hermerschmidt_rumpe_stanchev_eliminating_input-based_attacks_by_deriving_automated_encoders_and_decoders_from_context-free_grammars.mkv` |
| `a0267d2a352cf79f` | 68M | `spw17/video/chifflier_couprie_writing_parsers_like_it_is_2017.mkv` |
| `73b6e49aab2eb9ee` | 44M | `spw17/video/costin_lua_code_security_overview_and_practical_approaches_to_static_analysis.mkv` |
| `683b3266e3ecaef1` | 98M | `spw17/video/healey_spill_embedded_nom_a_case_study_of_memory_safe_parsing_in_resource_constrained_environments.mkv` |
| `3710bee82e2924dc` | 285M | `spw17/video/langsec_roundtable_2016_the_year_of_langsec_bugs.mkv` |
| `d4485a3b46ab6042` | 58M | `spw17/video/lucks_grosch_koenig_taming_the_length_field_in_binary_data.mkv` |
| `1bba0fe8e12ed8dd` | 75M | `spw17/video/pike_programming_languages_for_high-assurance_vehicles.mkv` |
| `cca7d88da631ab6d` | 47M | `spw17/video/torrey_bridgman_tuzel_hardware-enforcement_of_walther-recursive_program_functions.mkv` |
| `47badd3b077ac8a1` | 43M | `spw20/video/ali_anantharaman_smith_armor_within_defending_against_vulnerabilities_in_third-party_libraries.webm` |
| `b3f60a0a24d9d9e8` | 31M | `spw20/video/anantharaman_smith_on_session_languages.mkv` |
| `c16ff78222661ba5` | 12M | `spw20/video/gennisen_weird_machines_arent_that_weird_we_are.mkv` |
| `79f49a5310ca783a` | 45M | `spw20/video/harmon_larsen_sultanik_toward_automated_grammar_extraction_via_semantic_labeling_of_parser_implementations.mkv` |
| `1e16318fbff512a3` | 33M | `spw20/video/hermerschmidt_straub_piskachev_language-agnostic_injection_detection.mkv` |
| `078e9606ee080b41` | 39M | `spw20/video/huntsman_robinson_the_geometry_of_syntax_and_semantics_for_directed_file_transformations.mkv` |
| `2793d1c3ed639fec` | 27M | `spw20/video/pona_zaliva_formally-verified_asn.1_protocol_c-language_stack.mkv` |
| `14dc8709efb668b5` | 37M | `spw21/video/ali_smith_a_verified_parser_generator_for_micro-controller_applications.webm` |
| `d7531e769bb950b3` | 42M | `spw21/video/allison_burke_mattmann_mensikova_southam_stonebraker_building_a_file_observatory_for_secure_parser_development.mkv` |
| `6206e4f89e867246` | 23M | `spw21/video/boddy_carciofini_carpenter_mahrer_peroutka_nelson_discovering_emergent_computation_across_abstraction_boundaries.mkv` |
| `1832a2d7b08e59ff` | 20M | `spw21/video/brady_smith_optimizing_data_mediation_placement_with_pareto_analysis.mkv` |
| `6850e3b9cf74461d` | 53M | `spw21/video/chen_siek_mechanized_type_safety_for_gradual_information_flow.mkv` |
| `5f32dcd75222f62a` | 46M | `spw21/video/egolf_lasser_fisher_verbatim_a_verified_lexer_generator.mkv` |
| `2ef5a1deb71a6453` | 32M | `spw21/video/hardin_slind_formal_synthesis_of_filter_components_for_use_in_security-enhancing_architectural_transformations.mkv` |
| `40d7c4f7569a9d60` | 31M | `spw21/video/jakoby_leuther_lucks_formal_language_theory_for_practical_security.mkv` |
| `137ccc0cff0580b4` | 17M | `spw21/video/levillain_naud_rasoamanana_towards_a_platform_to_compare_binary_parser_generators.mkv` |
| `4ab400012a139d05` | 39M | `spw21/video/li_eakman_garcia_atman_accessible_formal_methods_for_verified_parser_development.mkv` |
| `13a9717553c47823` | 37M | `spw21/video/robinson_looking_for_non-compliant_documents_using_error_messages_from_multiple_parsers.mkv` |
| `73c8e5dde201e802` | 50M | `spw21/video/woodruff_carroll_peters_differential_analysis_of_x86-64_instruction_decoders.mkv` |
| `7a1ec4104261d8ea` | 70M | `spw21/video/wyatt_demystifying__pdf_through_a_machine-readable_definition.mkv` |
