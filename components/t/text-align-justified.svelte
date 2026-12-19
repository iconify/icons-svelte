<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tlkir5ssr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tlkir5ssr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-align-justified" {...props}></Icon>
