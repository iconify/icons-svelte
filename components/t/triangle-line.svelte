<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zt4crobgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zt4crobgs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:triangle-line" {...props}></Icon>
