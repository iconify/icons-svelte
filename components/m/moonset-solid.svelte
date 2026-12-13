<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dam1o9_5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dam1o9_5e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:moonset-solid" {...props}></Icon>
