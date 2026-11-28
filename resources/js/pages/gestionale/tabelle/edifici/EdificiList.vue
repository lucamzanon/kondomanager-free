<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Copyright (C) Vincenzo Vecchio — KondoManager, https://github.com/vince844/kondomanager-free
Additional terms under AGPL-3.0 section 7(b) and 7(c) apply: see the NOTICE file.
-->
<script setup lang="ts">
/**
 * La pagina «Edifici» di una tabella (issue #75): il primo passaggio di una tabella in due passaggi.
 *
 * Una riga per palazzina: il valore dell'edificio e la tabella interna con cui la sua parte scende
 * sulle unità, di serie la tabella di proprietà generale scelta per la palazzina. Il totale in
 * fondo si somma mentre si scrive e **non giudica**, come quello della pagina delle quote: il
 * numero che deve venire è sul regolamento.
 *
 * Accanto a ogni tabella interna la pagina dice se è pronta (le unità, il totale) o che cosa le
 * manca: un edificio non pronto non scrive le sue unità, e finché c'è il piano rate non si genera.
 * Salvare rifà i millesimi delle unità; da lì la pagina delle quote è in sola lettura.
 */
import { computed } from 'vue';
import { Head, Link, useForm, usePage } from '@inertiajs/vue3';
import GestionaleLayout from '@/layouts/GestionaleLayout.vue';
import PageHeaderGuide from '@/components/PageHeaderGuide.vue';
import Alert from '@/components/Alert.vue';
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { Table, TableBody, TableCell, TableFooter, TableHead, TableHeader, TableRow } from '@/components/ui/table';
import { AlertTriangle, Building2, Check, LoaderCircle, Percent, Undo2 } from 'lucide-vue-next';
import { usePermission } from '@/composables/permissions';
import { Permission } from '@/enums/Permission';
import type { BreadcrumbItem } from '@/types';
import type { Building } from '@/types/buildings';
import type { Flash } from '@/types/flash';

interface Edificio {
  palazzina_id: number;
  edificio: string;
  unita: number;
  valore: string | null;
  tabella_interna_id: number | null;
  proposta_id: number | null;
}

interface TabellaInterna {
  id: number;
  nome: string;
  palazzina_id: number | null;
  unita: number;
  vuoti: number;
  totale: string;
}

const props = defineProps<{
  condominio: Building;
  tabella: { id: number; nome: string; formazione: 'a_mano' | 'due_passaggi' };
  edifici: Edificio[];
  interne: TabellaInterna[];
  non_pronti: { palazzina_id: number; edificio: string; motivo: string }[];
  scritti_a_mano: number;
  usata_da: string[];
}>();

const page = usePage<{ flash: { message?: Flash } }>();
const flashMessage = computed(() => page.props.flash.message);

const { generatePath, generateRoute, hasPermission } = usePermission();
const puoModificare = hasPermission([Permission.EDIT_CONDOMINI]);
const inDuePassaggi = computed(() => props.tabella.formazione === 'due_passaggi');

const form = useForm({
  sostituisci: false,
  edifici: props.edifici.map((e) => ({ palazzina_id: e.palazzina_id, valore: e.valore ?? '', tabella_interna_id: e.tabella_interna_id })),
});

const internaPerId = computed(() => new Map(props.interne.map((t) => [t.id, t])));

/** Che cosa dire della tabella interna scelta: pronta, o che cosa le manca. */
const statoInterna = (id: number | null): { pronta: boolean; frase: string } => {
  if (id === null) return { pronta: false, frase: 'Nessuna tabella interna: la parte dell\'edificio non si può dividere fra le sue unità.' };
  const t = internaPerId.value.get(id);
  if (!t) return { pronta: false, frase: 'La tabella scelta non c\'è più.' };
  if (t.unita === 0) return { pronta: false, frase: 'La tabella non ha ancora unità.' };
  if (t.vuoti > 0) return { pronta: false, frase: t.vuoti === 1 ? 'Un millesimo non compilato.' : `${t.vuoti} millesimi non compilati.` };
  if (Number(t.totale) <= 0) return { pronta: false, frase: 'Il totale della tabella è zero.' };

  return { pronta: true, frase: `${t.unita} unità · totale ${t.totale}` };
};

const numero = (v: unknown): number => {
  const n = Number(String(v ?? '').replace(',', '.'));
  return Number.isFinite(n) ? n : 0;
};
const totale = computed(() => form.edifici.reduce((s, e) => s + numero(e.valore), 0));
const totaleScritto = computed(() => String(Number(totale.value.toFixed(5))));
const conValore = computed(() => form.edifici.filter((e) => String(e.valore ?? '').trim() !== '').length);

// La virgola battuta per abitudine diventa il punto all'uscita dalla casella, come nella pagina delle quote.
const normalizza = (riga: { valore: string }) => {
  riga.valore = String(riga.valore ?? '').trim().replace(',', '.');
};

const breadcrumbs = computed<BreadcrumbItem[]>(() => [
  { title: 'Gestionale', href: generatePath('gestionale/:condominio', { condominio: props.condominio.id }) },
  { title: props.condominio.nome, href: '#' },
  { title: 'Tabelle', href: generatePath('gestionale/:condominio/tabelle', { condominio: props.condominio.id }) },
  { title: props.tabella.nome, href: '#' },
  { title: 'Edifici', href: '#' },
]);

