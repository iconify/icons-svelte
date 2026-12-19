<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wgkyi2b3y.css';
import '../../css/o/okqly-bxk.css';
import '../../css/s/snpzmv6mr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wgkyi2b3y"/><path class="okqly-bxk"/><path class="snpzmv6mr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-bottom" {...props}></Icon>
