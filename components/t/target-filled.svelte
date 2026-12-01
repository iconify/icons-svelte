<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mf0lccchu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mf0lccchu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:target-filled" {...props}></Icon>
