<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gev5u1_sl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gev5u1_sl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-up" {...props}></Icon>
