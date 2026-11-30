<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ii0d2nxmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ii0d2nxmv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wgpu-logo" {...props}></Icon>
