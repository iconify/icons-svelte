<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hm1qh6jgi.css';
import '../../css/j/j84mecioq.css';
import '../../css/h/h_l6jyq1p.css';
import '../../css/w/w2r9wbbsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hm1qh6jgi"/><path class="j84mecioq"/><path class="h_l6jyq1p"/><path class="w2r9wbbsh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-slash-twotone" {...props}></Icon>
