<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xju0upb1t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xju0upb1t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scala-logo" {...props}></Icon>