const pageGuides = computed(() => [
  { title: 'Prima fra gli edifici', description: 'Scrivi il valore di ogni edificio, come sul regolamento del complesso.', icon: Building2, colorVariant: 'blue' as const },
  { title: 'Poi dentro l\'edificio', description: 'La parte di ogni edificio scende sulle sue unità con la sua tabella interna.', icon: Percent, colorVariant: 'green' as const },
  { title: 'I millesimi li scrive il programma', description: 'Salvando, i millesimi delle unità si ricalcolano. A mano non si cambiano più.', icon: Check, colorVariant: 'amber' as const },
]);

const parametri = computed(() => ({ condominio: props.condominio.id, tabella: props.tabella.id }));

const salva = () => {
  form.transform((dati) => ({
    ...dati,
    edifici: dati.edifici.map((e) => ({ ...e, valore: String(e.valore ?? '').trim() === '' ? null : String(e.valore).trim().replace(',', '.') })),
  })).put(route('admin.gestionale.tabelle.edifici.update', parametri.value), { preserveScroll: true });
};

const tornaAMano = () => {
  form.delete(route('admin.gestionale.tabelle.edifici.destroy', parametri.value));
};
</script>

<template>
  <Head title="Edifici della tabella" />

  <GestionaleLayout>
    <div class="px-6 py-8 space-y-6">
      <PageHeaderGuide
        :storia="{ tipo: 'tabella', id: props.tabella.id }"
        page-title="Edifici"
        :page-subtitle="`Il primo passaggio della tabella: ${props.tabella.nome}`"
        :guides="pageGuides"
        :breadcrumbs="breadcrumbs"
        :back-url="route(generateRoute('gestionale.tabelle.index'), { condominio: props.condominio.id })"
        back-text="Torna alle tabelle"
      />

      <div v-if="flashMessage">
        <Alert :message="flashMessage.message" :type="flashMessage.type" />
      </div>

      <!-- Una tabella che fa da tabella interna a un'altra non può formarsi a sua volta in due passaggi. -->
      <div v-if="usata_da.length > 0" class="rounded-lg border border-amber-200 bg-amber-50 p-4 text-sm text-amber-900 dark:border-amber-900/60 dark:bg-amber-950/30 dark:text-amber-100" data-test="edifici-usata-da">
        Questa tabella è la tabella interna di un edificio in «{{ usata_da.join('», «') }}»: non può formarsi a sua volta in due passaggi.
      </div>

      <form v-else class="space-y-6" @submit.prevent="salva">
        <div v-if="non_pronti.length > 0" class="rounded-lg border border-amber-200 bg-amber-50 p-4 dark:border-amber-900/60 dark:bg-amber-950/30" data-test="edifici-non-pronti">
          <p class="mb-1.5 flex items-center gap-2 text-sm font-medium text-amber-900 dark:text-amber-200">
            <AlertTriangle class="h-4 w-4 shrink-0" />
            {{ non_pronti.length === 1 ? 'Un edificio non è pronto' : `${non_pronti.length} edifici non sono pronti` }}: le sue unità non hanno millesimi in questa tabella, e il piano rate non si genera.
          </p>
          <ul class="space-y-1 text-xs text-amber-900 dark:text-amber-100/90">
            <li v-for="e in non_pronti" :key="e.palazzina_id"><strong>{{ e.edificio }}</strong> {{ e.motivo }}.</li>
          </ul>
        </div>

        <Card class="border-dashed shadow-sm bg-slate-50/50 dark:bg-slate-900/20">
          <CardHeader>
            <CardTitle class="text-lg">Gli edifici e le loro tabelle interne</CardTitle>
            <CardDescription>
              Il valore di ogni edificio e la tabella con cui la sua parte scende sulle unità. Lascia vuoto il valore di un edificio che non c'entra con questa tabella.
            </CardDescription>
          </CardHeader>
          <CardContent class="p-0">
            <p v-if="edifici.length === 0" class="px-6 pb-6 text-sm text-slate-600 dark:text-slate-400" data-test="edifici-nessuno">
              Questo condominio non ha palazzine: una tabella in due passaggi ha una riga per palazzina. Crea prima le palazzine e assegna loro le unità.
            </p>
            <div v-else class="overflow-x-auto">
              <Table>
                <TableHeader>
                  <TableRow>
                    <TableHead>Edificio</TableHead>
                    <TableHead class="w-40">Valore</TableHead>
                    <TableHead>Scende sulle unità con</TableHead>
                  </TableRow>
                </TableHeader>
                <TableBody>
                  <TableRow v-for="(e, i) in edifici" :key="e.palazzina_id" :data-test="`edificio-${e.palazzina_id}`">
                    <TableCell class="align-top">
                      <div class="font-medium text-slate-900 dark:text-slate-100">{{ e.edificio }}</div>
                      <div class="text-xs text-slate-500 dark:text-slate-400">{{ e.unita }} unità</div>
                    </TableCell>
                    <TableCell class="align-top">
                      <Input
                        v-model="form.edifici[i].valore"
                        inputmode="decimal"
                        class="h-9 w-32 tabular-nums"
                        placeholder="—"
                        :disabled="!puoModificare"
                        :aria-label="`Valore di ${e.edificio}`"
                        @blur="normalizza(form.edifici[i])"
                      />
                      <InputError :message="(form.errors as Record<string, string>)[`edifici.${i}.valore`]" />
                    </TableCell>
                    <TableCell class="align-top">
                      <select
                        v-model="form.edifici[i].tabella_interna_id"
                        class="h-9 w-full max-w-sm rounded-md border border-slate-200 bg-white px-2 text-sm dark:border-slate-700 dark:bg-slate-900"
                        :disabled="!puoModificare"
                        :aria-label="`Tabella interna di ${e.edificio}`"
                      >
                        <option :value="null">— nessuna —</option>
                        <option v-for="t in interne" :key="t.id" :value="t.id">
                          {{ t.nome }}{{ t.id === e.proposta_id ? ' (di proprietà della palazzina)' : '' }}
                        </option>
                      </select>
                      <p
                        v-if="String(form.edifici[i].valore ?? '').trim() !== '' || form.edifici[i].tabella_interna_id !== null"
                        class="mt-1 flex items-center gap-1.5 text-xs"
                        :class="statoInterna(form.edifici[i].tabella_interna_id).pronta ? 'text-emerald-700 dark:text-emerald-400' : 'text-amber-700 dark:text-amber-400'"
                      >
                        <component :is="statoInterna(form.edifici[i].tabella_interna_id).pronta ? Check : AlertTriangle" class="h-3.5 w-3.5 shrink-0" />
                        {{ statoInterna(form.edifici[i].tabella_interna_id).frase }}
                      </p>
                      <InputError :message="(form.errors as Record<string, string>)[`edifici.${i}.tabella_interna_id`]" />
                    </TableCell>
                  </TableRow>
                </TableBody>
                <TableFooter>
                  <TableRow>
                    <TableCell>
                      <div class="text-xs font-bold uppercase tracking-widest text-slate-600 dark:text-slate-300">Totale</div>
                      <div class="text-xs text-slate-500 dark:text-slate-400">{{ conValore }} {{ conValore === 1 ? 'edificio' : 'edifici' }} con il valore</div>
                    </TableCell>
                    <TableCell colspan="2" class="font-bold tabular-nums" data-test="edifici-totale">{{ totaleScritto }}</TableCell>
                  </TableRow>
                </TableFooter>
              </Table>
            </div>
          </CardContent>
        </Card>

        <InputError :message="(form.errors as Record<string, string>).edifici" />

        <!-- I millesimi già scritti a mano: il primo salvataggio li sostituisce, e chi salva lo dice. -->
        <label
          v-if="scritti_a_mano > 0"
          class="flex items-start gap-3 rounded-lg border border-amber-200 bg-amber-50 p-4 text-sm text-amber-900 dark:border-amber-900/60 dark:bg-amber-950/30 dark:text-amber-100"
          data-test="edifici-sostituisci"
        >
          <input v-model="form.sostituisci" type="checkbox" class="mt-0.5 h-4 w-4 rounded border-amber-400" />
          <span>
            Questa tabella ha {{ scritti_a_mano === 1 ? 'un millesimo scritto' : `${scritti_a_mano} millesimi scritti` }} a mano: formandola in due passaggi il programma
            {{ scritti_a_mano === 1 ? 'lo sostituisce' : 'li sostituisce' }} con quelli calcolati. <strong>Spunta per confermare.</strong>
            <InputError :message="form.errors.sostituisci" />
          </span>
        </label>

        <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div class="flex flex-wrap gap-2">
            <Button v-if="inDuePassaggi" as-child variant="outline" class="h-10 gap-2 text-sm" data-test="edifici-vedi-millesimi">
              <Link :href="route(generateRoute('gestionale.tabelle.quote.index'), parametri)">
                <Percent class="h-4 w-4" /> Vedi i millesimi delle unità
              </Link>
            </Button>
            <Button v-if="inDuePassaggi && puoModificare" type="button" variant="ghost" class="h-10 gap-2 text-sm" :disabled="form.processing" data-test="edifici-torna-a-mano" @click="tornaAMano">
              <Undo2 class="h-4 w-4" /> Torna a mano
            </Button>
          </div>
          <p v-if="!puoModificare" class="text-xs text-slate-500 dark:text-slate-400">Per cambiare gli edifici serve il permesso «Modifica condomini».</p>
          <Button v-else type="submit" class="h-10 gap-2 px-6 text-sm" :disabled="form.processing || edifici.length === 0" data-test="edifici-salva">
            <LoaderCircle v-if="form.processing" class="h-4 w-4 animate-spin" />
            <Check v-else class="h-4 w-4" />
            {{ inDuePassaggi ? 'Salva e ricalcola i millesimi' : 'Forma la tabella in due passaggi' }}
          </Button>
        </div>
      </form>
    </div>
  </GestionaleLayout>
</template>
