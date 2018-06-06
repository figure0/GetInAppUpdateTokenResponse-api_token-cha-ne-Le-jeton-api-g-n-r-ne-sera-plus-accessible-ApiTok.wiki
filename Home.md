
GetInAppUpdateTokenResponse{
api_token *	chaîne
Le jeton api généré ne sera plus accessible
}
ApiTokensCreateResponse{
id *	chaîne
L'identifiant unique (UUID) du jeton api

api_token *	chaîne
Le jeton api généré ne sera plus accessible
la description	chaîne
La description du jeton
portée	[
La portée de ce jeton.
chaîne
Enum:
[ tout, spectateur ]
]
created_at *	chaîne
Le temps de création
}
ApiTokensCreateRequest{
la description	chaîne
La description du jeton
portée	[
La portée de ce jeton.
chaîne
Enum:
[ tout, spectateur ]
]
}
ApiTokensGetResponse{
id *	chaîne
L'identifiant unique (UUID) du jeton api

la description	chaîne
La description du jeton
portée	[
La portée de ce jeton.
chaîne
Enum:
[ tout, spectateur ]
]
created_at *	chaîne
Le temps de création
}
Statut{
statut *	chaîne
}
Échec{
message *	chaîne
}
ErrorResponse{
erreur *	ErrorDetails{
code *	chaîne
Enum:
Tableau [ 7 ]
message *	chaîne
}
}
Détails de l'erreur{
code *	chaîne
Enum:
[ BadRequest, Conflict, NotAcceptable, NotFound, InternalServerError, Non autorisé, TooManyRequests ]
message *	chaîne
}
SuccessResponse{
message *	chaîne
}
AADTenantAddRequest{
user_id *	chaîne
L'utilisateur souhaitant ajouter ce locataire à l'organisation doit être un administrateur de l'organisation

aad_tenant_id *	chaîne
L'ID du locataire AAD
display_name *	chaîne
Le nom du locataire AAD
}
AADTenantResponse{
aad_tenant_id *	chaîne
L'ID du locataire AAD
display_name *	chaîne
Le nom du locataire AAD
}
ApiTokensPostRequest{
la description	chaîne
La description du jeton
encrypted_token	chaîne
Une valeur cryptée du jeton.
portée	[
La portée de ce jeton. Un tableau de rôles pris en charge
chaîne
Enum:
Array [ 3 ]
]
token_hash	chaîne
La valeur hachée du jeton api
token_type	chaîne
Le type de jeton. public: géré par l'utilisateur; in_app_update: jeton spécial pour le scénario de mise à jour dans l'application; buid: dédié à l'utilisation de CI pour l'instant; session: pour la gestion de session CLI; tester_app: utilisé pour tester l'application mobile; la valeur par défaut est "public". "

Enum:
[ public, in_app_update, build, session, tester_app ]
}
AppPatchRequest{
la description	chaîne
Un court texte décrivant l'application
Afficher un nom	chaîne
Le nom d'affichage de l'application
prénom	chaîne
Le nom de l'application utilisée dans les URL
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

}
AppRepoPatchRequest{
repo_url	chaîne
L'URL absolue du référentiel
}
AppRepoPostRequest{
repo_url *	chaîne
L'URL absolue du référentiel
repo_provider	chaîne
Le fournisseur du référentiel
Enum:
[ github, bitbucket, vsts ]
user_id *	chaîne
L'ID unique (UUID) de l'utilisateur qui a configuré le référentiel

installation_id	chaîne
ID d'installation du fournisseur
repo_id	chaîne
Identifiant du référentiel du fournisseur
}
AppRequest{
la description	chaîne
Un court texte décrivant l'application
display_name *	chaîne
Le nom descriptif de l'application. Cela peut contenir tous les caractères
prénom	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows ]
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, React-Native, Xamarin ]
}
AppAddRequest{
nom *	chaîne
Le nom de l'application à ajouter à l'équipe
}
AzureSubscriptionAddRequest{
subscription_id *	chaîne
L'identifiant d'abonnement Azur
locataire *	chaîne
L'ID de locataire de l'abonnement Azur appartient à
nom_abonnement *	chaîne
Le nom de l'abonnement azur
is_billing	booléen
Si l'abonnement est utilisé pour la facturation
}
AzureSubscriptionUpdateBillableRequest{
is_billable *	booléen
Statut facturable de l'abonnement
}
AzureSubscriptionPatchRequest{
is_billing *	booléen
Si l'abonnement est utilisé pour la facturation
}
AzureSubscriptionAddToAppRequest{
subscription_id *	chaîne
L'identifiant d'abonnement Azur
}
DistributionGroupPatchRequest{
prénom	chaîne
Le nom du groupe de distribution
is_public	booléen
Si le groupe de distribution est public
}
DistributionGroupRequest{
nom *	chaîne
Le nom du groupe de distribution
}
DistributionGroupUserRequest{
user_emails	[
La liste des emails des utilisateurs
chaîne ]
}
EmailVerificationRequest{
jeton *	chaîne
Le jeton de vérification qui a été envoyé à l'utilisateur
}
Chaîne ExternalRepositoryProvider
Fournisseurs externes pris en charge des référentiels de contrôle de source
Enum:
[ github ]
ExternalUserRequest{
app_invitation	chaîne
Le jeton de l'invitation à l'application qui a conduit à l'inscription
tester_invitation	chaîne
Le jeton de l'invitation au test qui a conduit à l'inscription
organisation_invitation	chaîne
Le jeton de l'invitation de l'organisation qui a conduit à l'inscription
avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
prénom	chaîne
Le nom unique utilisé pour identifier l'utilisateur. Si aucune valeur explicite n'est donnée, une valeur par défaut sera générée automatiquement à partir de la display_namevaleur

}
FeaturePatchRequest{
la description	chaîne
Le nom convivial de la fonctionnalité
Afficher un nom	chaîne
Le nom complet (amical) de la fonctionnalité.

Etat	entier
L'état de la fonctionnalité
}
FeatureCreateRequest{
nom *	chaîne
Le nom unique de la fonctionnalité
display_name *	chaîne
Le nom complet (amical) de la fonctionnalité.

Etat	entier
L'état de la fonctionnalité
la description	chaîne
Le nom convivial de la fonctionnalité
}
GrantAdminRoleRequest{
admin_role *	chaîne
Le nouveau admin_role

Enum:
[ superAdmin, admin, devOps, customerSupport, notAdmin ]
}
InternalBulkAppResponse{
nom de l'application	chaîne
Le nom de l'application
owner_display_name	chaîne
Le nom d'affichage du propriétaire
}
InternalUserRequest{
app_invitation	chaîne
Le jeton de l'invitation à l'application qui a conduit à l'inscription
tester_invitation	chaîne
Le jeton de l'invitation au test qui a conduit à l'inscription
organisation_invitation	chaîne
Le jeton de l'invitation de l'organisation qui a conduit à l'inscription
avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
mot de passe *	chaîne
Le mot de passe de l'utilisateur Doit contenir au moins 8 caractères et contenir au moins une lettre minuscule et une majuscule.

}
OrganisationPatchRequest{
Afficher un nom	chaîne
Le nom complet (amical) de l'organisation.

prénom	chaîne
Le nom de l'organisation utilisée dans les URL
}
Demande d'organisation{
Afficher un nom	chaîne
Le nom d'affichage de l'organisation
prénom	chaîne
Le nom de l'organisation utilisée dans les URL
}
OrganisationUserPatchRequest{
rôle	chaîne
Le rôle de l'utilisateur dans l'organisation

Enum:
[ admin, collaborateur ]
}
PasswordUpdateRequest{
new_password *	chaîne
Le nouveau mot de passe qui sera défini pour l'utilisateur. Doit contenir au moins 8 caractères et contenir au moins une lettre minuscule et une majuscule.

ancien mot de passe	chaîne
L'ancien mot de passe, si nécessaire.

}
PostRepositoryProviderMappingRequest{
external_account_id *	chaîne
Identifiant de l'utilisateur dans le service fournisseur externe
fournisseur *	Chaîne ExternalRepositoryProvider
Fournisseurs externes pris en charge des référentiels de contrôle de source
Enum:
[ github ]
account_id *	chaîne
Identifiant du compte App Center à associer à ce fournisseur et identifiant externe
}
GetOrCreateRepositoryProviderMappingRequest{
external_account_name	chaîne
Le nom du compte donné par le fournisseur externe. Si fourni, créez une organisation et le mappage. Sinon, créez un mappage avec l'utilisateur.

}
ResendVerificationRequest{
nom *	chaîne
L'email ou le nom de l'utilisateur à renvoyer la vérification
}
ResetPasswordUsingTokenRequest{
new_password *	chaîne
Le nouveau mot de passe Doit contenir au moins 8 caractères et contenir au moins une lettre minuscule et une majuscule.

jeton *	chaîne
Le jeton de réinitialisation du mot de passe qui a été envoyé à l'utilisateur
}
UserAppPermissionsUpdateRequest{
autorisations *	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur ]
]
}
UserInvitationPermissionsUpdateRequest{
autorisations *	[
Les autorisations que l'utilisateur a pour l'application dans l'invitation
chaîne
Enum:
[ manager, développeur, spectateur ]
]
}
UserEmailRequest{
user_email *	chaîne
L'adresse e-mail de l'utilisateur

}
UserNameUpdateRequest{
prénom	chaîne
Le nouveau nom unique utilisé pour identifier.

}
UserUpdateRequest{
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
}
UserUpdateRequestInternal{
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
prénom	chaîne
Le nouveau nom unique utilisé pour identifier.

next_nps_survey_date	chaîne
La date dans le futur où l'utilisateur devrait être vérifié à nouveau pour l'éligibilité NPS
email	chaîne
L'adresse e-mail de cet utilisateur
}
UserSettingRequest{
valeur *	chaîne
La valeur de réglage
}
AccountResponse{
id *	chaîne
L'identifiant unique interne (UUID) du compte.

display_name *	chaîne
Le nom d'affichage du compte
nom *	chaîne
Le nom de limace du compte
email	chaîne
L'adresse e-mail du compte Pour l'organisation, cette valeur peut être vide.

origine *	chaîne
L'origine de création de ce compte
Enum:
[ appcenter, hockeyapp ]
type *	chaîne
Le type de ce compte
Enum:
[ utilisateur, org ]
}
ApiTokenDeleteResponse{
id *	chaîne
L'identifiant unique (UUID) du jeton api

token_hash *	chaîne
La valeur hachée du jeton api
}
ApiTokenGetUserResponse{
token_id *	chaîne
ID unique du jeton (UUID)

token_scope *	[
La portée du jeton. Une liste de rôles autorisés.

chaîne
Enum:
[ tous, in_app_update, viewer ]
]
user_email *	chaîne
L'email de l'utilisateur
user_id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

user_origin *	chaîne
L'origine de création de l'utilisateur qui a créé ce jeton api
Enum:
[ appcenter, hockeyapp, codepush ]
}
ApiTokenResponse{
id *	chaîne
L'identifiant unique (UUID) du jeton api

created_at *	chaîne
Le temps de création
portée	[
La portée du jeton. Une liste de rôles autorisés.

chaîne
Enum:
[ tous, in_app_update, viewer ]
]
encrypted_token	{
la description:	
La valeur cryptée d'un jeton. Cette valeur ne sera renvoyée que pour le jeton de type in_app_update.

}
la description	chaîne
La description du jeton
}
AppGroupResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

group_id *	chaîne
L'ID unique (UUID) du groupe auquel appartient l'application

