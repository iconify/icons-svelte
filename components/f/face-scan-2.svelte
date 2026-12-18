<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/k/kgb8_fb2j.css';
import '../../css/s/svq1fbj8x.css';
import '../../css/h/hb-fe_b9b.css';
import '../../css/f/f40q3rdhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="kgb8_fb2j"/><path class="svq1fbj8x"/><path class="hb-fe_b9b"/><path class="f40q3rdhn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:face-scan-2" {...props}></Icon>
