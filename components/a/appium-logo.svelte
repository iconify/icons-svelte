<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ck-y_tbjx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ck-y_tbjx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appium-logo" {...props}></Icon>
