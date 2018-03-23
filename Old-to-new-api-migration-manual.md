Introduction
============

The new api follows the [jsonapi](http://jsonapi.org/) convention. The responses are json, just like in the old api, but:
1. The top level contains a `data` key that contains the primary data. In the old api the top level contains the primary data.
2. The new api uses pagination. Any response except for the `/v1/availabilities/search` action contains a `links` key that contains links to `first`, `self`, `next`, `prev` and `last` to traverse the pages.
3. The new api includes the api key as part of a `Authorization` HTTP header instead of a query string parameter.
4. The new api allows you to fetch multiple locales at once, instead of one locale at a time. The requested locales can be passed as a `Accept-Language` HTTP header, and every translated field contains a hash mapping language codes to the content for that language.
5. For the new api you should use the `API_KEY` for your tour operator account instead of the `API_KEY` for the park. If you dont have a tour operator account yet, you can create one by clicking [here](https://app.bookingexperts.nl/nl/tour_operator_group_accounts/new).

In this document we will give examples on how the old and the new api handles things with `curl` commands. To run these commands make sure you set environment variables. `bash` example:

```bash
export API_KEY=PASTE_YOUR_API_KEY
export ADMIN_ID=PASTE_ADMINISTRATION_ID
export ORGANIZATION_ID=PASTE_ORGANIZATION_ID
```

We will leave out any new features the new api has but the old api lacks since the aim of this document is solely to facilitate easy migration. This means that in the examples, some attributes that will be returned by the new api will not be shown in the output since they will be irrelevant. Still we recommend checking out the [new api documentation](https://developers.bookingexperts.com) to see al the new features we offer and implement them if desired.

Fetch categories
================

To fetch all categories [with the old api](https://www.bookingexperts.nl/oude-api#categories), you would do:

```bash
curl "https://tour-operator-api.bookingexperts.nl/nl/parks/$ADMIN_ID/categories.json?api_key=$API_KEY"
```

[With the new api](https://developers.bookingexperts.com/#list-all-categories), to get all the same data you would get with the old api, you would do:

```bash
curl "https://api.bookingexperts.nl/v1/administrations/$ADMIN_ID/categories?include=tags,images,city,extras,costs" \
  -H "Accept: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY" \
  -H "Accept-Language: nl"
```

The data structure returned contains all the info you would get with the old api, but the structure is different. Here is an example comparing the old and new structure. Note that we removed all the things from the new structure that were not yet supported in the old one, since those are not relevant in converting the old api to the new one.

Old api
----------

```json
[
    {
        "longitude" : 0,
        "latitude" : 0,
        "number_of_showers" : 1,
        "number_of_beds" : 2,
        "number_of_child_beds" : 2,
        "number_of_toilets" : 2,
        "number_of_child_chairs" : 1,
        "number_of_bedrooms" : 1,
        "number_of_parking_spots" : 1,
        "number_of_bathrooms" : 1,
        "max_baby_age" : 1,
        "max_child_age" : 11,
        "max_adolescent_age" : 17,
        "max_number_of_people" : 1,
        "max_number_of_babies" : 0,
        "max_number_of_pets" : 0,
        "name" : "Comfortable room",
        "description" : "Comfortable accommodation at a perfect location.",
        "short_description" : "Comfort and location!",
        "address" : "Dorpsstraat",
        "required_extras": [
          {
            "extra_type" : "other",
	    "description" : null,
	    "counts_till" : 9999,
            "counts_babies" : false,
            "counts_children" : true,
	    "counts_adolescents" : true,
	    "counts_adults" : true,
            "counts_from" : 2,
            "invoiced_by_tour_operator" : false,
            "prices" : [
              {
                "price" : 10,
                "start_date" : "2017-11-13"
              },
              {
                "price" : 12,
                "start_date" : "2018-05-01"
              }
            ],
            "name" : "Additional person",
            "quantity_type" : "per_person_per_day",
            "id" : 20071
          }
        ],
	"optional_extras": [
        ],
        "images" : [
          {
            "image_url" : "https://app-media.bookingexperts.nl/uploads/image/image/40843/large_288836_1185703084_large.jpg",
            "image_season" : "whole_year",
            "image_position" : 0
          }
        ],
        "tags" : [
          {
            "name" : "Wi-Fi",
            "semantic" : "other",
            "id" : 286,
            "value" : null,
            "search" : true
          },
        ]
    }
]
```

New api
----------

```json
{
   "data" : [
      {
         "id" : "4764",
         "type" : "categories",
         "relationships" : {
            "images" : {
               "data" : [
                  {
                     "type" : "images",
                     "id" : "40843"
                  },
               ]
            },
            "city" : {
               "data" : {
                  "type" : "cities",
                  "id" : "219"
               }
            },
            "costs" : {
               "data" : [
                  {
                     "id" : "invoice_item_template_20071",
                     "type" : "costs"
                  }
               ]
            },
            "extras" : {
               "data" : [
                  {
                     "id" : "invoice_item_template_20072",
                     "type" : "extras"
                  }
               ]
            },
            "tags" : {
               "data" : [
                  {
                     "id" : "58",
                     "type" : "tags"
                  },
               ]
            }
         },
         "attributes" : {
            "longitude" : 0,
            "latitude" : 0,
            "number_of_showers" : 1,
            "number_of_beds" : 2,
            "number_of_child_beds" : 2,
            "number_of_toilets" : 2,
            "number_of_child_chairs" : 1,
            "number_of_bedrooms" : 1,
            "number_of_parking_spots" : 1,
            "number_of_bathrooms" : 1,
            "max_baby_age" : 1,
            "max_child_age" : 11,
            "max_adolescent_age" : 17,
            "max_number_of_people" : 1,
            "max_number_of_babies" : 0,
            "max_number_of_pets" : 0,
            "rentable_type" : "bungalow",
            "highlighted" : false,
            "name" : {
               "en" : "Comfortable room"
            },
            "description" : {
               "en" : "Comfortable accommodation at a perfect location."
            },
            "short_description" : {
               "en" : "Comfort and location!"
            },
            "address" : "Dorpsstraat"  
         }
      }
   ],  
   "included" : [
      {
         "attributes" : {
            "name" : {
               "en" : "Additional person"
            },
            "description" : {
               "en" : "First 2 people are free, above you'll pay extra."
            },
            "amounts" : [
               {
                  "class" : "rent",
                  "type" : "per_guest_per_day",
                  "counts_from" : 2,
                  "prices" : [
                     10, "2018-05-01", 12
                  ],
                  "counts_guests" : [
                     "adults",
                     "adolescents",
                     "children"
                  ]
               }
            ]
         },
         "type" : "costs",
         "id" : "invoice_item_template_20071"
      },
      {
         "id" : "219",
         "type" : "cities",
         "attributes" : {
            "name" : {
               "en" : "Amsterdam"
            }
         }
      },
      {
         "id" : "40843",
         "type" : "images",
         "attributes" : {
            "position" : 0,
            "image_url" : {
               "large" : "https://app-media.bookingexperts.nl/uploads/image/image/40843/large_288836_1185703084_large.jpg",
               "thumb" : "https://app-media.bookingexperts.nl/uploads/image/image/40843/thumb_288836_1185703084_large.jpg",
               "polaroid" : "https://app-media.bookingexperts.nl/uploads/image/image/40843/polaroid_288836_1185703084_large.jpg",
               "banner" : "https://app-media.bookingexperts.nl/uploads/image/image/40843/banner_288836_1185703084_large.jpg",
               "original" : "https://app-media.bookingexperts.nl/uploads/image/image/40843/288836_1185703084_large.jpg"
            },
            "season" : "whole_year"
         }
      },
      {
         "type" : "tags",
         "attributes" : {
            "position" : 58,
            "name" : {
               "en" : "Wi-Fi"
            }
         },
         "id" : "286"
      },
   ],

}
```

Migration
---------

The following attributes are exactly the same:

- `longitude`
- `latitude`
- `number_of_showers`
- `number_of_beds`
- `number_of_child_beds`
- `number_of_toilets`
- `number_of_child_chairs`
- `number_of_bedrooms`
- `number_of_parking_spots`
- `number_of_bathrooms`
- `max_baby_age`
- `max_child_age`
- `max_adolescent_age`
- `max_number_of_people`
- `max_number_of_babies`
- `max_number_of_pets`

The translatable fields are called the same, but in the new api they contain a hash mapping languages to the actual string.

All the associations however are different. In the `data` hash they are referenced by key, and in the `includes` you can find the actual data. These attributes are named differently in the new api:

- `required_extras` became `costs` in the new api.
- `optional_extras` became `extras` in the new api. 

The following attributes are similar enough that they don't need any further elaboration:

- `city`
- `images`
- `tags`
- `extras`

The `required_extras` ( new api: `costs` ) changed a bit:

| Old api | new api |
| --- | --- |
| An extra has one quantity type. | An extra has an `amounts` array, which, besides having just one entry with a type and prices, can also have multiple types and prices. This is used for packages, where a package can have, for example, a fixed price per reservation plus a certain price per person. Packages are not supported in the old api. You should either be able to handle extras built this way, or ignore packages for now, in which case you won't be missing anything you're not missing already while using the old api.|
| `prices` contains an array of hashes with a price and start_date attribute. | `prices` is an array where the first element is the current price and later elements are dates and the price from that date, e.g.: `[10, '2018-05-01', 12, '2019-01-01', 13]`. |
| `counts_babies`, `counts_children`, `counts_adolescents` and `counts_adults` are separate attributes. | There is a `counts_guests` array that contains the age categories that are counted, e.g. `['adults', 'babies']` |
| There are plenty of quantity types | There is a type field that can be `fixed`, `per_piece`, `per_guest`, `per_guest_per_day`, or `percentage`.<br />`per_pet` and `per_pet_per_day` is modeled as per_guest with `counts_guest` `['pets']`.<br />The various `percentage_*` types are modeled by just one type `percentage`, with an `over_classes` array that contains the classes over which it is calculated: every extra has a `class` for this.|
| An extra can have a `start_date` and `end_date`. | There is a `require_stay_overlaps` attribute that can contain an array with periods. e.g.: `[ [null, '2018-01-01'], ['2019-01-01', '2020-01-01'] ]` for every date before 2018-01-01, and the period between 2019-01-01 and 2020-01-01.<br />Standard extras as communicated through the old api will always have only one entry in the array, so can be directly mapped to the old data structure. If you wish to support the new packages: they can have multiple entries here, so this will need to be supported as well.<br />In case of packages there can also be a `require_booking_in` attribute that contains an array with periods in which the package can be booked. As opposed to `require_stay_overlaps`, that depends on when the customer will stay in the accommodation, `require_booking_in` depends on the date on which the reservation is made.<br />Again: packages are a new feature, so if you ignore any entries with `require_booking_in` or with multiple entries in the `require_stay_overlaps` array, you won't miss anything you're not missing already.|
| an extra cannot have a maximum quantity | an extra can have a maximum\_quantity, that will be enforced. |

Availability
============

[In the old api there was an availability endpoint](https://www.bookingexperts.nl/oude-api#availability) that returned all combinations of available periods and prices in a given range. [In the new api there is an availabilities/search](https://developers.bookingexperts.com/#search-availabilities) endpoint that offers a bit more flexibility. To get similar behaviour you could translate the call as follows:

Old api
----------

```bash
curl -g "https://tour-operator-api.bookingexperts.nl/nl/parks/$ADMIN_ID/categories/$CATEGORY_ID/availability.json?api_key=API_KEY&start_date=2018-1-1&end_date=2018-7-1&nights=week"
```

New api
----------

```bash
curl -g "https://api.bookingexperts.nl/v1/availabilities/search?include=discount_campaign&filter[start_date]=2017-08-01..2018-7-1&filter[los]=7&filter[administration_ids]=$ADMIN_ID&filter[category_ids]=$CATEGORY_ID" \
  -H "Accept: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY"
```

### Old api for all-in prices

```bash
curl -g "https://tour-operator-api.bookingexperts.nl/nl/parks/$ADMIN_ID/categories/$CATEGORY_ID/availability.json?api_key=API_KEY&start_date=2018-1-1&end_date=2018-7-1&nights=week&number_of_adults=3&number_of_adolescents=0&number_of_childs=1&number_of_babies=0"
```

### New api for all-in prices

```bash
curl -g "https://api.bookingexperts.nl/v1/availabilities/search?include=discount_campaign&filter[start_date]=2017-08-01..2018-7-1&filter[los]=7&filter[administration_ids]=$ADMIN_ID&filter[category_ids]=$CATEGORY_ID&filter[guest_group][adults]=2&filter[guest_group][childs]=1" \
  -H "Accept: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY"
```

The new api does not support named length of stays (`week`, `midweek`, `weekend` etc.). Instead you should always use a numerical `los`. You can combine this with a `wday` filter to filter on partical arrival days (0 is sunday). E.g. to fetch midweeks you can use:

```
filters[los]=4&filters[wday]=1
```

You to search on ranges of length of stays, you can use e.g.:

```
filters[los]=1..21
```

The new api makes it possible to do much more elaborate filtering, grouping and sorting, which makes it really flexible for doing all kinds of searches. This is beyond the scope of this document, but if you're interested, you can take a look [here](https://developers.bookingexperts.com/#search-availabilities).

The datastructure returned by both apis is also slightly different.

Old api
--------

```json
[{
  "arrival_date":"2018-03-16",
  "checkout_date":"2018-03-23",
  "period_type":"week",
  "price":400.0,
  "original_price":500.0,
  "discount_names":"Zomerkorting",
  "stock":1,
  "available_for_pets":false
}]
```

New api
--------

```json
{
  "data": [
    {
      "type": "availabilities",
      "id": 21937190,
      "relationships" : {
        "discount_campaign" : {
          "data" : {
            "id" : "2603",
            "type" : "discount_campaigns"
          }
        }
      },
      "attributes": {
        "start_date": "2017-08-01",
        "los": 2,
        "price": 400.0,
        "original_price": 500.0,
        "rent_price": 220.0,
        "original_rent_price": 320.0,
        "stock": 1
      }
    }
  ]
}
```

The important differences are that the new api uses `start_date` / `los` pairs to describe periods, while the old api uses `arrival_date` / `checkout_date` pairs. Also, the old api contains either the all-in price, or the rent price, depending on whether `number_of_adults` is passed to the query. The new api contains both in the form of `price` and `original_price` which contains the all-in price, and `rent_price` and `original_rent_price` which contains the rent price.

For discounts, the old api contained the `discount_names` attribute, that immediately contained the name of applicable discounts. The new api contains a relation with the id of a discount campaign. If you want to show discount names, you should synchronise those [by calling the discount_campaigns endpoint](https://developers.bookingexperts.com/#list-all-discount-campaigns) like this:

```bash
curl "https://api.bookingexperts.nl/v1/administrations/$ADMIN_ID/discount_campaigns" \
  -H "Accept: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY" \
  -H "Accept-Language: nl,en"
```

Which will respond with a lot more information than we used to have, like images and descriptions. However, for compatibility with the old api you'll just be interested in the name attributes:

```json
{
  "data": [
    {
      "type": "discount_campaigns",
      "id": "2603",
      "attributes": {
        "name": {
          "nl": "Zomerkorting",
          "en": "Summer discount"
        }
      }
    }
  ]
}
```

Finally note the `stock` attribute. This attribute has moved from the `categories` call in the old api to this place, so if you depend on `stock` this is where you should now get this information from.

Reservation
===========

[The old api reservations endpoint](https://www.bookingexperts.nl/oude-api#reserve) is replaced by [the reservations endpoint in the new api](https://developers.bookingexperts.com/#create-a-reservation).

Old api
---------

```bash
curl -X POST "https://tour-operator-api.bookingexperts.nl/nl/parks/$ADMIN_ID/categories/$CATEGORY_ID/reservations.json?api_key=$API_KEY -d '
{
	"reservation": {
		"start_date": "2018-4-2",
		"end_date": "2018-4-9",
		"remote_booking_nr": "BN001",
		"number_of_adults": 2,
		"email": "example@example.com",
		"phone": "0612345678",
		"title": "mr",
		"first_name": "John",
		"last_name": "Doe",
		"date_of_birth": "1989-01-25",
		"address": "Street, #1",
		"postalcode": "1234AB",
		"city": "Enschede",
		"country": "Nederland",
		"extras": {
			"22504": 5
		}
	}
}' -H 'Content-Type: application/json' 

curl -X PUT "https://tour-operator-api.bookingexperts.nl/nl/parks/$ADMIN_ID/reservations/<reservation_id>/confirm.json"
```

New api
---------

```bash
curl "https://api.bookingexperts.nl/v1/administrations/$ADMIN_ID/reservations?place=true&confirm=true" -d '
  {
    "data": {
      "type": "reservations",
      "attributes": {
        "start_date": "2018-4-9",
        "end_date": "2018-4-16",
        "guest_group": {
            "adults": 2
        },
        "title": "mr",
        "first_name": "John",
        "last_name": "Doe",
        "date_of_birth": "1983-11-05",
        "email": "info@bookingexperts.nl",
        "phone": "0647778135",
        "address": "Het eeftink",
        "number": "11-12",
        "city": "Enschede",
        "postalcode": "7541WH",
        "country_code": "NL",
        "remote_booking_nr": "B123",
        "chosen_extras": [{
          "extra_id": "invoice_item_template_22504",
          "quantity": 5
        }]
      },
      "relationships": {
        "category": {
          "data": {
            "type": "categories",
            "id": "4765"
          }
        }
      }
    }
  }' -X POST \
  -H "Accept: application/vnd.api+json" \
  -H "Content-Type: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY"
```

If you still want to do the confirmation in a separate call, so that you can temporary reserve before sending your customer to the payment process at your end, you can leave out the `confirm=true` from the query string and later perform an update on this reservation like:

```
curl -X PATCH "https://api.bookingexperts.nl/v1/administrations/$ADMIN_ID/reservations/<reservation_id>?token=<token>&confirm=true" \
  -H "Accept: application/vnd.api+json" \
  -H "Content-Type: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY"
```

with the `token` and `reservation_id` returned by the first call.

These calls return a data structure like:

```json
{
   "data" : {
      "relationships" : {
         "category" : {
            "data" : {
               "id" : "4765",
               "type" : "categories"
            }
         },
      },
      "attributes" : {
         "guest_group" : {
            "babies" : 0,
            "pets" : 0,
            "adolescents" : 0,
            "adults" : 2,
            "children" : 0
         },
         "chosen_extras" : [
            {
               "extra_id" : "invoice_item_template_22504",
               "quantity" : 5
            }
         ],
         "status" : "placed",
         "token" : "e029cc34077a2a2a73b91bc6b93d6047a69259a6",
         "start_date" : "2018-04-02",
         "end_date" : "2018-04-09",
         "email" : "info@bookingexperts.nl",
         "title" : "mr",
         "first_name" : "John",
         "last_name" : "Doe",
         "address" : "Het eeftink",
         "number" : "11-12",
         "postalcode" : "7541WH",
         "city" : "Enschede",
         "country_code" : "NL",
         "phone" : "0647778135",
         "date_of_birth" : "1983-11-05",
         "payment_plan_options" : [
            {
               "id" : "total",
               "price" : 705
            },
            {
               "price" : 282,
               "id" : "downpayment",
               "description" : "(40% van totaal), overige € 423,00 (60%) moet betaald zijn voor 02-04-2018"
            }
         ],
         "receive_newsletter" : true
      },
      "links" : {
         "pay" : "https://api.bookingexperts.nl/nl/front/parks/315:Demo-Rob/reservations/1085729/payment_requests/new?token=e029cc34077a2a2a73b91bc6b93d6047a69259a6"
      },
      "id" : "1085729",
      "type" : "reservations"
   }
}
```

To `payment_plan_options` array contains the options for payments, of which the one with id `total` will always contain the full amount the customer will have to pay. If you would like to let the park handle the payment, you can redirect the customer to the pay link.

Price calculation
=================

In both [the old api](https://www.bookingexperts.nl/oude-api#prices) and [the new api](https://developers.bookingexperts.com/#preview-a-reservation) it is possible to preview the total price of a reservation.

Old api
--------

```bash
curl "https://tour-operator-api.bookingexperts.nl/nl/parks/$ADMIN_ID/categories/$CATEGORY_ID/price.json?api_key=API_KEY&start_date=2018-7-1&end_date=2018-7-8&number_of_adults=4&number_of_babies=2&extras[131]=2" 
```

New api
--------

```bash
curl https://api.bookingexperts.nl/v1/administrations/$ADMIN_ID/reservations/preview -d '
  {
    "data": {
      "type": "reservations",
      "attributes": {
        "start_date": "2018-07-01",
        "end_date": "2018-07-08",
        "guest_group": {
          "adults": 4,
	  "babies": 1
        },
        "currency": "EUR"
      },
      "relationships": {
        "category": {
          "data": {
            "type": "categories",
            "id": "$CATEGORY_ID"
          }
        },
	"chosen_extras": [{
	  "extra_id": "invoice_item_template_131",
          "quanity": 2
	}]
      }
    }
  }' -X POST \
  -H "Accept: application/vnd.api+json" \
  -H "Content-Type: application/vnd.api+json" \
  -H "Authorization: Token $API_KEY"

```

Note that we pass optional extras as part of the `chosen_extras` relationship in the json body. The `id` is the same as that fetched from the `categories` call's `extras` relationship.

Old api
--------

```json
{
	"category_id":31,
	"arrival_date":"2018-07-01",
	"checkout_date":"2018-07-08",
	"number_of_adults":4,
	"number_of_babies":1,
	"rent":"500.0",
	"total_price":"540.0",
}
```

New api
--------

```json
{
  "data": {
    "type": "reservations",
    "attributes": {
      "start_date": "2018-07-01",
      "end_date": "2018-07-08",
      "currency": "EUR",
      "guest_group": {
        "adults": 4,
        "adolescents": 0,
        "children": 0,
        "babies": 1,
        "pets": 0
      },
      "payment_plan_options" : [
         {
           "price" : 540,
           "id" : "total"
         }
      ],
    },
    "relationships": {
      "category": {
        "data": {
          "type": "categories",
          "id": "31"
        }
      },
    }
  }
}
```

As you can see, the new api accepts and returns the same datastructure for a preview as for the create reservation api.

