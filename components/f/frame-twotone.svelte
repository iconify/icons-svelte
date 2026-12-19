<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lc41vvbtf.css';
import '../../css/p/puhr7bc9g.css';
import '../../css/p/pxyheqb6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lc41vvbtf"/><path class="puhr7bc9g"/><path class="pxyheqb6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:frame-twotone" {...props}></Icon>
