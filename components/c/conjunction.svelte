<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bij794wem.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bij794wem"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:conjunction" {...props}></Icon>
