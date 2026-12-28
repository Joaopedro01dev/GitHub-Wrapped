# GitHub Wrapped

A command-line tool written in Python that shows a summary of a GitHub user's recent activity, inspired by Spotify Wrapped.

The in-app text is in Portuguese.

## Features

- Number of commits, pull requests opened and merged, and issues opened
- Most active day
- Most used languages in the user's public repositories
- Top 5 repositories by activity
- Clear messages for invalid users, tokens and connection problems

## Built with

- [Requests](https://requests.readthedocs.io/) to call the [GitHub REST API](https://docs.github.com/en/rest)
- [Rich](https://rich.readthedocs.io/) for the panels and tables
- [python-dotenv](https://github.com/theskumar/python-dotenv) to read the token from a file

## Getting started

You need **Python 3.10** or later and a GitHub account.

1. Clone the repository:

   ```bash
   git clone https://github.com/Joaopedro01dev/GitHub-Wrapped.git
   cd GitHub-Wrapped
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # Linux and macOS
   source venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a [personal access token](https://github.com/settings/personal-access-tokens) on GitHub. A fine-grained token with access to public repositories only is enough.

5. Create a file named `.env` in the project folder with your token:

   ```text
   GITHUB_TOKEN=your_token_here
   ```

   Keep this file private. It is already ignored by Git.

## Usage

```bash
python main.py --username octocat --days 30
```

| Option | Description |
|---|---|
| `--username` | GitHub username (required) |
| `--days` | Number of days to include in the report, from 1 to 30 (required) |
| `--help` | Show the available options |

Example of a report:

```text
┌─────────────────────────────────────────────┐
│ GITHUB WRAPPED — @octocat                   │
│ Relatório de atividades dos últimos 30 dias │
└─────────────────────────────────────────────┘
┌─ Resumo de Atividade ─┐   Uso de Linguagens
│ • Commits: 42         │ ┌────────────┬───────┐
│ • PRs Abertos: 3      │ │ Linguagem  │ Repos │
│ • PRs Mesclados: 2    │ ├────────────┼───────┤
│ • Issues Abertas: 1   │ │ Python     │    10 │
│ • Outras Ações: 5     │ │ HTML       │     5 │
│                       │ │ JavaScript │     3 │
│ Dia mais ativo:       │ └────────────┴───────┘
│ 2026-12-14 (6 ações)  │
└───────────────────────┘
```

The numbers above are only an example.

## Limits

GitHub only provides events from the last 30 days, up to 300 events per user, and recent activity can take a few hours to appear.

The commit count is the number of commits in the user's pushes. The tool makes one extra request per push to get it, so very active users take longer. If a push can no longer be compared, for example after its commits were deleted, it counts as one commit.

## Project structure

```text
GitHub-Wrapped/
├── main.py            # Command, API requests and report
├── requirements.txt
├── LICENSE
└── README.md
```

## License

Released under the MIT License. See [LICENSE](LICENSE) for details.
