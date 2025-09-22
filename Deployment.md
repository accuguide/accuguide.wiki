Accuguide is currently deployed on Netlify with the custom domain accuguide.org. Netlify's branch deploy feature is used to serve a beta version of Accuguide at https://beta.accuguide.org. 

Our database is hosted on Supabase. While Accuguide does not utilize most of Supabase's features, we chose it as a free and intuitive option for a hosted Postgres database.

Rather than directly using S3 on AWS, we use object storage from Cloudflare R2, which has S3 compatible APIs. We chose Cloudflare as it is free to start and has a lower cost compared to AWS at scale.