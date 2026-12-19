<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/f/fct4qllag.css';
import '../../css/w/wc-mkpb2s.css';
import '../../css/s/s7hspcbza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="fct4qllag"/><path class="wc-mkpb2s"/><path class="s7hspcbza"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-notif-twotone" {...props}></Icon>
