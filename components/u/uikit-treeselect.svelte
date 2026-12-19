<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xu3tm0b5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xu3tm0b5a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-treeselect" {...props}></Icon>
