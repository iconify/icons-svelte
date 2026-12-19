<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p__0vku7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p__0vku7k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag" {...props}></Icon>
