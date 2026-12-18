<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/gt0phzxpq.css';
import '../../css/s/szcq0abbq.css';
import '../../css/i/irxfvxhct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="gt0phzxpq"/><path class="szcq0abbq"/><path class="irxfvxhct"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shopping-bag-check-2" {...props}></Icon>
