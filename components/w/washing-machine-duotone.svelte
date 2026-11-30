<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ynbba7b-u.css';
import '../../css/l/ltl8_ccdr.css';
import '../../css/e/e-6banm9o.css';
import '../../css/t/t4wuibcxt.css';
import '../../css/s/sfjj6ob6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ynbba7b-u"/><path class="ltl8_ccdr"/><path class="e-6banm9o"/><path class="ynbba7b-u"/><path class="t4wuibcxt"/><path class="sfjj6ob6p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:washing-machine-duotone" {...props}></Icon>
