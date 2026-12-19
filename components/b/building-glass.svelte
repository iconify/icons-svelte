<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vb9dxl73e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vb9dxl73e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:building-glass" {...props}></Icon>
