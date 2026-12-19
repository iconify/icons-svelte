<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y2wrlnbtj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y2wrlnbtj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:triangle-striped" {...props}></Icon>