Afficher un nom	chaîne
Le nom d'affichage de l'application
nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
}
AppInvitationDetailResponse{
id *	chaîne
L'identifiant unique (UUID) de l'invitation

application *	AppResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
Tableau [ 7 ]
propriétaire *	propriétaire{ ... }
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
azure_subscription	AzureSubscriptionResponse{ ... }
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
origine *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
créé à	chaîne
La date de création de cette application
updated_at	chaîne
La dernière date de mise à jour de cette application
member_permissions	[
Les autorisations de l'utilisateur appelant
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
}
email *	chaîne
L'adresse e-mail de l'utilisateur invité
invite_type *	chaîne
Le type d'invitation
Enum:
[ développeur, testeur ]
invite_by *	UserProfileResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
}
is_existing_user *	booléen
Indique si l'utilisateur invité existe déjà
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
Array [ 4 ]
]
}
AppRepoResponse{
id *	chaîne
L'identifiant unique (UUID) de l'intégration du référentiel

app_id *	chaîne
L'ID unique (UUID) de l'application à laquelle cette intégration de référentiel appartient

repo_url *	chaîne
L'URL absolue du référentiel
repo_provider	chaîne
Le fournisseur du référentiel
Enum:
[ github, bitbucket, vsts ]
user_id *	chaîne
L'ID unique (UUID) de l'utilisateur qui a configuré le référentiel

installation_id	chaîne
ID d'installation du fournisseur
repo_id	chaîne
Identifiant du référentiel du fournisseur
}
BasicAppResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
propriétaire *	propriétaire{
la description:	
Les informations sur le propriétaire de l'application

id *	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
display_name *	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
}
AppResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
Tableau [ 7 ]
propriétaire *	propriétaire{ ... }
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
azure_subscription	AzureSubscriptionResponse{ ... }
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
origine *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
créé à	chaîne
La date de création de cette application
updated_at	chaîne
La dernière date de mise à jour de cette application
member_permissions	[
Les autorisations de l'utilisateur appelant
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
}
TesterAppResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
propriétaire *	propriétaire{
la description:	
Les informations sur le propriétaire de l'application

id *	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
display_name *	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
}
AppResponseInternal{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
propriétaire *	propriétaire{
la description:	
Les informations sur le propriétaire de l'application

id *	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
display_name *	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
azure_subscription	AzureSubscriptionResponse{
subscription_id *	chaîne
L'identifiant d'abonnement Azur
locataire *	chaîne
L'ID de locataire de l'abonnement Azur appartient à
nom_abonnement *	chaîne
Le nom de l'abonnement azur
is_billing	booléen
Si l'abonnement est utilisé pour la facturation
is_billable	booléen
Si l'abonnement peut être utilisé pour la facturation
}
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
origine *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
créé à	chaîne
La date de création de cette application
updated_at	chaîne
La dernière date de mise à jour de cette application
member_permissions	[
Les autorisations de l'utilisateur appelant
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
feature_flags	[
Les indicateurs de fonctionnalité activés pour cette application
chaîne ]
référentiels	[
Les référentiels associés à cette application
{ ... } ]
}
AppUserPermissionResponse{
app_id *	chaîne
L'identifiant unique (UUID) de l'application

autorisations *	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
Array [ 4 ]
]
user_email *	chaîne
L'email de l'utilisateur
user_id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

app_origin *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
}
AppWithTeamPermissionsResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
propriétaire *	propriétaire{
la description:	
Les informations sur le propriétaire de l'application

id *	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
display_name *	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
azure_subscription	AzureSubscriptionResponse{
subscription_id *	chaîne
L'identifiant d'abonnement Azur
locataire *	chaîne
L'ID de locataire de l'abonnement Azur appartient à
nom_abonnement *	chaîne
Le nom de l'abonnement azur
is_billing	booléen
Si l'abonnement est utilisé pour la facturation
is_billable	booléen
Si l'abonnement peut être utilisé pour la facturation
}
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
origine *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
créé à	chaîne
La date de création de cette application
updated_at	chaîne
La dernière date de mise à jour de cette application
member_permissions	[
Les autorisations de l'utilisateur appelant
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
team_permissions	[
Les autorisations de l'équipe pour l'application
chaîne
Enum:
[ manager, développeur, spectateur ]
]
}
OrgUserPermissionResponse{
orgId *	chaîne
L'identifiant unique (UUID) de l'organisation

userRole *	chaîne
Le rôle de l'utilisateur pour l'organisation
Enum:
[ admin, collaborateur ]
}
AzureSubscriptionResponse{
subscription_id *	chaîne
L'identifiant d'abonnement Azur
locataire *	chaîne
L'ID de locataire de l'abonnement Azur appartient à
nom_abonnement *	chaîne
Le nom de l'abonnement azur
is_billing	booléen
Si l'abonnement est utilisé pour la facturation
is_billable	booléen
Si l'abonnement peut être utilisé pour la facturation
}
DistributionGroupResponse{
id *	chaîne
L'identifiant unique du groupe de distribution
nom *	chaîne
Le nom du groupe de distribution utilisé dans les URL
origine *	chaîne
L'origine de création de ce groupe de distribution
Enum:
[ appcenter, hockeyapp ]
is_public *	booléen
Si le groupe de distribution est public
}
DistributionGroupDetailsResponse{
id *	chaîne
L'identifiant unique du groupe de distribution
nom *	chaîne
Le nom du groupe de distribution utilisé dans les URL
origine *	chaîne
L'origine de création de ce groupe de distribution
Enum:
[ appcenter, hockeyapp ]
is_public *	booléen
Si le groupe de distribution est public
total_apps_count *	nombre
Le nombre d'applications associées à ce groupe de distribution
total_user_count *	nombre
Le nombre d'utilisateurs dans le groupe de distribution
notify_user_count *	nombre
Nombre d'utilisateurs non en attente dans le groupe de distribution qui seront avertis par les nouvelles versions

utilisateurs *	[
Les utilisateurs du groupe de distribution
DistributionGroupUserGetResponse{
identifiant	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
invite_pending	booléen
Si le a accepté l'invitation. Disponible lorsqu'une invitation est en attente et que la valeur sera "true".

prénom	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
} ]
}
OrgDistributionGroupDetailsResponse{
id *	chaîne
L'identifiant unique du groupe de distribution
nom *	chaîne
Le nom du groupe de distribution utilisé dans les URL
origine *	chaîne
L'origine de création de ce groupe de distribution
Enum:
[ appcenter, hockeyapp ]
is_public *	booléen
Si le groupe de distribution est public
total_apps_count *	nombre
Le nombre d'applications associées à ce groupe de distribution
total_users_count *	nombre
Le nombre d'utilisateurs dans le groupe de distribution
apps *	[
Les applications associées au groupe de distribution
AppResponse{ ... } ]
}
DistributionGroupUserDeleteResponse{
code	chaîne
Le code du résultat
message	entier
Le message du résultat
statut *	entier
Le code d'état du résultat
user_email	chaîne
L'email de l'utilisateur
}
DistributionGroupUserGetResponse{
identifiant	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
invite_pending	booléen
Si le a accepté l'invitation. Disponible lorsqu'une invitation est en attente et que la valeur sera "true".

prénom	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
}
DistributionGroupUserPostResponse{
code	chaîne
Le code du résultat
invite_pending	booléen
Si le a accepté l'invitation. Disponible lorsqu'une invitation est en attente et que la valeur sera "true".

message	entier
Le message du résultat
statut *	entier
Le code d'état du résultat
user_email	chaîne
L'email de l'utilisateur
}
DistributionGroupWithUsersResponse{
id *	chaîne
L'identifiant unique du groupe de distribution
nom *	chaîne
Le nom du groupe de distribution utilisé dans les URL
total_user_count *	nombre
Le nombre d'utilisateurs dans le groupe de distribution
notify_user_count *	nombre
Nombre d'utilisateurs non en attente dans le groupe de distribution qui seront avertis par les nouvelles versions

is_public	booléen
Si le groupe de distribution est public
utilisateurs *	[
Les utilisateurs du groupe de distribution
DistributionGroupUserGetResponse{ ... } ]
}
FeatureFlagsResponse{
feature_flags *	[ chaîne ]
}
FeatureResponse{
la description	chaîne
La description de la fonctionnalité
display_name *	chaîne
Le nom convivial de la fonctionnalité
nom *	chaîne
Le nom unique de la fonctionnalité
état *	entier
L'état (désactivé, activé, désactivé) de la fonctionnalité

}
InternalUserSignupResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
external_provider	chaîne
Le nom du fournisseur d'authentification externe
external_user_id	chaîne
L'ID utilisateur donné par le fournisseur externe
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
statut	chaîne
L'état actuel de l'enregistrement de l'utilisateur après l'inscription
Enum:
[ Complet, NeedsVerification ]
}
InvitationDetailResponse{
invitation_id *	chaîne
L'identifiant de l'invitation
invite_by *	UserProfileResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
}
organisation	OrganizationResponse{
id *	chaîne
L'ID unique interne (UUID) de l'organisation.

display_name *	chaîne
Le nom d'affichage de l'organisation
nom *	chaîne
Le nom de limace de l'organisation
origine *	chaîne
L'origine de création de cette organisation
Enum:
[ appcenter, hockeyapp ]
created_at *	chaîne
La date de création de cette organisation
updated_at *	chaîne
La date à laquelle l'organisation a été mise à jour pour la dernière fois
}
application	AppResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
propriétaire *	propriétaire{ ... }
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
azure_subscription	AzureSubscriptionResponse{ ... }
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
origine *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
créé à	chaîne
La date de création de cette application
updated_at	chaîne
La dernière date de mise à jour de cette application
member_permissions	[
Les autorisations de l'utilisateur appelant
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
}
}
GDPRInvitationDetailResponse{
invitation_id *	chaîne
L'identifiant de l'invitation
organisation	OrganizationResponse{
id *	chaîne
L'ID unique interne (UUID) de l'organisation.

display_name *	chaîne
Le nom d'affichage de l'organisation
nom *	chaîne
Le nom de limace de l'organisation
origine *	chaîne
L'origine de création de cette organisation
Enum:
[ appcenter, hockeyapp ]
created_at *	chaîne
La date de création de cette organisation
updated_at *	chaîne
La date à laquelle l'organisation a été mise à jour pour la dernière fois
}
application	AppResponse{
id *	chaîne
L'identifiant unique (UUID) de l'application

la description	chaîne
La description de l'application
display_name *	chaîne
Le nom d'affichage de l'application
icon_url	chaîne
La représentation sous forme de chaîne de l'URL pointant vers l'icône de l'application

nom *	chaîne
Le nom de l'application utilisée dans les URL
os *	chaîne
L'OS sur lequel l'application sera exécutée
Enum:
[ Android, iOS, macOS, Tizen, tvOS, Windows, Personnalisé ]
propriétaire *	propriétaire{
la description:	
Les informations sur le propriétaire de l'application

id *	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
display_name *	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
app_secret *	chaîne
Une clé unique et secrète utilisée pour identifier l'application en communication avec le point de terminaison d'ingestion pour les rapports d'erreur et les analyses.
azure_subscription	AzureSubscriptionResponse{ ... }
plateforme *	chaîne
La plate-forme de l'application
Enum:
[ Java, Objective-C-Swift, UWP, Cordoue, Réact-Native, Unity, Xamarin, Inconnu ]
origine *	chaîne
L'origine de la création de cette application
Enum:
[ appcenter, hockeyapp, codepush ]
créé à	chaîne
La date de création de cette application
updated_at	chaîne
La dernière date de mise à jour de cette application
member_permissions	[
Les autorisations de l'utilisateur appelant
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
}
}
OrgNameAvailabilityResponse{
disponible *	booléen
Le statut de disponibilité du nom d'organisation demandé
nom *	chaîne
Le nom d'organisation généré
}
OrganisationInvitationDetailResponse{
id *	chaîne
L'identifiant unique (UUID) de l'invitation

organisation *	OrganizationResponse{
id *	chaîne
L'ID unique interne (UUID) de l'organisation.

display_name *	chaîne
Le nom d'affichage de l'organisation
nom *	chaîne
Le nom de limace de l'organisation
origine *	chaîne
L'origine de création de cette organisation
Enum:
[ appcenter, hockeyapp ]
created_at *	chaîne
La date de création de cette organisation
updated_at *	chaîne
La date à laquelle l'organisation a été mise à jour pour la dernière fois
}
email *	chaîne
L'adresse e-mail de l'utilisateur invité
invite_by *	UserProfileResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
}
is_existing_user *	booléen
Indique si l'utilisateur invité existe déjà
rôle	chaîne
Le rôle attribué à l'utilisateur invité
}
OrganisationInvitationSimpleDetailResponse{
id *	chaîne
L'identifiant unique (UUID) de l'invitation

email *	chaîne
L'adresse e-mail de l'utilisateur invité
rôle *	{
la description:	
Le rôle attribué à l'utilisateur invité
}
}
OrganisationResponse{
id *	chaîne
L'ID unique interne (UUID) de l'organisation.

display_name *	chaîne
Le nom d'affichage de l'organisation
nom *	chaîne
Le nom de limace de l'organisation
origine *	chaîne
L'origine de création de cette organisation
Enum:
[ appcenter, hockeyapp ]
created_at *	chaîne
La date de création de cette organisation
updated_at *	chaîne
La date à laquelle l'organisation a été mise à jour pour la dernière fois
}
OrganisationResponseInternal{
id *	chaîne
L'ID unique interne (UUID) de l'organisation.

display_name *	chaîne
Le nom d'affichage de l'organisation
nom *	chaîne
Le nom de limace de l'organisation
origine *	chaîne
L'origine de création de cette organisation
Enum:
[ appcenter, hockeyapp ]
created_at *	chaîne
La date de création de cette organisation
updated_at *	chaîne
La date à laquelle l'organisation a été mise à jour pour la dernière fois
feature_flags	[
Les indicateurs de fonctionnalité activés pour cette organisation
chaîne ]
}
OrganisationResponseManagement{
id *	chaîne
L'ID unique interne (UUID) de l'organisation.

display_name *	chaîne
Le nom d'affichage de l'organisation
nom *	chaîne
Le nom de limace de l'organisation
origine *	chaîne
L'origine de création de cette organisation
Enum:
[ appcenter, hockeyapp ]
created_at *	chaîne
La date à laquelle l'organisation a été créée
updated_at *	chaîne
La date à laquelle l'organisation a été mise à jour
feature_flags	[
Les indicateurs de fonctionnalité activés pour cette organisation
chaîne ]
email	chaîne
L'e-mail de l'organisation, si l'application a été synchronisée avec HockeyApp

}
OrganisationUserResponse{
email *	chaîne
L'adresse email de l'utilisateur
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
join_at *	chaîne
La date à laquelle l'utilisateur a rejoint l'organisation
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
rôle *	chaîne
Le rôle de l'utilisateur dans l'organisation
}
TeamAppUpdateRequest{
autorisations *	[
Les autorisations que tous les membres de l'équipe ont sur l'application
chaîne
Enum:
[ manager, développeur, spectateur ]
]
}
TeamRequest{
display_name *	chaîne
Le nom d'affichage de l'équipe
prénom	chaîne
Le nom de l'équipe
la description	chaîne
La description de l'équipe
}
TeamResponse{
id *	chaîne
L'ID unique interne (UUID) de l'équipe.

nom *	chaîne
Le nom de l'équipe
display_name *	chaîne
Le nom d'affichage de l'équipe
la description	chaîne
La description de l'équipe
}
TeamAppResponse{
id *	chaîne
L'ID unique interne (UUID) de l'équipe.

nom *	chaîne
Le nom de l'équipe
display_name *	chaîne
Le nom d'affichage de l'équipe
la description	chaîne
La description de l'équipe
permissions	[
Les autorisations de l'équipe pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
}
StatusResponse{
statut *	chaîne
}
ServiceBusStatusResponse{
statut *	chaîne
les abonnements	[ SubscriptionMetrics{ ... } ]
}
AbonnementMetrics{
nom *	chaîne
Le nom du sous-élément (préfixé par le nom du sujet)

message_count *	nombre
Le nombre de messages dans l'abonnement
}
TeamUserResponse{
email *	chaîne
L'adresse email de l'utilisateur
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
rôle *	{
la description:	
Le rôle de l'utilisateur au sein de l'équipe
}
}
UserAuthResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
external_provider	chaîne
Le nom du fournisseur d'authentification externe
external_user_id	chaîne
L'ID utilisateur donné par le fournisseur externe
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
}
UserLiteProfileResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
}
UserNameAvailabilityResponse{
disponible *	booléen
L'état de disponibilité du nom d'utilisateur demandé
nom *	chaîne
Le nom d'utilisateur demandé
}
UserProfileResponse{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
}
UserProfileResponseInternal{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
feature_flags	[
Les indicateurs de fonctionnalité activés pour cette application
chaîne ]
admin_role	chaîne
Le nouveau admin_role

Enum:
[ superAdmin, admin, devOps, customerSupport, notAdmin ]
paramètres	{
la description:	
Les paramètres de l'utilisateur

marketing_opt_in	chaîne
Le paramètre d'activation marketing

}
}
UserProfileResponseManagement{
id *	chaîne
L'identifiant unique (UUID) de l'utilisateur

avatar_url	chaîne
L'URL de l'avatar de l'utilisateur
can_change_password	booléen
L'utilisateur est tenu d'envoyer un ancien mot de passe afin de changer le mot de passe.
display_name *	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
email *	chaîne
L'adresse email de l'utilisateur
nom *	chaîne
Le nom unique utilisé pour identifier l'utilisateur.
permissions	[
Les autorisations dont dispose l'utilisateur pour l'application
chaîne
Enum:
[ manager, développeur, spectateur, testeur ]
]
origine *	chaîne
L'origine de création de cet utilisateur
Enum:
[ appcenter, hockeyapp, codepush ]
feature_flags	[
Les indicateurs de fonctionnalité activés pour cette application
chaîne ]
admin_role	chaîne
Le nouveau admin_role

Enum:
[ superAdmin, admin, devOps, customerSupport, notAdmin ]
paramètres	{
la description:	
Les paramètres de l'utilisateur

marketing_opt_in	chaîne
Le paramètre d'activation marketing

}
updated_at	chaîne
La date à laquelle l'application a été mise à jour pour la dernière fois
vérifié	booléen
Un indicateur booléen qui indique si l'utilisateur est déjà vérifié
}
UserSettingResponse{
la description:	
Paramètre d'un utilisateur

marketing_opt_in	chaîne
Le paramètre d'activation marketing

}
Propriétaire{
la description:	
Les informations sur le propriétaire de l'application

id *	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
display_name *	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
SharedConnectionPatchRequest{
la description:	
Demande de correctif de connexion partagée
Afficher un nom	chaîne
Nom d'affichage de la connexion partagée
données *	{
la description:	
Représente les données pour la connexion au service
}
}
SharedConnectionRequest{
la description:	
SharedConnectionRequest
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
}
SharedConnectionResponse{
la description:	
SharedConnectionResponse
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
}
PrivateSharedConnectionResponse{
la description:	
PrivateSharedConnectionResponse
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
est valable	booléen
si les informations d'identification sont valides ou non
}
AppleConnectionSecretRequest{
la description:	
Secrets de connexion Apple
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
}
AppleCredentialsMultifactorSecretRequest{
la description:	
Secrets de connexion Apple
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
données *	AppleMultifactorSecretDetails{
la description:	
Apple détails secrets
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à Apple Store.
mot de passe *	chaîne
mot de passe pour se connecter à Apple Store.
authCode *	chaîne
Le logiciel OTP Apple à 6 chiffres pour les comptes multifactoriels
}
}
AppleCredentialsSecretRequest{
la description:	
Secrets de connexion Apple
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
données *	AppleSecretDetails{
la description:	
Apple détails secrets
Nom d'utilisateur	chaîne
nom d'utilisateur pour se connecter à Apple Store.
code d'autorisation	chaîne 
minLength : 6 
maxLength : 6
Code d'autorisation à 6 chiffres
mot de passe	chaîne
mot de passe pour se connecter à Apple Store.
}
}
AppleCertificateSecretRequest{
la description:	
Secrets de certificat Apple
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
données *	AppleCertificateDetails{ ... }
}
PrivateAppleSecretResponse{
la description:	
réponse de secrets de connexion Apple privée
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
est valable	booléen
si les informations d'identification sont valides ou non
}
PrivateAppleCredentialsSecretResponse{
la description:	
réponse de secrets de connexion Apple privée
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	AppleSecretDetails{
la description:	
Apple détails secrets
Nom d'utilisateur	chaîne
nom d'utilisateur pour se connecter à Apple Store.
code d'autorisation	chaîne 
minLength : 6 
maxLength : 6
Code d'autorisation à 6 chiffres
mot de passe	chaîne
mot de passe pour se connecter à Apple Store.
}
}
PrivateAppleCertificateSecretResponse{
la description:	
réponse de secrets de connexion Apple privée
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	AppleCertificateSecretDetails{ ... }
}
AppleSecretDetails{
la description:	
Apple détails secrets
Nom d'utilisateur	chaîne
nom d'utilisateur pour se connecter à Apple Store.
code d'autorisation	chaîne 
minLength : 6 
maxLength : 6
Code d'autorisation à 6 chiffres
mot de passe	chaîne
mot de passe pour se connecter à Apple Store.
}
AppleMultifactorSecretDetails{
la description:	
Apple détails secrets
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à Apple Store.
mot de passe *	chaîne
mot de passe pour se connecter à Apple Store.
authCode *	chaîne
Le logiciel OTP Apple à 6 chiffres pour les comptes multifactoriels
}
AppleSecretDetailsResponse{
la description:	
Apple détails secrets
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à Apple Store
}
AppleConnectionSecretResponse{
la description:	
Secrets de connexion Apple
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	AppleSecretDetailsResponse{ ... }
}
AppleConnectionNonSecretResponse{
la description:	
Secrets de connexion Apple
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
}
AppleCredentialNonSecretDetailsResponse{
la description:	
Informations d'identification Apple non secrètes

id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	AppleSecretDetailsResponse{ ... }
}
AppleCertificateNonSecretDetailsResponse{
la description:	
Certificat Apple non-secret

id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	AppleCertificateNonSecretDetails{ ... }
}
AppleCertificateSecretDetailsResponse{
la description:	
Secrets de connexion Apple
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	AppleCertificateSecretDetails{
la description:	
Apple Certificate Secret Détails
base64Certificate *	chaîne
Le contenu du certificat dans la chaîne codée en base 64
mot de passe *	chaîne
Le mot de passe pour le certificat
displayName *	chaîne
Le nom d'affichage (CN) du certificat

certificateValidityStartDate *	chaîne
La date et l'heure à partir de laquelle le certificat est valide

certificateValidityEndDate *	chaîne
La date et l'heure auxquelles le certificat est valide

}
}
AppleCertificateSecretDetails{
la description:	
Apple Certificate Secret Détails
base64Certificate *	chaîne
Le contenu du certificat dans la chaîne codée en base 64
mot de passe *	chaîne
Le mot de passe pour le certificat
displayName *	chaîne
Le nom d'affichage (CN) du certificat

certificateValidityStartDate *	chaîne
La date et l'heure à partir de laquelle le certificat est valide

certificateValidityEndDate *	chaîne
La date et l'heure auxquelles le certificat est valide

}
AppleCertificateDetails{
la description:	
Détails du certificat Apple
base64Certificate *	chaîne
Le contenu du certificat dans la chaîne codée en base 64
mot de passe *	chaîne
Le mot de passe pour le certificat
}
AppleCertificateNonSecretDetails{
la description:	
Apple Certificate Secret Détails
displayName *	chaîne
Le nom d'affichage (CN) du certificat

certificateValidityStartDate *	chaîne
La date et l'heure à partir de laquelle le certificat est valide

certificateValidityEndDate *	chaîne
La date et l'heure auxquelles le certificat est valide

}
JiraConnectionSecretRequest{
la description:	
Jira secrets de connexion
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
données *	JiraSecretDetails{
la description:	
Jira détails secrets
baseUrl *	chaîne
baseUrl pour se connecter à l'instance jira
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à l'instance jira
mot de passe *	chaîne
mot de passe pour se connecter à l'instance jira
}
}
JiraConnectionSecretResponse{
la description:	
Jira secrets de connexion
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	JiraSecretDetailsResponse{ ... }
}
PrivateJiraConnectionSecretResponse{
la description:	
réponse de secrets de connexion privée Jira
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	JiraSecretDetails{
la description:	
Jira détails secrets
baseUrl *	chaîne
baseUrl pour se connecter à l'instance jira
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à l'instance jira
mot de passe *	chaîne
mot de passe pour se connecter à l'instance jira
}
}
JiraSecretDétails{
la description:	
Jira détails secrets
baseUrl *	chaîne
baseUrl pour se connecter à l'instance jira
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à l'instance jira
mot de passe *	chaîne
mot de passe pour se connecter à l'instance jira
}
JiraSecretDetailsResponse{
la description:	
Jira détails secrets
baseUrl *	chaîne
baseUrl pour se connecter à l'instance jira
nom d'utilisateur *	chaîne
nom d'utilisateur pour se connecter à l'instance jira
}
GooglePlayConnectionSecretRequest{
la description:	
Secrets de connexion Google Play cela devrait être les données de fichier JSON qui est fourni par Google Play
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
credentialType	chaîne 
par défaut : informations d'identification
type d'informations d'identification de la connexion partagée. Les valeurs peuvent être des informations d'identification | certificat

Enum:
[ informations d'identification, certificat ]
données *	{
la description:	
google détails secrets
}
}
GooglePlayConnectionSecretResponse{
la description:	
Secrets de connexion Google Play
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	{
la description:	
google jouer les détails secrets
}
}
PrivateGooglePlayConnectionSecretResponse{
la description:	
réponse de secrets de connexion google privée
id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira | applecertificate

Enum:
[ apple, jira, googleplay ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	{
la description:	
google détails secrets
}
}
GooglePlayConnectionNonSecretResponse{
la description:	
Données non secrètes Google Play

id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
}
GooglePlayCredentialNonSecretDetailsResponse{
la description:	
Informations d'identification Google Play non secrètes

id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	{
la description:	
Informations d'identification Google Play non secrètes

}
}
JiraConnectionNonSecretResponse{
la description:	
Jira données non secrètes

id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
}
JiraCredentialNonSecretDetailsResponse{
la description:	
Jira credentials détails non-secrets

id *	chaîne
ID de la connexion partagée
Afficher un nom	chaîne
nom d'affichage de la connexion partagée
serviceType *	chaîne
type de service de connexion partagée peut être apple | googleplay | jira

Enum:
[ apple, jira, googleplay ]
credentialType *	chaîne
le type de credential
Enum:
[ informations d'identification, certificat ]
est valable	booléen
si les informations d'identification sont valides ou non
données *	JiraSecretDetailsResponse{ ... }
}
HappinessSurveyResponse{
should_show_survey *	booléen
reporté_compte	nombre entier 
minimum : 0
}
HappinessSurveyAction{
button_clicked *	chaîne
Enum:
[ rejeter, soumettre, reporter ]
}
ButtonClicked{
prénom	chaîne
last_clicked_on	chaîne ($ date )
compter	nombre
}
UserSurvey{
fonctionnalité	chaîne
surveyResult	SurveyResult{
Satisfaction générale	nombre
la vitesse	nombre
attrait visuel	nombre
facilité d'utilisation	nombre
technicalReliability	nombre
probableDeRecommander	nombre
retour d'information	chaîne
}
buttonsClicked	[ ButtonClicked{ ... } ]
}
NPSSurveyResponse{
évaluation	chaîne
commentaire	chaîne
}
SurveyResult{
Satisfaction générale	nombre
la vitesse	nombre
attrait visuel	nombre
facilité d'utilisation	nombre
technicalReliability	nombre
probableDeRecommander	nombre
retour d'information	chaîne
}
FileAsset{
identifiant	chaîne
emplacement	chaîne
jeton	chaîne
uploadDomain	chaîne
uploadWindowLocation	chaîne
urlEncodedToken	chaîne
}
SourceRepository{
la description:	
Le référentiel source
prénom	chaîne
Le nom du référentiel
clone_url	{
la description:	
URL utilisée pour cloner le référentiel
}
}
SourceRépositions[
Une liste de référentiels sources
SourceRepositories{
la description:	
Le référentiel source
prénom	chaîne
Le nom du référentiel
clone_url	{
la description:	
URL utilisée pour cloner le référentiel
}
} ]
GitHubInstallationLite{
la description:	
L'installation de GitHub
identifiant	nombre
Identifiant d'installation de GitHub
Compte	GitHubAccountLite{ ... }
app_id	nombre
Identifiant de l'application d'installation de GitHub
}
GitHubAccountLite{
la description:	
L'installation de GitHub
identifiant	chaîne
Identifiant du compte GitHub
s'identifier	chaîne
Nom de connexion au compte GitHub
type	chaîne
Type de compte GitHub
url	chaîne
URL du compte GitHub
}
GitHubInstallationRepository{
la description:	
Le référentiel accessible par GitHub App Installation
prénom	chaîne
Le nom du référentiel
la description	chaîne
La description du référentiel
clone_url	chaîne
URL utilisée pour cloner le référentiel
default_branch	chaîne
La branche par défaut pour le repo
la langue	chaîne
La langue dans le référentiel
updated_at	chaîne ($ dateTime )
Le dépôt a mis à jour le temps
fourchette	{
la description:	
Si le référentiel est une fourchette
}
}
GitHubInstallationRépositions[
Une liste des dépôts accessible par l'installation de l'application GitHub
GitHubInstallationRépositions{
la description:	
Le référentiel accessible par GitHub App Installation
prénom	chaîne
Le nom du référentiel
la description	chaîne
La description du référentiel
clone_url	chaîne
URL utilisée pour cloner le référentiel
default_branch	chaîne
La branche par défaut pour le repo
la langue	chaîne
La langue dans le référentiel
updated_at	chaîne ($ dateTime )
Le dépôt a mis à jour le temps
fourchette	{
la description:	
Si le référentiel est une fourchette
}
} ]
GitHubBillingAccount{
la description:	
Détails du compte App Center à partir de la facturation GitHub
id *	chaîne
L'identifiant unique (UUID) du compte

display_name *	chaîne
Le nom d'affichage du compte

nom *	chaîne
Le nom unique utilisé pour identifier le propriétaire
type *	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
GitHubPullRequestLite{
la description:	
La version allégée de GitHub demande de traction
tête	GitHubBranchLite{ ... }
base	GitHubBranchLite{ ... }
}
GitHubBranchLite{
la description:	
La version allégée de la branche GitHub
ref	chaîne
Le nom du référentiel
sha	chaîne
La description du référentiel
repo	GitHubRepositoryLite{ ... }
}
GitHubRepositoryLite{
la description:	
La version allégée du dépôt GitHub
identifiant	nombre
L'ID du référentiel
}
VSTSProfile{
la description:	
Profil d'utilisateur VSTS
identifiant	chaîne
Carte d'indentité
Afficher un nom	chaîne
Nom d'affichage du profil
publicAlias	chaîne
Alias ​​de profil
adresse e-mail	chaîne
Email du profil
}
VSTSProject{
la description:	
Projet VSTS
identifiant	chaîne
ID du projet
prénom	chaîne
Nom du projet
la description	chaîne
Description du projet
url	chaîne
URL du projet
Etat	chaîne
Etat du projet
visibilité	chaîne
Visibilité du projet
}
VSTSAccount{
la description:	
Compte VSTS avec liste de projets et informations d'utilisateur
identifiant de compte	chaîne
Identifiant de compte
compteUri	chaîne
Compte uri
nom du compte	chaîne
Nom du compte
Type de compte	chaîne
Type de compte
Statut du compte	chaîne
Statut du compte
utilisateur	VSTSProfile{ ... }
projets	[
Projets de compte
VSTSProject{
la description:	
Projet VSTS
identifiant	chaîne
ID du projet
prénom	chaîne
Nom du projet
la description	chaîne
Description du projet
url	chaîne
URL du projet
Etat	chaîne
Etat du projet
visibilité	chaîne
Visibilité du projet
} ]
}
VSTSAccounts[
Une liste de comptes VSTS avec des projets
VSTSAccounts{
la description:	
Compte VSTS avec liste de projets et informations d'utilisateur
identifiant de compte	chaîne
Identifiant de compte
compteUri	chaîne
Compte uri
nom du compte	chaîne
Nom du compte
Type de compte	chaîne
Type de compte
Statut du compte	chaîne
Statut du compte
utilisateur	VSTSProfile{
la description:	
Profil d'utilisateur VSTS
identifiant	chaîne
Carte d'indentité
Afficher un nom	chaîne
Nom d'affichage du profil
publicAlias	chaîne
Alias ​​de profil
adresse e-mail	chaîne
Email du profil
}
projets	[
Projets de compte
VSTSProject{
la description:	
Projet VSTS
identifiant	chaîne
ID du projet
prénom	chaîne
Nom du projet
la description	chaîne
Description du projet
url	chaîne
URL du projet
Etat	chaîne
Etat du projet
visibilité	chaîne
Visibilité du projet
} ]
} ]
TéléchargerContainer{
la description:	
Une référence de téléchargement
uri *	chaîne
Télécharger l'URI
}
WebSocketContainer{
la description:	
Une référence websocket
url *	chaîne
URL WebSocket
}
XcodeArchiveProject{
archiveTargetId *	chaîne
L'identifiant de la cible à archiver
projectName *	chaîne
Le projet d'archivage du nom du conteneur
projectPath	chaîne
Chemin complet du projet cible
}
XcodeScheme{
nom *	chaîne
Nom du régime
hasTestAction *	booléen
Est-ce que le schéma a une action de test?
archiveConfiguration	chaîne
Construire le jeu de configuration dans l'action Archive
archiveProject	XcodeArchiveProject{
archiveTargetId *	chaîne
L'identifiant de la cible à archiver
projectName *	chaîne
Le projet d'archivage du nom du conteneur
projectPath	chaîne
Chemin complet du projet cible
}
}
XcodeToolset{
xcodeSchemeContainers *	[
Les conteneurs du schéma Xcode
XcodeSchemeContainer{
chemin *	chaîne
Chemin d'accès au projet
sharedSchemes *	[
Schémas de projet
XcodeScheme{
nom *	chaîne
Nom du régime
hasTestAction *	booléen
Est-ce que le schéma a une action de test?
archiveConfiguration	chaîne
Construire le jeu de configuration dans l'action Archive
archiveProject	XcodeArchiveProject{
archiveTargetId *	chaîne
L'identifiant de la cible à archiver
projectName *	chaîne
Le projet d'archivage du nom du conteneur
projectPath	chaîne
Chemin complet du projet cible
}
} ]
podfilePath	chaîne
Chemin vers le fichier CocoaPods, si présent

cartfilePath	{
la description:	
Chemin vers le fichier Carthage, si présent

}
xcodeProjectSha	chaîne
repo object Id du projet pbx
workspaceProjectPaths	chaîne
Chemins de projets connexes pour xcworkspace
} ]
}
XcodeSchemeContainer{
chemin *	chaîne
Chemin d'accès au projet
sharedSchemes *	[
Schémas de projet
XcodeScheme{
nom *	chaîne
Nom du régime
hasTestAction *	booléen
Est-ce que le schéma a une action de test?
archiveConfiguration	chaîne
Construire le jeu de configuration dans l'action Archive
archiveProject	XcodeArchiveProject{
archiveTargetId *	chaîne
L'identifiant de la cible à archiver
projectName *	chaîne
Le projet d'archivage du nom du conteneur
projectPath	chaîne
Chemin complet du projet cible
}
} ]
podfilePath	chaîne
Chemin vers le fichier CocoaPods, si présent

cartfilePath	{
la description:	
Chemin vers le fichier Carthage, si présent

}
xcodeProjectSha	chaîne
repo object Id du projet pbx
workspaceProjectPaths	chaîne
Chemins de projets connexes pour xcworkspace
}
XamarinToolset{
xamarinSolutions *	[
Solutions Xamarin pour le jeu d'outils
XamarinSolution{
chemin *	chaîne
Chemin vers la solution
configurations *	[...]
defaultConfiguration	chaîne
Solution par défaut de la solution
} ]
}
XamarinSolution{
chemin *	chaîne
Chemin vers la solution
configurations *	[...]
defaultConfiguration	chaîne
Solution par défaut de la solution
}
AndroidProject{
androidModules *	[...]
gradleWrapperPath	chaîne
Le chemin de l'emballeuse Gradle
}
AndroidModule{
nom *	chaîne
Nom du module Android
productFlavors	[
Les saveurs du produit du module Android
chaîne ]
buildVariants	[
Les variantes de construction détectées du module Android (matrice du produit flavor + build type (debug | release))

chaîne ]
buildTypes	[
Les types de construction détectés pour le module Android
chaîne ]
isRoot	booléen
Si le module est au niveau racine du projet
}
JavaScriptToolset{
packageJsonPaths *	[
Chemins pour les fichiers package.json détectés
chaîne ]
javascriptSolutions	[
Les solutions React Native détectées
JavaScriptSolution{
packageJsonPath *	chaîne
Le chemin vers le package.json détecté
reactNativeVersion	chaîne
Version de React Native à partir de fichiers package.json
} ]
}
JavaScriptSolution{
packageJsonPath *	chaîne
Le chemin vers le package.json détecté
reactNativeVersion	chaîne
Version de React Native à partir de fichiers package.json
}
UWPToolset{
uwpSolutions *	[
Les solutions UWP détectées
UWPSolution{
chemin *	chaîne
Le chemin vers la solution UWP
configurations *	[
Les configurations possibles détectées pour la solution UWP
chaîne ]
} ]
}
UWPSolution{
chemin *	chaîne
Le chemin vers la solution UWP
configurations *	[
Les configurations possibles détectées pour la solution UWP
chaîne ]
}
TestCloudToolset{
projets *	[
Les projets TestCloud détectés
TestCloudProject{ ... } ]
}
TestCloudProject{
chemin *	chaîne
Le chemin vers le projet TestCloud
frameworkType *	chaîne
Enum:
[ Appium, Calabash, Espresso, UITest, Généré ]
frameworkProperties	TestCloudProjectFrameworkProperties{
configurations	[ chaîne ]
}
}
TestCloudProjectFrameworkProperties{
configurations	[ chaîne ]
}
ToolsetProjects{
la description:	
Une collection de projets pour chaque type d'outils
commettre	chaîne
Le hash de commit du commit analysé
xcode	XcodeToolset{
xcodeSchemeContainers *	[
Les conteneurs du schéma Xcode
XcodeSchemeContainer{
chemin *	chaîne
Chemin d'accès au projet
sharedSchemes *	[
Schémas de projet
XcodeScheme{
nom *	chaîne
Nom du régime
hasTestAction *	booléen
Est-ce que le schéma a une action de test?
archiveConfiguration	chaîne
Construire le jeu de configuration dans l'action Archive
archiveProject	XcodeArchiveProject{
archiveTargetId *	chaîne
L'identifiant de la cible à archiver
projectName *	chaîne
Le projet d'archivage du nom du conteneur
projectPath	chaîne
Chemin complet du projet cible
}
} ]
podfilePath	chaîne
Chemin vers le fichier CocoaPods, si présent

cartfilePath	{
la description:	
Chemin vers le fichier Carthage, si présent

}
xcodeProjectSha	chaîne
repo object Id du projet pbx
workspaceProjectPaths	chaîne
Chemins de projets connexes pour xcworkspace
} ]
}
javascript	JavaScriptToolset{
packageJsonPaths *	[
Chemins pour les fichiers package.json détectés
chaîne ]
javascriptSolutions	[
Les solutions React Native détectées
JavaScriptSolution{
packageJsonPath *	chaîne
Le chemin vers le package.json détecté
reactNativeVersion	chaîne
Version de React Native à partir de fichiers package.json
} ]
}
Xamarin	XamarinToolset{
xamarinSolutions *	[
Solutions Xamarin pour le jeu d'outils
XamarinSolution{
chemin *	chaîne
Chemin vers la solution
configurations *	[
Configurations de solution
chaîne ]
defaultConfiguration	chaîne
Solution par défaut de la solution
} ]
}
Android	AndroidProject{
androidModules *	[
Modules Android Gradle
AndroidModule{
nom *	chaîne
Nom du module Android
productFlavors	[
Les saveurs du produit du module Android
chaîne ]
buildVariants	[
Les variantes de construction détectées du module Android (matrice du produit flavor + build type (debug | release))

chaîne ]
buildTypes	[
Les types de construction détectés pour le module Android
chaîne ]
isRoot	booléen
Si le module est au niveau racine du projet
} ]
gradleWrapperPath	chaîne
Le chemin de l'emballeuse Gradle
}
buildscripts	BuildScripts{
la description:	
Une collection de buildscripts pré / post détectés pour l'ensemble d'outils de la plate-forme actuelle

<*>:	ToolsetProject{
la description:	
Projet de plateforme abstraite
prénom	chaîne
chemin	chaîne
}
}
uwp	UWPToolset{
uwpSolutions *	[
Les solutions UWP détectées
UWPSolution{ ... } ]
}
testcloud	TestCloudToolset{
projets *	[
Les projets TestCloud détectés
TestCloudProject{
chemin *	chaîne
Le chemin vers le projet TestCloud
frameworkType *	chaîne
Enum:
[ Appium, Calabash, Espresso, UITest, Généré ]
frameworkProperties	TestCloudProjectFrameworkProperties{
configurations	[ chaîne ]
}
} ]
}
}
BuildScripts{
la description:	
Une collection de buildscripts pré / post détectés pour l'ensemble d'outils de la plate-forme actuelle

<*>:	ToolsetProject{
la description:	
Projet de plateforme abstraite
prénom	chaîne
chemin	chaîne
}
}
ToolsetProject{
la description:	
Projet de plateforme abstraite
prénom	chaîne
chemin	chaîne
}
BranchStatusCollection[
Une collection de statut de branche
BranchStatusCollection{
la description:	
Le statut de construction de la branche
configuré *	booléen
lastBuild	Build{
id *	nombre entier 
minimum : 0 
exclusiveMinimum : true
L'ID de construction
buildNumber *	chaîne
Le numéro de build
queueTime *	chaîne ($ dateTime )
L'heure de la mise en file d'attente de la génération
Heure de début	chaîne ($ dateTime )
L'heure du début de la construction
finishTime	chaîne ($ dateTime )
L'heure de la fin de la construction
lastChangedDate	chaîne ($ dateTime )
L'heure à laquelle l'état de construction a été modifié pour la dernière fois
statut *	chaîne
L'état de construction
résultat *	chaîne
Le résultat de la construction
sourceBranch *	chaîne
Le nom de la branche source
sourceVersion *	chaîne
La source SHA
}
<*>:	BranchProperties{
la description:	
La branche crée des propriétés de base
branche	générale{
nom *	chaîne
Le nom de la branche
commettre *	Commit{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
}
}
activée	booléen
}
} ]
BranchStatus{
la description:	
Le statut de construction de la branche
configuré *	booléen
lastBuild	Build{
id *	nombre entier 
minimum : 0 
exclusiveMinimum : true
L'ID de construction
buildNumber *	chaîne
Le numéro de build
queueTime *	chaîne ($ dateTime )
L'heure de la mise en file d'attente de la génération
Heure de début	chaîne ($ dateTime )
L'heure du début de la construction
finishTime	chaîne ($ dateTime )
L'heure de la fin de la construction
lastChangedDate	chaîne ($ dateTime )
L'heure à laquelle l'état de construction a été modifié pour la dernière fois
statut *	chaîne
L'état de construction
résultat *	chaîne
Le résultat de la construction
sourceBranch *	chaîne
Le nom de la branche source
sourceVersion *	chaîne
La source SHA
}
<*>:	BranchProperties{
la description:	
La branche crée des propriétés de base
branche	générale{
nom *	chaîne
Le nom de la branche
commettre *	Commit{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
}
}
activée	booléen
}
}
BranchProperties{
la description:	
La branche crée des propriétés de base
branche	générale{
nom *	chaîne
Le nom de la branche
commettre *	Commit{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
}
}
activée	booléen
}
BranchConfiguration{
la description:	
La configuration de construction de la branche
id *	entier
déclencheur	chaîne
Enum:
[ continu, continu, manuel ]
testsEnabled	booléen
badgeIsEnabled	booléen
signé	booléen
ensembles d'outils	BranchConfigurationToolsets{
la description:	
La configuration de construction de branche pour chaque jeu d'outils
xcode	XcodeBranchConfigurationProperties{
la description:	
Construire la configuration lorsque Xcode fait partie des étapes de construction
projectOrWorkspacePath *	chaîne
Chemin d'accès au projet / à l'espace de travail Xcode

podfilePath	chaîne
Chemin d'accès au fichier CococaPods, si présent

cartfilePath	chaîne
Chemin vers le fichier Carthage, si présent

provisioningProfileEncoded	chaîne
certificateEncoded	chaîne
provisioningProfileFileId	chaîne
certificateFileId	chaîne
provisioningProfileUploadId	chaîne
certificateUploadId	chaîne
certificatePassword	chaîne
schéma *	chaîne
xcodeVersion *	chaîne
provisioningProfileFilename	chaîne
certificateFilename	chaîne
teamId	chaîne
automaticSigning	booléen
xcodeProjectSha	chaîne
Le hash pbxproject sélectionné dans le repositroy
archiveConfiguration	chaîne
La configuration de construction de la cible à archiver
targetToArchive	chaîne
L'ID cible du système sélectionné à archiver
}
javascript	JavaScriptBranchConfigurationProperties{
la description:	
Construire la configuration quand React Native, ou autre technologie JavaScript, fait partie des étapes de construction

packageJsonPath *	chaîne
Chemin d'accès au fichier package.json pour le projet principal, par exemple "package.json" ou "myapp / package.json"

runTests	booléen 
par défaut : vrai
Que ce soit pour lancer des tests unitaires Jest, via un test npm, pendant la construction

reactNativeVersion	chaîne
Version de React Native à partir de fichiers package.json
}
Xamarin	XamarinBranchConfigurationProperties{
la description:	
Construire la configuration pour les projets Xamarin
slnPath *	chaîne
isSimBuild *	chaîne
args *	chaîne
configuration *	chaîne
p12File *	chaîne
p12Pwd *	chaîne
ProvProfile *	chaîne
monoVersion	chaîne
sdkBundle	chaîne
lien symbolique	chaîne
Symlink de l'installation SDK Bundle et Mono. 
La construction utilisera le Mono associé avec le SDK Xamarin associé. Si à la fois symlink et monoVersion ou sdkBundle sont passés, le lien symbolique a priorité. Si le lien symbolique inexistant est passé, la version mono stable actuelle sera configurée pour la construction.

}
Android	AndroidBranchConfigurationProperties{
la description:	
Construire la configuration pour les projets Android
gradleWrapperPath	chaîne
Chemin d'accès au script d'encapsuleur Gradle
module *	chaîne
Le module Gradle à construire
variante *	chaîne
La variante de construction Android à construire
runTests	booléen 
par défaut : vrai
Indique si vous souhaitez exécuter des tests unitaires pendant la génération (par défaut)

runLint	booléen 
par défaut : vrai
Que ce soit pour effectuer des vérifications de charpie pendant la construction (par défaut)

}
}
artefactVersion	BranchConfigurationArtifactVersioning{
la description:	
La configuration de versionnement pour les artefacts construits pour cette branche
buildNumberFormat	chaîne
Enum:
[ buildId, timestamp ]
}
<*>:	BranchProperties{
la description:	
La branche crée des propriétés de base
branche	générale{
nom *	chaîne
Le nom de la branche
commettre *	Commit{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
}
}
activée	booléen
}
}
BranchConfigurationToolsets{
la description:	
La configuration de construction de branche pour chaque jeu d'outils
xcode	XcodeBranchConfigurationProperties{
la description:	
Construire la configuration lorsque Xcode fait partie des étapes de construction
projectOrWorkspacePath *	chaîne
Chemin d'accès au projet / à l'espace de travail Xcode

podfilePath	chaîne
Chemin d'accès au fichier CococaPods, si présent

cartfilePath	chaîne
Chemin vers le fichier Carthage, si présent

provisioningProfileEncoded	chaîne
certificateEncoded	chaîne
provisioningProfileFileId	chaîne
certificateFileId	chaîne
provisioningProfileUploadId	chaîne
certificateUploadId	chaîne
certificatePassword	chaîne
schéma *	chaîne
xcodeVersion *	chaîne
provisioningProfileFilename	chaîne
certificateFilename	chaîne
teamId	chaîne
automaticSigning	booléen
xcodeProjectSha	chaîne
Le hash pbxproject sélectionné dans le repositroy
archiveConfiguration	chaîne
La configuration de construction de la cible à archiver
targetToArchive	chaîne
L'ID cible du système sélectionné à archiver
}
javascript	JavaScriptBranchConfigurationProperties{
la description:	
Construire la configuration quand React Native, ou autre technologie JavaScript, fait partie des étapes de construction

packageJsonPath *	chaîne
Chemin d'accès au fichier package.json pour le projet principal, par exemple "package.json" ou "myapp / package.json"

runTests	booléen 
par défaut : vrai
Que ce soit pour lancer des tests unitaires Jest, via un test npm, pendant la construction

reactNativeVersion	chaîne
Version de React Native à partir de fichiers package.json
}
Xamarin	XamarinBranchConfigurationProperties{
la description:	
Construire la configuration pour les projets Xamarin
slnPath *	chaîne
isSimBuild *	chaîne
args *	chaîne
configuration *	chaîne
p12File *	chaîne
p12Pwd *	chaîne
ProvProfile *	chaîne
monoVersion	chaîne
sdkBundle	chaîne
lien symbolique	chaîne
Symlink de l'installation SDK Bundle et Mono. 
La construction utilisera le Mono associé avec le SDK Xamarin associé. Si à la fois symlink et monoVersion ou sdkBundle sont passés, le lien symbolique a priorité. Si le lien symbolique inexistant est passé, la version mono stable actuelle sera configurée pour la construction.

}
Android	AndroidBranchConfigurationProperties{
la description:	
Construire la configuration pour les projets Android
gradleWrapperPath	chaîne
Chemin d'accès au script d'encapsuleur Gradle
module *	chaîne
Le module Gradle à construire
variante *	chaîne
La variante de construction Android à construire
runTests	booléen 
par défaut : vrai
Indique si vous souhaitez exécuter des tests unitaires pendant la génération (par défaut)

runLint	booléen 
par défaut : vrai
Que ce soit pour effectuer des vérifications de charpie pendant la construction (par défaut)

}
}
BranchConfigurationArtifactVersioning{
la description:	
La configuration de versionnement pour les artefacts construits pour cette branche
buildNumberFormat	chaîne
Enum:
[ buildId, timestamp ]
}
XcodeBranchConfigurationProperties{
la description:	
Construire la configuration lorsque Xcode fait partie des étapes de construction
projectOrWorkspacePath *	chaîne
Chemin d'accès au projet / à l'espace de travail Xcode

podfilePath	chaîne
Chemin d'accès au fichier CococaPods, si présent

cartfilePath	chaîne
Chemin vers le fichier Carthage, si présent

provisioningProfileEncoded	chaîne
certificateEncoded	chaîne
provisioningProfileFileId	chaîne
certificateFileId	chaîne
provisioningProfileUploadId	chaîne
certificateUploadId	chaîne
certificatePassword	chaîne
schéma *	chaîne
xcodeVersion *	chaîne
provisioningProfileFilename	chaîne
certificateFilename	chaîne
teamId	chaîne
automaticSigning	booléen
xcodeProjectSha	chaîne
Le hash pbxproject sélectionné dans le repositroy
archiveConfiguration	chaîne
La configuration de construction de la cible à archiver
targetToArchive	chaîne
L'ID cible du système sélectionné à archiver
}
AndroidBranchConfigurationProperties{
la description:	
Construire la configuration pour les projets Android
gradleWrapperPath	chaîne
Chemin d'accès au script d'encapsuleur Gradle
module *	chaîne
Le module Gradle à construire
variante *	chaîne
La variante de construction Android à construire
runTests	booléen 
par défaut : vrai
Indique si vous souhaitez exécuter des tests unitaires pendant la génération (par défaut)

runLint	booléen 
par défaut : vrai
Que ce soit pour effectuer des vérifications de charpie pendant la construction (par défaut)

}
JavaScriptBranchConfigurationProperties{
la description:	
Construire la configuration quand React Native, ou autre technologie JavaScript, fait partie des étapes de construction

packageJsonPath *	chaîne
Chemin d'accès au fichier package.json pour le projet principal, par exemple "package.json" ou "myapp / package.json"

runTests	booléen 
par défaut : vrai
Que ce soit pour lancer des tests unitaires Jest, via un test npm, pendant la construction

reactNativeVersion	chaîne
Version de React Native à partir de fichiers package.json
}
XamarinBranchConfigurationProperties{
la description:	
Construire la configuration pour les projets Xamarin
slnPath *	chaîne
isSimBuild *	chaîne
args *	chaîne
configuration *	chaîne
p12File *	chaîne
p12Pwd *	chaîne
ProvProfile *	chaîne
monoVersion	chaîne
sdkBundle	chaîne
lien symbolique	chaîne
Symlink de l'installation SDK Bundle et Mono. 
La construction utilisera le Mono associé avec le SDK Xamarin associé. Si à la fois symlink et monoVersion ou sdkBundle sont passés, le lien symbolique a priorité. Si le lien symbolique inexistant est passé, la version mono stable actuelle sera configurée pour la construction.

}
Branche{
nom *	chaîne
Le nom de la branche
commettre *	Commit{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
}
}
Commettre{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
}
CommitDetails{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
commettre	{
message	chaîne
Message de validation
auteur	{
rendez-vous amoureux	chaîne
Date et heure du commit
prénom	chaîne
Nom de l'auteur
email	chaîne
Courriel de l'auteur

}
}
}
CommitDetailsList[
Une liste de commits
CommitDetailsList{
sha	chaîne
Le commit SHA
url	chaîne
L'URL du commit
commettre	{
message	chaîne
Message de validation
auteur	{
rendez-vous amoureux	chaîne
Date et heure du commit
prénom	chaîne
Nom de l'auteur
email	chaîne
Courriel de l'auteur

}
}
} ]
RepoConfig{
type *	chaîne
Type de référentiel
état *	chaîne
Etat de la configuration
Enum:
[ non autorisé, inactif, actif ]
repo_url	chaîne
URL du référentiel
identifiant	chaîne
Identifiant du référentiel
}
RepoConfigs[
Une liste de configurations de repo
RepoConfigs{
type *	chaîne
Type de référentiel
état *	chaîne
Etat de la configuration
Enum:
[ non autorisé, inactif, actif ]
repo_url	chaîne
URL du référentiel
identifiant	chaîne
Identifiant du référentiel
} ]
RepoInfo{
repo_url *	chaîne
L'URL du référentiel
}
XcodeVersions[
Une liste de versions de Xcode
XcodeVersions{
la description:	
La version Xcode
prénom	chaîne
Le nom de la version
actuel	booléen
Si le Xcode est le dernier stable
} ]
XcodeVersion{
la description:	
La version Xcode
prénom	chaîne
Le nom de la version
actuel	booléen
Si le Xcode est le dernier stable
}
MonoVersions[
Une liste de versions Mono
MonoVersions{
la description:	
La version Mono
prénom	chaîne
Le nom de la version
actuel	booléen
Si le Mono est la dernière stable
} ]
MonoVersion{
la description:	
La version Mono
prénom	chaîne
Le nom de la version
actuel	booléen
Si le Mono est la dernière stable
}
XamarinSDKBundles[
Une liste de bundles SDK Xamarin
XamarinSDKBundles{
la description:	
Le bundle Xamarin SDK
monoVersion	chaîne
La version Mono
sdkBundle	chaîne
La version du SDK Xamarin
actuel	booléen
Si le SDK est le dernier stable
} ]
XamarinSDKBundle{
la description:	
Le bundle Xamarin SDK
monoVersion	chaîne
La version Mono
sdkBundle	chaîne
La version du SDK Xamarin
actuel	booléen
Si le SDK est le dernier stable
}
Construit[
Une liste de builds
Builds{
id *	nombre entier 
minimum : 0 
exclusiveMinimum : true
L'ID de construction
buildNumber *	chaîne
Le numéro de build
queueTime *	chaîne ($ dateTime )
L'heure de la mise en file d'attente de la génération
Heure de début	chaîne ($ dateTime )
L'heure du début de la construction
finishTime	chaîne ($ dateTime )
L'heure de la fin de la construction
lastChangedDate	chaîne ($ dateTime )
L'heure à laquelle l'état de construction a été modifié pour la dernière fois
statut *	chaîne
L'état de construction
résultat *	chaîne
Le résultat de la construction
sourceBranch *	chaîne
Le nom de la branche source
sourceVersion *	chaîne
La source SHA
} ]
BuildParams{
sourceVersion	exemple de chaîne : 1d71331f19e6830dbf99aa2c53cb264e4a490bab
Version à construire qui représente la référence de validation Git complète
déboguer	booléen
Exécuter la construction en mode débogage
}
Construire{
id *	nombre entier 
minimum : 0 
exclusiveMinimum : true
L'ID de construction
buildNumber *	chaîne
Le numéro de build
queueTime *	chaîne ($ dateTime )
L'heure de la mise en file d'attente de la génération
Heure de début	chaîne ($ dateTime )
L'heure du début de la construction
finishTime	chaîne ($ dateTime )
L'heure de la fin de la construction
lastChangedDate	chaîne ($ dateTime )
L'heure à laquelle l'état de construction a été modifié pour la dernière fois
statut *	chaîne
L'état de construction
résultat *	chaîne
Le résultat de la construction
sourceBranch *	chaîne
Le nom de la branche source
sourceVersion *	chaîne
La source SHA
}
BuildPatch{
statut	chaîne
Le statut de construction; utilisé pour annuler les builds

Enum:
[ annuler ]
}
BuildLog{
valeur	[ chaîne ]
}
Demande de distribution{
distributionGroupId *	chaîne
Un ID de groupe de distribution ou un ID de groupe de magasins
notes de version	chaîne
Les notes de publication
}
DistributionResponse{
statut	chaîne
Statut de la demande
upload_id	chaîne
Un identifiant unique du téléchargement
}
BuildServiceStatus{
statut	chaîne
un service	chaîne
message	chaîne
url	chaîne
valable jusque	entier
os	chaîne
}
BuildAgentQueue{
file d'attente *	chaîne
}
ValidationErrorResponse{
id *	chaîne
code *	chaîne
message *	chaîne
}
BuildAgentQueuesResponse[
Une liste de files d'attente configurées dans les définitions de build
BuildAgentQueuesResponse{
la description:	
File d'attente configurée dans la définition de construction
buildDefinition	chaîne
Nom de la définition de construction
prénom	chaîne
Nom de la file d'attente
} ]
BuildAgentQueueResponse{
la description:	
File d'attente configurée dans la définition de construction
buildDefinition	chaîne
Nom de la définition de construction
prénom	chaîne
Nom de la file d'attente
}
AgentQueuesResponse[
Une liste de files d'attente d'agents
AgentQueuesResponse{
la description:	
File d'attente
identifiant	entier
prénom	chaîne
} ]
AgentQueueResponse{
la description:	
File d'attente
identifiant	entier
prénom	chaîne
}
AppBuildFeatures[
Une liste de fonctionnalités prises en charge
AppBuildFeatures{
la description:	
fonctionnalité prise en charge
prénom	chaîne
valeur	booléen
} ]
AppBuildFeature{
la description:	
fonctionnalité prise en charge
prénom	chaîne
valeur	booléen
}
FileValidationDetails{
la description:	
Détails supplémentaires requis pour la validation du fichier
p12password *	chaîne
certificateUploadId	chaîne
}
BuildConcurrencyResponse{
la description:	
Nombre de pipelines
quantité	nombre
Le nombre de pipelines défini par le plan de facturation
commis_quantité	nombre
Le nombre de pipelines engagés, qui peut être égal ou supérieur au nombre figurant dans le plan de facturation

}
TesterAppWithReleaseResponse{
identifiant	chaîne
L'identifiant unique (UUID) de l'application

Libération	TesterAppRelease{
la description:	
Réponse pour obtenir une liste de versions dans un groupe de distribution
identifiant	entier
ID identifiant cette version unique.
version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
taille *	entier
La taille de la version en octets.

install_url	chaîne
Le href requis pour installer une version sur un appareil mobile. Sur les appareils iOS sera préfixé avecitms-services://?action=download-manifest&url=

notes de version	chaîne
Les notes de publication de la version.

}
prénom	chaîne
Le nom de l'application

Afficher un nom	chaîne
Nom d'affichage de l'application

la description	chaîne
La description de l'application
icon_url	chaîne
Une URL vers l'icône de l'application

os	chaîne
L'os de l'application.

propriétaire	{
la description:	
Les informations sur le propriétaire de l'application

identifiant	chaîne
L'identifiant unique (UUID) du propriétaire

avatar_url	chaîne
L'URL de l'avatar du propriétaire
Afficher un nom	chaîne
Le nom d'affichage du propriétaire

email	chaîne
L'adresse e-mail du propriétaire

prénom	chaîne
Le nom unique utilisé pour identifier le propriétaire
type	chaîne
Le type de propriétaire. Peut être soit 'org' soit 'user'

Enum:
[ org, utilisateur ]
}
}
TesterAppRelease{
la description:	
Réponse pour obtenir une liste de versions dans un groupe de distribution
identifiant	entier
ID identifiant cette version unique.
version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
taille *	entier
La taille de la version en octets.

install_url	chaîne
Le href requis pour installer une version sur un appareil mobile. Sur les appareils iOS sera préfixé avecitms-services://?action=download-manifest&url=

notes de version	chaîne
Les notes de publication de la version.

}
SendNotificationRequest{
userIds *	[
liste d'utilisateurs pour envoyer une notification par e-mail
chaîne ]
emailContents *	{
la description:	
dernier contenu d'e-mail
release_id	chaîne
nom de l'application	chaîne
Plate-forme	chaîne
construire	chaîne
version	chaîne
install_link *	chaîne
}
}
UserInteractionMetricsResponse{
la description:	
Réponse pour récupérer les métriques d'interaction de l'utilisateur.
less_than_100_apps	booléen
vérifier si l'utilisateur a moins de 100 applications.
a_more_than_1_release	booléen
vérifier si l'ensemble des applications de l'utilisateur a plus de 1 versions.

}
ReleaseUpdateResponse{
la description:	
Réponse pour la mise à jour d'une version
mandatory_update	booléen
notes de version	chaîne
provisioning_status_url	chaîne
destinations	[{
identifiant	chaîne
prénom	chaîne
} ]
}
ReleaseProvisionResponse{
la description:	
Réponse pour l'approvisionnement d'une version
status_url	chaîne
L'URL pour vérifier le statut de provisionnement.
}
PrivateReleaseDetailsResponse{
la description:	
Détails d'une version téléchargée
identifiant	entier
ID identifiant cette version unique.
statut	chaîne
OBSOLÈTE. Sera supprimé dans la prochaine version. Le concept de disponibilité est maintenant remplacé par distribué. Toute version «disponible» sera associée au groupe de distribution par défaut d'une application. 

L'état de libération. 

disponible : la version téléchargée a été distribuée. 

indisponible : la version téléchargée n'est pas visible pour l'utilisateur.

Enum:
[ disponible, indisponible ]
nom de l'application	chaîne
Le nom de l'application (extrait de la version téléchargée).

app_display_name	chaîne
Nom d'affichage de l'application

version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 
Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 
Pour Android: android: versionName à partir de AppManifest.xml.

notes de version	chaîne
Les notes de publication de la version.

Provisioning_profile_name	chaîne
Le nom du profil d'approvisionnement de la version.

Provisioning_profile_type	chaîne
Le type du profil d'approvisionnement pour la version de l'application demandée.
Enum:
[ adhoc, entreprise, autre ]
is_provisioning_profile_syncing	booléen
Un indicateur qui détermine si le profil de provisionnement de la version est toujours extrait ou non.

Taille	entier
La taille de la version en octets.

min_os	chaîne
Le système d'exploitation requis minimum de la version.

device_family	chaîne
La famille de périphériques de la version.

android_min_api_level	chaîne
Le niveau d'API Android minimum requis pour la version.

bundle_identifier	chaîne
L'identifiant du bundle d'applications.
empreinte digitale	chaîne
MD5 somme de contrôle de la version binaire.
uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
download_url	chaîne
L'URL qui héberge le binaire pour cette version.
app_icon_url	chaîne
Une URL vers l'icône de l'application

install_url	chaîne
Le href requis pour installer une version sur un appareil mobile. Sur les appareils iOS sera préfixé avecitms-services://?action=download-manifest&url=

distribution_group_id	chaîne
la destination où la version est distribuée
publishing_status	chaîne
le statut de publication de la version distribuée
destination_type	chaîne
Le type de destination 

group : la version distribuée aux groupes internes et aux groupes de distribution sera renvoyée. 

store : la version distribuée aux magasins externes et les détails de distribution_stores seront retournés.

Enum:
[ groupe, magasin ]
}
PrivateBasicReleaseDetailsResponse{
la description:	
Informations de base sur une version pour apis privées
identifiant	entier
ID identifiant cette version unique.
version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
distribution_group_id	chaîne
l'ID de destination de la distribution où il est distribué.
destination_type	chaîne
Le type de destination 

group : la version distribuée aux groupes internes et aux groupes de distribution sera renvoyée. 

store : la version distribuée aux magasins externes et les détails de distribution_stores seront retournés.

Enum:
[ groupe, magasin ]
is_latest	booléen
Indique s'il s'agit de la dernière version du groupe.
}
DistributionGroupReleasesResponse[
Réponse pour obtenir une liste de versions dans un groupe de distribution
DistributionGroupReleasesResponse{
la description:	
Réponse pour obtenir une liste de versions dans un groupe de distribution
identifiant	entier
ID identifiant cette version unique.
version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
} ]
DistributionGroupRelease{
la description:	
Réponse pour obtenir une liste de versions dans un groupe de distribution
identifiant	entier
ID identifiant cette version unique.
version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
}
BasicReleaseDetailsResponse{
la description:	
Informations de base sur une version
identifiant	entier
ID identifiant cette version unique.
version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
destination_type	chaîne
OBSOLÈTE. Sera supprimé dans la prochaine version. Le type de destination 

group : la version distribuée aux groupes internes et aux groupes de distribution sera renvoyée. 

store : la version distribuée aux magasins externes et les détails de distribution_stores seront retournés.

Enum:
[ groupe, magasin ]
distribution_groups	[
OBSOLÈTE. Sera supprimé dans la prochaine version. Une liste des groupes de distribution associés à cette version.
DistributionGroup{ ... } ]
distribution_stores	[
OBSOLÈTE. Sera supprimé dans la prochaine version. Une liste des magasins de distribution associés à cette version.
DistributionStore{ ... } ]
destinations	[
Une liste de groupes de distribution ou de magasins.
Destination{ ... } ]
}
ReleaseDetailsResponse{
la description:	
Détails d'une version téléchargée
identifiant	entier
ID identifiant cette version unique.
nom de l'application	chaîne
Le nom de l'application (extrait de la version téléchargée).

app_display_name	chaîne
Nom d'affichage de l'application

version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 
Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 
Pour Android: android: versionName à partir de AppManifest.xml.

notes de version	chaîne
Les notes de publication de la version.

Provisioning_profile_name	chaîne
Le nom du profil d'approvisionnement de la version.

Provisioning_profile_type	chaîne
Le type du profil d'approvisionnement pour la version de l'application demandée.
Enum:
[ adhoc, entreprise, autre ]
is_provisioning_profile_syncing	booléen
Un indicateur qui détermine si le profil de provisionnement de la version est toujours extrait ou non.

Taille	entier
La taille de la version en octets.

min_os	chaîne
Le système d'exploitation requis minimum de la version.

device_family	chaîne
La famille de périphériques de la version.

android_min_api_level	chaîne
Le niveau d'API Android minimum requis pour la version.

bundle_identifier	chaîne
L'identifiant du bundle d'applications.
empreinte digitale	chaîne
MD5 somme de contrôle de la version binaire.
uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
download_url	chaîne
L'URL qui héberge le binaire pour cette version.
app_icon_url	chaîne
Une URL vers l'icône de l'application

install_url	chaîne
Le href requis pour installer une version sur un appareil mobile. Sur les appareils iOS sera préfixé avecitms-services://?action=download-manifest&url=

destination_type	chaîne
OBSOLÈTE. Sera supprimé dans la prochaine version. Le type de destination 

group : la version distribuée aux groupes internes et aux groupes de distribution sera renvoyée. 

store : la version distribuée aux magasins externes et les détails de distribution_stores seront retournés.

Enum:
[ groupe, magasin ]
distribution_groups	[
OBSOLÈTE. Sera supprimé dans la prochaine version. Une liste des groupes de distribution associés à cette version.
DistributionGroupWithoutIsLatest{
identifiant	chaîne
ID identifiant un groupe de distribution unique.
prénom	chaîne
Un nom identifiant un groupe de distribution unique.
} ]
distribution_stores	[
OBSOLÈTE. Sera supprimé dans la prochaine version. Une liste des magasins de distribution associés à cette version.
DistributionStoreWithoutIsLatest{
identifiant	chaîne
ID identifiant un magasin de distribution unique.
prénom	chaîne
Un nom identifiant un magasin de distribution unique.
type	chaîne
type de magasin de distribution actuellement le type de magasins peut être intune, googleplay ou windows.

Enum:
[ intune, googleplay, windows ]
publishing_status	chaîne
l'état de publication de la version dans le magasin.
} ]
destinations	[
Une liste de groupes de distribution ou de magasins.
Destination{
la description:	
Un identifiant unique pour une destination. Une destination peut être identifiée par un ID (guid) ou par un nom. DestinationId encapsule les deux options. Une destination peut être un groupe de distribution ou un magasin.

prénom	chaîne
Nom d'un groupe de distribution / magasin de distribution. La version sera associée à ce groupe de distribution ou magasin. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

identifiant	chaîne
Id d'un groupe de distribution / magasin. La version sera associée à ce groupe / magasin de distribution. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

is_latest	booléen
La version contenant est-elle la dernière dans ce magasin de distribution?
type	chaîne
type de magasin de distribution actuellement le type de magasins peut être intune, googleplay ou windows.

Enum:
[ intune, googleplay, windows ]
publishing_status	chaîne
l'état de publication de la version dans le magasin.
destination_type	chaîne
La destination peut être un magasin ou un groupe.
Enum:
[ groupe, magasin ]
} ]
is_udid_provisioned	booléen
Dans les appels qui autorisent le passage udiddans la chaîne de requête, cette valeur contiendra l'état d'approvisionnement de cet UDID dans cette version. Sera ignoré pour les plates-formes non iOS.

can_resign	booléen
Dans les appels qui autorisent la transmission udiddans la chaîne de requête, cette valeur détermine si une version peut être re-signée. Lorsque cela est vrai, après un nouveau signe, le testeur sera en mesure d'installer la version de ses appareils enregistrés. Ne sera pas retourné pour les plates-formes non-iOS.

}
ReleaseUploadBeginResponse{
la description:	
Une réponse contenant des informations relatives au démarrage d'un processus de téléchargement de version
upload_id *	chaîne
L'ID du téléchargement en cours
upload_url *	chaîne
L'URL où le client doit télécharger la version vers
asset_id	chaîne
En aperçu, l'ID du téléchargement en cours

asset_domain	chaîne
En aperçu, l'URL du téléchargement en cours

asset_token	chaîne
En aperçu, le jeton pour le téléchargement en cours

}
GDPRValidationRequest{
la description:	
Une requête contenant un ensemble d'ID de version à valider
release_ids *	[
une liste des ID de version à valider
nombre entier ]
}
ReleaseUploadBeginRequest{
la description:	
Une demande contenant des informations relatives au lancement d'un processus de téléchargement de version
release_id	nombre
L'ID de la version.
}
ReleaseUploadEndRequest{
la description:	
Une demande contenant des informations relatives à l'achèvement d'un processus de téléchargement de version
statut *	chaîne
L'opération souhaitée pour le téléchargement
Enum:
[ commis, avorté ]
}
ReleaseUploadEndResponse{
la description:	
Une réponse contenant des informations sur la version téléchargée.
release_id	nombre
L'ID de la version.
release_url	chaîne
Une URL vers la nouvelle version. Si le téléchargement a été abandonné sera nul.
}
ReleaseCreateRequest{
la description:	
Une requête contenant des informations pour la création d'une version.
telechargé par	chaîne
L'utilisateur qui a téléchargé la version.
nom *	chaîne
Le nom d'affichage de l'application, extrait de la construction.

version *	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 

Pour Android: android: versionCode à partir de AppManifest.xml.

build_version *	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 

Pour Android: android: versionName à partir de AppManifest.xml.

identifiant unique *	chaîne
L'identifiant du bundle de l'application.

minimum_os_version *	chaîne
Le système d'exploitation requis minimum de la version.

device_family	chaîne
La famille de périphériques de la version.

langues	[
Les langues prises en charge par la version.
chaîne ]
empreinte digitale *	chaîne
MD5 somme de contrôle de la version binaire.
taille *	entier
La taille de la version en octets.

package_url *	chaîne
L'URL du binaire de la version.

icon_url	chaîne
L'URL de l'icône de la version.

ipa_uuids	[
Une liste d'UUID pour les architectures pour une application iOS.
ArchIdentifier{
la description:	
Un objet contenant un UUID pour une architecture pour une application iOS.
architecture *	chaîne
L'architecture à laquelle appartient l'UUID, à savoir armv7 ou arm64.

uuid *	chaîne ($ uuid )
L'identifiant unique
} ]
disposition	ProvisioningProfile{
la description:	
Un objet contenant des informations sur un profil d'approvisionnement iOS.
nom *	chaîne
Le nom du profil d'approvisionnement.
identifiant_application *	chaîne
L'identifiant de l'application
team_identifier *	chaîne
L'identifiant de l'équipe
profile_type *	chaîne
Enum:
Tableau [ 3 ]
expired_at *	chaîne ($ date-heure )
La date d'expiration du profil au format RFC 3339, soit 2017-07-21T17: 32: 28Z

udids	[ chaîne
Un UDID d'un périphérique provisionné.
]
}
appex_provisioning_profiles	[
Profils d'approvisionnement d'extension d'application iOS inclus dans la version.
ProvisioningProfile{ ... } ]
}
ReleaseCreateResponse{
la description:	
La réponse de l'API de création de version qui contient uniquement l'ID distinct de la version créée.

release_distinct_id *	nombre
L'ID distinct de la version.
}
ReleaseUpdateRequest{
la description:	
Une demande contenant des informations pour mettre à jour une version.
nom_groupe_distribution	chaîne
OBSOLÈTE. Sera supprimé dans les prochaines versions - utilisez plutôt les destinations. Nom d'un groupe de distribution La version sera associée à ce groupe de distribution. Si le groupe de distribution n'existe pas, 400 est renvoyé. Si le nom et l'identifiant du groupe de distribution sont tous les deux transmis, l'identifiant a la priorité.

distribution_group_id	chaîne
OBSOLÈTE. Sera supprimé dans les prochaines versions - utilisez plutôt les destinations. Id d'un groupe de distribution. La version sera associée à ce groupe de distribution. Si le groupe de distribution n'existe pas, 400 est renvoyé. Si le nom et l'identifiant du groupe de distribution sont tous les deux transmis, l'identifiant a la priorité.

nom_destination	chaîne
OBSOLÈTE. Sera supprimé dans les prochaines versions - utilisez plutôt les destinations. Nom d'une destination La version sera associée à cette destination. Si la destination n'existe pas, un 400 est renvoyé. Si le nom et l'identifiant du groupe de distribution sont tous les deux transmis, l'identifiant a la priorité.

destination_id	chaîne
OBSOLÈTE. Sera supprimé dans les prochaines versions - utilisez plutôt les destinations. Id d'une destination La version sera associée à cette destination. Si la destination n'existe pas, un 400 est renvoyé. Si le nom de la destination et l'identifiant sont passés, l'identifiant est prioritaire.

destination_type	chaîne
Non utilisé plus.
notes de version	chaîne
Notes de publication pour cette version.
mandatory_update	booléen
Un booléen qui détermine si cette version doit être une mise à jour obligatoire ou non.
destinations	[
Distribuez cette version dans la liste de destinations suivante (groupes de magasins ou groupes de distribution).

DestinationId{
la description:	
Un identifiant unique pour une destination. Une destination peut être identifiée par un ID (guid) ou par un nom. DestinationId encapsule les deux options. Une destination peut être un groupe de distribution ou un magasin.

prénom	chaîne
Nom d'un groupe de distribution / magasin de distribution. La version sera associée à ce groupe de distribution ou magasin. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

identifiant	chaîne
Id d'un groupe de distribution / magasin. La version sera associée à ce groupe / magasin de distribution. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

} ]
}
DestinationId{
la description:	
Un identifiant unique pour une destination. Une destination peut être identifiée par un ID (guid) ou par un nom. DestinationId encapsule les deux options. Une destination peut être un groupe de distribution ou un magasin.

prénom	chaîne
Nom d'un groupe de distribution / magasin de distribution. La version sera associée à ce groupe de distribution ou magasin. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

identifiant	chaîne
Id d'un groupe de distribution / magasin. La version sera associée à ce groupe / magasin de distribution. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

}
Destination{
la description:	
Un identifiant unique pour une destination. Une destination peut être identifiée par un ID (guid) ou par un nom. DestinationId encapsule les deux options. Une destination peut être un groupe de distribution ou un magasin.

prénom	chaîne
Nom d'un groupe de distribution / magasin de distribution. La version sera associée à ce groupe de distribution ou magasin. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

identifiant	chaîne
Id d'un groupe de distribution / magasin. La version sera associée à ce groupe / magasin de distribution. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

is_latest	booléen
La version contenant est-elle la dernière dans ce magasin de distribution?
type	chaîne
type de magasin de distribution actuellement le type de magasins peut être intune, googleplay ou windows.

Enum:
[ intune, googleplay, windows ]
publishing_status	chaîne
l'état de publication de la version dans le magasin.
destination_type	chaîne
La destination peut être un magasin ou un groupe.
Enum:
[ groupe, magasin ]
}
PrivateReleaseUpdateRequest{
la description:	
Une demande contenant des informations pour mettre à jour une version.
publishing_status	chaîne
Le statut de publication du magasin.
Enum:
[ Échec, traitement, soumis ]
}
DistributionGroup{
la description:	
Un identifiant unique pour une destination. Une destination peut être identifiée par un ID (guid) ou par un nom. DestinationId encapsule les deux options. Une destination peut être un groupe de distribution ou un magasin.

prénom	chaîne
Nom d'un groupe de distribution / magasin de distribution. La version sera associée à ce groupe de distribution ou magasin. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

identifiant	chaîne
Id d'un groupe de distribution / magasin. La version sera associée à ce groupe / magasin de distribution. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

is_latest	booléen
La version contenant est la dernière version de ce groupe de distribution.
}
DistributionGroupWithoutIsLatest{
identifiant	chaîne
ID identifiant un groupe de distribution unique.
prénom	chaîne
Un nom identifiant un groupe de distribution unique.
}
DistributionStore{
la description:	
Un identifiant unique pour une destination. Une destination peut être identifiée par un ID (guid) ou par un nom. DestinationId encapsule les deux options. Une destination peut être un groupe de distribution ou un magasin.

prénom	chaîne
Nom d'un groupe de distribution / magasin de distribution. La version sera associée à ce groupe de distribution ou magasin. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

identifiant	chaîne
Id d'un groupe de distribution / magasin. La version sera associée à ce groupe / magasin de distribution. Si le groupe / magasin de distribution n'existe pas, 400 est renvoyé. Si le nom et le nom du groupe de distribution / magasin sont transmis, l'identifiant prend le pas.

is_latest	booléen
La version contenant est-elle la dernière dans ce magasin de distribution?
type	chaîne
type de magasin de distribution actuellement le type de magasins peut être intune, googleplay ou windows.

Enum:
[ intune, googleplay, windows ]
publishing_status	chaîne
l'état de publication de la version dans le magasin.
}
DistributionStoreWithoutIsLatest{
identifiant	chaîne
ID identifiant un magasin de distribution unique.
prénom	chaîne
Un nom identifiant un magasin de distribution unique.
type	chaîne
type de magasin de distribution actuellement le type de magasins peut être intune, googleplay ou windows.

Enum:
[ intune, googleplay, windows ]
publishing_status	chaîne
l'état de publication de la version dans le magasin.
}
ArchIdentifier{
la description:	
Un objet contenant un UUID pour une architecture pour une application iOS.
architecture *	chaîne
L'architecture à laquelle appartient l'UUID, à savoir armv7 ou arm64.

uuid *	chaîne ($ uuid )
L'identifiant unique
}
Profil d'approvisionnement{
la description:	
Un objet contenant des informations sur un profil d'approvisionnement iOS.
nom *	chaîne
Le nom du profil d'approvisionnement.
identifiant_application *	chaîne
L'identifiant de l'application
team_identifier *	chaîne
L'identifiant de l'équipe
profile_type *	chaîne
Enum:
[ adhoc, entreprise, autre ]
expired_at *	chaîne ($ date-heure )
La date d'expiration du profil au format RFC 3339, soit 2017-07-21T17: 32: 28Z

udids	[ chaîne
Un UDID d'un périphérique provisionné.
]
}
ProvisioningProfileResponse{
la description:	
Une réponse contenant des informations sur un profil d'approvisionnement iOS.
Provisioning_profile_type *	chaîne
Enum:
[ adhoc, entreprise, autre ]
udids	[ chaîne
Un UDID d'un périphérique provisionné.
]
Provisioning_profile_name	chaîne
Le nom du profil d'approvisionnement.
team_identifier	chaîne
L'identifiant de l'équipe
provisioning_bundle_id	chaîne
L'identifiant du bundle associé au profil.
appex_profiles	[
Tableau de profils de provisionnement pour toutes les extensions d'application
{
} ]
}
ReleaseUpdateError{
code *	chaîne
Enum:
[ BadRequest, Conflict, NotAcceptable, NotFound, InternalServerError, Non autorisé, TooManyRequests ]
message *	chaîne
notes de version	chaîne
mandatory_update	booléen
destinations	[ DestinationError{ ... } ]
}
DestinationError{
code	chaîne
Codes d'erreur: 

invalid_store_secrets : Lors de la distribution au magasin, les secrets fournis pour le stockage ne sont pas valides. 

store_release_bad_request : Les détails de la publication du package pour le magasin ne sont pas fournis. 

store_release_unauthorized : L'utilisateur n'est pas autorisé à publier pour stocker en raison d'informations d'identification de développeur non valides. 

store_release_forbidden : Publier en magasin est interdit en raison de conflits / d'erreurs dans la version finale et dans la version existante du magasin. 

store_release_not_found : L'application avec le nom de package donné est introuvable dans le magasin. 

store_release_not_available : La version n'est pas disponible. 

Erreur Interne du ServeurÉchec de la distribution vers une destination en raison d'une erreur interne du serveur.

message	chaîne
identifiant	chaîne
prénom	chaîne
}
AutoProvisioningConfigRequest{
la description:	
Une requête contenant des informations pour la création d'une configuration Auto Provisioning.
list list list list list list list list list list list list list list list list list list list list list 21 <br>	chaîne
Une clé pour un secret dans le magasin client-credential-store. apple_developer_account fait référence au compte développeur de l'utilisateur utilisé pour se connecter à https://developer.apple.com . Normalement, l'email de l'utilisateur.

apple_distribution_certificate_key	chaîne
Une clé pour un secret dans le magasin client-credential-store. distribution_certificate fait référence au certificat du client (qui contient la clé privée) qui sera utilisé pour signer l'application.

allow_auto_provisioning	booléen
Lorsque true active le provisionnement automatique

}
AutoProvisioningConfigResponse{
la description:	
Une réponse de l'API contenant des informations pour une configuration Auto Provisioning.
identifiant	nombre
L'identifiant de la config.
app_id	chaîne
L'identifiant de l'application
destination_id	chaîne
L'identifiant de la destination.
list list list list list list list list list list list list list list list list list list list list list 21 <br>	chaîne
Une clé pour un secret dans le magasin client-credential-store. apple_developer_account fait référence au compte développeur de l'utilisateur utilisé pour se connecter à https://developer.apple.com . Normalement, l'email de l'utilisateur.

apple_distribution_certificate_key	chaîne
Une clé pour un secret dans le magasin client-credential-store. distribution_certificate fait référence au certificat du client (qui contient la clé privée) qui sera utilisé pour signer l'application.

allow_auto_provisioning	booléen
Lorsque true active le provisionnement automatique

}
AnalyticsReleasesResponse{
communiqués	[ AnalyticsReleasesParameter{
release_id *	entier
ID de version
distribution_group_id *	chaîne
ID du groupe de distribution
user_id *	chaîne ($ uuid )
identifiant d'utilisateur
} ]
}
AnalyticsReleasesParameter{
release_id *	entier
ID de version
distribution_group_id *	chaîne
ID du groupe de distribution
user_id *	chaîne ($ uuid )
identifiant d'utilisateur
}
DeviceConfigurationResponse{
la description:	
Une réponse contenant le blob binaire entièrement codé pour un mobileconfig
data_url *	chaîne
Une URL de données contenant un profil mobileconfig signé
}
DeviceInfoRequest{
la description:	
Les informations pour un seul appareil iOS
udid *	chaîne
L'identifiant unique de l'appareil
modèle *	chaîne
L'identifiant du modèle de l'appareil, au format iDeviceM, N

os_build	chaîne
Le numéro de build de la dernière version connue du système d'exploitation exécutée sur l'appareil
os_version	chaîne
La dernière version connue du système d'exploitation s'exécutant sur l'appareil
en série	chaîne
Le numéro de série de l'appareil. Toujours vide ou indéfini à l'heure actuelle.

Imei	chaîne
Numéro d'identité de l'appareil mobile international de l'appareil. Toujours vide ou indéfini à l'heure actuelle.

owner_id	chaîne
L'ID utilisateur du propriétaire de l'appareil.
}
DeviceInfoResponse{
la description:	
Les informations pour un seul appareil iOS
udid *	chaîne
L'identifiant unique de l'appareil
modèle *	chaîne
L'identifiant du modèle de l'appareil, au format iDeviceM, N

nom_périphérique *	chaîne
La description de l'appareil, au format "iPhone 7 Plus (A1784)"

full_device_name	chaîne
Une combinaison du nom du modèle de l'appareil et du nom du propriétaire.
os_build *	chaîne
La dernière version connue du système d'exploitation s'exécutant sur l'appareil
os_version *	chaîne
La dernière version connue du système d'exploitation s'exécutant sur l'appareil
en série	chaîne
Le numéro de série de l'appareil. Toujours vide ou indéfini à l'heure actuelle.

Imei	chaîne
Numéro d'identité de l'appareil mobile international de l'appareil. Toujours vide ou indéfini à l'heure actuelle.

owner_id	chaîne
L'ID utilisateur du propriétaire de l'appareil.
statut *	chaîne
L'état d'approvisionnement de l'appareil.
registered_at	chaîne
Horodatage du moment où l'appareil a été enregistré au format ISO.
}
ResignStatus{
la description:	
Le statut de l'opération de démission.
statut *	chaîne
Le statut de la démission
code d'erreur	chaîne
Code d'erreur pour toute erreur survenue lors de l'opération de démission.
Message d'erreur	chaîne
Message d'erreur pour toute erreur survenue lors de l'opération de démission.
}
PublierDevicesRequest{
la description:	
L'information d'édition.
Nom d'utilisateur	chaîne
Le nom d'utilisateur du compte de développeur Apple pour publier les appareils.
mot de passe	chaîne
Mot de passe du compte développeur Apple pour la publication des appareils.
account_service_connection_id	chaîne
Le service_connection_id des informations d'identification Apple stockées au lieu du nom d'utilisateur, mot de passe.

publish_all_devices	booléen
Lorsque ce paramètre est défini sur true, tous les périphériques non provisionnés seront publiés sur le compte développeur Apple. Si la valeur est false, seuls les appareils fournis seront publiés sur le compte du développeur Apple.

dispositifs	[
Tableau d'UDID de périphérique à publier sur le compte de développeur Apple.

chaîne ]
}
PublierDevicesResponse{
la description:	
Les informations pour un seul appareil iOS
profile_file_name	chaîne
Le nom de fichier pour le profil d'approvisionnement.
profiles_zip_base64 *	chaîne
Les profils de provisioning mis à jour sont codés en base64.
}
AppleLoginRequest{
la description:	
Informations d'identification Apple requises pour se connecter au portail des développeurs Apple
nom d'utilisateur *	chaîne
Le nom d'utilisateur du compte développeur Apple.
mot de passe *	chaîne
Le mot de passe pour le compte du développeur Apple.
team_identifier	chaîne
Identifiant de l'équipe à utiliser lors de la connexion.
biscuit	chaîne
Le cookie de session de 30 jours pour les comptes protégés par l'authentification multifacteur.

}
AppleLoginResponse{
la description:	
Indique si la connexion a réussi.
réussi	booléen
Vrai lorsque la connexion a réussi.
}
AppleMutifactorLoginRequest{
la description:	
Informations d'identification Apple requises pour se connecter au portail des développeurs Apple
nom d'utilisateur *	chaîne
Le nom d'utilisateur du compte développeur Apple.
code d'authentification *	chaîne
Ceci est le OTP à six chiffres utilisé pour compléter l'authentification multi-facteurs

}
AppleMultifactorLoginResponse{
la description:	
La réponse de l'identifiant Multifactor Ceci est un jeton de session de 30 jours généré par Apple.
Nom d'utilisateur	chaîne
le compte du développeur Apple.
biscuit	chaîne
Le jeton de session de 30 jours généré par Apple après s'être connecté avec succès avec l'authentification multifacteur.

expire	chaîne
La date d'expiration du cookie généré par apple
}
ApplicationStatusRequest{
la description:	
Les informations nécessaires pour récupérer le statut d'une application
nom d'utilisateur *	chaîne
Le nom d'utilisateur du compte développeur Apple.
mot de passe *	chaîne
Le mot de passe pour le compte du développeur Apple.
bundle_identifier *	chaîne
Bundle Identifiant de l'application dans le portail Apple Itunes.
track_identifier *	chaîne
Identificateur de piste pour lequel le statut doit être récupéré.
build_version	chaîne
La version de build pour laquelle le statut en temps réel doit être récupéré.
team_identifier	chaîne
Identifiant de l'équipe à utiliser lors de la connexion.
train_version	chaîne
La version Train pour laquelle le statut doit être récupéré.
}
ApplicationStatusResponse{
la description:	
Les informations d'état du portail Itunes
version_type *	chaîne
Le type de version renvoyée (production / édition / vol d'essai).

version	chaîne
La version de l'application
}
ItunesAppsRequest{
la description:	
Les informations d'identification Apple avec nom d'utilisateur, mot de passe ou service_connection_id des informations d'identification stockées sont nécessaires avec team_identifier.

Nom d'utilisateur	chaîne
Le nom d'utilisateur du compte développeur Apple.
mot de passe	chaîne
Le mot de passe pour le compte du développeur Apple.
service_connection_id	chaîne
Le service_connection_id des informations d'identification Apple stockées au lieu du nom d'utilisateur, mot de passe.

team_identifier	chaîne
Identifiant de l'équipe à utiliser lors de la connexion.
biscuit	chaîne
Un cookie de session de 30 jours pour les comptes Apple protégés par 2FA.

}
ItunesTeamsRequest{
la description:	
Les informations d'identification Apple avec nom d'utilisateur, mot de passe ou service_connection_id des informations d'identification stockées sont nécessaires.

Nom d'utilisateur	chaîne
Le nom d'utilisateur du compte développeur Apple.
mot de passe	chaîne
Le mot de passe pour le compte du développeur Apple.
service_connection_id	chaîne
Le service_connection_id des informations d'identification Apple stockées au lieu du nom d'utilisateur, mot de passe.

}
ItunesTeamsResponse{
la description:	
Itunes équipes détails.
teamId	chaîne
ID de l'équipe Itunes.
Nom de l'équipe	chaîne
Nom de l'équipe Itunes
}
AllItunesAppsResponse{
la description:	
Itunes équipes détails.
identifiant Apple	chaîne
Apple ID pour l'ID de l'équipe de l'application.
bundle_id	chaîne
identifiant de l'application
prénom	chaîne
Nom de l'application
iconUrl	chaîne
URL de l'icône de l'application dans le magasin d'applications
}
AppleTestFlightGroupRequest{
la description:	
Détails d'Apple pour récupérer des groupes de vols d'essai à partir du Portail des développeurs Apple. transmettez apple_id ou bundle_identifier pour obtenir les groupes de test de vol. si les deux sont passés que apple_id aura la préférence

nom d'utilisateur *	chaîne
Le nom d'utilisateur du compte développeur Apple.
mot de passe *	chaîne
Le mot de passe pour le compte du développeur Apple.
identifiant Apple	chaîne
apple_id de l'application pour laquelle les groupes de test de vol doivent être récupérés.

bundle_identifier	chaîne
apple_id de l'application pour laquelle les groupes de test de vol doivent être récupérés.

team_identifier	chaîne
Identifiant de l'équipe à utiliser lors de la connexion.
biscuit	chaîne
Un cookie de session de 30 jours pour les comptes Apple protégés par 2FA.

}
AppleTestFlightGroupResponse{
la description:	
tester les détails du groupe de vol pour l'application.
identifiant	chaîne
id du groupe.
providerId	nombre
identifiant du fournisseur du groupe.
appAdamId	nombre
Apple ID du groupe.
prénom	chaîne
nom du groupe.
actif	booléen
vrai si le groupe est en état actif.
isInternalGroup	booléen
true si le groupe est un groupe interne.
}
DisponibilitéDuDevicesRequest{
la description:	
Informations d'identification Apple requises pour se connecter au portail de développeur Apple et accéder aux profils de configuration
Nom d'utilisateur	chaîne
Le nom d'utilisateur du compte développeur Apple.
mot de passe	chaîne
Le mot de passe pour le compte du développeur Apple.
service_connection_id	chaîne
Le service_connection_id des informations d'identification Apple stockées nom d'utilisateur, mot de passe.

}
DeviceAvailability{
la description:	
...
enregistré *	nombre
disponible *	nombre
maximum *	nombre
}
DisponibilitéDeSevicesRéponse{
la description:	
La disponibilité actuelle de l'appareil (enregistré, disponible et maxmimum) pour les iPhones, iPads, iPods et Montres de Apple Developer Portal

iphones *	DeviceAvailability{
la description:	
...
enregistré *	nombre
disponible *	nombre
maximum *	nombre
}
ipads *	DeviceAvailability{
la description:	
...
enregistré *	nombre
disponible *	nombre
maximum *	nombre
}
ipods *	DeviceAvailability{
la description:	
...
enregistré *	nombre
disponible *	nombre
maximum *	nombre
}
montres *	DeviceAvailability{
la description:	
...
enregistré *	nombre
disponible *	nombre
maximum *	nombre
}
}
UpdateDevicesRequest{
la description:	
Informations requises pour publier des appareils sur le compte de développeur Apple et démissionner de l'application.
release_id	nombre
Une fois fourni, mettra à jour la version fournie avec le nouvel ensemble de périphériques. Par défaut, la dernière version du groupe de distribution est utilisée lorsque cette propriété est omise. Si release_idest passé dans le chemin, il n'y a pas besoin de passer dans le corps aussi.

Nom d'utilisateur	chaîne
Le nom d'utilisateur du compte de développeur Apple pour publier les appareils.
mot de passe	chaîne
Mot de passe du compte développeur Apple pour la publication des appareils.
account_service_connection_id	chaîne
Le service_connection_id des informations d'identification Apple stockées au lieu du nom d'utilisateur, mot de passe.

p12_base64	chaîne
Le certificat à utiliser pour démissionner de l'application avec les profils d'approvisionnement mis à jour.
p12_service_connection_id	chaîne
Le service_connection_id du certificat Apple stocké au lieu de la valeur p12_base64.

p12_password	chaîne
Le certificat de mot de passe si nécessaire.
publish_all_devices	booléen
Lorsque ce paramètre est défini sur true, tous les périphériques non provisionnés seront publiés sur le compte développeur Apple. Si la valeur est false, seuls les appareils fournis seront publiés sur le compte du développeur Apple.

dispositifs	[
Tableau d'UDID de périphérique à publier sur le compte de développeur Apple.

chaîne ]
destinations	[
Tableau de groupes de distribution dont les périphériques doivent être approvisionnés.
{
prénom	chaîne
} ]
}
UpdateDevicesResponse{
la description:	
URL pouvant être utilisée pour vérifier l'état de l'opération de mise à jour des périphériques et des profils mis à jour.
status_url *	chaîne
URL pouvant être utilisée pour vérifier l'état de l'opération de mise à jour des périphériques.
}
UpdateResignStatusRequest{
la description:	
Met à jour le statut de la demande de démission
statut *	chaîne
L'état mis à jour pour la demande de démission.
code d'erreur	chaîne
Code d'erreur si une erreur s'est produite lors de l'opération de démission.
Message d'erreur	chaîne
Message d'erreur si une erreur s'est produite lors de l'opération de démission.
}
UpdateResignStatusResponse{
la description:	
URL pouvant être utilisée pour vérifier l'état de l'opération de mise à jour des périphériques et des profils mis à jour.
statut *	chaîne
Le statut.
profiles_zip_base64	chaîne
Un zip des profils de provisionnement mis à jour. Base64 codé.
}
DeviceRegistrationUrl{
la description:	
L'URL vers laquelle vous pouvez naviguer pour lancer le processus d'enregistrement de l'appareil.
registration_url *	chaîne
L'URL vers laquelle vous pouvez naviguer pour lancer le processus d'enregistrement de l'appareil.
}
StoresReleaseDetails{
la description:	
Détails d'une version téléchargée
identifiant	nombre
ID identifiant cette version unique.
statut	chaîne
OBSOLÈTE. Sera supprimé dans la prochaine version. Le concept de disponibilité est maintenant remplacé par distribué. Toute version «disponible» sera associée au groupe de distribution par défaut d'une application. 

L'état de libération. 

disponible : la version téléchargée a été distribuée. 

indisponible : la version téléchargée n'est pas visible pour l'utilisateur.

Enum:
[ disponible, indisponible ]
nom de l'application	chaîne
Le nom de l'application (extrait de la version téléchargée).

app_display_name	chaîne
Nom d'affichage de l'application

version	chaîne
La version de la version. 

Pour iOS: CFBundleVersion à partir de info.plist. 
Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 

Pour iOS: CFBundleShortVersionString à partir de info.plist. 
Pour Android: android: versionName à partir de AppManifest.xml.

notes de version	chaîne
Les notes de publication de la version.

Taille	nombre
La taille de la version en octets.

min_os	chaîne
Le système d'exploitation requis minimum de la version.

android_min_api_level	chaîne
Le niveau d'API Android minimum requis pour la version.

bundle_identifier	chaîne
L'identifiant du bundle d'applications.
empreinte digitale	chaîne
MD5 somme de contrôle de la version binaire.
uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
download_url	chaîne
L'URL qui héberge le binaire pour cette version.
install_url	chaîne
Le href requis pour installer une version sur un appareil mobile. Sur les appareils iOS sera préfixé avecitms-services://?action=download-manifest&url=

Enum:
[ groupe, magasin ]
distribution_stores	{
la description:	
une liste des magasins de distribution associés à cette version.
}
}
ExternalStoreRequest{
la description:	
ExternalStoreRequest
type	chaîne
Type de magasin
Enum:
[ googleplay, intune, windows, apple ]
prénom	chaîne
nom du magasin. En cas de googleplay, windows et Apple store, ceci est fixé à Production.

Piste	chaîne
piste du magasin. Peut être la production, alpha et beta pour googleplay. Peut être la production, testflight interne et testflight externe pour Apple Store. Peut être la production pour Windows Store.

Enum:
[ production, alpha, beta, testflight interne, testflight externe ]
intune_details	IntuneStoreRequest{
secret_json	IntuneSecretDetails{ ... }
public cible	IntuneTargetAudience{ ... }
app_category	IntuneAppCategory{ ... }
locataire	chaîne
ID du locataire du magasin intune
}
windows_details	WindowsStoreRequest{
secret_json	WindowsSecretDetails{ ... }
locataire	chaîne
ID du locataire auquel le compte d'utilisateur appartient
}
service_connection_id	chaîne
Id pour la connexion au service partagé. Dans le cas d'Apple AppStore, cette connexion sera utilisée pour créer et se connecter à Apple AppStore dans Mobile Center.

}
AppleMappingRequest{
la description:	
Type de demande de cartographie Apple
service_connection_id *	chaîne
Id pour la connexion au service partagé. Dans le cas d'Apple AppStore, cette connexion sera utilisée pour créer et se connecter à Apple AppStore dans Mobile Center.

identifiant Apple	chaîne
L'ID de l'application Apple dans apple store a priorité sur bundle_identifier lorsque les deux sont fournis

bundle_identifier	chaîne
Identificateur de paquet du paquet de pomme
team_identifier *	chaîne
ID de l'équipe associée à l'application dans Apple Store
}
AppleMappingResponse{
la description:	
Type de demande de cartographie Apple
app_id	chaîne
ID de l'application Apple dans Mobile Center
service_connection_id	chaîne
Id pour la connexion au service partagé. Dans le cas d'Apple AppStore, cette connexion sera utilisée pour créer et se connecter à Apple AppStore dans Mobile Center.

identifiant Apple	chaîne
ID de l'application de la pomme dans le magasin d'apple
team_identifier	chaîne
ID de l'équipe associée à l'application dans Apple Store
}
AppleTestFlightGroupsResponse{
la description:	
Type de réponse Apple Flight Group Groups
identifiant	chaîne
id du groupe.
providerId	nombre
identifiant du fournisseur du groupe.
identifiant Apple	nombre
Apple ID du groupe.
prénom	chaîne
nom du groupe.
}
PrivateCreateStoreRequest{
la description:	
créer le magasin via l'API privée. Utilisé par l'interface utilisateur
type	chaîne
Type de magasin
Enum:
Tableau [ 2 ]
prénom	chaîne
nom du magasin.
intune_details	PrivateIntuneStoreRequest{ ... }
}
WindowsStoreRequest{
secret_json	WindowsSecretDetails{ ... }
locataire	chaîne
ID du locataire auquel le compte d'utilisateur appartient
}
WindowsSecretDetails{
id_token	chaîne
le jeton d'identité de l'utilisateur
refresh_token	chaîne
le jeton d'actualisation pour l'utilisateur
refresh_token_expiry	chaîne
l'expiration du jeton d'actualisation
}
IntuneSecretDétails{
id_token	chaîne
le jeton d'identité de l'utilisateur
refresh_token	chaîne
le jeton d'actualisation pour l'utilisateur
refresh_token_expiry	chaîne
l'expiration du jeton d'actualisation
}
IntuneCategories{
odata.context	chaîne
le contexte
valeur	[...]
}
IntuneCategoryValue{
identifiant	chaîne
l'identifiant de la catégorie
Afficher un nom	chaîne
le nom d'affichage de la catégorie
lastModifiedDateTime	chaîne
date de modification pour la catégorie
}
IntuneGroups{
odata.context	chaîne
le contexte
valeur	[...]
}
IntuneGroupValue{
identifiant	chaîne
l'identifiant du groupe
Afficher un nom	chaîne
le nom d'affichage du groupe
}
IntuneGroup{
identifiant	chaîne
l'identifiant du groupe
Afficher un nom	chaîne
le nom d'affichage du groupe
securityEnabled	booléen
espèces si c'est un groupe de sécurité
}
CreateStoreSecretRequest{
secret_json	SecretDetails{ ... }
locataire	chaîne
l'identifiant du locataire pour l'utilisateur
}
CreateStoreSecretResponse{
secret_id	chaîne
l'ID secret pour le secret du magasin
}
SecretDetails{
id_token	chaîne
le jeton d'identité de l'utilisateur
refresh_token	chaîne
le jeton d'actualisation pour l'utilisateur
refresh_token_expiry	chaîne
l'expiration du jeton d'actualisation
}
ReleasePublishErrorResponse{
la description:	
ReleasePublishErrorResponse
message	chaîne
détails de l'erreur
}
ReleaseRealTimeStatusResponse{
la description:	
état de l'application depuis le magasin
release_id	chaîne
ID de version
app_id	chaîne
ID de l'application
statut	StatusData{ ... }
}
StatusData{
la description:	
Données d'état du magasin
statut	chaîne
statut du magasin
storetype	chaîne
type de magasin
Piste	chaîne
suivre les informations du magasin
version	chaîne
version de l'application du magasin
}
ExternalStoreResponse{
la description:	
ExternalStoreResponse
identifiant	chaîne
Identifiant du magasin
prénom	chaîne
Nom du magasin
type	chaîne
Type de magasin
Piste	chaîne
Enregistrer la piste
Enum:
[ production, alpha, beta, testflight interne, testflight externe ]
intune_details	{
la description:	
détails du magasin pour intune
}
service_connection_id	chaîne
Id pour la connexion au service partagé. Dans le cas des magasins Apple / GooglePlay, cette connexion sera utilisée pour se connecter aux magasins Apple / Google dans App Center.

créé par	chaîne
identifiant de l'utilisateur qui a créé le magasin.
}
GooglePlayTestersResponse{
la description:	
GooglePlayTestersResponse
testeur	chaîne
Adresse e-mail de Google Groupes ou URL des communautés Google+

type	chaîne
type de testeurs, par exemple Google Groupes ou Google+ Communautés

Enum:
[ Groupe Google, Communauté Google+ ]
}
StoreSecretResponse{
la description:	
StoreSecretResponse
identifiant	chaîne
Identifiant du magasin
prénom	chaîne
Nom du magasin
type	chaîne
Type de magasin
secret	chaîne
Secret Json
locataire	chaîne
Identifiant du locataire pour Intune
}
IntuneStoreResponse{
public cible	IntuneTargetAudienceResponse{
prénom	chaîne
nom d'affichage pour l'audience / le groupe cible

identifiant	chaîne
ID pour le public cible / groupe.

}
app_category	IntuneAppCategoryResponse{
prénom	chaîne
nom d'affichage pour la catégorie d'application
identifiant	chaîne
ID pour la catégorie.
}
}
IntuneStoreRequest{
secret_json	IntuneSecretDetails{
id_token	chaîne
le jeton d'identité de l'utilisateur
refresh_token	chaîne
le jeton d'actualisation pour l'utilisateur
refresh_token_expiry	chaîne
l'expiration du jeton d'actualisation
}
public cible	IntuneTargetAudience{
prénom	chaîne
nom d'affichage pour l'audience / le groupe cible

}
app_category	IntuneAppCategory{
prénom	chaîne
nom d'affichage pour la catégorie d'application
}
locataire	chaîne
ID du locataire du magasin intune
}
PrivateIntuneStoreRequest{
public cible	IntuneTargetAudience{
prénom	chaîne
nom d'affichage pour l'audience / le groupe cible

}
app_category	IntuneAppCategory{
prénom	chaîne
nom d'affichage pour la catégorie d'application
}
locataire	chaîne
ID du locataire du magasin intune
}
IntuneTargetAudience{
prénom	chaîne
nom d'affichage pour l'audience / le groupe cible

}
IntuneAppCategory{
prénom	chaîne
nom d'affichage pour la catégorie d'application
}
IntuneTargetAudienceResponse{
prénom	chaîne
nom d'affichage pour l'audience / le groupe cible

identifiant	chaîne
ID pour le public cible / groupe.

}
IntuneAppCategoryResponse{
prénom	chaîne
nom d'affichage pour la catégorie d'application
identifiant	chaîne
ID pour la catégorie.
}
PatchReleaseRequest{
statut	chaîne
état mis à jour de la version
dest_publish_id	chaîne
ID de publication de la destination
détails de l'erreur	chaîne
détails d'erreur d'échec du magasin
error_contextId	chaîne
contextId pour le message d'erreur ayant échoué
}
StoresBasicReleaseDetails{
la description:	
Informations de base sur une version
identifiant	nombre
ID identifiant cette version unique.
version	chaîne
La version de la version. 
Pour iOS: CFBundleVersion à partir de info.plist. 
Pour Android: android: versionCode à partir de AppManifest.xml.

version courte	chaîne
La version courte de la version. 
Pour iOS: CFBundleShortVersionString à partir de info.plist. 
Pour Android: android: versionName à partir de AppManifest.xml.

uploaded_at	chaîne
Heure UTC au format ISO 8601 de l'heure chargée.
distribution_stores	[
une liste des magasins de distribution associés à cette version.
StoresDétails{ ... } ]
}
MagasinsDétails{
identifiant	chaîne
ID identifiant un magasin de distribution unique.
prénom	chaîne
Un nom identifiant un magasin de distribution unique.
type	chaîne
Un type identifiant le type de magasin de distribution.
Enum:
Tableau [ 4 ]
publishing_status	chaîne
Un statut identifiant le statut de la version dans le magasin de distribution.
is_latest	booléen
La version contenant est-elle la dernière dans ce magasin de distribution?
}
StoreDestinationDetails{
dest_publish_id	chaîne
identifiant de destination identifiant un identifiant unique dans le magasin de distribution.
store_type	chaîne
type de magasin.
Enum:
[ intune, windows ]
appId	chaîne
ID de l'application de l'application.
}
MagasinsBasicDetails{
identifiant	chaîne
ID identifiant un magasin de distribution unique.
prénom	chaîne
Un nom identifiant un magasin de distribution unique.
type	chaîne
type de magasin de distribution actuellement le type de magasins peut être intune ou googleplay.
Enum:
[ intune, googleplay, windows ]
publishing_status	chaîne
l'état de publication de la version dans le magasin.
}
IntuneAppsRequest{
la description:	
IntuneAppsRequest
created_month	chaîne
PartitionKey année-mois

}
IntuneAppsResponse{
la description:	
IntuneAppsResponse
created_month	chaîne
PartitionKey année-mois

app_id	chaîne
Identifiant d'application
refreshStatus	chaîne
Actualiser le statut
}
symbole{
symbole_id *	chaîne
L'identifiant unique de ce symbole (uuid)

type *	chaîne
Le type du symbole pour le téléchargement de symbole en cours
Enum:
[ Apple, JavaScript, Breakpad, AndroidProguard, UWP ]
app_id *	chaîne
L'application à laquelle appartient ce symbole
plateforme *	chaîne
La plate-forme associée à ce symbole
url *	chaîne
L'URL à laquelle le client peut télécharger le fichier de symboles
origine *	chaîne
L'origine du fichier de symboles
Enum:
[ Système, Utilisateur ]
alternate_symbol_ids *	[
Les autres symboles dans le même fichier
chaîne ]
statut *	chaîne
Si le symbole est ignoré.
Enum:
[ disponible, ignoré ]
version	chaîne
Le numéro de version Facultatif pour Apple. Requis pour Android.
construire	chaîne
Le numéro de build Facultatif pour Apple. Requis pour Android.
}
Symboles[
Une réponse contenant la liste des symboles correspondant au filtre spécifié (le cas échéant)

symboles{
symbole_id *	chaîne
L'identifiant unique de ce symbole (uuid)

type *	chaîne
Le type du symbole pour le téléchargement de symbole en cours
Enum:
[ Apple, JavaScript, Breakpad, AndroidProguard, UWP ]
app_id *	chaîne
L'application à laquelle appartient ce symbole
plateforme *	chaîne
La plate-forme associée à ce symbole
url *	chaîne
L'URL à laquelle le client peut télécharger le fichier de symboles
origine *	chaîne
L'origine du fichier de symboles
Enum:
[ Système, Utilisateur ]
alternate_symbol_ids *	[
Les autres symboles dans le même fichier
chaîne ]
statut *	chaîne
Si le symbole est ignoré.
Enum:
[ disponible, ignoré ]
version	chaîne
Le numéro de version Facultatif pour Apple. Requis pour Android.
construire	chaîne
Le numéro de build Facultatif pour Apple. Requis pour Android.
} ]
SymbolStatusResponse{
la description:	
Une réponse contenant des informations relatives à un statut de symbole
symbole_id *	chaîne
L'identifiant unique de ce symbole (uuid)

app_id *	chaîne
L'application à laquelle appartient ce symbole
statut *	chaîne
Si le symbole est ignoré.
Enum:
[ disponible, ignoré, manquant ]
}
SymbolUpload{
la description:	
Une entité de téléchargement de symbole unique
symbole_upload_id *	chaîne
L'ID du téléchargement de symbole en cours
app_id *	chaîne
L'application à laquelle appartient ce symbole
utilisateur	SymbolUploadUserInfo{
email	chaîne
L'email de l'utilisateur
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
}
statut *	chaîne
L'état actuel du téléchargement de symbole
Enum:
[ créé, engagé, abandonné, traité, indexé, a échoué ]
symbole_type *	chaîne
Le type du symbole pour le téléchargement de symbole en cours
Enum:
[ Apple, Breakpad, AndroidProguard, UWP ]
symbols_uploaded	[
Les symboles trouvés dans le téléchargement
UploadedSymbolInfo{
symbole_id *	chaîne
L'identifiant de symbole du symbole binaire
plateforme *	chaîne
La plate-forme le symbole est associé à
} ]
origine	chaîne
L'origine du téléchargement de symbole
Enum:
[ Utilisateur, Système ]
nom de fichier	chaîne
Le nom de fichier pour le téléchargement de symbole
taille du fichier	nombre
La taille du fichier dans Mebibytes
horodatage	chaîne ($ date-heure )
Lorsque le téléchargement de symbole a été validé, ou la dernière heure de transaction si elle n'est pas validée

}
SymbolUploads[
Un ensemble d'entités de téléchargement de symboles
SymbolUploads{
la description:	
Une entité de téléchargement de symbole unique
symbole_upload_id *	chaîne
L'ID du téléchargement de symbole en cours
app_id *	chaîne
L'application à laquelle appartient ce symbole
utilisateur	SymbolUploadUserInfo{
email	chaîne
L'email de l'utilisateur
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
}
statut *	chaîne
L'état actuel du téléchargement de symbole
Enum:
[ créé, engagé, abandonné, traité, indexé, a échoué ]
symbole_type *	chaîne
Le type du symbole pour le téléchargement de symbole en cours
Enum:
[ Apple, Breakpad, AndroidProguard, UWP ]
symbols_uploaded	[
Les symboles trouvés dans le téléchargement
UploadedSymbolInfo{ ... } ]
origine	chaîne
L'origine du téléchargement de symbole
Enum:
[ Utilisateur, Système ]
nom de fichier	chaîne
Le nom de fichier pour le téléchargement de symbole
taille du fichier	nombre
La taille du fichier dans Mebibytes
horodatage	chaîne ($ date-heure )
Lorsque le téléchargement de symbole a été validé, ou la dernière heure de transaction si elle n'est pas validée

} ]
SymbolLocation{
la description:	
Emplacement pour le téléchargement du symbole
uri *	chaîne
}
SymbolUploadLocation{
la description:	
Emplacement pour télécharger le téléchargement de symbole
uri *	chaîne
}
SymbolUploadBeginRequest{
la description:	
Une requête contenant des informations relatives au démarrage d'un processus de téléchargement de symbole
symbole_type *	chaîne
Le type du symbole pour le téléchargement de symbole en cours
Enum:
[ Apple, Breakpad, AndroidProguard, UWP ]
client_callback	chaîne
L'URL de rappel que le client peut éventuellement fournir pour obtenir des mises à jour de statut pour le téléchargement de symbole en cours
nom de fichier	chaîne
Le nom de fichier pour le téléchargement de symbole
construire	chaîne
Le numéro de build Facultatif pour Apple. Requis pour Android.
version	chaîne
Le numéro de version Facultatif pour Apple. Requis pour Android.
}
SymbolUploadBeginResponse{
la description:	
Une réponse contenant des informations relatives au démarrage d'un processus de téléchargement de symbole
symbole_upload_id *	chaîne
L'ID du téléchargement en cours
upload_url *	chaîne
L'URL où le client doit télécharger le symbole blob vers
expiration_date *	chaîne ($ date-heure )
Décrit combien de temps le fichier upload_url est valide

}
SymbolUploadEndRequest{
la description:	
Une demande contenant des informations relatives à l'achèvement d'un processus de téléchargement de symbole
statut *	chaîne
L'opération souhaitée pour le téléchargement de symbole
Enum:
[ commis, avorté ]
}
SymbolUploadUserInfo{
email	chaîne
L'email de l'utilisateur
Afficher un nom	chaîne
Le nom complet de l'utilisateur. Pourrait par exemple être le prénom et le nom
}
UploadedSymbolInfo{
symbole_id *	chaîne
L'identifiant de symbole du symbole binaire
plateforme *	chaîne
La plate-forme le symbole est associé à
}
CrashGroupStatusEnum{
}
AppCrashesInfo{
has_crashes *	booléen
caractéristiques *	AppFeatures{
crashgroup_modify_status	booléen
App prend en charge la modification de l'état du groupe de blocage
crashgroup_modify_annotation	booléen
App prend en charge la modification de l'annotation de groupe de crash
chercher	booléen
App prend en charge l'API de recherche
crashgroup_analytics_crashfreeusers	booléen
App prend en charge la statistique "utilisateur sans crash"

crashgroup_analytics_impactedusers	booléen
App prend en charge la métrique "utilisateurs concernés"

crash_download_raw	booléen
App prend en charge le téléchargement des plantages bruts
}
}
AppFeatures{
crashgroup_modify_status	booléen
App prend en charge la modification de l'état du groupe de blocage
crashgroup_modify_annotation	booléen
App prend en charge la modification de l'annotation de groupe de crash
chercher	booléen
App prend en charge l'API de recherche
crashgroup_analytics_crashfreeusers	booléen
App prend en charge la statistique "utilisateur sans crash"

crashgroup_analytics_impactedusers	booléen
App prend en charge la métrique "utilisateurs concernés"

crash_download_raw	booléen
App prend en charge le téléchargement des plantages bruts
}
Version de l'application{
app_version_id *	chaîne
app_id *	chaîne
display_name *	chaîne
app_version *	chaîne
build_number	chaîne
}
Exception{
la description:	
une exception
raison	chaîne
Raison de l'exception
type	chaîne
Type de l'exception (NSSomethingException, NullPointerException)

cadres *	[
cadres de l'excetpion
StackFrame{ ... } ]
pertinent	booléen
exception pertinente (écrasé)

inner_exceptions	[{ ... } ]
Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
}
Trace de la pile{
la description:	
un stacktrace d'une manière traitée et prettyfied
Titre	chaîne
raison	chaîne
discussions	[ Thread{ ... } ]
exception	Exception{
la description:	
une exception
raison	chaîne
Raison de l'exception
type	chaîne
Type de l'exception (NSSomethingException, NullPointerException)

cadres *	[
cadres de l'excetpion
StackFrame{ ... } ]
pertinent	booléen
exception pertinente (écrasé)

inner_exceptions	[{ ... } ]
Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
}
}
Fil{
la description:	
une représentation de fil
titre *	chaîne
nom du fil
cadres *	[
les cadres de ce fil
StackFrame{
la description:	
une seule image d'une trace de pile
adresse	chaîne
adresse du cadre
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code *	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_raw *	chaîne
Chaîne d'image brute
code_formatted *	chaîne
Chaîne de cadre formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
pertinent	booléen
le cadre devrait être montré toujours
method_params	chaîne
paramètres de la méthode des trames
} ]
exception	Exception{
la description:	
une exception
raison	chaîne
Raison de l'exception
type	chaîne
Type de l'exception (NSSomethingException, NullPointerException)

cadres *	[
cadres de l'excetpion
StackFrame{ ... } ]
pertinent	booléen
exception pertinente (écrasé)

inner_exceptions	[{ ... } ]
Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
}
pertinent	booléen
Indique si un thread est pertinent ou non. Est faux si toutes les images ne sont pas pertinentes, sinon vrai

Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
écrasé	booléen
Vrai si ce thread s'est écrasé
}
StackFrame{
la description:	
une seule image d'une trace de pile
adresse	chaîne
adresse du cadre
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code *	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_raw *	chaîne
Chaîne d'image brute
code_formatted *	chaîne
Chaîne de cadre formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
pertinent	booléen
le cadre devrait être montré toujours
method_params	chaîne
paramètres de la méthode des trames
}
ReasonStackFrame{
la description:	
cadre appartenant à la raison de l'accident
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_formatted	chaîne
Chaîne de cadre formatée
code_raw	chaîne
Chaîne de cadre non formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
method_params	chaîne
paramètres de la méthode des trames
type_exception	chaîne
Type d'exception
os_exception_type	chaîne
Type d'exception du système d'exploitation (aka SIGNAL)

}
RetentionSettings{
retention_in_days *	entier
Enum:
[ 28, 90 ]
}
CrashAttachment{
app_id *	chaîne
attachment_id *	chaîne
crash_id *	chaîne
blob_location *	chaîne
content_type *	chaîne
nom_fichier *	chaîne
created_time *	chaîne ($ date-heure )
taille *	nombre
}
RawCrashLog{
}
Chaîne NativeCrashLog
CrashRawLocation{
la description:	
Emplacement pour le téléchargement brut brut
uri *	chaîne
}
CrashAttachmentLocation{
la description:	
Emplacement pour le téléchargement de la pièce jointe
uri *	chaîne
}
CrashGroupsContainer{
limited_result_set *	booléen
continuation_token	chaîne
Cassandra demande le jeton de continuation. Le jeton est utilisé pour la pagination.
crash_groups *	[ CrashGroup{
crash_group_id *	chaîne
display_id *	chaîne
app_version *	chaîne
construire *	chaîne
statut *	chaîne
Enum:
[ ouvert, fermé, ignoré ]
compter *	entier
impacted_users	entier
first_occurrence *	chaîne ($ date-heure )
last_occurrence *	chaîne ($ date-heure )
exception	chaîne
crash_reason *	chaîne
reason_frame	ReasonStackFrame{
la description:	
cadre appartenant à la raison de l'accident
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_formatted	chaîne
Chaîne de cadre formatée
code_raw	chaîne
Chaîne de cadre non formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
method_params	chaîne
paramètres de la méthode des trames
type_exception	chaîne
Type d'exception
os_exception_type	chaîne
Type d'exception du système d'exploitation (aka SIGNAL)

}
fatale *	booléen
Crash ou géré exception
annotation *	chaîne
} ]
}
CrashGroup{
crash_group_id *	chaîne
display_id *	chaîne
app_version *	chaîne
construire *	chaîne
statut *	chaîne
Enum:
[ ouvert, fermé, ignoré ]
compter *	entier
impacted_users	entier
first_occurrence *	chaîne ($ date-heure )
last_occurrence *	chaîne ($ date-heure )
exception	chaîne
crash_reason *	chaîne
reason_frame	ReasonStackFrame{
la description:	
cadre appartenant à la raison de l'accident
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_formatted	chaîne
Chaîne de cadre formatée
code_raw	chaîne
Chaîne de cadre non formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
method_params	chaîne
paramètres de la méthode des trames
type_exception	chaîne
Type d'exception
os_exception_type	chaîne
Type d'exception du système d'exploitation (aka SIGNAL)

}
fatale *	booléen
Crash ou géré exception
annotation *	chaîne
}
CrashGroupChange{
statut	{
}
annotation	chaîne
}
crash{
détails	CrashDetails{
carrier_country	chaîne
Code de pays du transporteur (pour les appareils mobiles).

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

enraciné *	booléen
Si le périphérique où l'accident s'est produit est enraciné ou jailbreaké
taille_écran *	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_start_timestamp	chaîne ($ date-heure )
Horodatage de lancement de l'application (exemple: 1985-04-12T23: 20: 50.52Z).

}
crash_id *	chaîne
display_id	chaîne
horodatage *	chaîne ($ date-heure )
version *	chaîne
construire *	chaîne
appareil *	chaîne
nom de l'appareil	chaîne
os_version *	chaîne
os_type	chaîne
trace de la pile	Stacktrace{
la description:	
un stacktrace d'une manière traitée et prettyfied
Titre	chaîne
raison	chaîne
discussions	[ Thread{
la description:	
une représentation de fil
titre *	chaîne
nom du fil
cadres *	[
les cadres de ce fil
StackFrame{
la description:	
une seule image d'une trace de pile
adresse	chaîne
adresse du cadre
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code *	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_raw *	chaîne
Chaîne d'image brute
code_formatted *	chaîne
Chaîne de cadre formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
pertinent	booléen
le cadre devrait être montré toujours
method_params	chaîne
paramètres de la méthode des trames
} ]
exception	Exception{
la description:	
une exception
raison	chaîne
Raison de l'exception
type	chaîne
Type de l'exception (NSSomethingException, NullPointerException)

cadres *	[
cadres de l'excetpion
StackFrame{ ... } ]
pertinent	booléen
exception pertinente (écrasé)

inner_exceptions	[{ ... } ]
Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
}
pertinent	booléen
Indique si un thread est pertinent ou non. Est faux si toutes les images ne sont pas pertinentes, sinon vrai

Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
écrasé	booléen
Vrai si ce thread s'est écrasé
} ]
exception	Exception{
la description:	
une exception
raison	chaîne
Raison de l'exception
type	chaîne
Type de l'exception (NSSomethingException, NullPointerException)

cadres *	[
cadres de l'excetpion
StackFrame{
la description:	
une seule image d'une trace de pile
adresse	chaîne
adresse du cadre
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
class_method	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
app_code *	booléen
cette ligne ne provient d'aucun cadre

nom_structure	chaîne
Nom du cadre
code_raw *	chaîne
Chaîne d'image brute
code_formatted *	chaîne
Chaîne de cadre formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
pertinent	booléen
le cadre devrait être montré toujours
method_params	chaîne
paramètres de la méthode des trames
} ]
pertinent	booléen
exception pertinente (écrasé)

inner_exceptions	[{ ... } ]
Plate-forme	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
}
}
nom d'utilisateur *	chaîne
user_email	chaîne
}
CrashDetails{
carrier_country	chaîne
Code de pays du transporteur (pour les appareils mobiles).

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

enraciné *	booléen
Si le périphérique où l'accident s'est produit est enraciné ou jailbreaké
taille_écran *	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_start_timestamp	chaîne ($ date-heure )
Horodatage de lancement de l'application (exemple: 1985-04-12T23: 20: 50.52Z).

}
HockeyAppCrashForwardingInfo{
forwarding_enabled *	booléen
}
HockeyAppCrashForwardingChange{
enable_forwarding	booléen
}
AlertingCrashGroup{
url	chaîne
app_display_name	chaîne
app_platform	chaîne
SDK / Platform ce thread est généré à partir de

Enum:
[ ios, android, xamarin, réac-natif, ndk, unité, autre ]
version de l'application	chaîne
identifiant	chaîne
prénom	chaîne
raison	chaîne
trace de la pile	[ chaîne ]
}
CrashDeleteCounter{
app_id	chaîne
crash_group_id	chaîne
crash_id	chaîne
crashes_deleted	entier
attachments_deleted	entier
blobs_succeeded	entier
blobs_failed	entier
}
SymbolStatusEnum{
la description:	
énumération des statuts des symboles
}
MissingSymbol{
la description:	
symbole manquant
symbole_id *	chaîne
identifiant du symbole
nom *	chaîne
nom du symbole
Plate-forme	chaîne
symbole plarform
statut *	chaîne
statut de symbole
Enum:
[ manquant, ignoré, disponible ]
}
MissingSymbols[
Une liste de symboles manquants
MissingSymbols{
la description:	
symbole manquant
symbole_id *	chaîne
identifiant du symbole
nom *	chaîne
nom du symbole
Plate-forme	chaîne
symbole plarform
statut *	chaîne
statut de symbole
Enum:
[ manquant, ignoré, disponible ]
} ]
CrashLocation{
la description:	
informations de localisation de l'accident
compte *	chaîne
compte azur
conteneur *	chaîne
récipient de blob
blob *	chaîne
nom de blob
}
ParkedCrash{
la description:	
accident stationné
app_id *	chaîne
ID d'application
app_ver *	chaîne
version de l'application
app_build *	chaîne
construction d'application
missing_symbols *	MissingSymbols[
Une liste de symboles manquants
manquantSymbol{
la description:	
symbole manquant
symbole_id *	chaîne
identifiant du symbole
nom *	chaîne
nom du symbole
Plate-forme	chaîne
symbole plarform
statut *	chaîne
statut de symbole
Enum:
[ manquant, ignoré, disponible ]
} ]
crash_id *	chaîne
identifiant de l'accident
sdk_platform *	chaîne
plate-forme de la SDK qui a envoyé un accident
sdk_wrapper	chaîne
nom de l'encapsuleur SDK qui a envoyé un accident
emplacement *	CrashLocation{
la description:	
informations de localisation de l'accident
compte *	chaîne
compte azur
conteneur *	chaîne
récipient de blob
blob *	chaîne
nom de blob
}
}
SymbolUpdateInfo{
la description:	
symbole de mise à jour
symbole_id *	chaîne
UUID du symbole
app_id *	chaîne
ID d'application
statut *	chaîne
état de téléchargement de symbole
Enum:
[ manquant, ignoré, disponible ]
}
MissingSymbolCrashGroupStatusEnum{
la description:	
énumération des états de groupe grash de symboles manquants
}
MissingSymbolCrashGroup{
la description:	
objet de groupe de crash de symbole manquant
symbole_group_id *	chaîne
id du groupe de symboles
crash_count	entier
nombre de plantages appartenant à ce groupe
app_id *	chaîne
ID d'application
app_ver *	chaîne
version de l'application
app_build *	chaîne
construction d'application
last_modified *	chaîne ($ date-heure )
dernière date de mise à jour pour le groupe
missing_symbols *	MissingSymbols[
Une liste de symboles manquants
manquantSymbol{
la description:	
symbole manquant
symbole_id *	chaîne
identifiant du symbole
nom *	chaîne
nom du symbole
Plate-forme	chaîne
symbole plarform
statut *	chaîne
statut de symbole
Enum:
[ manquant, ignoré, disponible ]
} ]
statut *	chaîne
statut du groupe
Enum:
[ actif, en attente, fermé ]
}
MissingSymbolCrashGroups[
Une liste de groupes de crash formés par la combinaison de symboles manquants
MissingSymbolCrashGroups{
la description:	
objet de groupe de crash de symbole manquant
symbole_group_id *	chaîne
id du groupe de symboles
crash_count	entier
nombre de plantages appartenant à ce groupe
app_id *	chaîne
ID d'application
app_ver *	chaîne
version de l'application
app_build *	chaîne
construction d'application
last_modified *	chaîne ($ date-heure )
dernière date de mise à jour pour le groupe
missing_symbols *	MissingSymbols[
Une liste de symboles manquants
manquantSymbol{
la description:	
symbole manquant
symbole_id *	chaîne
identifiant du symbole
nom *	chaîne
nom du symbole
Plate-forme	chaîne
symbole plarform
statut *	chaîne
statut de symbole
Enum:
[ manquant, ignoré, disponible ]
} ]
statut *	chaîne
statut du groupe
Enum:
[ actif, en attente, fermé ]
} ]
MissingSymbolCrashGroupsResponse{
la description:	
groupé par symboles manquants se bloque objet de réponse
total_crash_count *	entier
nombre total de caisses pour tous les groupes
groupes *	MissingSymbolCrashGroups[
Une liste de groupes de crash formés par la combinaison de symboles manquants
MissingSymbolCrashGroup{
la description:	
objet de groupe de crash de symbole manquant
symbole_group_id *	chaîne
id du groupe de symboles
crash_count	entier
nombre de plantages appartenant à ce groupe
app_id *	chaîne
ID d'application
app_ver *	chaîne
version de l'application
app_build *	chaîne
construction d'application
last_modified *	chaîne ($ date-heure )
dernière date de mise à jour pour le groupe
missing_symbols *	MissingSymbols[
Une liste de symboles manquants
manquantSymbol{
la description:	
symbole manquant
symbole_id *	chaîne
identifiant du symbole
nom *	chaîne
nom du symbole
Plate-forme	chaîne
symbole plarform
statut *	chaîne
statut de symbole
Enum:
[ manquant, ignoré, disponible ]
} ]
statut *	chaîne
statut du groupe
Enum:
[ actif, en attente, fermé ]
} ]
}
MissingSymbolCrashGroupsInfoResponse{
la description:	
groupes de symboles manquants
total_crash_count *	entier
nombre total de plantages pour tous les groupes de symboles manquants
}
FailureResponse{
la description:	
objet de réponse d'échec
code *	chaîne
message *	chaîne
}
ActiveCrashingAppDetails{
nextLink	chaîne
appsWithCrashes	[
les détails des applications avec des accidents
CrashingAppDetail{
appId	chaîne
Identifiant D'application
version de l'application	chaîne
version de l'application
crashGroupId	chaîne
identifiant de groupe de crash
} ]
}
LogTraceDefinition{
app_secret *	chaîne
install_id	chaîne
expiration	chaîne ($ date-heure )
}
CrashingAppDetail{
appId	chaîne
Identifiant D'application
version de l'application	chaîne
version de l'application
crashGroupId	chaîne
identifiant de groupe de crash
}
LogContainer{
exceeded_max_limit	booléen
indique si le nombre de journaux disponibles est supérieur à la limite de retour maximale autorisée (100).

last_received_log_timestamp	chaîne ($ date-heure )
l'horodatage du dernier journal reçu. Cette valeur peut être utilisée comme paramètre de début dans l'appel API consécutif.
logs *	[ minItems : 0
la liste des journaux
Log{
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
} ]
}
GenericLogContainer{
exceeded_max_limit	booléen
indique si le nombre de journaux disponibles est supérieur à la limite de retour maximale autorisée (100).

last_received_log_timestamp	chaîne ($ date-heure )
l'horodatage du dernier journal reçu. Cette valeur peut être utilisée comme paramètre de début dans l'appel API consécutif.
logs *	[ minItems : 0
la liste des journaux
GenericLog{
la description:	
Journal générique
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
ID de session	chaîne ($ uuid )
ID de session.
event_id	chaîne
ID de l'événement
Nom de l'événement	chaîne
Nom de l'événement.
ID du message	chaîne
ID du message.
Propriétés	{
la description:	
propriétés spécifiques à l'événement.
<*>:	chaîne
}
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
} ]
}
GenericLog{
la description:	
Journal générique
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
ID de session	chaîne ($ uuid )
ID de session.
event_id	chaîne
ID de l'événement
Nom de l'événement	chaîne
Nom de l'événement.
ID du message	chaîne
ID du message.
Propriétés	{
la description:	
propriétés spécifiques à l'événement.
<*>:	chaîne
}
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
}
Bûche{
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
}
LogWithProperties{
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
Propriétés	{
la description:	
Paramètres de paire clé / valeur supplémentaires.

<*>:	chaîne
}
}
Dispositif{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
StartSessionLog{
la description:	
Journal de session de début explicite requis (un événement de marqueur pour le service d'analyse).

type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
session_id *	chaîne ($ uuid )
ID de session.
}
HanledErrorLog{
la description:	
Journal de session de début explicite requis (un événement de marqueur pour le service d'analyse).

type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
error_id *	chaîne ($ uuid )
ID d'erreur
}
StartServiceLog{
la description:	
Décrivez un appel d'API AppCenter.Start à partir du SDK.
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
prestations de service	[ minItems : 1
La liste des services de l'appel AppCenter Start API.
chaîne ]
}
CustomPropertyLog{
la description:	
Définir ou supprimer des propriétés personnalisées
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
Propriétés	[ minItems : 1 maxItems : 60

Modifications de propriétés personnalisées
CustomProperty{
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
} ]
}
CustomProperty{
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
}
StringProperty{
la description:	
Propriété de chaîne
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	chaîne 
maxLength : 128
Valeur de la propriété de chaîne.
}
NumberProperty{
la description:	
Propriété Number.
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	nombre
Valeur de la propriété Number.
}
BooleanProperty{
la description:	
Propriété booléenne
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	booléen
Valeur de la propriété booléenne.
}
DateTimeProperty{
la description:	
Propriété de date et d'heure.
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	chaîne ($ date-heure )
Valeur de propriété de l'heure de la date.
}
ClearProperty{
la description:	
Effacer une propriété existante
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
}
PageLog{
la description:	
Journal de vue de la page (comme dans les écrans ou les activités).

type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{ ... }
Propriétés	{
la description:	
Paramètres de paire clé / valeur supplémentaires.

<*>:	chaîne
}
session_id *	chaîne ($ uuid )
ID de session.
nom *	chaîne
Nom de la page
}
Journal des événements{
la description:	
Journal des événements.
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
Propriétés	{
la description:	
Paramètres de paire clé / valeur supplémentaires.

<*>:	chaîne
}
session_id *	chaîne ($ uuid )
ID de session.
id *	chaîne ($ uuid )
Identifiant unique pour cet événement.
nom *	chaîne
Nom de l'événement
}
PushInstallationLog{
la description:	
Poussez l'information d'installation.
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
push_token *	chaîne
Le PNS gère cette installation.
}
ErrorLog{
la description:	
Journal d'erreurs
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	Device{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
session_id *	chaîne ($ uuid )
ID de session.
id *	chaîne ($ uuid )
Identificateur d'erreur
app_launch_toffset	nombre entier ($ int64 )
Correspond au nombre de millisecondes écoulées entre le moment où l'erreur s'est produite et le lancement de l'application.
}
AudienceListResult{
la description:	
Liste des publics
valeurs *	[
Liste des publics
AudienceRésumé{ ... } ]
nextLink	chaîne
}
AudienceRésumé{
la description:	
Définition de l'audience
prénom	chaîne
Nom de l'audience
la description	chaîne
Description de l'audience
estimation_compte	nombre entier ($ int64 )
Taille d'audience estimée
définition	chaîne
Définition d'audience au format OData.
Etat	chaîne
État de l'audience
Enum:
[ Calculer, Prêt, Désactivé ]
}
Public{
la description:	
Audience avec des détails.
prénom	chaîne
Nom de l'audience
la description	chaîne
Description de l'audience
estimation_compte	nombre entier ($ int64 )
Taille d'audience estimée
définition	chaîne
Définition d'audience au format OData.
Etat	chaîne
État de l'audience
Enum:
[ Calculer, Prêt, Désactivé ]
activée	booléen 
par défaut : vrai
custom_properties	{
la description:	
Propriétés personnalisées utilisées dans la définition.
<*>:	chaîne
Enum:
[ string, number, boolean, date_time ]
}
estimé_total_count	nombre entier ($ int64 )
Estimation de la taille totale de l'audience
horodatage	chaîne ($ date-heure )
Date à laquelle le public a été rafraîchi
}
AudienceTestResult{
la description:	
Résultat du test d'audience
définition	chaîne
Définition d'audience au format OData.
custom_properties	{
la description:	
Propriétés personnalisées utilisées dans la définition.
<*>:	chaîne
Enum:
[ string, number, boolean, date_time ]
}
estimation_compte	nombre entier ($ int64 )
Taille d'audience estimée
estimé_total_count	nombre entier ($ int64 )
Estimation de la taille totale de l'audience
}
AudienceDefinition{
la description:	
Définition de l'audience
la description	chaîne 
maxLength : 128
Description de l'audience
définition *	chaîne 
maxLength : 2000
Définition d'audience au format OData.
activée	booléen 
par défaut : vrai
custom_properties	{
la description:	
Propriétés personnalisées utilisées dans la définition.
<*>:	chaîne
Enum:
[ string, number, boolean, date_time ]
}
}
AudienceBlobResult{
la description:	
Définition de l'audience
url	chaîne
Emplacement du blob d'audience.
}
AudienceDevicePropertiesListResult{
la description:	
Liste des propriétés du périphérique.
valeurs *	{
la description:	
Liste des propriétés du périphérique.
<*>:	chaîne
Type de la propriété.
Enum:
[ string, number, boolean, date_time ]
}
}
AudienceDevicePropertyValuesListResult{
la description:	
Liste des valeurs de propriété de périphérique.
valeurs *	[
Liste des valeurs de propriété de périphérique.
chaîne ]
}
CrashCompte{
compter	nombre entier ($ int64 )
nombre total d'accidents
des accidents	[
le nombre total de collisions pour le jour
DateTimeCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
} ]
}
ActiveDeviceCounts{
du quotidien	[
le nombre de dispositifs actifs pour chaque intervalle
DateTimeCounts{ ... } ]
hebdomadaire	[
le nombre d'appareils actifs compte pour chaque intervalle avec une semaine de rétention

DateTimeCounts{ ... } ]
mensuel	[
le nombre d'appareils actifs compte pour chaque intervalle avec un mois de rétention

DateTimeCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
} ]
}
Des endroits{
la description:	
Lieux et compte pendant la plage de temps dans l'ordre décroissant
total	nombre entier ($ int64 )
des endroits	[ Lieu{
la description:	
Le code de lieu et le compte
code	chaîne
le code de lieu
compter	nombre entier ($ int64 )
le compte de ce lieu
previous_count	nombre entier ($ int64 )
le compte de l'intervalle de temps précédent de l'endroit
} ]
}
Endroit{
la description:	
Le code de lieu et le compte
code	chaîne
le code de lieu
compter	nombre entier ($ int64 )
le compte de ce lieu
previous_count	nombre entier ($ int64 )
le compte de l'intervalle de temps précédent de l'endroit
}
Erreur{
la description:	
Erreur
Erreur	{
code	entier
Le code d'état renvoyé par l'API. Ça peut être 400 ou 403 ou 500.
Enum:
[ 400, 403, 500 ]
message	chaîne
La raison de la demande a échoué
}
}
SessionDurationsDistribution{
Distribution	[
le nombre de sessions dans ces seaux
{
seau	chaîne
le nom du compartiment
compter	nombre entier ($ int64 )
le nombre de sessions dans le seau actuel
} ]
previous_average_duration	chaîne
la durée moyenne de la session précédente pour la période précédente
Durée moyenne	chaîne
la durée moyenne de la session pour la plage de temps actuelle
}
Versions{
versions	[
liste des versions
Version{
version	chaîne
version
compter	nombre entier ($ int64 )
nombre de versions
previous_count	nombre entier ($ int64 )
le compte de la période précédente de la version
} ]
total	nombre entier ($ int64 )
le nombre total de versions
}
Version{
version	chaîne
version
compter	nombre entier ($ int64 )
nombre de versions
previous_count	nombre entier ($ int64 )
le compte de la période précédente de la version
}
SessionCounts[ SessionCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
} ]
SessionsPerDevice{
average_sessions_per_user	nombre ( double $ )
vision moyenne par utilisateur
previous_average_sessions_per_user	nombre ( double $ )
Moyenne moyenne précédente par utilisateur
le compte total	nombre entier ($ int64 )
nombre total de sessions par compte de périphérique
previous_total_count	nombre entier ($ int64 )
nombre total précédent
sessions_per_user	[
le nombre de sessions pour chaque intervalle par périphérique
{
datetime	chaîne
le datetime ISO 8601
compter	nombre ( double $ )
compter
} ]
}
AnalyticsModels{
total	nombre entier ($ int64 )
des modèles	[ modèle{ ... } ]
}
Modèle{
nom du modèle	chaîne
le nom du modèle

compter	nombre entier ($ int64 )
compter le courant du modèle
previous_count	nombre entier ($ int64 )
nombre de modèles précédents
}
Langues{
total	nombre entier ($ int64 )
langues	[ langue{
Nom de la langue	chaîne
le nom de la langue

compter	nombre entier ($ int64 )
compter le courant de la langue
previous_count	nombre entier ($ int64 )
nombre de lanugage précédent
} ]
}
La langue{
Nom de la langue	chaîne
le nom de la langue

compter	nombre entier ($ int64 )
compter le courant de la langue
previous_count	nombre entier ($ int64 )
nombre de lanugage précédent
}
OS{
total	nombre entier ($ int64 )
oses	[ OS{ ... } ]
}
OS{
os_name	chaîne
Nom de l'OS
compter	nombre entier ($ int64 )
compte courant de OS
previous_count	nombre entier ($ int64 )
nombre de systèmes d'exploitation précédents
}
DateTimeCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
}
DateTimeDecimalCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre ( double $ )
nombre décimal de l'objet
}
DisponibleVersions{
versions	[...]
le compte total	nombre entier ($ int64 )
Le nombre total de versions sur toutes les pages.
}
CrashFreeDevicePercentages{
average_percentage	nombre ( double $ )
Pourcentage moyen
daily_percentages	[
Le pourcentage sans accident par jour.

DateTimePercentages{
datetime	chaîne
le datetime ISO 8601
pourcentage	nombre ( double $ )
pourcentage de l'objet
} ]
}
Module{
<*>:	booléen
}
Modules{
modules	{
<*>:	Module{
<*>:	booléen
}
}
}
DateTimePercentages{
datetime	chaîne
le datetime ISO 8601
pourcentage	nombre ( double $ )
pourcentage de l'objet
}
CrashesOverall[
liste des groupes de plantage avec nombre total de plantage et utilisateurs affectés
CrashesOverall{
crash_group_id	chaîne ($ chaîne )
version de l'application	chaîne ($ chaîne )
global	CrashOverall{
crash_count	nombre entier ($ int64 )
device_count	nombre entier ($ int64 )
}
} ]
CrashOverall{
crash_count	nombre entier ($ int64 )
device_count	nombre entier ($ int64 )
}
CrashGroupModels{
crash_count	nombre entier ($ int64 )
des modèles	[ CrashGroupModel{ ... } ]
}
CrashGroupModel{
nom du modèle	chaîne
le nom du modèle

crash_count	nombre entier ($ int64 )
nombre de modèle
}
CrashGroupOperatingSystems{
crash_count	nombre entier ($ int64 )
systèmes d'exploitation	[ CrashGroupOperatingSystem{
operating_system_name	chaîne
Nom de l'OS
crash_count	nombre entier ($ int64 )
nombre d'OS
} ]
}
CrashGroupOperatingSystem{
operating_system_name	chaîne
Nom de l'OS
crash_count	nombre entier ($ int64 )
nombre d'OS
}
CrashGroupPlaces{
crash_count	nombre entier ($ int64 )
des endroits	[ CrashGroupPlace{
nom_place	chaîne
Nom de lieu
crash_count	nombre entier ($ int64 )
nombre de lieux
} ]
}
CrashGroupPlace{
nom_place	chaîne
Nom de lieu
crash_count	nombre entier ($ int64 )
nombre de lieux
}
CrashGroupLanguages{
crash_count	nombre entier ($ int64 )
langues	[ CrashGroupLanguage{ ... } ]
}
CrashGroupLanguage{
Nom de la langue	chaîne
Nom de la langue
crash_count	nombre entier ($ int64 )
nombre de langues
}
CrashGroupCarriers{
crash_count	nombre entier ($ int64 )
transporteurs	[ CrashGroupCarrier{
le nom du transporteur	chaîne
le nom du transporteur
crash_count	nombre entier ($ int64 )
nombre de collisions du transporteur
} ]
}
CrashGroupCarrier{
le nom du transporteur	chaîne
le nom du transporteur
crash_count	nombre entier ($ int64 )
nombre de collisions du transporteur
}
CrashGroupContainer{
crash_groups *	[ minItems : 1
CrashGroupAndVersion{
crash_group_id	chaîne ($ chaîne )
version de l'application	chaîne ($ chaîne )
}
}
CrashGroupAndVersion{
crash_group_id	chaîne ($ chaîne )
version de l'application	chaîne ($ chaîne )
}
Événements{
événements	[ Event{ ... } ]
total	nombre entier ($ int64 )
le nombre total d'événements
total_devices	nombre entier ($ int64 )
l'appareil actif pendant cette période
}
un événement{
identifiant	chaîne ($ chaîne )
prénom	chaîne ($ chaîne )
device_count	nombre entier ($ int64 )
previous_device_count	nombre entier ($ int64 )
le nombre de périphériques de la période précédente de l'événement
compter	nombre entier ($ int64 )
previous_count	nombre entier ($ int64 )
le nombre d'événements de la période précédente de l'événement
count_per_device	nombre ( double $ )
count_per_session	nombre ( double $ )
}
EventCount{
le compte total	nombre entier ($ int64 )
previous_total_count	nombre entier ($ int64 )
compter	[ DateTimeCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
} ]
}
EventDeviceCount{
total_devices	nombre entier ($ int64 )
total_devices_with_event	nombre entier ($ int64 )
previous_total_devices_with_event	nombre entier ($ int64 )
devices_count	[ DateTimeCounts{ ... } ]
}
EventCountPerDevice{
avg_count_per_device	nombre ( double $ )
previous_avg_count_per_device	nombre ( double $ )
count_per_device	[ DateTimeDecimalCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre ( double $ )
nombre décimal de l'objet
} ]
}
EventCountPerSession{
avg_count_per_session	nombre ( double $ )
previous_avg_count_per_session	nombre ( double $ )
count_per_session	[ DateTimeDecimalCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre ( double $ )
nombre décimal de l'objet
} ]
}
EventProperties{
la description:	
Propriétés de l'événement pendant la période
event_properties	[ chaîne ($ chaîne )
La propriété d'événement
]
}
EventPropertyValues{
la description:	
La valeur de la propriété d'événement compte pendant la plage de temps dans l'ordre décroissant
total	nombre entier ($ int64 )
La valeur totale de la propriété compte
valeurs	[
Les valeurs de la propriété d'événement
EventPropertyValue{
la description:	
Une valeur de propriété d'événement avec nombre
prénom	chaîne
Le nom de la valeur de la propriété d'événement
compter	nombre entier ($ int64 )
Le nombre de la valeur de la propriété d'événement
previous_count	nombre entier ($ int64 )
Le nombre de plages de temps précédentes de la valeur de la propriété d'événement
} ]
}
EventPropertyValue{
la description:	
Une valeur de propriété d'événement avec nombre
prénom	chaîne
Le nom de la valeur de la propriété d'événement
compter	nombre entier ($ int64 )
Le nombre de la valeur de la propriété d'événement
previous_count	nombre entier ($ int64 )
Le nombre de plages de temps précédentes de la valeur de la propriété d'événement
}
NotifyReleasesContainer{
libérations *	[ minItems : 1
ReleaseWithDistributionGroupAndUserId{
libérer *	chaîne ($ chaîne )
ID de publication
groupe de distribution	chaîne ($ chaîne )
Groupe de distribution Id.
identifiant d'utilisateur	chaîne ($ uuid )
Identifiant utilisateur unique Générera un nouvel identifiant d'utilisateur s'il n'est pas fourni.
}
}
DeleteReleasesContainer{
libérations *	[ minItems : 1
version{
libérer *	chaîne ($ chaîne )
ID de publication
} ]
}
GetReleasesContainer{
libérations *	[ minItems : 1
ReleaseWithDistributionGroup{
libérer *	chaîne ($ chaîne )
ID de publication
groupe de distribution	chaîne ($ chaîne )
Groupe de distribution Id.
} ]
}
FilterReleasesContainer{
communiqués	[ Release{
libérer *	chaîne ($ chaîne )
ID de publication
} ]
}
FilterVersionsContainer{
versions	[{
version *	chaîne ($ chaîne )
Version de l'application
construire *	chaîne ($ chaîne )
Numéro de build de l'application
} ]
}
Libération{
libérer *	chaîne ($ chaîne )
ID de publication
}
ReleaseWithDistributionGroup{
libérer *	chaîne ($ chaîne )
ID de publication
groupe de distribution	chaîne ($ chaîne )
Groupe de distribution Id.
}
ReleaseWithDistributionGroupAndUserId{
libérer *	chaîne ($ chaîne )
ID de publication
groupe de distribution	chaîne ($ chaîne )
Groupe de distribution Id.
identifiant d'utilisateur	chaîne ($ uuid )
Identifiant utilisateur unique Générera un nouvel identifiant d'utilisateur s'il n'est pas fourni.
}
ReleaseCounts{
total	nombre entier ($ int64 )
compte *	[ ReleaseCount{ ... } ]
}
ReleaseDailySessions{
totalSessionCounts	nombre entier ($ int64 )
avgSessionsPerDay	nombre ( double $ )
sessions	[
Sessions par jour
DailySession{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
} ]
}
DailySession{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
}
DateTimeDownloadReleaseCounts{
total	nombre entier ($ int64 )
unique	nombre entier ($ int64 )
compte	[
Nombre de sorties par jour
DateTimeDownloadReleaseCount{
datetime	chaîne
le datetime ISO 8601
total	nombre entier ($ int64 )
unique	nombre entier ($ int64 )
} ]
}
DateTimeDownloadReleaseCount{
datetime	chaîne
le datetime ISO 8601
total	nombre entier ($ int64 )
unique	nombre entier ($ int64 )
}
ReleaseCount{
release_id *	chaîne ($ chaîne )
groupe de distribution	chaîne ($ chaîne )
Groupe de distribution interrogé.
unique_count *	nombre entier ($ int64 )
Nombre de téléchargements uniques par rapport à l'ID utilisateur.
total_count *	nombre entier ($ int64 )
Nombre total de téléchargements.
}
LogFlowLogContainer{
exceeded_max_limit	booléen
indique si le nombre de journaux disponibles est supérieur à la limite de retour maximale autorisée (100).

last_received_log_timestamp	chaîne ($ date-heure )
l'horodatage du dernier journal reçu. Cette valeur peut être utilisée comme paramètre de début dans l'appel API consécutif.
logs *	[ minItems : 0
la liste des journaux
LogFlowLog{
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
} ]
}
LogFlowGenericLogContainer{
exceeded_max_limit	booléen
indique si le nombre de journaux disponibles est supérieur à la limite de retour maximale autorisée (100).

last_received_log_timestamp	chaîne ($ date-heure )
l'horodatage du dernier journal reçu. Cette valeur peut être utilisée comme paramètre de début dans l'appel API consécutif.
logs *	[ minItems : 0
la liste des journaux
LogFlowGenericLog{
la description:	
Journal générique
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
ID de session	chaîne ($ uuid )
ID de session.
event_id	chaîne
ID de l'événement
Nom de l'événement	chaîne
Nom de l'événement.
ID du message	chaîne
ID du message.
Propriétés	{
la description:	
propriétés spécifiques à l'événement.
<*>:	chaîne
}
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
} ]
}
LogFlowGenericLog{
la description:	
Journal générique
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
ID de session	chaîne ($ uuid )
ID de session.
event_id	chaîne
ID de l'événement
Nom de l'événement	chaîne
Nom de l'événement.
ID du message	chaîne
ID du message.
Propriétés	{
la description:	
propriétés spécifiques à l'événement.
<*>:	chaîne
}
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
}
LogFlowLog{
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
}
LogFlowLogWithProperties{
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
Propriétés	{
la description:	
Paramètres de paire clé / valeur supplémentaires.

<*>:	chaîne
}
}
LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
LogFlowStartSessionLog{
la description:	
Journal de session de début explicite requis (un événement de marqueur pour le service d'analyse).

type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
session_id *	chaîne ($ uuid )
ID de session.
}
LogFlowStartServiceLog{
la description:	
Décrivez un appel d'API AppCenter.Start à partir du SDK.
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
prestations de service	[ minItems : 1
La liste des services de l'appel AppCenter Start API.
chaîne ]
}
LogFlowCustomPropertyLog{
la description:	
Définir ou supprimer des propriétés personnalisées
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
Propriétés	[ minItems : 1 maxItems : 60

Modifications de propriétés personnalisées
LogFlowCustomProperty{
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
} ]
}
LogFlowCustomProperty{
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
}
LogFlowStringProperty{
la description:	
Propriété de chaîne
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	chaîne 
maxLength : 128
Valeur de la propriété de chaîne.
}
LogFlowNumberProperty{
la description:	
Propriété Number.
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	nombre
Valeur de la propriété Number.
}
LogFlowBooleanProperty{
la description:	
Propriété booléenne
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	booléen
Valeur de la propriété booléenne.
}
LogFlowDateTimeProperty{
la description:	
Propriété de date et d'heure.
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
valeur *	chaîne ($ date-heure )
Valeur de propriété de l'heure de la date.
}
LogFlowClearProperty{
la description:	
Effacer une propriété existante
type *	chaîne
nom *	chaîne 
maxLength : 128 
modèle : ^ [a-zA-Z] [a-zA-Z0-9 \ -_] * $
}
LogFlowPageLog{
la description:	
Journal de vue de la page (comme dans les écrans ou les activités).

type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{ ... }
Propriétés	{
la description:	
Paramètres de paire clé / valeur supplémentaires.

<*>:	chaîne
}
session_id *	chaîne ($ uuid )
ID de session.
nom *	chaîne
Nom de la page
}
LogFlowEventLog{
la description:	
Journal des événements.
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{ ... }
Propriétés	{
la description:	
Paramètres de paire clé / valeur supplémentaires.

<*>:	chaîne
}
session_id *	chaîne ($ uuid )
ID de session.
id *	chaîne ($ uuid )
Identifiant unique pour cet événement.
nom *	chaîne
Nom de l'événement
}
LogFlowPushInstallationLog{
la description:	
Poussez l'information d'installation.
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
push_token *	chaîne
Le PNS gère cette installation.
}
LogFlowErrorLog{
la description:	
Journal d'erreurs
type *	chaîne
Type de journal
Enum:
[ événement, page, début_session, erreur, installation_poussée, start_service, personnalisation_propriétés ]
horodatage *	chaîne ($ date-heure )
Horodatage de création de journal.
install_id *	chaîne ($ uuid )
Installez l'ID.
appareil *	LogFlowDevice{
la description:	
Caractéristiques de l'appareil
sdk_name *	chaîne
Nom du SDK. Se compose du nom du SDK et de la plate-forme, par exemple "appcenter.ios", "hockeysdk.android".

sdk_version *	chaîne
Version du SDK au format semver, par exemple "1.2.0" ou "0.12.3-alpha.1".

wrapper_sdk_version	chaîne
Version du SDK wrapper au format semver. Lorsque le SDK incorpore un autre SDK de base (par exemple Xamarin.Android enveloppe Android), la version spécifique de Xamarin est remplie dans ce champ alors que sdkVersion fait référence au SDK Android d'origine.

wrapper_sdk_name	chaîne
Nom du wrapper SDK. Se compose du nom du SDK et de la plate-forme wrapper, par exemple "appcenter.xamarin", "hockeysdk.cordova".

modèle	chaîne
Modèle de périphérique (exemple: iPad2,3).

oem_name	chaîne
Fabricant de l'appareil (exemple: HTC).

os_name *	chaîne
Nom de l'OS (exemple: iOS). Les noms d'OS suivants sont standardisés (non exclusifs): Android, iOS, macOS, tvOS, Windows.

os_version *	chaîne
Version du système d'exploitation (exemple: 9.3.0).

os_build	chaîne
Code de construction du système d'exploitation (exemple: LMY47X).

os_api_level	entier
Niveau de l'API quand applicable comme dans Android (exemple: 15).

paramètres régionaux *	chaîne
Code de langue (exemple: en_US).

time_zone_offset *	nombre entier 
minimum : -840 
maximum : 840
Le décalage en minutes d'UTC pour le fuseau horaire de l'appareil, y compris l'heure d'été.

taille de l'écran	chaîne
Taille de l'écran de l'appareil en pixels (exemple: 640x480).

app_version *	chaîne
Nom de la version de l'application, par exemple 1.1.0

le nom du transporteur	chaîne
Nom du transporteur (pour les appareils mobiles).

code de transporteur	chaîne
Code de pays du transporteur (pour les appareils mobiles).

carrier_country	chaîne
Pays transporteur.
app_build *	chaîne
Le numéro de build de l'application, par exemple 42.

App espace de noms	chaîne
L'identificateur de regroupement, l'identificateur de package ou l'espace de noms, en fonction de ce que les plateformes individuelles utilisent, .eg com.microsoft.example.

live_update_release_label	chaîne
Libellé utilisé pour identifier le code de l'application 'version' publié via la balise Live Update exécutée sur l'appareil

live_update_deployment_key	chaîne
Identifiant de l'environnement auquel appartient la version d'application en cours, la clé de déploiement est ensuite mappée à l'environnement tel que Production, Stockage.

live_update_package_hash	chaîne
Hash de tous les fichiers (ReactNative ou Cordova) déployés sur le périphérique via la balise LiveUpdate. Permet d'identifier la version Release sur l'appareil ou de télécharger des mises à jour à l'avenir.

wrapper_runtime_version	chaîne
Version du framework technologique wrapper (version runtime Xamarin ou ReactNative ou Cordova etc ...). Voir wrapper_sdk_name pour voir si cette version fait référence à Xamarin ou ReactNative ou autre.

}
session_id *	chaîne ($ uuid )
ID de session.
id *	chaîne ($ uuid )
Identificateur d'erreur
app_launch_toffset	nombre entier ($ int64 )
Correspond au nombre de millisecondes écoulées entre le moment où l'erreur s'est produite et le lancement de l'application.
}
ErrorGroups{
nextLink	chaîne
errorGroups	[ ErrorGroupListItem{
état *	chaîne
Enum:
Tableau [ 3 ]
errorGroupId *	chaîne
appVersion *	chaîne
compter *	nombre entier ($ int64 )
deviceCount *	nombre entier ($ int64 )
lastOccurrence *	chaîne ($ date-heure )
exceptionType	chaîne
exceptionMessage	chaîne
} ]
}
ErrorCounts{
compter	nombre entier ($ int64 )
nombre total d'erreurs
les erreurs	[
le nombre total d'erreurs pour le jour
ErrorDateTimeCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
} ]
}
ErrorGroupListItem{
état *	chaîne
Enum:
[ ouvert, fermé, ignoré ]
errorGroupId *	chaîne
appVersion *	chaîne
compter *	nombre entier ($ int64 )
deviceCount *	nombre entier ($ int64 )
lastOccurrence *	chaîne ($ date-heure )
exceptionType	chaîne
exceptionMessage	chaîne
}
ErrorGroup{
état *	chaîne
Enum:
[ ouvert, fermé, ignoré ]
errorGroupId *	chaîne
appVersion *	chaîne
compter *	nombre entier ($ int64 )
deviceCount *	nombre entier ($ int64 )
firstOccurrence *	chaîne ($ date-heure )
lastOccurrence *	chaîne ($ date-heure )
exceptionType	chaîne
exceptionMessage	chaîne
fichierException	chaîne
exceptionLine	chaîne
reasonFrames	[ HandledErrorReasonFrame{
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
classMethod	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
appCode	booléen
cette ligne ne provient d'aucun cadre

frameworkName	chaîne
Nom du cadre
codeFormatted	chaîne
Chaîne de cadre formatée
codeRaw	chaîne
Chaîne de cadre non formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
methodParams	chaîne
paramètres de la méthode des trames
exceptionType	chaîne
Type d'exception
osExceptionType	chaîne
Type d'exception du système d'exploitation (aka SIGNAL)

} ]
}
ErrorDateTimePercentages{
datetime	chaîne
le datetime ISO 8601
pourcentage	nombre ( double $ )
pourcentage de l'objet
}
ErrorDateTimeCounts{
datetime	chaîne
le datetime ISO 8601
compter	nombre entier ($ int64 )
compte de l'objet
}
ErrorGroupState{
état *	chaîne
Enum:
[ ouvert, fermé, ignoré ]
}
ErreurTéléchargement{
}
ErrorDownloadLink{
lien *	chaîne
}
HandledErrorReasonFrame{
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
classMethod	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
appCode	booléen
cette ligne ne provient d'aucun cadre

frameworkName	chaîne
Nom du cadre
codeFormatted	chaîne
Chaîne de cadre formatée
codeRaw	chaîne
Chaîne de cadre non formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
methodParams	chaîne
paramètres de la méthode des trames
exceptionType	chaîne
Type d'exception
osExceptionType	chaîne
Type d'exception du système d'exploitation (aka SIGNAL)

}
ErrorFreeDevicePercentages{
averagePercentage	nombre ( double $ )
Pourcentage moyen
dailyPercentages	[
Le pourcentage sans erreur par jour.

ErrorDateTimePercentages{
datetime	chaîne
le datetime ISO 8601
pourcentage	nombre ( double $ )
pourcentage de l'objet
} ]
}
HandledErrors{
nextLink	chaîne
les erreurs	[
Liste des erreurs
HandledError{
errorId	chaîne
horodatage	chaîne ($ date-heure )
nom de l'appareil	chaîne
osVersion	chaîne
osType	chaîne
pays	chaîne
la langue	chaîne
} ]
}
HandledError{
errorId	chaîne
horodatage	chaîne ($ date-heure )
nom de l'appareil	chaîne
osVersion	chaîne
osType	chaîne
pays	chaîne
la langue	chaîne
}
HandledErrorDetails{
errorId	chaîne
horodatage	chaîne ($ date-heure )
nom de l'appareil	chaîne
osVersion	chaîne
osType	chaîne
pays	chaîne
la langue	chaîne
prénom	chaîne
reasonFrames	[ HandledErrorReasonFrame{
nom du cours	chaîne
nom de la classe
méthode	chaîne
nom de la méthode
classMethod	booléen
est une méthode de classe
fichier	chaîne
nom du fichier
ligne	entier
numéro de ligne
appCode	booléen
cette ligne ne provient d'aucun cadre

frameworkName	chaîne
Nom du cadre
codeFormatted	chaîne
Chaîne de cadre formatée
codeRaw	chaîne
Chaîne de cadre non formatée
la langue	chaîne
langage de programmation du cadre
Enum:
[ JavaScript, CSharp, Objective-C, Objective-Cpp, Cpp, C, Swift, Java, Inconnu ]
methodParams	chaîne
paramètres de la méthode des trames
exceptionType	chaîne
Type d'exception
osExceptionType	chaîne
Type d'exception du système d'exploitation (aka SIGNAL)

} ]
Propriétés	{
<*>:	chaîne
}
}
ErrorGroupModels{
errorCount	nombre entier ($ int64 )
des modèles	[ ErrorGroupModel{
nom du modèle	chaîne
nom du modèle
modelCode	chaîne
code du modèle
errorCount	nombre entier ($ int64 )
nombre d'erreurs dans un modèle
} ]
}
ErrorGroupModel{
nom du modèle	chaîne
nom du modèle
modelCode	chaîne
code du modèle
errorCount	nombre entier ($ int64 )
nombre d'erreurs dans un modèle
}
ErrorGroupOperatingSystems{
errorCount	nombre entier ($ int64 )
systèmes d'exploitation	[ ErrorGroupOperatingSystem{
operatingSystemName	chaîne
Nom de l'OS
errorCount	nombre entier ($ int64 )
nombre d'OS
} ]
}
ErrorGroupOperatingSystem{
operatingSystemName	chaîne
Nom de l'OS
errorCount	nombre entier ($ int64 )
nombre d'OS
}
export_entity string
Enum:
[ accidents, erreurs, pièces jointes ]
ExportConfiguration{
la description:	
Configuration d'exportation
type *	chaîne
Type de configuration d'exportation
Enum:
[ blob_storage_connection_string, application_insights_instrumentation_key, blob_storage_linked_subscription, application_insights_linked_subscription ]
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
nom de la ressource	chaîne
Le nom de la ressource sur azur
groupe de ressources	chaîne
Le nom du groupe de ressources sur azur
}
ExportConfigurationBlobStorageConnectionString{
la description:	
Configuration pour l'exportation vers Blob Storage avec la chaîne de connexion fournie par le client
type *	chaîne
Type de configuration d'exportation
Enum:
[ blob_storage_connection_string, application_insights_instrumentation_key, blob_storage_linked_subscription, application_insights_linked_subscription ]
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
nom de la ressource	chaîne
Le nom de la ressource sur azur
groupe de ressources	chaîne
Le nom du groupe de ressources sur azur
connection_string *	chaîne
Chaîne de connexion pour le compte de stockage blob
}
ExportConfigurationAppInsightsKey{
la description:	
Configuration pour l'exportation vers la ressource Application Insights avec la clé d'intrumentation fournie par le client
type *	chaîne
Type de configuration d'exportation
Enum:
[ blob_storage_connection_string, application_insights_instrumentation_key, blob_storage_linked_subscription, application_insights_linked_subscription ]
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
nom de la ressource	chaîne
Le nom de la ressource sur azur
groupe de ressources	chaîne
Le nom du groupe de ressources sur azur
instrumentation_key *	chaîne
Clé d'instrumentation pour la ressource Application Insights
}
ExportConfigurationBlobStorageLinkedSubscription{
la description:	
Configuration pour l'exportation vers Blob Storage avec abonnement lié au client.
type *	chaîne
Type de configuration d'exportation
Enum:
[ blob_storage_connection_string, application_insights_instrumentation_key, blob_storage_linked_subscription, application_insights_linked_subscription ]
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
nom de la ressource	chaîne
Le nom de la ressource sur azur
groupe de ressources	chaîne
Le nom du groupe de ressources sur azur
subscription_id *	chaîne
Identifiant de l'abonnement client associé dans App Center
}
ExportConfigurationAppInsightsLinkedSubscription{
la description:	
Configuration à exporter vers la ressource Application Insights avec l'abonnement lié au client.
type *	chaîne
Type de configuration d'exportation
Enum:
[ blob_storage_connection_string, application_insights_instrumentation_key, blob_storage_linked_subscription, application_insights_linked_subscription ]
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
nom de la ressource	chaîne
Le nom de la ressource sur azur
groupe de ressources	chaîne
Le nom du groupe de ressources sur azur
subscription_id *	chaîne
Identifiant de l'abonnement client associé dans App Center
}
ExportConfigurationResult{
la description:	
Résultat de la configuration d'exportation
id *	chaîne
Exporter l'ID de configuration
export_type *	chaîne
Type de ressource cible de la configuration d'exportation
Enum:
[ BlobStorage, AppInsights ]
création_time *	chaîne
Temps de création au format ISO 8601
last_run_time	chaîne
Dernière heure au format ISO 8601 lorsque l'exportation s'est terminée avec succès
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
état *	chaîne
Etat du travail d'exportation
Enum:
[ Activé, Désactivé, En attente, Supprimé, Invalide ]
state_info	chaîne
Informations supplémentaires sur l'état de la configuration de l'exportation
groupe de ressources	chaîne
groupe de ressources pour le compte de stockage / ressource App Insights

nom de la ressource	chaîne
Stockage accout ou nom de ressource Appinsights
configuration_exportation	ExportConfiguration{
la description:	
Configuration d'exportation
type *	chaîne
Type de configuration d'exportation
Enum:
[ blob_storage_connection_string, application_insights_instrumentation_key, blob_storage_linked_subscription, application_insights_linked_subscription ]
exportEntities	[ Export_entity chaîne
Enum:

[ accidents, erreurs, pièces jointes ]
]
nom de la ressource	chaîne
Le nom de la ressource sur azur
groupe de ressources	chaîne
Le nom du groupe de ressources sur azur
}
}
ExportConfigurationListResult{
la description:	
Liste des configurations d'exportation
valeurs *	[ ExportConfigurationResult{ ... } ]
total	nombre entier ($ int64 )
le nombre total d'exportations
nextLink	chaîne
}
NotificationsListResult{
la description:	
Liste des notifications
valeurs *	[ NotificationOverviewResult{ ... } ]
total	nombre entier ($ int64 )
le nombre total de notifications
nextLink	chaîne
}
NotificationOverviewResult{
la description:	
Statistiques de notification
notification_id *	chaîne
Identifiant de notification
prénom	chaîne 
maxLength : 64
Nom de la notification
notification_target	NotificationTarget{
la description:	
Cible de notification générique.
type *	chaîne
}
send_time	chaîne ($ date-heure )
Notification envoyer le temps
pns_send_failure	entier ($ long )
Le nombre de notifications n'a pas pu être envoyé au fournisseur Push.
pns_send_success	entier ($ long )
Nombre de notifications envoyées avec succès pour pousser le fournisseur.
état *	chaîne
Etat de la notification
Enum:
[ Annulé, Terminé, Enqueued, Traitement, Inconnu ]
}
NotificationDetailsResult{
la description:	
Statistiques de notification
notification_id *	chaîne
Identifiant de notification
prénom	chaîne 
maxLength : 64
Nom de la notification
notification_target	NotificationTarget{
la description:	
Cible de notification générique.
type *	chaîne
}
send_time	chaîne ($ date-heure )
Notification envoyer le temps
pns_send_failure	entier ($ long )
Le nombre de notifications n'a pas pu être envoyé au fournisseur Push.
pns_send_success	entier ($ long )
Nombre de notifications envoyées avec succès pour pousser le fournisseur.
état *	chaîne
Etat de la notification
Enum:
[ Annulé, Terminé, Enqueued, Traitement, Inconnu ]
notification_content *	NotificationContent{
la description:	
Objet de définition de notification
nom *	chaîne 
minLength : 3 
maxLength : 64
Nom de la notification
Titre	chaîne 
maxLength : 128
Titre de la notification
corps *	chaîne 
minLength : 1 
maxLength : 4000
Organe de notification
custom_data	{
la description:	
Données personnalisées de notification (priorité, expiration, etc.)

<*>:	chaîne
}
}
failure_outcomes	[
Le nombre d'échecs compte
NotificationFailureOutcomeCount{
la description:	
Nombre de résultats d'échec de notification
failure_reason	chaîne
La raison de l'échec de la notification
compter	nombre entier ($ int64 )
compte de ce type d'échec
} ]
}
NotificationIdList{
la description:	
Liste des ID de notification
valeurs *	[
Liste des ID de notification.
chaîne ]
}
NotificationDefinition{
la description:	
Objet de définition de notification
notification_target	NotificationTarget{
la description:	
Cible de notification générique.
type *	chaîne
}
notification_content *	NotificationContent{
la description:	
Objet de définition de notification
nom *	chaîne 
minLength : 3 
maxLength : 64
Nom de la notification
Titre	chaîne 
maxLength : 128
Titre de la notification
corps *	chaîne 
minLength : 1 
maxLength : 4000
Organe de notification
custom_data	{
la description:	
Données personnalisées de notification (priorité, expiration, etc.)

<*>:	chaîne
}
}
}
NotificationContent{
la description:	
Objet de définition de notification
nom *	chaîne 
minLength : 3 
maxLength : 64
Nom de la notification
Titre	chaîne 
maxLength : 128
Titre de la notification
corps *	chaîne 
minLength : 1 
maxLength : 4000
Organe de notification
custom_data	{
la description:	
Données personnalisées de notification (priorité, expiration, etc.)

<*>:	chaîne
}
}
NotificationSendSucceededResult{
la description:	
L'envoi de notification a réussi.
notification_id *	chaîne
L'identifiant de notification unique.
}
NotificationTarget{
la description:	
Cible de notification générique.
type *	chaîne
}
NotificationTargetAudiences{
la description:	
Audiences cibles de notification.
type *	chaîne
public *	[
Liste des publics cibles
chaîne
Identifiant de l'audience
]
}
NotificationTargetDevices{
la description:	
Périphériques cibles de notification. Si null, tous les appareils seront ciblés (diffusion).

type *	chaîne
appareils *	[
Liste des appareils cibles
chaîne ($ uuid )
Reference de l'appareil
]
}
NotificationConfig{
la description:	
Configuration de notification générique
type *	chaîne
}
NotificationConfigApple{
la description:	
Configuration du certificat de notification Apple.
type *	chaîne
endpoint_type *	AppleNotificationEndpointType chaîne
Type de point de terminaison associé au certificat ou au jeton
Enum:
[ production, sandbox ]
cert_encoded *	chaîne
Chaîne de certificat encodée en Base64.
cert_filename *	chaîne
Nom du fichier de certificat
cert_key *	chaîne
Mot de passe
}
NotificationConfigAppleToken{
la description:	
Configuration de jeton d'authentification de notification Apple.
type *	chaîne
key_id *	chaîne
Un identifiant de clé de 10 caractères (kid).

id *	chaîne
ID d'application.
préfixe *	chaîne
Préfixe de l'application
jeton *	chaîne
Token d'authentification du fournisseur.
endpoint_type *	AppleNotificationEndpointType chaîne
Type de point de terminaison associé au certificat ou au jeton
Enum:
[ production, sandbox ]
}
NotificationConfigGoogle{
la description:	
Configuration de notification Google
type *	chaîne
google_api_key *	chaîne
Clé d'API GCM
}
NotificationConfigWindows{
la description:	
Configuration de notification WNS.
type *	chaîne
package_sid *	chaîne
Identificateur de sécurité du package (SID).

secret_key *	chaîne
Clef secrète.
}
NotificationConfigResult{
la description:	
Résultat de configuration de notification générique.
type *	chaîne
}
NotificationConfigAppleResult{
la description:	
Résultat de la configuration du certificat de notification Apple.
type *	chaîne
endpoint_type *	AppleNotificationEndpointType chaîne
Type de point de terminaison associé au certificat ou au jeton
Enum:
[ production, sandbox ]
cert_expiration *	chaîne ($ date-heure )
Date d'expiration du certificat
cert_filename *	chaîne
Nom du fichier de certificat
}
NotificationConfigAppleTokenResult{
la description:	
Résultat de configuration du jeton d'authentification d'Apple notification.
type *	chaîne
key_id *	chaîne
Un identifiant de clé de 10 caractères (kid).

id *	chaîne
ID d'application.
préfixe *	chaîne
Préfixe d'application.
endpoint_type *	AppleNotificationEndpointType chaîne
Type de point de terminaison associé au certificat ou au jeton
Enum:
[ production, sandbox ]
}
NotificationConfigGoogleResult{
la description:	
Résultat de la configuration de la notification Google
type *	chaîne
google_api_key *	chaîne
Clé d'API GCM
}
NotificationConfigWindowsResult{
la description:	
Résultat de configuration de notification WNS.
type *	chaîne
package_sid *	chaîne
Identificateur de sécurité du package (SID).

clef secrète	chaîne
les fenêtres poussent la clé secrète de configuration.
}
AppleNotificationEndpointType chaîne
Type de point de terminaison associé au certificat ou au jeton
Enum:
[ production, sandbox ]
Chaîne NotificationPlatformType
Type de plateforme de notification
Enum:
[ apns, gcm, wns ]
NotificationFailureOutcomeCount{
la description:	
Nombre de résultats d'échec de notification
failure_reason	chaîne
La raison de l'échec de la notification
compter	nombre entier ($ int64 )
compte de ce type d'échec
}
ExportConfig{
la description:	
Configuration d'exportation générique.
blob_container_sas_uri *	chaîne
}
ExportStartedResult{
la description:	
L'exportation a commencé.
export_id *	chaîne
L'identifiant d'exportation unique.
}
ExportStatusResult{
la description:	
Statut d'exportation
export_id *	chaîne
L'identifiant d'exportation unique.
statut *	chaîne
Statut de l'exportation.
Enum:
[ InProgress, Completed, Failed ]
}
AppId{
identifiant	chaîne
l'identifiant de l'application
}
Configuration de l'appareil{
prénom	chaîne
Le nom du modèle de l'appareil et la version du système d'exploitation
identifiant	chaîne ($ uuid )
L'identifiant unique de la configuration de l'appareil
étage	nombre
Le niveau
image	{
plein	chaîne
pouce	chaîne
}
modèle	DeviceModel{
prénom	chaîne
fabricant	chaîne
modèle	chaîne
Plate-forme	chaîne
dimensions	DeviceDimensions{
la description:	
Dimensions du périphérique physique
profondeur	{
}
la taille	{
}
largeur	{
}
}
résolution	DeviceResolution{
la description:	
Résolution de l'écran du périphérique
la taille	chaîne
largeur	chaîne
ppi	chaîne
}
date de sortie	chaîne
facteur de forme	chaîne
taille de l'écran	DeviceScreenSize{
la description:	
Dimensions de l'écran de l'appareil physique
cm	chaîne
dans	chaîne
}
CPU	DeviceCpu{
la description:	
Données de l'UC pour le périphérique
la fréquence	chaîne
coeur	chaîne
}
Mémoire	DeviceMemory{
la description:	
Données de mémoire pour le périphérique
formatedSize	chaîne
}
rotation de l'écran	nombre
deviceFrame	DeviceFrame{
la grille	DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
plein	DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
}
availabilityCount	nombre
}
os	chaîne
osName	chaîne
part de marché	nombre
}
DeviceSetConfiguration{
identifiant	chaîne ($ uuid )
L'identifiant unique de la configuration de l'appareil
image	{
pouce	chaîne
}
modèle	DeviceSetModel{
prénom	chaîne
fabricant	chaîne
date de sortie	chaîne
facteur de forme	chaîne
}
os	chaîne
osName	chaîne
}
Modèle d'appareil{
prénom	chaîne
fabricant	chaîne
modèle	chaîne
Plate-forme	chaîne
dimensions	DeviceDimensions{
la description:	
Dimensions du périphérique physique
profondeur	{
}
la taille	{
}
largeur	{
}
}
résolution	DeviceResolution{
la description:	
Résolution de l'écran du périphérique
la taille	chaîne
largeur	chaîne
ppi	chaîne
}
date de sortie	chaîne
facteur de forme	chaîne
taille de l'écran	DeviceScreenSize{
la description:	
Dimensions de l'écran de l'appareil physique
cm	chaîne
dans	chaîne
}
CPU	DeviceCpu{
la description:	
Données de l'UC pour le périphérique
la fréquence	chaîne
coeur	chaîne
}
Mémoire	DeviceMemory{
la description:	
Données de mémoire pour le périphérique
formatedSize	chaîne
}
rotation de l'écran	nombre
deviceFrame	DeviceFrame{
la grille	DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
plein	DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
}
availabilityCount	nombre
}
DeviceSetModel{
prénom	chaîne
fabricant	chaîne
date de sortie	chaîne
facteur de forme	chaîne
}
DeviceScreenSize{
la description:	
Dimensions de l'écran de l'appareil physique
cm	chaîne
dans	chaîne
}
DeviceResolution{
la description:	
Résolution de l'écran du périphérique
la taille	chaîne
largeur	chaîne
ppi	chaîne
}
DeviceDimensions{
la description:	
Dimensions du périphérique physique
profondeur	{
}
la taille	{
}
largeur	{
}
}
DeviceCpu{
la description:	
Données de l'UC pour le périphérique
la fréquence	chaîne
coeur	chaîne
}
Mémoire de l'appareil{
la description:	
Données de mémoire pour le périphérique
formatedSize	chaîne
}
DeviceFrame{
la grille	DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
plein	DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
}
DeviceFrameDefinition{
largeur	nombre
la taille	nombre
frameUrl	chaîne
écran	[ nombre ]
}
Essai{
la description:	
Un seul test sommaire sur Xamarin Test Cloud
identifiant	chaîne ($ uuid )
L'identifiant unique du téléchargement de test
rendez-vous amoureux	chaîne
La date et l'heure auxquelles le test a été téléchargé
version de l'application	chaîne
La version compilée de l'application binaire
testSeries	chaîne
Le nom de la série de tests avec laquelle ce téléchargement de test est associé
Plate-forme	chaîne
La plate-forme de l'appareil ciblée par le test. Les valeurs possibles sont 'ios' ou 'android'

runStatus	chaîne
L'état actuel du test, en relation avec les différentes phases

resultStatus	chaîne
L'état réussi / échoué

Etat	chaîne
Obsolète. Utilisez plutôt runStatus.
statut	chaîne
Obsolète. Utilisez resultStatus à la place.
la description	chaîne
Explication lisible par l'homme de l'état actuel du test
Statistiques	Statistiques d' test{ ... }
testType	chaîne
Le nom du cadre de test utilisé pour exécuter ce test
}
Statistiques de test{
la description:	
Un seul test sommaire sur Xamarin Test Cloud
dispositifs	nombre
Nombre d'appareils exécutant le test
devicesFinished	nombre
Nombre de périphériques terminés
devicesFailed	nombre
Nombre d'appareils ayant échoué
total	nombre
Nombre de tests au total
passé	nombre
Nombre de tests réussis
échoué	nombre
Nombre de tests échoués
ignoré	nombre
Nombre de tests ignorés
peakMemory	nombre
La quantité maximale de Mo utilisée pendant le test
totalDeviceMinutes	nombre
Le nombre de minutes de l'heure de l'appareil où le test a été exécuté
}
Série de test{
la description:	
Résumé d'une série de tests unique
limace *	chaîne
Identifiant unique, lisible par l'homme, de la série de tests

nom *	chaîne
Nom de la série de tests
mostRecentActivity	chaîne ($ dateTime )
Date du dernier test qui a utilisé cette série de tests
testRuns	[
Les tests les plus récents
Résumé de l' test{
la description:	
Informations les plus importantes sur un test.
rendez-vous amoureux	chaîne ($ dateTime )
Date du test.
statusDescription	chaîne
Statut lisible par l'homme du test.

échoué	nombre
Nombre de tests échoués
passé	nombre
Nombre de tests réussis
terminé	booléen
Indique si le test a été terminé
} ]
}
Nom de la série de tests{
nom *	chaîne
Nom de la nouvelle série de tests
}
Résumé de l'exécution du test{
la description:	
Informations les plus importantes sur un test.
rendez-vous amoureux	chaîne ($ dateTime )
Date du test.
statusDescription	chaîne
Statut lisible par l'homme du test.

