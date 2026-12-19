<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/llwrz_bjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="llwrz_bjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-up-down-0-9" {...props}></Icon>
