<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2pqn5bcc.css';
import '../../css/y/y7h_9h9tl.css';
import '../../css/w/wr2i5sbpr.css';
import '../../css/b/bbsp6hbpy.css';
import '../../css/f/fowo-6w1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f2pqn5bcc"/><path class="y7h_9h9tl"/><path class="wr2i5sbpr"/><path class="bbsp6hbpy"/><path class="fowo-6w1j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:grid-square-2" {...props}></Icon>
