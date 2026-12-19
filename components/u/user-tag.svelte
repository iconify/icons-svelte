<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x65y9-vcm.css';
import '../../css/r/ryg22hxop.css';
import '../../css/y/yyov65bxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x65y9-vcm"/><path class="ryg22hxop"/><path class="yyov65bxa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-tag" {...props}></Icon>
