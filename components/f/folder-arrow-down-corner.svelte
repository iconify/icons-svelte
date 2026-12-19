<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x5x-5qgux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x5x-5qgux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-arrow-down-corner" {...props}></Icon>
