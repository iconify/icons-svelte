<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jtay72bae.css';
import '../../css/w/wsr4oebbo.css';
import '../../css/n/n72rw4b2e.css';
import '../../css/v/vme-v-b9x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jtay72bae"/><path class="wsr4oebbo"/><line x1="12" x2="12" y1="6.5" y2="8"/><circle class="n72rw4b2e"/><path class="vme-v-b9x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:key-hook" {...props}></Icon>
