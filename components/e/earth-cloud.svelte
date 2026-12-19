<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yf8oq7bym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yf8oq7bym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-cloud" {...props}></Icon>
