<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6nwig90r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x6nwig90r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-select-2" {...props}></Icon>
