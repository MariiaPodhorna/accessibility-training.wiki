# Lighthouse report (desktop and mobile)
![Screenshot 2024-05-18 at 22 32 41](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/0b5b5a9c-e1c4-4a6b-9f5f-003504c55eed)

## 1) Names and labels
![Screenshot 2024-05-18 at 22 32 32](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/5e7946ac-6997-450e-bd32-090022b88007)

## 2) Contrast
![Screenshot 2024-05-18 at 22 33 41](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/618448a6-34be-42e3-aea7-8305e776fecf)

## 3) Internationalization and localization
![Screenshot 2024-05-18 at 22 35 00](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/d19d995f-f336-412b-b7b1-c5ea6aab7e38)

## 4) Navigation

In provided example, missed landmarks that are used to properly identify the various types of content:

![Screenshot 2024-05-18 at 22 38 09](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/258e366b-254f-4ea5-8da3-e9e1e6f8926b)

## 5) Additional items to manually check 
![Screenshot 2024-05-18 at 22 43 04](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/a215e469-4c8c-45a1-93c7-5b036acda35a)

# WAVE report 
### desktop


![Screenshot 2024-05-18 at 23 15 53](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/42ac81ce-9421-453e-97ea-c32f2575dd1f)

![Screenshot 2024-05-18 at 23 18 18](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/37833bcd-e53f-4adf-8b81-ba82cf6a075f)
![Screenshot 2024-05-18 at 23 17 46](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/bef3f94f-3cd5-4402-bc0d-d0f93b0060d4)
![Screenshot 2024-05-18 at 23 18 26](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/f6ebad86-6a53-429b-8b2d-ece792dc82ba)
![Screenshot 2024-05-18 at 23 17 54](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/63d270c4-cdad-4452-bd4d-f5ad286e615f)
![Screenshot 2024-05-18 at 23 17 33](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/978e686c-a3f9-411c-a585-214bee237837)
![Screenshot 2024-05-18 at 23 18 03](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/b496eac1-4460-4c3e-baeb-475511e9c120)
![Screenshot 2024-05-18 at 23 18 37](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/4d1b6eba-4962-4718-b847-c77de104782c)
![Screenshot 2024-05-18 at 23 18 11](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/79c397a4-0750-451b-b6eb-0018349dc3f9)
![Screenshot 2024-05-18 at 23 17 41](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/dd817ad1-7d02-46b8-b52e-181fea9bee82)

### mobile
![Screenshot 2024-05-18 at 23 24 48](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/26023325-158a-4356-93ce-6965da27f445)

# axe DevTools report

### desktop
![Screenshot 2024-05-18 at 23 32 16](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/688e6861-dd35-4e83-a4da-78513b08556d)

## 1) Elements must meet minimum color contrast ratio thresholds (9 issues)
![Screenshot 2024-05-18 at 23 34 23](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/a6f1fe0d-fee3-4822-9c6b-806fbf83afba)

## 2) html element must have a lang attribute (1 issue)
![Screenshot 2024-05-18 at 23 35 38](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/d0f959a1-d69f-4a51-bf89-04c5cef83cf8)

## 3) Images must have alternate text (7 issues)
![Screenshot 2024-05-18 at 23 36 35](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/a002c4b1-84c2-43f2-8eee-f82c1ba81ad5)

## 4) Form elements must have labels (2 issues)
![Screenshot 2024-05-18 at 23 37 43](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/4466c496-aa51-47ce-92c0-560f28a2662f)

## 5) Links must have discernible text (1 issue)

![Screenshot 2024-05-18 at 23 38 42](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/011a4859-974a-428f-b877-feb33f01af71)

## 6) Select element must have an accessible name (1 issue)
![Screenshot 2024-05-18 at 23 39 41](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/8110aeb9-b276-427c-b728-201a65b63610)

### mobile (the same report that for desktop plus one error)

## 1) Buttons must have discernible text (1 issue)
![Screenshot 2024-05-18 at 23 42 53](https://github.com/MariiaPodhorna/accessibility-training/assets/136713587/ab893062-9672-4f58-807a-a7055d7730db)

# Checklist with success criteria

* Images, image buttons, and image map hot spots have appropriate, equivalent alternative text.
* Inputs have associated text labels.
* Links must have discernible text
* Select element must have an accessible name (label with `for` tag) 
* Text and images of text have a contrast ratio of at least 4.5:1.
* html element must have a lang attribute
* Page must have means to bypass repeated blocks (Landmarks SHOULD be used to designate pre-defined parts of the layout such as the main content section.)
* Page shouldn’t have any unused buttons 
