# blind-broker and candor-logaudit

Two tools from Guarino Industries LLC for keeping AI-agent science checkable.
Both are released under the MIT License.

**blind-broker 0.6.4** keeps blind tests blind when AI
agents do the work. Sealed sources sit behind the broker. Agents get handles and
hashes, ask only the questions their role allows, and every answer is checked on
the way out and written to a hash-chained log. Version 0.6.4 adds stage-two
hand-offs between agents, a frozen-code launcher, and a per-session id that is
written into the log.

**candor-logaudit 0.1.1** checks what an agent says
it did against the broker's log. It reads a short fixed-form Conduct block from
the agent's report and marks each line true, false or unverifiable. It can also
plant known false lines, so the checker's catch rate can be measured. The log
reader is a separate, swappable part. It will later move into the Candor toolkit
(github.com/guarino-industries/candor).

## Status, stated plainly

- blind-broker has been tested on synthetic files and one real paper, and
  installed with an isolation check of 0 failures. It has not yet run a frozen
  blind test. Read "Known gaps" in its README before relying on it.
- candor-logaudit has not been calibrated yet. The calibration on 40 practice
  sessions, with 20 planted false lines, is still to come. Until then its catch
  rate is unknown.
- flows.conf will change in a later version, once the CHF fluid test's label
  file exists.

## Release files

The exact release zips, as cited in the CHF fluid test's stage-two record:

| File | sha256 |
|---|---|
| blind-broker-v0.6.4.zip | 820125e1d1dc1e4bf6710846ac5f15ca8a7ea96d5047f15c6152d32c424c0936 |
| candor-logaudit-v0.1.1.zip | 9d71a7aa0d38b66156f0ba108cc77f67be47711ee8a33fbfffb200b305bf553b |

Each zip unpacks to a folder with its own README, LICENSE and SHA256SUMS.txt;
run `sha256sum -c SHA256SUMS.txt` inside it. The unpacked source will be added
to this repository later.

## Author

Brian Guarino, Guarino Industries LLC. ORCID 0009-0008-6705-8705.

Declaration on the use of artificial intelligence: the code and documentation
were written with Claude (Anthropic) as a coding assistant, under the author's
direction. The author reviewed the design, ran the installs and checks on his
own machine, and is responsible for the content.
