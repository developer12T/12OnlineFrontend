<template>
  <div class="fixed inset-0 z-[100] flex items-center justify-center bg-black/40 p-4" @click.self="$emit('close')">
    <div class="bg-gray-50 rounded-xl shadow-2xl w-[95vw] max-w-[1600px] h-[92vh] flex flex-col overflow-hidden">
      <!-- Header -->
      <div class="flex items-start justify-between gap-4 px-6 py-4 bg-white border-b">
        <div class="min-w-0">
          <div class="flex items-center gap-2 flex-wrap">
            <img v-if="channelIcon" :src="channelIcon" width="28" class="rounded" />
            <h3 class="text-2xl font-semibold text-gray-800 break-all">{{ o.number }}</h3>
          </div>
          <div class="flex items-center gap-1.5 flex-wrap mt-2">
            <span v-for="b in badges" :key="b.text" :class="['text-xs font-medium px-2.5 py-0.5 rounded-full', b.cls]">
              {{ b.text }}
            </span>
          </div>
        </div>
        <button type="button" @click="$emit('close')"
          class="text-gray-400 hover:text-gray-700 text-3xl leading-none -mt-1">&times;</button>
      </div>

      <div class="flex-1 overflow-y-auto px-8 py-6 space-y-5 text-base">
        <div v-if="loading" class="text-center text-gray-400 py-1">กำลังโหลดรายละเอียด...</div>
        <div v-else-if="loadError" class="text-center text-amber-600 py-1">
          โหลดรายละเอียดเต็มไม่สำเร็จ แสดงเฉพาะข้อมูลที่มีในรายการ
        </div>

        <!-- Info cards -->
        <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-4">
          <section v-for="card in infoCards" :key="card.title" class="bg-white rounded-lg border p-4">
            <h4 class="font-semibold text-gray-700 mb-3">{{ card.title }}</h4>
            <dl class="space-y-1.5">
              <div v-for="r in card.rows" :key="r.label" class="flex gap-3">
                <dt class="w-36 shrink-0 text-gray-500">{{ r.label }}</dt>
                <dd class="text-gray-800 break-words min-w-0">{{ r.value }}</dd>
              </div>
            </dl>
          </section>
        </div>

        <!-- Items (60%) + Totals (40%) side by side -->
        <div class="grid grid-cols-1 lg:grid-cols-5 gap-4 items-start">
        <section class="bg-white rounded-lg border lg:col-span-3">
          <h4 class="font-semibold text-gray-700 px-4 pt-4 pb-2">รายการสินค้า ({{ items.length }})</h4>
          <div class="overflow-x-auto">
            <table class="w-full text-left">
              <thead class="bg-gray-50 text-xs text-gray-500 uppercase">
                <tr>
                  <th class="px-3 py-2 w-8">#</th>
                  <th class="px-3 py-2">สินค้า</th>
                  <th class="px-3 py-2 text-right">จำนวน</th>
                  <th class="px-3 py-2 text-right">ราคาเต็ม/หน่วย</th>
                  <th class="px-3 py-2 text-right">ราคาขาย/หน่วย</th>
                  <th class="px-3 py-2 text-right">ส่วนลด</th>
                  <th class="px-3 py-2 text-right">รวม</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(it, i) in items" :key="i" class="border-t align-top"
                  :class="{ 'bg-red-50/50': isDiscountLine(it) }">
                  <td class="px-3 py-2 text-gray-400">{{ i + 1 }}</td>
                  <td v-if="isDiscountLine(it)" class="px-3 py-2 text-red-700" colspan="5">
                    ส่วนลดออนไลน์ (DISONLINE)
                  </td>
                  <td v-if="isDiscountLine(it)" class="px-3 py-2 text-right whitespace-nowrap font-medium text-red-600">
                    -{{ money(it.total) }}
                  </td>
                  <template v-if="!isDiscountLine(it)">
                  <td class="px-3 py-2">
                    <div class="text-gray-800">{{ it.name || '-' }}</div>
                    <div v-if="it.nameM3 && it.nameM3 !== it.name" class="text-xs text-gray-500">{{ it.nameM3 }}</div>
                    <div class="text-xs text-gray-400">
                      SKU {{ it.sku || '-' }}<span v-if="it.procode"> · โปรโมชัน {{ it.procode }}</span>
                    </div>
                  </td>
                  <td class="px-3 py-2 text-right whitespace-nowrap">{{ num(it.qty) }} {{ it.unit }}</td>
                  <td class="px-3 py-2 text-right whitespace-nowrap"
                    :class="{ 'line-through text-gray-400': it.priceOri != null && it.price != null && it.priceOri !== it.price }">
                    {{ money(it.priceOri) }}
                  </td>
                  <td class="px-3 py-2 text-right whitespace-nowrap">{{ money(it.price) }}</td>
                  <td class="px-3 py-2 text-right whitespace-nowrap">
                    <span :class="it.discount ? 'text-red-600' : 'text-gray-400'">
                      {{ it.discount ? '-' + money(it.discount) : '-' }}
                    </span>
                    <div v-if="it.discountChanel" class="text-xs text-gray-400">{{ it.discountChanel }}</div>
                  </td>
                  <td class="px-3 py-2 text-right whitespace-nowrap font-medium">{{ money(it.total) }}</td>
                  </template>
                </tr>
                <tr v-if="!items.length">
                  <td colspan="7" class="px-3 py-4 text-center text-gray-400">ไม่มีรายการสินค้า</td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>

        <!-- Totals / discounts -->
        <section class="bg-white rounded-lg border p-5 lg:col-span-2 lg:sticky lg:top-0">
          <h4 class="font-semibold text-gray-700 mb-3">สรุปยอด / ส่วนลด</h4>
          <dl class="space-y-1.5">
            <div v-for="r in totalRows" :key="r.label"
              :class="['flex justify-between gap-4', r.sub ? 'pl-4 text-xs text-gray-500' : '']">
              <dt :class="r.sub ? '' : 'text-gray-600'">{{ r.label }}</dt>
              <dd :class="['whitespace-nowrap', r.negative ? 'text-red-600' : 'text-gray-800']">
                {{ r.negative ? '-' : '' }}{{ money(r.value) }}
              </dd>
            </div>
            <div class="flex justify-between gap-4 border-t pt-2 mt-2 text-base font-semibold">
              <dt>ยอดสุทธิ</dt>
              <dd class="whitespace-nowrap">{{ money(o.amount ?? itemsTotal) }} บาท</dd>
            </div>
          </dl>
        </section>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { computed, onMounted, ref } from "vue";

