<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/i/idzo-7lag.css';
import '../../css/l/lr_2cn0mp.css';
import '../../css/f/f2q3t2pnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="sul8xtbfm"/><path class="idzo-7lag"/><path class="lr_2cn0mp"/><path class="f2q3t2pnh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chart-square" {...props}></Icon>
