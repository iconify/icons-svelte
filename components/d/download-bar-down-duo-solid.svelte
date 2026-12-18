<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j2fwloyuv.css';
import '../../css/a/a6iglpzow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j2fwloyuv"/><path class="a6iglpzow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-bar-down-duo-solid" {...props}></Icon>
