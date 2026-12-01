<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e6l3crbwf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e6l3crbwf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tags-chevron-down-filled" {...props}></Icon>
