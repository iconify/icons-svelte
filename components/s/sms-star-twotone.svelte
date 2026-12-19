<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ayz_px69o.css';
import '../../css/e/et7bcebbf.css';
import '../../css/s/sv6hbzbzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ayz_px69o"/><path class="et7bcebbf"/><path class="sv6hbzbzi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-star-twotone" {...props}></Icon>
