<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yzs76mhdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yzs76mhdq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:robot" {...props}></Icon>
