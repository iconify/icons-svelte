<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pkowhhb2e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pkowhhb2e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:result-fail" {...props}></Icon>
