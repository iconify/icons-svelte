<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hxma9kzce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hxma9kzce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-big-arrow-up" {...props}></Icon>
