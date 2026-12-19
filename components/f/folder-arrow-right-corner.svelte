<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hh4170bge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hh4170bge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-arrow-right-corner" {...props}></Icon>
