## Overview
The Tag-Capability-Patch is a work around for a bug related to the Tag Widget used in the Edit Post screen in WordPress. Currently, the Tag Widget allows users to add new terms (specifically tags and tag-like taxonomies) in the Edit Post screen even if that user does not have the specific `manage_terms` capability assigned to that taxonomy.

## The Problem
By default, the Author role in WordPress will not have the `manage_categories` capability, but will have the `edit_posts` capability. The tag taxonomy by default has the following capabilities assigned:

| Taxonomy Capability | User Capability |
| ------------------- | --------------- |
| `manage_terms`      | `manage_categories` |
| `edit_terms`        | `manage_categories` |
| `delete_terms`      | `manage_categories` |
| `assign_terms`      | `edit_posts`        |

Based on these capabilities, we would expect Authors to be able to assign terms (i.e. add existing tags to a post)  but _not_ create, edit or delete existing terms. This expectation is supported by WordPress removing the "Add Tag" option from the side menu, and displaying an error message to the user if they try to access the Add Tag admin page by browsing directly to it.

However, if the user tries to add new tags from within the New or Edit Post screens, the tags are added to the UI and are created and assigned to the post after hitting the Update button, effectively ignoring the lack of capability.

## The Solution
This plugin adds a filter that checks the users capabilities prior to allowing tags to be created. If the user does not have the capability assigned to the taxonomy's `manage_terms` capability, the tag is not created.

However, this check by default does not provide any feedback to the user that their tag has not been added. To correct this, additional JavaScript has been added to the New and Edit Posts screen which checks to see if a tag (or other taxonomy term) exists, removes it from the tag list if it does not and provides feedback to the user via a tooltip letting them know they do not have permission to add new terms.

[[/images/Tooltip-Screenshot.png|Example of error message for unauthorized user adding new tag.]]
