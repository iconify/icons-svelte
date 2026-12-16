<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ytq_hkbhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ytq_hkbhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:peach-solid" {...props}></Icon>
