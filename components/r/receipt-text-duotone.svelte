<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kgj-2cc9w.css';
import '../../css/k/kje_usbrg.css';
import '../../css/n/nsmua0b8p.css';
import '../../css/m/mth_jkjsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kgj-2cc9w"/><path class="kje_usbrg"/><path class="nsmua0b8p"/><path class="mth_jkjsy"/><path class="kgj-2cc9w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:receipt-text-duotone" {...props}></Icon>
