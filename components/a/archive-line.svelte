<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w3sv30b6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w3sv30b6p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:archive-line" {...props}></Icon>
