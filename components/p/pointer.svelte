<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ywet-0hsv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ywet-0hsv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:pointer" {...props}></Icon>
