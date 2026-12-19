<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dh3b3vbaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dh3b3vbaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:document" {...props}></Icon>
