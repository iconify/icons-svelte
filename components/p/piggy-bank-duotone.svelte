<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jz-x-kbks.css';
import '../../css/g/g-kxtub0i.css';
import '../../css/n/nkze_5bra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jz-x-kbks"/><path class="jz-x-kbks"/><path class="g-kxtub0i"/><path class="nkze_5bra"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:piggy-bank-duotone" {...props}></Icon>
