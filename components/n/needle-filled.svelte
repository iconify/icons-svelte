<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pksj14bpc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pksj14bpc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:needle-filled" {...props}></Icon>
