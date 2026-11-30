<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g60hmzb1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g60hmzb1y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:checkmarx-logo" {...props}></Icon>
