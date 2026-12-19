<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zpn1ucbmm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zpn1ucbmm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:airpod-case-3" {...props}></Icon>
