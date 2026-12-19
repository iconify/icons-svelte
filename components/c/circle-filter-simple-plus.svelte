<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f7s7ddc6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f7s7ddc6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-filter-simple-plus" {...props}></Icon>
