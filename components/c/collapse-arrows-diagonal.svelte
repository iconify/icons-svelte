<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bmf4x9dex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bmf4x9dex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-arrows-diagonal" {...props}></Icon>
