<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/db-rr8mzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="db-rr8mzc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cpp-logo" {...props}></Icon>
