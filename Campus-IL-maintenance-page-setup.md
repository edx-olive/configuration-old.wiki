# Campus IL maintenance page

This is a simple page, created by OpenCraft, to show for the visitors during maintenance.

## Before using the maintenance page

As this page is not part of the edx-platform or the Campus IL theme, and created on purpose, check the content of the page with Campus.

## Activating the maintenance page

To activate the maintenance page, follow these steps:

* Create an S3 bucket in AWS with the default settings
* On the permissions tab
  * scroll to "Block public access" and click "Edit"
  * clear every checkbox and click save
  * scroll to "Bucket policy" and click "Edit"
  * paste the policy shown below
  * replace `<BUCKET_NAME>` with the name of your bucket
* On the "Objects" tab
  * click "Upload"
  * scroll to "Files and folders" and click "Add files"
  * create an `index.html` file ([example](#example-maintenance-page) given below)
  * click upload
* Create a new CloudFront distribution
  * For CNAMEs, list all the ones required for the maintenance page (ex: courses.campus.gov.il, preview.campus.gov.il, studio.campus.gov.il) separated by a new line
  * For the certificate field find the currently used cert in AWS (for example by checking the CloudFront distribution used for courses.campus.gov.il)
  * Save the CloudFront distribution

At this point, the bucket should be accessible publicly (by navigating to the CloudFront endpoint). The next step is to redirect the Load Balancer traffic to the CloudFront distribution:

* In Route53 find the campus.gov.il zone.
* Find the DNS records you would like to set the maintenance page for.
* Click "edit" on the record, disable "Alias" and set record type to CNAME. Set the CloudFront distribution domain as the value.
* Validate the maintenance page loads when requesting the desired page.
  
### Example bucket policy

``` json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<BUCKET_NAME>/*"
        }
    ]
}
```

### Example maintenance page

``` html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">

        <link rel="icon" href="https://d12rnk2x6j7ek9.cloudfront.net/wp-content/uploads/2018/11/cropped-favicon_32x32-2-32x32.png" sizes="32x32">
        <title>Server maintenance - קמפוס IL</title>

        <!-- Stylesheets -->
        <link href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css" rel="stylesheet">

        <!-- Custom styles -->
        <style>
         html, body {
             color: #ffffff;
             background-color: #333333;
         }
         #heading {
             color: #61A408;
         }
        </style>
    </head>
    <body class="h-screen">
        <header class="bg-white px-16 py-4 mb-32 flex">
            <img class="h-20 mr-8" src="https://d12rnk2x6j7ek9.cloudfront.net/wp-content/uploads/2019/08/לוגו-קמפוס.png" alt="logo campus">
            <img class="h-20 mr-8" src="https://d12rnk2x6j7ek9.cloudfront.net/wp-content/uploads/2021/05/edu_logo-1.png" alt="Ministry of Social Equality, Headquarters for the Digital Israel">
            <img class="h-20 mr-8" src="https://d12rnk2x6j7ek9.cloudfront.net/wp-content/uploads/2021/05/digital_logo-1.png" alt="Ministry of Social Equality, Headquarters for the Digital Israel">
        </header>
        <section class="flex items-center">
            <div class="mx-auto">
                <div class="mb-10" style="direction: ltr;">
                    <h2 id="heading" class="mb-6 font-sans text-3xl font-bold tracking-tight sm:text-4xl sm:leading-none">
                        Server maintenance
                    </h2>
                    <p class="text-base md:text-lg py-2">
                        The learning environment of Campus IL is not active at the moment, due to maintenance work, we will return to activity soon.
                        <br>
                        The Campus IL website is available to you.
                    </p>
                </div>
                <div style="direction: rtl">
                    <h2 id="heading" class="mb-6 font-sans text-3xl font-bold tracking-tight sm:text-4xl sm:leading-none">
                        תחזוקת שרתים
                    </h2>
                    <p class="text-base md:text-lg py-2">
                        סביבת הלמידה של קמפוסIL אינה פעילה כרגע, עקב עבודות תחזוקה, נשוב לפעילות בקרוב.
                        <br>
                        אתר הבית של קמפוסIL זמין עבורכם.
                    </p>
                </div>
            </div>
        </section>
    </body>
</html>
```