<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pe5k7pbxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pe5k7pbxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:collabora-online-logo" {...props}></Icon>
