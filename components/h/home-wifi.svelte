<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bt67h6bxf.css';
import '../../css/s/swu8bx9ch.css';
import '../../css/q/qw6bvnbfc.css';
import '../../css/r/r7yeg6bug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bt67h6bxf"/><path class="swu8bx9ch"/><path class="qw6bvnbfc"/><path class="r7yeg6bug"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-wifi" {...props}></Icon>