échoué	nombre
Nombre de tests échoués
passé	nombre
Nombre de tests réussis
terminé	booléen
Indique si le test a été terminé
}
Liste des périphériques{
la description:	
Une liste d'ID de périphérique
appareils *	[ chaîne ]
}
Sélection de l'appareil{
la description:	
ID court pour une liste d'ID de périphérique
shortId *	chaîne
Identifiant de la sélection de l'appareil
}
Device Set mise à jour des informations{
la description:	
Le nom du jeu de périphériques et la liste des ID de périphériques
appareils *	[
Liste des ID d'appareil
chaîne ]
nom *	chaîne
Le nom de l'ensemble d'appareils
}
Ensemble de périphériques{
la description:	
Le nom et les périphériques du jeu d'appareils
id *	chaîne
Identifiant de l'ensemble d'appareils
manufacturerCount	nombre
Le nombre de fabricants dans la sélection d'appareils de l'appareil

nom *	chaîne
Nom de l'ensemble d'appareils
limace	chaîne
Slug de l'ensemble de l'appareil
propriétaire *	Device Set Propriétaire{
la description:	
Le propriétaire d'un ensemble d'appareils
type *	chaîne
Type de compte
id *	chaîne
identifiant de compte
Afficher un nom	chaîne
Afficher le nom du compte
nom *	chaîne
Nom du compte
}
osVersionCount	nombre
Le nombre de versions de l'os dans la sélection de l'appareil

deviceConfigurations *	[ DeviceSetConfiguration{
identifiant	chaîne ($ uuid )
L'identifiant unique de la configuration de l'appareil
image	{
pouce	chaîne
}
modèle	DeviceSetModel{
prénom	chaîne
fabricant	chaîne
date de sortie	chaîne
facteur de forme	chaîne
}
os	chaîne
osName	chaîne
} ]
}
Propriétaire de l'ensemble d'appareils{
la description:	
Le propriétaire d'un ensemble d'appareils
type *	chaîne
Type de compte
id *	chaîne
identifiant de compte
Afficher un nom	chaîne
Afficher le nom du compte
nom *	chaîne
Nom du compte
}
Abonnement{
la description:	
Information d'abonnement
commence à	chaîne ($ dateTime )
La date à laquelle l'abonnement a commencé
fini à	chaîne ($ dateTime )
La date à laquelle l'abonnement prendra fin ou prendra fin
Jours restants	nombre
Le nombre de jours restants dans l'abonnement
étage	abonnement Tier{
prénom	chaîne
Le nom du niveau
}
actif	booléen
L'abonnement est-il actuellement actif?
identifiant	chaîne ($ uuid )
Identifiant de l'abonnement
}
Niveau d'abonnement{
prénom	chaîne
Le nom du niveau
}
TestReport{
app_upload_id *	chaîne
date *	chaîne
testType *	chaîne
plateforme *	chaîne
stats *	{
os *	nombre
appareils *	nombre
taille de fichier *	nombre
totalDeviceMinutes *	nombre
devices_not_runned *	nombre
Échec *	nombre
sauté *	nombre
passé *	nombre
total *	nombre
devices_finished *	nombre
devices_failed *	nombre
devices_skipped *	nombre
step_count *	nombre
artefacts	{
<*>:	chaîne
}
}
id *	chaîne
schema_version *	nombre
révision *	nombre
caractéristiques *	[{
prénom	chaîne
tests	[{
nom du test	chaîne
fonctionne	[{
nombre	nombre
pas	[{
stepName	chaîne
identifiant	chaîne
stepExecutions	[{
device_snapshot_id	chaîne
statut	chaîne
horodatage	nombre
} ]
échoué	nombre
ignoré	nombre
step_report_url	chaîne
} ]
échoué	nombre
ignoré	nombre
report_url	chaîne
identifiant	chaîne
} ]
peakMemory	nombre
peakDuration	nombre
} ]
échoué	nombre
ignoré	nombre
peakMemory	nombre
peakDuration	nombre
} ]
finished_device_snapshots *	[ chaîne ]
device_logs *	[{
device_snapshot_id	chaîne
device_log	chaîne
test_log	chaîne
appium_log	chaîne
} ]
date_finished *	chaîne
Message d'erreur	chaîne
}
StepReport{
finishedSnapshots *	[ chaîne ]
deviceScreenshots *	[{
identifiant	chaîne
device_snapshot_id	chaîne
trace de la pile	[ chaîne ]
crash_data	[ chaîne ]
statut	chaîne
Titre	chaîne
capture d'écran	{
urls *	{
original *	chaîne
petit *	chaîne
moyen *	chaîne
grand *	chaîne
}
rotation *	nombre
paysage *	booléen
}
fichier journal	chaîne
appium_log_file	chaîne
raw_crash_data	[ chaîne ]
} ]
}
Test Cloud Error Détails{
la description:	
Détails d'une opération ayant échoué
statut *	chaîne
Statut de l'opération
message *	chaîne
Message lisible par l'utilisateur qui décrit l'erreur

}
Test Hash File Hash{
la description:	
Hash, type, chemin d'accès et plage d'octets d'un fichier requis pour l'exécution du test

type_fichier *	chaîne
Type du fichier
Enum:
[ fichier dsym, fichier d'application, fichier de test ]
checksum *	chaîne
SHA256 hachage du fichier
chemin_relatif *	chaîne
Chemin relatif du fichier
byte_range	chaîne
Plage d'octets requise pour vérifier la propriété du fichier
}
Test Hash File Hash{
la description:	
Hash, type, chemin d'accès et plage d'octets d'un fichier requis pour l'exécution du test

fileType *	chaîne
Type du fichier
Enum:
[ fichier dsym, fichier d'application, fichier de test ]
checksum *	chaîne
SHA256 hachage du fichier
relativePath *	chaîne
Chemin relatif du fichier
}
Test de la réponse au hachage du fichier cloud{
la description:	
Message de réponse pour un hachage de fichier téléchargé unique
fileType *	chaîne
Type du fichier
Enum:
[ fichier dsym, fichier d'application, fichier de test ]
checksum *	chaîne
SHA256 hachage du fichier
chemin relatif	chaîne
Chemin relatif du fichier
uploadStatus *	Test de l'état du téléchargement du hachage dans le cloud{
la description:	
Résultat du téléchargement d'un hachage de fichier unique
statusCode *	nombre
Code d'état HTTP représentant le résultat du téléchargement
emplacement	chaîne
URI qui devrait être utilisé pour faire une requête POST si le fichier avec hash donné n'existe pas. Ceci est défini lorsque status_code est égal à 412

}
}
Test Cloud Hash Statut de téléchargement{
la description:	
Résultat du téléchargement d'un hachage de fichier unique
statusCode *	nombre
Code d'état HTTP représentant le résultat du téléchargement
emplacement	chaîne
URI qui devrait être utilisé pour faire une requête POST si le fichier avec hash donné n'existe pas. Ceci est défini lorsque status_code est égal à 412

}
Test Cloud Démarrer les options d'exécution du test{
la description:	
Options requises pour démarrer le test
test_framework *	chaîne
Cadre de test utilisé par les tests.
device_selection *	chaîne
Chaîne de sélection de périphérique.
la langue	chaîne
Langue qui devrait être utilisée pour exécuter des tests.
lieu	chaîne
Locale qui devrait être utilisé pour exécuter des tests.
test_series	chaîne
Nom de la série de tests.
test_parameters	{
la description:	
Un dictionnaire JSON avec des paramètres de test supplémentaires
}
}
Test Cloud Test Exécuter le résultat du test{
la description:	
Résultat du démarrage d'un test
accepted_devices	[
Liste avec les noms des appareils acceptés
chaîne ]
rejecteddevices	[
Liste avec les noms et les descriptions des appareils rejetés
chaîne ]
}
Test d'exécution{
la description:	
Etat actuel d'un test
message	[
Message multiligne décrivant l'état

chaîne ]
temps d'attente	entier
Temps (en secondes) que le client doit attendre avant de vérifier à nouveau le statut

exit_code	entier
Le code de sortie que le client doit utiliser lorsqu'il quitte. Utilisé pour indiquer le statut à l'appelant du client. 
0: l'essai se termine sans essais d'échec 
1: l'essai se termine avec au moins un essai défaillant 
2: l'exécution du test a échoué. L'état du test est inconnu

}
Rapport de perfomance{
la description:	
Rapport des données pour un seul test (scénario aka)

device_snapshot_id	chaîne
données de performance	{
étapes *	[{
avg-cpu	nombre
avg-mem	nombre
échantillons	[{
CPU	nombre
mem	nombre
écoulé-secondes	nombre
} ]
écoulé-secondes-fin	nombre
écoulé-secondes-début	nombre
écoulé-secondes	nombre
prénom	chaîne
identifiant	chaîne
} ]
écoulé-secondes-fin *	nombre
écoulé-secondes-début *	nombre
écoulé-secondes *	nombre
id *	chaîne
}
vidéo	{
video_metadata *	{
événements	[{
identifiant	chaîne
millis	nombre
prénom	chaîne
type	chaîne
} ]
}
video_url *	chaîne
}
}
SubmitDsrOperationRequest{
demande	chaîne
Enum:
[ Delete, Purge, UndoDelete, Export ]
identifiant de compte	chaîne
appId	chaîne
}
SubmitDsrOperationResponse{
statut	chaîne
Le statut de l'opération DSR
Enum:
[ NotStarted, InProgress, Completed, Failure ]
}
CreateGdprTestData{
appId	chaîne ($ uuid )
identifiant de compte	chaîne ($ uuid )
Nom d'utilisateur	chaîne
userEmail	chaîne
nom de l'application	chaîne
}
TestGDPRUser{
identifiant	chaîne ($ uuid )
}
TestGDPRFeatureFlag{
prénom	chaîne
target_id	chaîne ($ uuid )
}
TestGDPRResourceList{
Ressources	[{
rel	chaîne
chemin	chaîne ($ URL )
} ]
}
TestGDPRHashFile{
identifiant	chaîne ($ uuid )
nom de fichier	chaîne
}
TestGDPRTestRun{
identifiant	chaîne ($ uuid )
app_hash_file_id	chaîne ($ uuid )
lieu	chaîne
dsym_hash_file_id	chaîne ($ uuid )
app_hash_file_url	chaîne
dsym_hash_file_url	chaîne
app_icon_url	chaîne
}
TestGDPRFileSetFile{
chemin	chaîne
hash_file_id	chaîne ($ uuid )
app_upload_id	chaîne ($ uuid )
hash_file_url	chaîne
}
TestGDPRPipelineTest{
app_upload_id	chaîne ($ uuid )
test_parameters	{
}
}
Déploiement{
clé	chaîne
nom *	chaîne
dernière version	CodePushRelease{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
étiquette	chaîne
package_hash	chaîne
blob_url	chaîne
diff_package_map	PackageHashToBlobInfoMap{
<*>:	BlobInfo{
taille *	nombre
url *	chaîne
}
}
original_deployment	chaîne
Définir sur "Promouvoir"

original_label	chaîne
Réglez sur "Promouvoir" et "Restaurer"

produit par	chaîne
release_method	chaîne
La méthode de libération est inconnue si elle n'est pas spécifiée
Enum:
[ Upload, Promote, Rollback ]
Taille	nombre
upload_time	entier
}
}
DéploiementInternet{
clé	chaîne
nom *	chaîne
dernière version	CodePushRelease{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
étiquette	chaîne
package_hash	chaîne
blob_url	chaîne
diff_package_map	PackageHashToBlobInfoMap{
<*>:	BlobInfo{
taille *	nombre
url *	chaîne
}
}
original_deployment	chaîne
Définir sur "Promouvoir"

original_label	chaîne
Réglez sur "Promouvoir" et "Restaurer"

produit par	chaîne
release_method	chaîne
La méthode de libération est inconnue si elle n'est pas spécifiée
Enum:
[ Upload, Promote, Rollback ]
Taille	nombre
upload_time	entier
}
identifiant	chaîne
}
DéploiementModification{
nom *	chaîne 
minLength : 1 
maxLength : 1000
}
CodePushReleaseLabel{
étiquette	chaîne
}
BlobInfo{
taille *	nombre
url *	chaîne
}
PackageHashToBlobInfoMap{
<*>:	BlobInfo{
taille *	nombre
url *	chaîne
}
}
CodePushReleaseInfo{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
}
CodePushRelease{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
étiquette	chaîne
package_hash	chaîne
blob_url	chaîne
diff_package_map	PackageHashToBlobInfoMap{
<*>:	BlobInfo{
taille *	nombre
url *	chaîne
}
}
original_deployment	chaîne
Définir sur "Promouvoir"

original_label	chaîne
Réglez sur "Promouvoir" et "Restaurer"

produit par	chaîne
release_method	chaîne
La méthode de libération est inconnue si elle n'est pas spécifiée
Enum:
[ Upload, Promote, Rollback ]
Taille	nombre
upload_time	entier
}
CodePushReleaseModification{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
}
CodePushReleasePromote{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
étiquette	chaîne
}
CodePushReleaseMetric{
étiquette *	chaîne
actif *	entier
téléchargé	entier
échoué	entier
installée	entier
}
CodePushStatusMetricMetadata{
clé_déploiement *	chaîne
étiquette	chaîne
version de l'application	chaîne
previous_deployment_key	chaîne
previous_label_or_app_version	chaîne
statut	chaîne
client_unique_id	chaîne
}
UpdateCheckResponse{
target_binary_range	chaîne
la description	chaîne
is_disabled	booléen
est obligatoire	booléen
sortir	nombre entier 
minimum : 1 
maximum : 100
download_url	chaîne
is_available *	booléen
Taille du paquet	nombre
should_run_binary_version	booléen
update_app_version	booléen
package_hash	chaîne
étiquette	chaîne
}
AcquisitionStatusSuccessResponse{
code *	chaîne
Le code indiquant le statut
message *	chaîne
Le message indiquant l'état
}
GDPRPurgeVerifyRequest{
id *	chaîne
ID de déploiement
clé *	chaîne
clé de déploiement
}
GDPRPurgeVerifyResponse{
succès *	booléen
indique si l'opération de purge GDPR réussit ou non
}
AlertOperationResult{
la description:	
Résultat générique pour toute opération d'API d'alerte
request_id *	chaîne
Identificateur de requête unique pour le suivi
}
AlertWebhook{
la description:	
Webhook d'alerte
identifiant	chaîne
L'identifiant unique (UUID) du webhook

nom *	chaîne 
maxLength : 512
nom d'affichage du webhook
url *	chaîne
URL cible du webhook
activée	booléen
Permet de naviguer / désactiver le webhook

event_types *	[
Types d'événements activés pour le webhook
AlertingEventTypes chaîne
Alerting EventTypes enum
Enum:
[ newCrashGroupCreated, newAppReleased ]
]
}
AlertingEventTypes chaîne
Alerting EventTypes enum
Enum:
[ newCrashGroupCreated, newAppReleased ]
AlertWebhookListResult{
la description:	
Liste des webhooks d'alerte enveloppés comme résultat d'opération
valeurs *	[ AlertWebhook{
la description:	
Webhook d'alerte
identifiant	chaîne
L'identifiant unique (UUID) du webhook

nom *	chaîne 
maxLength : 512
nom d'affichage du webhook
url *	chaîne
URL cible du webhook
activée	booléen
Permet de naviguer / désactiver le webhook

event_types *	[
Types d'événements activés pour le webhook
AlertingEventTypes chaîne
Alerting EventTypes enum
Enum:
[ newCrashGroupCreated, newAppReleased ]
]
} ]
}
AlertWebhookPingResult{
la description:	
Résultat de l'opération d'alerte ping de webhook
request_id *	chaîne
Identificateur de requête unique pour le suivi
response_status_code *	entier
Code d'état HTTP renvoyé en réponse à l'appel du webhook
response_reason	chaîne
Raison retournée en réponse à l'appel de webhook
}
AlertEmailSettings{
la description:	
Paramètres de messagerie d'alerte
paramètres *	[
Les paramètres définis par l'utilisateur pour l'application
EventSetting{
la description:	
Paramètre d'événement
event_type *	chaîne
Nom de l'événement
Enum:
[ crash_newCrashGroupCreated ]
valeur *	chaîne
Fréquence de l'événement
Enum:
[ Disabled, Individual, Daily, DailyAndIndividual, Default ]
valeur par défaut	chaîne
Fréquence par défaut de l'événement
Enum:
[ Disabled, Individual, Daily, DailyAndIndividual ]
} ]
}
AlertUserEmailSettingsResult{
la description:	
Alerte par défaut Email Paramètres de l'utilisateur
request_id *	chaîne
Identificateur de requête unique pour le suivi
eTag	chaîne
L'ETag de l'entité
activé *	booléen
Permet de désactiver de force les e-mails au niveau de l'application ou de l'utilisateur
identifiant d'utilisateur	chaîne
L'identifiant unique (UUID) de l'utilisateur

paramètres *	[
Les paramètres définis par l'utilisateur pour l'application
EventSetting{
la description:	
Paramètre d'événement
event_type *	chaîne
Nom de l'événement
Enum:
[ crash_newCrashGroupCreated ]
valeur *	chaîne
Fréquence de l'événement
Enum:
[ Disabled, Individual, Daily, DailyAndIndividual, Default ]
valeur par défaut	chaîne
Fréquence par défaut de l'événement
Enum:
[ Disabled, Individual, Daily, DailyAndIndividual ]
} ]
}
AlertUserAppEmailSettingsResult{
la description:	
Alerte Email Paramètres de l'utilisateur pour une application particulière
request_id *	chaîne
Demande unique
eTag	chaîne
L'ETag de l'entité
activé *	booléen
Permet de désactiver de force les e-mails au niveau de l'application ou de l'utilisateur
identifiant d'utilisateur	chaîne
L'identifiant unique (UUID) de l'utilisateur

paramètres *	[
Les paramètres définis par l'utilisateur pour l'application
EventSetting{ ... } ]
appId	chaîne
ID d'application
user_enabled *	booléen
Un indicateur indiquant si les paramètres sont activés au niveau utilisateur / global

}
AlertingBugtrackerSettings{
la description:	
Paramètres spécifiques de Bugtracker
URL de rappel	chaîne
owner_name *	chaîne
type *	chaîne
type de bugtracker
Enum:
[ github, vsts, jira ]
}
AlertingVstsBugtrackerSettings{
la description:	
Paramètres spécifiques de VSTS bugtracker
URL de rappel	chaîne
owner_name *	chaîne
type *	chaîne
type de bugtracker
Enum:
[ github, vsts, jira ]
vsts_project_id *	chaîne
vsts_project_uri *	chaîne
vsts_project_name	chaîne
vsts_account_name	chaîne
vsts_area_path	chaîne
vsts_default_payload	{
}
}
AlertingGithubBugtrackerSettings{
la description:	
Paramètres spécifiques de Github bugtracker
URL de rappel	chaîne
owner_name *	chaîne
type *	chaîne
type de bugtracker
Enum:
[ github, vsts, jira ]
github_repo_id *	entier
github_repo_name *	chaîne
github_label	chaîne
}
AlertingJiraBugtrackerSettings{
la description:	
Paramètres spécifiques de Jira bugtracker
URL de rappel	chaîne
owner_name *	chaîne
type *	chaîne
type de bugtracker
Enum:
[ github, vsts, jira ]
jira_project_id *	entier
jira_project_name *	chaîne
}
AlertingBugtracker{
la description:	
Alerte ressource de bugtracker
type	chaîne
type de bugtracker
Enum:
[ github, vsts, jira ]
Etat	chaîne
état bugtracker
Enum:
[ activé, désactivé, non autorisé ]
token_id	chaîne
Identifiant du jeton OAuth
event_types	[
Types d'événements activés pour bugtracker
AlertingEventTypes chaîne
Alerting EventTypes enum
Enum:
[ newCrashGroupCreated, newAppReleased ]
]
crash_count_threshold	entier
Seuil pour le nombre de plantages sur lesquels créer un bug
paramètres	AlertingBugtrackerRéglages{
la description:	
Paramètres spécifiques de Bugtracker
URL de rappel	chaîne
owner_name *	chaîne
type *	chaîne
type de bugtracker
Enum:
[ github, vsts, jira ]
}
}
AlertBugTrackerReposResult{
la description:	
Liste des référentiels de suivi des bogues
repo_type	chaîne
Enum:
[ github, vsts, jira ]
référentiels *	[ AlertBugTrackerRepo{
la description:	
Objet Repostiory
nom *	chaîne
url *	chaîne
id *	chaîne
la description	chaîne
privé	booléen
propriétaire	AlertBugTrackerRepoOwner{
la description:	
Objet propriétaire du référentiel
prénom	chaîne
identifiant	chaîne
s'identifier	chaîne
}
}
}
AlertBugTrackerRepo{
la description:	
Objet Repostiory
nom *	chaîne
url *	chaîne
id *	chaîne
la description	chaîne
privé	booléen
propriétaire	AlertBugTrackerRepoOwner{
la description:	
Objet propriétaire du référentiel
prénom	chaîne
identifiant	chaîne
s'identifier	chaîne
}
}
AlertBugTrackerRepoOwner{
la description:	
Objet propriétaire du référentiel
prénom	chaîne
identifiant	chaîne
s'identifier	chaîne
}
AlertCrashGroupStateChange{
la description:	
Paramètre de correction AlertCrashGroup
Etat	chaîne
Enum:
[ Ouvert, Fermé, Ignoré ]
}
AlertingAccessTokenResponse{
la description:	
Accéder aux détails du jeton
access_token_id *	chaîne
ID du jeton d'accès
external_provider_name *	chaîne
Nom du fournisseur externe
Enum:
[ github, vsts, jira ]
external_user_email *	chaîne
L'adresse e-mail de l'utilisateur externe qui s'authentifie auprès du fournisseur oauth externe
external_account_name *	{
la description:	
Le nom du compte de l'utilisateur externe utilisé pour s'authentifier auprès du fournisseur oauth externe ou de l'authentification de base
}
}
EventSetting{
la description:	
Paramètre d'événement
event_type *	chaîne
Nom de l'événement
Enum:
[ crash_newCrashGroupCreated ]
valeur *	chaîne
Fréquence de l'événement
Enum:
[ Disabled, Individual, Daily, DailyAndIndividual, Default ]
valeur par défaut	chaîne
Fréquence par défaut de l'événement
Enum:
[ Disabled, Individual, Daily, DailyAndIndividual ]
}
AlertingEvent{
la description:	
Événement d'alerte
event_timestamp *	chaîne
Heure ISO 8601 date à laquelle l'événement a été généré
event_id *	chaîne
Un identifiant unique pour cette instance d'événement. Utile pour la déduplication
Propriétés	{
la description:	
Obsolète. Utilisez emailProperties.
}
}
NewCrashGroupAlertingEvent{
la description:	
Nouvel événement d'alerte de groupe de crash
event_timestamp *	chaîne
Heure ISO 8601 date à laquelle l'événement a été généré
event_id *	chaîne
Un identifiant unique pour cette instance d'événement. Utile pour la déduplication
Propriétés	{
la description:	
Obsolète. Utilisez emailProperties.
}
crash_group_properties	{
la description:	
Propriétés du nouveau groupe de crash
id *	chaîne
nom *	chaîne
raison *	chaîne
url *	chaîne
app_display_name *	chaîne
app_platform *	chaîne
app_version *	chaîne
stack_trace *	[ chaîne ]
}
}
NewAppReleaseAlertingEvent{
la description:	
Nouvel événement d'alerte de version d'application
event_timestamp *	chaîne
Heure ISO 8601 date à laquelle l'événement a été généré
event_id *	chaîne
Un identifiant unique pour cette instance d'événement. Utile pour la déduplication
Propriétés	{
la description:	
Obsolète. Utilisez emailProperties.
}
user_ids	[
Liste des utilisateurs qui ont besoin de recevoir une notification par email. Si ce n'est pas NULL, seuls les emails seront déclenchés même si l'événement nécessite l'appel de webhooks ou d'autres actions.

chaîne ]
app_release_properties	{
la description:	
Propriétés de la nouvelle version de l'application
app_name *	chaîne
app_display_name *	chaîne
release_id *	chaîne
plateforme *	chaîne
uploaded_at *	chaîne
Date et heure au format ISO 8601
empreinte digitale	chaîne
notes de version	chaîne
version *	chaîne
SHORT_VERSION *	chaîne
min_os	chaîne
mandatory_update	booléen
taille *	entier
Provisioning_profile_name	chaîne
Provisioning_profile_type	chaîne
bundle_identifier *	chaîne
install_link *	chaîne
icon_link	chaîne
distribution_group_id	chaîne
}
}
BugTrackerIssuesResult{
la description:	
Renvoie une liste de tous les problèmes associés à un dépôt
problèmes	[ BugTrackerIssueResult{
la description:	
Objet renvoyé en réponse à l'obtention d'un problème de suivi des bogues lié à un ID de groupe de blocage
identifiant	chaîne
url	chaîne
Titre	chaîne
bug_tracker_type	chaîne
Enum:
Tableau [ 3 ]
repo_name	chaîne
mobile_center_id	chaîne
type d'événement	chaîne
}
}
BugTrackerIssueResult{
la description:	
Objet renvoyé en réponse à l'obtention d'un problème de suivi des bogues lié à un ID de groupe de blocage
identifiant	chaîne
url	chaîne
Titre	chaîne
bug_tracker_type	chaîne
Enum:
[ github, vsts, jira ]
repo_name	chaîne
mobile_center_id	chaîne
type d'événement	chaîne
}
EventResponseResult{
la description:	
Objet renvoyé en réponse à l'acceptation d'un événement
request_id *	chaîne
Identificateur de requête unique pour le suivi
}
AlertingError{
la description:	
Erreur de service d'alerte
request_id *	chaîne
Identificateur de requête unique pour le suivi
code *	entier
Le code d'état renvoyé par l'API. Cela peut être 400 ou 404 ou 409 ou 500.
Enum:
[ 400, 404, 409, 500 ]
message	chaîne
La raison de la demande a échoué
}
AggregatedBillingInformation{
la description:	
Informations de facturation agrégées pour un utilisateur ou une organisation
version	chaîne
Version du schéma d'informations de facturation
horodatage	chaîne ($ dateTime )
La date-heure ISO 8601 de la dernière modification
identifiant	chaîne
ID de l'utilisateur ou de l'organisation
billingPlans	FacturationInformationPlans{
la description:	
Section Plans de facturation dans les informations de facturation
buildService	ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
pushService	ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
testService	ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
}
usage	BillingResourceUsage{
la description:	
Section Utilisation dans les informations de facturation
buildService	ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
pushService	ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
testService	ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
}
}
AttributesValues{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
BillingError{
la description:	
Erreur
Erreur	{
code	entier
Le code d'état renvoyé par l'API. Ça peut être 400 ou 403 ou 500.
Enum:
[ 400, 403, 500 ]
message	chaîne
La raison de la demande a échoué
}
}
BillingInformationPlans{
la description:	
Section Plans de facturation dans les informations de facturation
buildService	ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
pushService	ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
testService	ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
}
Période de facturation{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
BillingPlansChangeTypeResponse{
la description:	
Les réponses aux demandes qui détectent les plans de facturation changent de type
résultat	chaîne
Enum:
[ Aucun changement, rétrogradation, mise à niveau ]
}
BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
BillingPlansSelection{
la description:	
Sélection d'un plan de facturation pour un ou plusieurs services
buildService	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
pushService	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
testService	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
BillingResourceUsage{
la description:	
Section Utilisation dans les informations de facturation
buildService	ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
pushService	ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
testService	ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
}
GdprVerificationResult{
la description:	
GDPR teste le résultat de la vérification
statut	booléen
Statut de vérification Vrai signifie que la vérification a été réussie.
message	chaîne
Message d'erreur facultatif si la vérification a échoué.
}
GitHubAccount{
la description:	
Informations sur le compte GitHub
identifiant	entier
Identifiant du compte GitHub
Type de compte	chaîne
Type de compte GitHub
Enum:
[ Utilisateur, Organisation ]
}
GitHubMarketplacePlan{
la description:	
Plan du marché GitHub
identifiant	entier
Id du plan GitHub
}
GitHubMarketplaceAchat{
la description:	
Achat de GitHub Marketplace
Compte	GitHubAccount{
la description:	
Informations sur le compte GitHub
identifiant	entier
Identifiant du compte GitHub
Type de compte	chaîne
Type de compte GitHub
Enum:
[ Utilisateur, Organisation ]
}
plan	GitHubMarketplacePlan{
la description:	
Plan du marché GitHub
identifiant	entier
Id du plan GitHub
}
}
MétriquesValeurs{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
ServiceBillingPlans{
la description:	
Plans de facturation pour un seul service
canSelectTrialPlan	booléen
Le client peut-il sélectionner un plan d'essai pour ce service (s'il existe)?

lastTrialPlanExpirationTime	chaîne ($ dateTime )
Heure d'expiration du dernier plan d'essai sélectionné. Sera nul si le plan d'essai n'a pas été utilisé.
currentBillingPeriod	BillingPeriod{
la description:	
Plans de facturation pour une période donnée
Heure de début	chaîne ($ dateTime )
Début de la période inclusif
heure de fin	chaîne ($ dateTime )
Fin exclusive de la période.
par Compte	BillingPlanSelection{
la description:	
Sélection d'un plan de facturation
compter	entier
Nombre d'instances du plan de facturation
plan	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
}
}
}
ServiceResourceUsage{
la description:	
Utilisation des ressources pour un seul service Mobile Center
currentUsagePeriod	UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
}
UsagePeriod{
la description:	
Utilisation pour une seule période
Heure de début	chaîne ($ dateTime )
Heure de début incluse de la période d'utilisation
heure de fin	chaîne ($ dateTime )
Heure de fin exclusive de la période d'utilisation.
par Compte	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
byApp	MetricsValuesByApp{
la description:	
Une collection de valeurs numériques nommées regroupées par application
<*>:	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
}
}
UsageRecordStatus{
la description:	
Statut de la création de l'enregistrement d'utilisation
expectedLatestBuildExists	booléen
L'âge de l'enregistrement d'utilisation du service de génération le plus récent se situe-t-il dans les limites attendues
expectedLatestPushExists	booléen
L'âge du dernier enregistrement d'utilisation du service Push dans les limites attendues
expectedLatestTestExists	booléen
L'âge de l'enregistrement d'utilisation du service de test le plus récent se situe-t-il dans les limites attendues
latestBuildUsageRecordTime	chaîne ($ dateTime )
Heure de l'enregistrement d'utilisation du service de génération le plus récent
latestPushUsageRecordTime	chaîne ($ dateTime )
Heure de l'enregistrement d'utilisation du service Push le plus récent
latestTestUsageRecordTime	chaîne ($ dateTime )
Heure de l'enregistrement d'utilisation du service de test le plus récent
}
VersionedBillingPlan{
la description:	
Plan de facturation avec une version
document	BillingPlan{
la description:	
Plan de facturation
identifiant	chaîne
L'ID du plan de facturation
version	chaîne
Version du schéma du plan de facturation
prix	nombre
Prix ​​du plan de facturation
prixBucket	entier
Seau de prix du plan de facturation. Les plans gratuits commencent par 0, les forfaits payants ont des prix plus élevés

paymentSource	chaîne
Service qui reçoit les paiements pour ce plan de facturation.
Enum:
[ Aucun, AppCenter, GitHub, Xtc ]
un service	chaîne
Nom du service auquel le plan s'applique.
Enum:
[ Construire, Pousser, Test ]
limites	MetricsValues{
la description:	
Une collection de valeurs numériques nommées
<*>:	nombre
}
les attributs	AttributsValeurs{
la description:	
Collection de valeurs d'attribut.
<*>:	{
}
}
}
etag	chaîne
La version de l'objet
}
MessageEnvelope{
la description:	
Enveloppe pour les messages envoyés aux acteurs
ID du message	chaîne
Identifiant unique du message
type de message	chaîne
Type du message
message	{
la description:	
Corps du message
}
}
DataSubjectRightEmailRequest{
email *	chaîne
Email utilisé pour annuler la suppression avec les en-têtes x-authz-bypass

}
DataSubjectRightResponse{
jeton *	chaîne ($ uuid )
Identifiant de requête unique
createdAt *	chaîne ($ date-heure )
Horodatage au format ISO 8601 de la date de création de la demande.
}
DataSubjectRightStatusResponse{
sasUrl	chaîne
Azure Storage (SAS) URL de la signature d'accès partagé pour les données utilisateur exportées.

sasUrlExpired	booléen
Si l'URL de la signature d'accès partagé Azure Storage (SAS) a expiré ou non.

statut *	chaîne
Statut de la demande de la personne concernée
Enum:
[ Aucun, créé, mis en file d'attente, en cours d'exécution, terminé, a échoué ]
message *	chaîne
message d'explication du statut
}