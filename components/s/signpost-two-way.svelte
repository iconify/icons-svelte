<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/shr-1qkfx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="shr-1qkfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:signpost-two-way" {...props}></Icon>
