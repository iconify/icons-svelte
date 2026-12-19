<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdr_2dbox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bdr_2dbox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:nat" {...props}></Icon>
