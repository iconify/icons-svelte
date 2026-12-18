<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qnak72g-c.css';
import '../../css/f/furd58bwb.css';
import '../../css/y/ybufkabpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qnak72g-c"/><path class="furd58bwb"/><circle class="ybufkabpo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mail-unread" {...props}></Icon>
