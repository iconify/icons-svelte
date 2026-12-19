<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e0-o86q6r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e0-o86q6r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-down-twotone" {...props}></Icon>
