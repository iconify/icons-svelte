<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/ragf5up-u.css';
import '../../css/z/zw5201bwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="7" x2="7" y1="20" y2="4"/><path class="ragf5up-u"/><line x1="17" x2="17" y1="20" y2="4"/><path class="zw5201bwc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrows-up" {...props}></Icon>
