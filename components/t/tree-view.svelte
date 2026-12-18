<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/y/yz9jthq_j.css';
import '../../css/f/f1iv1kbdp.css';
import '../../css/h/h_fc7ii-c.css';
import '../../css/y/ybo-8bbyd.css';
import '../../css/p/pz37v_61a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="yz9jthq_j"/><path class="f1iv1kbdp"/><path class="h_fc7ii-c"/><path class="ybo-8bbyd"/><path class="pz37v_61a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:tree-view" {...props}></Icon>
