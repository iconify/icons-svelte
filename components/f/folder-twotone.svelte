<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s92ojebua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s92ojebua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-twotone" {...props}></Icon>
