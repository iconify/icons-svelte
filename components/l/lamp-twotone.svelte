<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/re1pusbgh.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/d/dza1onb6k.css';
import '../../css/s/segu169pg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="re1pusbgh"/><g class="n52mgrb1s"><path class="dza1onb6k"/><path class="segu169pg"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lamp-twotone" {...props}></Icon>
