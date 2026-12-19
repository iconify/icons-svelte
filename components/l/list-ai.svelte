<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r3jo1kbuo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r3jo1kbuo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:list-ai" {...props}></Icon>
