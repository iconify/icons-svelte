<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e03kzmg9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e03kzmg9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:rocket-ship" {...props}></Icon>
