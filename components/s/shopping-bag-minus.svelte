<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/w/wimc5g-5g.css';
import '../../css/s/szcq0abbq.css';
import '../../css/x/xvymcybwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="wimc5g-5g"/><path class="szcq0abbq"/><path class="xvymcybwt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shopping-bag-minus" {...props}></Icon>
