<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zlw8gib0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zlw8gib0m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-swap" {...props}></Icon>
