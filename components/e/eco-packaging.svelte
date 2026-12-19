<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nw_nsmbsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nw_nsmbsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:eco-packaging" {...props}></Icon>
