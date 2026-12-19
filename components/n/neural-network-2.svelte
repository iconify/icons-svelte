<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uba-703ls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uba-703ls"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:neural-network-2" {...props}></Icon>
