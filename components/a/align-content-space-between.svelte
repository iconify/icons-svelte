<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/otx3q6_vy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="otx3q6_vy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-content-space-between" {...props}></Icon>
