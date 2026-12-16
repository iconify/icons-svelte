<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sa3mif6xz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sa3mif6xz wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:dolphin-solid" {...props}></Icon>
