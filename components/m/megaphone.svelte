<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i1yv8zrov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i1yv8zrov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:megaphone" {...props}></Icon>
