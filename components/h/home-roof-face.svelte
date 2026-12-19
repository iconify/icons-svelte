<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic4to1f3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic4to1f3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-roof-face" {...props}></Icon>
