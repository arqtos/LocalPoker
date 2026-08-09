<script setup lang="ts">
import LabelValue from '@/components/LabelValue.vue'
import PlayerCard from '@/components/PlayerCard.vue'
import RoundConfirmationDialog from '@/components/RoundConfirmationDialog.vue'
import type { PlayerModel } from '@/models/PlayerModel'
import { usePokerStore } from '@/stores/poker'
import { Cog, ExclamationTriangle } from '@primeicons/vue'
import { useMediaQuery } from '@vueuse/core'
import { Button, ConfirmPopup, Dialog, Drawer, InputNumber, InputText, Label, Select, Slider, Toast, ToggleSwitch, useConfirm, useDialog, useToast } from 'primevue'
import { computed, ref, watch } from 'vue'

const store = usePokerStore()
const toast = useToast()
const confirm = useConfirm()

const raiseVisible = ref(false)
const raiseValue = ref(store.minBet)
watch(
  () => store.minBet,
  (bet) => {
    raiseValue.value = bet
  },
)

const isRoundConfirmationDialogVisible = ref(true)
watch([() => store.betRound, () => store.round], ([newBetRound, newRound]) => {
  if (newBetRound != undefined && newBetRound >= 4) return
  isRoundConfirmationDialogVisible.value = true
})

const adminSettingsVisible = ref(false)
const selectedAdminPlayer = ref<number>(0)
const formPlayer = ref<PlayerModel>(store.players[0] ?? {
  id: 0,
  name: "",
  chips: 0,
  hasFolded: false,
  isBankrupt: false,
  isInLimbo: false,
  currentBet: 0
})

function onPlayerSelectUpdated() {
  let player: PlayerModel | undefined;
  if (selectedAdminPlayer.value && store.players[selectedAdminPlayer.value])
    player = store.players[selectedAdminPlayer.value]

  if (player)
    formPlayer.value = {
      id: player.id,
      name: player.name,
      chips: player.chips,
      hasFolded: player.hasFolded,
      isBankrupt: player.isBankrupt,
      isInLimbo: player.isInLimbo,
      currentBet: player.currentBet
    }
}

function onUpdatePlayer() {
  store.updatePlayer(formPlayer.value)
  adminSettingsVisible.value = false
}

const selectedPlayers = ref<PlayerModel[]>([])

const isDesktop = useMediaQuery('(min-width: 640px)')
const Modal = computed(() => ({
  Root: !isDesktop.value ? Drawer : Dialog,
}))

function onSelectWinner() {
  if (selectedPlayers.value.length == 0)
    toast.add({
      summary: 'Error while selecting winner',
      detail: 'Please select at least one player as the winner.',
      severity: 'error',
      life: 3000,
    })
  else {
    store.selectWinner(selectedPlayers.value)
    selectedPlayers.value = []
  }
}

const confirmFold = (event: any) => {
  confirm.require({
    group: 'popup',
    target: event.currentTarget,
    message: 'Confirm action',
    icon: ExclamationTriangle,
    rejectProps: {
      label: 'Cancel',
      severity: 'secondary',
      outlined: true
    },
    acceptProps: {
      label: 'Fold'
    },
    accept: () => {
      store.fold()
    },
});
};

const confirmCall = (event: any) => {
  if ((store.highestBet - store.currentPlayer.currentBet) == 0) {
    store.call()
    return
  }

  confirm.require({
    group: 'popup',
    target: event.currentTarget,
    message: 'Confirm action',
    icon: ExclamationTriangle,
    rejectProps: {
      label: 'Cancel',
      severity: 'secondary',
      outlined: true
    },
    acceptProps: {
      label: 'Call',
    },
    accept: () => {
      store.call()
    },
  });
};

const confirmAllIn = (event: any) => {
  if ((store.highestBet - store.currentPlayer.currentBet) == 0) {
    store.call()
    return
  }

  confirm.require({
    group: 'popup',
    target: event.currentTarget,
    message: 'Confirm action',
    icon: ExclamationTriangle,
    rejectProps: {
      label: 'Cancel',
      severity: 'secondary',
      outlined: true,
    },
    acceptProps: {
      label: 'All In',
    },
    accept: () => {
      store.allIn()
    },
  });
};
</script>

