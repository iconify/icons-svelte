<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7cvorbgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m7cvorbgg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:opencode-logo" {...props}></Icon>
