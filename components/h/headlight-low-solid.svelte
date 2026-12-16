<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lt25_hcbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lt25_hcbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:headlight-low-solid" {...props}></Icon>
