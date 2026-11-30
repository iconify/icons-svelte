<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dryn6bcwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dryn6bcwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:payload-cms-logo" {...props}></Icon>
