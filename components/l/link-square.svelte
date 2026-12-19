<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/halwfrlgt.css';
import '../../css/q/qjyt68z6r.css';
import '../../css/q/qkllh3m2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="halwfrlgt"/><path class="qjyt68z6r"/><path class="qkllh3m2d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:link-square" {...props}></Icon>
