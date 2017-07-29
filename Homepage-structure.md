Frontend routes of the original site:  

Main page - `/`  

Listing of jobs - `/jobs/` or `/jobs/:filter` or `/jobs/?q=query_string`    
Individual job - `/job/:job_id/slug`  

Apply for a job - `/apply/:job_id`

Join page for creating account - `/join/`  
Login page - `/login?next=`/   

About page = `/about/`  

---
slug - `this-is-a-slugged-address`  

---

## Component structure for the MainPage:
```
<Header>
  <Logo />
  <Navbar />
</Header>
<MainPage>
  <ContentWrapper>
    <Banner />
    <FeaturedItems>
      <ItemCard />
    </FeaturedItems>
    <SelfPromotion />
  </ContentWrapper>
</MainPage>
<Footer />
```

 