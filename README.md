# ergodis-evidence

Benchmark evidence, raw samples, and regression seeds for the Ergodis core
crate. Each file here is a byte-for-byte copy of the file of the same name in
the core repository at the commit named in this repository's latest refresh
commit; `SHA256SUMS` lists the SHA-256 of every file here, and
`sha256sum -c SHA256SUMS` verifies the copy.

The core's `BENCHMARKS.md` names the evidence file behind each benchmark row
and the script or Cargo target that replays it. Raw samples are the
`*.raw.jsonl` and `*.tsv` files next to the summaries they support.

The files are under the GNU Affero General Public License, version 3, like the core
([LICENSE](LICENSE)).
