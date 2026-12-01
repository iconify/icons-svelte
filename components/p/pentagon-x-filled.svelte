<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wxjqbz5xq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wxjqbz5xq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-x-filled" {...props}></Icon>
