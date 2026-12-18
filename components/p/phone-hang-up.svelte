<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/grl_aobbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="grl_aobbq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:phone-hang-up" {...props}></Icon>
