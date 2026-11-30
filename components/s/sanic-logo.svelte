<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yfkmmltbo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yfkmmltbo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sanic-logo" {...props}></Icon>
