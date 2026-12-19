<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dx0zgtbxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dx0zgtbxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layer-blur-effect" {...props}></Icon>
