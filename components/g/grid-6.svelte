<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/y/y9nkhoutd.css';
import '../../css/i/iz3pi5sah.css';
import '../../css/b/b9gr-i1gv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="y9nkhoutd"/><path class="iz3pi5sah"/><path class="b9gr-i1gv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-6" {...props}></Icon>
