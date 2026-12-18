<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w0gxg_2fc.css';
import '../../css/n/n_rcfrblc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="12" y2="12"/><line x1="12" x2="12" y1="3" y2="8.75"/><path class="w0gxg_2fc"/><line x1="12" x2="12" y1="21" y2="15.25"/><path class="n_rcfrblc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:align-text-middle" {...props}></Icon>
