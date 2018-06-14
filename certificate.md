genrar clave privada

```
sudo openssl req -new -nodes -out ng-cert.pem -config ./openssl.cnf 
Generating a 2048 bit RSA private key
.............+++
........................................................+++
writing new private key to 'key.pem'
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Nombre de la organización [TP7-redes]:     
Departamento []:redes
Correo electrónico []:redes@redes.redes
Ciudad [Cordoba]: 
Estado o provincia [Cordoba]:
Código ISO del pais (dos letras) [AR]:
Nombre común (nombre del host o IP) []:strapi.sergiomartin.tp7
```
otracosa

```
sudo openssl ca -out ng.pem -config ./openssl.cnf -days 365 -infiles ng-cert.pem 
Using configuration from ./openssl.cnf
Enter pass phrase for ./privado/cakey.pem:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
organizationName      :PRINTABLE:'TP7-redes'
organizationalUnitName:PRINTABLE:'redes'
emailAddress          :IA5STRING:'redes@redes.redes'
localityName          :PRINTABLE:'Cordoba'
stateOrProvinceName   :PRINTABLE:'Cordoba'
countryName           :PRINTABLE:'AR'
commonName            :PRINTABLE:'strapi.sergiomartin.tp7'
Certificate is to be certified until Jun 14 16:46:51 2019 GMT (365 days)
Sign the certificate? [y/n]:y


1 out of 1 certificate requests certified, commit? [y/n]y
Write out database with 1 new entries
Data Base Updated
```
cambios locales

