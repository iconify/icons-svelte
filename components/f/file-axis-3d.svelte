<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nt8vb9bxx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nt8vb9bxx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-axis-3d" {...props}></Icon>
