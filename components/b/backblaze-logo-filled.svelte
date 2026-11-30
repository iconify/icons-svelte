<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e3h3y1bgz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e3h3y1bgz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:backblaze-logo-filled" {...props}></Icon>
