The [covid19bharat.org](covid19bharat.org) runs on the exact same operations (& principles) on how covid19india.org ran. Here are the details

[Scrapers repo](https://github.com/DataKind-BLR/covid19bharat_scrapers) - The part where scraping data from various sources for each state are automated. It includes a command line interface as well as a telegram bot for volunteers to extract data. (More details on this later)

Google Sheets - Once the data is scraped from these sources, these are added in a particular format into our database (which is google sheets). Will share out the link later, but here's a screenshot of how it [looks like this](https://gm1.ggpht.com/uoB8SX3xS4PWJMzF3jNUO2rLqOJdwN3tKnmTdzf2pdHZ1fDmtUaeCte6O4LvWF7cMDLBbVvTAFAOaV8LsOzec82CF9EAesP7hQr75yvOSHqDcBiqVkfc90bEOO2BJpiw6nLazSkotIThlww39HTaSSdLnPd-gZlW4cvDnlWdioZ7cSZAJNCfmWl5SBa34pmZ2gQO_IVYIy6_Jxyx-QoBQYs0VwRF1IQte3r40a_Woz5sT9F3dQWL8RbK7EtX-F84b53ytoj0q2v89uyv4w9QvbJ6G_DpxiHVgq4E8Qgw-6yqXshVFze2Vf4XXm1dlKHPZbMCItzYCpRqKCtEQT6lEJ5Hi4ajae_-Kohkyq5WuHPVfstWxJlTCbuaf1sYsh9wENY25P9xWWuVdb-6WkgTRSSFROhaa8ep7o3j3ApYPgXjRMZ1AVSGl1c3jQhFQ7pDodzvH9D9s9PDbNzJL0XJowEIdtRsVbmKCL8wSzkdoIV7r9W03uNgFasYYVw3qorkkuorIbLIROm4RJkkfdm_-HmR4uU9rmKKd60O2u2zD9cRV_PktvdCi9FC5-vbbz4L5Hi29ZVkjYqo1vGOsOW0fGJEm7aKah1KfQvmpUIMo-v2QFnrZNwxVPPnXDlFRhi3evnKtibYid1YMhA6ZUcIAgjQi48V9HBz8uIumFQsD1mi2fX0mwXm7kEzQ7XWc45kE4w4OYMaCHrE49eSEeKdxpMh4w8OnFab_2uTygaa=s0-l75-ft-l75-ft)

[Data repo](https://github.com/DataKind-BLR/covid19bharat_data) - This database is then compressed and re-structured and is made available as an API in this repository.

[Frontend repo](https://github.com/DataKind-BLR/covid19bharat_frontend) - The API is then consumed by the front-end, which is what you see as a website (this uses reactjs + github pages)

Also a great write up by the [covid19india team](https://blog.covid19india.org/2020/05/27/dataopsworkflow/) about the data operations.