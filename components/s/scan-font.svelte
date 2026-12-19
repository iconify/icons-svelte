<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eulcjjbdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eulcjjbdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-font" {...props}></Icon>
