# Notes

A personal knowledge base covering Linux, DevOps, cloud, databases, web development, and AI tooling. Notes are written as quick references and command cheat sheets accumulated since 2019.

## Contents

### Getting started
- [Basics: Git and Linux commands](basics.md)
- [Useful links](usefull-links.md)
- [Git cheatsheet](git.md)
- [Other notes](others.md)

### Linux and shell
- [Linux notes](linux/readme.md)
- [Linux apps installed on Ubuntu](linux/installed_on_ubuntu.md)
- [iptables](linux/iptables.md)
- [Shell scripting basics](shell_script_basics/readme.md)
- [Linux Foundation: intro to cloud computing](linux-foundation-intro-cloud-computing/readme.md)

### Git, GitHub, and CI/CD
- [Git](git/readme.md)
- [GitHub Actions](github-actions/readme.md)
- [Jenkins](jenkins/README.md)

### Containers and orchestration
- [Docker](docker/README.md)
- [Docker: Udemy course notes](docker/course-udemy.md)
- [Docker cheatsheet](docker/docker.md)
- [Kubernetes](kubernetes/readme.md)

### Servers and infrastructure
- [Nginx](nginx/readme.md)
- [Apache](apache/readme.md)
- [Certbot / SSL](certbot/readme.md)
- [Ansible](ansible/README.md)
- [DevOps](DevOps/README.md)

### Cloud
- [AWS](aws/README.md)
- [AWS CLI](aws/aws-cli.md)
- [EC2 setup with httpd and MySQL](aws/ec2_basic_setup_httpd_mysql.md)
- [AWS migration](aws/MIgrationInAWS.md)
- [s3fs](aws/s3fs.md)

### Databases
- [PostgreSQL](PostgreSQL/readme.md)
- [PostgreSQL architecture](PostgreSQL/postgres-architecture.md)
- [MySQL](mysql/README.md)
- [MongoDB](mongoDB/README.md)
- [Redis](redis/README.md)
- [Database concepts](database/readme.md)
- [Database sync](db-sync/readme.md)
- [Metabase](metabase/readme.md)

### Search
- [Elasticsearch](elasticsearch/README.md)
- [Complete Guide to Elasticsearch (course notes)](elasticsearch/complete-guide-to-elasticsearch/README.md)

### Programming
- [JavaScript notes](JS_notes.md)
- [JavaScript snippets](js/index.js)
- [Data structures](DS.md)
- [jQuery](jquery/README.md)
- [React crash course](reactCrashCourse.md)
- [React (Dev Ed crash course)](react_devEd_crashcourse.md)
- [React hooks](React_Hooks.md)
- [React notes](react_notes.md)
- [React Native](react-native/react-native.md)
- [React Navigation](react-native/react-navigation.md)
- [Vue.js crash course](vue_js_crashcourse.md)
- [Express crash course](express_crashCourse.md)
- [PHP / Laravel](php_laravel/README.md)
- [Python 3 basics](python3_basics.md)
- [PM2 cheatsheet](pm2-cheatsheet.md)
- [Design patterns](desing-pattern/readme.md)
- [HackerRank solutions](hackerank/CPP.md)

### AI and LLM
- [LLM R&D prompts](llm-rnd/prompt.md)

## Repository notes

- Large data and media assets (`*.csv`, `*.mp4`) are intentionally excluded from Git. Any local copies are kept on disk but not tracked.
- Some topics include a `readme.md` with additional detail; others are single-file notes.

## Environment variables

Credentials are not stored in this repository. Copy [`.env.example`](https://github.com/mfsiat/notes/blob/master/.env.example) to `.env` locally and fill in the values you need. The `.env` file is git-ignored.

## License

[MIT](LICENSE)
