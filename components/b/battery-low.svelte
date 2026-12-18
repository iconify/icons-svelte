<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/x/x_o_etb9o.css';
import '../../css/b/bfp35wbdt.css';
import '../../css/r/rdcw44gdm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="x_o_etb9o"/><path class="bfp35wbdt"/><path class="rdcw44gdm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:battery-low" {...props}></Icon>
