<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yli8q7b9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yli8q7b9e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:k6-logo" {...props}></Icon>
