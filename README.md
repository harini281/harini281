
import { useEffect, useState } from 'react'
import {
  Github,
  Users,
  BookOpen,
  GitFork,
  Star,
  ExternalLink,
  MapPin,
  RefreshCw,
} from 'lucide-react'

const USERNAME = 'harini281'

interface GitHubUser {
  name: string | null
  login: string
  avatar_url: string
  bio: string | null
  location: string | null
  public_repos: number
  followers: number
  following: number
  html_url: string
}

interface Repository {
  id: number
  name: string
  description: string | null
  html_url: string
  language: string | null
  stargazers_count: number
  forks_count: number
  updated_at: string
}

export default function GithubActivity() {
  const [user, setUser] = useState<GitHubUser | null>(null)
  const [repos, setRepos] = useState<Repository[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(false)

  async function loadGitHubData() {
    setLoading(true)
    setError(false)

    try {
      const [userResponse, repoResponse] = await Promise.all([
        fetch(`https://api.github.com/users/${USERNAME}`),
        fetch(
          `https://api.github.com/users/${USERNAME}/repos?sort=updated&per_page=6`
        ),
      ])

      if (!userResponse.ok || !repoResponse.ok) {
        throw new Error('GitHub API request failed')
      }

      const userData = await userResponse.json()
      const repoData = await repoResponse.json()

      setUser(userData)
      setRepos(repoData)
    } catch (err) {
      console.error(err)
      setError(true)
    } finally {
      setLoading(false)
    }
  }

  useEffect(() => {
    loadGitHubData()
  }, [])

  return (
    <section className="gh-dashboard">

      <style>{`
        .gh-dashboard {
          width: 100%;
          margin-top: 45px;
          color: #f3f1ea;
        }

        .gh-profile {
          padding: 28px;
          border: 1px solid rgba(225,230,255,.12);
          border-radius: 10px;
          background: linear-gradient(145deg,#151b2a,#0d111b);
        }

        .gh-profile-top {
          display: flex;
          align-items: center;
          gap: 22px;
        }

        .gh-avatar {
          width: 94px;
          height: 94px;
          object-fit: cover;
          border-radius: 50%;
          border: 2px solid #a994ff;
          box-shadow: 0 0 25px rgba(169,148,255,.18);
        }

        .gh-name {
          font-family: 'Space Grotesk',sans-serif;
          font-size: 26px;
          margin: 0 0 5px;
        }

        .gh-username {
          color: #b8aaff;
          font-size: 13px;
          text-decoration: none;
        }

        .gh-bio {
          margin-top: 10px;
          color: #9ba2b4;
          font-size: 12px;
          line-height: 1.7;
        }

        .gh-location {
          margin-top: 12px;
          color: #9ba2b4;
          font-size: 11px;
          display: flex;
          align-items: center;
          gap: 6px;
        }

        .gh-live {
          display: inline-flex;
          align-items: center;
          gap: 7px;
          color: #9bd7ad;
          font-family: monospace;
          font-size: 9px;
          letter-spacing: .1em;
          margin-bottom: 15px;
        }

        .gh-live-dot {
          width: 7px;
          height: 7px;
          border-radius: 50%;
          background: #9bd7ad;
        }

        .gh-stats {
          display: grid;
          grid-template-columns: repeat(4,minmax(0,1fr));
          gap: 12px;
          margin-top: 30px;
        }

        .gh-stat {
          padding: 19px 12px;
          border: 1px solid rgba(225,230,255,.1);
          border-radius: 7px;
          background: rgba(255,255,255,.025);
        }

        .gh-stat strong {
          display: block;
          color: #c6baff;
          font-family: 'Space Grotesk',sans-serif;
          font-size: 27px;
          font-weight: 500;
        }

        .gh-stat span {
          display: block;
          margin-top: 5px;
          color: #9ba2b4;
          font-size: 10px;
        }

        .gh-profile-links {
          display: flex;
          flex-wrap: wrap;
          gap: 12px;
          margin-top: 25px;
        }

        .gh-profile-links a {
          display: inline-flex;
          align-items: center;
          gap: 8px;
          padding: 11px 14px;
          border: 1px solid rgba(225,230,255,.15);
          border-radius: 5px;
          color: #c6baff;
          font-size: 11px;
          text-decoration: none;
        }

        .gh-profile-links a:hover {
          border-color: #a994ff;
          background: rgba(169,148,255,.08);
        }

        .gh-repo-heading {
          display: flex;
          align-items: center;
          justify-content: space-between;
          gap: 15px;
          margin: 42px 0 20px;
        }

        .gh-repo-heading h3 {
          font-family: 'Space Grotesk',sans-serif;
          font-size: 21px;
          font-weight: 500;
        }

        .gh-repo-heading span {
          color: #a994ff;
          font-family: monospace;
          font-size: 9px;
        }

        .gh-repo-grid {
          display: grid;
          grid-template-columns: repeat(2,minmax(0,1fr));
          gap: 13px;
        }

        .gh-repo {
          padding: 21px;
          border: 1px solid rgba(225,230,255,.12);
          border-radius: 7px;
          background: #101522;
          transition: .25s ease;
        }

        .gh-repo:hover {
          transform: translateY(-3px);
          border-color: #a994ff;
        }

        .gh-repo-title {
          display: flex;
          align-items: center;
          justify-content: space-between;
          gap: 10px;
        }

        .gh-repo-title h4 {
          overflow-wrap: anywhere;
          font-family: 'Space Grotesk',sans-serif;
          font-size: 14px;
          font-weight: 500;
        }

        .gh-repo p {
          min-height: 38px;
          margin-top: 12px;
          color: #9ba2b4;
          font-size: 11px;
          line-height: 1.7;
        }

        .gh-repo-meta {
          display: flex;
          flex-wrap: wrap;
          gap: 15px;
          margin-top: 17px;
          color: #c6baff;
          font-size: 10px;
        }

        .gh-repo-meta span {
          display: inline-flex;
          align-items: center;
          gap: 5px;
        }

        .gh-repo-link {
          display: inline-flex;
          align-items: center;
          gap: 7px;
          margin-top: 17px;
          color: #c6baff;
          font-size: 10px;
          text-decoration: none;
        }

        .gh-repo-link:hover {
          color: white;
        }

        .gh-loading {
          padding: 40px 10px;
          text-align: center;
          color: #9ba2b4;
          font-size: 12px;
        }

        .gh-retry {
          margin-top: 15px;
          padding: 9px 13px;
          border: 1px solid rgba(225,230,255,.2);
          border-radius: 5px;
          background: transparent;
          color: #c6baff;
          cursor: pointer;
        }

        .gh-footer {
          display: flex;
          justify-content: space-between;
          gap: 15px;
          margin-top: 22px;
          padding-top: 17px;
          border-top: 1px solid rgba(225,230,255,.1);
          color: #687185;
          font-family: monospace;
          font-size: 9px;
        }

        .gh-views {
          display: flex;
          align-items: center;
          gap: 9px;
          margin-top: 22px;
          color: #9ba2b4;
          font-size: 11px;
        }

        .gh-views img {
          height: 21px;
        }

        @media(max-width:650px) {
          .gh-profile {
            padding: 19px;
          }

          .gh-profile-top {
            align-items: flex-start;
            flex-direction: column;
          }

          .gh-stats {
            grid-template-columns: repeat(2,minmax(0,1fr));
          }

          .gh-repo-grid {
            grid-template-columns: 1fr;
          }

          .gh-repo-heading {
            align-items: flex-start;
            flex-direction: column;
          }

          .gh-footer {
            flex-direction: column;
          }
        }
      `}</style>

      {loading && (
        <div className="gh-loading">
          Loading GitHub profile and repositories...
        </div>
      )}

      {error && (
        <div className="gh-loading">
          Unable to load GitHub data. Please try again.
          <br />
          <button className="gh-retry" onClick={loadGitHubData}>
            <RefreshCw size={13} /> Retry
          </button>
        </div>
      )}

      {!loading && !error && user && (
        <>
          <div className="gh-profile">

            <div className="gh-live">
              <span className="gh-live-dot" />
              LIVE GITHUB PROFILE
            </div>

            <div className="gh-profile-top">
              <img
                className="gh-avatar"
                src={user.avatar_url}
                alt={`${user.login} GitHub avatar`}
              />

              <div>
                <h3 className="gh-name">
                  {user.name || user.login}
                </h3>

                <a
                  className="gh-username"
                  href={user.html_url}
                  target="_blank"
                  rel="noreferrer"
                >
                  @{user.login}
                </a>

                <p className="gh-bio">
                  {user.bio || 'AI & Software Engineering'}
                </p>

                {user.location && (
                  <div className="gh-location">
                    <MapPin size={13} />
                    {user.location}
                  </div>
                )}
              </div>
            </div>

            <div className="gh-stats">
              <div className="gh-stat">
                <strong>{user.public_repos}</strong>
                <span>Repositories</span>
              </div>

              <div className="gh-stat">
                <strong>{user.followers}</strong>
                <span>Followers</span>
              </div>

              <div className="gh-stat">
                <strong>{user.following}</strong>
                <span>Following</span>
              </div>

              <div className="gh-stat">
                <strong>{repos.length}</strong>
                <span>Recently updated repos</span>
              </div>
            </div>

            <div className="gh-views">
              <span>PROFILE VIEWS</span>
              <img
                src={`https://komarev.com/ghpvc/?username=${USERNAME}&label=&color=9b87f5&style=flat`}
                alt="Third-party profile view counter"
              />
            </div>

            <div className="gh-profile-links">
              <a
                href={user.html_url}
                target="_blank"
                rel="noreferrer"
              >
                <Github size={15} />
                View GitHub Profile
                <ExternalLink size={12} />
              </a>

              <a
                href={`${user.html_url}?tab=repositories`}
                target="_blank"
                rel="noreferrer"
              >
                <BookOpen size={15} />
                All Repositories
                <ExternalLink size={12} />
              </a>
            </div>
          </div>

          <div className="gh-repo-heading">
            <h3>Recently Updated Repositories</h3>
            <span>PUBLIC GITHUB PROJECTS</span>
          </div>

          <div className="gh-repo-grid">
            {repos.map((repo) => (
              <article className="gh-repo" key={repo.id}>
                <div className="gh-repo-title">
                  <h4>{repo.name}</h4>
                  <Github size={15} color="#a994ff" />
                </div>

                <p>
                  {repo.description || 'No description available.'}
                </p>

                <div className="gh-repo-meta">
                  <span>{repo.language || 'Other'}</span>
                  <span>
                    <Star size={12} />
                    {repo.stargazers_count}
                  </span>
                  <span>
                    <GitFork size={12} />
                    {repo.forks_count}
                  </span>
                </div>

                <a
                  className="gh-repo-link"
                  href={repo.html_url}
                  target="_blank"
                  rel="noreferrer"
                >
                  Explore repository
                  <ExternalLink size={12} />
                </a>
              </article>
            ))}
          </div>

          <div className="gh-footer">
            <span>
              <Users size={12} />
              PUBLIC PROFILE DATA
            </span>
            <span>github.com/{USERNAME}</span>
          </div>
        </>
      )}
    </section>
  )
}
