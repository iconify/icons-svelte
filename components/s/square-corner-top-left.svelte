<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5esmabix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5esmabix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-corner-top-left" {...props}></Icon>
