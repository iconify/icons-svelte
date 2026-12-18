<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oag81-i7o.css';
import '../../css/v/vc6i12bmr.css';
import '../../css/e/ep0vsccwq.css';
import '../../css/k/ksowxyhwi.css';
import '../../css/c/c3-ohbegc.css';
import '../../css/t/t91mlswte.css';
import '../../css/i/ia1twxnoj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="oag81-i7o"/><path class="vc6i12bmr"/><path class="ep0vsccwq"/><path class="ksowxyhwi"/><path class="c3-ohbegc"/><path class="t91mlswte"/><path class="ia1twxnoj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-portico" {...props}></Icon>
