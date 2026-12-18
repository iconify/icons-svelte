<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w400lrw8b.css';
import '../../css/p/pzgu3-bdh.css';
import '../../css/m/mjxts6kgm.css';
import '../../css/z/z55idfbcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w400lrw8b"/><path class="pzgu3-bdh"/><path class="mjxts6kgm"/><path class="z55idfbcv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bitcoin" {...props}></Icon>
