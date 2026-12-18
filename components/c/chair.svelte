<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iyno36b7t.css';
import '../../css/p/ptmnl5qql.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="iyno36b7t"/><path class="ptmnl5qql"/><line x1="6.5" x2="6.5" y1="15.5" y2="21"/><line x1="17.5" x2="17.5" y1="15.5" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chair" {...props}></Icon>
