<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uv6gz8bbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uv6gz8bbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:telescope" {...props}></Icon>
