<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/of44hm56s.css';
import '../../css/q/qdn4pmbua.css';
import '../../css/z/zuqzdjb-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="of44hm56s"/><path class="qdn4pmbua"/><path class="zuqzdjb-f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:code-playhead" {...props}></Icon>
