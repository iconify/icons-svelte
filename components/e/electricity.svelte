<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gouorhbpk.css';
import '../../css/d/dznc_wluh.css';
import '../../css/j/jvzejtoax.css';
import '../../css/z/zlynojbwo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gouorhbpk"/><path class="dznc_wluh"/><path class="jvzejtoax"/><path class="zlynojbwo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:electricity" {...props}></Icon>
