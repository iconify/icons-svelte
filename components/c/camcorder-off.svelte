<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e7sevdwvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e7sevdwvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:camcorder-off" {...props}></Icon>
