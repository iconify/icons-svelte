<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ot97cnnjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ot97cnnjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:sparkle-2-filled" {...props}></Icon>