<template>
  <div class="flex flex-col justify-center items-center gap-7 md:gap-15">
    <Toast />
    <ConfirmPopup group="popup" />
    <RoundConfirmationDialog
      v-model="isRoundConfirmationDialogVisible"
      :bet-round-name="store.betRoundName"
      :bet-round-index="store.betRound"
      :round="(store.round + 1).toString()"
    />

    <div class="fixed right-5 top-5">
      <Button icon-only rounded variant="outlined" @click="adminSettingsVisible = true"
        ><Cog
      /></Button>
    </div>

    <span class="text-3xl">{{ store.betRoundName }} Round</span>

    <div class="flex flex-row gap-10">
      <LabelValue
        :label="'Big Blind'"
        label-size="text-md"
        :value="store.bigBlind.toString()"
        value-size="text-2xl"
      />
      <LabelValue
        :label="'Small Blind'"
        label-size="text-md"
        :value="store.smallBlind.toString()"
        value-size="text-2xl"
      />
    </div>

    <!-- <span class="text-3xl max-md:hidden">
      It's
      {{ store.currentPlayer.name }}'<span
        v-if="store.currentPlayer.name.substring(store.currentPlayer.name.length - 1) != 's'"
        >s</span
      >
      turn
    </span> -->

    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 lg:max-w-4/5 gap-1">
      <div v-for="player in store.players" :key="player.id">
        <PlayerCard
          class="min-w-40 min-h-20 border border-white/10"
          v-model="player.name"
          v-model:selected="selectedPlayers"
          :player="player"
          :is-setup="false"
          :is-dealer="store.currentDealer == player"
          :is-big-blind="store.currentBigBlind == player"
          :is-small-blind="store.currentSmallBlind == player"
          :is-current="store.currentPlayer == player"
          :is-showdown="store.isShowdown"
          :elligible-showdown-players="store.elligibleShowdownPlayers"
          @delete="store.deletePlayer(player.id)"
        />
      </div>
    </div>

    <div class="flex flex-row items-center gap-5">
      <div class="flex flex-col items-center gap-5">
        <LabelValue
          label="Pot"
          label-size="text-xl"
          :value="store.pot.toString()"
          value-size="text-4xl"
        />
      </div>
      <div
        v-if="!store.isShowdown"
        v-for="sidepot in store.sidePots"
        class="flex flex-col items-center gap-5"
      >
        <LabelValue
          :label="'Sidepot ' + (store.sidePots.indexOf(sidepot) + 1)"
          label-size="text-xl"
          :value="sidepot.pot.toString()"
          value-size="text-4xl"
        />
      </div>
    </div>

    <div v-if="!store.isShowdown" class="flex flex-row gap-5 md:gap-10">
      <Button class="w-20 md:w-40 h-15" @click="confirmFold($event)">Fold</Button>
      <Button v-if="!store.mustAllIn" class="w-20 md:w-40 h-15 font-bold" @click="confirmCall($event)"
        >{{ (store.highestBet - store.currentPlayer.currentBet) == 0 ? 'Check' : 'Call' }}</Button
      >
      <Button
        v-if="!store.mustAllIn"
        class="w-20 md:w-40 h-15 font-bold"
        @click="raiseVisible = true"
        >{{ store.highestBet <= store.bigBlind ? 'Bet' : 'Raise' }}</Button
      >
      <Button v-else class="w-20 md:w-40 h-15 font-bold" @click="confirmAllIn($event)">All In</Button>
    </div>
    <Button v-else class="w-20 md:w-40 h-15 font-bold" @click="onSelectWinner()"
      >Select Winner</Button
    >

    <Dialog header="Edit player" v-model:visible="adminSettingsVisible" modal dismissable-mask>
      <div class="mb-8">
        <p class="text-sm text-slate-300 mt-0 mb-0">Warning: Changes on players can affect the state of the game</p>
      </div>

      <div class="flex flex-col gap-6">
        <Select v-model="selectedAdminPlayer" :default-value="0" @update:modelValue="onPlayerSelectUpdated()" :options="store.players" option-label="name" option-value="id" placeholder="Select a player" class="w-full" />

        <div class="mx-auto flex flex-col gap-3">
          <div class="flex flex-row gap-3 w-full max-w-xs">
            <Label for="name-input">Name</Label>
            <InputText id="name-input" v-model="formPlayer.name" class="ms-auto"  />
          </div>
          <div class="flex flex-row gap-3 w-full max-w-xs">
            <Label for="chips-input">Chips</Label>
            <InputNumber id="chips-input" v-model="formPlayer.chips" class="ms-auto" />
          </div>
          <div class="flex flex-row gap-3 w-full max-w-xs">
            <Label for="hasFolded-switch">Has Folded</Label>
            <ToggleSwitch id="hasFolded-switch" v-model="formPlayer.hasFolded" class="ms-auto" />
          </div>
          <div class="flex flex-row gap-3 w-full max-w-xs">
            <Label for="isBankrupt-switch">Is Bankrupt</Label>
            <ToggleSwitch id="isBankrupt-switch" v-model="formPlayer.isBankrupt" class="ms-auto" />
          </div>
        </div>

        <Button severity="primary" @click="onUpdatePlayer()">Change</Button>
      </div>
    </Dialog>

    <component
      :is="Modal.Root"
      header="Set your raise"
      v-model:visible="raiseVisible"
      :position="isDesktop ? 'center' : 'top'"
      modal
      dismissableMask
      style="height: auto"
    >
      <div class="w-full mx-auto p-3">
        <InputNumber v-model="raiseValue" :showButtons="false" fluid class="mb-4" />
        <div class="flex flex-row items-center justify-between gap-4">
          {{ store.minBet }}
          <Slider
            v-model="raiseValue"
            class="w-full"
            :min="store.minBet"
            :max="store.currentPlayer.chips"
            :step="store.bigBlind"
          />
          {{ store.currentPlayer.chips }}
        </div>
        <Button
          class="w-full mt-4"
          @click="(store.raise(raiseValue), (raiseVisible = false))"
          :disabled="raiseValue < store.minBet || raiseValue > store.currentPlayer.chips"
        >
          {{ store.highestBet <= store.bigBlind ? 'Bet' : 'Raise' }}
        </Button>
      </div>
    </component>
  </div>
</template>
