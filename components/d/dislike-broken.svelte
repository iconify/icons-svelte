<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w4swecqke.css';
import '../../css/l/l82lltb4z.css';
import '../../css/y/yfjgh6siq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w4swecqke"/><path class="l82lltb4z"/><path class="yfjgh6siq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dislike-broken" {...props}></Icon>
