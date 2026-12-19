<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l5gc40bbl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l5gc40bbl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-plus" {...props}></Icon>
