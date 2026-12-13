<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsfgjphbu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xsfgjphbu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:chrome-solid" {...props}></Icon>
