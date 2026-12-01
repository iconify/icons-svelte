<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u2ad82ben.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u2ad82ben"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-number-4-filled" {...props}></Icon>
