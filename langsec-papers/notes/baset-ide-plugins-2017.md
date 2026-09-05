# baset-ide-plugins-2017

## What it is

Aniqua Baset and Tamara Denning (University of Utah), "IDE Plugins for Detecting
Input-Validation Vulnerabilities," SPW 2017. A landscape survey. They gathered plugins
from the marketplaces of Eclipse, IntelliJ IDEA, Visual Studio and NetBeans, from forum
discussion, from published lists of static analysis tools, and from academic literature,
then read each plugin's own documentation to determine whether it checks any of nine
CWEs: improper input validation (20), command injection (77), OS command injection (78),
cross-site scripting (79), SQL injection (89), LDAP injection (90), XML injection (91),
unsafe reflection (470) and XPath injection (643). The output is four tables covering
seventeen plugins and a discussion of what a developer choosing between them cannot find
out. There is no technique and no measurement of any plugin's accuracy, deliberately:
the authors' stated frame is the information available to a developer making the choice.

## Claims and figures

- Table I lists seventeen plugins with IDE, language or platform, licensing, open or
  closed source, and introduction and last-update dates. Only two support Ruby (Checkmarx
  CxSAST and Veracode); only Android Lint and FindBugs support Android Studio; no plugin
  was found for text editors such as Vim or Sublime.
- Table IV and Section II: no plugin appears to check all nine CWEs, and only three —
  ESVD, FindBugs and LAPSE+ — check six or more. Most check SQL injection and cross-site
  scripting, the two common web-application cases.
- Table III grades the documentation. It ranges from a list of checked rules with
  mappings to CWE and CVE entries, down to nothing at all: Codepro AnalytiX, Fortify and
  Veracode publish no list of checked vulnerabilities or rules. Checkmarx, SecureAssist
  and SensioLabsInsight publish examples rather than a full list.
- Section II, "Documentation and Available Information": "none of the plugins provides
  information about detection accuracy."
- Section II, "Vulnerability Checks": the authors' coverage analysis is taken from each
  plugin's own description, with no independent verification, which they state as a
  limitation and justify by noting it is the same information a developer would have.
- Table V, Eclipse marketplace installations on 30 March 2017 out of 1,285 ranked
  plugins: FindBugs 443,600 (rank 13), SonarLint 114,551 (rank 28), ESVD 1,355 (rank
  577), SSVChecker 923 (rank 652), Codepro AnalytiX 69 (rank 1,038). The authors ascribe
  FindBugs's position to its non-security features.
- Of the four IDEs only Visual Studio has a security category in its plugin listing, and
  not for want of categories elsewhere: Eclipse has 51, IntelliJ 50, NetBeans 24, Visual
  Studio 22.
- Section III recommends that coverage, true-positive and false-negative rates, overhead
  and setup complexity be published per plugin, measured against a common benchmark such
  as the OWASP Benchmark.

## Generalizes

One point survives the staleness of the inventory, and it is an evidentiary one. **A tool
whose check list and detection rate are both unpublished cannot make its silence mean
anything.** "We run X and it reports nothing" is a claim about X's configuration, not
about the code. The auditor's move is to ask for the list of checks and the measured
detection rate; in 2017 neither existed for most of these plugins, and for three of them
no list existed at all.

Second, the coverage such tools offer is taxonomy-shaped and narrow. All nine CWEs ask one
question — does untrusted data reach a named sink — and none of them is a langsec
question. Not one asks where the recognizer boundary is, what class the input language is
in, whether two components agree on a byte string, or what the session language permits.
A clean run of any of these tools is compatible with every finding a langsec audit
produces, and the report should say so rather than leave the contradiction implied.

Third, adoption is low enough that the presence of such tooling in a project cannot be
assumed. Two plugins out of seventeen have five-figure install counts on the one
marketplace that publishes them.

## Specific

Everything else. The tool list is a 2017 snapshot and does not describe current tooling:
FindBugs has since been succeeded by SpotBugs, LAPSE+ was last updated in March 2011 by
the paper's own table, Contrast's Eclipse plugin was already discontinued when the paper
was written, and the install counts are one day in March 2017 on one marketplace. Do not
cite the tables as facts about what tools do now. The nine-CWE frame is
web-application-shaped and has no entry for memory safety, format confusion, or protocol
state.

## Audit actions

- When a team offers a static-analysis result as evidence that a code path is clean, ask
  for the tool's list of checks and its measured detection rate on a benchmark. Where the
  vendor publishes neither, record the tool's silence as unevidenced rather than as a
  negative result.
- Say in the report which of your findings the project's existing tooling could not have
  found, so that a clean scan is not read as a contradiction of the audit.

## Rules

None directly. This is material about the evidentiary weight of tool output, which belongs
to reporting and calibration rather than to any of the three rules, and a finding sourced
from it would be an ordinary code-review observation.

## Limits

- A survey with no experiment. The authors did not run a single plugin and did not verify
  a single claimed check; they say so.
- Every coverage claim is the vendor's own. A plugin listing a CWE may detect it badly or
  not at all, and a plugin listing nothing may detect a great deal.
- The nine CWEs were chosen by the authors. The survey says nothing about coverage of
  anything outside that list.
- Install counts exist only for Eclipse, exclude plugins distributed outside the
  marketplace, and are a single-day snapshot.
- Nothing here measures whether using any of these plugins reduces vulnerabilities, and
  nothing measures false-positive burden, which the authors identify as the missing data.
- Eight years stale as a tool inventory. The generalizable claim survives; the tables do
  not.

## Existing coverage

`shotgun-parsers.md` already has the closest treatment, in "A quantitative handle:
tainted path length": a taint tool needs a list of functions it treats as sanitizing, that
list is the tool's accept-set, one bad entry turns every suppressed finding into a false
negative, and the advice is to ask for the sanitizer list because auditing it is faster
than auditing the code it exonerates. This paper adds a narrower point at exactly that
place — for a whole class of tools there is no list to ask for, and no vendor publishes an
accuracy figure at all.

`lua-idioms.md` carries the silent `gsub` escaper that is the worked example behind the
sanitizer-list argument, and both files cite Costin's SPW17 Lua static-analysis paper.
`grammar-inference.md` discusses sound static analysis as an over-approximation, which is
a different question from tool coverage.

Grepping `references/` and `SKILL.md` finds no mention of IDE plugins, CWE identifiers,
the OWASP Benchmark, or any of the named tools, and `reporting.md` has no treatment of
what a clean tool run does and does not establish — that is where a calibration line from
this paper would land if one is wanted.
