<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxfqq3ylz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nxfqq3ylz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rating-18-plus-filled" {...props}></Icon>
