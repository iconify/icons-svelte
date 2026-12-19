<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vhyn7eb8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vhyn7eb8t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:axis-3d-move" {...props}></Icon>
