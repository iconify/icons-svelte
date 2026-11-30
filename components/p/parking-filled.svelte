<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x5q3_wbkn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x5q3_wbkn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:parking-filled" {...props}></Icon>
