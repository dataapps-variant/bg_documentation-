# View Queries: MS_ad_spend_data
*Generated: 2025-11-29 13:28:00*
---

**Total Views**: 21

# Views

- [View: MS_Ads_final_spend_AT](#ms-ads-final-spend-at)
- [View: MS_Ads_final_spend_CL](#ms-ads-final-spend-cl)
- [View: MS_Ads_final_spend_CN](#ms-ads-final-spend-cn)
- [View: MS_Ads_final_spend_CT](#ms-ads-final-spend-ct)
- [View: MS_Ads_final_spend_EN](#ms-ads-final-spend-en)
- [View: MS_Ads_final_spend_FS](#ms-ads-final-spend-fs)
- [View: MS_Ads_final_spend_IQ](#ms-ads-final-spend-iq)
- [View: MS_Ads_final_spend_JF](#ms-ads-final-spend-jf)
- [View: MS_Ads_final_spend_PD](#ms-ads-final-spend-pd)
- [View: MS_Ads_final_spend_RT](#ms-ads-final-spend-rt)
- [View: MS_Merged_Spend_View](#ms-merged-spend-view)
- [View: MS_campaigns_final_spend_AT](#ms-campaigns-final-spend-at)
- [View: MS_campaigns_final_spend_CL](#ms-campaigns-final-spend-cl)
- [View: MS_campaigns_final_spend_CN](#ms-campaigns-final-spend-cn)
- [View: MS_campaigns_final_spend_CT](#ms-campaigns-final-spend-ct)
- [View: MS_campaigns_final_spend_EN](#ms-campaigns-final-spend-en)
- [View: MS_campaigns_final_spend_FS](#ms-campaigns-final-spend-fs)
- [View: MS_campaigns_final_spend_IQ](#ms-campaigns-final-spend-iq)
- [View: MS_campaigns_final_spend_JF](#ms-campaigns-final-spend-jf)
- [View: MS_campaigns_final_spend_PD](#ms-campaigns-final-spend-pd)
- [View: MS_campaigns_final_spend_RT](#ms-campaigns-final-spend-rt)

## View Name: MS_Ads_final_spend_AT {#ms-ads-final-spend-at}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_AT_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_AT_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'AT') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_CL {#ms-ads-final-spend-cl}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CL_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CL_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'CL') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_CN {#ms-ads-final-spend-cn}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CN_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CN_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'CN') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_CT {#ms-ads-final-spend-ct}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CT_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CT_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'CT') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_EN {#ms-ads-final-spend-en}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_EN_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_EN_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'EN') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_FS {#ms-ads-final-spend-fs}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_FS_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_FS_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'FS') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_IQ {#ms-ads-final-spend-iq}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_IQ_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_IQ_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'IQ') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_JF {#ms-ads-final-spend-jf}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_JF_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_JF_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'JF') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_PD {#ms-ads-final-spend-pd}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_PD_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),
ad_performance_with_countries AS (
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_PD_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  'MS_Ads' as Channel_name,
  apc.Date,
  apc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  COALESCE(fem.`App_name`, 'PD') as App_name,
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  apc.split_spend as Amount,
  'ad stats' as Source
FROM ad_performance_with_countries apc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Ads_final_spend_RT {#ms-ads-final-spend-rt}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  -- Calculate spend ratios per country for each CampaignId and Date
  SELECT 
    Date,
    CampaignId,
    Country,
    -- Sum spend for this country (handles duplicates for same country/campaign/date)
    SUM(Spend) as country_spend,
    -- Calculate total geographic spend for this campaign/date
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    -- Calculate what percentage this country represents
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_RT_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0  -- Automatically excludes zero-spend countries
  GROUP BY Date, CampaignId, Country  -- Handles duplicates by summing them
),
ad_performance_with_countries AS (
  -- Join ad performance with geographic data and split costs proportionally
  SELECT 
    ad.Date,
    ad.AccountId,
    ad.AccountName,
    ad.AccountNumber,
    ad.CampaignId,
    ad.CampaignName,
    ad.CampaignType,
    ad.BaseCampaignId,
    ad.AdGroupId,
    ad.AdId,
    ad.AdType,
    ad.CustomerId,
    ad.CurrencyCode,
    ad.DestinationUrl,
    ad.DisplayUrl,
    ad.FinalAppUrl,
    ad.FinalMobileUrl,
    ad.FinalUrl,
    ad.FinalUrlSuffix,
    -- MODIFIED: Use proportional allocation instead of equal split
    ad.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, 'Unknown') as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_RT_AdPerformanceDailyReport` ad
  LEFT JOIN geographic_country_spend geo
    ON ad.CampaignId = geo.CampaignId 
    AND ad.Date = geo.Date
)
SELECT 
  -- Static channel name
  'MS_Ads' as Channel_name,
  
  -- Date mapping
  apc.Date,
  
  -- Channel type from campaign type
  apc.CampaignType as Channel_type,
  
  -- Channel code lookup
  COALESCE(ccm.Channel_code, 'Unknown') as Channel_code,
  
  -- App name lookup with fallback to 'RT'
  COALESCE(fem.`App_name`, 'RT') as App_name,
  
  -- AFID extraction from FinalUrlSuffix
  CASE 
    WHEN apc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(apc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(apc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          apc.FinalUrlSuffix
      END
    ELSE
      apc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  
  -- Country code lookup
  COALESCE(gcm.`Country Code`, Null) as Country,
  
  -- Proportionally split amount
  apc.split_spend as Amount,
  
  -- Static source
  'ad stats' as Source
FROM ad_performance_with_countries apc
-- Join with channel name code map for channel code lookup
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = apc.CampaignType
-- Join with final URL entity name map for app name lookup
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_finalurl_entityname_map` fem
  ON fem.Final_Url = apc.FinalUrl
-- Join with geocode country code map for country code lookup
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = apc.Country
WHERE apc.Date IS NOT NULL
ORDER BY apc.Date, apc.CampaignId, apc.Country
```

---

## View Name: MS_Merged_Spend_View {#ms-merged-spend-view}
**SQL Query**:
```sql
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_CL`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_JF`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_AT`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_CN`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_CT`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_EN`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_FS`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_IQ`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_PD`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_final_spend_RT`

UNION ALL

-- Union all Campaign Performance views (campaign stats)
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_CL`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_JF`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_AT`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_CN`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_CT`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_EN`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_FS`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_IQ`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_PD`
UNION ALL
SELECT * FROM `variant-finance-data-project.MS_ad_spend_data.MS_campaigns_final_spend_RT`

ORDER BY Date, App_name, Source
```

---

## View Name: MS_campaigns_final_spend_AT {#ms-campaigns-final-spend-at}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_AT_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_AT_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_AT_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'AT' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_CL {#ms-campaigns-final-spend-cl}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CL_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CL_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CL_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'CL' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_CN {#ms-campaigns-final-spend-cn}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CN_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CN_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CN_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'CN' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_CT {#ms-campaigns-final-spend-ct}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CT_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CT_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_CT_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'CT' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_EN {#ms-campaigns-final-spend-en}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_EN_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_EN_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_EN_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'EN' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_FS {#ms-campaigns-final-spend-fs}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_FS_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_FS_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_FS_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'FS' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_IQ {#ms-campaigns-final-spend-iq}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_IQ_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_IQ_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_IQ_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'IQ' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_JF {#ms-campaigns-final-spend-jf}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_JF_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_JF_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_JF_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'JF' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_PD {#ms-campaigns-final-spend-pd}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  SELECT 
    Date,
    CampaignId,
    Country,
    SUM(Spend) as country_spend,
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_PD_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0
  GROUP BY Date, CampaignId, Country
),

campaign_performance_with_countries AS (
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_PD_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_PD_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  'MS_Ads' as Channel_name,
  cpc.Date,
  cpc.CampaignType as Channel_type,
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  'PD' as App_name,
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  COALESCE(gcm.`Country Code`, Null) as Country,
  cpc.split_spend as Amount,
  'campaign stats' as Source
FROM campaign_performance_with_countries cpc
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country
WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

## View Name: MS_campaigns_final_spend_RT {#ms-campaigns-final-spend-rt}
**SQL Query**:
```sql
WITH geographic_country_spend AS (
  -- Calculate spend ratios per country for each CampaignId and Date
  SELECT 
    Date,
    CampaignId,
    Country,
    -- Sum spend for this country (handles duplicates for same country/campaign/date)
    SUM(Spend) as country_spend,
    -- Calculate total geographic spend for this campaign/date
    SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as total_geographic_spend,
    -- Calculate what percentage this country represents
    SUM(Spend) / SUM(SUM(Spend)) OVER (PARTITION BY Date, CampaignId) as spend_ratio
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_RT_GeographicPerformanceDailyReport`
  WHERE Country IS NOT NULL 
    AND Spend > 0  -- Automatically excludes zero-spend countries
  GROUP BY Date, CampaignId, Country  -- Handles duplicates by summing them
),

campaign_performance_with_countries AS (
  -- Join campaign performance with geographic data and split costs proportionally
  -- Only include campaigns NOT in ad performance report
  SELECT 
    cp.Date,
    cp.AccountId,
    cp.AccountName,
    cp.AccountNumber,
    cp.CampaignId,
    cp.CampaignName,
    cp.CampaignType,
    cp.BaseCampaignId,
    cp.CustomerId,
    cp.CurrencyCode,
    cp.FinalUrlSuffix,
    -- MODIFIED: Use proportional allocation instead of equal split
    cp.Spend * COALESCE(geo.spend_ratio, 1) as split_spend,
    COALESCE(geo.Country, Null) as Country
  FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_RT_CampaignPerformanceDailyReport` cp
  LEFT JOIN geographic_country_spend geo
    ON cp.CampaignId = geo.CampaignId 
    AND cp.Date = geo.Date
  WHERE NOT EXISTS (
    -- Exclude campaigns that exist in ad performance report
    SELECT 1 
    FROM `variant-finance-data-project.MS_ad_spend_data.MS_Ads_RT_AdPerformanceDailyReport` ap
    WHERE ap.CampaignId = cp.CampaignId 
    AND ap.Date = cp.Date
  )
)

SELECT 
  -- Static channel name
  'MS_Ads' as Channel_name,
  
  -- Date mapping
  cpc.Date,
  
  -- Channel type from campaign type
  cpc.CampaignType as Channel_type,
  
  -- Channel code lookup
  COALESCE(ccm.Channel_code, Null) as Channel_code,
  
  -- Static app name
  'RT' as App_name,
  
  -- AFID extraction from FinalUrlSuffix
  CASE 
    WHEN cpc.FinalUrlSuffix LIKE '%afid=%' THEN
      CASE 
        WHEN REGEXP_CONTAINS(cpc.FinalUrlSuffix, r'afid=([^&]+)') THEN
          REGEXP_EXTRACT(cpc.FinalUrlSuffix, r'afid=([^&]+)')
        ELSE
          cpc.FinalUrlSuffix
      END
    ELSE
      cpc.FinalUrlSuffix
  END as Final_URL_suffix_AFID,
  
  -- Country code lookup
  COALESCE(gcm.`Country Code`, Null) as Country,
  
  -- Proportionally split amount
  cpc.split_spend as Amount,
  
  -- Static source
  'campaign stats' as Source

FROM campaign_performance_with_countries cpc

-- Join with channel name code map for channel code lookup
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_channel_name_code_map` ccm
  ON ccm.Channel_name = 'MS_Ads' 
  AND ccm.Channel_type = cpc.CampaignType

-- Join with geocode country code map for country code lookup
LEFT JOIN `variant-finance-data-project.Ad_spend_data.Dim_geocode_countrycode_map` gcm
  ON gcm.`Name` = cpc.Country

WHERE cpc.Date IS NOT NULL
ORDER BY cpc.Date, cpc.CampaignId, cpc.Country
```

---

