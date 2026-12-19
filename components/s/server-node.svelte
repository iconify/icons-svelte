<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c_gy6cl5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c_gy6cl5y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-node" {...props}></Icon>
