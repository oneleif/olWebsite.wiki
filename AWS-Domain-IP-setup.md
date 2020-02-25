# Migrate hosting from hostgator to aws
- Login on your aws console, Click on Route 53; Create Hosted Zone, then select your newly created host title and click "Go to Record Sets", take note of the nameservers;

- Login to your Hostgator account: Then Select your domain, go to Nameservers and click SetNameservers, paste all the four you took from "Go to Record Sets" Route 53;

# Set up elastic ip
https://aws.amazon.com/getting-started/tutorials/get-a-domain/