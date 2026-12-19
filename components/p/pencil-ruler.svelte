<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ca0-3xbct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ca0-3xbct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pencil-ruler" {...props}></Icon>
