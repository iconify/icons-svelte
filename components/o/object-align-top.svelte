<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yt7q5gdee.css';
import '../../css/o/omnqw_bgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="21" y1="3.5" y2="3.5"/><rect class="yt7q5gdee"/><rect class="omnqw_bgx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:object-align-top" {...props}></Icon>
