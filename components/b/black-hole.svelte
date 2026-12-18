<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iuenogdrb.css';
import '../../css/n/n-two9b5v.css';
import '../../css/w/wn7jacbnq.css';
import '../../css/p/p4064rbbv.css';
import '../../css/j/jhx4wccmt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iuenogdrb"/><path class="n-two9b5v"/><path class="wn7jacbnq"/><path class="p4064rbbv"/><path class="jhx4wccmt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:black-hole" {...props}></Icon>
