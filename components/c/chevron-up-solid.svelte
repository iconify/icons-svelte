<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h6zmz0b8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h6zmz0b8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-up-solid" {...props}></Icon>
