# BC Badge

# Introduction
This repository is used to keep the Berau Coal's ID card preview. There are several types of ID card, including:
* ID Card which applicable for Employees, Contractors, Subcontractors, Study.
* Guest ID Card which applicable for Temporary Workers and Visitors.
* SIMPER which applicable for Employees, Contractors and Subcontractors.
* KIMPER which applicable for Employees, Contractors and Subcontractors.
* Land Clearing.
* Dumping Operator.
* Transhipment Access Card.

# Project Directory
* `/asset` - keep logo, font and other assets.
* `/css` - css files, separated into different css files for each type.
* `index.html` - preview of ID Card.

# Badges
## ID Card
### Code
```html
<div class="badge badge--id">
   <div class="badge__header">
       <div class="header__company">
           <img src="asset/berau-logo.svg">
       </div>
       <div class="header__type">
          <div class="type__title">
              <p>ID CARD</p>
          </div>
          <div class="type__subtitle">
              <p>KARYAWAN</p> ** Replace with other ID Card subtype, i.e. Kontraktor, Subkontraktor, etc.
          </div>
       </div>
    </div>
    <div class="badge__body">
       <img class="user__picture" src="http://www.saparch.com/public/widget/1_widget_john-doe.png"> ** Replace with user Image
    </div>
    <div class="badge__footer">
       <h3 class="user__name">Heru Sukoco</h3> ** Replace with user name.
       <p class="user__label">BMO1-123</p> ** Replace with NIK
       <p class="website">www.beraucoal.co.id</p>
    </div>
</div>
```