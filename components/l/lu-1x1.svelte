<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6e3-5bus.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/g/g8mz2db_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="c6e3-5bus"/><path class="f8yvg6fch"/><path class="g8mz2db_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:lu-1x1" {...props}></Icon>
