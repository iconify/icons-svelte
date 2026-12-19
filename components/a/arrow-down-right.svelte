<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l65o3abuv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l65o3abuv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-down-right" {...props}></Icon>
