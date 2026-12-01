<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pufv5acbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pufv5acbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-plus-filled" {...props}></Icon>
