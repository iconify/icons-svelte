<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d9uuw1m3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d9uuw1m3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-woman" {...props}></Icon>
