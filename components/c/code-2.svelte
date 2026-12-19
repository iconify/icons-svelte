<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a2gnoub0c.css';
import '../../css/z/zv7zpcb5p.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/y/ymjshcbgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a2gnoub0c"/><path class="zv7zpcb5p"/><path class="qkllh3m2d"/><path class="ymjshcbgx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:code-2" {...props}></Icon>
