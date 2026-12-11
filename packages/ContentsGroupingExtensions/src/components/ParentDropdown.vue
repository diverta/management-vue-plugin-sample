<template>
    <div ref="root">
        <dt>{{ $attrs.ext_title }}</dt>
        <dd
            class="multi_dd"
            :class="`ext_item_0`"
            :data-ext_type="$attrs.ext_type"
            :data-default_value="$attrs.default_value"
        >
            <select
                v-if="$attrs.type === '29'"
                :name="$attrs.name"
                @change="emitChildrenIDs"
                ref="select"
                v-model="selected"
                class="form-control w-auto"
            >
                <option v-if="!required" value="" selected>選択なし</option>
                <option
                    v-for="({ key, value, label }, idx) in masterOptions"
                    :key="`${key}_${idx}`"
                    :label="label"
                    :data-key="`${key}_${idx}`"
                    :value="key"
                    :data-value="value"
                >
                    {{ label }}
                </option>
            </select>

            <select
                v-else
                :name="$attrs.name"
                @change="emitChildrenIDs"
                ref="select"
                v-model="selected"
                class="form-control w-auto"
            >
                <option v-if="!required" value="" selected>選択なし</option>
                <option
                    v-for="({ key, value, label }, idx) in extOptions"
                    :key="`${key}_${idx}`"
                    :label="label"
                    :data-key="`${key}_${idx}`"
                    :value="key"
                    :data-value="value"
                >
                    {{ label }}
                </option>
            </select>
        </dd>

        <slot />
    </div>
</template>

<script>
import { GlobalEvent } from '@/common/globals';

export default {
    props: {
        extOptions: { type: Array, default: () => [] },
        use_slugs: { type: Boolean, default: false },
        extConfig: { type: Array, default: () => [] },
    },
    data() {
        return {
            selected: '',
            observer: null,
            masterOptions: null,
        };
    },
    computed: {
        required() {
            return this.$attrs.limits && this.$attrs.limits.required !== undefined;
        },
    },
    methods: {
        getMasterOptions() {
            this.masterOptions = Object.keys(this.$attrs.options).map((key) => {
                const value = this.$attrs.options[key].replace(/-.+/, '');
                const slugs = this.$attrs.options[key].replace(/.+-/, '').split(',');
                const idsFromSlugs = slugs.map((slug) => {
                    return this.extConfig.filter((data) => {
                        return data.ext_slug === slug || data.ext_index == slug;
                    })[0]?.ext_index;
                });

                return {
                    key: key,
                    value: idsFromSlugs.join(','),
                    label: value,
                };
            });
        },
        emitChildrenIDs() {
            const d = this.$refs?.select?.selectedOptions?.[0]?.dataset?.value?.replace(/\d+-/, '').split(',') || [];
            const id = this.$attrs.ext_col_nm + (this.$attrs.repeatCnt >= 0 ? '_' + this.$attrs.repeatCnt : '');

            GlobalEvent.dispatch(`ExtCsvtable.update.${id}`, this.selected);
            this.$emit('change', d);
            this.$emit('changeMainId', this.selected);
        },
        getSelectedValue() {
            const selected = this.$attrs.default_value || this.$attrs.value || '';
            // 前回未選択である場合はそのまま返す
            if (selected === '') {
                return selected;
            }
            return this.$attrs.type === '29'
                ? this.masterOptions?.find(({ key }) => key.split('-')[0] == selected.split('-')[0])?.key || ''
                : this.extOptions?.find(({ key }) => key.split('-')[0] === selected.split('-')[0])?.key || '';
        },
    },
    mounted() {
        this.getMasterOptions();
        this.selected = this.getSelectedValue();
        this.$nextTick(() => {
            if (this.selected) {
                this.emitChildrenIDs();
            }
        });

        // In case of add -> delete -> add this repeatable extension,
        // child extensions will be still shown (and retains it's value) despite of parent extension is non-selected.
        // To fix this, observe the parent extension's visibility and reset the value of child extensions.
        this.observer = new ResizeObserver((entries = []) => {
            const invisible = entries.some((entry) => {
                const { height, width } = entry.contentRect;
                return height === 0 && width === 0;
            });
            if (invisible) {
                this.selected = ''; // Reset Vue model to prevent value restoration
                this.$emit('change', []); // Reset selectedIDs
            }
        });
        this.observer.observe(this.$refs.root);
    },
    beforeDestroy() {
        this.observer?.disconnect?.();
    },
};
</script>
