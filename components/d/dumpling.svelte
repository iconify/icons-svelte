<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uz-vpta-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uz-vpta-p"/><line x1="4.86" x2="7" y1="12.88" y2="14.47"/><line x1="7.87" x2="9.11" y1="9.86" y2="12.35"/><line x1="12" x2="12" y1="8.75" y2="11.58"/><line x1="16.13" x2="14.89" y1="9.86" y2="12.35"/><line x1="19.14" x2="17" y1="12.87" y2="14.46"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dumpling" {...props}></Icon>
