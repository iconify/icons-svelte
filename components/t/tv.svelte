<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/d834ud7jv.css';
import '../../css/w/w_jznn4wg.css';
import '../../css/l/lee10kbzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="d834ud7jv"/><path class="w_jznn4wg"/><path class="lee10kbzc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:tv" {...props}></Icon>