```
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl/CA $ cd ..
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ ls
CA  ng-key.pem  ng.pem
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ rm ng-key.pem 
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ rm ng.pem 
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ cp -iv CA/key.pem ./ng-key.pem
'CA/key.pem' -> './ng-key.pem'
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ cp -iv CA/ng.pem ./ng.pem
'CA/ng.pem' -> './ng.pem'
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ ls
CA  ng-key.pem  ng.pem
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ cd CA/
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl/CA $ sudo openssl x509 -in cacert.pem -inform PEM -out TP7-redes.crt
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl/CA $ ls
cacert.pem    certindex       certindex.attr.old  contador      key.pem      ng.pem       privado
certificados  certindex.attr  certindex.old       contador.old  ng-cert.pem  openssl.cnf  TP7-redes.crt
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl/CA $ cd ..
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src/ssl $ cd ..
sergio@sergio-X510UQ ~/Documentos/TP7_Redes_App/src $ sudo docker-compose up
```
cambio final y resultado
```
sudo docker exec -it src_h13_1 bash
root@8ea962b5300b:/go# curl https://strapi.sergiomartin.tp7
curl: (6) Could not resolve host: strapi.sergiomartin.tp7
root@8ea962b5300b:/go# curl https://[2001:aaaa:aaaa:9::4]  
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: http://curl.haxx.se/docs/sslcerts.html

curl performs SSL certificate verification by default, using a "bundle"
 of Certificate Authority (CA) public keys (CA certs). If the default
 bundle file isn't adequate, you can specify an alternate file
 using the --cacert option.
If this HTTPS server uses a certificate signed by a CA represented in
 the bundle, the certificate verification probably failed due to a
 problem with the certificate (it might be expired, or the name might
 not match the domain name in the URL).
If you'd like to turn off curl's verification of the certificate, use
 the -k (or --insecure) option.
root@8ea962b5300b:/go# update
bash: update: command not found
root@8ea962b5300b:/go# update-ca-certificates 
Updating certificates in /etc/ssl/certs... 0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d....done.
root@8ea962b5300b:/go# dpkg-reconfigure ca-certificates  
debconf: unable to initialize frontend: Dialog
debconf: (No usable dialog-like program is installed, so the dialog based frontend cannot be used. at /usr/share/perl5/Debconf/FrontEnd/Dialog.pm line 76.)
debconf: falling back to frontend: Readline
ca-certificates configuration
-----------------------------

This package may install new CA (Certificate Authority) certificates when 
upgrading. You may want to check such new CA certificates and select only 
certificates that you trust.

 - yes: new CA certificates will be trusted and installed;
 - no : new CA certificates will not be installed by default;
 - ask: prompt for each new CA certificate.

  1. yes  2. no  3. ask

Trust new certificates from certificate authorities? 1


This package installs common CA (Certificate Authority) certificates in 
/usr/share/ca-certificates. . Please select the certificate authorities you 
trust so that their certificates are installed into /etc/ssl/certs. They will be
compiled into a single /etc/ssl/certs/ca-certificates.crt file.

  1. extra/TP7-redes.crt
  2. mozilla/ACCVRAIZ1.crt
  3. mozilla/ACEDICOM_Root.crt
  4. mozilla/AC_Raíz_Certicámara_S.A..crt
  5. mozilla/Actalis_Authentication_Root_CA.crt
  6. mozilla/AddTrust_External_Root.crt
  7. mozilla/AddTrust_Low-Value_Services_Root.crt
  8. mozilla/AddTrust_Public_Services_Root.crt
  9. mozilla/AddTrust_Qualified_Certificates_Root.crt
  10. mozilla/AffirmTrust_Commercial.crt
  11. mozilla/AffirmTrust_Networking.crt
  12. mozilla/AffirmTrust_Premium.crt
  13. mozilla/AffirmTrust_Premium_ECC.crt
  14. mozilla/ApplicationCA_-_Japanese_Government.crt
  15. mozilla/Atos_TrustedRoot_2011.crt
  16. mozilla/Autoridad_de_Certificacion_Firmaprofesional_CIF_A62634068.crt
  17. mozilla/Baltimore_CyberTrust_Root.crt
  18. mozilla/Buypass_Class_2_CA_1.crt
  19. mozilla/Buypass_Class_2_Root_CA.crt
  20. mozilla/Buypass_Class_3_Root_CA.crt
  21. mozilla/CA_Disig_Root_R1.crt
  22. mozilla/CA_Disig_Root_R2.crt
  23. mozilla/CA_WoSign_ECC_Root.crt
  24. mozilla/CFCA_EV_ROOT.crt
  25. mozilla/CNNIC_ROOT.crt
  26. mozilla/COMODO_Certification_Authority.crt
  27. mozilla/COMODO_ECC_Certification_Authority.crt
  28. mozilla/COMODO_RSA_Certification_Authority.crt
  29. mozilla/Camerfirma_Chambers_of_Commerce_Root.crt
  30. mozilla/Camerfirma_Global_Chambersign_Root.crt
  31. mozilla/Certification_Authority_of_WoSign_G2.crt
  32. mozilla/Certigna.crt
  33. mozilla/Certinomis_-_Autorité_Racine.crt
  34. mozilla/Certinomis_-_Root_CA.crt
  35. mozilla/Certplus_Class_2_Primary_CA.crt
  36. mozilla/Certplus_Root_CA_G1.crt
  37. mozilla/Certplus_Root_CA_G2.crt
  38. mozilla/Certum_Root_CA.crt
  39. mozilla/Certum_Trusted_Network_CA.crt
  40. mozilla/Certum_Trusted_Network_CA_2.crt
  41. mozilla/Chambers_of_Commerce_Root_-_2008.crt
  42. mozilla/China_Internet_Network_Information_Center_EV_Certificates_Root.crt
  43. mozilla/ComSign_CA.crt
  44. mozilla/Comodo_AAA_Services_root.crt
  45. mozilla/Comodo_Secure_Services_root.crt
  46. mozilla/Comodo_Trusted_Services_root.crt
  47. mozilla/Cybertrust_Global_Root.crt
  48. mozilla/D-TRUST_Root_Class_3_CA_2_2009.crt
  49. mozilla/D-TRUST_Root_Class_3_CA_2_EV_2009.crt
  50. mozilla/DST_ACES_CA_X6.crt
  51. mozilla/DST_Root_CA_X3.crt
  52. mozilla/Deutsche_Telekom_Root_CA_2.crt
  53. mozilla/DigiCert_Assured_ID_Root_CA.crt
  54. mozilla/DigiCert_Assured_ID_Root_G2.crt
  55. mozilla/DigiCert_Assured_ID_Root_G3.crt
  56. mozilla/DigiCert_Global_Root_CA.crt
  57. mozilla/DigiCert_Global_Root_G2.crt
  58. mozilla/DigiCert_Global_Root_G3.crt
  59. mozilla/DigiCert_High_Assurance_EV_Root_CA.crt
  60. mozilla/DigiCert_Trusted_Root_G4.crt
  61. mozilla/E-Tugra_Certification_Authority.crt
  62. mozilla/EBG_Elektronik_Sertifika_Hizmet_Sağlayıcısı.crt
  63. mozilla/EC-ACC.crt
  64. mozilla/EE_Certification_Centre_Root_CA.crt
  65. mozilla/Entrust.net_Premium_2048_Secure_Server_CA.crt
  66. mozilla/Entrust_Root_Certification_Authority.crt
  67. mozilla/Entrust_Root_Certification_Authority_-_EC1.crt
  68. mozilla/Entrust_Root_Certification_Authority_-_G2.crt
  69. mozilla/Equifax_Secure_CA.crt
  70. mozilla/Equifax_Secure_Global_eBusiness_CA.crt
  71. mozilla/Equifax_Secure_eBusiness_CA_1.crt
  72. mozilla/GeoTrust_Global_CA.crt
  73. mozilla/GeoTrust_Global_CA_2.crt
  74. mozilla/GeoTrust_Primary_Certification_Authority.crt
  75. mozilla/GeoTrust_Primary_Certification_Authority_-_G2.crt
  76. mozilla/GeoTrust_Primary_Certification_Authority_-_G3.crt
  77. mozilla/GeoTrust_Universal_CA.crt
  78. mozilla/GeoTrust_Universal_CA_2.crt
  79. mozilla/GlobalSign_ECC_Root_CA_-_R4.crt
  80. mozilla/GlobalSign_ECC_Root_CA_-_R5.crt
  81. mozilla/GlobalSign_Root_CA.crt
  82. mozilla/GlobalSign_Root_CA_-_R2.crt
  83. mozilla/GlobalSign_Root_CA_-_R3.crt
  84. mozilla/Global_Chambersign_Root_-_2008.crt
  85. mozilla/Go_Daddy_Class_2_CA.crt
  86. mozilla/Go_Daddy_Root_Certificate_Authority_-_G2.crt
  87. mozilla/Hellenic_Academic_and_Research_Institutions_ECC_RootCA_2015.crt
  88. mozilla/Hellenic_Academic_and_Research_Institutions_RootCA_2011.crt
  89. mozilla/Hellenic_Academic_and_Research_Institutions_RootCA_2015.crt
  90. mozilla/Hongkong_Post_Root_CA_1.crt
  91. mozilla/IGC_A.crt
  92. mozilla/ISRG_Root_X1.crt
  93. mozilla/IdenTrust_Commercial_Root_CA_1.crt
  94. mozilla/IdenTrust_Public_Sector_Root_CA_1.crt
  95. mozilla/Izenpe.com.crt
  96. mozilla/Juur-SK.crt
  97. mozilla/Microsec_e-Szigno_Root_CA.crt
  98. mozilla/Microsec_e-Szigno_Root_CA_2009.crt
  99. mozilla/NetLock_Arany_=Class_Gold=_Főtanúsítvány.crt
  100. mozilla/Network_Solutions_Certificate_Authority.crt
  101. mozilla/OISTE_WISeKey_Global_Root_GA_CA.crt
  102. mozilla/OISTE_WISeKey_Global_Root_GB_CA.crt
  103. mozilla/OpenTrust_Root_CA_G1.crt
  104. mozilla/OpenTrust_Root_CA_G2.crt
  105. mozilla/OpenTrust_Root_CA_G3.crt
  106. mozilla/PSCProcert.crt
  107. mozilla/QuoVadis_Root_CA.crt
  108. mozilla/QuoVadis_Root_CA_1_G3.crt
  109. mozilla/QuoVadis_Root_CA_2.crt
  110. mozilla/QuoVadis_Root_CA_2_G3.crt
  111. mozilla/QuoVadis_Root_CA_3.crt
  112. mozilla/QuoVadis_Root_CA_3_G3.crt
  113. mozilla/RSA_Security_2048_v3.crt
  114. mozilla/Root_CA_Generalitat_Valenciana.crt
  115. mozilla/S-TRUST_Authentication_and_Encryption_Root_CA_2005_PN.crt
  116. mozilla/S-TRUST_Universal_Root_CA.crt
  117. mozilla/SZAFIR_ROOT_CA2.crt
  118. mozilla/SecureSign_RootCA11.crt
  119. mozilla/SecureTrust_CA.crt
  120. mozilla/Secure_Global_CA.crt
  121. mozilla/Security_Communication_EV_RootCA1.crt
  122. mozilla/Security_Communication_RootCA2.crt
  123. mozilla/Security_Communication_Root_CA.crt
  124. mozilla/Sonera_Class_2_Root_CA.crt
  125. mozilla/Staat_der_Nederlanden_EV_Root_CA.crt
  126. mozilla/Staat_der_Nederlanden_Root_CA_-_G2.crt
  127. mozilla/Staat_der_Nederlanden_Root_CA_-_G3.crt
  128. mozilla/Starfield_Class_2_CA.crt
  129. mozilla/Starfield_Root_Certificate_Authority_-_G2.crt
  130. mozilla/Starfield_Services_Root_Certificate_Authority_-_G2.crt
  131. mozilla/StartCom_Certification_Authority.crt
  132. mozilla/StartCom_Certification_Authority_2.crt
  133. mozilla/StartCom_Certification_Authority_G2.crt
  134. mozilla/SwissSign_Gold_CA_-_G2.crt
  135. mozilla/SwissSign_Platinum_CA_-_G2.crt
  136. mozilla/SwissSign_Silver_CA_-_G2.crt
  137. mozilla/Swisscom_Root_CA_1.crt
  138. mozilla/Swisscom_Root_CA_2.crt
  139. mozilla/Swisscom_Root_EV_CA_2.crt
  140. mozilla/T-TeleSec_GlobalRoot_Class_2.crt
  141. mozilla/T-TeleSec_GlobalRoot_Class_3.crt
  142. mozilla/TC_TrustCenter_Class_3_CA_II.crt
  143. mozilla/TURKTRUST_Certificate_Services_Provider_Root_2007.crt
  144. mozilla/TWCA_Global_Root_CA.crt
  145. mozilla/TWCA_Root_Certification_Authority.crt
  146. mozilla/Taiwan_GRCA.crt
  147. mozilla/TeliaSonera_Root_CA_v1.crt
  148. mozilla/Trustis_FPS_Root_CA.crt
  149. mozilla/TÜBİTAK_UEKAE_Kök_Sertifika_Hizmet_Sağlayıcısı_-_Sürüm_3.crt
  150. mozilla/TÜRKTRUST_Elektronik_Sertifika_Hizmet_Sağlayıcısı_H5.crt
  151. mozilla/TÜRKTRUST_Elektronik_Sertifika_Hizmet_Sağlayıcısı_H6.crt
  152. mozilla/USERTrust_ECC_Certification_Authority.crt
  153. mozilla/USERTrust_RSA_Certification_Authority.crt
  154. mozilla/UTN_USERFirst_Email_Root_CA.crt
  155. mozilla/UTN_USERFirst_Hardware_Root_CA.crt
  156. mozilla/VeriSign_Class_3_Public_Primary_Certification_Authority_-_G4.crt
  157. mozilla/VeriSign_Class_3_Public_Primary_Certification_Authority_-_G5.crt
  158. mozilla/VeriSign_Universal_Root_Certification_Authority.crt
  159. mozilla/Verisign_Class_1_Public_Primary_Certification_Authority.crt
  160. mozilla/Verisign_Class_1_Public_Primary_Certification_Authority_-_G3.crt
  161. mozilla/Verisign_Class_2_Public_Primary_Certification_Authority_-_G2.crt
  162. mozilla/Verisign_Class_2_Public_Primary_Certification_Authority_-_G3.crt
  163. mozilla/Verisign_Class_3_Public_Primary_Certification_Authority.crt
  164. mozilla/Verisign_Class_3_Public_Primary_Certification_Authority_-_G3.crt
  165. mozilla/Visa_eCommerce_Root.crt
  166. mozilla/WellsSecure_Public_Root_Certificate_Authority.crt
  167. mozilla/WoSign.crt
  168. mozilla/WoSign_China.crt
  169. mozilla/XRamp_Global_CA_Root.crt
  170. mozilla/certSIGN_ROOT_CA.crt
  171. mozilla/ePKI_Root_Certification_Authority.crt
  172. mozilla/thawte_Primary_Root_CA.crt
  173. mozilla/thawte_Primary_Root_CA_-_G2.crt
  174. mozilla/thawte_Primary_Root_CA_-_G3.crt
  175. spi-inc.org/spi-cacert-2008.crt
  176. none of the above

(Enter the items you want to select, separated by spaces.)

Certificates to activate: 1


Updating certificates in /etc/ssl/certs... 1 added, 174 removed; done.
Processing triggers for ca-certificates (20141019+deb8u3) ...
Updating certificates in /etc/ssl/certs... 0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d....done.
root@8ea962b5300b:/go# curl https://[2001:aaaa:aaaa:9::4]
curl: (51) SSL: certificate subject name 'strapi.sergiomartin.tp7' does not match target host name '2001:aaaa:aaaa:9::4'
root@8ea962b5300b:/go# apt-get install nano
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Suggested packages:
  spell
The following NEW packages will be installed:
  nano
0 upgraded, 1 newly installed, 0 to remove and 33 not upgraded.
Need to get 369 kB of archives.
After this operation, 1707 kB of additional disk space will be used.
Get:1 http://deb.debian.org/debian/ jessie/main nano amd64 2.2.6-3 [369 kB]
Fetched 369 kB in 9s (40.0 kB/s)
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package nano.
(Reading database ... 15259 files and directories currently installed.)
Preparing to unpack .../nano_2.2.6-3_amd64.deb ...
Unpacking nano (2.2.6-3) ...
Setting up nano (2.2.6-3) ...
update-alternatives: using /bin/nano to provide /usr/bin/editor (editor) in auto mode
update-alternatives: using /bin/nano to provide /usr/bin/pico (pico) in auto mode
root@8ea962b5300b:/go# nano /etc/resolv.conf 
root@8ea962b5300b:/go# curl https://strapi.sergiomartin.tp7
<!doctype html>

<html>
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
    <title>Welcome to your Strapi app</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
      * {
        -webkit-box-sizing: border-box;
      }

      body, html {
        margin: 0;
        padding: 40px 0;
      }

      body {
        font: 17px/1.5 "Lucida Grande", "Lucida Sans Unicode", Helvetica, Arial, Verdana, sans-serif;
        background: white;
        margin: 0;
        color: #33333d;
        overflow-y: scroll;
        overflow-x: hidden;
      }

      h1 {
        font-size: 1.6em;
        margin-top: 0;
      }

      h2 {
        margin-top: 44px;
        font-size: 1.3em;
      }

      h3 {
        margin-top: 30px;
        font-size: 1em;
      }

      section {
        margin: 0 5.555555555555555%;
      }

      p {
        font-family: "Lucida Grande", "Lucida Sans Unicode", Helvetica, Arial, Verdana, sans-serif;
      }

      a {
        color: #33a0c0;
      }

      code {
        font-family: monospace;
        font-size: 1.1em;
      }

      pre {
        background: white;
        border-top: 1px solid #eee;
        border-bottom: 1px solid #eee;
        padding: 25px;
        font-family: monospace;
        overflow-x: auto;
      }

      .wrapper {
        padding: 0 .75em;
        -webkit-box-sizing: border-box;
        -moz-box-sizing: border-box;
        box-sizing: border-box;
      }

      @media screen and (min-width:40em) {
        body {
          font-size: 1.0625em;
        }
      }

      @media screen and (min-width:45em) {
        body {
          font-size: 1em;
        }
      }

      @media screen and (min-width:55.5em) {
        body {
          font-size: 1.0625em;
        }
      }

      @media screen and (min-width:61.5em) {
        body {
          font-size: 1em;
        }
        section {
          margin: 0 16.666666666666664%;
        }
      }

      @media screen and (min-width:75em) {
        body {
          font-size: 1.0625em;
        }
      }

      @media screen and (min-width:87em) {
        body {
          font-size: 1em;
        }
        section {
          margin: 0 27.77777777777778%;
        }
      }

      @media screen and (min-width:105em) {
        body {
          font-size: 1.0625em;
        }
      }

      @media screen and (min-width:117em) {
        section {
          margin: 0 5.555555555555555%;
        }
        section .wrapper {
          width: 37.5%;
          margin-left: 25%;
        }
      }

      @media screen and (min-width:130em) {
        body {
          font-size: 1.125em;
          max-width: 160em;
        }
      }
    </style>
  </head>
  <body lang="en">
    <section>
      <div class="wrapper">
        <h1>Welcome.</h1>
        <p>You successfully created your Strapi application.</p>
        <p>You are looking at: <code>./public/index.html</code>.</p>
        <p>Your built-in admin panel is available at <a href="/admin" target="blank">/admin</a>.
        <h2>Create your first API</h2>
        <p>Easily generate a complete API with controllers, models and routes using:</p>
        <pre><code class="lang-bash">$ strapi generate:api &lt;apiName&gt;</code></pre>
        <h2>Resources</h2>
        <p>You'll probably also want to learn how to customize your application, set up security and configure your data sources.</p>
        <p>For more help getting started, check out:
          <ul>
            <li><a href="http://strapi.io/documentation/introduction" target="blank">Documentation</a></li>
            <li><a href="https://github.com/strapi/strapi" target="blank">Repository on GitHub</a></li>
            <li><a href="https://twitter.com/strapijs" target="blank">news on Twitter</a></li>
            <li><a href="http://slack.strapi.io" target="blank">Real-time support on Slack</a></li>
          </ul>
        </p>
      </div>
    </section>
  </body>
</html>
root@8ea962b5300b:/go# 
```