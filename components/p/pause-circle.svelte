<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cdz7peboo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cdz7peboo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pause-circle" {...props}></Icon>
