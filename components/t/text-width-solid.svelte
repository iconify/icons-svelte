<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ynmq1db3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ynmq1db3k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:text-width-solid" {...props}></Icon>
