<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yd7kc3bbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="yd7kc3bbb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:a-frame-signboard" {...props}></Icon>
