-- WARNING: This schema is for context only and is not meant to be run.
-- Table order and constraints may not be valid for execution.

CREATE TABLE public.advisor_profiles (
  advisor_org_id uuid NOT NULL,
  website_url text CHECK (website_url IS NULL OR website_url ~* '^https?://'::text),
  linkedin_url text CHECK (linkedin_url IS NULL OR linkedin_url ~* '^https?://([a-z0-9-]+\.)?linkedin\.com(/|$)'::text),
  bio text CHECK (bio IS NULL OR char_length(TRIM(BOTH FROM bio)) <= 2000),
  expertise_tags ARRAY NOT NULL DEFAULT '{}'::text[] CHECK (COALESCE(array_length(expertise_tags, 1), 0) <= 20),
  years_experience integer CHECK (years_experience IS NULL OR years_experience >= 0 AND years_experience <= 80),
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_by uuid,
  CONSTRAINT advisor_profiles_pkey PRIMARY KEY (advisor_org_id),
  CONSTRAINT advisor_profiles_advisor_org_id_fkey FOREIGN KEY (advisor_org_id) REFERENCES public.organizations(id),
  CONSTRAINT advisor_profiles_updated_by_fkey FOREIGN KEY (updated_by) REFERENCES auth.users(id)
);
CREATE TABLE public.billing_plan_catalog (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  segment USER-DEFINED NOT NULL,
  plan_code text NOT NULL CHECK (plan_code ~ '^[a-z0-9_]+$'::text AND char_length(plan_code) >= 2 AND char_length(plan_code) <= 48),
  display_name text NOT NULL CHECK (char_length(TRIM(BOTH FROM display_name)) >= 2 AND char_length(TRIM(BOTH FROM display_name)) <= 80),
  plan_tier integer NOT NULL CHECK (plan_tier >= 0 AND plan_tier <= 100),
  is_default boolean NOT NULL DEFAULT false,
  is_active boolean NOT NULL DEFAULT true,
  is_public boolean NOT NULL DEFAULT true,
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT billing_plan_catalog_pkey PRIMARY KEY (id)
);
CREATE TABLE public.billing_plan_features (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  plan_id uuid NOT NULL,
  feature_key text NOT NULL CHECK (feature_key ~ '^[a-z0-9_]+$'::text AND char_length(feature_key) >= 2 AND char_length(feature_key) <= 64),
  feature_label text NOT NULL CHECK (char_length(TRIM(BOTH FROM feature_label)) >= 2 AND char_length(TRIM(BOTH FROM feature_label)) <= 120),
  feature_value_text text,
  limit_value integer CHECK (limit_value IS NULL OR limit_value >= 0),
  is_unlimited boolean NOT NULL DEFAULT false,
  sort_order integer NOT NULL DEFAULT 0,
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT billing_plan_features_pkey PRIMARY KEY (id),
  CONSTRAINT billing_plan_features_plan_id_fkey FOREIGN KEY (plan_id) REFERENCES public.billing_plan_catalog(id)
);
CREATE TABLE public.billing_plan_prices (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  plan_id uuid NOT NULL,
  billing_interval USER-DEFINED NOT NULL,
  amount_cents integer NOT NULL CHECK (amount_cents >= 0),
  currency text NOT NULL DEFAULT 'USD'::text CHECK (currency ~ '^[A-Z]{3}$'::text),
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT billing_plan_prices_pkey PRIMARY KEY (id),
  CONSTRAINT billing_plan_prices_plan_id_fkey FOREIGN KEY (plan_id) REFERENCES public.billing_plan_catalog(id)
);
CREATE TABLE public.billing_webhook_events (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  provider text NOT NULL DEFAULT 'stripe'::text CHECK (provider = 'stripe'::text),
  event_id text NOT NULL CHECK (char_length(TRIM(BOTH FROM event_id)) >= 3 AND char_length(TRIM(BOTH FROM event_id)) <= 128),
  event_type text NOT NULL CHECK (char_length(TRIM(BOTH FROM event_type)) >= 3 AND char_length(TRIM(BOTH FROM event_type)) <= 120),
  livemode boolean NOT NULL DEFAULT false,
  payload jsonb NOT NULL DEFAULT '{}'::jsonb,
  processed_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT billing_webhook_events_pkey PRIMARY KEY (id)
);
CREATE TABLE public.capabilities (
  code text NOT NULL,
  description text NOT NULL,
  category text NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT capabilities_pkey PRIMARY KEY (code)
);
CREATE TABLE public.investor_profiles (
  investor_org_id uuid NOT NULL,
  website_url text CHECK (website_url IS NULL OR website_url ~* '^https?://'::text),
  thesis text CHECK (thesis IS NULL OR char_length(TRIM(BOTH FROM thesis)) <= 2000),
  stage_focus ARRAY NOT NULL DEFAULT '{}'::text[] CHECK (COALESCE(array_length(stage_focus, 1), 0) <= 20),
  sector_tags ARRAY NOT NULL DEFAULT '{}'::text[] CHECK (COALESCE(array_length(sector_tags, 1), 0) <= 20),
  check_size_min_usd bigint CHECK (check_size_min_usd IS NULL OR check_size_min_usd >= 0),
  check_size_max_usd bigint CHECK (check_size_max_usd IS NULL OR check_size_max_usd >= 0),
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_by uuid,
  CONSTRAINT investor_profiles_pkey PRIMARY KEY (investor_org_id),
  CONSTRAINT investor_profiles_investor_org_id_fkey FOREIGN KEY (investor_org_id) REFERENCES public.organizations(id),
  CONSTRAINT investor_profiles_updated_by_fkey FOREIGN KEY (updated_by) REFERENCES auth.users(id)
);
CREATE TABLE public.org_capabilities_overrides (
  org_id uuid NOT NULL,
  capability_code text NOT NULL,
  is_enabled boolean NOT NULL,
  source text NOT NULL DEFAULT 'manual'::text CHECK (char_length(TRIM(BOTH FROM source)) >= 2 AND char_length(TRIM(BOTH FROM source)) <= 64),
  expires_at timestamp with time zone,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_capabilities_overrides_pkey PRIMARY KEY (org_id, capability_code),
  CONSTRAINT org_capabilities_overrides_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id),
  CONSTRAINT org_capabilities_overrides_capability_code_fkey FOREIGN KEY (capability_code) REFERENCES public.capabilities(code)
);
CREATE TABLE public.org_feature_usage_counters (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  org_id uuid NOT NULL,
  feature_key text NOT NULL CHECK (feature_key ~ '^[a-z0-9_]+$'::text AND char_length(feature_key) >= 2 AND char_length(feature_key) <= 64),
  period_start date NOT NULL,
  period_end date NOT NULL,
  usage_count bigint NOT NULL DEFAULT 0 CHECK (usage_count >= 0),
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_feature_usage_counters_pkey PRIMARY KEY (id),
  CONSTRAINT org_feature_usage_counters_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id)
);
CREATE TABLE public.org_invites (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  org_id uuid NOT NULL,
  invited_email text NOT NULL CHECK (char_length(TRIM(BOTH FROM invited_email)) > 3),
  member_role USER-DEFINED NOT NULL DEFAULT 'member'::org_member_role,
  status USER-DEFINED NOT NULL DEFAULT 'pending'::org_invite_status,
  invited_by uuid NOT NULL,
  accepted_by uuid,
  token_hash text NOT NULL UNIQUE CHECK (char_length(token_hash) = 64),
  expires_at timestamp with time zone NOT NULL,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  responded_at timestamp with time zone,
  notes text CHECK (notes IS NULL OR char_length(TRIM(BOTH FROM notes)) <= 500),
  CONSTRAINT org_invites_pkey PRIMARY KEY (id),
  CONSTRAINT org_invites_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id),
  CONSTRAINT org_invites_invited_by_fkey FOREIGN KEY (invited_by) REFERENCES auth.users(id),
  CONSTRAINT org_invites_accepted_by_fkey FOREIGN KEY (accepted_by) REFERENCES auth.users(id)
);
CREATE TABLE public.org_members (
  org_id uuid NOT NULL,
  user_id uuid NOT NULL,
  member_role USER-DEFINED NOT NULL DEFAULT 'member'::org_member_role,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  status USER-DEFINED NOT NULL DEFAULT 'active'::org_membership_status,
  invited_by uuid,
  joined_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_members_pkey PRIMARY KEY (org_id, user_id),
  CONSTRAINT org_members_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id),
  CONSTRAINT org_members_user_id_fkey FOREIGN KEY (user_id) REFERENCES auth.users(id),
  CONSTRAINT org_members_invited_by_fkey FOREIGN KEY (invited_by) REFERENCES auth.users(id)
);
CREATE TABLE public.org_status (
  org_id uuid NOT NULL,
  status USER-DEFINED NOT NULL DEFAULT 'active'::org_lifecycle_status,
  updated_by uuid,
  reason text,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_status_pkey PRIMARY KEY (org_id),
  CONSTRAINT org_status_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id),
  CONSTRAINT org_status_updated_by_fkey FOREIGN KEY (updated_by) REFERENCES auth.users(id)
);
CREATE TABLE public.org_subscription_accounts (
  org_id uuid NOT NULL,
  billing_email text CHECK (billing_email IS NULL OR billing_email ~* '^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$'::text),
  provider_customer_ref text CHECK (provider_customer_ref IS NULL OR char_length(TRIM(BOTH FROM provider_customer_ref)) >= 1 AND char_length(TRIM(BOTH FROM provider_customer_ref)) <= 128),
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_subscription_accounts_pkey PRIMARY KEY (org_id),
  CONSTRAINT org_subscription_accounts_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id)
);
CREATE TABLE public.org_subscriptions (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  org_id uuid NOT NULL,
  plan_id uuid NOT NULL,
  status USER-DEFINED NOT NULL DEFAULT 'active'::billing_subscription_status,
  billing_interval USER-DEFINED NOT NULL DEFAULT 'monthly'::billing_interval,
  started_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  current_period_start timestamp with time zone,
  current_period_end timestamp with time zone,
  cancel_at_period_end boolean NOT NULL DEFAULT false,
  canceled_at timestamp with time zone,
  source text NOT NULL DEFAULT 'manual'::text CHECK (char_length(TRIM(BOTH FROM source)) >= 2 AND char_length(TRIM(BOTH FROM source)) <= 64),
  external_subscription_ref text CHECK (external_subscription_ref IS NULL OR char_length(TRIM(BOTH FROM external_subscription_ref)) >= 1 AND char_length(TRIM(BOTH FROM external_subscription_ref)) <= 128),
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_subscriptions_pkey PRIMARY KEY (id),
  CONSTRAINT org_subscriptions_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id),
  CONSTRAINT org_subscriptions_plan_id_fkey FOREIGN KEY (plan_id) REFERENCES public.billing_plan_catalog(id)
);
CREATE TABLE public.org_verifications (
  org_id uuid NOT NULL,
  status USER-DEFINED NOT NULL DEFAULT 'unverified'::org_verification_status,
  reviewed_by uuid,
  reviewed_at timestamp with time zone,
  notes text,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT org_verifications_pkey PRIMARY KEY (org_id),
  CONSTRAINT org_verifications_org_id_fkey FOREIGN KEY (org_id) REFERENCES public.organizations(id),
  CONSTRAINT org_verifications_reviewed_by_fkey FOREIGN KEY (reviewed_by) REFERENCES auth.users(id)
);
CREATE TABLE public.organizations (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  type USER-DEFINED NOT NULL,
  name text NOT NULL CHECK (char_length(TRIM(BOTH FROM name)) > 1),
  location text CHECK (location IS NULL OR char_length(TRIM(BOTH FROM location)) >= 2 AND char_length(TRIM(BOTH FROM location)) <= 120),
  industry_tags ARRAY NOT NULL DEFAULT '{}'::text[] CHECK (COALESCE(array_length(industry_tags, 1), 0) <= 20),
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  logo_url text CHECK (logo_url IS NULL OR logo_url ~* '^https?://'::text),
  CONSTRAINT organizations_pkey PRIMARY KEY (id)
);
CREATE TABLE public.plan_capabilities (
  plan_id uuid NOT NULL,
  capability_code text NOT NULL,
  is_enabled boolean NOT NULL DEFAULT true,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT plan_capabilities_pkey PRIMARY KEY (plan_id, capability_code),
  CONSTRAINT plan_capabilities_plan_id_fkey FOREIGN KEY (plan_id) REFERENCES public.billing_plan_catalog(id),
  CONSTRAINT plan_capabilities_capability_code_fkey FOREIGN KEY (capability_code) REFERENCES public.capabilities(code)
);
CREATE TABLE public.profiles (
  id uuid NOT NULL,
  full_name text CHECK (full_name IS NULL OR char_length(TRIM(BOTH FROM full_name)) >= 2 AND char_length(TRIM(BOTH FROM full_name)) <= 120),
  location text CHECK (location IS NULL OR char_length(TRIM(BOTH FROM location)) >= 2 AND char_length(TRIM(BOTH FROM location)) <= 120),
  bio text CHECK (bio IS NULL OR char_length(TRIM(BOTH FROM bio)) <= 500),
  avatar_url text CHECK (avatar_url IS NULL OR avatar_url ~* '^https?://'::text),
  created_at timestamp with time zone DEFAULT now(),
  updated_at timestamp with time zone DEFAULT now(),
  phone text CHECK (phone IS NULL OR phone ~ '^\+[1-9][0-9]{7,14}$'::text),
  headline text CHECK (headline IS NULL OR char_length(TRIM(BOTH FROM headline)) <= 120),
  website_url text CHECK (website_url IS NULL OR website_url ~* '^https?://'::text),
  linkedin_url text CHECK (linkedin_url IS NULL OR linkedin_url ~* '^https?://([a-z0-9-]+\.)?linkedin\.com(/|$)'::text),
  timezone_name text CHECK (timezone_name IS NULL OR char_length(TRIM(BOTH FROM timezone_name)) >= 3 AND char_length(TRIM(BOTH FROM timezone_name)) <= 80),
  preferred_contact_method text CHECK (preferred_contact_method IS NULL OR (preferred_contact_method = ANY (ARRAY['email'::text, 'phone'::text, 'linkedin'::text]))),
  CONSTRAINT profiles_pkey PRIMARY KEY (id),
  CONSTRAINT profiles_id_fkey FOREIGN KEY (id) REFERENCES auth.users(id)
);
CREATE TABLE public.startup_data_room_documents (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  startup_org_id uuid NOT NULL,
  document_type USER-DEFINED NOT NULL,
  title text NOT NULL CHECK (char_length(TRIM(BOTH FROM title)) >= 2 AND char_length(TRIM(BOTH FROM title)) <= 160),
  file_url text CHECK (file_url IS NULL OR file_url ~* '^https?://'::text),
  file_name text CHECK (file_name IS NULL OR char_length(TRIM(BOTH FROM file_name)) >= 1 AND char_length(TRIM(BOTH FROM file_name)) <= 255),
  file_size_bytes bigint CHECK (file_size_bytes IS NULL OR file_size_bytes >= 0),
  content_type text CHECK (content_type IS NULL OR char_length(TRIM(BOTH FROM content_type)) >= 3 AND char_length(TRIM(BOTH FROM content_type)) <= 120),
  summary text CHECK (summary IS NULL OR char_length(TRIM(BOTH FROM summary)) <= 2000),
  uploaded_by uuid,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  storage_bucket text CHECK (storage_bucket IS NULL OR char_length(TRIM(BOTH FROM storage_bucket)) >= 3 AND char_length(TRIM(BOTH FROM storage_bucket)) <= 120),
  storage_object_path text CHECK (storage_object_path IS NULL OR char_length(TRIM(BOTH FROM storage_object_path)) >= 1 AND char_length(TRIM(BOTH FROM storage_object_path)) <= 1024),
  CONSTRAINT startup_data_room_documents_pkey PRIMARY KEY (id),
  CONSTRAINT startup_data_room_documents_startup_org_id_fkey FOREIGN KEY (startup_org_id) REFERENCES public.organizations(id),
  CONSTRAINT startup_data_room_documents_uploaded_by_fkey FOREIGN KEY (uploaded_by) REFERENCES auth.users(id)
);
CREATE TABLE public.startup_posts (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  startup_org_id uuid NOT NULL UNIQUE,
  title text NOT NULL CHECK (char_length(TRIM(BOTH FROM title)) >= 3 AND char_length(TRIM(BOTH FROM title)) <= 120),
  summary text NOT NULL CHECK (char_length(TRIM(BOTH FROM summary)) >= 20 AND char_length(TRIM(BOTH FROM summary)) <= 1000),
  stage text CHECK (stage IS NULL OR char_length(TRIM(BOTH FROM stage)) <= 120),
  location text CHECK (location IS NULL OR char_length(TRIM(BOTH FROM location)) <= 120),
  industry_tags ARRAY NOT NULL DEFAULT '{}'::text[] CHECK (COALESCE(array_length(industry_tags, 1), 0) <= 20),
  status USER-DEFINED NOT NULL DEFAULT 'draft'::startup_post_status,
  published_at timestamp with time zone,
  created_by uuid,
  updated_by uuid,
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  CONSTRAINT startup_posts_pkey PRIMARY KEY (id),
  CONSTRAINT startup_posts_startup_org_id_fkey FOREIGN KEY (startup_org_id) REFERENCES public.organizations(id),
  CONSTRAINT startup_posts_created_by_fkey FOREIGN KEY (created_by) REFERENCES auth.users(id),
  CONSTRAINT startup_posts_updated_by_fkey FOREIGN KEY (updated_by) REFERENCES auth.users(id)
);
CREATE TABLE public.startup_profiles (
  startup_org_id uuid NOT NULL,
  website_url text CHECK (website_url IS NULL OR website_url ~* '^https?://'::text),
  team_overview text CHECK (team_overview IS NULL OR char_length(TRIM(BOTH FROM team_overview)) <= 2000),
  created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
  updated_by uuid,
  company_stage text CHECK (company_stage IS NULL OR char_length(TRIM(BOTH FROM company_stage)) >= 2 AND char_length(TRIM(BOTH FROM company_stage)) <= 120),
  founding_year integer CHECK (founding_year IS NULL OR founding_year >= 1900 AND founding_year <= 2100),
  team_size integer CHECK (team_size IS NULL OR team_size >= 1),
  target_market text CHECK (target_market IS NULL OR char_length(TRIM(BOTH FROM target_market)) <= 1000),
  business_model text CHECK (business_model IS NULL OR char_length(TRIM(BOTH FROM business_model)) <= 1000),
  traction_summary text CHECK (traction_summary IS NULL OR char_length(TRIM(BOTH FROM traction_summary)) <= 2000),
  financial_summary text CHECK (financial_summary IS NULL OR char_length(TRIM(BOTH FROM financial_summary)) <= 2000),
  legal_summary text CHECK (legal_summary IS NULL OR char_length(TRIM(BOTH FROM legal_summary)) <= 2000),
  CONSTRAINT startup_profiles_pkey PRIMARY KEY (startup_org_id),
  CONSTRAINT startup_profiles_startup_org_id_fkey FOREIGN KEY (startup_org_id) REFERENCES public.organizations(id),
  CONSTRAINT startup_profiles_updated_by_fkey FOREIGN KEY (updated_by) REFERENCES auth.users(id)
);