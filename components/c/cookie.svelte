<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y6e58pbjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y6e58pbjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:cookie" {...props}></Icon>
