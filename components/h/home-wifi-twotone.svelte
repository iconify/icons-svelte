<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bt67h6bxf.css';
import '../../css/l/lgraqr1io.css';
import '../../css/l/ll8jd8bow.css';
import '../../css/l/l22d4t8qe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bt67h6bxf"/><path class="lgraqr1io"/><path class="ll8jd8bow"/><path class="l22d4t8qe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-wifi-twotone" {...props}></Icon>
