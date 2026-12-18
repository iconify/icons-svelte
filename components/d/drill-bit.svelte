<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/ttwrdmb3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ttwrdmb3k"/><line x1="9.5" x2="14.5" y1="8.5" y2="8.5"/><line x1="9.5" x2="14.5" y1="12.75" y2="10.75"/><line x1="9.5" x2="14.5" y1="16.75" y2="14.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:drill-bit" {...props}></Icon>
