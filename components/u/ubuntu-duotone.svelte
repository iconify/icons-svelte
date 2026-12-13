<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hx15mjpdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hx15mjpdj primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:ubuntu-duotone" {...props}></Icon>
