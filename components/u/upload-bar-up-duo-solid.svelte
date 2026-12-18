<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j2fwloyuv.css';
import '../../css/w/wrcck2n3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j2fwloyuv"/><path class="wrcck2n3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-bar-up-duo-solid" {...props}></Icon>
