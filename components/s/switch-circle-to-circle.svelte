<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ekr5u-bxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ekr5u-bxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:switch-circle-to-circle" {...props}></Icon>
