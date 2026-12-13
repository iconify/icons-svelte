<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ifjlh73xl.css';
import '../../css/f/f2_f73b0x.css';
import '../../css/l/labt_7zmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ifjlh73xl"/><path class="f2_f73b0x"/><path class="labt_7zmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:svg-wordmark" {...props}></Icon>
