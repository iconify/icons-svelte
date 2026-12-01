<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w1_xtz0_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w1_xtz0_f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:photo-hexagon-filled" {...props}></Icon>
