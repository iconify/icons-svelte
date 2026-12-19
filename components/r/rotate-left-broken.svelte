<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h-poere9c.css';
import '../../css/z/z14i86b7b.css';
import '../../css/l/l6unsxbdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h-poere9c"/><path class="z14i86b7b"/><path class="l6unsxbdf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:rotate-left-broken" {...props}></Icon>