// :src is not rewritten for the /12Online/ base path, so prefix it here
const BASE = import.meta.env.BASE_URL;
const CHANNEL_ICONS = {
  Shopee: `${BASE}shopee-icon.png`,
  Lazada: `${BASE}lazada-icon.png`,
  Makro: `${BASE}makro.png`,
  TIKTOK: `${BASE}tiktok.png`,
  Amaze: `${BASE}amaze.png`,
};

const hasValue = (v) => v !== undefined && v !== null && v !== "";

export default {
  props: {
    // row from the reprint list; shown straight away and used as a fallback
    row: { type: Object, required: true },
  },
  emits: ["close"],
  setup(props) {
    const full = ref(null);
    const loading = ref(true);
    const loadError = ref(false);

    onMounted(async () => {
      try {
        const token = JSON.parse(localStorage.getItem("token"));
        const res = await fetch(
          import.meta.env.VITE_API_BASE_URL +
            "/online/api/order/detail/" + encodeURIComponent(props.row.number),
          { headers: { Authorization: `Bearer ${token}`, "x-channel": "uat" } }
        );
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        full.value = (await res.json())?.data || null;
        if (!full.value) loadError.value = true;
      } catch (error) {
        console.error("Load order detail error:", error);
        loadError.value = true;
      } finally {
        loading.value = false;
      }
    });

    // full order from the API, with the list row filling any gaps
    const o = computed(() => ({ ...props.row, ...(full.value || {}) }));

    const num = (v) => (hasValue(v) ? Number(v).toLocaleString("th-TH") : "-");
    const money = (v) =>
      hasValue(v) && !Number.isNaN(Number(v))
        ? Number(v).toLocaleString("th-TH", { minimumFractionDigits: 2, maximumFractionDigits: 2 })
        : "-";
    const dt = (v) => {
      if (!v) return "";
      const d = new Date(v);
      if (Number.isNaN(d.getTime())) return String(v);
      return d.toLocaleString("th-TH", {
        day: "2-digit", month: "2-digit", year: "numeric", hour: "2-digit", minute: "2-digit",
      });
    };

    const items = computed(() => {
      if (full.value?.listProduct) {
        return full.value.listProduct.map((it) => ({
          name: it.name,
          nameM3: it.nameM3,
          sku: String(it.sku || it.itemCode || "").split("_")[0],
          procode: it.procode,
          qty: it.quantity,
          unit: it.unit || String(it.sku || "").split("_")[1],
          priceOri: it.pricePerUnitOri,
          price: it.pricePerUnit,
          discount: it.discount,
          discountChanel: it.discountChanel,
          total: it.totalprice,
        }));
      }
      return (props.row.item || []).map((it) => ({
        name: it.name,
        nameM3: it.nameM3,
        sku: it.sku,
        procode: it.procode,
        qty: it.number,
        unit: it.unit,
        priceOri: it.pricepernumberOri,
        price: it.pricepernumber,
        discount: it.discount,
        total: it.totalprice,
      }));
    });

    // DISONLINE is a discount line the sync adds, not a product
    const isDiscountLine = (it) => String(it.sku || "").toUpperCase() === "DISONLINE";
    const itemsTotal = computed(() =>
      items.value
        .filter((it) => !isDiscountLine(it))
        .reduce((s, it) => s + (Number(it.total) || 0), 0)
    );
    const disonlineTotal = computed(() =>
      items.value
        .filter(isDiscountLine)
        .reduce((s, it) => s + (Number(it.total) || 0), 0)
    );
    const itemDiscountTotal = computed(() =>
      items.value.reduce((s, it) => s + (Number(it.discount) || 0), 0)
    );

    const channelIcon = computed(() => CHANNEL_ICONS[o.value.saleschannel]);

    const badges = computed(() => {
      const v = o.value;
      const list = [];
      if (v.saleschannel) list.push({ text: v.saleschannel, cls: "bg-gray-100 text-gray-700" });
      if (v.status) {
        list.push({
          text: v.status,
          cls: /cancel/i.test(v.status) ? "bg-red-100 text-red-800" : "bg-yellow-100 text-yellow-800",
        });
      }
      if (v.paymentstatus) list.push({ text: `ชำระ: ${v.paymentstatus}`, cls: "bg-green-100 text-green-800" });
      if (String(v.isCOD) === "true") list.push({ text: "เก็บเงินปลายทาง", cls: "bg-orange-100 text-orange-800" });
      if (v.statusM3) {
        list.push({
          text: `M3: ${v.statusM3}`,
          cls: v.statusM3 === "success" ? "bg-blue-100 text-blue-800" : "bg-gray-100 text-gray-700",
        });
      }
      if (v.statusprintinv === "TaxInvoice") list.push({ text: "ขอใบกำกับภาษี", cls: "bg-purple-100 text-purple-800" });
      return list;
    });

    const rowsOf = (pairs) =>
      pairs.filter(([, value]) => hasValue(value)).map(([label, value]) => ({ label, value: String(value) }));

    const infoCards = computed(() => {
      const v = o.value;
      const address = [v.shippingstreetAddress || v.shippingaddress, v.shippingsubdistrict,
        v.shippingdistrict, v.shippingprovince, v.shippingpostcode]
        .filter(hasValue).join(" ");
      return [
        {
          title: "เอกสาร",
          rows: rowsOf([
            ["เลขที่ใบเสร็จ (INV)", v.invno],
            ["เลขที่ CO", v.cono],
            ["รหัสออเดอร์ระบบ", v.id],
            ["พิมพ์แล้ว", hasValue(v.totalprint) ? `${v.totalprint} ครั้ง` : ""],
            ["คลังสินค้า", v.warehousecode],
            ["หมายเหตุ", v.description],
          ]),
        },
        {
          title: "วันที่",
          rows: rowsOf([
            ["วันที่สั่ง", dt(v.orderdate)],
            ["วันที่สร้าง", dt(v.createdatetime)],
            ["อัปเดตล่าสุด", dt(v.updatedatetime)],
            ["วันที่จัดส่ง", dt(v.shippingdate)],
            ["วันที่พิมพ์", dt(v.printdatetimeString)],
          ]),
        },
        {
          title: "ลูกค้า",
          rows: rowsOf([
            ["ชื่อ", v.customername || v.customer],
            ["รหัสลูกค้า", v.customercode],
            ["เลขผู้เสียภาษี", v.customeridnumber],
          ]),
        },
        {
          title: "การจัดส่ง",
          rows: rowsOf([
            ["ผู้รับ", v.shippingname],
            ["โทร", v.shippingphone],
            ["อีเมล", v.shippingemail],
            ["ที่อยู่", address],
            ["ขนส่ง", v.shippingchannel],
          ]),
        },
      ].filter((card) => card.rows.length);
    });

    // Every discount/charge the order carries; rows without a value are hidden
    const totalRows = computed(() => {
      const v = o.value;
      const rows = [];
      const add = (label, value, opts = {}) => {
        if (!hasValue(value)) return;
        if (opts.hideZero && Number(value) === 0) return;
        rows.push({ label, value, ...opts });
      };
      // totalproductamount is 0 for some channels (e.g. Shopee) → use the item sum
      add("ยอดสินค้า", Number(v.totalproductamount) > 0 ? v.totalproductamount : itemsTotal.value);
      add("ส่วนลดรายสินค้า (รวม)", itemDiscountTotal.value, { negative: true, hideZero: true });
      add("ส่วนลดออนไลน์ (DISONLINE)", disonlineTotal.value, { negative: true, hideZero: true });
      add("ส่วนลดรวม", v.discountamount, { negative: true, hideZero: true });
      add("ส่วนลดท้ายบิล", v.discount, { negative: true, hideZero: true, sub: true });
      add("คูปอง / Voucher", v.voucheramount, { negative: true, hideZero: true, sub: true });
      add("ส่วนลดจากแพลตฟอร์ม", v.platformdiscount, { negative: true, hideZero: true, sub: true });
      add("· ก่อน VAT", v.platformdiscount_pretax, { hideZero: true, sub: true });
      add("· VAT", v.platformdiscount_vat, { hideZero: true, sub: true });
      add("ส่วนลดจากร้านค้า", v.sellerdiscount, { negative: true, hideZero: true, sub: true });
      add("ค่าจัดส่ง", v.shippingamount);
      add("· ก่อน VAT", v.shippingamount_pretax, { hideZero: true, sub: true });
      add("· VAT", v.shippingamount_vat, { hideZero: true, sub: true });
      add(`VAT${hasValue(v.vatpercent) ? ` ${v.vatpercent}%` : ""}`, v.vatamount);
      add("ยอดชำระแล้ว", v.paymentamount, { hideZero: true });
      return rows;
    });

    return { o, loading, loadError, items, itemsTotal, isDiscountLine, channelIcon, badges, infoCards, totalRows, num, money };
  },
};
</script>
