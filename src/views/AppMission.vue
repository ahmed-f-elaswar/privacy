<!--
  - SPDX-FileCopyrightText: 2023 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->

<template>
	<NcSettingsSection :name="t('privacy', 'Your {serverName} account', { serverName })">
		<!-- PeerMind branding: the instance's own privacy information instead of the software maker's manifesto. -->
		<p v-if="privacyUrl">
			{{ t('privacy', 'Privacy information for {serverName} is in its documentation.', { serverName }) }}
			<a
				class="mission__link"
				target="_blank"
				rel="noreferrer noopener"
				:href="privacyUrl">{{ t('privacy', 'Read the privacy information ↗') }}</a>
		</p>
	</NcSettingsSection>
</template>

<script setup lang="ts">
import { getCapabilities } from '@nextcloud/capabilities'
import { translate as t } from '@nextcloud/l10n'
import { NcSettingsSection } from '@nextcloud/vue'

// @ts-expect-error - theming capabilities exist but are not typed yet
const serverName = getCapabilities()?.theming?.name || 'Nextcloud'
// @ts-expect-error - theming capabilities exist but are not typed yet
const privacyUrl = getCapabilities()?.theming?.privacyUrl || null
</script>

<style lang="scss" scoped>
.mission__link {
	text-decoration: underline;
}
</style>
