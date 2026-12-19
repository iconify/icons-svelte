<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fymtbkbfo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fymtbkbfo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-archive" {...props}></Icon>
