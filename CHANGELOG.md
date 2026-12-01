# Changelog

All notable changes to this project will be documented in this file.

## [1.4.1] - Unreleased
[1.4.1]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.4.0...1.4.1

- Require `smile/module-scoped-eav ^1.4` (previously `^1.3.10`): 1.4.0 fixes the save of a scoped EAV attribute on Magento 2.4.7 and later

## [1.4.0] - 2026-11-30
[1.4.0]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.16...1.4.0

- Supported platforms: Magento 2.4.6 and later, Mage-OS 1.0.0 and later (tested up to Magento 2.4.9 and Mage-OS 4.0), PHP 8.1 to 8.5
- `composer.json` now states it: `php ^8.1` and `magento/framework >=103.0.6` (previously `php ^7.4 || ^8.1` and any `magento/framework` version)
- Magento 2.4.4 and 2.4.5 are supported by the 1.3.x line, from 1.3.17
- CI: static analysis and `setup:di:compile` run on Mage-OS, without Magento credentials

## [1.3.16] - 2026-11-24
[1.3.16]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.15...1.3.16

- Security: entity mass delete controller checks the `Smile_CustomEntity::entities` ACL resource
- Security: entity image upload controller checks the `Smile_CustomEntity::entities` ACL resource
- Require `smile/module-scoped-eav` 1.3.10 or later

## [1.3.15] - 2024-03-05
[1.3.15]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.14...1.3.15

- Add custom entities to sitemap

## [1.3.14] - 2024-03-05
[1.3.14]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.13...1.3.14

- Add mass delete action to entity listing

## [1.3.13] - 2024-01-09
[1.3.13]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.12...1.3.13

- Add handler for removing images when deleting an entity
- Optimize cache tags ("smile_custom_entity" -> "sce", "smile_custom_entity_set" -> "sces")
- Fix resource/ACL declaration for display menu Content > Custom Entities > Entities
- Fix url_key generation when store_id > 0 in beforeSave

## [1.3.12] - 2023-08-03
[1.3.12]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.11...1.3.12

- Update for di compile complete on CustomEntityInterface

## [1.3.11] - 2023-07-25
[1.3.11]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.10...1.3.11

- Fixed custom_entity_attribute_set_id column migration

## [1.3.10] - 2023-07-25
[1.3.10]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.9...1.3.10

- Added custom entity attribute type to custom entity
- Implement new quality standard

## [1.3.9] - 2023-01-30
[1.3.9]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.8...1.3.9

- Update parameter on delete custom entity

## [1.3.8] - 2022-12-02
[1.3.8]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.7...1.3.8

- Fix Zend Validate Regex

## [1.3.7] - 2022-11-21
[1.3.7]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.6...1.3.7

- Add github actions workflow

## [1.3.6] - 2022-10-19
[1.3.6]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.5...1.3.6

- Add Smile Lab Quality Suite
- Analyse code style with phpcs / phpmd / phpstan command
- Add db_schema.xml instead InstallSchema

## [1.3.5] - 2022-09-14
[1.3.5]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.4...1.3.5

- Specify php version on composer.json
- Use action interface on controllers
- Add view model instead helper on template
- Use Escaper on templates

## [1.3.4] - 2022-09-07
[1.3.4]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.3...1.3.4

- Fix di compile for CustomEntityExtensionInterface class

## [1.3.3] - 2022-09-06
[1.3.3]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.2...1.3.3

- Add use for classes and use type hints on functions

## [1.3.2] - 2022-09-01
[1.3.2]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.1...1.3.2

- Add strict types on php files
- Remove disclaimer / annotation comments
- Add .gitattributes and update .gitignore

## [1.3.1] - 2022-08-23
[1.3.1]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.3.0...1.3.1

- Allow more recent version of scoped-eav module to be used (Eg for Magento 2.4.4)
- Add CONTRIBUTING.md
- Update README.md

## [1.3.0] - 2022-08-10
[1.3.0]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.2.0...1.3.0

- Add compatibility version for Magento 2.4.4 and Php 8
- Add CHANGELOG.md file
- Check empty values before rendering in templates
- Fitler by attribute set id when the identifier is being checked

## [1.2.0] - 2020-09-30
[1.2.0]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.1.0...1.2.0

- Add compatibility version for Magento 2.3.5 and 2.4.0 through leveraging the requirements for scoped-eav module.

## [1.1.0] - 2020-03-27
[1.1.0]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.0.1...1.1.0

- Update requirements for scoped eav module

## [1.0.1] - 2020-03-20
[1.0.1]: https://github.com/Smile-SA/magento2-module-custom-entity/compare/1.0.0...1.0.1

- Remove explicit PHP requirements.

## 1.0.0 - 2017-08-23

- Initial Release
