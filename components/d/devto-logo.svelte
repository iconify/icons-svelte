<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vrbl9wbgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vrbl9wbgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devto-logo" {...props}></Icon>
