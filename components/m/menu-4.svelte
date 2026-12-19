<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxqu4bb7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxqu4bb7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-4" {...props}></Icon>
