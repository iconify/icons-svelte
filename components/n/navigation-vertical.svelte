<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgjp6abtz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgjp6abtz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:navigation-vertical" {...props}></Icon>
