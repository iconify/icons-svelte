<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iv-9af0rp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iv-9af0rp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-plus-corner" {...props}></Icon>
