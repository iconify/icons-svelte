<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jpcr7mbci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jpcr7mbci"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:share-2" {...props}></Icon>
