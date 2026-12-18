<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/swfa6byma.css';
import '../../css/u/uhs9cob_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="swfa6byma"/><rect class="uhs9cob_v"/><line x1="17.5" x2="17.5" y1="8.5" y2="13"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:handsaw" {...props}></Icon>
