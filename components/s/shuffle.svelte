<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i2v7_zogq.css';
import '../../css/h/hmjg_vbjw.css';
import '../../css/p/ph0_3zbur.css';
import '../../css/m/mzwmaob_b.css';
import '../../css/o/onim4wb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i2v7_zogq"/><path class="hmjg_vbjw"/><path class="ph0_3zbur"/><path class="mzwmaob_b"/><path class="onim4wb_b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shuffle" {...props}></Icon>
