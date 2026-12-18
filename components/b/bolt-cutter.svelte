<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5-bmub3i.css';
import '../../css/u/uvake0ckm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b5-bmub3i"/><line x1="12" x2="12" y1="5.75" y2="9"/><line x1="10.5" x2="7" y1="9" y2="14.5"/><line x1="13.5" x2="17" y1="9" y2="14.5"/><path class="uvake0ckm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bolt-cutter" {...props}></Icon>
