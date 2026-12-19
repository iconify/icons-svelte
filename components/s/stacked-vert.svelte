<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vh-g36jbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vh-g36jbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-vert" {...props}></Icon>
