<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/ciyv5-mdf.css';
import '../../css/e/ee7k38byb.css';
import '../../css/u/uj--bbbgm.css';
import '../../css/x/xcsm60brv.css';
import '../../css/i/imi5iyxrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ciyv5-mdf"/><path class="ee7k38byb"/><path class="uj--bbbgm"/><path class="xcsm60brv"/><path class="imi5iyxrc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:play-remove" {...props}></Icon>
