<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vizirhc_r.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/z/zaosl5byf.css';
import '../../css/v/ve62vjbei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vizirhc_r"/><path class="f8yvg6fch"/><path class="zaosl5byf"/><path class="ve62vjbei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ae-1x1" {...props}></Icon>
