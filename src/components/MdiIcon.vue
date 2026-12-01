<template>
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" :style="styles">
    <title>{{ title ?? icon }}</title>
    <path :d="icons[key]" />
  </svg>
</template>

<script>
import {
  mdiClose,
  mdiBarcode,
  mdiBarcodeScan,
  mdiPrinter,
  mdiCalendar,
  mdiEyeOutline,
  mdiTagOutline,
  mdiTagHidden,
  mdiTagPlusOutline,
  mdiTagMinusOutline,
  mdiEqual,
  mdiQrcodePlus,
  mdiQrcodeScan,
  mdiSyncCircle,
  mdiFlashlight,
  mdiUndoVariant,
  mdiShapeOutline,
  mdiClockOutline,
  mdiBasketUnfill,
  mdiHomeMapMarker,
  mdiFlashlightOff,
  mdiToyBrickOutline,
  mdiMapClockOutline,
  mdiPoundBoxOutline,
  mdiContentDuplicate,
  mdiSquareEditOutline,
  mdiCloudPrintOutline,
  mdiContentSaveOutline,
  mdiFileDocumentOutline,
  mdiFileDownloadOutline,
  mdiToyBrickPlusOutline,
  mdiImageSizeSelectSmall,
  mdiClipboardTextOutline,
  mdiMapMarkerAlertOutline,
  mdiSubdirectoryArrowRight,
  mdiAccountQuestionOutline,
  mdiContentSaveAlertOutline,
  mdiSortAlphabeticalDescending,
  mdiPackageVariant,
  mdiLightbulbOnOutline,
  mdiLanguageMarkdownOutline,
  mdiUpload,
  mdiCheckboxBlankOutline,
  mdiCheckboxMultipleMarkedOutline,
  mdiFormatListChecks,
  mdiCamera,
  mdiMenuDown,
  mdiMenuUp,
  mdiChevronLeft,
  mdiChevronRight,
  mdiChevronDown,
  mdiMagnify,
  mdiDeleteOutline,
  mdiMapMarkerOutline,
  mdiAlert,
  mdiTrayFull,
  mdiQrcode,
  mdiRefresh,
  mdiMinus,
  mdiPlus,
  mdiMapMarkerQuestionOutline,
  mdiEyeOffOutline,
  mdiOpenInNew,
  mdiSubdirectoryArrowLeft,
  mdiPackageVariantPlus,
  mdiHandshakeOutline,
  mdiTextBoxOutline,
  mdiImageSizeSelectLarge,
  mdiCheckCircleOutline,
  mdiAlertCircleOutline,
  mdiCheckboxMarkedOutline,
  mdiEyeCheckOutline,
  mdiCardAccountDetailsOutline,
} from '@mdi/js';

export default {
  props: {
    icon: String,
    title: String,
    left: Boolean,
    right: Boolean,
    color: String
  },

  data: () => ({
    icons: {
      mdiClose,
      mdiBarcode,
      mdiBarcodeScan,
      mdiPrinter,
      mdiCalendar,
      mdiEyeOutline,
      mdiTagOutline,
      mdiTagHidden,
      mdiTagPlusOutline,
      mdiTagMinusOutline,
      mdiEqual,
      mdiQrcodePlus,
      mdiQrcodeScan,
      mdiSyncCircle,
      mdiFlashlight,
      mdiUndoVariant,
      mdiShapeOutline,
      mdiClockOutline,
      mdiBasketUnfill,
      mdiHomeMapMarker,
      mdiFlashlightOff,
      mdiToyBrickOutline,
      mdiMapClockOutline,
      mdiPoundBoxOutline,
      mdiContentDuplicate,
      mdiSquareEditOutline,
      mdiCloudPrintOutline,
      mdiContentSaveOutline,
      mdiFileDocumentOutline,
      mdiFileDownloadOutline,
      mdiToyBrickPlusOutline,
      mdiImageSizeSelectSmall,
      mdiClipboardTextOutline,
      mdiMapMarkerAlertOutline,
      mdiSubdirectoryArrowRight,
      mdiAccountQuestionOutline,
      mdiContentSaveAlertOutline,
      mdiLightbulbOnOutline,
      mdiLanguageMarkdownOutline,
      mdiUpload,
      mdiCheckboxBlankOutline,
      mdiCheckboxMultipleMarkedOutline,
      mdiFormatListChecks,
      mdiCamera,
      mdiSortAlphabeticalDescending,
      mdiPackageVariant,
          mdiMenuDown,
      mdiMenuUp,
      mdiChevronLeft,
      mdiChevronRight,
      mdiChevronDown,
      mdiMagnify,
      mdiDeleteOutline,
      mdiMapMarkerOutline,
      mdiAlert,
      mdiTrayFull,
      mdiQrcode,
      mdiRefresh,
      mdiMinus,
      mdiPlus,
      mdiMapMarkerQuestionOutline,
      mdiEyeOffOutline,
      mdiOpenInNew,
      mdiSubdirectoryArrowLeft,
      mdiPackageVariantPlus,
      mdiHandshakeOutline,
      mdiTextBoxOutline,
      mdiImageSizeSelectLarge,
      mdiCheckCircleOutline,
      mdiAlertCircleOutline,
      mdiCheckboxMarkedOutline,
      mdiEyeCheckOutline,
      mdiCardAccountDetailsOutline,
    }
  }),

  computed: {
    key() {
      return `mdi-${this.icon}`.toLowerCase().replace(/([-_][a-z])/g, g => g.toUpperCase().replace(/[-_]/g, ''));
    },

    styles() {
      const o = {
        'margin-bottom': '-.2em',
        'fill': 'currentColor',
        'stroke': this.color
      };

      if (this.left) {
        o['margin-right'] = '.5em';
      }

      if (this.right) {
        o['margin-left'] = '.5em';
      }


      return o;
    }
  }
}
</script>
