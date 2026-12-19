<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/h/h57ty2tmc.css';
import '../../css/w/wc-mkpb2s.css';
import '../../css/s/s1lhljb_q.css';
import '../../css/u/ul_dde0hp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="h57ty2tmc"/><path class="wc-mkpb2s"/><path class="s1lhljb_q"/><path class="ul_dde0hp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-sunny" {...props}></Icon>
