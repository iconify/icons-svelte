<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgtvh035g.css';
import '../../css/i/iw1u8sbzs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgtvh035g"/><path class="iw1u8sbzs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-bar-up-duo-stroke" {...props}></Icon>
